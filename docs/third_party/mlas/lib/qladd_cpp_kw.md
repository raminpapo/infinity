# Keywords Index: qladd.cpp

**Source:** `third_party/mlas/lib/qladd.cpp`
**Total Keywords:** 288

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `add`

```

    qladd.cpp

```

[↑ Back to docs](qladd_cpp_docs.md)

### `and`

```

        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(MlasCombineS16S32(vacc0_lo, vacc0_hi), VectorZeroPoi...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `auto`

```
    const float ScaleRatio_BC = ScaleB / ScaleC;
    const auto VectorScaleRatio_AC = MlasBroadcastFloat32x4(ScaleRatio_AC);
    const auto VectorScal...
```

[↑ Back to docs](qladd_cpp_docs.md)


## B

### `back`

```

// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)

### `bool`

```
// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `case`

```

// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)

### `char`

```
        MLAS_UNREFERENCED_PARAMETER(flip);
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned char>(vec_splats(flip));
        ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `check`

```
  return ((MultiplierA < 0x00400000 && MultiplierB < 0x00400000) &&
          (MultiplierA >= 0x00200000 || MultiplierB >= 0x00200000));  // the great...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `combine_i8_s16`

```

        const typename SUI::i8x16_t vc0 = SUI::combine_i8_s16(vacc0, vacc1);
        const typename SUI::i8x16_t vc1 = SUI::combine_i8_s16(vacc2, vac...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `const`

```
MlasQLinearAddKernelRawHelper(
    const DataType* InputA,
    float ScaleA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `constexpr`

```
    int32_t& MultiplierB) {
  constexpr float MinScaleRatio = 6.103515625e-05f;  // std::stof("0x1.0p-14f");
  constexpr float MaxScaleRatio = 256.0f;...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `cpp`

```

    qladd.cpp

```

[↑ Back to docs](qladd_cpp_docs.md)


## D

### `DataType`

```
// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_cpp_docs.md)

### `defined`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `definition`

```
//
// Function definition for platform usage
//
```

[↑ Back to docs](qladd_cpp_docs.md)

### `documentation`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)


## E

### `elif`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `else`

```
            vacc3_hi = vmlaq_s32(vscalar, MlasMoveHighS16S32(va3_s16x8), VectorMultiplierA);
        } else  {
            const typename SUI::i8x16_t...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](qladd_cpp_docs.md)


## F

### `For`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `Function`

```
//
// Function definition for platform usage
//
```

[↑ Back to docs](qladd_cpp_docs.md)

### `false`

```
      ScaleRatio_BC < MinScaleRatio || ScaleRatio_BC >= MaxScaleRatio) {
    return false;
  }
```

[↑ Back to docs](qladd_cpp_docs.md)

### `flip`

```
        MLAS_FLOAT32X4 vb0_lo, vb0_hi, vb1_lo, vb1_hi;
        const uint8_t flip = 128;
        MLAS_UNREFERENCED_PARAMETER(flip);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `float`

```
    const DataType* InputA,
    float ScaleA,
    int32_t ZeroPointA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `for`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `formula`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `fullfil`

```
  return ((MultiplierA < 0x00400000 && MultiplierB < 0x00400000) &&
          (MultiplierA >= 0x00200000 || MultiplierB >= 0x00200000));  // the great...
```

[↑ Back to docs](qladd_cpp_docs.md)


## G

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64)
        GetMlasPlatform().QLinearAddS8Kernel(
#else
```

[↑ Back to docs](qladd_cpp_docs.md)

### `GreaterExponent`

```
  const float GreaterScaleRatio = std::max(ScaleRatio_AC, ScaleRatio_BC);
  const int32_t GreaterExponent = (int32_t)(MlasBitsOfFp32(GreaterScaleRatio...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `GreaterScaleRatio`

```

  const float GreaterScaleRatio = std::max(ScaleRatio_AC, ScaleRatio_BC);
  const int32_t GreaterExponent = (int32_t)(MlasBitsOfFp32(GreaterScaleRati...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `greater`

```
  return ((MultiplierA < 0x00400000 && MultiplierB < 0x00400000) &&
          (MultiplierA >= 0x00200000 || MultiplierB >= 0x00200000));  // the great...
```

[↑ Back to docs](qladd_cpp_docs.md)


## H

### `helper`

```

// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)

### `here`

```

// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)


## I

### `Input`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `InputA`

```
MlasQLinearAddKernelRawHelper(
    const DataType* InputA,
    float ScaleA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `InputB`

```
    int32_t ZeroPointA,
    const DataType* InputB,
    float ScaleB,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `IsScalarB`

```
// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_cpp_docs.md)

### `i8x16_t`

```
        if (IsScalarB) {
            const typename SUI::i8x16_t VectorA0 = SUI::vld1q_i8(InputA);
            const typename SUI::i8x16_t VectorA1 = ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `i8x8`

```
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((DataType)ZeroPo...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `i8x8_t`

```
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((DataType)ZeroPo...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `implementation`

```
{
    // Pure C++ implementation.
    MlasQLinearAddKernelRawHelper<DataType, IsScalarB>(
```

[↑ Back to docs](qladd_cpp_docs.md)

### `implements`

```

    This module implements routines to quantize linear add.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `include`

```

#include "qladd.h"

```

[↑ Back to docs](qladd_cpp_docs.md)

### `int`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `int16_t`

```
    const typename SUI::i8x8_t VectorZeroPointB = SUI::vmov_n_i8((DataType)ZeroPointB);
    const int16x8_t VectorZeroPointC = vmovq_n_s16((int16_t)Ze...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `int16x8_t`

```
    const typename SUI::i8x8_t VectorZeroPointB = SUI::vmov_n_i8((DataType)ZeroPointB);
    const int16x8_t VectorZeroPointC = vmovq_n_s16((int16_t)Ze...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `int32_t`

```
    float ScaleA,
    int32_t ZeroPointA,
    const DataType* InputB,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `int32x4_t`

```

    const int32x4_t VectorMultiplierA = vld1q_dup_s32(&MultiplierA);
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `int8_t`

```

        MlasCopyTailBytes((uint8_t*)TailDataA, (const uint8_t*)InputA, N);
        if (!IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `linear`

```

    This module implements routines to quantize linear add.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `lrintf`

```
  const float MultiplierFloatValue = MlasFp32FromBits((uint32_t)(21 - GreaterExponent + 127) << 23);
  MultiplierA = (int32_t)lrintf(ScaleRatio_AC * M...
```

[↑ Back to docs](qladd_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasQLinearAddKernel(
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_FLOAT32X4`

```

    MLAS_FLOAT32X4 va_lo, va_hi, vb_lo, vb_hi;
    if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<typename DataType, bool IsScalarB>
MLAS_FORCEINLINE
static
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_INT32X4`

```
    while (N >= 8) {
        const auto va_low_half = _mm_loadl_epi64((const MLAS_INT32X4*)InputA);
        const auto va_i16x8 = _mm_unpacklo_epi8(va...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```
}
#elif defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_NEON64_INTRINSICS`

```

#if defined(MLAS_NEON64_INTRINSICS)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_SignedUnsignedIntOps`

```
{
    typedef MLAS_SignedUnsignedIntOps<DataType> SUI;

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```
{
#if defined(MLAS_TARGET_AMD64)
        GetMlasPlatform().QLinearAddS8Kernel(
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_TARGET_POWER`

```
}
#elif defined(MLAS_TARGET_POWER)
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
        const uint8_t flip = 128;
        MLAS_UNREFERENCED_PARAMETER(flip);
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MaxScaleRatio`

```
  constexpr float MinScaleRatio = 6.103515625e-05f;  // std::stof("0x1.0p-14f");
  constexpr float MaxScaleRatio = 256.0f;            //std::stof("0x1...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MaximumValue`

```
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::numer...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MinScaleRatio`

```
    int32_t& MultiplierB) {
  constexpr float MinScaleRatio = 6.103515625e-05f;  // std::stof("0x1.0p-14f");
  constexpr float MaxScaleRatio = 256.0f;...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MinimumValue`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasBitsOfFp32`

```
  const float GreaterScaleRatio = std::max(ScaleRatio_AC, ScaleRatio_BC);
  const int32_t GreaterExponent = (int32_t)(MlasBitsOfFp32(GreaterScaleRatio...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```
    const float ScaleRatio_BC = ScaleB / ScaleC;
    const auto VectorScaleRatio_AC = MlasBroadcastFloat32x4(ScaleRatio_AC);
    const auto VectorScal...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasCalcQLinearAddParameters`

```

bool MlasCalcQLinearAddParameters(
    float ScaleRatio_AC,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasCombineS16S32`

```
        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(MlasCombineS16S32(vacc0_lo, vacc0_hi), VectorZeroPoin...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasCopyTailBytes`

```

        MlasCopyTailBytes((uint8_t*)TailDataA, (const uint8_t*)InputA, N);
        if (!IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasFp32FromBits`

```

  const float MultiplierFloatValue = MlasFp32FromBits((uint32_t)(21 - GreaterExponent + 127) << 23);
  MultiplierA = (int32_t)lrintf(ScaleRatio_AC * ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasMoveHighS16S32`

```
            vacc3_lo = vmlaq_s32(vscalar, vmovl_s16(vget_low_s16(va3_s16x8)), VectorMultiplierA);
            vacc0_hi = vmlaq_s32(vscalar, MlasMoveHi...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasPackL8`

```
            MLAS_UNREFERENCED_PARAMETER(VectorScaleRatio_BC);
            auto va = MlasPackL8<DataType>(InputA, vmask);
            auto vshort = vec...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasPackS16`

```
        const auto vc_i16x8 = _mm_packs_epi32(r_lo, r_hi);
        MLAS_INT32X4 vc = MlasPackS16_128<DataType>(vc_i16x8, vc_i16x8);

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasPackS16_128`

```
        const auto vc_i16x8 = _mm_packs_epi32(r_lo, r_hi);
        MLAS_INT32X4 vc = MlasPackS16_128<DataType>(vc_i16x8, vc_i16x8);

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasQLinearAdd`

```
void
MlasQLinearAddKernelRawHelper(
    const DataType* InputA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasQLinearAddKernel`

```
void
MlasQLinearAddKernelRawHelper(
    const DataType* InputA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasQLinearAddKernelHelper`

```
void
MlasQLinearAddKernelHelper(
    const DataType* InputA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasQLinearAddKernelRawHelper`

```
void
MlasQLinearAddKernelRawHelper(
    const DataType* InputA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasQLinearAddS8Kernel`

```
MLASCALL
MlasQLinearAddS8Kernel(
    const int8_t* InputA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasQLinearAddU8Kernel`

```
MLASCALL
MlasQLinearAddU8Kernel(
    const uint8_t* InputA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasReinterpretAsFloat32x4`

```
        uint32_t *tmp_p = (uint32_t *)&tmp_f;
        vb_lo = MlasReinterpretAsFloat32x4(__lsx_vreplgr2vr_w(*tmp_p));
        VectorFixedPart = __lsx_...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MlasShiftRightInt32`

```
        InputA += 8;
        va_lo = _mm_cvtepi32_ps(MlasShiftRightInt32<DataType>(_mm_unpacklo_epi16(va_i16x8, va_i16x8), 24));
        va_hi = _mm_c...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `MultiplierA`

```
    int32_t& Shift,
    int32_t& MultiplierA,
    int32_t& MultiplierB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MultiplierB`

```
    int32_t& MultiplierA,
    int32_t& MultiplierB) {
  constexpr float MinScaleRatio = 6.103515625e-05f;  // std::stof("0x1.0p-14f");
```

[↑ Back to docs](qladd_cpp_docs.md)

### `MultiplierFloatValue`

```

  const float MultiplierFloatValue = MlasFp32FromBits((uint32_t)(21 - GreaterExponent + 127) << 23);
  MultiplierA = (int32_t)lrintf(ScaleRatio_AC * ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `max`

```
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::numer...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `min`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `module`

```

    This module implements routines to quantize linear add.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `must`

```
  return ((MultiplierA < 0x00400000 && MultiplierB < 0x00400000) &&
          (MultiplierA >= 0x00200000 || MultiplierB >= 0x00200000));  // the great...
```

[↑ Back to docs](qladd_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `nearbyintf`

```
        ValueC = std::min(std::max(ValueC, MinimumValue), MaximumValue);
        OutputC[n] = (DataType)(int32_t)std::nearbyintf(ValueC + ZeroPointC);...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `numeric_limits`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qladd_cpp_docs.md)


## O

### `ONNX`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `Output`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `OutputC`

```
    int32_t ZeroPointC,
    DataType* OutputC,
    size_t N
```

[↑ Back to docs](qladd_cpp_docs.md)

### `off`

```

// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)

### `one`

```
  const float GreaterScaleRatio = std::max(ScaleRatio_AC, ScaleRatio_BC);
  const int32_t GreaterExponent = (int32_t)(MlasBitsOfFp32(GreaterScaleRatio...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `operator`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `output`

```

        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(MlasCombineS16S32(vacc0_lo, vacc0_hi), VectorZeroPoi...
```

[↑ Back to docs](qladd_cpp_docs.md)


## P

### `Pack`

```

        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(MlasCombineS16S32(vacc0_lo, vacc0_hi), VectorZeroPoi...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `PackedValueC`

```

        uint32_t PackedValueC = (uint32_t)_mm_cvtsi128_si32(vc);
        for (size_t i = 0; i < N; ++i) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `Pure`

```

// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)

### `platform`

```
//
// Function definition for platform usage
//
```

[↑ Back to docs](qladd_cpp_docs.md)

### `point`

```

        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(MlasCombineS16S32(vacc0_lo, vacc0_hi), VectorZeroPoi...
```

[↑ Back to docs](qladd_cpp_docs.md)


## Q

### `QLinearAddS8Kernel`

```
#if defined(MLAS_TARGET_AMD64)
        GetMlasPlatform().QLinearAddS8Kernel(
#else
```

[↑ Back to docs](qladd_cpp_docs.md)

### `QLinearAddU8Kernel`

```
#if defined(MLAS_TARGET_AMD64)
        GetMlasPlatform().QLinearAddU8Kernel(
#else
```

[↑ Back to docs](qladd_cpp_docs.md)

### `qladd`

```

    qladd.cpp

```

[↑ Back to docs](qladd_cpp_docs.md)

### `quantization`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `quantize`

```

    This module implements routines to quantize linear add.

```

[↑ Back to docs](qladd_cpp_docs.md)


## R

### `RoundToEven`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `r_hi`

```

        MLAS_INT32X4 r_lo, r_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `r_lo`

```

        MLAS_INT32X4 r_lo, r_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `rare`

```

// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
```

[↑ Back to docs](qladd_cpp_docs.md)

### `reinterpret_cast`

```
        MLAS_UNREFERENCED_PARAMETER(flip);
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned char>(vec_splats(flip));
        ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `return`

```
      ScaleRatio_BC < MinScaleRatio || ScaleRatio_BC >= MaxScaleRatio) {
    return false;
  }
```

[↑ Back to docs](qladd_cpp_docs.md)

### `right_shift`

```
    const int16x8_t VectorZeroPointC = vmovq_n_s16((int16_t)ZeroPointC);
    const int32x4_t vright_shift = vmovq_n_s32(-Shift); // vld1q_dup_s32(&rig...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `routines`

```

    This module implements routines to quantize linear add.

```

[↑ Back to docs](qladd_cpp_docs.md)


## S

### `SUI`

```
{
    typedef MLAS_SignedUnsignedIntOps<DataType> SUI;

```

[↑ Back to docs](qladd_cpp_docs.md)

### `Saturate`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `Scale`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `ScaleA`

```
    const DataType* InputA,
    float ScaleA,
    int32_t ZeroPointA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `ScaleB`

```
    const DataType* InputB,
    float ScaleB,
    int32_t ZeroPointB,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `ScaleC`

```
    int32_t ZeroPointB,
    float ScaleC,
    int32_t ZeroPointC,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `ScaleRatio_AC`

```
bool MlasCalcQLinearAddParameters(
    float ScaleRatio_AC,
    float ScaleRatio_BC,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `ScaleRatio_BC`

```
    float ScaleRatio_AC,
    float ScaleRatio_BC,
    int32_t& Shift,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `Shift`

```
    float ScaleRatio_BC,
    int32_t& Shift,
    int32_t& MultiplierA,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `saturate`

```

        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(MlasCombineS16S32(vacc0_lo, vacc0_hi), VectorZeroPoi...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `short`

```
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned char>(vec_splats(flip));
        __vector signed short vmask1 = reinterpret_...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `signed`

```
{
    typedef MLAS_SignedUnsignedIntOps<DataType> SUI;

```

[↑ Back to docs](qladd_cpp_docs.md)

### `size_t`

```
    DataType* OutputC,
    size_t N
    )
```

[↑ Back to docs](qladd_cpp_docs.md)

### `specified`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_cpp_docs.md)

### `static`

```
MLAS_FORCEINLINE
static
void
```

[↑ Back to docs](qladd_cpp_docs.md)

### `std`

```
{
    const float MinimumValue = (float)((int)std::numeric_limits<DataType>::min() - ZeroPointC);
    const float MaximumValue = (float)((int)std::num...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `stof`

```
    int32_t& MultiplierB) {
  constexpr float MinScaleRatio = 6.103515625e-05f;  // std::stof("0x1.0p-14f");
  constexpr float MaxScaleRatio = 256.0f;...
```

[↑ Back to docs](qladd_cpp_docs.md)


## T

### `TailData`

```
    if (N > 0) {
        typename SUI::T TailDataA[16] = { 0 };
        typename SUI::T TailDataB[16] = { 0 };
```

[↑ Back to docs](qladd_cpp_docs.md)

### `TailDataA`

```
    if (N > 0) {
        typename SUI::T TailDataA[16] = { 0 };
        typename SUI::T TailDataB[16] = { 0 };
```

[↑ Back to docs](qladd_cpp_docs.md)

### `TailDataB`

```
        typename SUI::T TailDataA[16] = { 0 };
        typename SUI::T TailDataB[16] = { 0 };

```

[↑ Back to docs](qladd_cpp_docs.md)

### `This`

```

    This module implements routines to quantize linear add.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `template`

```
// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `this`

```
  return ((MultiplierA < 0x00400000 && MultiplierB < 0x00400000) &&
          (MultiplierA >= 0x00200000 || MultiplierB >= 0x00200000));  // the great...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `tmp`

```
    if (IsScalarB) {
        float tmp_f = (float)*InputB;
        uint32_t *tmp_p = (uint32_t *)&tmp_f;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `tmp1`

```

    __m128i tmp, tmp1;

```

[↑ Back to docs](qladd_cpp_docs.md)

### `tmp_f`

```
    if (IsScalarB) {
        float tmp_f = (float)*InputB;
        uint32_t *tmp_p = (uint32_t *)&tmp_f;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `tmp_p`

```
        float tmp_f = (float)*InputB;
        uint32_t *tmp_p = (uint32_t *)&tmp_f;
        vb_lo = MlasReinterpretAsFloat32x4(__lsx_vreplgr2vr_w(*tmp...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `true`

```
    if (IsScalarB) {
        MlasQLinearAddKernelHelper<DataType, true>(
            InputA, ScaleA, ZeroPointA, InputB, ScaleB, ZeroPointB, ScaleC, Z...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `typedef`

```
{
    typedef MLAS_SignedUnsignedIntOps<DataType> SUI;

```

[↑ Back to docs](qladd_cpp_docs.md)

### `typename`

```
// Pure C++ helper, back off here in rare case.
template<typename DataType, bool IsScalarB>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_cpp_docs.md)


## U

### `uint16_t`

```
        if (N & 2) {
            vst1_lane_u16_ex((uint16_t*)OutputC, SUI::vreinterpret_u16_i8(i8x8), 0, 8);
            OutputC += 2;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `uint32_t`

```

  const float MultiplierFloatValue = MlasFp32FromBits((uint32_t)(21 - GreaterExponent + 127) << 23);
  MultiplierA = (int32_t)lrintf(ScaleRatio_AC * ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `uint8_t`

```

        MlasCopyTailBytes((uint8_t*)TailDataA, (const uint8_t*)InputA, N);
        if (!IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_cpp_docs.md)

### `unsigned`

```
        MLAS_UNREFERENCED_PARAMETER(flip);
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned char>(vec_splats(flip));
        ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `usage`

```
//
// Function definition for platform usage
//
```

[↑ Back to docs](qladd_cpp_docs.md)


## V

### `ValueA`

```
    for (size_t n = 0; n < N; n++) {
        float ValueA = ScaleA * (int32_t(InputA[n]) - ZeroPointA);
        if (!IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `ValueB`

```

    float ValueB;

```

[↑ Back to docs](qladd_cpp_docs.md)

### `ValueC`

```
        }
        float ValueC = (ValueA + ValueB) / ScaleC;
        ValueC = std::min(std::max(ValueC, MinimumValue), MaximumValue);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorA0`

```
        if (IsScalarB) {
            const typename SUI::i8x16_t VectorA0 = SUI::vld1q_i8(InputA);
            const typename SUI::i8x16_t VectorA1 = ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorA1`

```
            const typename SUI::i8x16_t VectorA0 = SUI::vld1q_i8(InputA);
            const typename SUI::i8x16_t VectorA1 = SUI::vld1q_i8(InputA + 16...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorB0`

```
    if (IsScalarB) {
        const typename SUI::i8x8_t VectorB0 = SUI::vmov_n_i8(*InputB);
        const int16x8_t vb_s16x8 = SUI::vreinterpretq_s16_...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorB1`

```
            const typename SUI::i8x16_t VectorA1 = SUI::vld1q_i8(InputA + 16);
            const typename SUI::i8x16_t VectorB1 = SUI::vld1q_i8(InputB...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorFixedPart`

```
    const auto VectorScaleRatio_BC = MlasBroadcastFloat32x4(ScaleRatio_BC);
    auto VectorFixedPart = MlasBroadcastFloat32x4((float)ZeroPointC - (Sca...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorMultiplierA`

```

    const int32x4_t VectorMultiplierA = vld1q_dup_s32(&MultiplierA);
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorMultiplierB`

```
    const int32x4_t VectorMultiplierA = vld1q_dup_s32(&MultiplierA);
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
    const ty...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorScaleRatio_AC`

```
    const float ScaleRatio_BC = ScaleB / ScaleC;
    const auto VectorScaleRatio_AC = MlasBroadcastFloat32x4(ScaleRatio_AC);
    const auto VectorScal...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorScaleRatio_BC`

```
    const auto VectorScaleRatio_AC = MlasBroadcastFloat32x4(ScaleRatio_AC);
    const auto VectorScaleRatio_BC = MlasBroadcastFloat32x4(ScaleRatio_BC)...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorZeroPointA`

```
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((DataType)ZeroPo...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorZeroPointB`

```
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((DataType)ZeroPointA);
    const typename SUI::i8x8_t VectorZeroPointB = SUI::vmov_n_...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `VectorZeroPointC`

```
    const typename SUI::i8x8_t VectorZeroPointB = SUI::vmov_n_i8((DataType)ZeroPointB);
    const int16x8_t VectorZeroPointC = vmovq_n_s16((int16_t)Ze...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va0`

```
            InputA += 32;
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPoint...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va0_s16x8`

```
            InputA += 32;
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPoint...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va1`

```
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPointA));
            const int...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va1_s16x8`

```
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPointA));
            const int...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va2_s16x8`

```
            const int16x8_t va1_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_high_i8(VectorA0), VectorZeroPointA));
            const in...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va3_s16x8`

```
            const int16x8_t va2_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA1), VectorZeroPointA));
            const int...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va_hi`

```

    MLAS_FLOAT32X4 va_lo, va_hi, vb_lo, vb_hi;
    if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va_i16x8`

```
        const auto va_low_half = _mm_loadl_epi64((const MLAS_INT32X4*)InputA);
        const auto va_i16x8 = _mm_unpacklo_epi8(va_low_half, va_low_hal...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va_lo`

```

    MLAS_FLOAT32X4 va_lo, va_hi, vb_lo, vb_hi;
    if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `va_low_half`

```
    while (N >= 8) {
        const auto va_low_half = _mm_loadl_epi64((const MLAS_INT32X4*)InputA);
        const auto va_i16x8 = _mm_unpacklo_epi8(va...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc0`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc0_hi`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc0_lo`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc1`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc1_hi`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc1_lo`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc2`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc2_hi`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc2_lo`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc3`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc3_hi`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vacc3_lo`

```
    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb0`

```
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPointA));
            const int...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb0_hi`

```
        MLAS_FLOAT32X4 VectorFixedPart = MlasBroadcastFloat32x4((float)ZeroPointC - (ScaleRatio_AC * ZeroPointA + ScaleRatio_BC * ZeroPointB));
      ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb0_lo`

```
        MLAS_FLOAT32X4 VectorFixedPart = MlasBroadcastFloat32x4((float)ZeroPointC - (ScaleRatio_AC * ZeroPointA + ScaleRatio_BC * ZeroPointB));
      ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb0_s16x8`

```
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPointA));
            const int...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb1`

```
            const int16x8_t va1_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_high_i8(VectorA0), VectorZeroPointA));
            const in...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb1_hi`

```
        MLAS_FLOAT32X4 VectorFixedPart = MlasBroadcastFloat32x4((float)ZeroPointC - (ScaleRatio_AC * ZeroPointA + ScaleRatio_BC * ZeroPointB));
      ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb1_lo`

```
        MLAS_FLOAT32X4 VectorFixedPart = MlasBroadcastFloat32x4((float)ZeroPointC - (ScaleRatio_AC * ZeroPointA + ScaleRatio_BC * ZeroPointB));
      ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb1_s16x8`

```
            const int16x8_t va1_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_high_i8(VectorA0), VectorZeroPointA));
            const in...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb2_s16x8`

```
            const int16x8_t va2_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA1), VectorZeroPointA));
            const int...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb3_s16x8`

```
            const int16x8_t va3_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_high_i8(VectorA1), VectorZeroPointA));
            const in...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb_hi`

```

    MLAS_FLOAT32X4 va_lo, va_hi, vb_lo, vb_hi;
    if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb_i16x8`

```
            const auto vb_low_half = _mm_loadl_epi64((const MLAS_INT32X4*)InputB);
            const auto vb_i16x8 = _mm_unpacklo_epi8(vb_low_half, vb...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb_lo`

```

    MLAS_FLOAT32X4 va_lo, va_hi, vb_lo, vb_hi;
    if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb_low_half`

```
        if (!IsScalarB) {
            const auto vb_low_half = _mm_loadl_epi64((const MLAS_INT32X4*)InputB);
            const auto vb_i16x8 = _mm_unp...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vb_s16x8`

```
        const typename SUI::i8x8_t VectorB0 = SUI::vmov_n_i8(*InputB);
        const int16x8_t vb_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(Vec...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vbicq_s32`

```

        vacc0_lo = vsraq_n_s32(vacc0_lo, vbicq_s32(vacc0_lo, vzero_shift_mask), 31);
        vacc1_lo = vsraq_n_s32(vacc1_lo, vbicq_s32(vacc1_lo, vze...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vc0`

```

        const typename SUI::i8x16_t vc0 = SUI::combine_i8_s16(vacc0, vacc1);
        const typename SUI::i8x16_t vc1 = SUI::combine_i8_s16(vacc2, vac...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vc1`

```
        const typename SUI::i8x16_t vc0 = SUI::combine_i8_s16(vacc0, vacc1);
        const typename SUI::i8x16_t vc1 = SUI::combine_i8_s16(vacc2, vacc...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vc_i16x8`

```
        }
        const auto vc_i16x8 = _mm_packs_epi32(r_lo, r_hi);
        MLAS_INT32X4 vc = MlasPackS16_128<DataType>(vc_i16x8, vc_i16x8);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vceqq_s32`

```
    const int32x4_t vright_shift = vmovq_n_s32(-Shift); // vld1q_dup_s32(&right_shift);
    const int32x4_t vzero_shift_mask = vreinterpretq_s32_u32(v...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vcombine_s16`

```
        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(vcombine_s16(vqmovn_s32(vacc0_lo), vqmovn_s32(vacc0_h...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_add`

```
            vb0_lo = MlasBroadcastFloat32x4((float)*InputB);
            VectorFixedPart = vec_add(VectorFixedPart, vec_mul(vb0_lo, VectorScaleRatio_B...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_ctf`

```
            auto va0 = vec_unpackh(vshort);
            va_lo = vec_ctf(va0, 0);
            va_hi = vec_ctf(va1, 0);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_cts`

```
            if (IsScalarB) {
                r_lo = vec_cts(vec_round(vec_add(VectorFixedPart, va_lo)), 0);
                r_hi = vec_cts(vec_round(v...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_mul`

```
            vb0_lo = MlasBroadcastFloat32x4((float)*InputB);
            VectorFixedPart = vec_add(VectorFixedPart, vec_mul(vb0_lo, VectorScaleRatio_B...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_packs`

```
            }
            const auto vc0 = vec_packs(r_lo, r_hi);
            vshort = vec_unpackl(va);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_round`

```
            if (IsScalarB) {
                r_lo = vec_cts(vec_round(vec_add(VectorFixedPart, va_lo)), 0);
                r_hi = vec_cts(vec_round(v...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_splats`

```
        MLAS_UNREFERENCED_PARAMETER(flip);
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned char>(vec_splats(flip));
        ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_unpackh`

```
            auto va = MlasPackL8<DataType>(InputA, vmask);
            auto vshort = vec_unpackh(va);
            vshort = MlasPackS16<DataType>(vshor...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_unpackl`

```
            vshort = MlasPackS16<DataType>(vshort, vmask1);
            auto va1 = vec_unpackl(vshort);
            auto va0 = vec_unpackh(vshort);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vec_vsx_st`

```
            MLAS_INT32X4 vc = MlasPackS16_128<DataType>(vc0, vc1);
            vec_vsx_st(vc, 0, reinterpret_cast<MLAS_INT32X4*>(OutputC));
          ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vext_i8`

```
            OutputC += 4;
            i8x8 = SUI::template vext_i8<4>(i8x8, i8x8);
        }
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vget_high_i8`

```
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPointA));
            const int...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vget_low_i8`

```
            InputA += 32;
            const int16x8_t va0_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(SUI::vget_low_i8(VectorA0), VectorZeroPoint...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vget_low_s16`

```
        const int16x8_t vb_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(VectorB0, VectorZeroPointB));
        vscalar = vmulq_s32(vmovl_s16(vget_l...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vld1q_dup_s32`

```

    const int32x4_t VectorMultiplierA = vld1q_dup_s32(&MultiplierA);
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vld1q_i8`

```
        if (IsScalarB) {
            const typename SUI::i8x16_t VectorA0 = SUI::vld1q_i8(InputA);
            const typename SUI::i8x16_t VectorA1 = ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmask`

```
        MLAS_UNREFERENCED_PARAMETER(flip);
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned char>(vec_splats(flip));
        ...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmask1`

```
        __vector unsigned char vmask = reinterpret_cast<__vector unsigned char>(vec_splats(flip));
        __vector signed short vmask1 = reinterpret_...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmlaq_s32`

```

            vacc0_lo = vmlaq_s32(vscalar, vmovl_s16(vget_low_s16(va0_s16x8)), VectorMultiplierA);
            vacc1_lo = vmlaq_s32(vscalar, vmovl_s16...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmov_n_i8`

```
    const int32x4_t VectorMultiplierB = vld1q_dup_s32(&MultiplierB);
    const typename SUI::i8x8_t VectorZeroPointA = SUI::vmov_n_i8((DataType)ZeroPo...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmovl_s16`

```
        const int16x8_t vb_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(VectorB0, VectorZeroPointB));
        vscalar = vmulq_s32(vmovl_s16(vget_l...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmovq_n_s16`

```
    const typename SUI::i8x8_t VectorZeroPointB = SUI::vmov_n_i8((DataType)ZeroPointB);
    const int16x8_t VectorZeroPointC = vmovq_n_s16((int16_t)Ze...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmovq_n_s32`

```
    const int16x8_t VectorZeroPointC = vmovq_n_s16((int16_t)ZeroPointC);
    const int32x4_t vright_shift = vmovq_n_s32(-Shift); // vld1q_dup_s32(&rig...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vmulq_s32`

```
        const int16x8_t vb_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(VectorB0, VectorZeroPointB));
        vscalar = vmulq_s32(vmovl_s16(vget_l...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `void`

```
static
void
MlasQLinearAddKernelRawHelper(
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vqaddq_s16`

```
        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(MlasCombineS16S32(vacc0_lo, vacc0_hi), VectorZeroPoin...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vqmovn_s32`

```
        // Pack, saturate, and add output zero point.
        const int16x8_t vacc0 = vqaddq_s16(vcombine_s16(vqmovn_s32(vacc0_lo), vqmovn_s32(vacc0_h...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vreinterpret_u16_i8`

```
        if (N & 2) {
            vst1_lane_u16_ex((uint16_t*)OutputC, SUI::vreinterpret_u16_i8(i8x8), 0, 8);
            OutputC += 2;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vreinterpret_u32_i8`

```
        if (N & 4) {
            vst1_lane_u32_ex((uint32_t*)OutputC, SUI::vreinterpret_u32_i8(i8x8), 0, 8);
            OutputC += 4;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vreinterpretq_s16_i16`

```
        const typename SUI::i8x8_t VectorB0 = SUI::vmov_n_i8(*InputB);
        const int16x8_t vb_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(Vec...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vreinterpretq_s32_u32`

```
    const int32x4_t vright_shift = vmovq_n_s32(-Shift); // vld1q_dup_s32(&right_shift);
    const int32x4_t vzero_shift_mask = vreinterpretq_s32_u32(v...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vright_shift`

```
    const int16x8_t VectorZeroPointC = vmovq_n_s16((int16_t)ZeroPointC);
    const int32x4_t vright_shift = vmovq_n_s32(-Shift); // vld1q_dup_s32(&rig...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vrshlq_s32`

```

        vacc0_lo = vrshlq_s32(vacc0_lo, vright_shift);
        vacc1_lo = vrshlq_s32(vacc1_lo, vright_shift);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vscalar`

```

    int32x4_t vscalar;
    if (IsScalarB) {
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vshort`

```
            auto va = MlasPackL8<DataType>(InputA, vmask);
            auto vshort = vec_unpackh(va);
            vshort = MlasPackS16<DataType>(vshor...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vsraq_n_s32`

```

        vacc0_lo = vsraq_n_s32(vacc0_lo, vbicq_s32(vacc0_lo, vzero_shift_mask), 31);
        vacc1_lo = vsraq_n_s32(vacc1_lo, vbicq_s32(vacc1_lo, vze...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vst1_i8`

```
        if (N & 8) {
            SUI::vst1_i8(OutputC, i8x8);
            OutputC += 8;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vst1_lane_i8`

```
        if (N & 1) {
            SUI::template vst1_lane_i8<0>(OutputC, i8x8);
        }
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vst1_lane_u16_ex`

```
        if (N & 2) {
            vst1_lane_u16_ex((uint16_t*)OutputC, SUI::vreinterpret_u16_i8(i8x8), 0, 8);
            OutputC += 2;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vst1_lane_u32_ex`

```
        if (N & 4) {
            vst1_lane_u32_ex((uint32_t*)OutputC, SUI::vreinterpret_u32_i8(i8x8), 0, 8);
            OutputC += 4;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vst1q_i8`

```

        SUI::vst1q_i8(OutputC, vc0);
        SUI::vst1q_i8(OutputC + 16, vc1);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vsubl_i8`

```
        const typename SUI::i8x8_t VectorB0 = SUI::vmov_n_i8(*InputB);
        const int16x8_t vb_s16x8 = SUI::vreinterpretq_s16_i16(SUI::vsubl_i8(Vec...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `vzero_shift_mask`

```
    const int32x4_t vright_shift = vmovq_n_s32(-Shift); // vld1q_dup_s32(&right_shift);
    const int32x4_t vzero_shift_mask = vreinterpretq_s32_u32(v...
```

[↑ Back to docs](qladd_cpp_docs.md)


## W

### `while`

```

    while (N >= 32) {
        int32x4_t vacc0_lo, vacc0_hi, vacc1_lo, vacc1_hi, vacc2_lo, vacc2_hi, vacc3_lo, vacc3_hi;
```

[↑ Back to docs](qladd_cpp_docs.md)


## Z

### `ZeroPoint`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_cpp_docs.md)

### `ZeroPointA`

```
    float ScaleA,
    int32_t ZeroPointA,
    const DataType* InputB,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `ZeroPointB`

```
    float ScaleB,
    int32_t ZeroPointB,
    float ScaleC,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `ZeroPointC`

```
    float ScaleC,
    int32_t ZeroPointC,
    DataType* OutputC,
```

[↑ Back to docs](qladd_cpp_docs.md)

### `zero`

```
    const int32x4_t vright_shift = vmovq_n_s32(-Shift); // vld1q_dup_s32(&right_shift);
    const int32x4_t vzero_shift_mask = vreinterpretq_s32_u32(v...
```

[↑ Back to docs](qladd_cpp_docs.md)


## _

### `_mm_add_ps`

```
        vb_lo = _mm_set1_ps((float)*InputB);
        VectorFixedPart = _mm_add_ps(VectorFixedPart, _mm_mul_ps(vb_lo, VectorScaleRatio_BC));
    }
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_cvtepi32_ps`

```
        InputA += 8;
        va_lo = _mm_cvtepi32_ps(MlasShiftRightInt32<DataType>(_mm_unpacklo_epi16(va_i16x8, va_i16x8), 24));
        va_hi = _mm_c...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_cvtps_epi32`

```
        if (IsScalarB) {
            r_lo = _mm_cvtps_epi32(_mm_add_ps(VectorFixedPart, _mm_mul_ps(va_lo, VectorScaleRatio_AC)));
            r_hi = _...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_cvtsi128_si32`

```
        if (N & 4) {
            *(int*)OutputC = _mm_cvtsi128_si32(vc);
            N -= 4;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_loadl_epi64`

```
    while (N >= 8) {
        const auto va_low_half = _mm_loadl_epi64((const MLAS_INT32X4*)InputA);
        const auto va_i16x8 = _mm_unpacklo_epi8(va...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_mul_ps`

```
        vb_lo = _mm_set1_ps((float)*InputB);
        VectorFixedPart = _mm_add_ps(VectorFixedPart, _mm_mul_ps(vb_lo, VectorScaleRatio_BC));
    }
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_packs_epi32`

```
        }
        const auto vc_i16x8 = _mm_packs_epi32(r_lo, r_hi);
        MLAS_INT32X4 vc = MlasPackS16_128<DataType>(vc_i16x8, vc_i16x8);
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_set1_ps`

```
    if (IsScalarB) {
        vb_lo = _mm_set1_ps((float)*InputB);
        VectorFixedPart = _mm_add_ps(VectorFixedPart, _mm_mul_ps(vb_lo, VectorScaleR...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_shuffle_epi32`

```
            OutputC += 4;
            vc = _mm_shuffle_epi32(vc, _MM_SHUFFLE(0, 3, 2, 1));
        }
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_storel_epi64`

```
        N -= 8;
        _mm_storel_epi64((MLAS_INT32X4*)OutputC, vc);
        OutputC += 8;
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_unpackhi_epi16`

```
        va_lo = _mm_cvtepi32_ps(MlasShiftRightInt32<DataType>(_mm_unpacklo_epi16(va_i16x8, va_i16x8), 24));
        va_hi = _mm_cvtepi32_ps(MlasShiftR...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_unpacklo_epi16`

```
        InputA += 8;
        va_lo = _mm_cvtepi32_ps(MlasShiftRightInt32<DataType>(_mm_unpacklo_epi16(va_i16x8, va_i16x8), 24));
        va_hi = _mm_c...
```

[↑ Back to docs](qladd_cpp_docs.md)

### `_mm_unpacklo_epi8`

```
        const auto va_low_half = _mm_loadl_epi64((const MLAS_INT32X4*)InputA);
        const auto va_i16x8 = _mm_unpacklo_epi8(va_low_half, va_low_hal...
```

[↑ Back to docs](qladd_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
