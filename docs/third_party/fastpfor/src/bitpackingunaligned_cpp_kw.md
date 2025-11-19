# Keywords Index: bitpackingunaligned.cpp

**Source:** `third_party/fastpfor/src/bitpackingunaligned.cpp`
**Total Keywords:** 52

---


## A

### `assumes`

```

/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## B

### `bit`

```
#include <exception> // for std::logic_error
#include "bitpackingunaligned.h"

```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `bitpackingunaligned`

```
#include <exception> // for std::logic_error
#include "bitpackingunaligned.h"

```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `bits`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `break`

```
  default:
    break;
  }
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `byte`

```

using FastPForLib::byte;

```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## C

### `case`

```
  switch (bit) {
  case 0:
    return nullunpacker8(in, out);
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `const`

```

typedef const byte *(*runpacker)(const byte *__restrict__ in,
                                 uint32_t *__restrict__ out);
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## D

### `default`

```

  default:
    break;
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## E

### `exception`

```
#include <exception> // for std::logic_error
#include "bitpackingunaligned.h"
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## F

### `FastPForLib`

```

using FastPForLib::byte;

```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedbytepackwithoutmask_16`

```
/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedbytepackwithoutmask_16(const byte *__restrict__ in,
                ...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedbytepackwithoutmask_8`

```
/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedbytepackwithoutmask_8(const byte *__restrict__ in,
                 ...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedbyteunpack_16`

```

const byte *fastunalignedbyteunpack_16(const byte *__restrict__ in,
                                       byte *__restrict__ out,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedbyteunpack_8`

```

const byte *fastunalignedbyteunpack_8(const byte *__restrict__ in,
                                      byte *__restrict__ out,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedpackwithoutmask_16`

```
/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_16(const uint32_t *__restrict__ in,
                ...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedpackwithoutmask_8`

```
/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_8(const uint32_t *__restrict__ in,
                 ...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedunpack_16`

```

const byte *fastunalignedunpack_16(const byte *__restrict__ in,
                                   uint32_t *__restrict__ out,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fastunalignedunpack_8`

```

const byte *fastunalignedunpack_8(const byte *__restrict__ in,
                                  uint32_t *__restrict__ out,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `fit`

```

/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `for`

```
#include <exception> // for std::logic_error
#include "bitpackingunaligned.h"
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## I

### `inbyte`

```

const byte *__fastunalignedunpack1_8(const byte *__restrict__ inbyte,
                                     uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `include`

```
#include <exception> // for std::logic_error
#include "bitpackingunaligned.h"
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `integers`

```

/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## L

### `logic_error`

```
#include <exception> // for std::logic_error
#include "bitpackingunaligned.h"
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## M

### `memset`

```
                          uint32_t *__restrict__ out) {
  memset(out, 0, 8 * 4);
  return in;
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## N

### `nullbytepacker`

```

byte *nullbytepacker(const byte *__restrict__ /*in*/, byte *__restrict__ out) {
  return out;
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `nullbyteunpacker16`

```

const byte *nullbyteunpacker16(const byte *__restrict__ in,
                               byte *__restrict__ out) {
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `nullbyteunpacker8`

```

const byte *nullbyteunpacker8(const byte *__restrict__ in,
                              byte *__restrict__ out) {
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `nullpacker`

```

byte *nullpacker(const uint32_t *__restrict__ /*in*/, byte *__restrict__ out) {
  return out;
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `nullunpacker16`

```

const byte *nullunpacker16(const byte *__restrict__ in,
                           uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `nullunpacker8`

```

const byte *nullunpacker8(const byte *__restrict__ in,
                          uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `number`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## O

### `out`

```
typedef const byte *(*runpacker)(const byte *__restrict__ in,
                                 uint32_t *__restrict__ out);
typedef byte *(*rpacker)(c...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `outbyte`

```
byte *__fastunalignedpackwithoutmask1_8(const uint32_t *__restrict__ in,
                                        byte *__restrict__ outbyte) {
  uint3...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## P

### `prescribed`

```

/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## R

### `rbytepacker`

```
                                     byte *__restrict__ out);
typedef byte *(*rbytepacker)(const byte *__restrict__ in,
                             b...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `rbyteunpacker`

```

typedef const byte *(*rbyteunpacker)(const byte *__restrict__ in,
                                     byte *__restrict__ out);
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `reinterpret_cast`

```
                                        byte *__restrict__ outbyte) {
  uint32_t *__restrict__ out = reinterpret_cast<uint32_t *>(outbyte);

```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `return`

```
byte *nullpacker(const uint32_t *__restrict__ /*in*/, byte *__restrict__ out) {
  return out;
}
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `rpacker`

```
                                 uint32_t *__restrict__ out);
typedef byte *(*rpacker)(const uint32_t *__restrict__ in,
                         byte ...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `runpacker`

```

typedef const byte *(*runpacker)(const byte *__restrict__ in,
                                 uint32_t *__restrict__ out);
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## S

### `static_cast`

```
  ++in;
  *out |= static_cast<byte>(((*in)) << 1);
  ++in;
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `std`

```
#include <exception> // for std::logic_error
#include "bitpackingunaligned.h"
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `switch`

```
                                  const uint32_t bit) {
  switch (bit) {
  case 0:
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## T

### `that`

```

/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `the`

```

/*assumes that integers fit in the prescribed number of bits*/
byte *fastunalignedpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `throw`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `typedef`

```

typedef const byte *(*runpacker)(const byte *__restrict__ in,
                                 uint32_t *__restrict__ out);
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


## U

### `uint32_t`

```
typedef const byte *(*runpacker)(const byte *__restrict__ in,
                                 uint32_t *__restrict__ out);
typedef byte *(*rpacker)(c...
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `unsupported`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)

### `using`

```

using FastPForLib::byte;

```

[↑ Back to docs](bitpackingunaligned_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
