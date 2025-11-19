# Keywords Index: qdwconv.cpp

**Source:** `third_party/mlas/lib/qdwconv.cpp`
**Total Keywords:** 197

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Accumulator`

```
        while (c >= 8) {
            __m128i Accumulator0 = _mm_setzero_si128();
            __m128i Accumulator1 = _mm_setzero_si128();
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Accumulator0`

```
        while (c >= 8) {
            __m128i Accumulator0 = _mm_setzero_si128();
            __m128i Accumulator1 = _mm_setzero_si128();
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Accumulator1`

```
            __m128i Accumulator0 = _mm_setzero_si128();
            __m128i Accumulator1 = _mm_setzero_si128();
            size_t ChannelKernelOffset...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `and`

```
                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving the...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `are`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## B

### `batches`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `bool`

```
    int32_t InputZeroPoint,
    bool InputIsSigned,
    const void* Filter,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `buffer`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## C

### `ChannelKernelOffset`

```
            __m128i Accumulator1 = _mm_setzero_si128();
            size_t ChannelKernelOffset = ChannelOffset;

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `ChannelOffset`

```
    while (OutputCount > 0) {
        size_t ChannelOffset = 0;
        size_t c = Channels;
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Channels`

```
    int32_t* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `ConvDepthwiseS8S8Kernel`

```

            GetMlasPlatform().ConvDepthwiseS8S8Kernel(
                reinterpret_cast<const int8_t* const*>(Input), static_cast<int8_t>(InputZeroPo...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `ConvDepthwiseS8U8Kernel`

```

            GetMlasPlatform().ConvDepthwiseS8U8Kernel(
                reinterpret_cast<const int8_t* const*>(Input), static_cast<int8_t>(InputZeroPo...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `ConvDepthwiseU8S8Kernel`

```

            GetMlasPlatform().ConvDepthwiseU8S8Kernel(
                reinterpret_cast<const uint8_t* const*>(Input), static_cast<uint8_t>(InputZero...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `ConvDepthwiseU8U8Kernel`

```

            GetMlasPlatform().ConvDepthwiseU8U8Kernel(
                reinterpret_cast<const uint8_t* const*>(Input), static_cast<uint8_t>(InputZero...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `channel`

```

    Output - Supplies the output tensor in channels last format.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `channels`

```

    Output - Supplies the output tensor in channels last format.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `columns`

```
    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filter...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `computing`

```

                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving th...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `const`

```
MlasConvDepthwiseKernel(
    const InputType* const* Input,
    InputType InputZeroPoint,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `consume`

```
    KernelSize - Supplies the total number of channel sized kernel elements to
        consume.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `convolution`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `cpp`

```

    qdwconv.cpp

```

[↑ Back to docs](qdwconv_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `data`

```

    InputIsSigned - Supplies true if the input tensor is signed data, else
        false if the input tensor is unsigned data.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `defined`

```
    //
#if defined(MLAS_SSE2_INTRINSICS)
    const __m128i ZeroVector = _mm_setzero_si128();
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `depthwise`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)


## E

### `Emulate`

```

                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving th...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Every`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `each`

```

    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filte...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `either`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `elements`

```

    Input - Supplies an indirection buffer to the elements of the input tensor.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `elif`

```
    const __m128i FilterZeroPointVector = _mm_set1_epi16(FilterZeroPoint);
#elif defined(MLAS_NEON_INTRINSICS)
    const uint8x8_t InputZeroPointVecto...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `else`

```
                    InputVector = _mm_srai_epi16(_mm_unpacklo_epi8(ZeroVector, InputVector), 8);
                } else {
                    InputVec...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `endif`

```
    const __m128i FilterZeroPointVector = __lsx_vreplgr2vr_h(FilterZeroPoint);
#endif

```

[↑ Back to docs](qdwconv_cpp_docs.md)


## F

### `Filter`

```

template <typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `FilterIsSigned`

```
    int32_t FilterZeroPoint,
    bool FilterIsSigned,
    int32_t* Output,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `FilterType`

```

template <typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `FilterValue`

```
                int32_t InputValue = int32_t(Input[k][ChannelOffset]) - InputZeroPoint;
                int32_t FilterValue = int32_t(Filter[ChannelKe...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `FilterVector`

```
                __m128i InputVector = _mm_loadl_epi64((const __m128i*)&Input[k][ChannelOffset]);
                __m128i FilterVector =
              ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `FilterVector16`

```

                int16x8_t FilterVector16;
                if (std::is_signed<FilterType>::value) {
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `FilterZeroPoint`

```
    const FilterType* Filter,
    FilterType FilterZeroPoint,
    int32_t* Output,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `FilterZeroPointVector`

```
    const __m128i InputZeroPointVector = _mm_set1_epi16(InputZeroPoint);
    const __m128i FilterZeroPointVector = _mm_set1_epi16(FilterZeroPoint);
#e...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `false`

```
    InputIsSigned - Supplies true if the input tensor is signed data, else
        false if the input tensor is unsigned data.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `filter`

```

    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filte...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `for`

```

            for (size_t k = 0; k < KernelSize; k++) {
                __m128i InputVector = _mm_loadl_epi64((const __m128i*)&Input[k][ChannelOffset])...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `format`

```

    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filte...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `from`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `function`

```
    //
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `functionality`

```

                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving th...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `further`

```
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
    //
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## G

### `GetMlasPlatform`

```

            GetMlasPlatform().ConvDepthwiseS8S8Kernel(
                reinterpret_cast<const int8_t* const*>(Input), static_cast<int8_t>(InputZeroPo...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `grouped`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## H

### `HW1O`

```

    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filte...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `high`

```
                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving the...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## I

### `Input`

```

template <typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `InputIsSigned`

```
    int32_t InputZeroPoint,
    bool InputIsSigned,
    const void* Filter,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `InputType`

```

template <typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `InputValue`

```
            for (size_t k = 0; k < KernelSize; k++) {
                int32_t InputValue = int32_t(Input[k][ChannelOffset]) - InputZeroPoint;
        ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `InputVector`

```
            for (size_t k = 0; k < KernelSize; k++) {
                __m128i InputVector = _mm_loadl_epi64((const __m128i*)&Input[k][ChannelOffset]);...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `InputVector16`

```

                int16x8_t InputVector16;
                if (std::is_signed<InputType>::value) {
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `InputZeroPoint`

```
    const InputType* const* Input,
    InputType InputZeroPoint,
    const FilterType* Filter,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `InputZeroPointVector`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i InputZeroPointVector = _mm_set1_epi16(InputZeroPoint);
    const __m128i FilterZ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `if`

```
    //
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `implements`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `indirection`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `input`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `int16x8_t`

```

                int16x8_t InputVector16;
                if (std::is_signed<InputType>::value) {
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `int32_t`

```
    FilterType FilterZeroPoint,
    int32_t* Output,
    size_t Channels,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `int32x4_t`

```
        while (c >= 8) {
            int32x4_t Accumulator0 = vdupq_n_s32(0);
            int32x4_t Accumulator1 = vdupq_n_s32(0);
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `int8_t`

```
#elif defined(MLAS_NEON_INTRINSICS)
    const uint8x8_t InputZeroPointVector = vdup_n_u8(uint8_t(InputZeroPoint));
    const uint8x8_t FilterZeroPoint...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `integer`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `interleaving`

```
                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving the...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `is_signed`

```

                if (std::is_signed<InputType>::value) {
                    InputVector = _mm_srai_epi16(_mm_unpacklo_epi8(ZeroVector, InputVector), ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## K

### `KernelSize`

```
    size_t OutputCount,
    size_t KernelSize
    )
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `kernel`

```
    //
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## L

### `LSX`

```
    const uint8x8_t FilterZeroPointVector = vdup_n_u8(uint8_t(FilterZeroPoint));
#elif defined(MLAS_LSX_INTRINSICS)
    const __m128i ZeroVector = __l...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `last`

```

    Output - Supplies the output tensor in channels last format.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `length`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `low`

```

                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving th...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasConvDepthwiseKernel(
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```
    const uint8x8_t FilterZeroPointVector = vdup_n_u8(uint8_t(FilterZeroPoint));
#elif defined(MLAS_LSX_INTRINSICS)
    const __m128i ZeroVector = __l...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MLAS_NEON64_INTRINSICS`

```
                                         vget_low_s16(FilterVector16));
#if defined(MLAS_NEON64_INTRINSICS)
                Accumulator1 = vmlal_high_...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```
    const __m128i FilterZeroPointVector = _mm_set1_epi16(FilterZeroPoint);
#elif defined(MLAS_NEON_INTRINSICS)
    const uint8x8_t InputZeroPointVecto...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
    //
#if defined(MLAS_SSE2_INTRINSICS)
    const __m128i ZeroVector = _mm_setzero_si128();
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MlasConvDepthwise`

```
MLASCALL
MlasConvDepthwiseKernel(
    const InputType* const* Input,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MlasConvDepthwiseGetKernelOutputCnt`

```
    //
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MlasConvDepthwiseKernel`

```
MLASCALL
MlasConvDepthwiseKernel(
    const InputType* const* Input,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Modify`

```
    //
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Multiply0`

```
                __m128i MultiplyHighWords = _mm_mulhi_epi16(InputVector, FilterVector);
                __m128i Multiply0 = _mm_unpacklo_epi16(Multipl...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Multiply1`

```
                __m128i Multiply0 = _mm_unpacklo_epi16(MultiplyLowWords, MultiplyHighWords);
                __m128i Multiply1 = _mm_unpackhi_epi16(Mu...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MultiplyHighWords`

```
                __m128i MultiplyLowWords = _mm_mullo_epi16(InputVector, FilterVector);
                __m128i MultiplyHighWords = _mm_mulhi_epi16(Inp...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `MultiplyLowWords`

```
                // and high parts of the result and interleaving the results.
                __m128i MultiplyLowWords = _mm_mullo_epi16(InputVector, ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `module`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `number`

```
    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filter...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## O

### `Output`

```
    FilterType FilterZeroPoint,
    int32_t* Output,
    size_t Channels,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `OutputCount`

```
    size_t Channels,
    size_t OutputCount,
    size_t KernelSize
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `offset`

```

    InputZeroPoint - Supplies the zero point offset of the input tensor.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `operation`

```

    This routine implements the depthwise convolution operation.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `optimized`

```
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
    //
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `organized`

```

    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filte...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `output`

```
    of length KernelSize that are processed by the kernel to produce a single
    output of length Channels. These batches are then repeated OutputCou...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## P

### `PMULLD`

```

                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving th...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `padding`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `parts`

```
                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving the...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `point`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `pointer`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `points`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `processed`

```
    input tensor or a vector of padding values). These are grouped in batches
    of length KernelSize that are processed by the kernel to produce a s...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `produce`

```
    input tensor or a vector of padding values). These are grouped in batches
    of length KernelSize that are processed by the kernel to produce a s...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## Q

### `qdwconv`

```

    qdwconv.cpp

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `quantized`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `reinterpret_cast`

```
                uint8x8_t InputVector =
                    vld1_u8(reinterpret_cast<const uint8_t*>(&Input[k][ChannelOffset]));
                uint8...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `repeated`

```
    of length KernelSize that are processed by the kernel to produce a single
    output of length Channels. These batches are then repeated OutputCou...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `result`

```
                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving the...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `results`

```
                // N.B. Emulate PMULLD functionality on SSE2 by computing the low
                // and high parts of the result and interleaving the...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `routine`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `routines`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `row`

```

    The filter tensor is organized in HW1O format, so the length of each row of
    the filter tensor is Channels. The number of columns of the filte...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## S

### `SSE2`

```
    //
#if defined(MLAS_SSE2_INTRINSICS)
    const __m128i ZeroVector = _mm_setzero_si128();
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `Supplies`

```

    Input - Supplies an indirection buffer to the elements of the input tensor.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `signed`

```

                if (std::is_signed<InputType>::value) {
                    InputVector = _mm_srai_epi16(_mm_unpacklo_epi8(ZeroVector, InputVector), ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `single`

```
    input tensor or a vector of padding values). These are grouped in batches
    of length KernelSize that are processed by the kernel to produce a s...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `size_t`

```
    int32_t* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `sized`

```

    OutputCount - Supplies the number of channel sized output elements to
        produce.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `static_cast`

```
            GetMlasPlatform().ConvDepthwiseS8S8Kernel(
                reinterpret_cast<const int8_t* const*>(Input), static_cast<int8_t>(InputZeroPoi...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `std`

```

                if (std::is_signed<InputType>::value) {
                    InputVector = _mm_srai_epi16(_mm_unpacklo_epi8(ZeroVector, InputVector), ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `supplied`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## T

### `TODO`

```
    //
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `The`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `These`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `This`

```

    This module implements the quantized integer depthwise convolution routines.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `template`

```

template <typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `tensor`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `that`

```
    input tensor or a vector of padding values). These are grouped in batches
    of length KernelSize that are processed by the kernel to produce a s...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `then`

```
    of length KernelSize that are processed by the kernel to produce a single
    output of length Channels. These batches are then repeated OutputCou...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `this`

```
    //
    // TODO Modify MlasConvDepthwiseGetKernelOutputCnt() function if this kernel
    // is further optimized.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `times`

```
    output of length Channels. These batches are then repeated OutputCount
    times.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `total`

```

    KernelSize - Supplies the total number of channel sized kernel elements to
        consume.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `true`

```

    InputIsSigned - Supplies true if the input tensor is signed data, else
        false if the input tensor is unsigned data.
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `typename`

```

template <typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## U

### `uint8_t`

```
#elif defined(MLAS_NEON_INTRINSICS)
    const uint8x8_t InputZeroPointVector = vdup_n_u8(uint8_t(InputZeroPoint));
    const uint8x8_t FilterZeroPoint...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `uint8x8_t`

```
#elif defined(MLAS_NEON_INTRINSICS)
    const uint8x8_t InputZeroPointVector = vdup_n_u8(uint8_t(InputZeroPoint));
    const uint8x8_t FilterZeroPoint...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `unsigned`

```
    InputIsSigned - Supplies true if the input tensor is signed data, else
        false if the input tensor is unsigned data.

```

[↑ Back to docs](qdwconv_cpp_docs.md)


## V

### `Value`

```
            for (size_t k = 0; k < KernelSize; k++) {
                int32_t InputValue = int32_t(Input[k][ChannelOffset]) - InputZeroPoint;
        ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `value`

```

                if (std::is_signed<InputType>::value) {
                    InputVector = _mm_srai_epi16(_mm_unpacklo_epi8(ZeroVector, InputVector), ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `values`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vdup_n_u8`

```
#elif defined(MLAS_NEON_INTRINSICS)
    const uint8x8_t InputZeroPointVector = vdup_n_u8(uint8_t(InputZeroPoint));
    const uint8x8_t FilterZeroPoint...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vdupq_n_s32`

```
        while (c >= 8) {
            int32x4_t Accumulator0 = vdupq_n_s32(0);
            int32x4_t Accumulator1 = vdupq_n_s32(0);
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vector`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vget_high_s16`

```
#else
                Accumulator1 = vmlal_s16(Accumulator1, vget_high_s16(InputVector16),
                                         vget_high_s16(Filt...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vget_low_s16`

```

                Accumulator0 = vmlal_s16(Accumulator0, vget_low_s16(InputVector16),
                                         vget_low_s16(FilterVecto...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vld1_u8`

```
                uint8x8_t InputVector =
                    vld1_u8(reinterpret_cast<const uint8_t*>(&Input[k][ChannelOffset]));
                uint8...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vmlal_high_s16`

```
#if defined(MLAS_NEON64_INTRINSICS)
                Accumulator1 = vmlal_high_s16(Accumulator1, InputVector16, FilterVector16);
#else
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vmlal_s16`

```

                Accumulator0 = vmlal_s16(Accumulator0, vget_low_s16(InputVector16),
                                         vget_low_s16(FilterVecto...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `void`

```
template <typename InputType, typename FilterType>
void
MLASCALL
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vreinterpret_s8_u8`

```
                if (std::is_signed<InputType>::value) {
                    InputVector16 = vsubl_s8(vreinterpret_s8_u8(InputVector),
                ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vreinterpretq_s16_u16`

```
                    InputVector16 =
                        vreinterpretq_s16_u16(vsubl_u8(InputVector, InputZeroPointVector));
                }
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vst1q_s32`

```

            vst1q_s32(&Output[0], Accumulator0);
            vst1q_s32(&Output[4], Accumulator1);
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vsubl_s8`

```
                if (std::is_signed<InputType>::value) {
                    InputVector16 = vsubl_s8(vreinterpret_s8_u8(InputVector),
                ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `vsubl_u8`

```
                    InputVector16 =
                        vreinterpretq_s16_u16(vsubl_u8(InputVector, InputZeroPointVector));
                }
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## W

### `while`

```

    while (OutputCount > 0) {
        size_t ChannelOffset = 0;
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## Z

### `ZeroVector`

```
#if defined(MLAS_SSE2_INTRINSICS)
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i InputZeroPointVector = _mm_set1_epi16(InputZer...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `zero`

```
#if defined(MLAS_SSE2_INTRINSICS)
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i InputZeroPointVector = _mm_set1_epi16(InputZer...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


## _

### `__m128i`

```
#if defined(MLAS_SSE2_INTRINSICS)
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i InputZeroPointVector = _mm_set1_epi16(InputZer...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_add_epi32`

```

                Accumulator0 = _mm_add_epi32(Accumulator0, Multiply0);
                Accumulator1 = _mm_add_epi32(Accumulator1, Multiply1);
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_loadl_epi64`

```
            for (size_t k = 0; k < KernelSize; k++) {
                __m128i InputVector = _mm_loadl_epi64((const __m128i*)&Input[k][ChannelOffset]);...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_mulhi_epi16`

```
                __m128i MultiplyLowWords = _mm_mullo_epi16(InputVector, FilterVector);
                __m128i MultiplyHighWords = _mm_mulhi_epi16(Inp...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_mullo_epi16`

```
                // and high parts of the result and interleaving the results.
                __m128i MultiplyLowWords = _mm_mullo_epi16(InputVector, ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_set1_epi16`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i InputZeroPointVector = _mm_set1_epi16(InputZeroPoint);
    const __m128i FilterZ...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_setzero_si128`

```
#if defined(MLAS_SSE2_INTRINSICS)
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i InputZeroPointVector = _mm_set1_epi16(InputZer...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_srai_epi16`

```
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm_srai_epi16(_mm_unpacklo_epi8(ZeroVector, InputVector), 8...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_storeu_si128`

```

            _mm_storeu_si128((__m128i*)&Output[0], Accumulator0);
            _mm_storeu_si128((__m128i*)&Output[4], Accumulator1);
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_sub_epi16`

```

                InputVector = _mm_sub_epi16(InputVector, InputZeroPointVector);
                FilterVector = _mm_sub_epi16(FilterVector, FilterZero...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_unpackhi_epi16`

```
                __m128i Multiply0 = _mm_unpacklo_epi16(MultiplyLowWords, MultiplyHighWords);
                __m128i Multiply1 = _mm_unpackhi_epi16(Mu...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_unpacklo_epi16`

```
                __m128i MultiplyHighWords = _mm_mulhi_epi16(InputVector, FilterVector);
                __m128i Multiply0 = _mm_unpacklo_epi16(Multipl...
```

[↑ Back to docs](qdwconv_cpp_docs.md)

### `_mm_unpacklo_epi8`

```
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm_srai_epi16(_mm_unpacklo_epi8(ZeroVector, InputVector), 8...
```

[↑ Back to docs](qdwconv_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
