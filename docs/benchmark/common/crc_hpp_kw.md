# Keywords Index: crc.hpp

**Source:** `benchmark/common/crc.hpp`
**Total Keywords:** 59

---


## B

### `base`

```
    static T makeCRC(const unsigned char *buf, size_t size) {
        static CRCBase<ReturnType> base(polynomial);

```

[↑ Back to docs](crc_hpp_docs.md)

### `blob`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)

### `boost`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)

### `buf`

```

    static T makeCRC(const unsigned char *buf, size_t size) {
        static CRCBase<ReturnType> base(polynomial);
```

[↑ Back to docs](crc_hpp_docs.md)


## C

### `CRC`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)

### `CRC32IEEE`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_hpp_docs.md)

### `CRC32_IEEE`

```
// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
using CRC32IEEE = CRCImpl<uint3...
```

[↑ Back to docs](crc_hpp_docs.md)

### `CRCBase`

```
template <class T>
struct CRCBase {
    T tab[256];
```

[↑ Back to docs](crc_hpp_docs.md)

### `CRCImpl`

```
template <class T, T polynomial, T initial_remainder, T final_xor_value>
struct CRCImpl {
    using ReturnType = T;
```

[↑ Back to docs](crc_hpp_docs.md)

### `ClickHouse`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)

### `char`

```

    static T makeCRC(const unsigned char *buf, size_t size) {
        static CRCBase<ReturnType> base(polynomial);
```

[↑ Back to docs](crc_hpp_docs.md)

### `class`

```

template <class T>
struct CRCBase {
```

[↑ Back to docs](crc_hpp_docs.md)

### `com`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)

### `const`

```

    static T makeCRC(const unsigned char *buf, size_t size) {
        static CRCBase<ReturnType> base(polynomial);
```

[↑ Back to docs](crc_hpp_docs.md)

### `constexpr`

```
// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
using CRC32IEEE = CRCImpl<uint3...
```

[↑ Back to docs](crc_hpp_docs.md)

### `cpp`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)

### `crc`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)

### `crc_32_type`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_hpp_docs.md)

### `crc_samples`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)

### `cstddef`

```

#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](crc_hpp_docs.md)

### `cstdint`

```
#include <cstddef>
#include <cstdint>

```

[↑ Back to docs](crc_hpp_docs.md)


## D

### `doc`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)


## E

### `endian`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_hpp_docs.md)

### `equivalent`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_hpp_docs.md)

### `explicit`

```
    T tab[256];
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
```

[↑ Back to docs](crc_hpp_docs.md)


## F

### `Functions`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)

### `final_xor_value`

```

template <class T, T polynomial, T initial_remainder, T final_xor_value>
struct CRCImpl {
```

[↑ Back to docs](crc_hpp_docs.md)

### `for`

```
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
```

[↑ Back to docs](crc_hpp_docs.md)


## G

### `github`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)


## H

### `html`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)

### `https`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)


## I

### `include`

```

#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](crc_hpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](crc_hpp_docs.md)

### `initial_remainder`

```

template <class T, T polynomial, T initial_remainder, T final_xor_value>
struct CRCImpl {
```

[↑ Back to docs](crc_hpp_docs.md)


## L

### `libs`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)

### `little`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_hpp_docs.md)


## M

### `machine`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_hpp_docs.md)

### `master`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](crc_hpp_docs.md)


## O

### `once`

```
#pragma once

```

[↑ Back to docs](crc_hpp_docs.md)

### `org`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)


## P

### `polynomial`

```
    T tab[256];
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
```

[↑ Back to docs](crc_hpp_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](crc_hpp_docs.md)


## R

### `Refers`

```

// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
```

[↑ Back to docs](crc_hpp_docs.md)

### `ReturnType`

```
struct CRCImpl {
    using ReturnType = T;

```

[↑ Back to docs](crc_hpp_docs.md)

### `return`

```
            crc = base.tab[(crc ^ buf[i]) & 0xff] ^ (crc >> 8);
        return crc ^ final_xor_value;
    }
```

[↑ Back to docs](crc_hpp_docs.md)


## S

### `size`

```
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
```

[↑ Back to docs](crc_hpp_docs.md)

### `size_t`

```
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
```

[↑ Back to docs](crc_hpp_docs.md)

### `src`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_hpp_docs.md)

### `static`

```
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
            for (size_t j = 0; j < 8; ++j)
```

[↑ Back to docs](crc_hpp_docs.md)

### `static_cast`

```
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
            for (size_t j = 0; j < 8; ++j)
```

[↑ Back to docs](crc_hpp_docs.md)

### `struct`

```
template <class T>
struct CRCBase {
    T tab[256];
```

[↑ Back to docs](crc_hpp_docs.md)


## T

### `T`

```

template <class T>
struct CRCBase {
```

[↑ Back to docs](crc_hpp_docs.md)

### `tab`

```
struct CRCBase {
    T tab[256];
    explicit CRCBase(T polynomial) {
```

[↑ Back to docs](crc_hpp_docs.md)

### `template`

```

template <class T>
struct CRCBase {
```

[↑ Back to docs](crc_hpp_docs.md)


## U

### `uint32_t`

```
// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr uint32_t CRC32_IEEE = 0xEDB88320;
using CRC32IEEE = CRCImpl<uint3...
```

[↑ Back to docs](crc_hpp_docs.md)

### `unsigned`

```

    static T makeCRC(const unsigned char *buf, size_t size) {
        static CRCBase<ReturnType> base(polynomial);
```

[↑ Back to docs](crc_hpp_docs.md)

### `using`

```
struct CRCImpl {
    using ReturnType = T;

```

[↑ Back to docs](crc_hpp_docs.md)


## W

### `www`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
