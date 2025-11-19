# Keywords Index: qladd.h

**Source:** `third_party/mlas/lib/qladd.h`
**Total Keywords:** 195

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qladd_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](qladd_h_docs.md)

### `align`

```

#define vld1q_s8_ex(pD, align) vld1q_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)))
#define vst1_s8_ex(pD, D, align) vst1_s8((int8_t*)__built...
```

[↑ Back to docs](qladd_h_docs.md)

### `and`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)


## B

### `bool`

```

bool
MlasCalcQLinearAddParameters(
```

[↑ Back to docs](qladd_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](qladd_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](qladd_h_docs.md)

### `char`

```
#elif defined(MLAS_TARGET_POWER)
typedef __vector signed char MLAS_INT8;
typedef __vector short MLAS_SHORT;
```

[↑ Back to docs](qladd_h_docs.md)

### `class`

```
template <typename DataType>
class MLAS_SignedUnsignedIntOps;

```

[↑ Back to docs](qladd_h_docs.md)

### `combine_i8_s16`

```

    static MLAS_FORCEINLINE i8x16_t combine_i8_s16(int16x8_t v0, int16x8_t v1)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `const`

```
    uint8_t* target,
    const uint8_t* src,
    size_t N)
```

[↑ Back to docs](qladd_h_docs.md)

### `contains`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)


## D

### `DataType`

```

template <typename DataType>
class MLAS_SignedUnsignedIntOps;
```

[↑ Back to docs](qladd_h_docs.md)

### `data`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)

### `define`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qladd_h_docs.md)

### `defined`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qladd_h_docs.md)


## E

### `elif`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qladd_h_docs.md)

### `else`

```
         return vqmovun_high_s16(vqmovun_s16(v0), v1);
#else
         return vcombine_u8(vqmovun_s16(v0), vqmovun_s16(v1));
```

[↑ Back to docs](qladd_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](qladd_h_docs.md)


## F

### `float`

```
MlasCalcQLinearAddParameters(
    float ScaleRatio_AC,
    float ScaleRatio_BC,
```

[↑ Back to docs](qladd_h_docs.md)

### `for`

```
    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .

```

[↑ Back to docs](qladd_h_docs.md)

### `function`

```
    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .

```

[↑ Back to docs](qladd_h_docs.md)


## I

### `Input`

```
MlasPackL8(
    const DataType* Input,
    __vector unsigned char vmask
```

[↑ Back to docs](qladd_h_docs.md)

### `i16x8_t`

```
    typedef uint8x16_t i8x16_t;
    typedef uint16x8_t i16x8_t;

```

[↑ Back to docs](qladd_h_docs.md)

### `i8x16_t`

```
    typedef uint8x8_t i8x8_t;
    typedef uint8x16_t i8x16_t;
    typedef uint16x8_t i16x8_t;
```

[↑ Back to docs](qladd_h_docs.md)

### `i8x8_t`

```
    typedef uint8_t T;
    typedef uint8x8_t i8x8_t;
    typedef uint8x16_t i8x16_t;
```

[↑ Back to docs](qladd_h_docs.md)

### `imm`

```
    MLAS_INT32X4 v,
    int imm
    );
```

[↑ Back to docs](qladd_h_docs.md)

### `imm_v`

```
#if LSX_DBG
    MLAS_INT32X4 imm_v = __lsx_vreplgr2vr_w(imm);
    return __lsx_vsra_w(v, imm_v);
```

[↑ Back to docs](qladd_h_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](qladd_h_docs.md)

### `int`

```
MlasCopyTailBytes(
    uint8_t* target,
    const uint8_t* src,
```

[↑ Back to docs](qladd_h_docs.md)

### `int16x8_t`

```
    typedef uint8x16_t i8x16_t;
    typedef uint16x8_t i16x8_t;

```

[↑ Back to docs](qladd_h_docs.md)

### `int32_t`

```
{
    while (N >= sizeof(uint32_t)) {
        *(uint32_t*)(target) = *(uint32_t*)(src);
```

[↑ Back to docs](qladd_h_docs.md)

### `int8_t`

```
MlasCopyTailBytes(
    uint8_t* target,
    const uint8_t* src,
```

[↑ Back to docs](qladd_h_docs.md)

### `int8x16_t`

```
    typedef uint8x8_t i8x8_t;
    typedef uint8x16_t i8x16_t;
    typedef uint16x8_t i16x8_t;
```

[↑ Back to docs](qladd_h_docs.md)

### `int8x8_t`

```
    typedef uint8_t T;
    typedef uint8x8_t i8x8_t;
    typedef uint8x16_t i8x16_t;
```

[↑ Back to docs](qladd_h_docs.md)


## L

### `LSX_DBG`

```

#define LSX_DBG 1
template <typename DataType>
```

[↑ Back to docs](qladd_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_h_docs.md)

### `lane`

```
#define vst1q_u8_ex(pD, D, align) vst1q_u8((uint8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vst1_lane_u32_ex(pD, D, lane, align) vst1_l...
```

[↑ Back to docs](qladd_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
static
```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_INT32X4`

```
MLAS_FORCEINLINE
MLAS_INT32X4
MlasShiftRightInt32(
```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_INT8`

```
#elif defined(MLAS_TARGET_POWER)
typedef __vector signed char MLAS_INT8;
typedef __vector short MLAS_SHORT;
```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_LSX_INTRINSICS`

```
}
#elif defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_NEON64_INTRINSICS`

```

#if defined(MLAS_NEON64_INTRINSICS)
         return vqmovun_high_s16(vqmovun_s16(v0), v1);
```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_NEON_INTRINSICS`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_SHORT`

```
typedef __vector signed char MLAS_INT8;
typedef __vector short MLAS_SHORT;
template <typename DataType>
```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_SSE2_INTRINSICS`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_SignedUnsignedIntOps`

```
template <typename DataType>
class MLAS_SignedUnsignedIntOps;

```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_TARGET_POWER`

```

#elif defined(MLAS_TARGET_POWER)
typedef __vector signed char MLAS_INT8;
```

[↑ Back to docs](qladd_h_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(vmask);
    return reinterpret_cast<MLAS_INT8>(vec_vsx_ld(0,Input));
```

[↑ Back to docs](qladd_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](qladd_h_docs.md)

### `MlasCalcQLinearAddParameters`

```
bool
MlasCalcQLinearAddParameters(
    float ScaleRatio_AC,
```

[↑ Back to docs](qladd_h_docs.md)

### `MlasCombineS16S32`

```
#define MlasMoveHighS16S32(s16x8) vmovl_high_s16(s16x8)
#define MlasCombineS16S32(lo, hi) vqmovn_high_s32(vqmovn_s32(lo), hi)

```

[↑ Back to docs](qladd_h_docs.md)

### `MlasCopyTailBytes`

```
void
MlasCopyTailBytes(
    uint8_t* target,
```

[↑ Back to docs](qladd_h_docs.md)

### `MlasMoveHighS16S32`

```

#define MlasMoveHighS16S32(s16x8) vmovl_high_s16(s16x8)
#define MlasCombineS16S32(lo, hi) vqmovn_high_s32(vqmovn_s32(lo), hi)
```

[↑ Back to docs](qladd_h_docs.md)

### `MlasPackL8`

```
MLAS_INT8
MlasPackL8(
    const DataType* Input,
```

[↑ Back to docs](qladd_h_docs.md)

### `MlasPackS16`

```
MLAS_INT32X4
MlasPackS16_128(
    MLAS_INT32X4 a,
```

[↑ Back to docs](qladd_h_docs.md)

### `MlasPackS16_128`

```
MLAS_INT32X4
MlasPackS16_128(
    MLAS_INT32X4 a,
```

[↑ Back to docs](qladd_h_docs.md)

### `MlasShiftRightInt16`

```
MLAS_INT32X4
MlasShiftRightInt16(
    MLAS_INT32X4 v,
```

[↑ Back to docs](qladd_h_docs.md)

### `MlasShiftRightInt32`

```
MLAS_INT32X4
MlasShiftRightInt32(
    MLAS_INT32X4 v,
```

[↑ Back to docs](qladd_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qladd_h_docs.md)

### `MultiplierA`

```
    int32_t& Shift,
    int32_t& MultiplierA,
    int32_t& MultiplierB
```

[↑ Back to docs](qladd_h_docs.md)

### `MultiplierB`

```
    int32_t& MultiplierA,
    int32_t& MultiplierB
    );
```

[↑ Back to docs](qladd_h_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](qladd_h_docs.md)

### `module`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qladd_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](qladd_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](qladd_h_docs.md)

### `private`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)

### `procedure`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)

### `prototypes`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)

### `ptr`

```

    static MLAS_FORCEINLINE i8x16_t vld1q_i8(T const * ptr)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `public`

```
{
public:
    typedef uint8_t T;
```

[↑ Back to docs](qladd_h_docs.md)


## Q

### `QLinearAdd`

```
    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .

```

[↑ Back to docs](qladd_h_docs.md)

### `qladd`

```

    qladd.h

```

[↑ Back to docs](qladd_h_docs.md)


## R

### `reinterpret_cast`

```
    __vector unsigned char va =  vec_vsx_ld(0,Input);
    return reinterpret_cast<MLAS_INT8>(vec_sub(reinterpret_cast<__vector unsigned char>(va), vma...
```

[↑ Back to docs](qladd_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](qladd_h_docs.md)

### `return`

```
    {
        return vmov_n_u8(value);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](qladd_h_docs.md)


## S

### `ScaleRatio_AC`

```
MlasCalcQLinearAddParameters(
    float ScaleRatio_AC,
    float ScaleRatio_BC,
```

[↑ Back to docs](qladd_h_docs.md)

### `ScaleRatio_BC`

```
    float ScaleRatio_AC,
    float ScaleRatio_BC,
    int32_t& Shift,
```

[↑ Back to docs](qladd_h_docs.md)

### `Shift`

```
    float ScaleRatio_BC,
    int32_t& Shift,
    int32_t& MultiplierA,
```

[↑ Back to docs](qladd_h_docs.md)

### `s16x8`

```

#define MlasMoveHighS16S32(s16x8) vmovl_high_s16(s16x8)
#define MlasCombineS16S32(lo, hi) vqmovn_high_s32(vqmovn_s32(lo), hi)
```

[↑ Back to docs](qladd_h_docs.md)

### `short`

```
typedef __vector signed char MLAS_INT8;
typedef __vector short MLAS_SHORT;
template <typename DataType>
```

[↑ Back to docs](qladd_h_docs.md)

### `signed`

```
template <typename DataType>
class MLAS_SignedUnsignedIntOps;

```

[↑ Back to docs](qladd_h_docs.md)

### `size_t`

```
    const uint8_t* src,
    size_t N)
{
```

[↑ Back to docs](qladd_h_docs.md)

### `sizeof`

```
{
    while (N >= sizeof(uint32_t)) {
        *(uint32_t*)(target) = *(uint32_t*)(src);
```

[↑ Back to docs](qladd_h_docs.md)

### `src`

```
    uint8_t* target,
    const uint8_t* src,
    size_t N)
```

[↑ Back to docs](qladd_h_docs.md)

### `static`

```
MLAS_FORCEINLINE
static
void
```

[↑ Back to docs](qladd_h_docs.md)

### `structures`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)


## T

### `This`

```

    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .
```

[↑ Back to docs](qladd_h_docs.md)

### `target`

```
MlasCopyTailBytes(
    uint8_t* target,
    const uint8_t* src,
```

[↑ Back to docs](qladd_h_docs.md)

### `template`

```

template <typename DataType>
class MLAS_SignedUnsignedIntOps;
```

[↑ Back to docs](qladd_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_h_docs.md)

### `tmp`

```
    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2, tmp3;

```

[↑ Back to docs](qladd_h_docs.md)

### `tmp1`

```
    // return _mm_packs_epi16(a, b);
    __m128i tmp, tmp1;

```

[↑ Back to docs](qladd_h_docs.md)

### `tmp2`

```
    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2, tmp3;

```

[↑ Back to docs](qladd_h_docs.md)

### `tmp3`

```
    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2, tmp3;

```

[↑ Back to docs](qladd_h_docs.md)

### `typedef`

```
public:
    typedef uint8_t T;
    typedef uint8x8_t i8x8_t;
```

[↑ Back to docs](qladd_h_docs.md)

### `typename`

```

template <typename DataType>
class MLAS_SignedUnsignedIntOps;
```

[↑ Back to docs](qladd_h_docs.md)


## U

### `uint16_t`

```
#define vst1_lane_u32_ex(pD, D, lane, align) vst1_lane_u32((uint32_t*)__builtin_assume_aligned(pD, ((align)/8)), D, lane)
#define vst1_lane_u16_ex(pD,...
```

[↑ Back to docs](qladd_h_docs.md)

### `uint16x4_t`

```

    static MLAS_FORCEINLINE uint16x4_t vreinterpret_u16_i8(i8x8_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `uint16x8_t`

```
    typedef uint8x16_t i8x16_t;
    typedef uint16x8_t i16x8_t;

```

[↑ Back to docs](qladd_h_docs.md)

### `uint32_t`

```
{
    while (N >= sizeof(uint32_t)) {
        *(uint32_t*)(target) = *(uint32_t*)(src);
```

[↑ Back to docs](qladd_h_docs.md)

### `uint32x2_t`

```

    static MLAS_FORCEINLINE uint32x2_t vreinterpret_u32_i8(i8x8_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `uint32x4_t`

```

    static MLAS_FORCEINLINE uint32x4_t vreinterpretq_u32_i8(i8x16_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `uint8_t`

```
MlasCopyTailBytes(
    uint8_t* target,
    const uint8_t* src,
```

[↑ Back to docs](qladd_h_docs.md)

### `uint8x16_t`

```
    typedef uint8x8_t i8x8_t;
    typedef uint8x16_t i8x16_t;
    typedef uint16x8_t i16x8_t;
```

[↑ Back to docs](qladd_h_docs.md)

### `uint8x8_t`

```
    typedef uint8_t T;
    typedef uint8x8_t i8x8_t;
    typedef uint8x16_t i8x16_t;
```

[↑ Back to docs](qladd_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_h_docs.md)

### `unsigned`

```
    const DataType* Input,
    __vector unsigned char vmask
    );
```

[↑ Back to docs](qladd_h_docs.md)

### `usage`

```
    This module contains the private data structures and procedure prototypes
    for QLinearAdd function usage .

```

[↑ Back to docs](qladd_h_docs.md)


## V

### `value`

```

    static MLAS_FORCEINLINE i8x8_t vmov_n_i8(T value)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vcombine_s16`

```
#define MlasMoveHighS16S32(s16x8) vmovl_s16(vget_high_s16(s16x8))
#define MlasCombineS16S32(lo, hi) vcombine_s16(vqmovn_s32(lo), vqmovn_s32(hi))

```

[↑ Back to docs](qladd_h_docs.md)

### `vcombine_s8`

```
#else
         return vcombine_s8(vqmovn_s16(v0), vqmovn_s16(v1));
#endif
```

[↑ Back to docs](qladd_h_docs.md)

### `vcombine_u8`

```
#else
         return vcombine_u8(vqmovun_s16(v0), vqmovun_s16(v1));
#endif
```

[↑ Back to docs](qladd_h_docs.md)

### `vec_add`

```
{
    return vec_add(a, b);
}
```

[↑ Back to docs](qladd_h_docs.md)

### `vec_packs`

```
{
    return reinterpret_cast<MLAS_INT32X4>(vec_packsu(a, b));
}
```

[↑ Back to docs](qladd_h_docs.md)

### `vec_packsu`

```
{
    return reinterpret_cast<MLAS_INT32X4>(vec_packsu(a, b));
}
```

[↑ Back to docs](qladd_h_docs.md)

### `vec_sub`

```
    __vector unsigned char va =  vec_vsx_ld(0,Input);
    return reinterpret_cast<MLAS_INT8>(vec_sub(reinterpret_cast<__vector unsigned char>(va), vma...
```

[↑ Back to docs](qladd_h_docs.md)

### `vec_vsx_ld`

```
{
    __vector unsigned char va =  vec_vsx_ld(0,Input);
    return reinterpret_cast<MLAS_INT8>(vec_sub(reinterpret_cast<__vector unsigned char>(va), v...
```

[↑ Back to docs](qladd_h_docs.md)

### `vext_i8`

```
    template <int n>
    static MLAS_FORCEINLINE i8x8_t vext_i8(i8x8_t lo, i8x8_t hi)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vext_s8`

```
    {
        return vext_s8(lo, hi, n);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vext_u8`

```
    {
        return vext_u8(lo, hi, n);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vextq_i8`

```
    template <int n>
    static MLAS_FORCEINLINE i8x16_t vextq_i8(i8x16_t lo, i8x16_t hi)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vextq_s8`

```
    {
        return vextq_s8(lo, hi, n);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vextq_u8`

```
    {
        return vextq_u8(lo, hi, n);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vget_high_i8`

```

    static MLAS_FORCEINLINE i8x8_t vget_high_i8(i8x16_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vget_high_s16`

```

#define MlasMoveHighS16S32(s16x8) vmovl_s16(vget_high_s16(s16x8))
#define MlasCombineS16S32(lo, hi) vcombine_s16(vqmovn_s32(lo), vqmovn_s32(hi))
```

[↑ Back to docs](qladd_h_docs.md)

### `vget_high_s8`

```
    {
        return vget_high_s8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vget_high_u8`

```
    {
        return vget_high_u8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vget_low_i8`

```

    static MLAS_FORCEINLINE i8x8_t vget_low_i8(i8x16_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vget_low_s8`

```
    {
        return vget_low_s8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vget_low_u8`

```
    {
        return vget_low_u8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vld1q_i8`

```

    static MLAS_FORCEINLINE i8x16_t vld1q_i8(T const * ptr)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vld1q_s8`

```

#define vld1q_s8_ex(pD, align) vld1q_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)))
#define vst1_s8_ex(pD, D, align) vst1_s8((int8_t*)__built...
```

[↑ Back to docs](qladd_h_docs.md)

### `vld1q_s8_ex`

```

#define vld1q_s8_ex(pD, align) vld1q_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)))
#define vst1_s8_ex(pD, D, align) vst1_s8((int8_t*)__built...
```

[↑ Back to docs](qladd_h_docs.md)

### `vld1q_u8`

```
#define vst1q_s8_ex(pD, D, align) vst1q_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vld1q_u8_ex(pD, align) vld1q_u8((uint8_t*)__...
```

[↑ Back to docs](qladd_h_docs.md)

### `vld1q_u8_ex`

```
#define vst1q_s8_ex(pD, D, align) vst1q_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vld1q_u8_ex(pD, align) vld1q_u8((uint8_t*)__...
```

[↑ Back to docs](qladd_h_docs.md)

### `vmask`

```
    const DataType* Input,
    __vector unsigned char vmask
    );
```

[↑ Back to docs](qladd_h_docs.md)

### `vmov_n_i8`

```

    static MLAS_FORCEINLINE i8x8_t vmov_n_i8(T value)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vmov_n_s8`

```
    {
        return vmov_n_s8(value);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vmov_n_u8`

```
    {
        return vmov_n_u8(value);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vmovl_high_s16`

```

#define MlasMoveHighS16S32(s16x8) vmovl_high_s16(s16x8)
#define MlasCombineS16S32(lo, hi) vqmovn_high_s32(vqmovn_s32(lo), hi)
```

[↑ Back to docs](qladd_h_docs.md)

### `vmovl_s16`

```

#define MlasMoveHighS16S32(s16x8) vmovl_s16(vget_high_s16(s16x8))
#define MlasCombineS16S32(lo, hi) vcombine_s16(vqmovn_s32(lo), vqmovn_s32(hi))
```

[↑ Back to docs](qladd_h_docs.md)

### `void`

```
static
void
MlasCopyTailBytes(
```

[↑ Back to docs](qladd_h_docs.md)

### `vqmovn_high_s16`

```
#if defined(MLAS_NEON64_INTRINSICS)
         return vqmovn_high_s16(vqmovn_s16(v0), v1);
#else
```

[↑ Back to docs](qladd_h_docs.md)

### `vqmovn_high_s32`

```
#define MlasMoveHighS16S32(s16x8) vmovl_high_s16(s16x8)
#define MlasCombineS16S32(lo, hi) vqmovn_high_s32(vqmovn_s32(lo), hi)

```

[↑ Back to docs](qladd_h_docs.md)

### `vqmovn_s16`

```
#if defined(MLAS_NEON64_INTRINSICS)
         return vqmovn_high_s16(vqmovn_s16(v0), v1);
#else
```

[↑ Back to docs](qladd_h_docs.md)

### `vqmovn_s32`

```
#define MlasMoveHighS16S32(s16x8) vmovl_high_s16(s16x8)
#define MlasCombineS16S32(lo, hi) vqmovn_high_s32(vqmovn_s32(lo), hi)

```

[↑ Back to docs](qladd_h_docs.md)

### `vqmovun_high_s16`

```
#if defined(MLAS_NEON64_INTRINSICS)
         return vqmovun_high_s16(vqmovun_s16(v0), v1);
#else
```

[↑ Back to docs](qladd_h_docs.md)

### `vqmovun_s16`

```
#if defined(MLAS_NEON64_INTRINSICS)
         return vqmovun_high_s16(vqmovun_s16(v0), v1);
#else
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpret_u16_i8`

```

    static MLAS_FORCEINLINE uint16x4_t vreinterpret_u16_i8(i8x8_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpret_u16_s8`

```
    {
        return vreinterpret_u16_s8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpret_u16_u8`

```
    {
        return vreinterpret_u16_u8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpret_u32_i8`

```

    static MLAS_FORCEINLINE uint32x2_t vreinterpret_u32_i8(i8x8_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpret_u32_s8`

```
    {
        return vreinterpret_u32_s8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpret_u32_u8`

```
    {
        return vreinterpret_u32_u8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_s16_i16`

```

    static MLAS_FORCEINLINE int16x8_t vreinterpretq_s16_i16(i16x8_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_s16_u16`

```
    {
        return vreinterpretq_s16_u16(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_u16_i8`

```

    static MLAS_FORCEINLINE uint16x8_t vreinterpretq_u16_i8(i8x16_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_u16_s8`

```
    {
        return vreinterpretq_u16_s8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_u16_u8`

```
    {
        return vreinterpretq_u16_u8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_u32_i8`

```

    static MLAS_FORCEINLINE uint32x4_t vreinterpretq_u32_i8(i8x16_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_u32_s8`

```
    {
        return vreinterpretq_u32_s8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vreinterpretq_u32_u8`

```
    {
        return vreinterpretq_u32_u8(a);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_i8`

```

    static MLAS_FORCEINLINE void vst1_i8(T* ptr, i8x8_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_lane_i8`

```
    template <int n>
    static MLAS_FORCEINLINE void vst1_lane_i8(T* ptr, i8x8_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_lane_s8`

```
    {
        vst1_lane_s8(ptr, a, n);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_lane_u16`

```
#define vst1_lane_u32_ex(pD, D, lane, align) vst1_lane_u32((uint32_t*)__builtin_assume_aligned(pD, ((align)/8)), D, lane)
#define vst1_lane_u16_ex(pD,...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_lane_u16_ex`

```
#define vst1_lane_u32_ex(pD, D, lane, align) vst1_lane_u32((uint32_t*)__builtin_assume_aligned(pD, ((align)/8)), D, lane)
#define vst1_lane_u16_ex(pD,...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_lane_u32`

```
#define vst1q_u8_ex(pD, D, align) vst1q_u8((uint8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vst1_lane_u32_ex(pD, D, lane, align) vst1_l...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_lane_u32_ex`

```
#define vst1q_u8_ex(pD, D, align) vst1q_u8((uint8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vst1_lane_u32_ex(pD, D, lane, align) vst1_l...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_lane_u8`

```
    {
        vst1_lane_u8(ptr, a, n);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_s8`

```
#define vld1q_s8_ex(pD, align) vld1q_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)))
#define vst1_s8_ex(pD, D, align) vst1_s8((int8_t*)__builti...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_s8_ex`

```
#define vld1q_s8_ex(pD, align) vld1q_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)))
#define vst1_s8_ex(pD, D, align) vst1_s8((int8_t*)__builti...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_u8`

```
#define vld1q_u8_ex(pD, align) vld1q_u8((uint8_t*)__builtin_assume_aligned(pD, ((align)/8)))
#define vst1_u8_ex(pD, D, align) vst1_u8((uint8_t*)__buil...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1_u8_ex`

```
#define vld1q_u8_ex(pD, align) vld1q_u8((uint8_t*)__builtin_assume_aligned(pD, ((align)/8)))
#define vst1_u8_ex(pD, D, align) vst1_u8((uint8_t*)__buil...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1q_i8`

```

    static MLAS_FORCEINLINE void vst1q_i8(T* ptr, i8x16_t a)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1q_s8`

```
#define vst1_s8_ex(pD, D, align) vst1_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vst1q_s8_ex(pD, D, align) vst1q_s8((int8_t*)__...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1q_s8_ex`

```
#define vst1_s8_ex(pD, D, align) vst1_s8((int8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vst1q_s8_ex(pD, D, align) vst1q_s8((int8_t*)__...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1q_u8`

```
#define vst1_u8_ex(pD, D, align) vst1_u8((uint8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vst1q_u8_ex(pD, D, align) vst1q_u8((uint8_t*)...
```

[↑ Back to docs](qladd_h_docs.md)

### `vst1q_u8_ex`

```
#define vst1_u8_ex(pD, D, align) vst1_u8((uint8_t*)__builtin_assume_aligned(pD, ((align)/8)), D)
#define vst1q_u8_ex(pD, D, align) vst1q_u8((uint8_t*)...
```

[↑ Back to docs](qladd_h_docs.md)

### `vsubl_i8`

```

    static MLAS_FORCEINLINE i16x8_t vsubl_i8(i8x8_t a, i8x8_t b)
    {
```

[↑ Back to docs](qladd_h_docs.md)

### `vsubl_s8`

```
    {
        return vsubl_s8(a, b);
    }
```

[↑ Back to docs](qladd_h_docs.md)

### `vsubl_u8`

```
    {
        return vsubl_u8(a, b);
    }
```

[↑ Back to docs](qladd_h_docs.md)


## W

### `while`

```
{
    while (N >= sizeof(uint32_t)) {
        *(uint32_t*)(target) = *(uint32_t*)(src);
```

[↑ Back to docs](qladd_h_docs.md)


## Z

### `zero`

```
    // return _mm_packus_epi16(a, b);
    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2, tmp3;
```

[↑ Back to docs](qladd_h_docs.md)


## _

### `_mm_packs_epi16`

```
{
    return _mm_packs_epi16(a, b);
}
```

[↑ Back to docs](qladd_h_docs.md)

### `_mm_packus_epi16`

```
{
    return _mm_packus_epi16(a, b);
}
```

[↑ Back to docs](qladd_h_docs.md)

### `_mm_srai_epi16`

```
{
    return _mm_srai_epi16(v, imm);
}
```

[↑ Back to docs](qladd_h_docs.md)

### `_mm_srai_epi32`

```
{
    return _mm_srai_epi32(v, imm);
}
```

[↑ Back to docs](qladd_h_docs.md)

### `_mm_srli_epi16`

```
{
    return _mm_srli_epi16(v, imm);
}
```

[↑ Back to docs](qladd_h_docs.md)

### `_mm_srli_epi32`

```
{
    return _mm_srli_epi32(v, imm);
}
```

[↑ Back to docs](qladd_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
