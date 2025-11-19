# Keywords Index: crc.cppm

**Source:** `src/common/utility/crc.cppm`
**Total Keywords:** 63

---


## B

### `base`

```
struct CRCImpl {
    static CRCBase<T> base;
    static T makeCRC(const unsigned char *buf, size_t size) {
```

[↑ Back to docs](crc_cppm_docs.md)

### `blob`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `boost`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)

### `buf`

```
    static CRCBase<T> base;
    static T makeCRC(const unsigned char *buf, size_t size) {
        T crc = initial_remainder;
```

[↑ Back to docs](crc_cppm_docs.md)


## C

### `CRC`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `CRC32IEEE`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_cppm_docs.md)

### `CRC32_IEEE`

```
// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
using CRC32IEEE = CRCImpl<u32, CRC32...
```

[↑ Back to docs](crc_cppm_docs.md)

### `CRCBase`

```
template <class T>
struct CRCBase {
    T tab[256];
```

[↑ Back to docs](crc_cppm_docs.md)

### `CRCImpl`

```
template <class T, T polynomial, T initial_remainder, T final_xor_value>
struct CRCImpl {
    static CRCBase<T> base;
```

[↑ Back to docs](crc_cppm_docs.md)

### `ClickHouse`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `char`

```
    static CRCBase<T> base;
    static T makeCRC(const unsigned char *buf, size_t size) {
        T crc = initial_remainder;
```

[↑ Back to docs](crc_cppm_docs.md)

### `class`

```

template <class T>
struct CRCBase {
```

[↑ Back to docs](crc_cppm_docs.md)

### `com`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](crc_cppm_docs.md)

### `const`

```
    static CRCBase<T> base;
    static T makeCRC(const unsigned char *buf, size_t size) {
        T crc = initial_remainder;
```

[↑ Back to docs](crc_cppm_docs.md)

### `constexpr`

```
// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
using CRC32IEEE = CRCImpl<u32, CRC32...
```

[↑ Back to docs](crc_cppm_docs.md)

### `cpp`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `crc`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)

### `crc_32_type`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_cppm_docs.md)

### `crc_samples`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)


## D

### `doc`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)


## E

### `endian`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_cppm_docs.md)

### `equivalent`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_cppm_docs.md)

### `explicit`

```
    T tab[256];
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
```

[↑ Back to docs](crc_cppm_docs.md)

### `export`

```

export module infinity_core:crc;

```

[↑ Back to docs](crc_cppm_docs.md)


## F

### `Functions`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `final_xor_value`

```

template <class T, T polynomial, T initial_remainder, T final_xor_value>
struct CRCImpl {
```

[↑ Back to docs](crc_cppm_docs.md)

### `finalize`

```
    }
    T finalize() { return crc ^ final_xor_value; }
    T crc = initial_remainder;
```

[↑ Back to docs](crc_cppm_docs.md)

### `for`

```
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
```

[↑ Back to docs](crc_cppm_docs.md)


## G

### `github`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)


## H

### `html`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)

### `https`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)


## I

### `import`

```

import :infinity_type;

```

[↑ Back to docs](crc_cppm_docs.md)

### `infinity`

```

export module infinity_core:crc;

```

[↑ Back to docs](crc_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:crc;

```

[↑ Back to docs](crc_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](crc_cppm_docs.md)

### `initial_remainder`

```

template <class T, T polynomial, T initial_remainder, T final_xor_value>
struct CRCImpl {
```

[↑ Back to docs](crc_cppm_docs.md)


## L

### `libs`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)

### `little`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_cppm_docs.md)


## M

### `machine`

```

// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
```

[↑ Back to docs](crc_cppm_docs.md)

### `master`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](crc_cppm_docs.md)


## N

### `namespace`

```

export namespace infinity {

```

[↑ Back to docs](crc_cppm_docs.md)


## O

### `org`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)


## P

### `polynomial`

```
    T tab[256];
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
```

[↑ Back to docs](crc_cppm_docs.md)


## R

### `Refers`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
```

[↑ Back to docs](crc_cppm_docs.md)

### `return`

```
            crc = base.tab[(crc ^ buf[i]) & 0xff] ^ (crc >> 8);
        return crc ^ final_xor_value;
    }
```

[↑ Back to docs](crc_cppm_docs.md)


## S

### `size`

```
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
```

[↑ Back to docs](crc_cppm_docs.md)

### `size_t`

```
    explicit CRCBase(T polynomial) {
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
```

[↑ Back to docs](crc_cppm_docs.md)

### `src`

```
// Refers to
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_s...
```

[↑ Back to docs](crc_cppm_docs.md)

### `static`

```
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
            for (size_t j = 0; j < 8; ++j)
```

[↑ Back to docs](crc_cppm_docs.md)

### `static_cast`

```
        for (size_t i = 0; i < 256; ++i) {
            T c = static_cast<T>(i);
            for (size_t j = 0; j < 8; ++j)
```

[↑ Back to docs](crc_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](crc_cppm_docs.md)

### `struct`

```
template <class T>
struct CRCBase {
    T tab[256];
```

[↑ Back to docs](crc_cppm_docs.md)


## T

### `T`

```

template <class T>
struct CRCBase {
```

[↑ Back to docs](crc_cppm_docs.md)

### `tab`

```
struct CRCBase {
    T tab[256];
    explicit CRCBase(T polynomial) {
```

[↑ Back to docs](crc_cppm_docs.md)

### `template`

```

template <class T>
struct CRCBase {
```

[↑ Back to docs](crc_cppm_docs.md)


## U

### `u32`

```
// CRC32IEEE is equivalent to boost::crc_32_type on little-endian machine.
constexpr u32 CRC32_IEEE = 0xEDB88320;
using CRC32IEEE = CRCImpl<u32, CRC32...
```

[↑ Back to docs](crc_cppm_docs.md)

### `unsigned`

```
    static CRCBase<T> base;
    static T makeCRC(const unsigned char *buf, size_t size) {
        T crc = initial_remainder;
```

[↑ Back to docs](crc_cppm_docs.md)

### `update`

```
    }
    void update(const unsigned char *buf, size_t size) {
        for (size_t i = 0; i < size; ++i)
```

[↑ Back to docs](crc_cppm_docs.md)

### `using`

```
constexpr u32 CRC32_IEEE = 0xEDB88320;
using CRC32IEEE = CRCImpl<u32, CRC32_IEEE, 0xFFFFFFFF, 0xFFFFFFFF>;

```

[↑ Back to docs](crc_cppm_docs.md)


## V

### `void`

```
    }
    void update(const unsigned char *buf, size_t size) {
        for (size_t i = 0; i < size; ++i)
```

[↑ Back to docs](crc_cppm_docs.md)


## W

### `www`

```
// https://github.com/ClickHouse/ClickHouse/blob/master/src/Functions/CRC.cpp
// https://www.boost.org/doc/libs/1_83_0/doc/html/crc/crc_samples.html

```

[↑ Back to docs](crc_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
