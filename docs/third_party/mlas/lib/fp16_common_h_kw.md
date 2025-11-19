# Keywords Index: fp16_common.h

**Source:** `third_party/mlas/lib/fp16_common.h`
**Total Keywords:** 173

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](fp16_common_h_docs.md)

### `Add`

```

// TODO!! Add intel fp16 implementations

```

[↑ Back to docs](fp16_common_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `and`

```

    Intrinsic and inline functions for fp16 processing.

```

[↑ Back to docs](fp16_common_h_docs.md)


## B

### `Buffer`

```
MLAS_FLOAT16X8
MlasLoadFloat16x8(const _mlas_fp16_* Buffer) { return vreinterpretq_f16_u16(vld1q_u16(Buffer)); }

```

[↑ Back to docs](fp16_common_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `compiled`

```
{
    // vget_low should be compiled to nothing
    return vget_low_f16(V);
```

[↑ Back to docs](fp16_common_h_docs.md)

### `const`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(const _mlas_fp16_* Value) { return vreinterpretq_f16_u16(vld1q_dup_u16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)


## E

### `endif`

```

#endif  // fp16 vector intrinsic supported

```

[↑ Back to docs](fp16_common_h_docs.md)


## F

### `float`

```

#include "mlas_float16.h"
#include "mlasi.h"
```

[↑ Back to docs](fp16_common_h_docs.md)

### `float16x4_t`

```
typedef float16x8_t MLAS_FLOAT16X8;
typedef float16x4_t MLAS_FLOAT16X4;
typedef uint16x8_t MLAS_UINT16X8;
```

[↑ Back to docs](fp16_common_h_docs.md)

### `float16x8_t`

```

typedef float16x8_t MLAS_FLOAT16X8;
typedef float16x4_t MLAS_FLOAT16X4;
```

[↑ Back to docs](fp16_common_h_docs.md)

### `for`

```

    Intrinsic and inline functions for fp16 processing.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `fp16`

```

    fp16_common.h

```

[↑ Back to docs](fp16_common_h_docs.md)

### `fp16_common`

```

    fp16_common.h

```

[↑ Back to docs](fp16_common_h_docs.md)

### `functions`

```

    Intrinsic and inline functions for fp16 processing.

```

[↑ Back to docs](fp16_common_h_docs.md)


## I

### `Intrinsic`

```

    Intrinsic and inline functions for fp16 processing.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `ifdef`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](fp16_common_h_docs.md)

### `implementations`

```

// TODO!! Add intel fp16 implementations

```

[↑ Back to docs](fp16_common_h_docs.md)

### `include`

```

#include "mlas_float16.h"
#include "mlasi.h"
```

[↑ Back to docs](fp16_common_h_docs.md)

### `inline`

```

    Intrinsic and inline functions for fp16 processing.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `intel`

```

// TODO!! Add intel fp16 implementations

```

[↑ Back to docs](fp16_common_h_docs.md)

### `intrinsic`

```

#endif  // fp16 vector intrinsic supported

```

[↑ Back to docs](fp16_common_h_docs.md)


## L

### `Lane`

```

template <unsigned Lane>
MLAS_FORCEINLINE void
```

[↑ Back to docs](fp16_common_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `LowerRange`

```
MLAS_FLOAT16X8
MlasClampFloat16x8(MLAS_FLOAT16X8 Value, _mlas_fp16_ LowerRange, _mlas_fp16_ UpperRange)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `left`

```
MLAS_UINT16X8
MlasCmpLessEqualFloat16x8(MLAS_FLOAT16X8 left, MLAS_FLOAT16X8 right)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `len`

```
void
MlasStorePartialFloat16x4(_mlas_fp16_* Buffer, MLAS_FLOAT16X4 Vector, size_t len)
{
```

[↑ Back to docs](fp16_common_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MLAS_F16VEC_INTRINSICS_SUPPORTED`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MLAS_FLOAT16X4`

```
typedef float16x8_t MLAS_FLOAT16X8;
typedef float16x4_t MLAS_FLOAT16X4;
typedef uint16x8_t MLAS_UINT16X8;
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MLAS_FLOAT16X8`

```

typedef float16x8_t MLAS_FLOAT16X8;
typedef float16x4_t MLAS_FLOAT16X4;
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
MLAS_FLOAT16X8
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MLAS_INT32X4`

```
MLAS_FLOAT16X8
MlasReinterpretAsFloat16x8(MLAS_INT32X4 Vector) { return vreinterpretq_f16_s32(Vector); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MLAS_UINT16X4`

```
typedef uint16x8_t MLAS_UINT16X8;
typedef uint16x4_t MLAS_UINT16X4;

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MLAS_UINT16X8`

```
typedef float16x4_t MLAS_FLOAT16X4;
typedef uint16x8_t MLAS_UINT16X8;
typedef uint16x4_t MLAS_UINT16X4;
```

[↑ Back to docs](fp16_common_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasAddFloat16x4`

```
MLAS_FLOAT16X4
MlasAddFloat16x4(MLAS_FLOAT16X4 Vector1, MLAS_FLOAT16X4 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasAddFloat16x8`

```
MLAS_FLOAT16X8
MlasAddFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasAndFloat16x8`

```
MLAS_FLOAT16X8
MlasAndFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasAndNotFloat16x8`

```
MLAS_FLOAT16X8
MlasAndNotFloat16x8(MLAS_FLOAT16X8 VectorNot, MLAS_FLOAT16X8 Vector)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasBitwiseSelectFloat16x4`

```
MLAS_FLOAT16X4
MlasBitwiseSelectFloat16x4(MLAS_UINT16X4 select, MLAS_FLOAT16X4 ones, MLAS_FLOAT16X4 zeros)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasBitwiseSelectFloat16x8`

```
MLAS_FLOAT16X8
MlasBitwiseSelectFloat16x8(MLAS_UINT16X8 select, MLAS_FLOAT16X8 ones, MLAS_FLOAT16X8 zeros)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasBlendFloat16x8`

```
MLAS_FLOAT16X8
MlasBlendFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2, MLAS_FLOAT16X8 Selection)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasBroadcastFloat16x4`

```
MLAS_FLOAT16X4
MlasBroadcastFloat16x4(_mlas_fp16_ Value) { return vreinterpret_f16_p16(vdup_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasBroadcastFloat16x8`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(_mlas_fp16_ Value) { return vreinterpretq_f16_p16(vdupq_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasClampFloat16x8`

```
MLAS_FLOAT16X8
MlasClampFloat16x8(MLAS_FLOAT16X8 Value, _mlas_fp16_ LowerRange, _mlas_fp16_ UpperRange)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasCmpLessEqualFloat16x4`

```
MLAS_UINT16X4
MlasCmpLessEqualFloat16x4(MLAS_FLOAT16X4 left, MLAS_FLOAT16X4 right)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasCmpLessEqualFloat16x8`

```
MLAS_UINT16X8
MlasCmpLessEqualFloat16x8(MLAS_FLOAT16X8 left, MLAS_FLOAT16X8 right)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasDivFloat16x4`

```
MLAS_FLOAT16X4
MlasDivFloat16x4(MLAS_FLOAT16X4 Vector1, MLAS_FLOAT16X4 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasDivFloat16x8`

```
MLAS_FLOAT16X8
MlasDivFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasDivideFloat16x8`

```
MLAS_FLOAT16X8
MlasDivideFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasGreaterThanFloat16x8`

```
MLAS_FLOAT16X8
MlasGreaterThanFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasLoadFloat16x4`

```
MLAS_FLOAT16X4
MlasLoadFloat16x4(const _mlas_fp16_* Buffer) { return vreinterpret_f16_u16(vld1_u16(Buffer)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasLoadFloat16x8`

```
MLAS_FLOAT16X8
MlasLoadFloat16x8(const _mlas_fp16_* Buffer) { return vreinterpretq_f16_u16(vld1q_u16(Buffer)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMaximumFloat16x4`

```
MLAS_FLOAT16X4
MlasMaximumFloat16x4(MLAS_FLOAT16X4 Vector1, MLAS_FLOAT16X4 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMaximumFloat16x8`

```
MLAS_FLOAT16X8
MlasMaximumFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMinimumFloat16x4`

```
MLAS_FLOAT16X4
MlasMinimumFloat16x4(MLAS_FLOAT16X4 Vector1, MLAS_FLOAT16X4 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMinimumFloat16x8`

```
MLAS_FLOAT16X8
MlasMinimumFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMultiplyAddFloat16x4`

```
MLAS_FLOAT16X4
MlasMultiplyAddFloat16x4(MLAS_FLOAT16X4 Vector1, MLAS_FLOAT16X4 Vector2, MLAS_FLOAT16X4 Vector3)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMultiplyAddFloat16x8`

```
MLAS_FLOAT16X8
MlasMultiplyAddFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2, MLAS_FLOAT16X8 Vector3)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMultiplyFloat16x4`

```
MLAS_FLOAT16X4
MlasMultiplyFloat16x4(MLAS_FLOAT16X4 Vector1, MLAS_FLOAT16X4 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasMultiplyFloat16x8`

```
MLAS_FLOAT16X8
MlasMultiplyFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasOrFloat16x8`

```
MLAS_FLOAT16X8
MlasOrFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasReduceAddFloat16x8`

```
_mlas_fp16_
MlasReduceAddFloat16x8(MLAS_FLOAT16X8 Vector)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasReinterpretAsFloat16x8`

```
MLAS_FLOAT16X8
MlasReinterpretAsFloat16x8(MLAS_INT32X4 Vector) { return vreinterpretq_f16_s32(Vector); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasStoreFloat16x4`

```
void
MlasStoreFloat16x4(_mlas_fp16_* Buffer, MLAS_FLOAT16X4 Vector)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasStoreFloat16x8`

```
void
MlasStoreFloat16x8(_mlas_fp16_* Buffer, MLAS_FLOAT16X8 Vector)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasStoreLaneFloat16x8`

```
MLAS_FORCEINLINE void
MlasStoreLaneFloat16x8(_mlas_fp16_* Buffer, MLAS_FLOAT16X8 Vector)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasStorePartialFloat16x4`

```
void
MlasStorePartialFloat16x4(_mlas_fp16_* Buffer, MLAS_FLOAT16X4 Vector, size_t len)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasSubtractFloat16x4`

```
MLAS_FLOAT16X4
MlasSubtractFloat16x4(MLAS_FLOAT16X4 Vector1, MLAS_FLOAT16X4 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasSubtractFloat16x8`

```
MLAS_FLOAT16X8
MlasSubtractFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasToLowHalfFloat16x4`

```
MLAS_FORCEINLINE MLAS_FLOAT16X4
MlasToLowHalfFloat16x4(MLAS_FLOAT16X8 V)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasXorFloat16x8`

```
MLAS_FLOAT16X8
MlasXorFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasZeroFloat16x4`

```
MLAS_FLOAT16X4
MlasZeroFloat16x4(void) { return vreinterpret_f16_f32(vdup_n_f32(0.0f)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `MlasZeroFloat16x8`

```
MLAS_FLOAT16X8
MlasZeroFloat16x8(void) { return vreinterpretq_f16_f32(vdupq_n_f32(0.0f)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](fp16_common_h_docs.md)

### `mlas_float16`

```

#include "mlas_float16.h"
#include "mlasi.h"
```

[↑ Back to docs](fp16_common_h_docs.md)

### `mlasi`

```
#include "mlas_float16.h"
#include "mlasi.h"

```

[↑ Back to docs](fp16_common_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](fp16_common_h_docs.md)

### `nothing`

```
{
    // vget_low should be compiled to nothing
    return vget_low_f16(V);
```

[↑ Back to docs](fp16_common_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](fp16_common_h_docs.md)

### `ones`

```
MLAS_FLOAT16X8
MlasBitwiseSelectFloat16x8(MLAS_UINT16X8 select, MLAS_FLOAT16X8 ones, MLAS_FLOAT16X8 zeros)
{
```

[↑ Back to docs](fp16_common_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](fp16_common_h_docs.md)

### `processing`

```

    Intrinsic and inline functions for fp16 processing.

```

[↑ Back to docs](fp16_common_h_docs.md)


## R

### `reinterpret_cast`

```
    if ((len & 2) != 0) {
        vst1_lane_f32(reinterpret_cast<float*>(Buffer), vreinterpret_f32_f16(Vector), 0);
        Vector = vreinterpret_f16_...
```

[↑ Back to docs](fp16_common_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `return`

```
MLAS_FLOAT16X8
MlasReinterpretAsFloat16x8(MLAS_INT32X4 Vector) { return vreinterpretq_f16_s32(Vector); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](fp16_common_h_docs.md)


## S

### `Scalar2`

```
void
MlasMultiplyAddFloat16x8(MLAS_FLOAT16X8 Vector1, _mlas_fp16_ Scalar2, MLAS_FLOAT16X8 Vector3)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `Scalar3`

```
void
MlasMultiplyAddFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2, _mlas_fp16_ Scalar3)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `Selection`

```
MLAS_FLOAT16X8
MlasBlendFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2, MLAS_FLOAT16X8 Selection)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `select`

```
MLAS_FLOAT16X8
MlasBitwiseSelectFloat16x8(MLAS_UINT16X8 select, MLAS_FLOAT16X8 ones, MLAS_FLOAT16X8 zeros)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `should`

```
{
    // vget_low should be compiled to nothing
    return vget_low_f16(V);
```

[↑ Back to docs](fp16_common_h_docs.md)

### `size_t`

```
void
MlasStorePartialFloat16x4(_mlas_fp16_* Buffer, MLAS_FLOAT16X4 Vector, size_t len)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `supported`

```

#endif  // fp16 vector intrinsic supported

```

[↑ Back to docs](fp16_common_h_docs.md)


## T

### `TODO`

```

// TODO!! Add intel fp16 implementations

```

[↑ Back to docs](fp16_common_h_docs.md)

### `template`

```

template <unsigned Lane>
MLAS_FORCEINLINE void
```

[↑ Back to docs](fp16_common_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `typedef`

```

typedef float16x8_t MLAS_FLOAT16X8;
typedef float16x4_t MLAS_FLOAT16X4;
```

[↑ Back to docs](fp16_common_h_docs.md)


## U

### `UpperRange`

```
MLAS_FLOAT16X8
MlasClampFloat16x8(MLAS_FLOAT16X8 Value, _mlas_fp16_ LowerRange, _mlas_fp16_ UpperRange)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `uint16x4_t`

```
typedef uint16x8_t MLAS_UINT16X8;
typedef uint16x4_t MLAS_UINT16X4;

```

[↑ Back to docs](fp16_common_h_docs.md)

### `uint16x8_t`

```
typedef float16x4_t MLAS_FLOAT16X4;
typedef uint16x8_t MLAS_UINT16X8;
typedef uint16x4_t MLAS_UINT16X4;
```

[↑ Back to docs](fp16_common_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](fp16_common_h_docs.md)

### `unsigned`

```

template <unsigned Lane>
MLAS_FORCEINLINE void
```

[↑ Back to docs](fp16_common_h_docs.md)


## V

### `Value`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(_mlas_fp16_ Value) { return vreinterpretq_f16_p16(vdupq_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `Vector`

```
MLAS_FLOAT16X8
MlasReinterpretAsFloat16x8(MLAS_INT32X4 Vector) { return vreinterpretq_f16_s32(Vector); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `Vector1`

```
MLAS_FLOAT16X8
MlasAddFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `Vector2`

```
MLAS_FLOAT16X8
MlasAddFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `Vector3`

```
MLAS_FLOAT16X8
MlasMultiplyAddFloat16x8(MLAS_FLOAT16X8 Vector1, MLAS_FLOAT16X8 Vector2, MLAS_FLOAT16X8 Vector3)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `VectorNot`

```
MLAS_FLOAT16X8
MlasAndNotFloat16x8(MLAS_FLOAT16X8 VectorNot, MLAS_FLOAT16X8 Vector)
{
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vadd_f16`

```
{
    return vadd_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vaddq_f16`

```
{
    return vaddq_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vandq_s32`

```
{
    return vreinterpretq_f16_s32(vandq_s32(vmvnq_s32(vreinterpretq_s32_f16(VectorNot)), vreinterpretq_s32_f16(Vector)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vandq_s64`

```
{
    return vreinterpretq_f16_s64(vandq_s64(vreinterpretq_s64_f16(Vector1), vreinterpretq_s64_f16(Vector2)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vbsl_f16`

```
{
    return vbsl_f16(select, ones, zeros);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vbslq_f16`

```
{
    return vbslq_f16(select, ones, zeros);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vcgtq_f16`

```
{
    return vreinterpretq_f16_u16(vcgtq_f16(Vector1, Vector2));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vcle_f16`

```
{
    return vcle_f16(left, right);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vcleq_f16`

```
{
    return vcleq_f16(left, right);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vdiv_f16`

```
{
    return vdiv_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vdivq_f16`

```
{
    return vdivq_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vdup_lane_f32`

```
        vst1_lane_f32(reinterpret_cast<float*>(Buffer), vreinterpret_f32_f16(Vector), 0);
        Vector = vreinterpret_f16_f32(vdup_lane_f32(vreinter...
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vdup_n_f32`

```
MLAS_FLOAT16X4
MlasZeroFloat16x4(void) { return vreinterpret_f16_f32(vdup_n_f32(0.0f)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vdup_n_p16`

```
MLAS_FLOAT16X4
MlasBroadcastFloat16x4(_mlas_fp16_ Value) { return vreinterpret_f16_p16(vdup_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vdupq_n_f32`

```
MLAS_FLOAT16X8
MlasZeroFloat16x8(void) { return vreinterpretq_f16_f32(vdupq_n_f32(0.0f)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vdupq_n_p16`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(_mlas_fp16_ Value) { return vreinterpretq_f16_p16(vdupq_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vector`

```

#endif  // fp16 vector intrinsic supported

```

[↑ Back to docs](fp16_common_h_docs.md)

### `veorq_s32`

```
{
    return vreinterpretq_f16_s32(veorq_s32(vreinterpretq_s32_f16(Vector1), vreinterpretq_s32_f16(Vector2)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vfma_f16`

```
{
    return vfma_f16(Vector3, Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vfmaq_f16`

```
{
    return vfmaq_f16(Vector3, Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vget_low`

```
{
    // vget_low should be compiled to nothing
    return vget_low_f16(V);
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vget_low_f16`

```
    // vget_low should be compiled to nothing
    return vget_low_f16(V);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vgetq_lane_u16`

```
    Vector = vpaddq_f16(Vector, Vector);
    return vgetq_lane_u16(vreinterpretq_u16_f16(Vector), 0);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vld1_dup_u16`

```
MLAS_FLOAT16X4
MlasBroadcastFloat16x4(const _mlas_fp16_* Value) { return vreinterpret_f16_u16(vld1_dup_u16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vld1_u16`

```
MLAS_FLOAT16X4
MlasLoadFloat16x4(const _mlas_fp16_* Buffer) { return vreinterpret_f16_u16(vld1_u16(Buffer)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vld1q_dup_u16`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(const _mlas_fp16_* Value) { return vreinterpretq_f16_u16(vld1q_dup_u16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vld1q_u16`

```
MLAS_FLOAT16X8
MlasLoadFloat16x8(const _mlas_fp16_* Buffer) { return vreinterpretq_f16_u16(vld1q_u16(Buffer)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vmax_f16`

```
{
    return vmax_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vmaxq_f16`

```
{
    return vmaxq_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vmin_f16`

```
{
    return vmin_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vminq_f16`

```
{
    return vminq_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vmul_f16`

```
{
    return vmul_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vmulq_f16`

```
{
    return vmulq_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vmvnq_s32`

```
{
    return vreinterpretq_f16_s32(vandq_s32(vmvnq_s32(vreinterpretq_s32_f16(VectorNot)), vreinterpretq_s32_f16(Vector)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `void`

```
MLAS_FLOAT16X8
MlasZeroFloat16x8(void) { return vreinterpretq_f16_f32(vdupq_n_f32(0.0f)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vorrq_s64`

```
{
    return vreinterpretq_f16_s64(vorrq_s64(vreinterpretq_s64_f16(Vector1), vreinterpretq_s64_f16(Vector2)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vpaddq_f16`

```
{
    Vector = vpaddq_f16(Vector, Vector);
    Vector = vpaddq_f16(Vector, Vector);
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpret_f16_f32`

```
MLAS_FLOAT16X4
MlasZeroFloat16x4(void) { return vreinterpret_f16_f32(vdup_n_f32(0.0f)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpret_f16_p16`

```
MLAS_FLOAT16X4
MlasBroadcastFloat16x4(_mlas_fp16_ Value) { return vreinterpret_f16_p16(vdup_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpret_f16_u16`

```
MLAS_FLOAT16X4
MlasBroadcastFloat16x4(const _mlas_fp16_* Value) { return vreinterpret_f16_u16(vld1_dup_u16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpret_f32_f16`

```
    if ((len & 2) != 0) {
        vst1_lane_f32(reinterpret_cast<float*>(Buffer), vreinterpret_f32_f16(Vector), 0);
        Vector = vreinterpret_f16_...
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpret_u16_f16`

```
{
    vst1_u16(Buffer, vreinterpret_u16_f16(Vector));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_f16_f32`

```
MLAS_FLOAT16X8
MlasZeroFloat16x8(void) { return vreinterpretq_f16_f32(vdupq_n_f32(0.0f)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_f16_p16`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(_mlas_fp16_ Value) { return vreinterpretq_f16_p16(vdupq_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_f16_s32`

```
MLAS_FLOAT16X8
MlasReinterpretAsFloat16x8(MLAS_INT32X4 Vector) { return vreinterpretq_f16_s32(Vector); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_f16_s64`

```
{
    return vreinterpretq_f16_s64(vandq_s64(vreinterpretq_s64_f16(Vector1), vreinterpretq_s64_f16(Vector2)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_f16_u16`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(const _mlas_fp16_* Value) { return vreinterpretq_f16_u16(vld1q_dup_u16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_s32_f16`

```
{
    return vreinterpretq_f16_s32(vandq_s32(vmvnq_s32(vreinterpretq_s32_f16(VectorNot)), vreinterpretq_s32_f16(Vector)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_s64_f16`

```
{
    return vreinterpretq_f16_s64(vandq_s64(vreinterpretq_s64_f16(Vector1), vreinterpretq_s64_f16(Vector2)));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vreinterpretq_u16_f16`

```
{
    vst1q_u16(Buffer, vreinterpretq_u16_f16(Vector));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vst1_lane_f32`

```
    if ((len & 2) != 0) {
        vst1_lane_f32(reinterpret_cast<float*>(Buffer), vreinterpret_f32_f16(Vector), 0);
        Vector = vreinterpret_f16_...
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vst1_lane_u16`

```
    if ((len & 1) != 0) {
        vst1_lane_u16(Buffer, vreinterpret_u16_f16(Vector), 0);
    }
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vst1_u16`

```
{
    vst1_u16(Buffer, vreinterpret_u16_f16(Vector));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vst1q_lane_u16`

```
{
    vst1q_lane_u16(Buffer, vreinterpretq_u16_f16(Vector), Lane);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vst1q_u16`

```
{
    vst1q_u16(Buffer, vreinterpretq_u16_f16(Vector));
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vsub_f16`

```
{
    return vsub_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)

### `vsubq_f16`

```
{
    return vsubq_f16(Vector1, Vector2);
}
```

[↑ Back to docs](fp16_common_h_docs.md)


## Z

### `zeros`

```
MLAS_FLOAT16X8
MlasBitwiseSelectFloat16x8(MLAS_UINT16X8 select, MLAS_FLOAT16X8 ones, MLAS_FLOAT16X8 zeros)
{
```

[↑ Back to docs](fp16_common_h_docs.md)


## _

### `_mlas_fp16_`

```
MLAS_FLOAT16X8
MlasBroadcastFloat16x8(_mlas_fp16_ Value) { return vreinterpretq_f16_p16(vdupq_n_p16(Value)); }

```

[↑ Back to docs](fp16_common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
