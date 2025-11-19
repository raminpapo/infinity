# Keywords Index: qlmul.cpp

**Source:** `third_party/mlas/lib/qlmul.cpp`
**Total Keywords:** 222

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ab_hi`

```
    const auto ab_lo = _mm_mullo_epi16(va_s16x8, vb_s16x8);
    const auto ab_hi = _mm_mulhi_epi16(va_s16x8, vb_s16x8);
    auto r_lo = _mm_unpacklo_e...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ab_lo`

```
{
    const auto ab_lo = _mm_mullo_epi16(va_s16x8, vb_s16x8);
    const auto ab_hi = _mm_mulhi_epi16(va_s16x8, vb_s16x8);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `and`

```
    vacc0_hi = vcvtnq_s32_f32(vacc0_hi_f32);
    // Pack and saturate.
    return vcombine_s16(vqmovn_s32(vacc0_lo), vqmovn_s32(vacc0_hi));
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `auto`

```
{
    auto HalfVector = IsLow ? SUI::vget_low_i8(Int8Vector) : SUI::vget_high_i8(Int8Vector);
    return SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(Half...
```

[↑ Back to docs](qlmul_cpp_docs.md)


## B

### `bool`

```

template <typename SUI, bool IsLow>
MLAS_FORCEINLINE
```

[↑ Back to docs](qlmul_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `class`

```

template <class DataType, bool IsLow>
MLAS_FORCEINLINE
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `combine_i8_s16`

```
        const int16x8_t vacc1 = MlasQLinearMulVectorS16(va1_s16x8, vb1_s16x8, VectorScaleRatio, VectorZeroPointC);
        typename SUI::i8x16_t vc = ...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `const`

```
MlasQLinearMulKernel(
    const DataType* InputA,
    float ScaleA,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `cpp`

```

    qlmul.cpp

```

[↑ Back to docs](qlmul_cpp_docs.md)


## D

### `DataType`

```

template<typename DataType, bool IsScalarB>
static
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `defined`

```

#if defined(MLAS_NEON64_INTRINSICS)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `documentation`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)


## E

### `Explicit`

```

// Explicit instantiation
template
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `elif`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `else`

```
            OutputC += 16;
        } else {
            SUI::vst1q_i8(TailDataA, vc);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `even`

```
    auto vacc0_hi_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(VectorScaleRatio, vcvtq_f32_s32(vacc0_hi)));
    // using rounding to nearst, ties to ev...
```

[↑ Back to docs](qlmul_cpp_docs.md)


## F

### `For`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `false`

```
        const int16x8_t va0_s16x8 = MlasExtendToS16Debias<SUI, /* IsLow = */ true>(VectorA0, VectorZeroPointA);
        const int16x8_t va1_s16x8 = Ml...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `float`

```
    int16x8_t vb_s16x8,
    float32x4_t VectorScaleRatio,
    float32x4_t VectorZeroPointC
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `float32x4_t`

```
    int16x8_t vb_s16x8,
    float32x4_t VectorScaleRatio,
    float32x4_t VectorZeroPointC
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `for`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `formula`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)


## G

### `GCC`

```

        // Suppress wrong GCC warnings
        MLAS_UNREFERENCED_PARAMETER(ValueAVector);
```

[↑ Back to docs](qlmul_cpp_docs.md)


## H

### `HalfVector`

```
{
    auto HalfVector = IsLow ? SUI::vget_low_i8(Int8Vector) : SUI::vget_high_i8(Int8Vector);
    return SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(Half...
```

[↑ Back to docs](qlmul_cpp_docs.md)


## I

### `Input`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `InputA`

```
MlasQLinearMulKernel(
    const DataType* InputA,
    float ScaleA,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `InputB`

```
    int32_t ZeroPointA,
    const DataType* InputB,
    float ScaleB,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Int8Vector`

```
MlasExtendToS16Debias(
    typename SUI::i8x16_t Int8Vector,
    typename SUI::i8x8_t VectorBias
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `IntegerAVector`

```
    while (N >= 4) {
        __vector int32_t IntegerAVector {InputA[0], InputA[1], InputA[2], InputA[3]};
        auto IntegerVector = vec_sub(Intege...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `IntegerBVector`

```
        if (!IsScalarB) {
            __vector int32_t IntegerBVector {InputB[0], InputB[1], InputB[2], InputB[3]};
            IntegerVector = vec_su...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `IntegerValueCVector`

```

        auto IntegerValueCVector = vec_signed(ValueCVector);
        OutputC[0] = (DataType) IntegerValueCVector[0];
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `IntegerVector`

```
        __vector int32_t IntegerAVector {InputA[0], InputA[1], InputA[2], InputA[3]};
        auto IntegerVector = vec_sub(IntegerAVector, ZeroPointAV...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `IsLow`

```

template <typename SUI, bool IsLow>
MLAS_FORCEINLINE
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `IsScalarB`

```

template<typename DataType, bool IsScalarB>
static
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `i8x16_t`

```
MlasExtendToS16Debias(
    typename SUI::i8x16_t Int8Vector,
    typename SUI::i8x8_t VectorBias
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `i8x8_t`

```
    typename SUI::i8x16_t Int8Vector,
    typename SUI::i8x8_t VectorBias
    )
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `implementation`

```

// Pure C++ implementation.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `implements`

```

    This module implements routines to quantize linear mul.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `include`

```

#include "qladd.h"

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `instantiation`

```

// Explicit instantiation
template
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `int`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `int16_t`

```
{
    const auto VectorZeroPointA = _mm_set1_epi16((int16_t)ZeroPointA);
    const auto VectorZeroPointB = _mm_set1_epi16((int16_t)ZeroPointB);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `int16x8_t`

```
static
int16x8_t
MlasExtendToS16Debias(
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `int32_t`

```
    float ScaleA,
    int32_t ZeroPointA,
    const DataType* InputB,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `int32x4_t`

```
{
    int32x4_t vacc0_lo = vmull_s16(vget_low_s16(va_s16x8), vget_low_s16(vb_s16x8));
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `int8_t`

```
        if (N < 16) {
            MlasCopyTailBytes((uint8_t*)TailDataA, (const uint8_t*)InputA, N);
            InputA = (const DataType*)TailDataA;
```

[↑ Back to docs](qlmul_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `linear`

```

    This module implements routines to quantize linear mul.

```

[↑ Back to docs](qlmul_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasQLinearMul(
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template <typename SUI, bool IsLow>
MLAS_FORCEINLINE
static
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_INT32X4`

```

        const auto va_i8x16 = _mm_loadu_si128((const MLAS_INT32X4*)InputA);
        InputA += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```

#elif defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_NEON64_INTRINSICS`

```

#if defined(MLAS_NEON64_INTRINSICS)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_SignedUnsignedIntOps`

```
{
    typedef MLAS_SignedUnsignedIntOps<DataType> SUI;

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(ZeroVector);
    return _mm_srai_epi16(_mm_unpacklo_epi8(Int8Vector, Int8Vector), 8);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MLAS_VSX_INTRINSICS`

```

#elif defined(MLAS_VSX_INTRINSICS)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MaximumValue`

```
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::numer...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MaximumVector`

```
    auto MinimumVector = vec_splats(MinimumValue);
    auto MaximumVector = vec_splats(MaximumValue);

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MinimumValue`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MinimumVector`

```

    auto MinimumVector = vec_splats(MinimumValue);
    auto MaximumVector = vec_splats(MaximumValue);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```
    const auto VectorZeroPointB = _mm_set1_epi16((int16_t)ZeroPointB);
    const auto VectorZeroPointC = MlasBroadcastFloat32x4((float)ZeroPointC);
  ...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasCopyTailBytes`

```
        if (N < 16) {
            MlasCopyTailBytes((uint8_t*)TailDataA, (const uint8_t*)InputA, N);
            InputA = (const DataType*)TailDataA;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasExtendToS16`

```
int16x8_t
MlasExtendToS16Debias(
    typename SUI::i8x16_t Int8Vector,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasExtendToS16Debias`

```
int16x8_t
MlasExtendToS16Debias(
    typename SUI::i8x16_t Int8Vector,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasPackS16_128`

```
        const auto vc_hi_s16x8 = MlasQLinearMulVectorS16(va_hi_s16x8, vb_hi_s16x8, VectorScaleRatio, VectorZeroPointC);
        auto vc = MlasPackS16_...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasQLinearMul`

```
int16x8_t
MlasQLinearMulVectorS16(
    int16x8_t va_s16x8,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasQLinearMulKernel`

```
void
MlasQLinearMulKernel(
    const DataType* InputA,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `MlasQLinearMulVectorS16`

```
int16x8_t
MlasQLinearMulVectorS16(
    int16x8_t va_s16x8,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `max`

```
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::numer...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `min`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `module`

```

    This module implements routines to quantize linear mul.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `mul`

```

    qlmul.cpp

```

[↑ Back to docs](qlmul_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `nearbyintf`

```

        *OutputC = (DataType)(int32_t)std::nearbyintf(ValueC + ZeroPointC);

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `nearst`

```
    auto vacc0_hi_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(VectorScaleRatio, vcvtq_f32_s32(vacc0_hi)));
    // using rounding to nearst, ties to ev...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `numeric_limits`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qlmul_cpp_docs.md)


## O

### `ONNX`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Output`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `OutputC`

```
    int32_t ZeroPointC,
    DataType* OutputC,
    size_t N
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `operator`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)


## P

### `Pack`

```
    vacc0_hi = vcvtnq_s32_f32(vacc0_hi_f32);
    // Pack and saturate.
    return vcombine_s16(vqmovn_s32(vacc0_lo), vqmovn_s32(vacc0_hi));
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Pure`

```

// Pure C++ implementation.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qlmul_cpp_docs.md)


## Q

### `qladd`

```

#include "qladd.h"

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `qlmul`

```

    qlmul.cpp

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `quantization`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `quantize`

```

    This module implements routines to quantize linear mul.

```

[↑ Back to docs](qlmul_cpp_docs.md)


## R

### `RoundToEven`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `r_hi`

```
    auto r_lo = _mm_unpacklo_epi16(ab_lo, ab_hi);
    auto r_hi = _mm_unpackhi_epi16(ab_lo, ab_hi);
    r_lo = _mm_cvtps_epi32(_mm_add_ps(_mm_mul_ps(_...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `r_lo`

```
    const auto ab_hi = _mm_mulhi_epi16(va_s16x8, vb_s16x8);
    auto r_lo = _mm_unpacklo_epi16(ab_lo, ab_hi);
    auto r_hi = _mm_unpackhi_epi16(ab_lo...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `return`

```
    auto HalfVector = IsLow ? SUI::vget_low_i8(Int8Vector) : SUI::vget_high_i8(Int8Vector);
    return SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(HalfVe...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `rounding`

```
    auto vacc0_hi_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(VectorScaleRatio, vcvtq_f32_s32(vacc0_hi)));
    // using rounding to nearst, ties to ev...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `routines`

```

    This module implements routines to quantize linear mul.

```

[↑ Back to docs](qlmul_cpp_docs.md)


## S

### `SUI`

```

template <typename SUI, bool IsLow>
MLAS_FORCEINLINE
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Saturate`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Scale`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ScaleA`

```
    const DataType* InputA,
    float ScaleA,
    int32_t ZeroPointA,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ScaleAVector`

```

    auto ScaleAVector = vec_splats(ScaleA);
    auto ScaleBVector = vec_splats(ScaleB);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ScaleB`

```
    const DataType* InputB,
    float ScaleB,
    int32_t ZeroPointB,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ScaleBVector`

```
    auto ScaleAVector = vec_splats(ScaleA);
    auto ScaleBVector = vec_splats(ScaleB);
    auto ScaleCVector = vec_splats(ScaleC);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ScaleC`

```
    int32_t ZeroPointB,
    float ScaleC,
    int32_t ZeroPointC,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ScaleCVector`

```
    auto ScaleBVector = vec_splats(ScaleB);
    auto ScaleCVector = vec_splats(ScaleC);

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `Suppress`

```

        // Suppress wrong GCC warnings
        MLAS_UNREFERENCED_PARAMETER(ValueAVector);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `saturate`

```
    vacc0_hi = vcvtnq_s32_f32(vacc0_hi_f32);
    // Pack and saturate.
    return vcombine_s16(vqmovn_s32(vacc0_lo), vqmovn_s32(vacc0_hi));
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `size_t`

```
    DataType* OutputC,
    size_t N
    )
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `specified`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `static`

```
MLAS_FORCEINLINE
static
int16x8_t
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `std`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qlmul_cpp_docs.md)


## T

### `TailDataA`

```

    typename SUI::T TailDataA[16] = { 0 };
    typename SUI::T TailDataB[16] = { 0 };
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `TailDataB`

```
    typename SUI::T TailDataA[16] = { 0 };
    typename SUI::T TailDataB[16] = { 0 };
    int16x8_t vb0_s16x8, vb1_s16x8;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `This`

```

    This module implements routines to quantize linear mul.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `template`

```

template <typename SUI, bool IsLow>
MLAS_FORCEINLINE
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ties`

```
    auto vacc0_hi_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(VectorScaleRatio, vcvtq_f32_s32(vacc0_hi)));
    // using rounding to nearst, ties to ev...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `tmp`

```
{
    __m128i tmp, tmp1;

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `tmp1`

```
{
    __m128i tmp, tmp1;

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `true`

```
        InputA += 16;
        const int16x8_t va0_s16x8 = MlasExtendToS16Debias<SUI, /* IsLow = */ true>(VectorA0, VectorZeroPointA);
        const in...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `typedef`

```
{
    typedef MLAS_SignedUnsignedIntOps<DataType> SUI;

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `typename`

```

template <typename SUI, bool IsLow>
MLAS_FORCEINLINE
```

[↑ Back to docs](qlmul_cpp_docs.md)


## U

### `uint8_t`

```
        if (N < 16) {
            MlasCopyTailBytes((uint8_t*)TailDataA, (const uint8_t*)InputA, N);
            InputA = (const DataType*)TailDataA;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `using`

```
    auto vacc0_hi_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(VectorScaleRatio, vcvtq_f32_s32(vacc0_hi)));
    // using rounding to nearst, ties to ev...
```

[↑ Back to docs](qlmul_cpp_docs.md)


## V

### `ValueA`

```
        auto IntegerVector = vec_sub(IntegerAVector, ZeroPointAVector);
        auto ValueAVector = vec_mul(ScaleAVector, vec_ctf(IntegerVector, 0));

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ValueAVector`

```
        auto IntegerVector = vec_sub(IntegerAVector, ZeroPointAVector);
        auto ValueAVector = vec_mul(ScaleAVector, vec_ctf(IntegerVector, 0));

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ValueB`

```

    float ValueB;
    __vector float ValueBVector;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ValueBVector`

```
    float ValueB;
    __vector float ValueBVector;

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ValueC`

```

        auto ValueCVector = vec_div(vec_mul(ValueAVector, ValueBVector), ScaleCVector);
        ValueCVector = vec_min(vec_max(ValueCVector, MinimumV...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ValueCVector`

```

        auto ValueCVector = vec_div(vec_mul(ValueAVector, ValueBVector), ScaleCVector);
        ValueCVector = vec_min(vec_max(ValueCVector, MinimumV...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `VectorA0`

```

        const typename SUI::i8x16_t VectorA0 = SUI::vld1q_i8(InputA);
        InputA += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `VectorB0`

```
    if (IsScalarB) {
        const typename SUI::i8x8_t VectorB0 = SUI::vmov_n_i8(*InputB);
        vb0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `VectorBias`

```
    typename SUI::i8x16_t Int8Vector,
    typename SUI::i8x8_t VectorBias
    )
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `VectorScaleRatio`

```
    int16x8_t vb_s16x8,
    float32x4_t VectorScaleRatio,
    float32x4_t VectorZeroPointC
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `VectorZeroPointA`

```
    const float32x4_t VectorScaleRatio = vmovq_n_f32(ScaleA * ScaleB / ScaleC);
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((Data...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `VectorZeroPointB`

```
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((DataType)ZeroPointA);
    const typename SUI::i8x8_t VectorZeroPointB = SUI::vmov_n_...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `VectorZeroPointC`

```
    float32x4_t VectorScaleRatio,
    float32x4_t VectorZeroPointC
    )
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `va0_s16x8`

```
        InputA += 16;
        const int16x8_t va0_s16x8 = MlasExtendToS16Debias<SUI, /* IsLow = */ true>(VectorA0, VectorZeroPointA);
        const in...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `va1_s16x8`

```
        const int16x8_t va0_s16x8 = MlasExtendToS16Debias<SUI, /* IsLow = */ true>(VectorA0, VectorZeroPointA);
        const int16x8_t va1_s16x8 = Ml...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `va_hi_s16x8`

```
        const auto va_lo_s16x8 = MlasExtendToS16Debias<DataType, true>(va_i8x16, ZeroVector, VectorZeroPointA);
        const auto va_hi_s16x8 = MlasE...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `va_i8x16`

```

        const auto va_i8x16 = _mm_loadu_si128((const MLAS_INT32X4*)InputA);
        InputA += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `va_lo_s16x8`

```
        InputA += 16;
        const auto va_lo_s16x8 = MlasExtendToS16Debias<DataType, true>(va_i8x16, ZeroVector, VectorZeroPointA);
        const au...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `va_s16x8`

```
MlasQLinearMulVectorS16(
    int16x8_t va_s16x8,
    int16x8_t vb_s16x8,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vacc0`

```
{
    int32x4_t vacc0_lo = vmull_s16(vget_low_s16(va_s16x8), vget_low_s16(vb_s16x8));
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vacc0_hi`

```
    int32x4_t vacc0_lo = vmull_s16(vget_low_s16(va_s16x8), vget_low_s16(vb_s16x8));
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget_h...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vacc0_hi_f32`

```
    auto vacc0_lo_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(VectorScaleRatio, vcvtq_f32_s32(vacc0_lo)));
    auto vacc0_hi_f32 = vaddq_f32(VectorZer...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vacc0_lo`

```
{
    int32x4_t vacc0_lo = vmull_s16(vget_low_s16(va_s16x8), vget_low_s16(vb_s16x8));
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vacc0_lo_f32`

```
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget_high_s16(vb_s16x8));
    auto vacc0_lo_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(Ve...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vacc1`

```
        const int16x8_t vacc0 = MlasQLinearMulVectorS16(va0_s16x8, vb0_s16x8, VectorScaleRatio, VectorZeroPointC);
        const int16x8_t vacc1 = Mla...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vaddq_f32`

```
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget_high_s16(vb_s16x8));
    auto vacc0_lo_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(Ve...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vb0_s16x8`

```
    typename SUI::T TailDataB[16] = { 0 };
    int16x8_t vb0_s16x8, vb1_s16x8;
    if (IsScalarB) {
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vb1_s16x8`

```
    typename SUI::T TailDataB[16] = { 0 };
    int16x8_t vb0_s16x8, vb1_s16x8;
    if (IsScalarB) {
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vb_hi_s16x8`

```
    uint8_t TailDataB[16] = { 0 };
    __m128i vb_lo_s16x8, vb_hi_s16x8;

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vb_i8x16`

```
        if (!IsScalarB) {
            const auto vb_i8x16 = _mm_loadu_si128((const MLAS_INT32X4*)InputB);
            InputB += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vb_lo_s16x8`

```
    uint8_t TailDataB[16] = { 0 };
    __m128i vb_lo_s16x8, vb_hi_s16x8;

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vb_s16x8`

```
    int16x8_t va_s16x8,
    int16x8_t vb_s16x8,
    float32x4_t VectorScaleRatio,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vc_hi_s16x8`

```
        const auto vc_lo_s16x8 = MlasQLinearMulVectorS16(va_lo_s16x8, vb_lo_s16x8, VectorScaleRatio, VectorZeroPointC);
        const auto vc_hi_s16x8...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vc_lo_s16x8`

```

        const auto vc_lo_s16x8 = MlasQLinearMulVectorS16(va_lo_s16x8, vb_lo_s16x8, VectorScaleRatio, VectorZeroPointC);
        const auto vc_hi_s16x...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vcombine_s16`

```
    // Pack and saturate.
    return vcombine_s16(vqmovn_s32(vacc0_lo), vqmovn_s32(vacc0_hi));
}
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vcvtnq_s32_f32`

```
    // using rounding to nearst, ties to even
    vacc0_lo = vcvtnq_s32_f32(vacc0_lo_f32);
    vacc0_hi = vcvtnq_s32_f32(vacc0_hi_f32);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vcvtq_f32_s32`

```
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget_high_s16(vb_s16x8));
    auto vacc0_lo_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(Ve...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_add`

```
        ValueCVector = vec_min(vec_max(ValueCVector, MinimumVector), MaximumVector);
        ValueCVector = vec_nearbyint(vec_add(ValueCVector, ZeroPo...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_ctf`

```
        auto IntegerVector = vec_sub(IntegerAVector, ZeroPointAVector);
        auto ValueAVector = vec_mul(ScaleAVector, vec_ctf(IntegerVector, 0));

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_div`

```

        auto ValueCVector = vec_div(vec_mul(ValueAVector, ValueBVector), ScaleCVector);
        ValueCVector = vec_min(vec_max(ValueCVector, MinimumV...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_max`

```
        auto ValueCVector = vec_div(vec_mul(ValueAVector, ValueBVector), ScaleCVector);
        ValueCVector = vec_min(vec_max(ValueCVector, MinimumVe...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_min`

```
        auto ValueCVector = vec_div(vec_mul(ValueAVector, ValueBVector), ScaleCVector);
        ValueCVector = vec_min(vec_max(ValueCVector, MinimumVe...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_mul`

```
        auto IntegerVector = vec_sub(IntegerAVector, ZeroPointAVector);
        auto ValueAVector = vec_mul(ScaleAVector, vec_ctf(IntegerVector, 0));

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_nearbyint`

```
        ValueCVector = vec_min(vec_max(ValueCVector, MinimumVector), MaximumVector);
        ValueCVector = vec_nearbyint(vec_add(ValueCVector, ZeroPo...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_signed`

```

        auto IntegerValueCVector = vec_signed(ValueCVector);
        OutputC[0] = (DataType) IntegerValueCVector[0];
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_splats`

```

    auto ZeroPointAVector = vec_splats(int32_t(ZeroPointA));
    auto ZeroPointBVector = vec_splats(int32_t(ZeroPointB));
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vec_sub`

```
        __vector int32_t IntegerAVector {InputA[0], InputA[1], InputA[2], InputA[3]};
        auto IntegerVector = vec_sub(IntegerAVector, ZeroPointAV...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vget_high_i8`

```
{
    auto HalfVector = IsLow ? SUI::vget_low_i8(Int8Vector) : SUI::vget_high_i8(Int8Vector);
    return SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(Half...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vget_high_s16`

```
    int32x4_t vacc0_lo = vmull_s16(vget_low_s16(va_s16x8), vget_low_s16(vb_s16x8));
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget_h...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vget_low_i8`

```
{
    auto HalfVector = IsLow ? SUI::vget_low_i8(Int8Vector) : SUI::vget_high_i8(Int8Vector);
    return SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(Half...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vget_low_s16`

```
{
    int32x4_t vacc0_lo = vmull_s16(vget_low_s16(va_s16x8), vget_low_s16(vb_s16x8));
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vld1q_i8`

```

        const typename SUI::i8x16_t VectorA0 = SUI::vld1q_i8(InputA);
        InputA += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vmov_n_i8`

```
    const float32x4_t VectorScaleRatio = vmovq_n_f32(ScaleA * ScaleB / ScaleC);
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((Data...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vmovq_n_f32`

```

    const float32x4_t VectorScaleRatio = vmovq_n_f32(ScaleA * ScaleB / ScaleC);
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((Dat...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vmull_s16`

```
{
    int32x4_t vacc0_lo = vmull_s16(vget_low_s16(va_s16x8), vget_low_s16(vb_s16x8));
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vmulq_f32`

```
    int32x4_t vacc0_hi = vmull_s16(vget_high_s16(va_s16x8), vget_high_s16(vb_s16x8));
    auto vacc0_lo_f32 = vaddq_f32(VectorZeroPointC, vmulq_f32(Ve...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `void`

```
static
void
MlasQLinearMulKernel(
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vqmovn_s32`

```
    // Pack and saturate.
    return vcombine_s16(vqmovn_s32(vacc0_lo), vqmovn_s32(vacc0_hi));
}
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vreinterpretq_s16_i16`

```
    auto HalfVector = IsLow ? SUI::vget_low_i8(Int8Vector) : SUI::vget_high_i8(Int8Vector);
    return SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(HalfVe...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vst1q_i8`

```
            N -= 16;
            SUI::vst1q_i8(OutputC, vc);
            OutputC += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `vsubl_i8`

```
    auto HalfVector = IsLow ? SUI::vget_low_i8(Int8Vector) : SUI::vget_high_i8(Int8Vector);
    return SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(HalfVe...
```

[↑ Back to docs](qlmul_cpp_docs.md)


## W

### `warnings`

```

        // Suppress wrong GCC warnings
        MLAS_UNREFERENCED_PARAMETER(ValueAVector);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `while`

```

    while (N > 0) {
        if (N < 16) {
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `wrong`

```

        // Suppress wrong GCC warnings
        MLAS_UNREFERENCED_PARAMETER(ValueAVector);
```

[↑ Back to docs](qlmul_cpp_docs.md)


## Z

### `ZeroPoint`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ZeroPointA`

```
    float ScaleA,
    int32_t ZeroPointA,
    const DataType* InputB,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ZeroPointAVector`

```

    auto ZeroPointAVector = vec_splats(int32_t(ZeroPointA));
    auto ZeroPointBVector = vec_splats(int32_t(ZeroPointB));
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ZeroPointB`

```
    float ScaleB,
    int32_t ZeroPointB,
    float ScaleC,
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ZeroPointBVector`

```
    auto ZeroPointAVector = vec_splats(int32_t(ZeroPointA));
    auto ZeroPointBVector = vec_splats(int32_t(ZeroPointB));
    auto ZeroPointCVector = ...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ZeroPointC`

```
    float32x4_t VectorScaleRatio,
    float32x4_t VectorZeroPointC
    )
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ZeroPointCVector`

```
    auto ZeroPointBVector = vec_splats(int32_t(ZeroPointB));
    auto ZeroPointCVector = vec_splats(float(ZeroPointC));

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `ZeroVector`

```
    __m128i Int8Vector,
    __m128i ZeroVector
    );
```

[↑ Back to docs](qlmul_cpp_docs.md)


## _

### `_mm_add_ps`

```
    auto r_hi = _mm_unpackhi_epi16(ab_lo, ab_hi);
    r_lo = _mm_cvtps_epi32(_mm_add_ps(_mm_mul_ps(_mm_cvtepi32_ps(r_lo), VectorScaleRatio), VectorZer...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_cvtepi32_ps`

```
    auto r_hi = _mm_unpackhi_epi16(ab_lo, ab_hi);
    r_lo = _mm_cvtps_epi32(_mm_add_ps(_mm_mul_ps(_mm_cvtepi32_ps(r_lo), VectorScaleRatio), VectorZer...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_cvtps_epi32`

```
    auto r_hi = _mm_unpackhi_epi16(ab_lo, ab_hi);
    r_lo = _mm_cvtps_epi32(_mm_add_ps(_mm_mul_ps(_mm_cvtepi32_ps(r_lo), VectorScaleRatio), VectorZer...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_loadu_si128`

```

        const auto va_i8x16 = _mm_loadu_si128((const MLAS_INT32X4*)InputA);
        InputA += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_mul_ps`

```
    auto r_hi = _mm_unpackhi_epi16(ab_lo, ab_hi);
    r_lo = _mm_cvtps_epi32(_mm_add_ps(_mm_mul_ps(_mm_cvtepi32_ps(r_lo), VectorScaleRatio), VectorZer...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_mulhi_epi16`

```
    const auto ab_lo = _mm_mullo_epi16(va_s16x8, vb_s16x8);
    const auto ab_hi = _mm_mulhi_epi16(va_s16x8, vb_s16x8);
    auto r_lo = _mm_unpacklo_e...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_mullo_epi16`

```
{
    const auto ab_lo = _mm_mullo_epi16(va_s16x8, vb_s16x8);
    const auto ab_hi = _mm_mulhi_epi16(va_s16x8, vb_s16x8);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_packs_epi32`

```
    r_hi = _mm_cvtps_epi32(_mm_add_ps(_mm_mul_ps(_mm_cvtepi32_ps(r_hi), VectorScaleRatio), VectorZeroPointC));
    return _mm_packs_epi32(r_lo, r_hi);...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_set1_epi16`

```
{
    const auto VectorZeroPointA = _mm_set1_epi16((int16_t)ZeroPointA);
    const auto VectorZeroPointB = _mm_set1_epi16((int16_t)ZeroPointB);
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_setzero_si128`

```
    const auto VectorScaleRatio = MlasBroadcastFloat32x4(ScaleA * ScaleB / ScaleC);
    const auto ZeroVector = _mm_setzero_si128();

```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_srai_epi16`

```
    MLAS_UNREFERENCED_PARAMETER(ZeroVector);
    return _mm_srai_epi16(_mm_unpacklo_epi8(Int8Vector, Int8Vector), 8);
}
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_storeu_si128`

```
        if (N >= 16) {
            _mm_storeu_si128((__m128i*)OutputC, vc);
            OutputC += 16;
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_sub_epi16`

```
{
    return _mm_sub_epi16(MlasExtendToS16<DataType, IsLow>(Int8Vector, ZeroVector), VectorBias);
}
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_unpackhi_epi16`

```
    auto r_lo = _mm_unpacklo_epi16(ab_lo, ab_hi);
    auto r_hi = _mm_unpackhi_epi16(ab_lo, ab_hi);
    r_lo = _mm_cvtps_epi32(_mm_add_ps(_mm_mul_ps(_...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_unpackhi_epi8`

```
{
    return _mm_unpackhi_epi8(Int8Vector, ZeroVector);
}
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_unpacklo_epi16`

```
    const auto ab_hi = _mm_mulhi_epi16(va_s16x8, vb_s16x8);
    auto r_lo = _mm_unpacklo_epi16(ab_lo, ab_hi);
    auto r_hi = _mm_unpackhi_epi16(ab_lo...
```

[↑ Back to docs](qlmul_cpp_docs.md)

### `_mm_unpacklo_epi8`

```
{
    return _mm_unpacklo_epi8(Int8Vector, ZeroVector);
}
```

[↑ Back to docs](qlmul_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
