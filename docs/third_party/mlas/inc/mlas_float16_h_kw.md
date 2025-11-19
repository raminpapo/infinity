# Keywords Index: mlas_float16.h

**Source:** `third_party/mlas/inc/mlas_float16.h`
**Total Keywords:** 139

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Added`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `addition`

```
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as FP addition is round-to-nearest-e...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `adjust`

```
    uint32_t exp = shifted_exp & o.u;  // just the exponent
    o.u += (127 - 15) << 23;           // exponent adjust

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `after`

```
    constexpr fp32_bits magic = {113 << 23};
    constexpr uint32_t shifted_exp = 0x7c00 << 13;  // exponent mask after shift
    fp32_bits o;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `align`

```
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `all`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `and`

```
        // Inf or NaN (all exponent bits set)
        val = (f.u > f32infty.u) ? 0x7e00 : 0x7c00;  // NaN->qNaN and Inf->Inf
    } else {
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `apps`

```
    by MLAS on platforms without half precision support.  Provided here as
    convenience for tests or other client libraries/apps.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `auto`

```

    auto val = static_cast<uint16_t>(0x0u);
    fp32_bits f;
```

[↑ Back to docs](mlas_float16_h_docs.md)


## B

### `bias`

```

            // and one integer subtract of the bias later, we have our final float!
            val = static_cast<uint16_t>(f.u - denorm_magic.u);
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `bit`

```

union fp32_bits {
    uint32_t u;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `bits`

```

union fp32_bits {
    uint32_t u;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `bottom`

```
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `bunch`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `but`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `can`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `cases`

```

    // handle exponent special cases
    if (exp == shifted_exp) {     // Inf/NaN?
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `casts`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `client`

```
    by MLAS on platforms without half precision support.  Provided here as
    convenience for tests or other client libraries/apps.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `compiler`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `constexpr`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `convenience`

```
    by MLAS on platforms without half precision support.  Provided here as
    convenience for tests or other client libraries/apps.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `conversions`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `convert`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `cstddef`

```

#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `cstdint`

```
#include <cstddef>
#include <cstdint>
#include <cstdlib>
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `cstdlib`

```
#include <cstdint>
#include <cstdlib>

```

[↑ Back to docs](mlas_float16_h_docs.md)


## D

### `Denormal`

```
        o.u += (128 - 16) << 23;  // extra exp adjust
    } else if (exp == 0) {        // Zero/Denormal?
        o.u += 1 << 23;           // extra e...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `defined`

```

#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `denorm_magic`

```
    constexpr fp32_bits f16max = {(127 + 16) << 23};
    constexpr fp32_bits denorm_magic = {((127 - 15) + (23 - 10) + 1) << 23};
    constexpr uint32...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `disable`

```
/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)

```

[↑ Back to docs](mlas_float16_h_docs.md)


## E

### `else`

```
        val = (f.u > f32infty.u) ? 0x7e00 : 0x7c00;  // NaN->qNaN and Inf->Inf
    } else {
        if (f.u < (113 << 23)) {
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `endif`

```
#pragma warning(disable : 26451)
#endif

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `even`

```
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as FP addition is round-to-nearest-e...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `exp`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `exponent`

```
    if (f.u >= f16max.u) {
        // Inf or NaN (all exponent bits set)
        val = (f.u > f32infty.u) ? 0x7e00 : 0x7c00;  // NaN->qNaN and Inf->In...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `extra`

```
    if (exp == shifted_exp) {     // Inf/NaN?
        o.u += (128 - 16) << 23;  // extra exp adjust
    } else if (exp == 0) {        // Zero/Denormal...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## F

### `f16max`

```
    constexpr fp32_bits f32infty = {255 << 23};
    constexpr fp32_bits f16max = {(127 + 16) << 23};
    constexpr fp32_bits denorm_magic = {((127 - 1...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `f32infty`

```
{
    constexpr fp32_bits f32infty = {255 << 23};
    constexpr fp32_bits f16max = {(127 + 16) << 23};
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `final`

```

            // and one integer subtract of the bias later, we have our final float!
            val = static_cast<uint16_t>(f.u - denorm_magic.u);
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `float`

```

    mlas_float16.h

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `floating`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `for`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `fp32_bits`

```

union fp32_bits {
    uint32_t u;
```

[↑ Back to docs](mlas_float16_h_docs.md)


## G

### `get`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)


## H

### `half`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `handle`

```

    // handle exponent special cases
    if (exp == shifted_exp) {     // Inf/NaN?
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `have`

```

            // and one integer subtract of the bias later, we have our final float!
            val = static_cast<uint16_t>(f.u - denorm_magic.u);
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `here`

```
    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here a...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## I

### `Inf`

```
    if (f.u >= f16max.u) {
        // Inf or NaN (all exponent bits set)
        val = (f.u > f32infty.u) ? 0x7e00 : 0x7c00;  // NaN->qNaN and Inf->In...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `include`

```

#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `inline`

```

inline 
_mlas_fp16_
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `integer`

```

            // and one integer subtract of the bias later, we have our final float!
            val = static_cast<uint16_t>(f.u - denorm_magic.u);
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `internally`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## J

### `just`

```
            // the float. as long as FP addition is round-to-nearest-even this
            // just works.
            f.f += denorm_magic.f;
```

[↑ Back to docs](mlas_float16_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `later`

```

            // and one integer subtract of the bias later, we have our final float!
            val = static_cast<uint16_t>(f.u - denorm_magic.u);
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `libraries`

```
    by MLAS on platforms without half precision support.  Provided here as
    convenience for tests or other client libraries/apps.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `long`

```
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as FP addition is round-to-nearest-e...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `MLAS`

```
    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here a...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `MLAS_Float2Half`

```
_mlas_fp16_
MLAS_Float2Half(float ff)
{
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `MLAS_Half2Float`

```
float
MLAS_Half2Float(_mlas_fp16_ val)
{
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `magic`

```
    constexpr fp32_bits f16max = {(127 + 16) << 23};
    constexpr fp32_bits denorm_magic = {((127 - 15) + (23 - 10) + 1) << 23};
    constexpr uint32...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `mant_odd`

```
        } else {
            uint32_t mant_odd = (f.u >> 13) & 1;  // resulting mantissa is odd

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `mantissa`

```
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `mask`

```
    constexpr fp32_bits denorm_magic = {((127 - 15) + (23 - 10) + 1) << 23};
    constexpr uint32_t sign_mask = 0x80000000u;

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `mlas_float16`

```

    mlas_float16.h

```

[↑ Back to docs](mlas_float16_h_docs.md)


## N

### `NaN`

```
    if (f.u >= f16max.u) {
        // Inf or NaN (all exponent bits set)
        val = (f.u > f32infty.u) ? 0x7e00 : 0x7c00;  // NaN->qNaN and Inf->In...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `nearest`

```
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as FP addition is round-to-nearest-e...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## O

### `odd`

```
        } else {
            uint32_t mant_odd = (f.u >> 13) & 1;  // resulting mantissa is odd

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `one`

```
    if (f.u >= f16max.u) {
        // Inf or NaN (all exponent bits set)
        val = (f.u > f32infty.u) ? 0x7e00 : 0x7c00;  // NaN->qNaN and Inf->In...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `other`

```
    by MLAS on platforms without half precision support.  Provided here as
    convenience for tests or other client libraries/apps.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `our`

```
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `overflow`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)


## P

### `PreFast`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Provided`

```
    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here a...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `part`

```

            // update exponent, rounding bias part 1
            f.u += ((uint32_t)(15 - 127) << 23) + 0xfff;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `platforms`

```
    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here a...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `pop`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(pop)
#endif
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `precision`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `push`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)

```

[↑ Back to docs](mlas_float16_h_docs.md)


## R

### `renormalize`

```
        o.u += 1 << 23;           // extra exp adjust
        o.f -= magic.f;           // renormalize
    }
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `resulting`

```
        } else {
            uint32_t mant_odd = (f.u >> 13) & 1;  // resulting mantissa is odd

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `return`

```
    val |= static_cast<uint16_t>(sign >> 16);
    return val;
}
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `rid`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `round`

```
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as FP addition is round-to-nearest-e...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `rounding`

```

            // update exponent, rounding bias part 1
            f.u += ((uint32_t)(15 - 127) << 23) + 0xfff;
```

[↑ Back to docs](mlas_float16_h_docs.md)


## S

### `Subnormal`

```
        if (f.u < (113 << 23)) {
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `says`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `set`

```
    if (f.u >= f16max.u) {
        // Inf or NaN (all exponent bits set)
        val = (f.u > f32infty.u) ? 0x7e00 : 0x7c00;  // NaN->qNaN and Inf->In...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `shift`

```
    constexpr fp32_bits magic = {113 << 23};
    constexpr uint32_t shifted_exp = 0x7c00 << 13;  // exponent mask after shift
    fp32_bits o;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `shifted_exp`

```
    constexpr fp32_bits magic = {113 << 23};
    constexpr uint32_t shifted_exp = 0x7c00 << 13;  // exponent mask after shift
    fp32_bits o;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `sign`

```
    constexpr fp32_bits denorm_magic = {((127 - 15) + (23 - 10) + 1) << 23};
    constexpr uint32_t sign_mask = 0x80000000u;

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `sign_mask`

```
    constexpr fp32_bits denorm_magic = {((127 - 15) + (23 - 10) + 1) << 23};
    constexpr uint32_t sign_mask = 0x80000000u;

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `special`

```

    // handle exponent special cases
    if (exp == shifted_exp) {     // Inf/NaN?
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `static_cast`

```

    auto val = static_cast<uint16_t>(0x0u);
    fp32_bits f;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `still`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `subtract`

```

            // and one integer subtract of the bias later, we have our final float!
            val = static_cast<uint16_t>(f.u - denorm_magic.u);
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `support`

```
    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here a...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## T

### `take`

```
            f.u += mant_odd;
            // take the bits!
            val = static_cast<uint16_t>(f.u >> 13);
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `tests`

```
    by MLAS on platforms without half precision support.  Provided here as
    convenience for tests or other client libraries/apps.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `them`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `these`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `this`

```
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as FP addition is round-to-nearest-e...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `told`

```

/*PreFast told us to convert them to constexpr but the compiler says we can't.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `type`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## U

### `Used`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `Utilities`

```

    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `uint16_t`

```

using _mlas_fp16_ = uint16_t;

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `uint32_t`

```
union fp32_bits {
    uint32_t u;
    float f;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `union`

```

union fp32_bits {
    uint32_t u;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `update`

```

            // update exponent, rounding bias part 1
            f.u += ((uint32_t)(15 - 127) << 23) + 0xfff;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `use`

```
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as ...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `using`

```

using _mlas_fp16_ = uint16_t;

```

[↑ Back to docs](mlas_float16_h_docs.md)


## V

### `val`

```

    auto val = static_cast<uint16_t>(0x0u);
    fp32_bits f;
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `value`

```
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
            // the float. as long as ...
```

[↑ Back to docs](mlas_float16_h_docs.md)


## W

### `warning`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)

```

[↑ Back to docs](mlas_float16_h_docs.md)

### `warnings`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `whole`

```

/*Added whole bunch of casts, still can't get rid of these overflow warnings.*/
#pragma warning(disable : 26450)
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `without`

```
    Utilities for half precision floating type conversions.  Used internally
    by MLAS on platforms without half precision support.  Provided here a...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `works`

```
            // the float. as long as FP addition is round-to-nearest-even this
            // just works.
            f.f += denorm_magic.f;
```

[↑ Back to docs](mlas_float16_h_docs.md)


## Z

### `Zero`

```
        o.u += (128 - 16) << 23;  // extra exp adjust
    } else if (exp == 0) {        // Zero/Denormal?
        o.u += 1 << 23;           // extra e...
```

[↑ Back to docs](mlas_float16_h_docs.md)

### `zero`

```
        if (f.u < (113 << 23)) {
            // Subnormal or zero
            // use a magic value to align our 10 mantissa bits at the bottom of
```

[↑ Back to docs](mlas_float16_h_docs.md)


## _

### `_mlas_fp16_`

```

using _mlas_fp16_ = uint16_t;

```

[↑ Back to docs](mlas_float16_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
