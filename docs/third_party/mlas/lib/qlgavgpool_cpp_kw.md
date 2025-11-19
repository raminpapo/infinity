# Keywords Index: qlgavgpool.cpp

**Source:** `third_party/mlas/lib/qlgavgpool.cpp`
**Total Keywords:** 220

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `AccumulateBuffer`

```
    size_t ImageSize,
    int32_t* AccumulateBuffer
    )
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `acc`

```

        int32x4_t vacc_lo = vbias;
        int32x4_t vacc_hi = vzero;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `and`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal than 16!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `auto`

```
        int32x4_t vacc_hi = vzero;
        auto Len = ImageSize;
        for (; Len >= 32; Len -= 32) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `average`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## B

### `Batch`

```
void
MlasQLinearGlobalAveragePoolNhwcSingleBatch(
    const T8Bits* Input,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Bias`

```
    size_t Stride,
    int32_t Bias,
    float Scale,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `batch_input`

```

        const T8Bits* batch_input = Input;
        T8Bits* batch_output = Output;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `batch_output`

```
        const T8Bits* batch_input = Input;
        T8Bits* batch_output = Output;
        Input += Stride * ImageSize;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `bias`

```
    float scale = CheckQLinearGlobalAveragePoolScaleAndSize(ScaleInput, ScaleOutput, ImageSize);
    int32_t bias[] = {-ZeroPointInput * static_cast<i...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `bool`

```
    const int32x4_t vbias = vld1q_dup_s32(&Bias);
    bool finish_one_pass = false;
    const size_t step_next_group = 7 * Stride - (Channels & ~size_...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `both`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `break`

```
            default:
                break;
        }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `buffer`

```

    int32_t* sum_buffer = AccumulateBuffer;
    uint8_t tail_buffer[8] = {0, 0, 0, 0, 0, 0, 0, 0};
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## C

### `CALCULATE_ACCUMULATE_VECTORS`

```

#define CALCULATE_ACCUMULATE_VECTORS()                                                         \
    int32x4_t vacc_lo = finish_one_pass ? vld1q_s32(...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Channels`

```
    int32_t ZeroPointOutput,
    size_t Channels,
    size_t ImageSize,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `CheckQLinearGlobalAveragePoolScaleAndSize`

```
float
CheckQLinearGlobalAveragePoolScaleAndSize(
    float ScaleInput,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `case`

```
    if (scale < 0x1.0p-32f || scale >= 256.0f) {
        // In first case, the scale is too small, ScaleInput/ScaleOutput < 1/256 no matter what
     ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `computation`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "QLinearGlobalAveragePool parameter out of computation range!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `const`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `constant`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `constexpr`

```
            int16x8_t vsum;
            if constexpr (std::is_signed<T8Bits>::value) {

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `cpp`

```

    qlgavgpool.cpp

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## D

### `default`

```
                i6 = (const uint8_t*)ZeroBuffer; /* fall through */
            default:
                break;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `define`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `defined`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## E

### `ElementCount`

```
MLASCALL
MlasQLinearSafePaddingElementCount(
    size_t ElementSize,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `ElementSize`

```
MlasQLinearSafePaddingElementCount(
    size_t ElementSize,
    size_t ElementCount
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `elif`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `else`

```
                vsum = vaddq_s16(vs01, vs23);
            } else {

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `equal`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal than 16!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## F

### `fall`

```
            case 1:
                i1 = (const uint8_t*)ZeroBuffer; /* fall through */
            case 2:
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `fallthrough`

```
                i1 = ZeroBuffer;
                [[fallthrough]];
            case 2:
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `false`

```

    MlasRequantizeOutput(AccumulateBuffer, Channels, Output, Channels, nullptr, &scale, false,
                         static_cast<T8Bits>(ZeroPoint...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `fill_n`

```
        Output += Stride;
        std::fill_n(AccumulateBuffer, Channels, bias);
        for (size_t i = 0; i < ImageSize; ++i) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `finish_one_pass`

```
#define CALCULATE_ACCUMULATE_VECTORS()                                                         \
    int32x4_t vacc_lo = finish_one_pass ? vld1q_s32(a...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `first`

```
    if (scale < 0x1.0p-32f || scale >= 256.0f) {
        // In first case, the scale is too small, ScaleInput/ScaleOutput < 1/256 no matter what
     ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `float`

```
MLAS_FORCEINLINE
float
CheckQLinearGlobalAveragePoolScaleAndSize(
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `for`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## G

### `global`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## H

### `hence`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## I

### `Image`

```
    float ScaleOutput,
    size_t ImageSize
    )
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `ImageSize`

```
    float ScaleOutput,
    size_t ImageSize
    )
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Implementation`

```

// Pure C++ Implementation

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Input`

```
CheckQLinearGlobalAveragePoolScaleAndSize(
    float ScaleInput,
    float ScaleOutput,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `InputU8`

```
    const int32x4_t vzero = vmovq_n_s32(0);
    const uint8_t* InputU8 = (const uint8_t*)(Input);

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `implements`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `int`

```
    float ScaleInput,
    int32_t ZeroPointInput,
    T8Bits* Output,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `int16x8_t`

```

            int16x8_t vsum;
            if constexpr (std::is_signed<T8Bits>::value) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `int32_t`

```
    float ScaleInput,
    int32_t ZeroPointInput,
    T8Bits* Output,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `int32x2_t`

```
        vacc_lo = vaddq_s32(vacc_lo, vacc_hi);
        int32x2_t vacc = vadd_s32(vget_high_s32(vacc_lo), vget_low_s32(vacc_lo));
        *sum_buffer++...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `int32x4_t`

```
    int32_t bias[] = {-ZeroPointInput * static_cast<int32_t>(ImageSize), 0, 0, 0};
    const int32x4_t vbias = vld1q_s32(bias);
    const int32x4_t vz...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `int8_t`

```
    const int32x4_t vzero = vmovq_n_s32(0);
    const uint8_t* InputU8 = (const uint8_t*)(Input);

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `invalid_argument`

```
          ElementSize == 16)) {
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal t...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `is_signed`

```
            int16x8_t vsum;
            if constexpr (std::is_signed<T8Bits>::value) {

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## L

### `LOAD_FULL_CHANNELS`

```
{
#define LOAD_FULL_CHANNELS()           \
    const uint8x8_t vi0 = vld1_u8(i0); \
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `LastOf8`

```
    T8Bits* Output,
    const T8Bits* LastOf8,
    size_t ImageSize,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `LastOf8U8`

```

    const uint8_t* LastOf8U8 = (const uint8_t*)LastOf8;
    const uint8_t* i0 = (const uint8_t*)Input;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Len`

```
        int32x4_t vacc_hi = vzero;
        auto Len = ImageSize;
        for (; Len >= 32; Len -= 32) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `large`

```
    if (ImageSize >= 0x1000000) {
        MLAS_THROW_EX(std::invalid_argument, "QLinearGlobalAveragePool ImageSize too large!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `less`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal than 16!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `linear`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `lowest`

```
        v = std::min(static_cast<int32_t>(std::numeric_limits<T8Bits>::max()), v);
        v = std::max(static_cast<int32_t>(std::numeric_limits<T8Bit...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasQLinearSafePaddingElementCount(
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
float
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```

#elif defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```

#if defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```

#elif defined(MLAS_SSE2_INTRINSICS)

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MLAS_TARGET_IX86`

```
{
#if defined(MLAS_TARGET_IX86)

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MLAS_THROW_EX`

```
          ElementSize == 16)) {
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal t...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MlasQLinearGlobalAveragePoolNchw`

```
MLASCALL
MlasQLinearGlobalAveragePoolNchw(
    const T8Bits* Input,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MlasQLinearGlobalAveragePoolNhwc`

```
void
MlasQLinearGlobalAveragePoolNhwcSingleBatch(
    const T8Bits* Input,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MlasQLinearGlobalAveragePoolNhwcSingleBatch`

```
void
MlasQLinearGlobalAveragePoolNhwcSingleBatch(
    const T8Bits* Input,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MlasQLinearSafePaddingElementCount`

```
MLASCALL
MlasQLinearSafePaddingElementCount(
    size_t ElementSize,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `MlasRequantizeOutput`

```

    MlasRequantizeOutput(AccumulateBuffer, Channels, Output, Channels, nullptr, &scale, false,
                         static_cast<T8Bits>(ZeroPoint...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `make`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `matter`

```
    if (scale < 0x1.0p-32f || scale >= 256.0f) {
        // In first case, the scale is too small, ScaleInput/ScaleOutput < 1/256 no matter what
     ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `max`

```
        int32_t v = static_cast<int32_t>(std::nearbyintf(acc * scale)) + ZeroPointOutput;
        v = std::min(static_cast<int32_t>(std::numeric_limit...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `meaningful`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `memcpy`

```

            memcpy(tail_buffer, InputU8, Len);
            int16x8_t vsum;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `min`

```
        int32_t v = static_cast<int32_t>(std::nearbyintf(acc * scale)) + ZeroPointOutput;
        v = std::min(static_cast<int32_t>(std::numeric_limit...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `module`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `must`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal than 16!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `nearbyintf`

```
        }
        int32_t v = static_cast<int32_t>(std::nearbyintf(acc * scale)) + ZeroPointOutput;
        v = std::min(static_cast<int32_t>(std::num...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `not`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `nullptr`

```

    MlasRequantizeOutput(AccumulateBuffer, Channels, Output, Channels, nullptr, &scale, false,
                         static_cast<T8Bits>(ZeroPoint...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `numeric_limits`

```
        int32_t v = static_cast<int32_t>(std::nearbyintf(acc * scale)) + ZeroPointOutput;
        v = std::min(static_cast<int32_t>(std::numeric_limit...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## O

### `Output`

```
    float ScaleInput,
    float ScaleOutput,
    size_t ImageSize
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Output_zero_point`

```
    float Scale,
    T8Bits Output_zero_point,
    int32_t* AccumulateBuffer,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `out`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `output`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## P

### `PixelsPerIteration`

```

    constexpr size_t PixelsPerIteration = 4;

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Pure`

```

// Pure C++ Implementation

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `parameter`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "QLinearGlobalAveragePool parameter out of computation range!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `pool`

```

    qlgavgpool.cpp

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `power`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal than 16!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## Q

### `QLinearGlobalAveragePool`

```
float
CheckQLinearGlobalAveragePoolScaleAndSize(
    float ScaleInput,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `qlgavgpool`

```

    qlgavgpool.cpp

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `quantized`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## R

### `range`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "QLinearGlobalAveragePool parameter out of computation range!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `return`

```
    }
    return ElementCount + (size_t{256} / ElementSize - 1);
}
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `routines`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## S

### `Scale`

```
float
CheckQLinearGlobalAveragePoolScaleAndSize(
    float ScaleInput,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `ScaleInput`

```
CheckQLinearGlobalAveragePoolScaleAndSize(
    float ScaleInput,
    float ScaleOutput,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `ScaleOutput`

```
    float ScaleInput,
    float ScaleOutput,
    size_t ImageSize
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Size`

```
MlasQLinearSafePaddingElementCount(
    size_t ElementSize,
    size_t ElementCount
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `Stride`

```
    size_t Channels,
    size_t Stride,
    int32_t Bias,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `scale`

```

    float scale = ScaleInput / (ScaleOutput * static_cast<float>(ImageSize));
    if (scale < 0x1.0p-32f || scale >= 256.0f) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `second`

```
        // In first case, the scale is too small, ScaleInput/ScaleOutput < 1/256 no matter what
        // ImageSize In second case, the scale is too ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `size_t`

```

size_t
MLASCALL
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `small`

```
    if (scale < 0x1.0p-32f || scale >= 256.0f) {
        // In first case, the scale is too small, ScaleInput/ScaleOutput < 1/256 no matter what
     ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `static_cast`

```

    float scale = ScaleInput / (ScaleOutput * static_cast<float>(ImageSize));
    if (scale < 0x1.0p-32f || scale >= 256.0f) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `std`

```
          ElementSize == 16)) {
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal t...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `step_next_group`

```
    bool finish_one_pass = false;
    const size_t step_next_group = 7 * Stride - (Channels & ~size_t{7});

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `sum_buffer`

```

    int32_t* sum_buffer = AccumulateBuffer;
    uint8_t tail_buffer[8] = {0, 0, 0, 0, 0, 0, 0, 0};
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `switch`

```

        switch (ImageSize) {
            case 1:
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## T

### `T8Bits`

```

template <typename T8Bits>
void
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `This`

```

    This module implements routines for quantized linear global average pool.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `tail`

```
    int32_t* sum_buffer = AccumulateBuffer;
    uint8_t tail_buffer[8] = {0, 0, 0, 0, 0, 0, 0, 0};
    for (size_t c = Channels; c > 0; c--) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `tail_buffer`

```
    int32_t* sum_buffer = AccumulateBuffer;
    uint8_t tail_buffer[8] = {0, 0, 0, 0, 0, 0, 0, 0};
    for (size_t c = Channels; c > 0; c--) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `template`

```

template <typename T8Bits>
void
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `than`

```
        MLAS_THROW_EX(std::invalid_argument,
                      "ElementSize must be power of 2 and less or equal than 16!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `through`

```
            case 1:
                i1 = (const uint8_t*)ZeroBuffer; /* fall through */
            case 2:
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `too`

```
    if (ImageSize >= 0x1000000) {
        MLAS_THROW_EX(std::invalid_argument, "QLinearGlobalAveragePool ImageSize too large!");
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `true`

```
        }
        finish_one_pass = true;

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `typename`

```

template <typename T8Bits>
void
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## U

### `uint16x8_t`

```

                const uint16x8_t vs01 = vaddl_u8(vi0, vi1);
                const uint16x8_t vs23 = vaddl_u8(vi2, vi3);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `uint8_t`

```
    const int32x4_t vzero = vmovq_n_s32(0);
    const uint8_t* InputU8 = (const uint8_t*)(Input);

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `uint8x8_t`

```

            const uint8x8_t vi0 = vld1_u8(InputU8);
            const uint8x8_t vi1 = vld1_u8(InputU8 + 8);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## V

### `vacc`

```

        int32x4_t vacc_lo = vbias;
        int32x4_t vacc_hi = vzero;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vacc_hi`

```
        int32x4_t vacc_lo = vbias;
        int32x4_t vacc_hi = vzero;
        auto Len = ImageSize;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vacc_lo`

```

        int32x4_t vacc_lo = vbias;
        int32x4_t vacc_hi = vzero;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vadd_s32`

```
        vacc_lo = vaddq_s32(vacc_lo, vacc_hi);
        int32x2_t vacc = vadd_s32(vget_high_s32(vacc_lo), vget_low_s32(vacc_lo));
        *sum_buffer++...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddl_s8`

```

                const int16x8_t vs01 = vaddl_s8(vreinterpret_s8_u8(vi0), vreinterpret_s8_u8(vi1));
                const int16x8_t vs23 = vaddl_s8(vr...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddl_u8`

```

                const uint16x8_t vs01 = vaddl_u8(vi0, vi1);
                const uint16x8_t vs23 = vaddl_u8(vi2, vi3);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddq_s16`

```
                const int16x8_t vs23 = vaddl_s8(vreinterpret_s8_u8(vi2), vreinterpret_s8_u8(vi3));
                vsum = vaddq_s16(vs01, vs23);
     ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddq_s32`

```

        vacc_lo = vaddq_s32(vacc_lo, vacc_hi);
        int32x2_t vacc = vadd_s32(vget_high_s32(vacc_lo), vget_low_s32(vacc_lo));
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddq_u16`

```
                const uint16x8_t vs23 = vaddl_u8(vi2, vi3);
                vsum = vreinterpretq_s16_u16(vaddq_u16(vs01, vs23));
            }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddw_s16`

```

            vacc_lo = vaddw_s16(vacc_lo, vget_low_s16(vsum));
            vacc_hi = vaddw_s16(vacc_hi, vget_high_s16(vsum));
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddw_s8`

```
        const int16x8_t vsum45 = vaddl_s8(vreinterpret_s8_u8(vi4), vreinterpret_s8_u8(vi5));   \
        const int16x8_t vsum016 = vaddw_s8(vsum01, vr...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vaddw_u8`

```
        const uint16x8_t vsum45 = vaddl_u8(vi4, vi5);                                          \
        const uint16x8_t vsum016 = vaddw_u8(vsum01, v...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `value`

```
        // ImageSize In second case, the scale is too large, ScaleInput/ScaleOutput >= 256 no matter
        // what Image Size both case make output ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vbias`

```
    int32_t bias[] = {-ZeroPointInput * static_cast<int32_t>(ImageSize), 0, 0, 0};
    const int32x4_t vbias = vld1q_s32(bias);
    const int32x4_t vz...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vget_high_s16`

```
            vacc_lo = vaddw_s16(vacc_lo, vget_low_s16(vsum));
            vacc_hi = vaddw_s16(vacc_hi, vget_high_s16(vsum));
            InputU8 += 32...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vget_high_s32`

```
        vacc_lo = vaddq_s32(vacc_lo, vacc_hi);
        int32x2_t vacc = vadd_s32(vget_high_s32(vacc_lo), vget_low_s32(vacc_lo));
        *sum_buffer++...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vget_lane_s32`

```
        int32x2_t vacc = vadd_s32(vget_high_s32(vacc_lo), vget_low_s32(vacc_lo));
        *sum_buffer++ = vget_lane_s32(vpadd_s32(vacc, vacc), 0);
   ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vget_low_s16`

```

            vacc_lo = vaddw_s16(vacc_lo, vget_low_s16(vsum));
            vacc_hi = vaddw_s16(vacc_hi, vget_high_s16(vsum));
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vget_low_s32`

```
        vacc_lo = vaddq_s32(vacc_lo, vacc_hi);
        int32x2_t vacc = vadd_s32(vget_high_s32(vacc_lo), vget_low_s32(vacc_lo));
        *sum_buffer++...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vi0`

```

            const uint8x8_t vi0 = vld1_u8(InputU8);
            const uint8x8_t vi1 = vld1_u8(InputU8 + 8);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vi1`

```
            const uint8x8_t vi0 = vld1_u8(InputU8);
            const uint8x8_t vi1 = vld1_u8(InputU8 + 8);
            const uint8x8_t vi2 = vld1_u8(...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vi2`

```
            const uint8x8_t vi1 = vld1_u8(InputU8 + 8);
            const uint8x8_t vi2 = vld1_u8(InputU8 + 16);
            const uint8x8_t vi3 = vld...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vi3`

```
            const uint8x8_t vi2 = vld1_u8(InputU8 + 16);
            const uint8x8_t vi3 = vld1_u8(InputU8 + 24);

```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vi4`

```
    i3 += 8;                           \
    const uint8x8_t vi4 = vld1_u8(i4); \
    i4 += 8;                           \
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vi5`

```
    i4 += 8;                           \
    const uint8x8_t vi5 = vld1_u8(i5); \
    i5 += 8;                           \
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vi6`

```
    i5 += 8;                           \
    const uint8x8_t vi6 = vld1_u8(i6); \
    i6 += 8
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vld1_u8`

```

            const uint8x8_t vi0 = vld1_u8(InputU8);
            const uint8x8_t vi1 = vld1_u8(InputU8 + 8);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vld1q_dup_s32`

```
    uint8_t tail[8] = {0, 0, 0, 0, 0, 0, 0, 0};
    const int32x4_t vbias = vld1q_dup_s32(&Bias);
    bool finish_one_pass = false;
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vld1q_s32`

```
    int32_t bias[] = {-ZeroPointInput * static_cast<int32_t>(ImageSize), 0, 0, 0};
    const int32x4_t vbias = vld1q_s32(bias);
    const int32x4_t vz...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vmovl_s8`

```
            if constexpr (std::is_signed<T8Bits>::value) {
                vsum = vmovl_s8(vreinterpret_s8_u8(vld1_u8(InputU8)));
            } else {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vmovl_u8`

```
            } else {
                vsum = vreinterpretq_s16_u16(vmovl_u8(vld1_u8(InputU8)));
            }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vmovq_n_s32`

```
    const int32x4_t vbias = vld1q_s32(bias);
    const int32x4_t vzero = vmovq_n_s32(0);
    const uint8_t* InputU8 = (const uint8_t*)(Input);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `void`

```
template <typename T8Bits>
void
MLASCALL
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vpadd_s32`

```
        int32x2_t vacc = vadd_s32(vget_high_s32(vacc_lo), vget_low_s32(vacc_lo));
        *sum_buffer++ = vget_lane_s32(vpadd_s32(vacc, vacc), 0);
   ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vreinterpret_s8_u8`

```

                const int16x8_t vs01 = vaddl_s8(vreinterpret_s8_u8(vi0), vreinterpret_s8_u8(vi1));
                const int16x8_t vs23 = vaddl_s8(vr...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vreinterpretq_s16_u16`

```
                const uint16x8_t vs23 = vaddl_u8(vi2, vi3);
                vsum = vreinterpretq_s16_u16(vaddq_u16(vs01, vs23));
            }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vs01`

```

                const int16x8_t vs01 = vaddl_s8(vreinterpret_s8_u8(vi0), vreinterpret_s8_u8(vi1));
                const int16x8_t vs23 = vaddl_s8(vr...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vs23`

```
                const int16x8_t vs01 = vaddl_s8(vreinterpret_s8_u8(vi0), vreinterpret_s8_u8(vi1));
                const int16x8_t vs23 = vaddl_s8(vre...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vshuf`

```
        __m128i vacc = _mm_add_epi32(vacc_lo, vacc_hi);                    // [ D C | B A ]
        __m128i vshuf = _mm_shuffle_epi32(vacc, _MM_SHUFFL...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vst1q_s32`

```

            vst1q_s32(acc, vacc_lo);
            vst1q_s32(acc + 4, vacc_hi);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vsum`

```

            int16x8_t vsum;
            if constexpr (std::is_signed<T8Bits>::value) {
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vsum01`

```
    if constexpr (std::is_signed<T8Bits>::value) {                                             \
        const int16x8_t vsum01 = vaddl_s8(vreinterpre...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vsum016`

```
        const int16x8_t vsum45 = vaddl_s8(vreinterpret_s8_u8(vi4), vreinterpret_s8_u8(vi5));   \
        const int16x8_t vsum016 = vaddw_s8(vsum01, vr...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vsum23`

```
        const int16x8_t vsum01 = vaddl_s8(vreinterpret_s8_u8(vi0), vreinterpret_s8_u8(vi1));   \
        const int16x8_t vsum23 = vaddl_s8(vreinterpre...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vsum2345`

```
        const int16x8_t vsum016 = vaddw_s8(vsum01, vreinterpret_s8_u8(vi6));                   \
        const int16x8_t vsum2345 = vaddq_s16(vsum23, ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vsum45`

```
        const int16x8_t vsum23 = vaddl_s8(vreinterpret_s8_u8(vi2), vreinterpret_s8_u8(vi3));   \
        const int16x8_t vsum45 = vaddl_s8(vreinterpre...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vsums`

```
        __m128i vshuf = _mm_shuffle_epi32(vacc, _MM_SHUFFLE(2, 3, 0, 1));  // [ C D | A B ]
        __m128i vsums = _mm_add_epi32(vacc, vshuf);       ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vxi0`

```

                const __m128i vxi0 = _mm_srai_epi16(_mm_unpacklo_epi8(vzero, vi0), 8);
                const __m128i vxi1 = _mm_srai_epi16(_mm_unpack...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vxi1`

```
                const __m128i vxi0 = _mm_srai_epi16(_mm_unpacklo_epi8(vzero, vi0), 8);
                const __m128i vxi1 = _mm_srai_epi16(_mm_unpackl...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vxi2`

```
                const __m128i vxi1 = _mm_srai_epi16(_mm_unpacklo_epi8(vzero, vi1), 8);
                const __m128i vxi2 = _mm_srai_epi16(_mm_unpackl...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vxi3`

```
                const __m128i vxi2 = _mm_srai_epi16(_mm_unpacklo_epi8(vzero, vi2), 8);
                const __m128i vxi3 = _mm_srai_epi16(_mm_unpackl...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vxi4`

```
    __m128i vxi3;                                                                              \
    __m128i vxi4;                                    ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vxi5`

```
    __m128i vxi4;                                                                              \
    __m128i vxi5;                                    ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vxi6`

```
    __m128i vxi5;                                                                              \
    __m128i vxi6;                                    ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `vzero`

```
    const int32x4_t vbias = vld1q_s32(bias);
    const int32x4_t vzero = vmovq_n_s32(0);
    const uint8_t* InputU8 = (const uint8_t*)(Input);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## W

### `what`

```
    if (scale < 0x1.0p-32f || scale >= 256.0f) {
        // In first case, the scale is too small, ScaleInput/ScaleOutput < 1/256 no matter what
     ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## Z

### `ZeroBuffer`

```
    int32_t* AccumulateBuffer,
    const T8Bits* ZeroBuffer
    )
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `ZeroPointInput`

```
    float ScaleInput,
    int32_t ZeroPointInput,
    T8Bits* Output,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `ZeroPointOutput`

```
    float ScaleOutput,
    int32_t ZeroPointOutput,
    size_t Channels,
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


## _

### `__m128i`

```
    const int32_t bias[] = {-ZeroPointInput * static_cast<int32_t>(ImageSize), 0, 0, 0};
    const auto vbias = _mm_loadu_si128((const __m128i*)&bias)...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_add_epi16`

```
                const __m128i vxi3 = _mm_srai_epi16(_mm_unpacklo_epi8(vzero, vi3), 8);
                const __m128i vsum = _mm_add_epi16(_mm_add_epi1...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_add_epi32`

```
                                                   _mm_add_epi16(vxi2, vxi3));
                vacc_lo = _mm_add_epi32(vacc_lo, _mm_srai_epi32(_mm_unp...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_cvtsi128_si32`

```
        vsums = _mm_add_epi32(vsums, vshuf);
        *sum_buffer++ = _mm_cvtsi128_si32(vsums);
    }
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_loadl_epi64`

```

            const __m128i vi0 = _mm_loadl_epi64((const __m128i*)Input);
            const __m128i vi1 = _mm_loadl_epi64((const __m128i*)(Input + 8));
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_loadu_si128`

```
    const int32_t bias[] = {-ZeroPointInput * static_cast<int32_t>(ImageSize), 0, 0, 0};
    const auto vbias = _mm_loadu_si128((const __m128i*)&bias)...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_set1_epi32`

```
    bool finish_one_pass = false;
    const __m128i vbias = _mm_set1_epi32(Bias);
    const __m128i vzero = _mm_setzero_si128();
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_setzero_si128`

```
    const auto vbias = _mm_loadu_si128((const __m128i*)&bias);
    const auto vzero = _mm_setzero_si128();
    uint8_t buffer[8] = {0, 0, 0, 0, 0, 0, ...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_shuffle_epi32`

```
        __m128i vacc = _mm_add_epi32(vacc_lo, vacc_hi);                    // [ D C | B A ]
        __m128i vshuf = _mm_shuffle_epi32(vacc, _MM_SHUFFL...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_srai_epi16`

```

                const __m128i vxi0 = _mm_srai_epi16(_mm_unpacklo_epi8(vzero, vi0), 8);
                const __m128i vxi1 = _mm_srai_epi16(_mm_unpack...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_srai_epi32`

```
                                                   _mm_add_epi16(vxi2, vxi3));
                vacc_lo = _mm_add_epi32(vacc_lo, _mm_srai_epi32(_mm_unp...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_storeu_si128`

```

            _mm_storeu_si128((__m128i*)acc, vacc_lo);
            _mm_storeu_si128(((__m128i*)acc) + 1, vacc_hi);
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_unpackhi_epi16`

```
                vacc_lo = _mm_add_epi32(vacc_lo, _mm_srai_epi32(_mm_unpacklo_epi16(vzero, vsum), 16));
                vacc_hi = _mm_add_epi32(vacc_hi...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_unpacklo_epi16`

```
                                                   _mm_add_epi16(vxi2, vxi3));
                vacc_lo = _mm_add_epi32(vacc_lo, _mm_srai_epi32(_mm_unp...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)

### `_mm_unpacklo_epi8`

```

                const __m128i vxi0 = _mm_srai_epi16(_mm_unpacklo_epi8(vzero, vi0), 8);
                const __m128i vxi1 = _mm_srai_epi16(_mm_unpack...
```

[↑ Back to docs](qlgavgpool_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
