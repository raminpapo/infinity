# Keywords Index: bitpackingaligned.cpp

**Source:** `third_party/fastpfor/src/bitpackingaligned.cpp`
**Total Keywords:** 39

---


## A

### `assumes`

```

/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## B

### `bit`

```
#include "bitpackingaligned.h"

```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `bitpackingaligned`

```
#include "bitpackingaligned.h"

```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `bits`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `break`

```
  default:
    break;
  }
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## C

### `case`

```
  switch (bit) {
  case 0:
    return nullunpacker8(in, out);
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `const`

```

uint32_t *nullpacker(const uint32_t *__restrict__ /*in*/,
                     uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## D

### `default`

```

  default:
    break;
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastpackwithoutmask_16`

```
/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_16(const uint32_t *__restrict__ in,
                     ...
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastpackwithoutmask_24`

```
/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_24(const uint32_t *__restrict__ in,
                     ...
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastpackwithoutmask_32`

```
/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_32(const uint32_t *__restrict__ in,
                     ...
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastpackwithoutmask_8`

```
/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_8(const uint32_t *__restrict__ in,
                      ...
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastunpack_16`

```

const uint32_t *fastunpack_16(const uint32_t *__restrict__ in,
                              uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastunpack_24`

```

const uint32_t *fastunpack_24(const uint32_t *__restrict__ in,
                              uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastunpack_32`

```

const uint32_t *fastunpack_32(const uint32_t *__restrict__ in,
                              uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fastunpack_8`

```

const uint32_t *fastunpack_8(const uint32_t *__restrict__ in,
                             uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `fit`

```

/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## I

### `include`

```
#include "bitpackingaligned.h"

```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `integers`

```

/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## L

### `logic_error`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## M

### `memset`

```
                              uint32_t *__restrict__ out) {
  memset(out, 0, 8 * 4);
  return in;
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `nullpacker`

```

uint32_t *nullpacker(const uint32_t *__restrict__ /*in*/,
                     uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `nullunpacker16`

```

const uint32_t *nullunpacker16(const uint32_t *__restrict__ in,
                               uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `nullunpacker24`

```

const uint32_t *nullunpacker24(const uint32_t *__restrict__ in,
                               uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `nullunpacker32`

```

const uint32_t *nullunpacker32(const uint32_t *__restrict__ in,
                               uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `nullunpacker8`

```

const uint32_t *nullunpacker8(const uint32_t *__restrict__ in,
                              uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `number`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## O

### `out`

```
uint32_t *nullpacker(const uint32_t *__restrict__ /*in*/,
                     uint32_t *__restrict__ out) {
  return out;
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## P

### `prescribed`

```

/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## R

### `return`

```
                     uint32_t *__restrict__ out) {
  return out;
}
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## S

### `std`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `switch`

```
                             uint32_t *__restrict__ out, const uint32_t bit) {
  switch (bit) {
  case 0:
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## T

### `that`

```

/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `the`

```

/*assumes that integers fit in the prescribed number of bits*/
uint32_t *fastpackwithoutmask_8(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `throw`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


## U

### `uint32_t`

```

uint32_t *nullpacker(const uint32_t *__restrict__ /*in*/,
                     uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)

### `unsupported`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](bitpackingaligned_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
