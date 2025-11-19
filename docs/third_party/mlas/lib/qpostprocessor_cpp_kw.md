# Keywords Index: qpostprocessor.cpp

**Source:** `third_party/mlas/lib/qpostprocessor.cpp`
**Total Keywords:** 119

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `AccumulateMode`

```
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
       ...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `address`

```

    C - Supplies the address of matrix C.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `and`

```
    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## B

### `Bias`

```
{
    if (Bias_) {
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Bias_`

```
{
    if (Bias_) {
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `bias`

```
    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `bool`

```

template<bool HasBias, MLAS_QGEMM_OUTPUT_MODE Mode, MLAS_QUANTIZATION_GRANULARITY QuantGran>
inline
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `CountM`

```
    size_t StartN,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t ldc
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `c_out`

```

        float* c_out = Output;
        const int32_t* c = C;
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `column`

```

    StartN - Supplies the starting column offset relative to the matrix.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `columns`

```

    CountN - Supplies the number of columns of the output matrix to process.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `const`

```
void MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR::Process(
    const int32_t* C,
    size_t StartM,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `converts`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `cpp`

```

    qpostprocessor.cpp

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `defined`

```
    MLAS_FLOAT32X4 ScaleVector = MlasBroadcastFloat32x4(Scale_);
#if !defined(MLAS_SSE2_INTRINSICS)
    float ScaleValue = MlasExtractLaneFloat32x4<0>...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `dimension`

```

    ldc - Supplies the leading dimension of C.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## E

### `else`

```
                    ldc);
            } else {
                ProcessImpl<true, MLAS_QGEMM_OUTPUT_MODE::ZeroMode, MLAS_QUANTIZATION_GRANULARITY::PerC...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `endif`

```
    float ScaleValue = MlasExtractLaneFloat32x4<0>(ScaleVector);
#endif

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## F

### `FloatVector`

```

            MLAS_FLOAT32X4 FloatVector = MlasCastToFloat32x4(MlasLoadInt32x4(c));

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `false`

```
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
                ProcessImpl<false, MLAS_QGEMM_OUTPUT_MODE::AccumulateMode, ML...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `float`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `floating`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `for`

```

    This module implements the post processor for QGEMM.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `format`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## H

### `HasBias`

```

template<bool HasBias, MLAS_QGEMM_OUTPUT_MODE Mode, MLAS_QUANTIZATION_GRANULARITY QuantGran>
inline
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## I

### `implements`

```

    This module implements the post processor for QGEMM.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `inline`

```
template<bool HasBias, MLAS_QGEMM_OUTPUT_MODE Mode, MLAS_QUANTIZATION_GRANULARITY QuantGran>
inline
void
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `int32_t`

```
void MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR::Process(
    const int32_t* C,
    size_t StartM,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## L

### `LeadingDimensionOutput_`

```
    C += StartM * ldc + StartN;
    Output += StartM * LeadingDimensionOutput_ + StartN;

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc
    ) const
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `leading`

```

    ldc - Supplies the leading dimension of C.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MLAS_FLOAT32X4`

```

    MLAS_FLOAT32X4 ScaleVector = MlasBroadcastFloat32x4(Scale_);
#if !defined(MLAS_SSE2_INTRINSICS)
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MLAS_QGEMM_OUTPUT_MODE`

```
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
       ...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR`

```

void MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR::Process(
    const int32_t* C,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MLAS_QUANTIZATION_GRANULARITY`

```
    if (Bias_) {
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::Accumula...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
    MLAS_FLOAT32X4 ScaleVector = MlasBroadcastFloat32x4(Scale_);
#if !defined(MLAS_SSE2_INTRINSICS)
    float ScaleValue = MlasExtractLaneFloat32x4<0>...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasAddFloat32x4`

```
            if (HasBias) {
                FloatVector = MlasAddFloat32x4(FloatVector, MlasLoadFloat32x4(bias));
                bias += 4;
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```

    MLAS_FLOAT32X4 ScaleVector = MlasBroadcastFloat32x4(Scale_);
#if !defined(MLAS_SSE2_INTRINSICS)
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasCastToFloat32x4`

```

            MLAS_FLOAT32X4 FloatVector = MlasCastToFloat32x4(MlasLoadInt32x4(c));

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasExtractLaneFloat32x4`

```
#if !defined(MLAS_SSE2_INTRINSICS)
    float ScaleValue = MlasExtractLaneFloat32x4<0>(ScaleVector);
#endif
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasLoadFloat32x4`

```
            if (QuantGran == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
                ScaleVector = MlasLoadFloat32x4(scale);
                scale...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasLoadInt32x4`

```

            MLAS_FLOAT32X4 FloatVector = MlasCastToFloat32x4(MlasLoadInt32x4(c));

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasMultiplyAddFloat32x4`

```
            if (Mode == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
                FloatVector = MlasMultiplyAddFloat32x4(FloatVector, ScaleVector, Mla...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```
            } else {
                FloatVector = MlasMultiplyFloat32x4(FloatVector, ScaleVector);
            }
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `MlasStoreFloat32x4`

```

            MlasStoreFloat32x4(c_out, FloatVector);

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Mode`

```
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
       ...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `matrix`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `module`

```

    This module implements the post processor for QGEMM.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `number`

```

    CountM - Supplies the number of rows of the output matrix to process.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## O

### `Output`

```
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
       ...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `OutputMode_`

```
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
       ...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Output_`

```
{
    float* Output = Output_;
    const float* Bias = Bias_;
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `offset`

```

    StartM - Supplies the starting row offset relative to the matrix.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `output`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## P

### `PerColumn`

```
    if (Bias_) {
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::Accumula...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `PerMatrix`

```
        } else if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
            ProcessImpl<true, MLAS_QGEMM_OUTPUT_MODE::AccumulateMode, MLAS...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Process`

```

void MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR::Process(
    const int32_t* C,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `ProcessImpl`

```
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
                ProcessImpl<true, MLAS_QGEMM_OUTPUT_MODE::AccumulateMode, MLA...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `parameters`

```
    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `point`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `post`

```

    qpostprocessor.cpp

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `process`

```

    qpostprocessor.cpp

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `processor`

```

    qpostprocessor.cpp

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements the post processor for QGEMM.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `QuantGran`

```
    if (Bias_) {
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::Accumula...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `QuantGran_`

```
    if (Bias_) {
        if (QuantGran_ == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::Accumula...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `qpostprocessor`

```

    qpostprocessor.cpp

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `relative`

```

    StartM - Supplies the starting row offset relative to the matrix.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `result`

```

            float result = float(c[offset]) * ScaleValue;
            if (HasBias) {
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `routine`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `row`

```

    StartM - Supplies the starting row offset relative to the matrix.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `rows`

```

    CountM - Supplies the number of rows of the output matrix to process.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## S

### `Scale`

```
    const float* Bias = Bias_;
    const float* Scale = Scale_;

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `ScaleValue`

```
#if !defined(MLAS_SSE2_INTRINSICS)
    float ScaleValue = MlasExtractLaneFloat32x4<0>(ScaleVector);
#endif
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `ScaleVector`

```

    MLAS_FLOAT32X4 ScaleVector = MlasBroadcastFloat32x4(Scale_);
#if !defined(MLAS_SSE2_INTRINSICS)
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Scale_`

```
    const float* Bias = Bias_;
    const float* Scale = Scale_;

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `StartM`

```
    const int32_t* C,
    size_t StartM,
    size_t StartN,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `StartN`

```
    size_t StartM,
    size_t StartN,
    size_t CountM,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `Supplies`

```

    C - Supplies the address of matrix C.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `scale`

```
    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `size_t`

```
    const int32_t* C,
    size_t StartM,
    size_t StartN,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `starting`

```

    StartM - Supplies the starting row offset relative to the matrix.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `stored`

```
    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## T

### `This`

```

    This module implements the post processor for QGEMM.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `template`

```

template<bool HasBias, MLAS_QGEMM_OUTPUT_MODE Mode, MLAS_QUANTIZATION_GRANULARITY QuantGran>
inline
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `true`

```
            if (OutputMode_ == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
                ProcessImpl<true, MLAS_QGEMM_OUTPUT_MODE::AccumulateMode, MLA...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `using`

```

    This routine converts the output matrix C to a floating point format using
    the stored scale and bias parameters.
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `void`

```

void MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR::Process(
    const int32_t* C,
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## W

### `while`

```

    while (CountM-- > 0) {

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## Z

### `ZeroMode`

```
            } else {
                ProcessImpl<true, MLAS_QGEMM_OUTPUT_MODE::ZeroMode, MLAS_QUANTIZATION_GRANULARITY::PerColumn>(
                  ...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


## _

### `_mm_add_ps`

```
            if (Mode == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
                FloatVector = _mm_add_ps(_mm_mul_ss(FloatVector, ScaleVector), _mm_l...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `_mm_add_ss`

```
            if (HasBias) {
                FloatVector = _mm_add_ss(FloatVector, _mm_load_ss(&bias[offset]));
            }
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `_mm_load_ss`

```
            if (QuantGran == MLAS_QUANTIZATION_GRANULARITY::PerColumn) {
                ScaleVector = _mm_load_ss(&scale[offset]);
            }
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `_mm_mul_ss`

```
            if (Mode == MLAS_QGEMM_OUTPUT_MODE::AccumulateMode) {
                FloatVector = _mm_add_ps(_mm_mul_ss(FloatVector, ScaleVector), _mm_l...
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `_mm_set_ss`

```
#if defined(MLAS_SSE2_INTRINSICS)
            __m128 FloatVector = _mm_set_ss(float(c[offset]));

```

[↑ Back to docs](qpostprocessor_cpp_docs.md)

### `_mm_store_ss`

```

            _mm_store_ss(&c_out[offset], FloatVector);
#else
```

[↑ Back to docs](qpostprocessor_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
