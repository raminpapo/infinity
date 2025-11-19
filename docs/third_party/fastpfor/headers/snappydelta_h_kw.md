# Keywords Index: snappydelta.h

**Source:** `third_party/fastpfor/headers/snappydelta.h`
**Total Keywords:** 72

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `assert`

```
                                            length * 4, &nvalueinbytes);
    assert(nvalueinbytes % 4 == 0);
    nvalue = nvalueinbytes / 4;
```

[↑ Back to docs](snappydelta_h_docs.md)


## B

### `because`

```
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a priori.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `bool`

```
    size_t nvalueinbytes;
    bool ok = snappy::GetUncompressedLength(reinterpret_cast<const char *>(in),
                                            ...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `bug`

```
    if (!ok)
      throw logic_error("got some bug retrieving length");
    snappy::RawUncompress(reinterpret_cast<const char *>(in), length * 4,
```

[↑ Back to docs](snappydelta_h_docs.md)


## C

### `char`

```
    size_t howmuchroom = nvalue * 4;
    snappy::RawCompress(reinterpret_cast<const char *>(in), length * 4,
                        reinterpret_cast<...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `class`

```

class JustSnappy : public IntegerCODEC {
public:
```

[↑ Back to docs](snappydelta_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](snappydelta_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](snappydelta_h_docs.md)

### `common`

```
#include <snappy.h>
#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](snappydelta_h_docs.md)

### `comparison`

```
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a prior...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `compress`

```
/**
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
```

[↑ Back to docs](snappydelta_h_docs.md)

### `const`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](snappydelta_h_docs.md)


## D

### `define`

```
#ifndef SNAPPYDELTA_H_
#define SNAPPYDELTA_H_

```

[↑ Back to docs](snappydelta_h_docs.md)

### `deltas`

```
/**
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
```

[↑ Back to docs](snappydelta_h_docs.md)


## E

### `endif`

```

#endif /* SNAPPYDELTA_H_ */

```

[↑ Back to docs](snappydelta_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](snappydelta_h_docs.md)

### `for`

```
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a prior...
```

[↑ Back to docs](snappydelta_h_docs.md)


## G

### `GetUncompressedLength`

```
    size_t nvalueinbytes;
    bool ok = snappy::GetUncompressedLength(reinterpret_cast<const char *>(in),
                                            ...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `Goal`

```
/**
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
```

[↑ Back to docs](snappydelta_h_docs.md)

### `Google`

```
/**
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
```

[↑ Back to docs](snappydelta_h_docs.md)

### `good`

```
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a priori.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `got`

```
    if (!ok)
      throw logic_error("got some bug retrieving length");
    snappy::RawUncompress(reinterpret_cast<const char *>(in), length * 4,
```

[↑ Back to docs](snappydelta_h_docs.md)


## H

### `here`

```
/**
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
```

[↑ Back to docs](snappydelta_h_docs.md)

### `howmuchroom`

```
                   size_t &nvalue) {
    size_t howmuchroom = nvalue * 4;
    snappy::RawCompress(reinterpret_cast<const char *>(in), length * 4,
```

[↑ Back to docs](snappydelta_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)


## I

### `IntegerCODEC`

```

class JustSnappy : public IntegerCODEC {
public:
```

[↑ Back to docs](snappydelta_h_docs.md)

### `idea`

```
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a priori.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `ifdef`

```
 */
#ifdef USESNAPPY

```

[↑ Back to docs](snappydelta_h_docs.md)

### `ifndef`

```

#ifndef SNAPPYDELTA_H_
#define SNAPPYDELTA_H_
```

[↑ Back to docs](snappydelta_h_docs.md)

### `include`

```

#include <snappy.h>
#include "common.h"
```

[↑ Back to docs](snappydelta_h_docs.md)


## J

### `JustSnappy`

```

class JustSnappy : public IntegerCODEC {
public:
```

[↑ Back to docs](snappydelta_h_docs.md)


## L

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `length`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](snappydelta_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `logic_error`

```
    if (!ok)
      throw logic_error("got some bug retrieving length");
    snappy::RawUncompress(reinterpret_cast<const char *>(in), length * 4,
```

[↑ Back to docs](snappydelta_h_docs.md)


## N

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](snappydelta_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](snappydelta_h_docs.md)

### `necessarily`

```
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a prior...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `not`

```
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a prior...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    size_t howmuchroom = nvalue * 4;
```

[↑ Back to docs](snappydelta_h_docs.md)

### `nvalueinbytes`

```
                              uint32_t *out, size_t &nvalue) {
    size_t nvalueinbytes;
    bool ok = snappy::GetUncompressedLength(reinterpret_cast<...
```

[↑ Back to docs](snappydelta_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `out`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](snappydelta_h_docs.md)


## P

### `priori`

```
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a priori.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `public`

```

class JustSnappy : public IntegerCODEC {
public:
```

[↑ Back to docs](snappydelta_h_docs.md)

### `purely`

```
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a prior...
```

[↑ Back to docs](snappydelta_h_docs.md)


## R

### `RawCompress`

```
    size_t howmuchroom = nvalue * 4;
    snappy::RawCompress(reinterpret_cast<const char *>(in), length * 4,
                        reinterpret_cast<...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `RawUncompress`

```
      throw logic_error("got some bug retrieving length");
    snappy::RawUncompress(reinterpret_cast<const char *>(in), length * 4,
                 ...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `reinterpret_cast`

```
    size_t howmuchroom = nvalue * 4;
    snappy::RawCompress(reinterpret_cast<const char *>(in), length * 4,
                        reinterpret_cast<...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](snappydelta_h_docs.md)

### `retrieving`

```
    if (!ok)
      throw logic_error("got some bug retrieving length");
    snappy::RawUncompress(reinterpret_cast<const char *>(in), length * 4,
```

[↑ Back to docs](snappydelta_h_docs.md)

### `return`

```
                          reinterpret_cast<char *>(out));
    return in + length;
  }
```

[↑ Back to docs](snappydelta_h_docs.md)


## S

### `SNAPPYDELTA_H_`

```

#ifndef SNAPPYDELTA_H_
#define SNAPPYDELTA_H_
```

[↑ Back to docs](snappydelta_h_docs.md)

### `Snappy`

```
/**
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
```

[↑ Back to docs](snappydelta_h_docs.md)

### `sake`

```
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a prior...
```

[↑ Back to docs](snappydelta_h_docs.md)

### `size_t`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](snappydelta_h_docs.md)

### `snappy`

```

#include <snappy.h>
#include "common.h"
```

[↑ Back to docs](snappydelta_h_docs.md)

### `some`

```
    if (!ok)
      throw logic_error("got some bug retrieving length");
    snappy::RawUncompress(reinterpret_cast<const char *>(in), length * 4,
```

[↑ Back to docs](snappydelta_h_docs.md)

### `string`

```
  }
  string name() const { return "Snappy"; }
};
```

[↑ Back to docs](snappydelta_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](snappydelta_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](snappydelta_h_docs.md)

### `this`

```
 * This is purely for comparison sake, not necessarily
 * because this is a good idea a priori.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `throw`

```
    if (!ok)
      throw logic_error("got some bug retrieving length");
    snappy::RawUncompress(reinterpret_cast<const char *>(in), length * 4,
```

[↑ Back to docs](snappydelta_h_docs.md)


## U

### `USESNAPPY`

```
 */
#ifdef USESNAPPY

```

[↑ Back to docs](snappydelta_h_docs.md)

### `uint32_t`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](snappydelta_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](snappydelta_h_docs.md)

### `use`

```
/**
 * Goal here is to use Google Snappy to compress deltas.
 * This is purely for comparison sake, not necessarily
```

[↑ Back to docs](snappydelta_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)

### `void`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](snappydelta_h_docs.md)


## W

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](snappydelta_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
