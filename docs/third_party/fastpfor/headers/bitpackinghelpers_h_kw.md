# Keywords Index: bitpackinghelpers.h

**Source:** `third_party/fastpfor/headers/bitpackinghelpers.h`
**Total Keywords:** 63

---


## A

### `Author`

```
 *  Created on: Jul 11, 2012
 *      Author: lemire
 */
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `assumes`

```

/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## B

### `BITPACKINGHELPERS_H_`

```

#ifndef BITPACKINGHELPERS_H_
#define BITPACKINGHELPERS_H_
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `BlockSize`

```

template <uint32_t BlockSize, typename IntType = uint32_t>
uint32_t *packblockup(const IntType * source, uint32_t *out,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `bit`

```
/*
 * bitpackinghelpers.h
 *
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `bitpacking`

```
/*
 * bitpackinghelpers.h
 *
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `bitpackinghelpers`

```
/*
 * bitpackinghelpers.h
 *
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `bits`

```

/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `break`

```
    __fastunpack0(in, out);
    break;
  case 1:
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## C

### `Could`

```
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used function pointers instead of switch.
  // Switch calls d...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `Created`

```
 *
 *  Created on: Jul 11, 2012
 *      Author: lemire
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `calls`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `case`

```
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. In this case, it makes no difference with a good compiler....
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `compiler`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `const`

```

inline void fastunpack(const uint32_t *__restrict__ in,
                       uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## D

### `default`

```
    break;
  default:
    break;
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `define`

```
#ifndef BITPACKINGHELPERS_H_
#define BITPACKINGHELPERS_H_

```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `difference`

```
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. In this case, it makes no difference with a good compiler....
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## E

### `endif`

```

#endif /* BITPACKINGHELPERS_H_ */

```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `fastpack`

```

inline void fastpack(const uint32_t *__restrict__ in,
                     uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `fastpackwithoutmask`

```
/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
                      ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `fastunpack`

```

inline void fastunpack(const uint32_t *__restrict__ in,
                       uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `fit`

```

/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `for`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `function`

```
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used function pointers instead of switch.
  // Switch calls d...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## G

### `good`

```
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. In this case, it makes no difference with a good compiler....
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## H

### `have`

```
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used function pointers instead of switch.
  // Switch calls d...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## I

### `IntType`

```

template <uint32_t BlockSize, typename IntType = uint32_t>
uint32_t *packblockup(const IntType * source, uint32_t *out,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `ifndef`

```

#ifndef BITPACKINGHELPERS_H_
#define BITPACKINGHELPERS_H_
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `include`

```

#include "bitpacking.h"

```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `inline`

```

inline void fastunpack(const uint32_t *__restrict__ in,
                       uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `instead`

```
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used function pointers instead of switch.
  // Switch calls d...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `integers`

```

/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## J

### `Jul`

```
 *
 *  Created on: Jul 11, 2012
 *      Author: lemire
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## L

### `lemire`

```
 *  Created on: Jul 11, 2012
 *      Author: lemire
 */
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## M

### `makes`

```
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. In this case, it makes no difference with a good compiler....
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `more`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `number`

```

/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## O

### `offer`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `opportunities`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `optimization`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `out`

```
inline void fastunpack(const uint32_t *__restrict__ in,
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## P

### `packblockup`

```
template <uint32_t BlockSize, typename IntType = uint32_t>
uint32_t *packblockup(const IntType * source, uint32_t *out,
                      const ui...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `pointers`

```
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used function pointers instead of switch.
  // Switch calls d...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `prescribed`

```

/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## R

### `return`

```
  }
  return out;
}
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## S

### `Switch`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `source`

```
template <uint32_t BlockSize, typename IntType = uint32_t>
uint32_t *packblockup(const IntType * source, uint32_t *out,
                      const ui...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `switch`

```
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used function pointers instead of switch.
  // Switch calls d...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## T

### `template`

```

template <uint32_t BlockSize, typename IntType = uint32_t>
uint32_t *packblockup(const IntType * source, uint32_t *out,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `that`

```

/*assumes that integers fit in the prescribed number of bits*/
inline void fastpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `the`

```
  // Could have used function pointers instead of switch.
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `theory`

```
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. In this case, it makes no difference with a good compiler....
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `this`

```
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. In this case, it makes no difference with a good compiler....
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `typename`

```

template <uint32_t BlockSize, typename IntType = uint32_t>
uint32_t *packblockup(const IntType * source, uint32_t *out,
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## U

### `uint32_t`

```

inline void fastunpack(const uint32_t *__restrict__ in,
                       uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `uint64_t`

```
inline void fastunpack(const uint32_t *__restrict__ in,
                       uint64_t *__restrict__ out, const uint32_t bit) {
  // Could have used ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `unpackblock`

```
template <uint32_t BlockSize, typename IntType = uint32_t>
const uint32_t *unpackblock(const uint32_t *source, IntType *out,
                         ...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)

### `used`

```
                       uint32_t *__restrict__ out, const uint32_t bit) {
  // Could have used function pointers instead of switch.
  // Switch calls d...
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## V

### `void`

```

inline void fastunpack(const uint32_t *__restrict__ in,
                       uint32_t *__restrict__ out, const uint32_t bit) {
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


## W

### `with`

```
  // Switch calls do offer the compiler more opportunities for optimization in
  // theory. In this case, it makes no difference with a good compiler....
```

[↑ Back to docs](bitpackinghelpers_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
