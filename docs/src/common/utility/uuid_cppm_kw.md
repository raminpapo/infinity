# Keywords Index: uuid.cppm

**Source:** `src/common/utility/uuid.cppm`
**Total Keywords:** 52

---


## A

### `auto`

```
    UUID() {
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::millisec...
```

[↑ Back to docs](uuid_cppm_docs.md)


## B

### `bit`

```
        data64[1] = dist(rng);
        data[6] = (data[6] & 0x0f) | 0x70; // ver, 4-bit, 0b0111
        data[8] = (data[8] & 0x3f) | 0x80; // var, 2-b...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `buf`

```
    std::string to_string() const {
        char buf[37];
        std::sprintf(buf,
```

[↑ Back to docs](uuid_cppm_docs.md)


## C

### `chapter`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `char`

```
    std::string to_string() const {
        char buf[37];
        std::sprintf(buf,
```

[↑ Back to docs](uuid_cppm_docs.md)

### `chrono`

```
    UUID() {
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::millisec...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `const`

```
        data64[0] = (ms << 16) | (ns & 0xffff);
        if constexpr (std::endian::native == std::endian::little) {
            data64[0] = __builtin_...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `constexpr`

```
        data64[0] = (ms << 16) | (ns & 0xffff);
        if constexpr (std::endian::native == std::endian::little) {
            data64[0] = __builtin_...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `count`

```
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::milliseconds>(now).co...
```

[↑ Back to docs](uuid_cppm_docs.md)


## D

### `data`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `data64`

```
        u8 data[16];
        u64 data64[2];
    };
```

[↑ Back to docs](uuid_cppm_docs.md)

### `datatracker`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `dist`

```
        std::mt19937 rng(std::random_device{}());
        std::uniform_int_distribution<u64> dist;
        data64[1] = dist(rng);
```

[↑ Back to docs](uuid_cppm_docs.md)

### `doc`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `duration_cast`

```
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::milliseconds>(now).co...
```

[↑ Back to docs](uuid_cppm_docs.md)


## E

### `endian`

```
        data64[0] = (ms << 16) | (ns & 0xffff);
        if constexpr (std::endian::native == std::endian::little) {
            data64[0] = __builtin_...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `export`

```

export module infinity_core:uuid;

```

[↑ Back to docs](uuid_cppm_docs.md)


## H

### `https`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)


## I

### `ietf`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](uuid_cppm_docs.md)

### `infinity`

```

export module infinity_core:uuid;

```

[↑ Back to docs](uuid_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:uuid;

```

[↑ Back to docs](uuid_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](uuid_cppm_docs.md)


## L

### `little`

```
        data64[0] = (ms << 16) | (ns & 0xffff);
        if constexpr (std::endian::native == std::endian::little) {
            data64[0] = __builtin_...
```

[↑ Back to docs](uuid_cppm_docs.md)


## M

### `milliseconds`

```
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::milliseconds>(now).co...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `module`

```

export module infinity_core:uuid;

```

[↑ Back to docs](uuid_cppm_docs.md)

### `mt19937`

```
        }
        std::mt19937 rng(std::random_device{}());
        std::uniform_int_distribution<u64> dist;
```

[↑ Back to docs](uuid_cppm_docs.md)


## N

### `namespace`

```

export namespace infinity {

```

[↑ Back to docs](uuid_cppm_docs.md)

### `nanoseconds`

```
        u64 ms = std::chrono::duration_cast<std::chrono::milliseconds>(now).count();
        u64 ns = std::chrono::duration_cast<std::chrono::nanoseco...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `native`

```
        data64[0] = (ms << 16) | (ns & 0xffff);
        if constexpr (std::endian::native == std::endian::little) {
            data64[0] = __builtin_...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `now`

```
    UUID() {
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::millisec...
```

[↑ Back to docs](uuid_cppm_docs.md)


## O

### `org`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)


## R

### `Refers`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7
```

[↑ Back to docs](uuid_cppm_docs.md)

### `random_device`

```
        }
        std::mt19937 rng(std::random_device{}());
        std::uniform_int_distribution<u64> dist;
```

[↑ Back to docs](uuid_cppm_docs.md)

### `return`

```
                     data[15]);
        return buf;
    }
```

[↑ Back to docs](uuid_cppm_docs.md)

### `rfc9562`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `rng`

```
        }
        std::mt19937 rng(std::random_device{}());
        std::uniform_int_distribution<u64> dist;
```

[↑ Back to docs](uuid_cppm_docs.md)


## S

### `sprintf`

```
        char buf[37];
        std::sprintf(buf,
                     "%02x%02x%02x%02x-%02x%02x-%02x%02x-%02x%02x-%02x%02x%02x%02x%02x%02x",
```

[↑ Back to docs](uuid_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](uuid_cppm_docs.md)

### `string`

```

    std::string to_string() const {
        char buf[37];
```

[↑ Back to docs](uuid_cppm_docs.md)

### `struct`

```

struct UUID {
    union {
```

[↑ Back to docs](uuid_cppm_docs.md)

### `system_clock`

```
    UUID() {
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::millisec...
```

[↑ Back to docs](uuid_cppm_docs.md)


## T

### `time_since_epoch`

```
    UUID() {
        auto now = std::chrono::system_clock::now().time_since_epoch();
        u64 ms = std::chrono::duration_cast<std::chrono::millisec...
```

[↑ Back to docs](uuid_cppm_docs.md)

### `to_string`

```

    std::string to_string() const {
        char buf[37];
```

[↑ Back to docs](uuid_cppm_docs.md)


## U

### `UUID`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `u64`

```
        u8 data[16];
        u64 data64[2];
    };
```

[↑ Back to docs](uuid_cppm_docs.md)

### `uniform_int_distribution`

```
        std::mt19937 rng(std::random_device{}());
        std::uniform_int_distribution<u64> dist;
        data64[1] = dist(rng);
```

[↑ Back to docs](uuid_cppm_docs.md)

### `union`

```
struct UUID {
    union {
        u8 data[16];
```

[↑ Back to docs](uuid_cppm_docs.md)

### `uuid`

```

export module infinity_core:uuid;

```

[↑ Back to docs](uuid_cppm_docs.md)


## V

### `Version`

```
// Refers to
// https://datatracker.ietf.org/doc/rfc9562/, chapter 5.7, UUID Version 7

```

[↑ Back to docs](uuid_cppm_docs.md)

### `var`

```
        data[6] = (data[6] & 0x0f) | 0x70; // ver, 4-bit, 0b0111
        data[8] = (data[8] & 0x3f) | 0x80; // var, 2-bit, 0b10
    }
```

[↑ Back to docs](uuid_cppm_docs.md)

### `ver`

```
        data64[1] = dist(rng);
        data[6] = (data[6] & 0x0f) | 0x70; // ver, 4-bit, 0b0111
        data[8] = (data[8] & 0x3f) | 0x80; // var, 2-b...
```

[↑ Back to docs](uuid_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
