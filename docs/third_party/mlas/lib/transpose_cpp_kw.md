# Keywords Index: transpose.cpp

**Source:** `third_party/mlas/lib/transpose.cpp`
**Total Keywords:** 126

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `a10`

```
    __vector unsigned char a9 = vec_vsx_ld(0, &Input[InputStride * 9]);
    __vector unsigned char a10 = vec_vsx_ld(0, &Input[InputStride * 10]);
    ...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `a11`

```
    __vector unsigned char a10 = vec_vsx_ld(0, &Input[InputStride * 10]);
    __vector unsigned char a11 = vec_vsx_ld(0, &Input[InputStride * 11]);
  ...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `a12`

```
    __vector unsigned char a11 = vec_vsx_ld(0, &Input[InputStride * 11]);
    __vector unsigned char a12 = vec_vsx_ld(0, &Input[InputStride * 12]);
  ...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `a13`

```
    __vector unsigned char a12 = vec_vsx_ld(0, &Input[InputStride * 12]);
    __vector unsigned char a13 = vec_vsx_ld(0, &Input[InputStride * 13]);
  ...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `a14`

```
    __vector unsigned char a13 = vec_vsx_ld(0, &Input[InputStride * 13]);
    __vector unsigned char a14 = vec_vsx_ld(0, &Input[InputStride * 14]);
  ...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `a15`

```
    __vector unsigned char a14 = vec_vsx_ld(0, &Input[InputStride * 14]);
    __vector unsigned char a15 = vec_vsx_ld(0, &Input[InputStride * 15]);

```

[↑ Back to docs](transpose_cpp_docs.md)

### `and`

```

    M - Supplies the number of rows for the input matrix and the number of
        columns for the output matrix.
```

[↑ Back to docs](transpose_cpp_docs.md)


## B

### `buffer`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](transpose_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `char`

```
{
    __vector unsigned char a0 = vec_vsx_ld(0, Input);
    __vector unsigned char a1 = vec_vsx_ld(0, &Input[InputStride]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `columns`

```

    This routine transposes the input matrix (M rows by N columns) to the
    output matrix (N rows by M columns).
```

[↑ Back to docs](transpose_cpp_docs.md)

### `const`

```
MlasTranspose4x4Block(
    const uint32_t* Input,
    size_t InputStride,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `cpp`

```

    transpose.cpp

```

[↑ Back to docs](transpose_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `defined`

```

#if defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](transpose_cpp_docs.md)


## E

### `ElementType`

```

template<typename ElementType>
MLAS_FORCEINLINE
```

[↑ Back to docs](transpose_cpp_docs.md)

### `elements`

```
    //
    // Transpose elements from the input matrix to the output matrix 4 columns
    // at a time.
```

[↑ Back to docs](transpose_cpp_docs.md)

### `elif`

```

#elif defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](transpose_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](transpose_cpp_docs.md)


## F

### `float`

```
MlasTranspose(
    const float* Input,
    float* Output,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `for`

```

    M - Supplies the number of rows for the input matrix and the number of
        columns for the output matrix.
```

[↑ Back to docs](transpose_cpp_docs.md)

### `from`

```
    //
    // Transpose elements from the input matrix to the output matrix 4 columns
    // at a time.
```

[↑ Back to docs](transpose_cpp_docs.md)


## I

### `Input`

```
MlasTranspose4x4Block(
    const uint32_t* Input,
    size_t InputStride,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `InputStride`

```
    const uint32_t* Input,
    size_t InputStride,
    uint32_t* Output,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `implements`

```

    This module implements the transpose operation.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](transpose_cpp_docs.md)

### `input`

```

    This routine transposes the input matrix (M rows by N columns) to the
    output matrix (N rows by M columns).
```

[↑ Back to docs](transpose_cpp_docs.md)

### `int`

```
MlasTranspose4x4Block(
    const uint32_t* Input,
    size_t InputStride,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `int8_t`

```
MlasTranspose8x8Block(
    const uint8_t* Input,
    size_t InputStride,
```

[↑ Back to docs](transpose_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](transpose_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasTranspose(
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```

#elif defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](transpose_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```

#elif defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](transpose_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```

#if defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](transpose_cpp_docs.md)

### `MLAS_TARGET_POWER`

```

#elif defined(MLAS_TARGET_POWER)

```

[↑ Back to docs](transpose_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `MlasTranspose`

```
void
MlasTranspose4x4Block(
    const uint32_t* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MlasTranspose16x16Block`

```
void
MlasTranspose16x16Block(
    const uint8_t* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MlasTranspose16xNVector`

```
void
MlasTranspose16xNVector(
    const ElementType* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MlasTranspose4x4Block`

```
void
MlasTranspose4x4Block(
    const uint32_t* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MlasTranspose4xNVector`

```
void
MlasTranspose4xNVector(
    const ElementType* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MlasTranspose8x8Block`

```
void
MlasTranspose8x8Block(
    const uint8_t* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `MlasTranspose8xNVector`

```
void
MlasTranspose8xNVector(
    const ElementType* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `matrix`

```

    This routine transposes the input matrix (M rows by N columns) to the
    output matrix (N rows by M columns).
```

[↑ Back to docs](transpose_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](transpose_cpp_docs.md)

### `module`

```

    This module implements the transpose operation.

```

[↑ Back to docs](transpose_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `number`

```

    M - Supplies the number of rows for the input matrix and the number of
        columns for the output matrix.
```

[↑ Back to docs](transpose_cpp_docs.md)


## O

### `Output`

```
    size_t InputStride,
    uint32_t* Output,
    size_t OutputStride
```

[↑ Back to docs](transpose_cpp_docs.md)

### `OutputStride`

```
    uint32_t* Output,
    size_t OutputStride
    )
```

[↑ Back to docs](transpose_cpp_docs.md)

### `operation`

```

    This module implements the transpose operation.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `output`

```
    This routine transposes the input matrix (M rows by N columns) to the
    output matrix (N rows by M columns).

```

[↑ Back to docs](transpose_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `reinterpret_cast`

```
    __vector unsigned char b7 = vec_mergeh(a14, a15);
    __vector unsigned char c0 = reinterpret_cast<__vector unsigned char>(vec_mergeh(reinterpret_...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `remaining`

```
    // Transpose elements from the input matrix to the output matrix for the
    // remaining columns.
    //
```

[↑ Back to docs](transpose_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `routine`

```

    This routine transposes the input matrix (M rows by N columns) to the
    output matrix (N rows by M columns).
```

[↑ Back to docs](transpose_cpp_docs.md)

### `rows`

```

    This routine transposes the input matrix (M rows by N columns) to the
    output matrix (N rows by M columns).
```

[↑ Back to docs](transpose_cpp_docs.md)


## S

### `Supplies`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `short`

```
    __vector unsigned char b7 = vec_mergeh(a14, a15);
    __vector unsigned char c0 = reinterpret_cast<__vector unsigned char>(vec_mergeh(reinterpret_...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `size_t`

```
    const uint32_t* Input,
    size_t InputStride,
    uint32_t* Output,
```

[↑ Back to docs](transpose_cpp_docs.md)


## T

### `This`

```

    This module implements the transpose operation.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `Transpose`

```
void
MlasTranspose4x4Block(
    const uint32_t* Input,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `template`

```

template<typename ElementType>
MLAS_FORCEINLINE
```

[↑ Back to docs](transpose_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `time`

```
    // Transpose elements from the input matrix to the output matrix 4 columns
    // at a time.
    //
```

[↑ Back to docs](transpose_cpp_docs.md)

### `transpose`

```

    transpose.cpp

```

[↑ Back to docs](transpose_cpp_docs.md)

### `transposes`

```

    This routine transposes the input matrix (M rows by N columns) to the
    output matrix (N rows by M columns).
```

[↑ Back to docs](transpose_cpp_docs.md)

### `typename`

```

template<typename ElementType>
MLAS_FORCEINLINE
```

[↑ Back to docs](transpose_cpp_docs.md)


## U

### `uint16_t`

```
MlasTranspose4x4Block(
    const uint16_t* Input,
    size_t InputStride,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint16x4_t`

```
{
    uint16x4_t a0 = vld1_u16(&Input[InputStride * 0]);
    uint16x4_t a1 = vld1_u16(&Input[InputStride * 1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint16x4x2_t`

```

    uint16x4x2_t b0 = vzip_u16(a0, a2);
    uint16x4x2_t b1 = vzip_u16(a1, a3);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint32_t`

```
MlasTranspose4x4Block(
    const uint32_t* Input,
    size_t InputStride,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint32x2x2_t`

```

    uint32x2x2_t d0 = vzip_u32(vreinterpret_u32_u16(c0.val[0]), vreinterpret_u32_u16(c2.val[0]));
    uint32x2x2_t d1 = vzip_u32(vreinterpret_u32_u16...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint32x4_t`

```
{
    uint32x4_t a0 = vld1q_u32(&Input[InputStride * 0]);
    uint32x4_t a1 = vld1q_u32(&Input[InputStride * 1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint32x4x2_t`

```

    uint32x4x2_t b0 = vzipq_u32(a0, a2);
    uint32x4x2_t b1 = vzipq_u32(a1, a3);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint8_t`

```
MlasTranspose8x8Block(
    const uint8_t* Input,
    size_t InputStride,
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint8x8_t`

```
{
    uint8x8_t a0 = vld1_u8(&Input[InputStride * 0]);
    uint8x8_t a1 = vld1_u8(&Input[InputStride * 1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `uint8x8x2_t`

```
    uint8x8_t a1 = vld1_u8(&Input[InputStride * 1]);
    uint8x8x2_t b0 = vzip_u8(a0, a1);

```

[↑ Back to docs](transpose_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](transpose_cpp_docs.md)

### `unsigned`

```
{
    __vector unsigned int a0 = vec_vsx_ld(0, Input);
    __vector unsigned int a1 = vec_vsx_ld(0, &Input[InputStride]);
```

[↑ Back to docs](transpose_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](transpose_cpp_docs.md)

### `val`

```

    uint32x4x2_t c0 = vzipq_u32(b0.val[0], b1.val[0]);
    uint32x4x2_t c1 = vzipq_u32(b0.val[1], b1.val[1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vec_mergeh`

```

    __vector unsigned int b0 = vec_mergeh(a0, a1);
    __vector unsigned int b1 = vec_mergeh(a2, a3);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vec_mergel`

```
    __vector unsigned int b1 = vec_mergeh(a2, a3);
    __vector unsigned int b2 = vec_mergel(a0, a1);
    __vector unsigned int b3 = vec_mergel(a2, a3...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vec_vsx_ld`

```
{
    __vector unsigned int a0 = vec_vsx_ld(0, Input);
    __vector unsigned int a1 = vec_vsx_ld(0, &Input[InputStride]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vec_vsx_st`

```

    vec_vsx_st(c0, 0, Output);
    vec_vsx_st(c1, 0, &Output[OutputStride]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vec_xxpermdi`

```

    __vector unsigned int c0 = vec_xxpermdi(b0, b1, 0);
    __vector unsigned int c1 = vec_xxpermdi(b0, b1, 3);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vld1_u16`

```
{
    uint16x4_t a0 = vld1_u16(&Input[InputStride * 0]);
    uint16x4_t a1 = vld1_u16(&Input[InputStride * 1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vld1_u8`

```
{
    uint8x8_t a0 = vld1_u8(&Input[InputStride * 0]);
    uint8x8_t a1 = vld1_u8(&Input[InputStride * 1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vld1q_u32`

```
{
    uint32x4_t a0 = vld1q_u32(&Input[InputStride * 0]);
    uint32x4_t a1 = vld1q_u32(&Input[InputStride * 1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
MlasTranspose4x4Block(
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vreinterpret_u16_u8`

```

    uint16x4x2_t c0 = vzip_u16(vreinterpret_u16_u8(b0.val[0]), vreinterpret_u16_u8(b1.val[0]));
    uint16x4x2_t c1 = vzip_u16(vreinterpret_u16_u8(b0...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vreinterpret_u32_u16`

```

    uint32x2x2_t d0 = vzip_u32(vreinterpret_u32_u16(c0.val[0]), vreinterpret_u32_u16(c2.val[0]));
    uint32x2x2_t d1 = vzip_u32(vreinterpret_u32_u16...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vreinterpret_u8_u32`

```

    vst1_u8(&Output[OutputStride * 0], vreinterpret_u8_u32(d0.val[0]));
    vst1_u8(&Output[OutputStride * 1], vreinterpret_u8_u32(d0.val[1]));
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vst1_u16`

```

    vst1_u16(&Output[OutputStride * 0], c0.val[0]);
    vst1_u16(&Output[OutputStride * 1], c0.val[1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vst1_u8`

```

    vst1_u8(&Output[OutputStride * 0], vreinterpret_u8_u32(d0.val[0]));
    vst1_u8(&Output[OutputStride * 1], vreinterpret_u8_u32(d0.val[1]));
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vst1q_u32`

```

    vst1q_u32(&Output[OutputStride * 0], c0.val[0]);
    vst1q_u32(&Output[OutputStride * 1], c0.val[1]);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vzip_u16`

```

    uint16x4x2_t b0 = vzip_u16(a0, a2);
    uint16x4x2_t b1 = vzip_u16(a1, a3);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vzip_u32`

```

    uint32x2x2_t d0 = vzip_u32(vreinterpret_u32_u16(c0.val[0]), vreinterpret_u32_u16(c2.val[0]));
    uint32x2x2_t d1 = vzip_u32(vreinterpret_u32_u16...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `vzip_u8`

```
    uint8x8_t a1 = vld1_u8(&Input[InputStride * 1]);
    uint8x8x2_t b0 = vzip_u8(a0, a1);

```

[↑ Back to docs](transpose_cpp_docs.md)

### `vzipq_u32`

```

    uint32x4x2_t b0 = vzipq_u32(a0, a2);
    uint32x4x2_t b1 = vzipq_u32(a1, a3);
```

[↑ Back to docs](transpose_cpp_docs.md)


## W

### `while`

```

    while (n >= 4) {

```

[↑ Back to docs](transpose_cpp_docs.md)


## _

### `__m128i`

```
{
    __m128i a0 = _mm_loadu_si128((const __m128i*)&Input[InputStride * 0]);
    __m128i a1 = _mm_loadu_si128((const __m128i*)&Input[InputStride * 1])...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_castsi128_ps`

```

    _mm_storel_pi((__m64*)&Output[OutputStride * 0], _mm_castsi128_ps(c0));
    _mm_storeh_pi((__m64*)&Output[OutputStride * 1], _mm_castsi128_ps(c0)...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_loadl_epi64`

```
{
    __m128i a0 = _mm_loadl_epi64((const __m128i*)&Input[InputStride * 0]);
    __m128i a1 = _mm_loadl_epi64((const __m128i*)&Input[InputStride * 1])...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_loadu_si128`

```
{
    __m128i a0 = _mm_loadu_si128((const __m128i*)&Input[InputStride * 0]);
    __m128i a1 = _mm_loadu_si128((const __m128i*)&Input[InputStride * 1])...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_storeh_pi`

```
    _mm_storel_pi((__m64*)&Output[OutputStride * 0], _mm_castsi128_ps(c0));
    _mm_storeh_pi((__m64*)&Output[OutputStride * 1], _mm_castsi128_ps(c0))...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_storel_pi`

```

    _mm_storel_pi((__m64*)&Output[OutputStride * 0], _mm_castsi128_ps(c0));
    _mm_storeh_pi((__m64*)&Output[OutputStride * 1], _mm_castsi128_ps(c0)...
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_storeu_si128`

```

    _mm_storeu_si128((__m128i*)&Output[OutputStride * 0], c0);
    _mm_storeu_si128((__m128i*)&Output[OutputStride * 1], c1);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_unpackhi_epi16`

```
    __m128i c0 = _mm_unpacklo_epi16(b0, b1);
    __m128i c1 = _mm_unpackhi_epi16(b0, b1);

```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_unpackhi_epi32`

```
    __m128i b0 = _mm_unpacklo_epi32(a0, a2);
    __m128i b1 = _mm_unpackhi_epi32(a0, a2);
    __m128i b2 = _mm_unpacklo_epi32(a1, a3);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_unpacklo_epi16`

```

    __m128i b0 = _mm_unpacklo_epi16(a0, a2);
    __m128i b1 = _mm_unpacklo_epi16(a1, a3);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_unpacklo_epi32`

```

    __m128i b0 = _mm_unpacklo_epi32(a0, a2);
    __m128i b1 = _mm_unpackhi_epi32(a0, a2);
```

[↑ Back to docs](transpose_cpp_docs.md)

### `_mm_unpacklo_epi8`

```
    __m128i a1 = _mm_loadl_epi64((const __m128i*)&Input[InputStride * 1]);
    __m128i b0 = _mm_unpacklo_epi8(a0, a1);

```

[↑ Back to docs](transpose_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
