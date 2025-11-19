# Keywords Index: entropy.h

**Source:** `third_party/fastpfor/headers/entropy.h`
**Total Keywords:** 74

---


## A

### `Alistair`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `Anh`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)

### `and`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)


## B

### `begin`

```
    double total = 0;
    for (maptype::iterator i = counter.begin(); i != counter.end(); ++i) {
      const double x = static_cast<double>(i->second)...
```

[↑ Back to docs](entropy_h_docs.md)

### `bit`

```
               static_cast<double>(totallength) *
               static_cast<double>(gccbits(i->first));
    }
```

[↑ Back to docs](entropy_h_docs.md)


## C

### `class`

```

class EntropyRecorder {
public:
```

[↑ Back to docs](entropy_h_docs.md)

### `clear`

```

  void clear() {
    counter.clear();
```

[↑ Back to docs](entropy_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](entropy_h_docs.md)

### `common`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](entropy_h_docs.md)

### `compression`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `const`

```
  }
  void eat(const uint32_t *in, const size_t length) {
    if (length == 0)
```

[↑ Back to docs](entropy_h_docs.md)

### `const_iterator`

```
    double total = 0;
    for (maptype::const_iterator i = counter.begin(); i != counter.end(); ++i) {
      total += static_cast<double>(i->second) /
```

[↑ Back to docs](entropy_h_docs.md)

### `counter`

```
public:
  EntropyRecorder() : counter(), totallength(0) {}

```

[↑ Back to docs](entropy_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `databits`

```
 */
inline __attribute__((pure)) double databits(const uint32_t *in, const size_t length) {
  double sum = 0.0;
```

[↑ Back to docs](entropy_h_docs.md)

### `define`

```
#ifndef ENTROPY_H_
#define ENTROPY_H_

```

[↑ Back to docs](entropy_h_docs.md)

### `double`

```

  double computeShannon() {
    double total = 0;
```

[↑ Back to docs](entropy_h_docs.md)


## E

### `ENTROPY_H_`

```

#ifndef ENTROPY_H_
#define ENTROPY_H_
```

[↑ Back to docs](entropy_h_docs.md)

### `EntropyRecorder`

```

class EntropyRecorder {
public:
```

[↑ Back to docs](entropy_h_docs.md)

### `eat`

```
  }
  void eat(const uint32_t *in, const size_t length) {
    if (length == 0)
```

[↑ Back to docs](entropy_h_docs.md)

### `else`

```
        i->second += 1;
      else
        counter[*in] = 1;
```

[↑ Back to docs](entropy_h_docs.md)

### `end`

```
      maptype::iterator i = counter.find(*in);
      if (i != counter.end())
        i->second += 1;
```

[↑ Back to docs](entropy_h_docs.md)

### `endif`

```

#endif /* ENTROPY_H_ */

```

[↑ Back to docs](entropy_h_docs.md)

### `entropic`

```
/**
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
```

[↑ Back to docs](entropy_h_docs.md)

### `entropy`

```

inline double entropy(const uint32_t *in, const size_t length) {
  if (length == 0)
```

[↑ Back to docs](entropy_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](entropy_h_docs.md)

### `find`

```
    for (uint32_t k = 0; k < length; ++k, ++in) {
      maptype::iterator i = counter.find(*in);
      if (i != counter.end())
```

[↑ Back to docs](entropy_h_docs.md)

### `first`

```
               static_cast<double>(totallength) *
               static_cast<double>(gccbits(i->first));
    }
```

[↑ Back to docs](entropy_h_docs.md)

### `for`

```
    totallength += length;
    for (uint32_t k = 0; k < length; ++k, ++in) {
      maptype::iterator i = counter.find(*in);
```

[↑ Back to docs](entropy_h_docs.md)


## G

### `gccbits`

```
               static_cast<double>(totallength) *
               static_cast<double>(gccbits(i->first));
    }
```

[↑ Back to docs](entropy_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)


## I

### `Index`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `ifndef`

```

#ifndef ENTROPY_H_
#define ENTROPY_H_
```

[↑ Back to docs](entropy_h_docs.md)

### `include`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](entropy_h_docs.md)

### `inline`

```
 */
inline __attribute__((pure)) double databits(const uint32_t *in, const size_t length) {
  double sum = 0.0;
```

[↑ Back to docs](entropy_h_docs.md)

### `iterator`

```
    for (uint32_t k = 0; k < length; ++k, ++in) {
      maptype::iterator i = counter.find(*in);
      if (i != counter.end())
```

[↑ Back to docs](entropy_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `length`

```
public:
  EntropyRecorder() : counter(), totallength(0) {}

```

[↑ Back to docs](entropy_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)

### `log`

```
      total += x / static_cast<double>(totallength) *
               log(static_cast<double>(totallength) / x) / log(2.0);
    }
```

[↑ Back to docs](entropy_h_docs.md)


## M

### `Moffat`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `map`

```
    for (uint32_t k = 0; k < length; ++k, ++in) {
      maptype::iterator i = counter.find(*in);
      if (i != counter.end())
```

[↑ Back to docs](entropy_h_docs.md)

### `maptype`

```
    for (uint32_t k = 0; k < length; ++k, ++in) {
      maptype::iterator i = counter.find(*in);
      if (i != counter.end())
```

[↑ Back to docs](entropy_h_docs.md)

### `measure`

```
/**
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
```

[↑ Back to docs](entropy_h_docs.md)


## N

### `Ngoc`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](entropy_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)


## P

### `public`

```
class EntropyRecorder {
public:
  EntropyRecorder() : counter(), totallength(0) {}
```

[↑ Back to docs](entropy_h_docs.md)

### `pure`

```

  __attribute__((pure)) double computeDataBits() {
    double total = 0;
```

[↑ Back to docs](entropy_h_docs.md)


## R

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](entropy_h_docs.md)

### `return`

```
    if (length == 0)
      return;
    totallength += length;
```

[↑ Back to docs](entropy_h_docs.md)


## S

### `second`

```
      if (i != counter.end())
        i->second += 1;
      else
```

[↑ Back to docs](entropy_h_docs.md)

### `size_t`

```
  }
  void eat(const uint32_t *in, const size_t length) {
    if (length == 0)
```

[↑ Back to docs](entropy_h_docs.md)

### `static_cast`

```
    for (maptype::iterator i = counter.begin(); i != counter.end(); ++i) {
      const double x = static_cast<double>(i->second);
      total += x / s...
```

[↑ Back to docs](entropy_h_docs.md)

### `std`

```
  }
  typedef std::unordered_map<uint32_t, size_t> maptype;
  maptype counter;
```

[↑ Back to docs](entropy_h_docs.md)

### `sum`

```
inline __attribute__((pure)) double databits(const uint32_t *in, const size_t length) {
  double sum = 0.0;
  for (size_t k = 0; k < length; ++k) {
```

[↑ Back to docs](entropy_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](entropy_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](entropy_h_docs.md)

### `total`

```
public:
  EntropyRecorder() : counter(), totallength(0) {}

```

[↑ Back to docs](entropy_h_docs.md)

### `totallength`

```
public:
  EntropyRecorder() : counter(), totallength(0) {}

```

[↑ Back to docs](entropy_h_docs.md)

### `typedef`

```
  }
  typedef std::unordered_map<uint32_t, size_t> maptype;
  maptype counter;
```

[↑ Back to docs](entropy_h_docs.md)


## U

### `uint32_t`

```
  }
  void eat(const uint32_t *in, const size_t length) {
    if (length == 0)
```

[↑ Back to docs](entropy_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](entropy_h_docs.md)

### `unordered_map`

```
  }
  typedef std::unordered_map<uint32_t, size_t> maptype;
  maptype counter;
```

[↑ Back to docs](entropy_h_docs.md)

### `using`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"

```

[↑ Back to docs](entropy_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)

### `void`

```

  void clear() {
    counter.clear();
```

[↑ Back to docs](entropy_h_docs.md)


## W

### `words`

```
 * An entropic measure,
 * Index compression using 64-bit words by Vo Ngoc Anh and Alistair Moffat
 */
```

[↑ Back to docs](entropy_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](entropy_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
