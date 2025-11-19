# Keywords Index: qladd_avx2.cpp

**Source:** `third_party/mlas/lib/intrinsics/avx2/qladd_avx2.cpp`
**Total Keywords:** 138

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `add`

```

    qladd_avx2.cpp

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ahi_i16x16`

```
            const auto alo_i16x16 = _mm256_unpacklo_epi8(va_i8x32, va_i8x32);
            const auto ahi_i16x16 = _mm256_unpackhi_epi8(va_i8x32, va_i8...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ahihi_8xfp32`

```
            const auto ahilo_8xfp32 = _mm256_cvtepi32_ps(MlasShiftRight24Epi32<DataType>(_mm256_unpacklo_epi16(ahi_i16x16, ahi_i16x16)));
            ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ahilo_8xfp32`

```
            const auto ahi_i16x16 = _mm256_unpackhi_epi8(va_i8x32, va_i8x32);
            const auto ahilo_8xfp32 = _mm256_cvtepi32_ps(MlasShiftRight2...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `alo_i16x16`

```
        if (IsScalarB) {
            const auto alo_i16x16 = _mm256_unpacklo_epi8(va_i8x32, va_i8x32);
            const auto ahi_i16x16 = _mm256_unpa...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `alohi_8xfp32`

```
            const auto alolo_8xfp32 = _mm256_cvtepi32_ps(MlasShiftRight24Epi32<DataType>(_mm256_unpacklo_epi16(alo_i16x16, alo_i16x16)));
            ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `alolo_8xfp32`

```
            const auto alo_i16x16 = _mm256_unpacklo_epi8(va_i8x32, va_i8x32);
            const auto alolo_8xfp32 = _mm256_cvtepi32_ps(MlasShiftRight2...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `auto`

```
    if (IsScalarB) {
        const auto vb_f32x8 = _mm256_set1_ps((float)(int32_t)*InputB);
        VectorFixedPart = _mm256_add_ps(VectorFixedPart, _...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `avx2`

```

    qladd_avx2.cpp

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## B

### `bhi_i16x16`

```
            const auto blo_i16x16 = _mm256_unpacklo_epi8(vb_i8x32, vb_i8x32);
            const auto bhi_i16x16 = _mm256_unpackhi_epi8(vb_i8x32, vb_i8...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `blo_i16x16`

```
        } else {
            const auto blo_i16x16 = _mm256_unpacklo_epi8(vb_i8x32, vb_i8x32);
            const auto bhi_i16x16 = _mm256_unpackhi_epi...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `bool`

```

template <typename DataType, bool IsScalarB>
static
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `break`

```
        n -= 32;
        if (n < 0) break;

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `buffer`

```
__m256i
MlasLoad32Bytes(const uint8_t* buffer, int64_t N)
{
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `const`

```
__m256i
MlasLoad32Bytes(const uint8_t* buffer, int64_t N)
{
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `cpp`

```

    qladd_avx2.cpp

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## D

### `DataType`

```

template <typename DataType>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `documentation`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `dup`

```
    } else {
        uint8_t dup[32];
        MlasCopyTailBytes(dup, buffer, (size_t)N);
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## E

### `else`

```
        return _mm256_lddqu_si256((const __m256i*)buffer);
    } else {
        uint8_t dup[32];
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## F

### `For`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `false`

```
    } else {
        MlasQLinearAddKernelAvx2Helper<int8_t, false>(
            InputA, ScaleA, ZeroPointA, InputB, ScaleB, ZeroPointB, ScaleC, ZeroPo...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `float`

```
    const DataType* InputA,
    float ScaleA,
    int32_t ZeroPointA,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `for`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `formula`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## H

### `hihi_f32x8`

```

        __m256 lolo_f32x8, lohi_f32x8, hilo_f32x8, hihi_f32x8;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `hilo_f32x8`

```

        __m256 lolo_f32x8, lohi_f32x8, hilo_f32x8, hihi_f32x8;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## I

### `Input`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `InputA`

```
MlasQLinearAddKernelAvx2Helper(
    const DataType* InputA,
    float ScaleA,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `InputB`

```
    int32_t ZeroPointA,
    const DataType* InputB,
    float ScaleB,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `IsScalarB`

```

template <typename DataType, bool IsScalarB>
static
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `implements`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `include`

```

#include "../../qladd.h"

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `int`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `int32_t`

```
    float ScaleA,
    int32_t ZeroPointA,
    const DataType* InputB,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `int64_t`

```
__m256i
MlasLoad32Bytes(const uint8_t* buffer, int64_t N)
{
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `int8_t`

```
__m256i
MlasShiftRight24Epi32<int8_t>(
    __m256i v
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `intrinsics`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `linear`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `lohi_f32x8`

```

        __m256 lolo_f32x8, lohi_f32x8, hilo_f32x8, hihi_f32x8;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `lolo_f32x8`

```

        __m256 lolo_f32x8, lohi_f32x8, hilo_f32x8, hihi_f32x8;
        if (IsScalarB) {
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasQLinearAddS8KernelAvx2(
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template <typename DataType>
MLAS_FORCEINLINE
static
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MlasCopyTailBytes`

```
        uint8_t dup[32];
        MlasCopyTailBytes(dup, buffer, (size_t)N);
        return _mm256_lddqu_si256((const __m256i*)dup);
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MlasLoad32Bytes`

```
__m256i
MlasLoad32Bytes(const uint8_t* buffer, int64_t N)
{
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MlasPackS16_256`

```
__m256i
MlasPackS16_256(
    __m256i a,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MlasQLinearAddKernelAvx2Helper`

```
void
MlasQLinearAddKernelAvx2Helper(
    const DataType* InputA,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MlasQLinearAddS8KernelAvx2`

```
MLASCALL
MlasQLinearAddS8KernelAvx2(
    const int8_t* InputA,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MlasQLinearAddU8KernelAvx2`

```
MLASCALL
MlasQLinearAddU8KernelAvx2(
    const uint8_t* InputA,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `MlasShiftRight24Epi32`

```
__m256i
MlasShiftRight24Epi32(
    __m256i v
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `mask`

```
        if (k > 0) {
            const __m256i mask = _mm256_cmpgt_epi32(_mm256_set1_epi32(k), _mm256_set_epi32(7, 6, 5, 4, 3, 2, 1, 0));
            ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `module`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## O

### `ONNX`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `Output`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `OutputC`

```
    int32_t ZeroPointC,
    DataType* OutputC,
    size_t N
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `operator`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## P

### `PackedValueC`

```
            auto permuted = _mm256_permutevar8x32_epi32(vc, _mm256_set1_epi32(k));
            uint32_t PackedValueC = (uint32_t)_mm256_extract_epi32(...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `permuted`

```
        if (r > 0) {
            auto permuted = _mm256_permutevar8x32_epi32(vc, _mm256_set1_epi32(k));
            uint32_t PackedValueC = (uint32_t)...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ptrdiff_t`

```
            _mm256_maskstore_epi32((int*)OutputC, mask, vc);
            OutputC += static_cast<ptrdiff_t>(k) * 4;
        }
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## Q

### `qladd`

```

    qladd_avx2.cpp

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `qladd_avx2`

```

    qladd_avx2.cpp

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `quantization`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `quantize`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## R

### `RoundToEven`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `return`

```
{
    return _mm256_srai_epi32(v, 24);
}
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `routines`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## S

### `Saturate`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `Scale`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ScaleA`

```
    const DataType* InputA,
    float ScaleA,
    int32_t ZeroPointA,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ScaleB`

```
    const DataType* InputB,
    float ScaleB,
    int32_t ZeroPointB,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ScaleC`

```
    int32_t ZeroPointB,
    float ScaleC,
    int32_t ZeroPointC,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ScaleRatio_AC`

```
{
    const float ScaleRatio_AC = ScaleA / ScaleC;
    const float ScaleRatio_BC = ScaleB / ScaleC;
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ScaleRatio_BC`

```
    const float ScaleRatio_AC = ScaleA / ScaleC;
    const float ScaleRatio_BC = ScaleB / ScaleC;
    const __m256 VectorScaleRatio_AC = _mm256_set1_p...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `size_t`

```
        uint8_t dup[32];
        MlasCopyTailBytes(dup, buffer, (size_t)N);
        return _mm256_lddqu_si256((const __m256i*)dup);
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `specified`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `static`

```
MLAS_FORCEINLINE
static
__m256i
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `static_cast`

```

    int64_t n = static_cast<int64_t>(N);
    __m256i vc = _mm256_setzero_si256();
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## T

### `This`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `template`

```

template <typename DataType>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `true`

```
    if (IsScalarB) {
        MlasQLinearAddKernelAvx2Helper<int8_t, true>(
            InputA, ScaleA, ZeroPointA, InputB, ScaleB, ZeroPointB, ScaleC,...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `typename`

```

template <typename DataType>
MLAS_FORCEINLINE
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## U

### `uint32_t`

```
            auto permuted = _mm256_permutevar8x32_epi32(vc, _mm256_set1_epi32(k));
            uint32_t PackedValueC = (uint32_t)_mm256_extract_epi32(...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `uint8_t`

```
__m256i
MlasShiftRight24Epi32<uint8_t>(
    __m256i v
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `using`

```

    This module implements routines to quantize linear add using avx2 intrinsics.

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## V

### `VectorFixedPart`

```
    const __m256 VectorScaleRatio_BC = _mm256_set1_ps(ScaleRatio_BC);
    __m256 VectorFixedPart = _mm256_set1_ps((float)ZeroPointC - (ScaleRatio_AC *...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `VectorScaleRatio_AC`

```
    const float ScaleRatio_BC = ScaleB / ScaleC;
    const __m256 VectorScaleRatio_AC = _mm256_set1_ps(ScaleRatio_AC);
    const __m256 VectorScaleRat...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `VectorScaleRatio_BC`

```
    const __m256 VectorScaleRatio_AC = _mm256_set1_ps(ScaleRatio_AC);
    const __m256 VectorScaleRatio_BC = _mm256_set1_ps(ScaleRatio_BC);
    __m256...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `va_i8x32`

```
    while (n > 0) {
        __m256i va_i8x32, vb_i8x32;
        va_i8x32 = MlasLoad32Bytes((const uint8_t*)InputA, n);
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `vb_f32x8`

```
    if (IsScalarB) {
        const auto vb_f32x8 = _mm256_set1_ps((float)(int32_t)*InputB);
        VectorFixedPart = _mm256_add_ps(VectorFixedPart, _...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `vb_i8x32`

```
    while (n > 0) {
        __m256i va_i8x32, vb_i8x32;
        va_i8x32 = MlasLoad32Bytes((const uint8_t*)InputA, n);
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `vc02`

```

        const auto vc02 = _mm256_packs_epi32(_mm256_cvtps_epi32(lolo_f32x8), _mm256_cvtps_epi32(lohi_f32x8));
        const auto vc13 = _mm256_packs_...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `vc13`

```
        const auto vc02 = _mm256_packs_epi32(_mm256_cvtps_epi32(lolo_f32x8), _mm256_cvtps_epi32(lohi_f32x8));
        const auto vc13 = _mm256_packs_e...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `void`

```
static
void
MlasQLinearAddKernelAvx2Helper(
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## W

### `while`

```
    __m256i vc = _mm256_setzero_si256();
    while (n > 0) {
        __m256i va_i8x32, vb_i8x32;
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## Z

### `ZeroPoint`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ZeroPointA`

```
    float ScaleA,
    int32_t ZeroPointA,
    const DataType* InputB,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ZeroPointB`

```
    float ScaleB,
    int32_t ZeroPointB,
    float ScaleC,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `ZeroPointC`

```
    float ScaleC,
    int32_t ZeroPointC,
    DataType* OutputC,
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


## _

### `__m256`

```
static
__m256i
MlasShiftRight24Epi32(
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `__m256i`

```
static
__m256i
MlasShiftRight24Epi32(
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_add_ps`

```
        const auto vb_f32x8 = _mm256_set1_ps((float)(int32_t)*InputB);
        VectorFixedPart = _mm256_add_ps(VectorFixedPart, _mm256_mul_ps(vb_f32x8...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_cmpgt_epi32`

```
        if (k > 0) {
            const __m256i mask = _mm256_cmpgt_epi32(_mm256_set1_epi32(k), _mm256_set_epi32(7, 6, 5, 4, 3, 2, 1, 0));
            ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_cvtepi32_ps`

```
            const auto ahi_i16x16 = _mm256_unpackhi_epi8(va_i8x32, va_i8x32);
            lolo_f32x8 = _mm256_cvtepi32_ps(MlasShiftRight24Epi32<DataTy...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_cvtps_epi32`

```

        const auto vc02 = _mm256_packs_epi32(_mm256_cvtps_epi32(lolo_f32x8), _mm256_cvtps_epi32(lohi_f32x8));
        const auto vc13 = _mm256_packs_...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_extract_epi32`

```
            auto permuted = _mm256_permutevar8x32_epi32(vc, _mm256_set1_epi32(k));
            uint32_t PackedValueC = (uint32_t)_mm256_extract_epi32(...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_fmadd_ps`

```
            hihi_f32x8 = _mm256_cvtepi32_ps(MlasShiftRight24Epi32<DataType>(_mm256_unpackhi_epi16(ahi_i16x16, ahi_i16x16)));
            lolo_f32x8 = ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_lddqu_si256`

```
    if (N >= 32) {
        return _mm256_lddqu_si256((const __m256i*)buffer);
    } else {
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_maskstore_epi32`

```
            const __m256i mask = _mm256_cmpgt_epi32(_mm256_set1_epi32(k), _mm256_set_epi32(7, 6, 5, 4, 3, 2, 1, 0));
            _mm256_maskstore_epi3...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_mul_ps`

```
        const auto vb_f32x8 = _mm256_set1_ps((float)(int32_t)*InputB);
        VectorFixedPart = _mm256_add_ps(VectorFixedPart, _mm256_mul_ps(vb_f32x8...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_packs_epi16`

```
{
    return _mm256_packs_epi16(a, b);
}
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_packs_epi32`

```

        const auto vc02 = _mm256_packs_epi32(_mm256_cvtps_epi32(lolo_f32x8), _mm256_cvtps_epi32(lohi_f32x8));
        const auto vc13 = _mm256_packs_...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_packus_epi16`

```
{
    return _mm256_packus_epi16(a, b);
}
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_permutevar8x32_epi32`

```
        if (r > 0) {
            auto permuted = _mm256_permutevar8x32_epi32(vc, _mm256_set1_epi32(k));
            uint32_t PackedValueC = (uint32_t)...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_set1_epi32`

```
        if (k > 0) {
            const __m256i mask = _mm256_cmpgt_epi32(_mm256_set1_epi32(k), _mm256_set_epi32(7, 6, 5, 4, 3, 2, 1, 0));
            ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_set1_ps`

```
    const float ScaleRatio_BC = ScaleB / ScaleC;
    const __m256 VectorScaleRatio_AC = _mm256_set1_ps(ScaleRatio_AC);
    const __m256 VectorScaleRat...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_set_epi32`

```
        if (k > 0) {
            const __m256i mask = _mm256_cmpgt_epi32(_mm256_set1_epi32(k), _mm256_set_epi32(7, 6, 5, 4, 3, 2, 1, 0));
            ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_setzero_si256`

```
    int64_t n = static_cast<int64_t>(N);
    __m256i vc = _mm256_setzero_si256();
    while (n > 0) {
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_srai_epi32`

```
{
    return _mm256_srai_epi32(v, 24);
}
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_srli_epi32`

```
{
    return _mm256_srli_epi32(v, 24);
}
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_storeu_si256`

```

        _mm256_storeu_si256((__m256i*)OutputC, vc);
        OutputC += 32;
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_unpackhi_epi16`

```
            lolo_f32x8 = _mm256_cvtepi32_ps(MlasShiftRight24Epi32<DataType>(_mm256_unpacklo_epi16(alo_i16x16, alo_i16x16)));
            lohi_f32x8 = ...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_unpackhi_epi8`

```
            const auto alo_i16x16 = _mm256_unpacklo_epi8(va_i8x32, va_i8x32);
            const auto ahi_i16x16 = _mm256_unpackhi_epi8(va_i8x32, va_i8...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_unpacklo_epi16`

```
            const auto ahi_i16x16 = _mm256_unpackhi_epi8(va_i8x32, va_i8x32);
            lolo_f32x8 = _mm256_cvtepi32_ps(MlasShiftRight24Epi32<DataTy...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)

### `_mm256_unpacklo_epi8`

```
        if (IsScalarB) {
            const auto alo_i16x16 = _mm256_unpacklo_epi8(va_i8x32, va_i8x32);
            const auto ahi_i16x16 = _mm256_unpa...
```

[↑ Back to docs](qladd_avx2_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
