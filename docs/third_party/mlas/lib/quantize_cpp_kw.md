# Keywords Index: quantize.cpp

**Source:** `third_party/mlas/lib/quantize.cpp`
**Total Keywords:** 463

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Afterwards`

```
    // Instead, emulate by sign-extending the first 16-bits of each packed 32-bit element.
    // Afterwards, can use _mm_packs_epi32, which is availa...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Assumes`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `adapted`

```
            //
            // Use the fast rounding trick adapted from XNNPACK: bias the floating
            // point value by the first floating poi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `add`

```
    auto IntegerVector = vcvtnq_s32_f32(FloatVector);
    IntegerVector = vaddq_s32(IntegerVector, ZeroPointVector);
#elif defined(MLAS_LSX_INTRINSICS...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `adjusted`

```
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `again`

```
            // Pack the integers with saturation to 16-bit values and shift by
            // the zero point, then pack the integers again to bytes.
 ...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `already`

```
    // Copies the lower element of the vector into memory (Output).
    // Expects that the 32-bit element in lane 0 is already within the valid numer...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `and`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `apply`

```
            //
            // Convert to integer values to float and apply the per-tensor or
            // per-column scaling.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `are`

```
    //
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `arithmetic`

```
    IntegerVector = _mm_slli_epi32(IntegerVector, 16);
    IntegerVector = _mm_srai_epi32(IntegerVector, 16);  // Sign-extend: undo left shift with ri...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `auto`

```
#if defined(MLAS_NEON64_INTRINSICS)
    auto IntegerVector = vcvtnq_s32_f32(FloatVector);
    IntegerVector = vaddq_s32(IntegerVector, ZeroPointVector...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `available`

```
#else
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of e...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `avoid`

```

    // Workaround to avoid 'variable set but not used' message
    MLAS_UNREFERENCED_PARAMETER(PerMatrixScaleVector);
```

[↑ Back to docs](quantize_cpp_docs.md)


## B

### `Bias`

```
    size_t OutputLeadingDimension,
    const int32_t* Bias,
    const float* Scale,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `ByteVector`

```
    WordVector = vuzp1q_u16(WordVector, WordVector);
    uint8x16_t ByteVector = vreinterpretq_u8_u16(WordVector);
    ByteVector = vuzp1q_u8(ByteVect...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `because`

```
#else
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of e...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `been`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `bias`

```

        const int32_t* bias = Bias;
        const float* scale = PerColumnScale ? Scale : nullptr;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `bit`

```
{
    // Copies the lower 8-bit element of the vector into memory (Output).
    vst1q_lane_u8(Output, vreinterpretq_u8_s32(IntegerVector), 0);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `bits`

```
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of each pa...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `bool`

```

template<bool Signed>
void
```

[↑ Back to docs](quantize_cpp_docs.md)

### `bottom`

```
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `buffer`

```

    This module implements routines to quantize buffers.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `buffers`

```

    This module implements routines to quantize buffers.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `but`

```

    // Workaround to avoid 'variable set but not used' message
    MLAS_UNREFERENCED_PARAMETER(PerMatrixScaleVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `byte`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `bytes`

```
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `bytes_high_bit`

```
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_high_bit = 0x80808080;
       ...
```

[↑ Back to docs](quantize_cpp_docs.md)


## C

### `CHECK`

```
{
    //TO BE CHECK
    float min_f = float(std::numeric_limits<OutputType>::lowest() - ZeroPoint);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Cannot`

```
#else
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of e...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `CharVector`

```
            auto ShortVector1 = vec_pack(IntegerOutVector2, IntegerOutVector3);
            auto CharVector = vec_pack(ShortVector0, ShortVector1);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Convert`

```
    //
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Copies`

```
{
    // Copies the lower 4 packed elements of the vector into memory (Output).

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `CountM`

```
    size_t StartN,
    size_t CountM,
    size_t CountN
```

[↑ Back to docs](quantize_cpp_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN
    )
```

[↑ Back to docs](quantize_cpp_docs.md)

### `can`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `char`

```
        const __m128i first_8_bytes_mask = _mm_set_epi32(0, 0, bytes_high_bit, bytes_high_bit);
        _mm_maskmoveu_si128(IntegerVector, first_8_byt...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `clamp`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `cols`

```

        // Process 16 cols at a time

```

[↑ Back to docs](quantize_cpp_docs.md)

### `column`

```
        //
        // Process 16 columns of the matrices at a time.
        //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `columns`

```
        //
        // Process 16 columns of the matrices at a time.
        //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `com`

```
    // Afterwards, can use _mm_packs_epi32, which is available on SSE2.
    // See: https://stackoverflow.com/a/11028244

```

[↑ Back to docs](quantize_cpp_docs.md)

### `configured`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `const`

```

    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outp...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `constexpr`

```

    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outp...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `cpp`

```

    quantize.cpp

```

[↑ Back to docs](quantize_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `data`

```
            //
            // Load the input data and optionally add the per-column bias.
            //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `default`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `defined`

```

#if defined(MLAS_NEON64_INTRINSICS) || defined(MLAS_SSE2_INTRINSICS) || \
    defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](quantize_cpp_docs.md)

### `documentation`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `does`

```
#if defined(MLAS_TARGET_IX86)
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_...
```

[↑ Back to docs](quantize_cpp_docs.md)


## E

### `Expects`

```
    // Copies the lower element of the vector into memory (Output).
    // Expects that the 32-bit element in lane 0 is already within the valid numer...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Extract`

```
            // fractional bits. The add operation performs the "round to nearest
            // even". Extract the mantissa bits from this floating po...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `each`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `eight`

```
    // Swizzle the least significant u16 from each int32_t element to the
    // bottom eight bytes of the vector register.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `either`

```
#if defined(MLAS_NEON64_INTRINSICS)
    // N.B. FMINNM and FMAXNM returns the numeric value if either of the values
    // is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `element`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `elements`

```
{
    // Copies the lower 4 packed elements of the vector into memory (Output).

```

[↑ Back to docs](quantize_cpp_docs.md)

### `elif`

```
    FloatVector = vminnmq_f32(FloatVector, MaximumValueVector);
#elif defined(MLAS_LSX_INTRINSICS)
    FloatVector = __lsx_vfmax_s(FloatVector, Minimu...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `else`

```
    FloatVector = __lsx_vfmin_s(FloatVector, MaximumValueVector);
#else
    // N.B. MINPS and MAXPS returns the value from the second vector if the
```

[↑ Back to docs](quantize_cpp_docs.md)

### `emulate`

```
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of each pa...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `endif`

```
    FloatVector = _mm_min_ps(FloatVector, MaximumValueVector);
#endif

```

[↑ Back to docs](quantize_cpp_docs.md)

### `even`

```
    //
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `extend`

```
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of each pa...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `extending`

```
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of each pa...
```

[↑ Back to docs](quantize_cpp_docs.md)


## F

### `FMAXNM`

```
#if defined(MLAS_NEON64_INTRINSICS)
    // N.B. FMINNM and FMAXNM returns the numeric value if either of the values
    // is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `FMINNM`

```
#if defined(MLAS_NEON64_INTRINSICS)
    // N.B. FMINNM and FMAXNM returns the numeric value if either of the values
    // is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `FloatValue`

```

        float FloatValue = std::nearbyintf(Input[n] / Scale) + float(ZeroPoint);
        FloatValue = std::max(FloatValue, float(MinimumValue));
```

[↑ Back to docs](quantize_cpp_docs.md)

### `FloatVector`

```
MlasQuantizeLinearVector(
    MLAS_FLOAT32X4 FloatVector,
    MLAS_FLOAT32X4 ScaleVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `FloatVector0`

```

            __m128 FloatVector0 = _mm_cvtepi32_ps(IntegerVector0);
            __m128 FloatVector1 = _mm_cvtepi32_ps(IntegerVector1);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `FloatVector1`

```
            __m128 FloatVector0 = _mm_cvtepi32_ps(IntegerVector0);
            __m128 FloatVector1 = _mm_cvtepi32_ps(IntegerVector1);
            __m1...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `FloatVector2`

```
            __m128 FloatVector1 = _mm_cvtepi32_ps(IntegerVector1);
            __m128 FloatVector2 = _mm_cvtepi32_ps(IntegerVector2);
            __m1...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `FloatVector3`

```
            __m128 FloatVector2 = _mm_cvtepi32_ps(IntegerVector2);
            __m128 FloatVector3 = _mm_cvtepi32_ps(IntegerVector3);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `For`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `false`

```
{
    MlasQuantizeLinearInt4Kernel<false>(Input, Output, N, Scale, ZeroPoint);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `fast`

```
            //
            // Use the fast rounding trick adapted from XNNPACK: bias the floating
            // point value by the first floating poi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `finds`

```

    This routine finds the minimum and maximum values of the supplied buffer.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `first`

```
    // N.B. MINPS and MAXPS returns the value from the second vector if the
    // value from the first vector is a NaN.
    FloatVector = _mm_max_ps(...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `first_8_bytes_mask`

```
        constexpr uint32_t bytes_high_bit = 0x80808080;
        const __m128i first_8_bytes_mask = _mm_set_epi32(0, 0, bytes_high_bit, bytes_high_bit)...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `float`

```
    //
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `float32x4_t`

```
{
    const float32x4_t PerMatrixScaleVector = PerColumnScale ? vdupq_n_f32(0) : vld1q_dup_f32(Scale);
    const int16x8_t ZeroPointVector = vdupq_n_s...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `float32x4x4_t`

```

            float32x4x4_t FloatVector;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `floating`

```
            //
            // Use the fast rounding trick adapted from XNNPACK: bias the floating
            // point value by the first floating poi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `for`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `formula`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `four`

```
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `fractional`

```
            // point value by the first floating point value that has no
            // fractional bits. The add operation performs the "round to near...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `from`

```
#else
    // N.B. MINPS and MAXPS returns the value from the second vector if the
    // value from the first vector is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)


## G

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().QuantizeLinearS4Kernel(
#else
```

[↑ Back to docs](quantize_cpp_docs.md)


## H

### `Holds`

```

    // Holds 4 quantized 8bit values that will be packed into the output as packed 4bit values.
    UnpackedType TmpOutput[4] = {};
```

[↑ Back to docs](quantize_cpp_docs.md)

### `has`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `https`

```
    // Afterwards, can use _mm_packs_epi32, which is available on SSE2.
    // See: https://stackoverflow.com/a/11028244

```

[↑ Back to docs](quantize_cpp_docs.md)


## I

### `INT4`

```

// QuantizeLinear INT4 implementation using the C++ runtime.
void
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Input`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `InputLeadingDimension`

```
    const int32_t* Input,
    size_t InputLeadingDimension,
    OutputType* Output,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Instead`

```
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of each pa...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Int4Traits`

```
{
    constexpr int32_t MinimumValue = Int4Traits<Signed>::Min;
    constexpr int32_t MaximumValue = Int4Traits<Signed>::Max;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntValue`

```
        FloatValue = std::min(FloatValue, static_cast<float>(MaximumValue));
        UnpackedType IntValue = static_cast<UnpackedType>(FloatValue);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerOutVector`

```

            auto IntegerOutVector0 = vec_signed(FloatVector0);
            auto IntegerOutVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerOutVector0`

```

            auto IntegerOutVector0 = vec_signed(FloatVector0);
            auto IntegerOutVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerOutVector1`

```
            auto IntegerOutVector0 = vec_signed(FloatVector0);
            auto IntegerOutVector1 = vec_signed(FloatVector1);
            auto Integer...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerOutVector2`

```
            auto IntegerOutVector1 = vec_signed(FloatVector1);
            auto IntegerOutVector2 = vec_signed(FloatVector2);
            auto Integer...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerOutVector3`

```
            auto IntegerOutVector2 = vec_signed(FloatVector2);
            auto IntegerOutVector3 = vec_signed(FloatVector3);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerValue`

```

                int32_t IntegerValue = *RowInput++;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerVector`

```
#if defined(MLAS_NEON64_INTRINSICS)
    auto IntegerVector = vcvtnq_s32_f32(FloatVector);
    IntegerVector = vaddq_s32(IntegerVector, ZeroPointVector...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerVector0`

```

            __m128i IntegerVector0 = _mm_loadu_si128((const __m128i*)&RowInput[0]);
            __m128i IntegerVector1 = _mm_loadu_si128((const __m12...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerVector1`

```
            __m128i IntegerVector0 = _mm_loadu_si128((const __m128i*)&RowInput[0]);
            __m128i IntegerVector1 = _mm_loadu_si128((const __m128...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerVector2`

```
            __m128i IntegerVector1 = _mm_loadu_si128((const __m128i*)&RowInput[4]);
            __m128i IntegerVector2 = _mm_loadu_si128((const __m128...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `IntegerVector3`

```
            __m128i IntegerVector2 = _mm_loadu_si128((const __m128i*)&RowInput[8]);
            __m128i IntegerVector3 = _mm_loadu_si128((const __m128...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `implementation`

```
//
// QuantizeLinear implementation using NEON or SSE2 intrinsics.
//
```

[↑ Back to docs](quantize_cpp_docs.md)

### `implements`

```

    This module implements routines to quantize buffers.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](quantize_cpp_docs.md)

### `input`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `instead`

```
#if defined(MLAS_TARGET_IX86)
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `int16_t`

```
MLAS_INT32X4
MlasQuantizeLinearPackBytes<uint16_t>(
    MLAS_INT32X4 IntegerVector
```

[↑ Back to docs](quantize_cpp_docs.md)

### `int16x8_t`

```

    uint16x8_t WordVector = vreinterpretq_u16_s32(IntegerVector);
    WordVector = vuzp1q_u16(WordVector, WordVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `int16x8x2_t`

```

            int16x8x2_t WordVector;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `int32_t`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `int32x4_t`

```

            int32x4_t IntegerVector;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `int32x4x4_t`

```

            int32x4x4_t IntegerVector;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `int64_t`

```
        static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_v<OutputType, int16_t>);
        vst1q_lane_s64(reinterpret_cast<int64_t*>(...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `int8_t`

```

    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outp...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `integer`

```
    //
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `integers`

```
            //
            // Pack the integers with saturation to 16-bit values and shift by
            // the zero point, then pack the integers ag...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `integervector`

```
MlasQuantizeLinearPackBytes<uint8_t>(
    MLAS_INT32X4 integervector
    )
```

[↑ Back to docs](quantize_cpp_docs.md)

### `into`

```
{
    // Copies the lower 4 packed elements of the vector into memory (Output).

```

[↑ Back to docs](quantize_cpp_docs.md)

### `intrinsics`

```
//
// QuantizeLinear implementation using NEON or SSE2 intrinsics.
//
```

[↑ Back to docs](quantize_cpp_docs.md)

### `is_same_v`

```

    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outp...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `is_signed`

```

            if (std::is_signed<OutputType>::value) {

```

[↑ Back to docs](quantize_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Load`

```

        auto FloatVector = MlasLoadFloat32x4(Input);
        auto IntegerVector = MlasQuantizeLinearVector(FloatVector, ScaleVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `lane`

```
    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outpu...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `least`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `left`

```
    IntegerVector = _mm_slli_epi32(IntegerVector, 16);
    IntegerVector = _mm_srai_epi32(IntegerVector, 16);  // Sign-extend: undo left shift with ri...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `lower`

```
{
    // Copies the lower 4 packed elements of the vector into memory (Output).

```

[↑ Back to docs](quantize_cpp_docs.md)

### `lowest`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](quantize_cpp_docs.md)


## M

### `MAXPS`

```
#else
    // N.B. MINPS and MAXPS returns the value from the second vector if the
    // value from the first vector is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MINPS`

```
#else
    // N.B. MINPS and MAXPS returns the value from the second vector if the
    // value from the first vector is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasQuantizeLinearKernel(
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
MlasQuantizeLinearVector(
    MLAS_FLOAT32X4 FloatVector,
    MLAS_FLOAT32X4 ScaleVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
MLAS_INT32X4
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_INT32X4`

```
MLAS_FORCEINLINE
MLAS_INT32X4
MlasQuantizeLinearVector(
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```
#if defined(MLAS_NEON64_INTRINSICS) || defined(MLAS_SSE2_INTRINSICS) || \
    defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_NEON64_INTRINSICS`

```

#if defined(MLAS_NEON64_INTRINSICS) || defined(MLAS_SSE2_INTRINSICS) || \
    defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_ROUNDING_BIAS_MAGIC`

```

            IntegerValue = int32_t(MlasBitsOfFp32(FloatValue + MLAS_ROUNDING_BIAS_MAGIC)) -
                MLAS_ROUNDING_BIAS_MAGIC_BITS;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_ROUNDING_BIAS_MAGIC_BITS`

```
            IntegerValue = int32_t(MlasBitsOfFp32(FloatValue + MLAS_ROUNDING_BIAS_MAGIC)) -
                MLAS_ROUNDING_BIAS_MAGIC_BITS;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```

#if defined(MLAS_NEON64_INTRINSICS) || defined(MLAS_SSE2_INTRINSICS) || \
    defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_SSE41_INTRINSICS`

```
{
#if defined(MLAS_SSE41_INTRINSICS)
    IntegerVector = _mm_packus_epi32(IntegerVector, IntegerVector);  // 16-bit values packed in lower 8 bytes.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```
{
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().QuantizeLinearS4Kernel(
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_TARGET_IX86`

```

#if defined(MLAS_TARGET_IX86)
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_TARGET_POWER`

```

#if defined(MLAS_TARGET_POWER)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
    // Workaround to avoid 'variable set but not used' message
    MLAS_UNREFERENCED_PARAMETER(PerMatrixScaleVector);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `MXCSR`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Max`

```
    MLAS_FLOAT32X4 MinimumValueVector,
    MLAS_FLOAT32X4 MaximumValueVector,
    MLAS_INT32X4 ZeroPointVector
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MaximumValue`

```
    MLAS_FLOAT32X4 MinimumValueVector,
    MLAS_FLOAT32X4 MaximumValueVector,
    MLAS_INT32X4 ZeroPointVector
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MaximumValueVector`

```
    MLAS_FLOAT32X4 MinimumValueVector,
    MLAS_FLOAT32X4 MaximumValueVector,
    MLAS_INT32X4 ZeroPointVector
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MaximumVector`

```
    auto MinimumVector = vec_splats(MinimumValue);
    auto MaximumVector = vec_splats(MaximumValue);
    auto ZeroPointVector = vec_splats(int32_t(Ze...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Min`

```
    MLAS_FLOAT32X4 ScaleVector,
    MLAS_FLOAT32X4 MinimumValueVector,
    MLAS_FLOAT32X4 MaximumValueVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MinimumValue`

```
    MLAS_FLOAT32X4 ScaleVector,
    MLAS_FLOAT32X4 MinimumValueVector,
    MLAS_FLOAT32X4 MaximumValueVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MinimumValueVector`

```
    MLAS_FLOAT32X4 ScaleVector,
    MLAS_FLOAT32X4 MinimumValueVector,
    MLAS_FLOAT32X4 MaximumValueVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MinimumVector`

```
    auto PerMatrixScaleVector = vec_splats(PerMatrixScaleValue);
    auto MinimumVector = vec_splats(MinimumValue);
    auto MaximumVector = vec_splat...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasBitsOfFp32`

```

            IntegerValue = int32_t(MlasBitsOfFp32(FloatValue + MLAS_ROUNDING_BIAS_MAGIC)) -
                MLAS_ROUNDING_BIAS_MAGIC_BITS;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```

    auto ScaleVector = MlasBroadcastFloat32x4(Scale);
    auto MinimumValueVector = MlasBroadcastFloat32x4(float(MinimumValue - ZeroPoint));
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasBroadcastInt32x4`

```
    auto MaximumValueVector = MlasBroadcastFloat32x4(float(MaximumValue - ZeroPoint));
    auto ZeroPointVector = MlasBroadcastInt32x4(ZeroPoint);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasDivideFloat32x4`

```

    FloatVector = MlasDivideFloat32x4(FloatVector, ScaleVector);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasFindMinMaxElement`

```
MLASCALL
MlasFindMinMaxElement(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasLoadFloat32x4`

```

        auto FloatVector = MlasLoadFloat32x4(Input);
        auto IntegerVector = MlasQuantizeLinearVector(FloatVector, ScaleVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasPackInt4Elements`

```
        MlasQuantizeLinearStore4PackedValues<UnpackedType>(IntegerVector, &TmpOutput[0]);
        MlasPackInt4Elements(Output++, TmpOutput[0], TmpOutp...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinear`

```
MLAS_INT32X4
MlasQuantizeLinearVector(
    MLAS_FLOAT32X4 FloatVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearInt4`

```
MLASCALL
MlasQuantizeLinearInt4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearInt4Kernel`

```
MLASCALL
MlasQuantizeLinearInt4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearKernel`

```
MLASCALL
MlasQuantizeLinearKernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearPackBytes`

```
MLAS_INT32X4
MlasQuantizeLinearPackBytes(
    MLAS_INT32X4 IntegerVector
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearS16Kernel`

```
MLASCALL
MlasQuantizeLinearS16Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearS4`

```
MLASCALL
MlasQuantizeLinearS4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearS4Kernel`

```
MLASCALL
MlasQuantizeLinearS4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearS8Kernel`

```
MLASCALL
MlasQuantizeLinearS8Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearStore4PackedValues`

```
void
MlasQuantizeLinearStore4PackedValues(
    MLAS_INT32X4 IntegerVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearStoreSingleValue`

```
void
MlasQuantizeLinearStoreSingleValue(
    MLAS_INT32X4 IntegerVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearU16Kernel`

```
MLASCALL
MlasQuantizeLinearU16Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearU4`

```
MLASCALL
MlasQuantizeLinearU4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearU4Kernel`

```
MLASCALL
MlasQuantizeLinearU4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearU8Kernel`

```
MLASCALL
MlasQuantizeLinearU8Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasQuantizeLinearVector`

```
MLAS_INT32X4
MlasQuantizeLinearVector(
    MLAS_FLOAT32X4 FloatVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasReduceMinimumMaximumF32Kernel`

```
#else
    MlasReduceMinimumMaximumF32Kernel(Input, Min, Max, N);
#endif
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasReinterpretAsFloat32x4`

```
    float max_f = float(std::numeric_limits<OutputType>::max() - ZeroPoint);
    const __m128 PerMatrixScaleVector = PerColumnScale ? MlasReinterpretA...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasRequantizeOutput`

```
MLASCALL
MlasRequantizeOutput(
    const int32_t* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `MlasSetInt4Element`

```
        MlasQuantizeLinearStoreSingleValue<UnpackedType>(IntegerVector, &TmpOutput[0]);
        MlasSetInt4Element<UnpackedType>(Output, n, TmpOutput[...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `mantissa`

```
            // fractional bits. The add operation performs the "round to nearest
            // even". Extract the mantissa bits from this floating po...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `matrices`

```
        //
        // Process 16 columns of the matrices at a time.
        //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `matrix`

```
    //
    // Step through each row of the output matrix.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `max`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `max_f`

```
    float min_f = float(std::numeric_limits<OutputType>::lowest() - ZeroPoint);
    float max_f = float(std::numeric_limits<OutputType>::max() - ZeroP...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `maximum`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `memcpy`

```
            vec_xst(CharVector, 0, OutputBuffer);
            memcpy(RowOutput, OutputBuffer, 4);

```

[↑ Back to docs](quantize_cpp_docs.md)

### `memory`

```
{
    // Copies the lower 4 packed elements of the vector into memory (Output).

```

[↑ Back to docs](quantize_cpp_docs.md)

### `message`

```

    // Workaround to avoid 'variable set but not used' message
    MLAS_UNREFERENCED_PARAMETER(PerMatrixScaleVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `min`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `min_f`

```
    //TO BE CHECK
    float min_f = float(std::numeric_limits<OutputType>::lowest() - ZeroPoint);
    float max_f = float(std::numeric_limits<OutputTy...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `minimum`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](quantize_cpp_docs.md)

### `mode`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `module`

```

    This module implements routines to quantize buffers.

```

[↑ Back to docs](quantize_cpp_docs.md)


## N

### `NEON`

```

#if defined(MLAS_NEON64_INTRINSICS) || defined(MLAS_SSE2_INTRINSICS) || \
    defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](quantize_cpp_docs.md)

### `NaN`

```
    // N.B. FMINNM and FMAXNM returns the numeric value if either of the values
    // is a NaN.
    FloatVector = vmaxnmq_f32(FloatVector, MinimumVal...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Next`

```

        // Next Row
        Input += InputLeadingDimension;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `nearbyintf`

```

        float FloatValue = std::nearbyintf(Input[n] / Scale) + float(ZeroPoint);
        FloatValue = std::max(FloatValue, float(MinimumValue));
```

[↑ Back to docs](quantize_cpp_docs.md)

### `nearest`

```
    //
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `not`

```
#else
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of e...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `nullptr`

```

    if (nullptr != Bias) {
        Bias += StartN;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `number`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `numeric`

```
#if defined(MLAS_NEON64_INTRINSICS)
    // N.B. FMINNM and FMAXNM returns the numeric value if either of the values
    // is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `numeric_limits`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `numerical`

```
    // Copies the lower element of the vector into memory (Output).
    // Expects that the 32-bit element in lane 0 is already within the valid numer...
```

[↑ Back to docs](quantize_cpp_docs.md)


## O

### `ONNX`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Output`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `OutputBuffer`

```
        while (n >= 4) {
            int8_t OutputBuffer[16];

```

[↑ Back to docs](quantize_cpp_docs.md)

### `OutputLeadingDimension`

```
    OutputType* Output,
    size_t OutputLeadingDimension,
    const int32_t* Bias,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `OutputType`

```

template<typename OutputType>
MLAS_INT32X4
```

[↑ Back to docs](quantize_cpp_docs.md)

### `OutputValue`

```

            uint32_t OutputValue = uint32_t(_mm_cvtsi128_si32(IntegerVector));

```

[↑ Back to docs](quantize_cpp_docs.md)

### `obtain`

```
            // even". Extract the mantissa bits from this floating point value to
            // obtain the rounded integer value.
            //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `operation`

```
            // point value by the first floating point value that has no
            // fractional bits. The add operation performs the "round to near...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `operator`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `optionally`

```
            //
            // Load the input data and optionally add the per-column bias.
            //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `output`

```
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)


## P

### `Pack`

```
MLAS_INT32X4
MlasQuantizeLinearPackBytes(
    MLAS_INT32X4 IntegerVector
```

[↑ Back to docs](quantize_cpp_docs.md)

### `PerColumnScale`

```
    const float* Scale,
    bool PerColumnScale,
    OutputType ZeroPoint,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `PerColumnScaleVector`

```

                float32x4x4_t PerColumnScaleVector;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `PerMatrixScaleValue`

```
{
    float PerMatrixScaleValue = PerColumnScale ? 0.0f : *Scale;
    float MinimumValue = float(std::numeric_limits<OutputType>::lowest() - ZeroPoint...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `PerMatrixScaleVector`

```
{
    const __m128 PerMatrixScaleVector = PerColumnScale ? _mm_setzero_ps() : _mm_load1_ps(Scale);
    const __m128 MinimumValueVector = _mm_set1_ps(f...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Process`

```
        //
        // Process 16 columns of the matrices at a time.
        //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `pack`

```
{
    // Copies the lower 4 packed elements of the vector into memory (Output).

```

[↑ Back to docs](quantize_cpp_docs.md)

### `packed`

```
{
    // Copies the lower 4 packed elements of the vector into memory (Output).

```

[↑ Back to docs](quantize_cpp_docs.md)

### `parameters`

```
    This routine quantizes the input buffer using the supplied quantization
    parameters.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `per`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `performs`

```
            // point value by the first floating point value that has no
            // fractional bits. The add operation performs the "round to near...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `point`

```
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `process`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](quantize_cpp_docs.md)


## Q

### `QuantizeLinear`

```
//
// QuantizeLinear implementation using NEON or SSE2 intrinsics.
//
```

[↑ Back to docs](quantize_cpp_docs.md)

### `QuantizeLinearS16Kernel`

```
MLASCALL
MlasQuantizeLinearS16Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `QuantizeLinearS4Kernel`

```
MLASCALL
MlasQuantizeLinearS4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `QuantizeLinearS8Kernel`

```
MLASCALL
MlasQuantizeLinearS8Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `QuantizeLinearU16Kernel`

```
MLASCALL
MlasQuantizeLinearU16Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `QuantizeLinearU4Kernel`

```
MLASCALL
MlasQuantizeLinearU4Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `QuantizeLinearU8Kernel`

```
MLASCALL
MlasQuantizeLinearU8Kernel(
    const float* Input,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `quantization`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `quantize`

```

    quantize.cpp

```

[↑ Back to docs](quantize_cpp_docs.md)

### `quantized`

```

    // Holds 4 quantized 8bit values that will be packed into the output as packed 4bit values.
    UnpackedType TmpOutput[4] = {};
```

[↑ Back to docs](quantize_cpp_docs.md)

### `quantizes`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](quantize_cpp_docs.md)


## R

### `ReduceMinimumMaximumF32Kernel`

```
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().ReduceMinimumMaximumF32Kernel(Input, Min, Max, N);
#else
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Results`

```
            // Convert the float values to integer using "round to nearest even".
            // Results are saturated to the range of int32_t.
      ...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Returns`

```

    Min - Returns the minimum value of the supplied buffer.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `RoundToEven`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Row`

```

        auto* RowInput = Input;
        auto* RowOutput = Output;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `RowInput`

```

        auto* RowInput = Input;
        auto* RowOutput = Output;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `RowOutput`

```
        auto* RowInput = Input;
        auto* RowOutput = Output;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `range`

```
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `register`

```
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `reinterpret_cast`

```
    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outpu...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `remaining`

```
        //
        // Process the remaining columns of the matrices.
        //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `return`

```
#if defined(MLAS_NEON64_INTRINSICS)
    // N.B. FMINNM and FMAXNM returns the numeric value if either of the values
    // is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `returns`

```
#if defined(MLAS_NEON64_INTRINSICS)
    // N.B. FMINNM and FMAXNM returns the numeric value if either of the values
    // is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `round`

```
    //
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `rounded`

```
            // even". Extract the mantissa bits from this floating point value to
            // obtain the rounded integer value.
            //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `rounding`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `routine`

```

    This module implements routines to quantize buffers.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `routines`

```

    This module implements routines to quantize buffers.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `row`

```
    //
    // Step through each row of the output matrix.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `runtime`

```
//
// QuantizeLinear implementation using the C++ runtime.
//
```

[↑ Back to docs](quantize_cpp_docs.md)


## S

### `SSE2`

```

#if defined(MLAS_NEON64_INTRINSICS) || defined(MLAS_SSE2_INTRINSICS) || \
    defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](quantize_cpp_docs.md)

### `SSE4`

```
{
#if defined(MLAS_SSE41_INTRINSICS)
    IntegerVector = _mm_packus_epi32(IntegerVector, IntegerVector);  // 16-bit values packed in lower 8 bytes.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Saturate`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Scale`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `ScaleValue`

```
{
    float PerMatrixScaleValue = PerColumnScale ? 0.0f : *Scale;
    float MinimumValue = float(std::numeric_limits<OutputType>::lowest() - ZeroPoint...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `ScaleVector`

```
    MLAS_FLOAT32X4 FloatVector,
    MLAS_FLOAT32X4 ScaleVector,
    MLAS_FLOAT32X4 MinimumValueVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `See`

```
    // Afterwards, can use _mm_packs_epi32, which is available on SSE2.
    // See: https://stackoverflow.com/a/11028244

```

[↑ Back to docs](quantize_cpp_docs.md)

### `ShortVector`

```

            auto ShortVector0 = vec_pack(IntegerOutVector0, IntegerOutVector1);
            auto ShortVector1 = vec_pack(IntegerOutVector2, IntegerOu...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `ShortVector0`

```

            auto ShortVector0 = vec_pack(IntegerOutVector0, IntegerOutVector1);
            auto ShortVector1 = vec_pack(IntegerOutVector2, IntegerOu...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `ShortVector1`

```
            auto ShortVector0 = vec_pack(IntegerOutVector0, IntegerOutVector1);
            auto ShortVector1 = vec_pack(IntegerOutVector2, IntegerOut...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Sign`

```
    IntegerVector = _mm_slli_epi32(IntegerVector, 16);
    IntegerVector = _mm_srai_epi32(IntegerVector, 16);  // Sign-extend: undo left shift with ri...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Signed`

```

template<bool Signed>
void
```

[↑ Back to docs](quantize_cpp_docs.md)

### `StartM`

```
    OutputType ZeroPoint,
    size_t StartM,
    size_t StartN,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `StartN`

```
    size_t StartM,
    size_t StartN,
    size_t CountM,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Step`

```
    //
    // Step through each row of the output matrix.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Supplies`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Swizzle`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `saturated`

```
            // Convert the float values to integer using "round to nearest even".
            // Results are saturated to the range of int32_t.
      ...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `saturation`

```
            //
            // Pack the integers with saturation to 16-bit values and shift by
            // the zero point, then pack the integers ag...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `scale`

```

    Scale - Supplies the quantization scale.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `scaling`

```
            // Convert to integer values to float and apply the per-tensor or
            // per-column scaling.
            //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `second`

```
#else
    // N.B. MINPS and MAXPS returns the value from the second vector if the
    // value from the first vector is a NaN.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `set`

```
        constexpr uint32_t bytes_high_bit = 0x80808080;
        const __m128i first_8_bytes_mask = _mm_set_epi32(0, 0, bytes_high_bit, bytes_high_bit)...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `shift`

```
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `sign`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `significant`

```
    //
    // Swizzle the least significant byte from each int32_t element to the
    // bottom four bytes of the vector register.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `size_t`

```
    OutputType* Output,
    size_t N,
    float Scale,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `specified`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_cpp_docs.md)

### `stackoverflow`

```
    // Afterwards, can use _mm_packs_epi32, which is available on SSE2.
    // See: https://stackoverflow.com/a/11028244

```

[↑ Back to docs](quantize_cpp_docs.md)

### `static_assert`

```
    } else {
        static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_v<OutputType, int16_t>);
        vst1q_lane_s64(reinterpret_ca...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `static_cast`

```
    // range of the OutputType.
    *Output = static_cast<OutputType>(__lsx_vpickve2gr_w(IntegerVector, 0));
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `std`

```

    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outp...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `supplied`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `support`

```
#if defined(MLAS_TARGET_IX86)
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_...
```

[↑ Back to docs](quantize_cpp_docs.md)


## T

### `The`

```
            // point value by the first floating point value that has no
            // fractional bits. The add operation performs the "round to near...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `This`

```

    This module implements routines to quantize buffers.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `TmpOutput`

```
    // Holds 4 quantized 8bit values that will be packed into the output as packed 4bit values.
    UnpackedType TmpOutput[4] = {};

```

[↑ Back to docs](quantize_cpp_docs.md)

### `template`

```

template<typename OutputType>
MLAS_INT32X4
```

[↑ Back to docs](quantize_cpp_docs.md)

### `tensor`

```
            //
            // Convert to integer values to float and apply the per-tensor or
            // per-column scaling.
```

[↑ Back to docs](quantize_cpp_docs.md)

### `that`

```
    // Copies the lower element of the vector into memory (Output).
    // Expects that the 32-bit element in lane 0 is already within the valid numer...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `then`

```
    // Convert the float values to integer using "round to nearest even" and
    // then shift the output range using the zero point value.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `this`

```
            // fractional bits. The add operation performs the "round to nearest
            // even". Extract the mantissa bits from this floating po...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `through`

```
    //
    // Step through each row of the output matrix.
    //
```

[↑ Back to docs](quantize_cpp_docs.md)

### `time`

```
//
// QuantizeLinear implementation using the C++ runtime.
//
```

[↑ Back to docs](quantize_cpp_docs.md)

### `tmp`

```
    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `tmp1`

```

    __m128i tmp, tmp1;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `tmp2`

```
    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `tmp3`

```
                __m128i zero = __lsx_vldi(0);
                __m128i tmp, tmp2, tmp3;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `trick`

```
            //
            // Use the fast rounding trick adapted from XNNPACK: bias the floating
            // point value by the first floating poi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `true`

```
{
    MlasQuantizeLinearInt4Kernel<true>(Input, Output, N, Scale, ZeroPoint);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `type_traits`

```

#include <type_traits>

```

[↑ Back to docs](quantize_cpp_docs.md)

### `typename`

```

template<typename OutputType>
MLAS_INT32X4
```

[↑ Back to docs](quantize_cpp_docs.md)


## U

### `UINT4`

```

// QuantizeLinear UINT4 implementation using the C++ runtime.
void
```

[↑ Back to docs](quantize_cpp_docs.md)

### `UnpackedType`

```
    constexpr int32_t MaximumValue = Int4Traits<Signed>::Max;
    using UnpackedType = typename Int4Traits<Signed>::UnpackedType;

```

[↑ Back to docs](quantize_cpp_docs.md)

### `Use`

```
            //
            // Use the fast rounding trick adapted from XNNPACK: bias the floating
            // point value by the first floating poi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `u16`

```

    uint16x8_t WordVector = vreinterpretq_u16_s32(IntegerVector);
    WordVector = vuzp1q_u16(WordVector, WordVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `uint16_t`

```
MLAS_INT32X4
MlasQuantizeLinearPackBytes<uint16_t>(
    MLAS_INT32X4 IntegerVector
```

[↑ Back to docs](quantize_cpp_docs.md)

### `uint16x8_t`

```

    uint16x8_t WordVector = vreinterpretq_u16_s32(IntegerVector);
    WordVector = vuzp1q_u16(WordVector, WordVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `uint32_t`

```
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_high_bit = 0x80808080;
       ...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `uint8_t`

```

    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outp...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `uint8x16_t`

```
    WordVector = vuzp1q_u16(WordVector, WordVector);
    uint8x16_t ByteVector = vreinterpretq_u8_u16(WordVector);
    ByteVector = vuzp1q_u8(ByteVect...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_cpp_docs.md)

### `undo`

```
    IntegerVector = _mm_slli_epi32(IntegerVector, 16);
    IntegerVector = _mm_srai_epi32(IntegerVector, 16);  // Sign-extend: undo left shift with ri...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `unsigned`

```
            // Pack the integers with saturation to 16-bit values and shift by
            // the zero point, then pack the integers again to unsigned...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `until`

```
#else
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of e...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `use`

```
#else
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of e...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `used`

```

    // Workaround to avoid 'variable set but not used' message
    MLAS_UNREFERENCED_PARAMETER(PerMatrixScaleVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `using`

```
//
// QuantizeLinear implementation using NEON or SSE2 intrinsics.
//
```

[↑ Back to docs](quantize_cpp_docs.md)


## V

### `Value`

```
    MLAS_FLOAT32X4 ScaleVector,
    MLAS_FLOAT32X4 MinimumValueVector,
    MLAS_FLOAT32X4 MaximumValueVector,
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vaddq_s32`

```
    auto IntegerVector = vcvtnq_s32_f32(FloatVector);
    IntegerVector = vaddq_s32(IntegerVector, ZeroPointVector);
#elif defined(MLAS_LSX_INTRINSICS...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `val`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `valid`

```
    // Copies the lower element of the vector into memory (Output).
    // Expects that the 32-bit element in lane 0 is already within the valid numer...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `value`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `values`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `variable`

```

    // Workaround to avoid 'variable set but not used' message
    MLAS_UNREFERENCED_PARAMETER(PerMatrixScaleVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vcombine_s16`

```

            int16x8_t WordVector = vcombine_s16(vqmovn_s32(IntegerVector), vdup_n_s16(0));
            WordVector = vqaddq_s16(WordVector, ZeroPointV...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vcombine_u8`

```
            if (std::is_signed<OutputType>::value) {
                ByteVector = vcombine_u8(vreinterpret_u8_s8(vqmovn_s16(WordVector)), vdup_n_u8(0)...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vcvtnq_s32_f32`

```
#if defined(MLAS_NEON64_INTRINSICS)
    auto IntegerVector = vcvtnq_s32_f32(FloatVector);
    IntegerVector = vaddq_s32(IntegerVector, ZeroPointVector...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vcvtq_f32_s32`

```

            FloatVector.val[0] = vcvtq_f32_s32(IntegerVector.val[0]);
            FloatVector.val[1] = vcvtq_f32_s32(IntegerVector.val[1]);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vdup_n_s16`

```

            int16x8_t WordVector = vcombine_s16(vqmovn_s32(IntegerVector), vdup_n_s16(0));
            WordVector = vqaddq_s16(WordVector, ZeroPointV...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vdup_n_u8`

```
            if (std::is_signed<OutputType>::value) {
                ByteVector = vcombine_u8(vreinterpret_u8_s8(vqmovn_s16(WordVector)), vdup_n_u8(0)...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vdupq_n_f32`

```
{
    const float32x4_t PerMatrixScaleVector = PerColumnScale ? vdupq_n_f32(0) : vld1q_dup_f32(Scale);
    const int16x8_t ZeroPointVector = vdupq_n_s...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vdupq_n_s16`

```
    const float32x4_t PerMatrixScaleVector = PerColumnScale ? vdupq_n_f32(0) : vld1q_dup_f32(Scale);
    const int16x8_t ZeroPointVector = vdupq_n_s16...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_add`

```
            if (bias != nullptr) {
                IntegerVector0 = vec_add(IntegerVector0, vec_xl(0, &bias[0]));
                IntegerVector1 = vec...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_ctf`

```

            auto FloatVector0 = vec_ctf(IntegerVector0, 0);
            auto FloatVector1 = vec_ctf(IntegerVector1, 0);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_max`

```

            FloatVector0 = vec_max(FloatVector0, MinimumVector);
            FloatVector1 = vec_max(FloatVector1, MinimumVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_min`

```

            FloatVector0 = vec_min(FloatVector0, MaximumVector);
            FloatVector1 = vec_min(FloatVector1, MaximumVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_mul`

```
            if (scale != nullptr) {
                FloatVector0 = vec_mul(FloatVector0, vec_xl(0, &scale[0]));
                FloatVector1 = vec_mul...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_pack`

```

            auto ShortVector0 = vec_pack(IntegerOutVector0, IntegerOutVector1);
            auto ShortVector1 = vec_pack(IntegerOutVector2, IntegerOu...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_round`

```

            FloatVector0 = vec_round(FloatVector0);
            FloatVector1 = vec_round(FloatVector1);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_signed`

```

            auto IntegerOutVector0 = vec_signed(FloatVector0);
            auto IntegerOutVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_splats`

```

    auto PerMatrixScaleVector = vec_splats(PerMatrixScaleValue);
    auto MinimumVector = vec_splats(MinimumValue);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_xl`

```

            auto IntegerVector0 = vec_xl(0, &RowInput[0]);
            auto IntegerVector1 = vec_xl(0, &RowInput[4]);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vec_xst`

```

            vec_xst(CharVector, 0, (int8_t *) RowOutput);
            RowOutput += 16;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vector`

```
    //
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vld1q_dup_f32`

```
#if defined(MLAS_NEON64_INTRINSICS)
        auto FloatVector = vld1q_dup_f32(Input + n);
#elif defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vld1q_dup_s32`

```

                IntegerVector = vld1q_dup_s32(RowInput);
                RowInput += 1;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vld1q_f32`

```

                PerColumnScaleVector.val[0] = vld1q_f32(&scale[0]);
                PerColumnScaleVector.val[1] = vld1q_f32(&scale[4]);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vld1q_s32`

```

            IntegerVector.val[0] = vld1q_s32(&RowInput[0]);
            IntegerVector.val[1] = vld1q_s32(&RowInput[4]);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vmaxnmq_f32`

```
    // is a NaN.
    FloatVector = vmaxnmq_f32(FloatVector, MinimumValueVector);
    FloatVector = vminnmq_f32(FloatVector, MaximumValueVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vminnmq_f32`

```
    FloatVector = vmaxnmq_f32(FloatVector, MinimumValueVector);
    FloatVector = vminnmq_f32(FloatVector, MaximumValueVector);
#elif defined(MLAS_LSX...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vmulq_f32`

```

                FloatVector.val[0] = vmulq_f32(FloatVector.val[0], PerColumnScaleVector.val[0]);
                FloatVector.val[1] = vmulq_f32(Float...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `void`

```
template <typename OutputType>
void
MlasQuantizeLinearStore4PackedValues(
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vqaddq_s16`

```

            WordVector.val[0] = vqaddq_s16(WordVector.val[0], ZeroPointVector);
            WordVector.val[1] = vqaddq_s16(WordVector.val[1], ZeroPoi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vqmovn_high_s16`

```
                vst1q_s8(reinterpret_cast<int8_t*>(RowOutput),
                         vqmovn_high_s16(vqmovn_s16(WordVector.val[0]), WordVector.val[...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vqmovn_high_s32`

```

            WordVector.val[0] = vqmovn_high_s32(vqmovn_s32(IntegerVector.val[0]), IntegerVector.val[1]);
            WordVector.val[1] = vqmovn_high_...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vqmovn_s16`

```
                vst1q_s8(reinterpret_cast<int8_t*>(RowOutput),
                         vqmovn_high_s16(vqmovn_s16(WordVector.val[0]), WordVector.val[...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vqmovn_s32`

```

            WordVector.val[0] = vqmovn_high_s32(vqmovn_s32(IntegerVector.val[0]), IntegerVector.val[1]);
            WordVector.val[1] = vqmovn_high_...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vqmovun_high_s16`

```
                vst1q_u8(reinterpret_cast<uint8_t*>(RowOutput),
                         vqmovun_high_s16(vqmovun_s16(WordVector.val[0]), WordVector.v...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vqmovun_s16`

```
                vst1q_u8(reinterpret_cast<uint8_t*>(RowOutput),
                         vqmovun_high_s16(vqmovun_s16(WordVector.val[0]), WordVector.v...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpret_u8_s8`

```
            if (std::is_signed<OutputType>::value) {
                ByteVector = vcombine_u8(vreinterpret_u8_s8(vqmovn_s16(WordVector)), vdup_n_u8(0)...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_s16_s32`

```

    int16x8_t WordVector = vreinterpretq_s16_s32(IntegerVector);
    WordVector = vuzp1q_s16(WordVector, WordVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_s32_s16`

```
    WordVector = vuzp1q_s16(WordVector, WordVector);
    return vreinterpretq_s32_s16(WordVector);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_s32_u16`

```
    WordVector = vuzp1q_u16(WordVector, WordVector);
    return vreinterpretq_s32_u16(WordVector);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_s32_u8`

```

    return vreinterpretq_s32_u8(ByteVector);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_s64_s32`

```
        static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_v<OutputType, int16_t>);
        vst1q_lane_s64(reinterpret_cast<int64_t*>(...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_s8_s32`

```
    // Copies the lower 8-bit element of the vector into memory (Output).
    vst1q_lane_s8(Output, vreinterpretq_s8_s32(IntegerVector), 0);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_u16_s32`

```

    uint16x8_t WordVector = vreinterpretq_u16_s32(IntegerVector);
    WordVector = vuzp1q_u16(WordVector, WordVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_u32_u8`

```
                vst1q_lane_u32(reinterpret_cast<uint32_t*>(RowOutput),
                               vreinterpretq_u32_u8(ByteVector), 0);
          ...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_u8_s32`

```
    // Copies the lower 8-bit element of the vector into memory (Output).
    vst1q_lane_u8(Output, vreinterpretq_u8_s32(IntegerVector), 0);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vreinterpretq_u8_u16`

```
    WordVector = vuzp1q_u16(WordVector, WordVector);
    uint8x16_t ByteVector = vreinterpretq_u8_u16(WordVector);
    ByteVector = vuzp1q_u8(ByteVect...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_lane_s16`

```
    // Copies the lower 16-bit element of the vector into memory (Output).
    vst1q_lane_s16(Output, vreinterpretq_s16_s32(IntegerVector), 0);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_lane_s32`

```
    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        vst1q_lane_s32(reinterpret_cast<int32_t*>(Outpu...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_lane_s64`

```
        static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_v<OutputType, int16_t>);
        vst1q_lane_s64(reinterpret_cast<int64_t*>(...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_lane_s8`

```
    // Copies the lower 8-bit element of the vector into memory (Output).
    vst1q_lane_s8(Output, vreinterpretq_s8_s32(IntegerVector), 0);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_lane_u16`

```
    // Copies the lower 16-bit element of the vector into memory (Output).
    vst1q_lane_u16(Output, vreinterpretq_u16_s32(IntegerVector), 0);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_lane_u32`

```

                vst1q_lane_u32(reinterpret_cast<uint32_t*>(RowOutput),
                               vreinterpretq_u32_u8(ByteVector), 0);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_lane_u8`

```
    // Copies the lower 8-bit element of the vector into memory (Output).
    vst1q_lane_u8(Output, vreinterpretq_u8_s32(IntegerVector), 0);
}
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_s8`

```
            if (std::is_signed<OutputType>::value) {
                vst1q_s8(reinterpret_cast<int8_t*>(RowOutput),
                         vqmovn_hi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vst1q_u8`

```
            } else {
                vst1q_u8(reinterpret_cast<uint8_t*>(RowOutput),
                         vqmovun_high_s16(vqmovun_s16(WordVector....
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vuzp1q_s16`

```
    int16x8_t WordVector = vreinterpretq_s16_s32(IntegerVector);
    WordVector = vuzp1q_s16(WordVector, WordVector);
    return vreinterpretq_s32_s16...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vuzp1q_u16`

```
    uint16x8_t WordVector = vreinterpretq_u16_s32(IntegerVector);
    WordVector = vuzp1q_u16(WordVector, WordVector);
    uint8x16_t ByteVector = vre...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `vuzp1q_u8`

```
    uint8x16_t ByteVector = vreinterpretq_u8_u16(WordVector);
    ByteVector = vuzp1q_u8(ByteVector, ByteVector);

```

[↑ Back to docs](quantize_cpp_docs.md)


## W

### `WordVector`

```

    uint16x8_t WordVector = vreinterpretq_u16_s32(IntegerVector);
    WordVector = vuzp1q_u16(WordVector, WordVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `WordVector0`

```

            __m128i WordVector0;
            __m128i WordVector1;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `WordVector1`

```
            __m128i WordVector0;
            __m128i WordVector1;
            __m128i ByteVector;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `Workaround`

```

    // Workaround to avoid 'variable set but not used' message
    MLAS_UNREFERENCED_PARAMETER(PerMatrixScaleVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `was`

```
#else
    // Cannot use _mm_packus_epi32 because that was not available until SSE4.1.
    // Instead, emulate by sign-extending the first 16-bits of e...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `which`

```
    // Instead, emulate by sign-extending the first 16-bits of each packed 32-bit element.
    // Afterwards, can use _mm_packs_epi32, which is availa...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `while`

```

    while (N >= 4) {

```

[↑ Back to docs](quantize_cpp_docs.md)

### `will`

```

    // Holds 4 quantized 8bit values that will be packed into the output as packed 4bit values.
    UnpackedType TmpOutput[4] = {};
```

[↑ Back to docs](quantize_cpp_docs.md)

### `with`

```
#else
    // N.B. Assumes MXCSR has been configured with the default rounding mode of
    // "round to nearest even".
```

[↑ Back to docs](quantize_cpp_docs.md)

### `within`

```
    // Copies the lower element of the vector into memory (Output).
    // Expects that the 32-bit element in lane 0 is already within the valid numer...
```

[↑ Back to docs](quantize_cpp_docs.md)


## X

### `XNNPACK`

```
            //
            // Use the fast rounding trick adapted from XNNPACK: bias the floating
            // point value by the first floating poi...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `x86`

```
#if defined(MLAS_TARGET_IX86)
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_...
```

[↑ Back to docs](quantize_cpp_docs.md)


## Z

### `ZeroPoint`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_cpp_docs.md)

### `ZeroPointVector`

```
    MLAS_FLOAT32X4 MaximumValueVector,
    MLAS_INT32X4 ZeroPointVector
    )
```

[↑ Back to docs](quantize_cpp_docs.md)

### `zero`

```
    // Scale the input vector and clamp the values to the minimum and maximum
    // range (adjusted by the zero point value).
    //
```

[↑ Back to docs](quantize_cpp_docs.md)


## _

### `__m128`

```

    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `__m128i`

```

    __m128i zero = __lsx_vldi(0);
    __m128i tmp, tmp2;
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_add_epi32`

```
    auto IntegerVector = _mm_cvtps_epi32(FloatVector);
    IntegerVector = _mm_add_epi32(IntegerVector, ZeroPointVector);
#endif
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_cvtepi32_ps`

```

            __m128 FloatVector0 = _mm_cvtepi32_ps(IntegerVector0);
            __m128 FloatVector1 = _mm_cvtepi32_ps(IntegerVector1);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_cvtps_epi32`

```
    // "round to nearest even".
    auto IntegerVector = _mm_cvtps_epi32(FloatVector);
    IntegerVector = _mm_add_epi32(IntegerVector, ZeroPointVecto...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_cvtsi128_si32`

```
    if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
        *(reinterpret_cast<int32_t*>(Output)) = _mm_cvt...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_cvtsi128_si64`

```
#if defined(MLAS_TARGET_IX86)
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_cvtsi32_si128`

```

                IntegerVector = _mm_cvtsi32_si128(IntegerValue);
            }
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_load1_ps`

```
{
    const __m128 PerMatrixScaleVector = PerColumnScale ? _mm_setzero_ps() : _mm_load1_ps(Scale);
    const __m128 MinimumValueVector = _mm_set1_ps(f...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_load_ss`

```
#else
        auto FloatVector = _mm_load_ss(Input + n);
#endif
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_loadu_ps`

```

                FloatVector0 = _mm_mul_ps(FloatVector0, _mm_loadu_ps(&scale[0]));
                FloatVector1 = _mm_mul_ps(FloatVector1, _mm_loadu_p...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_loadu_si128`

```

            __m128i IntegerVector0 = _mm_loadu_si128((const __m128i*)&RowInput[0]);
            __m128i IntegerVector1 = _mm_loadu_si128((const __m12...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_maskmoveu_si128`

```
#if defined(MLAS_TARGET_IX86)
        // x86 does not support _mm_cvtsi128_si64, so use _mm_maskmoveu_si128 instead.
        constexpr uint32_t bytes_...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_max_ps`

```
    // value from the first vector is a NaN.
    FloatVector = _mm_max_ps(FloatVector, MinimumValueVector);
    FloatVector = _mm_min_ps(FloatVector, ...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_min_ps`

```
    FloatVector = _mm_max_ps(FloatVector, MinimumValueVector);
    FloatVector = _mm_min_ps(FloatVector, MaximumValueVector);
#endif
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_mul_ps`

```

                FloatVector0 = _mm_mul_ps(FloatVector0, _mm_loadu_ps(&scale[0]));
                FloatVector1 = _mm_mul_ps(FloatVector1, _mm_loadu_p...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_packs_epi16`

```
{
    IntegerVector = _mm_packs_epi16(IntegerVector, IntegerVector);
    IntegerVector = _mm_packs_epi16(IntegerVector, IntegerVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_packs_epi32`

```
    // Instead, emulate by sign-extending the first 16-bits of each packed 32-bit element.
    // Afterwards, can use _mm_packs_epi32, which is availa...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_packus_epi16`

```
{
    IntegerVector = _mm_packus_epi16(IntegerVector, IntegerVector);
    IntegerVector = _mm_packus_epi16(IntegerVector, IntegerVector);
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_packus_epi32`

```
#if defined(MLAS_SSE41_INTRINSICS)
    IntegerVector = _mm_packus_epi32(IntegerVector, IntegerVector);  // 16-bit values packed in lower 8 bytes.
#els...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_set1_epi32`

```
    const __m128 MaximumValueVector = _mm_set1_ps(float(std::numeric_limits<OutputType>::max() - ZeroPoint));
    const __m128i ZeroPointVector = _mm_...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_set1_ps`

```
    const __m128 PerMatrixScaleVector = PerColumnScale ? _mm_setzero_ps() : _mm_load1_ps(Scale);
    const __m128 MinimumValueVector = _mm_set1_ps(flo...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_set_epi32`

```
        constexpr uint32_t bytes_high_bit = 0x80808080;
        const __m128i first_8_bytes_mask = _mm_set_epi32(0, 0, bytes_high_bit, bytes_high_bit)...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_setzero_ps`

```
{
    const __m128 PerMatrixScaleVector = PerColumnScale ? _mm_setzero_ps() : _mm_load1_ps(Scale);
    const __m128 MinimumValueVector = _mm_set1_ps(f...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_slli_epi32`

```

    IntegerVector = _mm_slli_epi32(IntegerVector, 16);
    IntegerVector = _mm_srai_epi32(IntegerVector, 16);  // Sign-extend: undo left shift with r...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_srai_epi32`

```
    IntegerVector = _mm_slli_epi32(IntegerVector, 16);
    IntegerVector = _mm_srai_epi32(IntegerVector, 16);  // Sign-extend: undo left shift with ri...
```

[↑ Back to docs](quantize_cpp_docs.md)

### `_mm_storeu_si128`

```

            _mm_storeu_si128((__m128i*)RowOutput, ByteVector);
            RowOutput += 16;
```

[↑ Back to docs](quantize_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
