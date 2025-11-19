# Keywords Index: float16.h

**Source:** `src/parser/type/number/float16.h`
**Total Keywords:** 97

---


## A

### `all`

```
        if (e == 0) {
            // Denormal/zero floats all become zero.
            ee = 0;
```

[↑ Back to docs](float16_h_docs.md)

### `architecture`

```
#else
#error "Unsupported architecture"
#endif
```

[↑ Back to docs](float16_h_docs.md)

### `arm_neon`

```
#if defined(__ARM_NEON)
#include <arm_neon.h>
#endif
```

[↑ Back to docs](float16_h_docs.md)


## B

### `become`

```
        if (e == 0) {
            // Denormal/zero floats all become zero.
            ee = 0;
```

[↑ Back to docs](float16_h_docs.md)

### `bit_cast`

```
template <typename T, typename U>
T bit_cast(const U &u) {
    T t;
```

[↑ Back to docs](float16_h_docs.md)

### `bool`

```

    bool operator==(float16_t h) const { return float(*this) == float(h); }
    bool operator!=(float16_t h) const { return float(*this) != float(h);...
```

[↑ Back to docs](float16_h_docs.md)


## C

### `char`

```
    Dest dest;
    const char *srcPtr = reinterpret_cast<const char *>(&src);
    char *destPtr = reinterpret_cast<char *>(&dest);
```

[↑ Back to docs](float16_h_docs.md)

### `common`

```
#if defined(__F16C__)
#include "common/simd/simd_init_h.h"
#include <x86intrin.h>
```

[↑ Back to docs](float16_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](float16_h_docs.md)

### `const`

```
template <typename T, typename U>
T bit_cast(const U &u) {
    T t;
```

[↑ Back to docs](float16_h_docs.md)

### `constexpr`

```

    constexpr float16_t(uint16_t raw) : raw(raw) {}

```

[↑ Back to docs](float16_h_docs.md)


## D

### `Denormal`

```
        if (e == 0) {
            // Denormal/zero floats all become zero.
            ee = 0;
```

[↑ Back to docs](float16_h_docs.md)

### `Dest`

```
#if defined(__ARM_NEON)
template <typename Dest, typename Src>
Dest memcpy_cast(const Src &src) {
```

[↑ Back to docs](float16_h_docs.md)

### `default`

```

    float16_t() = default;

```

[↑ Back to docs](float16_h_docs.md)

### `define`

```

#if defined(__ARM_NEON)
#include <arm_neon.h>
```

[↑ Back to docs](float16_h_docs.md)

### `defined`

```

#if defined(__ARM_NEON)
#include <arm_neon.h>
```

[↑ Back to docs](float16_h_docs.md)

### `denormal`

```
            else {
                // Half denormal -> float normal
                return (ss ? -1 : 1) * std::scalbn((float)mm, -24);
```

[↑ Back to docs](float16_h_docs.md)

### `dest`

```
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match");
    Dest dest;
    const char *srcPtr = reinterpret_cast<const char *>(...
```

[↑ Back to docs](float16_h_docs.md)

### `detail`

```
namespace infinity {
namespace detail {
template <typename T, typename U>
```

[↑ Back to docs](float16_h_docs.md)

### `dyad`

```
                if (mm == 0x400) {
                    // Rounds up to next dyad (or inf).
                    mm = 0;
```

[↑ Back to docs](float16_h_docs.md)


## E

### `eee`

```
        uint32_t ee = 0;
        int32_t eee = (e - 127) + 15;

```

[↑ Back to docs](float16_h_docs.md)

### `elif`

```
        return *this;
#elif defined __ARM_NEON
        this->raw = memcpy_cast<uint16_t>((__fp16)f);
```

[↑ Back to docs](float16_h_docs.md)

### `else`

```
            mm = 0;
        } else if (e == 0xFF) {
            // Preserve inf/nan.
```

[↑ Back to docs](float16_h_docs.md)

### `endif`

```
#include <arm_neon.h>
#endif

```

[↑ Back to docs](float16_h_docs.md)

### `error`

```
#else
#error "Unsupported architecture"
#endif
```

[↑ Back to docs](float16_h_docs.md)

### `even`

```
        } else if (eee > 0 && eee < 0x1F) {
            // Normal range. Perform round to even on mantissa.
            ee = eee;
```

[↑ Back to docs](float16_h_docs.md)


## F

### `fabsf`

```
            // Underflow.
            float ff = fabsf(f) + 0.5;
            uint32_t ii = detail::bit_cast<uint32_t>(ff);
```

[↑ Back to docs](float16_h_docs.md)

### `float`

```

struct float16_t {
    uint16_t raw;
```

[↑ Back to docs](float16_h_docs.md)

### `float16_t`

```

struct float16_t {
    uint16_t raw;
```

[↑ Back to docs](float16_h_docs.md)

### `floats`

```
        if (e == 0) {
            // Denormal/zero floats all become zero.
            ee = 0;
```

[↑ Back to docs](float16_h_docs.md)

### `for`

```
    const uint8_t *u_ptr = reinterpret_cast<const uint8_t *>(&u);
    for (size_t i = 0; i < sizeof(U); i++)
        t_ptr[i] = u_ptr[i];
```

[↑ Back to docs](float16_h_docs.md)

### `friend`

```

    friend std::ostream &operator<<(std::ostream &os, const float16_t &h) {
        os << float(h);
```

[↑ Back to docs](float16_h_docs.md)


## H

### `Half`

```
            else {
                // Half denormal -> float normal
                return (ss ? -1 : 1) * std::scalbn((float)mm, -24);
```

[↑ Back to docs](float16_h_docs.md)


## I

### `IsF16CSupported`

```
#if defined __F16C__
        if (IsF16CSupported()) {
            this->raw = _cvtss_sh(f, _MM_FROUND_CUR_DIRECTION);
```

[↑ Back to docs](float16_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](float16_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](float16_h_docs.md)

### `include`

```
#if defined(__ARM_NEON)
#include <arm_neon.h>
#endif
```

[↑ Back to docs](float16_h_docs.md)

### `inf`

```

namespace infinity {
namespace detail {
```

[↑ Back to docs](float16_h_docs.md)

### `infinity`

```

namespace infinity {
namespace detail {
```

[↑ Back to docs](float16_h_docs.md)

### `int32_t`

```
#endif
        uint32_t i = detail::bit_cast<uint32_t>(f);
        uint32_t s = i >> 31;
```

[↑ Back to docs](float16_h_docs.md)


## M

### `mantissa`

```
        } else if (eee > 0 && eee < 0x1F) {
            // Normal range. Perform round to even on mantissa.
            ee = eee;
```

[↑ Back to docs](float16_h_docs.md)

### `match`

```
Dest memcpy_cast(const Src &src) {
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match");
    Dest dest;
```

[↑ Back to docs](float16_h_docs.md)

### `memcpy_cast`

```
template <typename Dest, typename Src>
Dest memcpy_cast(const Src &src) {
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match"...
```

[↑ Back to docs](float16_h_docs.md)


## N

### `Normal`

```
        } else if (eee > 0 && eee < 0x1F) {
            // Normal range. Perform round to even on mantissa.
            ee = eee;
```

[↑ Back to docs](float16_h_docs.md)

### `namespace`

```

namespace infinity {
namespace detail {
```

[↑ Back to docs](float16_h_docs.md)

### `nan`

```
        } else if (e == 0xFF) {
            // Preserve inf/nan.
            ee = 0x1F;
```

[↑ Back to docs](float16_h_docs.md)

### `next`

```
                if (mm == 0x400) {
                    // Rounds up to next dyad (or inf).
                    mm = 0;
```

[↑ Back to docs](float16_h_docs.md)

### `normal`

```
        if (e == 0) {
            // Denormal/zero floats all become zero.
            ee = 0;
```

[↑ Back to docs](float16_h_docs.md)

### `not`

```
Dest memcpy_cast(const Src &src) {
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match");
    Dest dest;
```

[↑ Back to docs](float16_h_docs.md)


## O

### `Overflow`

```
        } else if (eee >= 0x1F) {
            // Overflow.
            ee = 0x1F;
```

[↑ Back to docs](float16_h_docs.md)

### `once`

```
#pragma once

```

[↑ Back to docs](float16_h_docs.md)

### `operator`

```

    float16_t operator+(float16_t h) const { return float16_t(float(*this) + float(h)); }
    float16_t operator-(float16_t h) const { return float16...
```

[↑ Back to docs](float16_h_docs.md)

### `ostream`

```

    friend std::ostream &operator<<(std::ostream &os, const float16_t &h) {
        os << float(h);
```

[↑ Back to docs](float16_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](float16_h_docs.md)

### `Perform`

```
        } else if (eee > 0 && eee < 0x1F) {
            // Normal range. Perform round to even on mantissa.
            ee = eee;
```

[↑ Back to docs](float16_h_docs.md)

### `Preserve`

```
        } else if (e == 0xFF) {
            // Preserve inf/nan.
            ee = 0x1F;
```

[↑ Back to docs](float16_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](float16_h_docs.md)


## R

### `Round`

```
            if (r > (0x1000 - (mm & 1))) {
                // Round up.
                mm++;
```

[↑ Back to docs](float16_h_docs.md)

### `Rounds`

```
                if (mm == 0x400) {
                    // Rounds up to next dyad (or inf).
                    mm = 0;
```

[↑ Back to docs](float16_h_docs.md)

### `range`

```
        } else if (eee > 0 && eee < 0x1F) {
            // Normal range. Perform round to even on mantissa.
            ee = eee;
```

[↑ Back to docs](float16_h_docs.md)

### `raw`

```
struct float16_t {
    uint16_t raw;

```

[↑ Back to docs](float16_h_docs.md)

### `reinterpret_cast`

```
    T t;
    uint8_t *t_ptr = reinterpret_cast<uint8_t *>(&t);
    const uint8_t *u_ptr = reinterpret_cast<const uint8_t *>(&u);
```

[↑ Back to docs](float16_h_docs.md)

### `return`

```
        t_ptr[i] = u_ptr[i];
    return t;
}
```

[↑ Back to docs](float16_h_docs.md)

### `round`

```
        } else if (eee > 0 && eee < 0x1F) {
            // Normal range. Perform round to even on mantissa.
            ee = eee;
```

[↑ Back to docs](float16_h_docs.md)


## S

### `Sizes`

```
Dest memcpy_cast(const Src &src) {
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match");
    Dest dest;
```

[↑ Back to docs](float16_h_docs.md)

### `Src`

```
#if defined(__ARM_NEON)
template <typename Dest, typename Src>
Dest memcpy_cast(const Src &src) {
```

[↑ Back to docs](float16_h_docs.md)

### `scalbn`

```
                // Half denormal -> float normal
                return (ss ? -1 : 1) * std::scalbn((float)mm, -24);
            }
```

[↑ Back to docs](float16_h_docs.md)

### `simd`

```
#if defined(__F16C__)
#include "common/simd/simd_init_h.h"
#include <x86intrin.h>
```

[↑ Back to docs](float16_h_docs.md)

### `simd_init_h`

```
#if defined(__F16C__)
#include "common/simd/simd_init_h.h"
#include <x86intrin.h>
```

[↑ Back to docs](float16_h_docs.md)

### `size_t`

```
    const uint8_t *u_ptr = reinterpret_cast<const uint8_t *>(&u);
    for (size_t i = 0; i < sizeof(U); i++)
        t_ptr[i] = u_ptr[i];
```

[↑ Back to docs](float16_h_docs.md)

### `sizeof`

```
    const uint8_t *u_ptr = reinterpret_cast<const uint8_t *>(&u);
    for (size_t i = 0; i < sizeof(U); i++)
        t_ptr[i] = u_ptr[i];
```

[↑ Back to docs](float16_h_docs.md)

### `src`

```
template <typename Dest, typename Src>
Dest memcpy_cast(const Src &src) {
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match"...
```

[↑ Back to docs](float16_h_docs.md)

### `static_assert`

```
Dest memcpy_cast(const Src &src) {
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match");
    Dest dest;
```

[↑ Back to docs](float16_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](float16_h_docs.md)

### `struct`

```

struct float16_t {
    uint16_t raw;
```

[↑ Back to docs](float16_h_docs.md)


## T

### `t_ptr`

```
    T t;
    uint8_t *t_ptr = reinterpret_cast<uint8_t *>(&t);
    const uint8_t *u_ptr = reinterpret_cast<const uint8_t *>(&u);
```

[↑ Back to docs](float16_h_docs.md)

### `template`

```
namespace detail {
template <typename T, typename U>
T bit_cast(const U &u) {
```

[↑ Back to docs](float16_h_docs.md)

### `this`

```

    float16_t(float f) { (*this) = f; }

```

[↑ Back to docs](float16_h_docs.md)

### `typename`

```
namespace detail {
template <typename T, typename U>
T bit_cast(const U &u) {
```

[↑ Back to docs](float16_h_docs.md)

### `types`

```
Dest memcpy_cast(const Src &src) {
    static_assert(sizeof(Dest) == sizeof(Src), "Sizes of types do not match");
    Dest dest;
```

[↑ Back to docs](float16_h_docs.md)


## U

### `U`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](float16_h_docs.md)

### `Underflow`

```
        } else {
            // Underflow.
            float ff = fabsf(f) + 0.5;
```

[↑ Back to docs](float16_h_docs.md)

### `Unsupported`

```
#else
#error "Unsupported architecture"
#endif
```

[↑ Back to docs](float16_h_docs.md)

### `u_ptr`

```
    uint8_t *t_ptr = reinterpret_cast<uint8_t *>(&t);
    const uint8_t *u_ptr = reinterpret_cast<const uint8_t *>(&u);
    for (size_t i = 0; i < siz...
```

[↑ Back to docs](float16_h_docs.md)

### `uint16_t`

```
struct float16_t {
    uint16_t raw;

```

[↑ Back to docs](float16_h_docs.md)

### `uint32_t`

```
#endif
        uint32_t i = detail::bit_cast<uint32_t>(f);
        uint32_t s = i >> 31;
```

[↑ Back to docs](float16_h_docs.md)

### `uint8_t`

```
    T t;
    uint8_t *t_ptr = reinterpret_cast<uint8_t *>(&t);
    const uint8_t *u_ptr = reinterpret_cast<const uint8_t *>(&u);
```

[↑ Back to docs](float16_h_docs.md)


## X

### `x86intrin`

```
#include "common/simd/simd_init_h.h"
#include <x86intrin.h>
#endif
```

[↑ Back to docs](float16_h_docs.md)


## Z

### `zero`

```
        if (e == 0) {
            // Denormal/zero floats all become zero.
            ee = 0;
```

[↑ Back to docs](float16_h_docs.md)


## _

### `_cvtsh_ss`

```
        if (IsF16CSupported()) {
            return _cvtsh_ss(raw);
            // return _mm_cvtss_f32(_mm_cvtph_ps(_mm_cvtsi32_si128((int32_t)raw)))...
```

[↑ Back to docs](float16_h_docs.md)

### `_cvtss_sh`

```
        if (IsF16CSupported()) {
            this->raw = _cvtss_sh(f, _MM_FROUND_CUR_DIRECTION);
            // this->raw = (uint16_t)_mm_cvtsi128_si3...
```

[↑ Back to docs](float16_h_docs.md)

### `_mm_cvtph_ps`

```
            return _cvtsh_ss(raw);
            // return _mm_cvtss_f32(_mm_cvtph_ps(_mm_cvtsi32_si128((int32_t)raw)));
        }
```

[↑ Back to docs](float16_h_docs.md)

### `_mm_cvtps_ph`

```
            this->raw = _cvtss_sh(f, _MM_FROUND_CUR_DIRECTION);
            // this->raw = (uint16_t)_mm_cvtsi128_si32(_mm_cvtps_ph(_mm_set_ss(f), _MM...
```

[↑ Back to docs](float16_h_docs.md)

### `_mm_cvtsi128_si32`

```
            this->raw = _cvtss_sh(f, _MM_FROUND_CUR_DIRECTION);
            // this->raw = (uint16_t)_mm_cvtsi128_si32(_mm_cvtps_ph(_mm_set_ss(f), _MM...
```

[↑ Back to docs](float16_h_docs.md)

### `_mm_cvtsi32_si128`

```
            return _cvtsh_ss(raw);
            // return _mm_cvtss_f32(_mm_cvtph_ps(_mm_cvtsi32_si128((int32_t)raw)));
        }
```

[↑ Back to docs](float16_h_docs.md)

### `_mm_cvtss_f32`

```
            return _cvtsh_ss(raw);
            // return _mm_cvtss_f32(_mm_cvtph_ps(_mm_cvtsi32_si128((int32_t)raw)));
        }
```

[↑ Back to docs](float16_h_docs.md)

### `_mm_set_ss`

```
            this->raw = _cvtss_sh(f, _MM_FROUND_CUR_DIRECTION);
            // this->raw = (uint16_t)_mm_cvtsi128_si32(_mm_cvtps_ph(_mm_set_ss(f), _MM...
```

[↑ Back to docs](float16_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
