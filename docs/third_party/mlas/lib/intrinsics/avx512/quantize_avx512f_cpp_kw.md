# Keywords Index: quantize_avx512f.cpp

**Source:** `third_party/mlas/lib/intrinsics/avx512/quantize_avx512f.cpp`
**Total Keywords:** 119

---


## A

### `AVX512`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `AVX512F`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `auto`

```

    auto ScaleVector = _mm512_set1_ps(Scale);
    auto MinimumValueVector = _mm512_set1_ps(float(MinimumValue - ZeroPoint));
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## B

### `buffer`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `buffers`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `const`

```
MlasQuantizeLinearAvx512F(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `constexpr`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::m...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `cpp`

```

    quantize_avx512f.cpp

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `define`

```
#ifndef _MM_K0_REG16
#define _MM_K0_REG16 0xffff
#endif
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `documentation`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## E

### `elements`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `endif`

```
#define _MM_K0_REG16 0xffff
#endif

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## F

### `FloatVector`

```

        auto FloatVector0 = _mm512_loadu_ps(Input);
        auto FloatVector1 = _mm512_loadu_ps(Input + 16);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `FloatVector0`

```

        auto FloatVector0 = _mm512_loadu_ps(Input);
        auto FloatVector1 = _mm512_loadu_ps(Input + 16);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `FloatVector1`

```
        auto FloatVector0 = _mm512_loadu_ps(Input);
        auto FloatVector1 = _mm512_loadu_ps(Input + 16);
        auto FloatVector2 = _mm512_loadu_...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `FloatVector2`

```
        auto FloatVector1 = _mm512_loadu_ps(Input + 16);
        auto FloatVector2 = _mm512_loadu_ps(Input + 32);
        auto FloatVector3 = _mm512_l...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `FloatVector3`

```
        auto FloatVector2 = _mm512_loadu_ps(Input + 32);
        auto FloatVector3 = _mm512_loadu_ps(Input + 48);

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `For`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `float`

```
MlasQuantizeLinearAvx512F(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `formula`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## I

### `Input`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `IntegerVector`

```

        auto IntegerVector0 = _mm512_cvtps_epi32(FloatVector0);
        auto IntegerVector1 = _mm512_cvtps_epi32(FloatVector1);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `IntegerVector0`

```

        auto IntegerVector0 = _mm512_cvtps_epi32(FloatVector0);
        auto IntegerVector1 = _mm512_cvtps_epi32(FloatVector1);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `IntegerVector1`

```
        auto IntegerVector0 = _mm512_cvtps_epi32(FloatVector0);
        auto IntegerVector1 = _mm512_cvtps_epi32(FloatVector1);
        auto IntegerVe...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `IntegerVector2`

```
        auto IntegerVector1 = _mm512_cvtps_epi32(FloatVector1);
        auto IntegerVector2 = _mm512_cvtps_epi32(FloatVector2);
        auto IntegerVe...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `IntegerVector3`

```
        auto IntegerVector2 = _mm512_cvtps_epi32(FloatVector2);
        auto IntegerVector3 = _mm512_cvtps_epi32(FloatVector3);

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `ifndef`

```

#ifndef _MM_K0_REG16
#define _MM_K0_REG16 0xffff
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `implementation`

```
//
// QuantizeLinear implementation using AVX512 intrinsics.
//
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `implements`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `input`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters with AVX512 instructions.
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `instructions`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `int32_t`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::m...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `int8_t`

```
    const float* Input,
    uint8_t* Output,
    size_t N,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `intrinsics`

```
//
// QuantizeLinear implementation using AVX512 intrinsics.
//
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasQuantizeLinearAvx512F(
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MaximumValue`

```
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::max...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MaximumValueVector`

```
    auto MinimumValueVector = _mm512_set1_ps(float(MinimumValue - ZeroPoint));
    auto MaximumValueVector = _mm512_set1_ps(float(MaximumValue - ZeroP...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MinimumValue`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::m...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MinimumValueVector`

```
    auto ScaleVector = _mm512_set1_ps(Scale);
    auto MinimumValueVector = _mm512_set1_ps(float(MinimumValue - ZeroPoint));
    auto MaximumValueVect...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MlasQuantizeLinearAvx512F`

```
MLASCALL
MlasQuantizeLinearAvx512F(
    const float* Input,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MlasQuantizeLinearS8KernelAvx512F`

```
MLASCALL
MlasQuantizeLinearS8KernelAvx512F(
    const float* Input,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `MlasQuantizeLinearU8KernelAvx512F`

```
MLASCALL
MlasQuantizeLinearU8KernelAvx512F(
    const float* Input,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `mask`

```

        _mm512_mask_cvtepi32_storeu_epi8(Output, _MM_K0_REG16, IntegerVector0);
        _mm512_mask_cvtepi32_storeu_epi8(Output + 16, _MM_K0_REG16, I...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `max`

```
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::max...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `min`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::m...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `module`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `number`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `numeric_limits`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::m...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## O

### `ONNX`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Output`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `OutputType`

```

template <typename OutputType>
void
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `operator`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `output`

```

    Output - Supplies the output buffer.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## P

### `parameters`

```
    This routine quantizes the input buffer using the supplied quantization
    parameters with AVX512 instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `point`

```

    ZeroPoint - Supplies the quantization zero point value.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `process`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## Q

### `QuantizeLinear`

```
//
// QuantizeLinear implementation using AVX512 intrinsics.
//
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `quantization`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `quantize`

```

    quantize_avx512f.cpp

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `quantize_avx512f`

```

    quantize_avx512f.cpp

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `quantizes`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters with AVX512 instructions.
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `RoundToEven`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `routine`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `routines`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## S

### `Saturate`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Scale`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `ScaleVector`

```

    auto ScaleVector = _mm512_set1_ps(Scale);
    auto MinimumValueVector = _mm512_set1_ps(float(MinimumValue - ZeroPoint));
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `Supplies`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `scale`

```

    Scale - Supplies the quantization scale.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `size_t`

```
    OutputType* Output,
    size_t N,
    float Scale,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `specified`

```

    For quantization formula as specified in the ONNX operator documentation is:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `std`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::m...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `supplied`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters with AVX512 instructions.
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## T

### `This`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `template`

```

template <typename OutputType>
void
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `typename`

```

template <typename OutputType>
void
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## U

### `uint16_t`

```
    if (N > 0) {
        __mmask16 mask = uint16_t((uint32_t(1) << N) - uint32_t(1));
        auto FloatVector = _mm512_maskz_loadu_ps(mask, Input);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `uint32_t`

```
    if (N > 0) {
        __mmask16 mask = uint16_t((uint32_t(1) << N) - uint32_t(1));
        auto FloatVector = _mm512_maskz_loadu_ps(mask, Input);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `uint8_t`

```
    const float* Input,
    uint8_t* Output,
    size_t N,
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `using`

```
//
// QuantizeLinear implementation using AVX512 intrinsics.
//
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `value`

```

    ZeroPoint - Supplies the quantization zero point value.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `void`

```
template <typename OutputType>
void
MLASCALL
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## W

### `while`

```

    while (N >= 64) {

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `with`

```

    This module implements routines to quantize buffers with AVX512F instructions.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## Z

### `ZeroPoint`

```

        Output = Saturate(RoundToEven(Input / Scale) + ZeroPoint)

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `ZeroPointVector`

```
    auto MaximumValueVector = _mm512_set1_ps(float(MaximumValue - ZeroPoint));
    auto ZeroPointVector = _mm512_set1_epi32(ZeroPoint);

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `zero`

```

    ZeroPoint - Supplies the quantization zero point value.

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


## _

### `_mm512_add_epi32`

```

        IntegerVector0 = _mm512_add_epi32(IntegerVector0, ZeroPointVector);
        IntegerVector1 = _mm512_add_epi32(IntegerVector1, ZeroPointVector...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_cvtps_epi32`

```

        auto IntegerVector0 = _mm512_cvtps_epi32(FloatVector0);
        auto IntegerVector1 = _mm512_cvtps_epi32(FloatVector1);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_div_ps`

```

        FloatVector0 = _mm512_div_ps(FloatVector0, ScaleVector);
        FloatVector1 = _mm512_div_ps(FloatVector1, ScaleVector);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_loadu_ps`

```

        auto FloatVector0 = _mm512_loadu_ps(Input);
        auto FloatVector1 = _mm512_loadu_ps(Input + 16);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_mask_cvtepi32_storeu_epi8`

```

        _mm512_mask_cvtepi32_storeu_epi8(Output, _MM_K0_REG16, IntegerVector0);
        _mm512_mask_cvtepi32_storeu_epi8(Output + 16, _MM_K0_REG16, I...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_maskz_loadu_ps`

```
        __mmask16 mask = uint16_t((uint32_t(1) << N) - uint32_t(1));
        auto FloatVector = _mm512_maskz_loadu_ps(mask, Input);
        FloatVecto...
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_max_ps`

```

        FloatVector0 = _mm512_max_ps(FloatVector0, MinimumValueVector);
        FloatVector1 = _mm512_max_ps(FloatVector1, MinimumValueVector);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_min_ps`

```

        FloatVector0 = _mm512_min_ps(FloatVector0, MaximumValueVector);
        FloatVector1 = _mm512_min_ps(FloatVector1, MaximumValueVector);
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_set1_epi32`

```
    auto MaximumValueVector = _mm512_set1_ps(float(MaximumValue - ZeroPoint));
    auto ZeroPointVector = _mm512_set1_epi32(ZeroPoint);

```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)

### `_mm512_set1_ps`

```

    auto ScaleVector = _mm512_set1_ps(Scale);
    auto MinimumValueVector = _mm512_set1_ps(float(MinimumValue - ZeroPoint));
```

[↑ Back to docs](quantize_avx512f_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
