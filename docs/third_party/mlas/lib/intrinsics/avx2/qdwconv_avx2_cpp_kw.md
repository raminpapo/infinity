# Keywords Index: qdwconv_avx2.cpp

**Source:** `third_party/mlas/lib/intrinsics/avx2/qdwconv_avx2.cpp`
**Total Keywords:** 141

---


## A

### `AVX2`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Accumulator`

```

            __m256i Accumulator0 = _mm256_setzero_si256();
            __m256i Accumulator1 = _mm256_setzero_si256();
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Accumulator0`

```

            __m256i Accumulator0 = _mm256_setzero_si256();
            __m256i Accumulator1 = _mm256_setzero_si256();
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Accumulator1`

```
            __m256i Accumulator0 = _mm256_setzero_si256();
            __m256i Accumulator1 = _mm256_setzero_si256();
            size_t ChannelKernel...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `above`

```

            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the inter...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `accumulators`

```
            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the interl...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `and`

```
                // implementation ends up being faster for some CPUs than
                // extending to 32-bits and using PMULLD.
                __...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## B

### `because`

```
            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the interl...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `being`

```
                // order to emulate the SSE 4.1 PMULLD instruction, however this
                // implementation ends up being faster for some CPUs ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `bit`

```
                // implementation ends up being faster for some CPUs than
                // extending to 32-bits and using PMULLD.
                __...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `bits`

```
                // implementation ends up being faster for some CPUs than
                // extending to 32-bits and using PMULLD.
                __...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## C

### `CPUs`

```
                // order to emulate the SSE 4.1 PMULLD instruction, however this
                // implementation ends up being faster for some CPUs ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `ChannelKernelOffset`

```
            __m256i Accumulator1 = _mm256_setzero_si256();
            size_t ChannelKernelOffset = ChannelOffset;

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `ChannelOffset`

```

        size_t ChannelOffset = 0;
        size_t c = Channels;
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Channels`

```
    int32_t* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `const`

```
MlasConvDepthwiseKernelAvx2(
    const InputType* const* Input,
    InputType InputZeroPoint,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `convolution`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `cpp`

```

    qdwconv_avx2.cpp

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## D

### `depthwise`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## E

### `else`

```
                    InputVector = _mm256_cvtepi8_epi16(_mm_loadu_si128((const __m128i*)&Input[k][ChannelOffset]));
                } else {
          ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `emulate`

```
                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, how...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `ends`

```
                // order to emulate the SSE 4.1 PMULLD instruction, however this
                // implementation ends up being faster for some CPUs ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `expected`

```
            // is per 128-bit half of the __m256i register. Reorder the results
            // now to get the expected sequential order.
            _...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `extending`

```
                // implementation ends up being faster for some CPUs than
                // extending to 32-bits and using PMULLD.
                __...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## F

### `Filter`

```

template<typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `FilterType`

```

template<typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `FilterValue`

```
                int32_t InputValue = int32_t(Input[k][ChannelOffset]) - InputZeroPoint;
                int32_t FilterValue = int32_t(Filter[ChannelKe...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `FilterVector`

```

                __m256i FilterVector;

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `FilterZeroPoint`

```
    const FilterType* Filter,
    FilterType FilterZeroPoint,
    int32_t* Output,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `FilterZeroPointVector`

```
    const __m256i InputZeroPointVector = _mm256_set1_epi16(InputZeroPoint);
    const __m256i FilterZeroPointVector = _mm256_set1_epi16(FilterZeroPoin...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `faster`

```
                // order to emulate the SSE 4.1 PMULLD instruction, however this
                // implementation ends up being faster for some CPUs ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `for`

```

            for (size_t k = 0; k < KernelSize; k++) {

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## G

### `get`

```
            // is per 128-bit half of the __m256i register. Reorder the results
            // now to get the expected sequential order.
            _...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## H

### `half`

```
            // the accumulators in a swizzled layout, because the interleaving
            // is per 128-bit half of the __m256i register. Reorder the...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `however`

```
                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, how...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## I

### `Input`

```

template<typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `InputType`

```

template<typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `InputValue`

```

                int32_t InputValue = int32_t(Input[k][ChannelOffset]) - InputZeroPoint;
                int32_t FilterValue = int32_t(Filter[ChannelK...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `InputVector`

```

                __m256i InputVector;
                if (std::is_signed<InputType>::value) {
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `InputZeroPoint`

```
    const InputType* const* Input,
    InputType InputZeroPoint,
    const FilterType* Filter,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `InputZeroPointVector`

```
{
    const __m256i InputZeroPointVector = _mm256_set1_epi16(InputZeroPoint);
    const __m256i FilterZeroPointVector = _mm256_set1_epi16(FilterZeroPo...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `implementation`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `implements`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `instruction`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `instructions`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `int32_t`

```
    FilterType FilterZeroPoint,
    int32_t* Output,
    size_t Channels,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `int8_t`

```
MLASCALL
MlasConvDepthwiseKernelAvx2<uint8_t, int8_t>(
    const uint8_t* const* Input,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `integer`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `interleaving`

```

            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the inter...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `intermediate`

```

            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the inter...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `is_signed`

```
                __m256i InputVector;
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm256_cvtepi8_epi16(_m...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## K

### `KernelSize`

```
    size_t OutputCount,
    size_t KernelSize
    )
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `kernels`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `layout`

```
            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the interl...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `leaves`

```

            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the inter...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasConvDepthwiseKernelAvx2(
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `MlasConvDepthwiseKernelAvx2`

```
MLASCALL
MlasConvDepthwiseKernelAvx2(
    const InputType* const* Input,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Multiply0`

```
                __m256i MultiplyHighWords = _mm256_mulhi_epi16(InputVector, FilterVector);
                __m256i Multiply0 = _mm256_unpacklo_epi16(M...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Multiply1`

```
                __m256i Multiply0 = _mm256_unpacklo_epi16(MultiplyLowWords, MultiplyHighWords);
                __m256i Multiply1 = _mm256_unpackhi_ep...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `MultiplyHighWords`

```
                __m256i MultiplyLowWords = _mm256_mullo_epi16(InputVector, FilterVector);
                __m256i MultiplyHighWords = _mm256_mulhi_epi...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `MultiplyLowWords`

```
                // extending to 32-bits and using PMULLD.
                __m256i MultiplyLowWords = _mm256_mullo_epi16(InputVector, FilterVector);
  ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `module`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `now`

```
            // is per 128-bit half of the __m256i register. Reorder the results
            // now to get the expected sequential order.
            _...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## O

### `Output`

```
    FilterType FilterZeroPoint,
    int32_t* Output,
    size_t Channels,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `OutputCount`

```
    size_t Channels,
    size_t OutputCount,
    size_t KernelSize
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `order`

```
                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, how...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `original`

```

                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, ho...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## P

### `PMULHW`

```

                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, ho...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `PMULLD`

```
                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, how...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `PMULLW`

```

                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, ho...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `per`

```
            // the accumulators in a swizzled layout, because the interleaving
            // is per 128-bit half of the __m256i register. Reorder the...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## Q

### `qdwconv_avx2`

```

    qdwconv_avx2.cpp

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `quantized`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## R

### `Reorder`

```
            // the accumulators in a swizzled layout, because the interleaving
            // is per 128-bit half of the __m256i register. Reorder the...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Reorder0`

```
            // now to get the expected sequential order.
            __m256i Reorder0 = _mm256_permute2x128_si256(Accumulator0, Accumulator1, 0x20);
 ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `Reorder1`

```
            __m256i Reorder0 = _mm256_permute2x128_si256(Accumulator0, Accumulator1, 0x20);
            __m256i Reorder1 = _mm256_permute2x128_si256(A...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `register`

```
            // the accumulators in a swizzled layout, because the interleaving
            // is per 128-bit half of the __m256i register. Reorder the...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `results`

```

            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the inter...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## S

### `SSE`

```

                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, ho...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `SSE2`

```

                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, ho...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `sequential`

```
            // is per 128-bit half of the __m256i register. Reorder the results
            // now to get the expected sequential order.
            _...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `size_t`

```
    int32_t* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `some`

```
                // order to emulate the SSE 4.1 PMULLD instruction, however this
                // implementation ends up being faster for some CPUs ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `std`

```
                __m256i InputVector;
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm256_cvtepi8_epi16(_m...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `swizzled`

```
            // N.B. The above interleaving of the intermediate results leaves
            // the accumulators in a swizzled layout, because the interl...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## T

### `The`

```

                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, ho...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `This`

```

    This module implements the quantized integer depthwise convolution kernels.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `template`

```

template<typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `than`

```
                // order to emulate the SSE 4.1 PMULLD instruction, however this
                // implementation ends up being faster for some CPUs ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `this`

```
                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, how...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `typename`

```

template<typename InputType, typename FilterType>
void
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## U

### `uint8_t`

```
MLASCALL
MlasConvDepthwiseKernelAvx2<uint8_t, int8_t>(
    const uint8_t* const* Input,
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `used`

```

                // N.B. The original SSE2 implementation used PMULLW/PMULHW in
                // order to emulate the SSE 4.1 PMULLD instruction, ho...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `uses`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `using`

```
                // implementation ends up being faster for some CPUs than
                // extending to 32-bits and using PMULLD.
                __...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## V

### `value`

```
                __m256i InputVector;
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm256_cvtepi8_epi16(_m...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `void`

```
template<typename InputType, typename FilterType>
void
MLASCALL
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## W

### `while`

```

    while (OutputCount > 0) {

```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


## _

### `__m128i`

```
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm256_cvtepi8_epi16(_mm_loadu_si128((const __m128i*)&Input[...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `__m256i`

```
{
    const __m256i InputZeroPointVector = _mm256_set1_epi16(InputZeroPoint);
    const __m256i FilterZeroPointVector = _mm256_set1_epi16(FilterZeroPo...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_add_epi32`

```

                Accumulator0 = _mm256_add_epi32(Accumulator0, Multiply0);
                Accumulator1 = _mm256_add_epi32(Accumulator1, Multiply1);
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_castsi256_si128`

```

                InputVector = _mm_sub_epi16(InputVector, _mm256_castsi256_si128(InputZeroPointVector));
                FilterVector = _mm_sub_epi16(...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_cvtepi8_epi16`

```
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm256_cvtepi8_epi16(_mm_loadu_si128((const __m128i*)&Input[...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_cvtepu8_epi16`

```
                } else {
                    InputVector = _mm256_cvtepu8_epi16(_mm_loadu_si128((const __m128i*)&Input[k][ChannelOffset]));
          ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_mulhi_epi16`

```
                __m256i MultiplyLowWords = _mm256_mullo_epi16(InputVector, FilterVector);
                __m256i MultiplyHighWords = _mm256_mulhi_epi...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_mullo_epi16`

```
                // extending to 32-bits and using PMULLD.
                __m256i MultiplyLowWords = _mm256_mullo_epi16(InputVector, FilterVector);
  ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_permute2x128_si256`

```
            // now to get the expected sequential order.
            __m256i Reorder0 = _mm256_permute2x128_si256(Accumulator0, Accumulator1, 0x20);
 ...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_set1_epi16`

```
{
    const __m256i InputZeroPointVector = _mm256_set1_epi16(InputZeroPoint);
    const __m256i FilterZeroPointVector = _mm256_set1_epi16(FilterZeroPo...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_setzero_si256`

```

            __m256i Accumulator0 = _mm256_setzero_si256();
            __m256i Accumulator1 = _mm256_setzero_si256();
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_storeu_si256`

```

            _mm256_storeu_si256((__m256i*)&Output[0], Reorder0);
            _mm256_storeu_si256((__m256i*)&Output[8], Reorder1);
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_sub_epi16`

```

                InputVector = _mm256_sub_epi16(InputVector, InputZeroPointVector);
                FilterVector = _mm256_sub_epi16(FilterVector, Filt...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_unpackhi_epi16`

```
                __m256i Multiply0 = _mm256_unpacklo_epi16(MultiplyLowWords, MultiplyHighWords);
                __m256i Multiply1 = _mm256_unpackhi_ep...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm256_unpacklo_epi16`

```
                __m256i MultiplyHighWords = _mm256_mulhi_epi16(InputVector, FilterVector);
                __m256i Multiply0 = _mm256_unpacklo_epi16(M...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_add_epi32`

```

                Accumulator0 = _mm_add_epi32(Accumulator0, Multiply0);
                Accumulator1 = _mm_add_epi32(Accumulator1, Multiply1);
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_cvtepi8_epi16`

```
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm_cvtepi8_epi16(InputVector);
                } else {
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_cvtepu8_epi16`

```
                } else {
                    InputVector = _mm_cvtepu8_epi16(InputVector);
                }
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_loadl_epi64`

```

                __m128i InputVector = _mm_loadl_epi64((const __m128i*)&Input[k][ChannelOffset]);
                __m128i FilterVector = _mm_loadl_epi...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_loadu_si128`

```
                if (std::is_signed<InputType>::value) {
                    InputVector = _mm256_cvtepi8_epi16(_mm_loadu_si128((const __m128i*)&Input[...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_mulhi_epi16`

```
                __m128i MultiplyLowWords = _mm_mullo_epi16(InputVector, FilterVector);
                __m128i MultiplyHighWords = _mm_mulhi_epi16(Inp...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_mullo_epi16`

```

                __m128i MultiplyLowWords = _mm_mullo_epi16(InputVector, FilterVector);
                __m128i MultiplyHighWords = _mm_mulhi_epi16(In...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_setzero_si128`

```

            __m128i Accumulator0 = _mm_setzero_si128();
            __m128i Accumulator1 = _mm_setzero_si128();
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_storeu_si128`

```

            _mm_storeu_si128((__m128i*)&Output[0], Accumulator0);
            _mm_storeu_si128((__m128i*)&Output[4], Accumulator1);
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_sub_epi16`

```

                InputVector = _mm_sub_epi16(InputVector, _mm256_castsi256_si128(InputZeroPointVector));
                FilterVector = _mm_sub_epi16(...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_unpackhi_epi16`

```
                __m128i Multiply0 = _mm_unpacklo_epi16(MultiplyLowWords, MultiplyHighWords);
                __m128i Multiply1 = _mm_unpackhi_epi16(Mu...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)

### `_mm_unpacklo_epi16`

```
                __m128i MultiplyHighWords = _mm_mulhi_epi16(InputVector, FilterVector);
                __m128i Multiply0 = _mm_unpacklo_epi16(Multipl...
```

[↑ Back to docs](qdwconv_avx2_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
