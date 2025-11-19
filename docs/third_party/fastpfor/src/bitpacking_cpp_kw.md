# Keywords Index: bitpacking.cpp

**Source:** `third_party/fastpfor/src/bitpacking.cpp`
**Total Keywords:** 54

---


## A

### `assumes`

```
// fastpackwithoutmask for 32 bits
/*assumes that integers fit in the prescribed number of bits */
void __fastpackwithoutmask1(const uint32_t *__restr...
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## B

### `bitpacking`

```
#include "bitpacking.h"
#include <cstdint>
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `bits`

```

// fastunpack for 32 bits
void __fastunpack1(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## C

### `cases`

```

// Special cases
void __fastunpack0(const uint32_t *__restrict__, uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `const`

```
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
    const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  *out = ((*in...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `cstdint`

```
#include "bitpacking.h"
#include <cstdint>
#include <type_traits>
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## D

### `DELTA`

```

template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## E

### `else`

```
    *out = in & MASK;
  } else {
    *out |= (in & MASK) << SHL;
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `enable_if`

```
template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
    const uint32_t *__restrict__ in, uint32...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `enum`

```
struct Unroller<DELTA, 31> {
  enum { SHIFT = (DELTA * 31) % 32 };

```

[↑ Back to docs](bitpacking_cpp_docs.md)


## F

### `fastpack`

```

void __fastpack0(const uint32_t *__restrict__, uint32_t *__restrict__) {}
void __fastpack0(const uint64_t *__restrict__, uint32_t *__restrict__) {}
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `fastpackwithoutmask`

```

void __fastpackwithoutmask0(const uint32_t *__restrict__,
                            uint32_t *__restrict__) {}
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `fastunpack`

```
// Special cases
void __fastunpack0(const uint32_t *__restrict__, uint32_t *__restrict__ out) {
  for (uint32_t i = 0; i < 32; ++i) *(out++) = 0;
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `fastupack`

```

// fastupack for 64 bits
void __fastunpack1(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `fit`

```
// fastpackwithoutmask for 32 bits
/*assumes that integers fit in the prescribed number of bits */
void __fastpackwithoutmask1(const uint32_t *__restr...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `for`

```
void __fastunpack0(const uint32_t *__restrict__, uint32_t *__restrict__ out) {
  for (uint32_t i = 0; i < 32; ++i) *(out++) = 0;
}
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## I

### `include`

```
#include "bitpacking.h"
#include <cstdint>
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `int`

```
#include "bitpacking.h"
#include <cstdint>
#include <type_traits>
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `integers`

```
// fastpackwithoutmask for 32 bits
/*assumes that integers fit in the prescribed number of bits */
void __fastpackwithoutmask1(const uint32_t *__restr...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `inwordpointer`

```
  for (uint32_t outer = 0; outer < 4; ++outer) {
    for (uint32_t inwordpointer = 0; inwordpointer < 32; inwordpointer += 4)
      *(out++) = ((*in) ...
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## M

### `MASK`

```

template <uint16_t DELTA, uint16_t SHL, uint32_t MASK>
    typename std::enable_if <
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## N

### `NEXT_SHR`

```

  static const uint8_t NEXT_SHR = SHR + DELTA - 32;
  *out |= ((*in) % (1U << NEXT_SHR)) << (32 - SHR);
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `namespace`

```

namespace {

```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `number`

```
// fastpackwithoutmask for 32 bits
/*assumes that integers fit in the prescribed number of bits */
void __fastpackwithoutmask1(const uint32_t *__restr...
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## O

### `OINDEX`

```

template <uint16_t DELTA, uint16_t OINDEX = 0>
struct Unroller {
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `out`

```
template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
    const uint32_t *__restrict__ in, uint32...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `outer`

```
                   uint32_t *__restrict__ out) {
  for (uint32_t outer = 0; outer < 4; ++outer) {
    for (uint32_t inwordpointer = 0; inwordpointer <...
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## P

### `Pack`

```

  static void Pack(const uint32_t *__restrict__ in,
                   uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `PackNoMask`

```

  static void PackNoMask(const uint32_t *__restrict__ in,
                         uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `pack_single_in`

```
    typename std::enable_if <
    DELTA + SHL<32>::type pack_single_in(const uint32_t in,
                                         uint32_t *__restric...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `pack_single_in64`

```
    typename std::enable_if <
    DELTA + SHL<32>::type pack_single_in64(const uint64_t in,
                                           uint32_t *__res...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `prescribed`

```
// fastpackwithoutmask for 32 bits
/*assumes that integers fit in the prescribed number of bits */
void __fastpackwithoutmask1(const uint32_t *__restr...
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## S

### `SHIFT`

```
struct Unroller<DELTA, 31> {
  enum { SHIFT = (DELTA * 31) % 32 };

```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `SHL`

```

template <uint16_t DELTA, uint16_t SHL, uint32_t MASK>
    typename std::enable_if <
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `SHR`

```

template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `Special`

```

// Special cases
void __fastunpack0(const uint32_t *__restrict__, uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `static`

```

  static const uint8_t NEXT_SHR = SHR + DELTA - 32;
  *out |= ((*in) % (1U << NEXT_SHR)) << (32 - SHR);
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `static_cast`

```
    const uint32_t *__restrict__ in, uint64_t *__restrict__ out) {
  *out = ((static_cast<uint64_t>(*in)) >> SHR) % (1ULL << DELTA);
}
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `std`

```
#include "bitpacking.h"
#include <cstdint>
#include <type_traits>
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `struct`

```
template <uint16_t DELTA, uint16_t OINDEX = 0>
struct Unroller {
  static void Unpack(const uint32_t *__restrict__ &in,
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## T

### `template`

```

template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `that`

```
// fastpackwithoutmask for 32 bits
/*assumes that integers fit in the prescribed number of bits */
void __fastpackwithoutmask1(const uint32_t *__restr...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `the`

```
// fastpackwithoutmask for 32 bits
/*assumes that integers fit in the prescribed number of bits */
void __fastpackwithoutmask1(const uint32_t *__restr...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `type`

```
#include <cstdint>
#include <type_traits>

```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `type_traits`

```
#include <cstdint>
#include <type_traits>

```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `typename`

```
template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
    const uint32_t *__restrict__ in, uint32...
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## U

### `Unpack`

```
struct Unroller {
  static void Unpack(const uint32_t *__restrict__ &in,
                     uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `Unroller`

```
template <uint16_t DELTA, uint16_t OINDEX = 0>
struct Unroller {
  static void Unpack(const uint32_t *__restrict__ &in,
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `uint16_t`

```

template <uint16_t DELTA, uint16_t SHL, uint32_t MASK>
    typename std::enable_if <
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `uint32_t`

```
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
    const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  *out = ((*in...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `uint64_t`

```
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
    const uint32_t *__restrict__ in, uint64_t *__restrict__ out) {
  *out = ((sta...
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `uint8_t`

```

template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
```

[↑ Back to docs](bitpacking_cpp_docs.md)

### `unpack_single_out`

```
template <uint8_t DELTA, uint8_t SHR>
typename std::enable_if<(DELTA + SHR) < 32>::type unpack_single_out(
    const uint32_t *__restrict__ in, uint32...
```

[↑ Back to docs](bitpacking_cpp_docs.md)


## V

### `void`

```
struct Unroller {
  static void Unpack(const uint32_t *__restrict__ &in,
                     uint32_t *__restrict__ out) {
```

[↑ Back to docs](bitpacking_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
