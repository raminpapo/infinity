# Keywords Index: activate.cpp

**Source:** `third_party/mlas/lib/activate.cpp`
**Total Keywords:** 180

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](activate_cpp_docs.md)

### `Activate`

```

    MLAS_FLOAT32X4 Activate(MLAS_FLOAT32X4 Value)
    {
```

[↑ Back to docs](activate_cpp_docs.md)

### `Activation`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `ActivationFunction`

```
{
    MLAS_ACTIVATION_FUNCTION<ActivationKind> ActivationFunction(Activation);
    MLAS_BIAS_ADDITION<AddBias> BiasAddition;
```

[↑ Back to docs](activate_cpp_docs.md)

### `ActivationKind`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `Add`

```

template<bool AddBias>
struct MLAS_BIAS_ADDITION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `AddBias`

```

template<bool AddBias>
struct MLAS_BIAS_ADDITION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_cpp_docs.md)

### `AlphaBroadcast`

```

    MLAS_FLOAT32X4 AlphaBroadcast;

```

[↑ Back to docs](activate_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](activate_cpp_docs.md)

### `activate`

```

    activate.cpp

```

[↑ Back to docs](activate_cpp_docs.md)

### `activation`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `adding`

```
    This routine applies an activation function to the output matrix after
    optionally adding a bias vector.

```

[↑ Back to docs](activate_cpp_docs.md)

### `addition`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `after`

```

    This routine applies an activation function to the output matrix after
    optionally adding a bias vector.
```

[↑ Back to docs](activate_cpp_docs.md)

### `alpha`

```
    {
        AlphaBroadcast = MlasBroadcastFloat32x4(&Activation->Parameters.LeakyRelu.alpha);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `and`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `applies`

```

    This routine applies an activation function to the output matrix after
    optionally adding a bias vector.
```

[↑ Back to docs](activate_cpp_docs.md)

### `appropriate`

```

    This routine invokes the appropriate activation kernel based on the
    optional bias vector.
```

[↑ Back to docs](activate_cpp_docs.md)


## B

### `BetaBroadcast`

```
    MLAS_FLOAT32X4 AlphaBroadcast;
    MLAS_FLOAT32X4 BetaBroadcast;
    MLAS_FLOAT32X4 MinimumBroadcast;
```

[↑ Back to docs](activate_cpp_docs.md)

### `Bias`

```

template<bool AddBias>
struct MLAS_BIAS_ADDITION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `BiasAddition`

```
    MLAS_ACTIVATION_FUNCTION<ActivationKind> ActivationFunction(Activation);
    MLAS_BIAS_ADDITION<AddBias> BiasAddition;

```

[↑ Back to docs](activate_cpp_docs.md)

### `BiasBroadcast`

```
{
    MLAS_FLOAT32X4 BiasBroadcast;

```

[↑ Back to docs](activate_cpp_docs.md)

### `Buffer`

```
    const MLAS_ACTIVATION* Activation,
    float* Buffer,
    const float* Bias,
```

[↑ Back to docs](activate_cpp_docs.md)

### `bad`

```
        {
            MLAS_THROW_EX(std::runtime_error, "bad mlas activation kind");
            break;
```

[↑ Back to docs](activate_cpp_docs.md)

### `based`

```

    This routine invokes the appropriate activation kernel based on the
    optional bias vector.
```

[↑ Back to docs](activate_cpp_docs.md)

### `beta`

```
        AlphaBroadcast = MlasBroadcastFloat32x4(&Activation->Parameters.HardSigmoid.alpha);
        BetaBroadcast = MlasBroadcastFloat32x4(&Activation...
```

[↑ Back to docs](activate_cpp_docs.md)

### `bias`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `bool`

```

template<bool AddBias>
struct MLAS_BIAS_ADDITION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `break`

```
            MlasActivationKernel<MlasIdentityActivation>(Activation, Buffer, Bias, M, N, ldc);
            break;
        }
```

[↑ Back to docs](activate_cpp_docs.md)

### `buffer`

```

        float* buffer = Buffer;
        size_t n = N;
```

[↑ Back to docs](activate_cpp_docs.md)


## C

### `Clip`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasClipActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_cpp_docs.md)

### `case`

```

    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.
```

[↑ Back to docs](activate_cpp_docs.md)

### `columns`

```

    N - Supplies the number of columns of the output matrix.

```

[↑ Back to docs](activate_cpp_docs.md)

### `const`

```

    void LoadNext(const float*& Bias)
    {
```

[↑ Back to docs](activate_cpp_docs.md)

### `cpp`

```

    activate.cpp

```

[↑ Back to docs](activate_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](activate_cpp_docs.md)

### `defined`

```
    {
#if defined(MLAS_SSE2_INTRINSICS)
        return _mm_cvtss_f32(Activate(_mm_set_ss(Value)));
```

[↑ Back to docs](activate_cpp_docs.md)


## E

### `each`

```
    //
    // Step through each row of the output matrix.
    //
```

[↑ Back to docs](activate_cpp_docs.md)

### `elements`

```

    M - Supplies the number of elements of the bias vector and the number of
        rows in the output matrix.
```

[↑ Back to docs](activate_cpp_docs.md)

### `elif`

```
#endif
#elif defined(MLAS_AVX_INTRINSICS)
        return _mm_blendv_ps(ValueTimesAlpha, Value, _mm_cmple_ps(ZeroFloat32x4, Value));
```

[↑ Back to docs](activate_cpp_docs.md)

### `else`

```
        return _mm_cvtss_f32(Activate(_mm_set_ss(Value)));
#else
        return std::max(Value, 0.0f);
```

[↑ Back to docs](activate_cpp_docs.md)

### `endif`

```
        return std::max(Value, 0.0f);
#endif
    }
```

[↑ Back to docs](activate_cpp_docs.md)


## F

### `false`

```
template<>
struct MLAS_BIAS_ADDITION<false>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `float`

```

    void LoadNext(const float*& Bias)
    {
```

[↑ Back to docs](activate_cpp_docs.md)

### `for`

```
//
// Templates for bias addition functions.
//
```

[↑ Back to docs](activate_cpp_docs.md)

### `form`

```
#else
        // N.B. Standard NEON headers lack an intrinsic for the "vcle #0" form.
        return vbslq_f32(vcleq_f32(Value, ZeroFloat32x4), ValueT...
```

[↑ Back to docs](activate_cpp_docs.md)

### `function`

```
//
// Templates for bias addition functions.
//
```

[↑ Back to docs](activate_cpp_docs.md)

### `functions`

```
//
// Templates for bias addition functions.
//
```

[↑ Back to docs](activate_cpp_docs.md)

### `fused`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)


## H

### `HardSigmoid`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasHardSigmoidActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `headers`

```
#else
        // N.B. Standard NEON headers lack an intrinsic for the "vcle #0" form.
        return vbslq_f32(vcleq_f32(Value, ZeroFloat32x4), ValueT...
```

[↑ Back to docs](activate_cpp_docs.md)


## I

### `identity`

```

    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.
```

[↑ Back to docs](activate_cpp_docs.md)

### `implements`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](activate_cpp_docs.md)

### `inline`

```
template<>
inline
void
```

[↑ Back to docs](activate_cpp_docs.md)

### `intrinsic`

```
#else
        // N.B. Standard NEON headers lack an intrinsic for the "vcle #0" form.
        return vbslq_f32(vcleq_f32(Value, ZeroFloat32x4), ValueT...
```

[↑ Back to docs](activate_cpp_docs.md)

### `invoked`

```

    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.
```

[↑ Back to docs](activate_cpp_docs.md)

### `invokes`

```

    This routine steps over the output matrix and invokes the templated bias
    addition and activation functions.
```

[↑ Back to docs](activate_cpp_docs.md)


## K

### `kernel`

```

    This routine invokes the appropriate activation kernel based on the
    optional bias vector.
```

[↑ Back to docs](activate_cpp_docs.md)

### `kind`

```
        {
            MLAS_THROW_EX(std::runtime_error, "bad mlas activation kind");
            break;
```

[↑ Back to docs](activate_cpp_docs.md)


## L

### `LeakyRelu`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasLeakyReluActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_cpp_docs.md)

### `LoadNext`

```

    void LoadNext(const float*& Bias)
    {
```

[↑ Back to docs](activate_cpp_docs.md)

### `lack`

```
#else
        // N.B. Standard NEON headers lack an intrinsic for the "vcle #0" form.
        return vbslq_f32(vcleq_f32(Value, ZeroFloat32x4), ValueT...
```

[↑ Back to docs](activate_cpp_docs.md)

### `ldc`

```
    size_t N,
    size_t ldc
    )
```

[↑ Back to docs](activate_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasActivation(
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_ACTIVATION`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_ACTIVATION_FUNCTION`

```
template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_ACTIVATION_FUNCTION;

```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_ACTIVATION_KIND`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_AVX_INTRINSICS`

```
#endif
#elif defined(MLAS_AVX_INTRINSICS)
        return _mm_blendv_ps(ValueTimesAlpha, Value, _mm_cmple_ps(ZeroFloat32x4, Value));
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_BIAS_ADDITION`

```
template<bool AddBias>
struct MLAS_BIAS_ADDITION;

```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
{
    MLAS_FLOAT32X4 BiasBroadcast;

```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```
        return vec_sel(ValueTimesAlpha, Value, vec_cmple(ZeroFloat32x4, Value));
#elif defined(MLAS_LSX_INTRINSICS)
        return MlasBlendFloat32x4(...
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```

#if defined(MLAS_NEON_INTRINSICS)
#if defined(_WIN32)
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
    {
#if defined(MLAS_SSE2_INTRINSICS)
        return _mm_cvtss_f32(Activate(_mm_set_ss(Value)));
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_THROW_EX`

```
        {
            MLAS_THROW_EX(std::runtime_error, "bad mlas activation kind");
            break;
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
    {
        MLAS_UNREFERENCED_PARAMETER(Bias);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `MLAS_VSX_INTRINSICS`

```
        return MlasBlendFloat32x4(ValueTimesAlpha, Value, _mm_cmple_ps(ZeroFloat32x4, Value));
#elif defined(MLAS_VSX_INTRINSICS)
        return vec_s...
```

[↑ Back to docs](activate_cpp_docs.md)

### `MaximumBroadcast`

```
    MLAS_FLOAT32X4 MinimumBroadcast;
    MLAS_FLOAT32X4 MaximumBroadcast;

```

[↑ Back to docs](activate_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_cpp_docs.md)

### `MinimumBroadcast`

```
{
    MLAS_FLOAT32X4 MinimumBroadcast;
    MLAS_FLOAT32X4 MaximumBroadcast;
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasActivation`

```
void
MlasActivationKernel(
    const MLAS_ACTIVATION* Activation,
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasActivationKernel`

```
void
MlasActivationKernel(
    const MLAS_ACTIVATION* Activation,
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasActivationKindCount`

```

        case MlasActivationKindCount:
        {
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasAddFloat32x4`

```
    {
        return MlasAddFloat32x4(Value, BiasBroadcast);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasBlendFloat32x4`

```
#elif defined(MLAS_SSE2_INTRINSICS)
        return MlasBlendFloat32x4(ValueTimesAlpha, Value, _mm_cmple_ps(ZeroFloat32x4, Value));
#elif defined(MLAS_...
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```
    {
        BiasBroadcast = MlasBroadcastFloat32x4(Bias++);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasClipActivation`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasClipActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasComputeLogistic`

```
            if (N == ldc) {
                MlasComputeLogistic(Buffer, Buffer, M * N);
            } else {
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasComputeTanh`

```
            if (N == ldc) {
                MlasComputeTanh(Buffer, Buffer, M * N);
            } else {
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasExtractLaneFloat32x4`

```
    {
        return Value + MlasExtractLaneFloat32x4<0>(BiasBroadcast);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasHardSigmoidActivation`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasHardSigmoidActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasIdentityActivation`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasIdentityActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasLeakyReluActivation`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasLeakyReluActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasLoadFloat32x4`

```

                MLAS_FLOAT32X4 Vector = BiasAddition.Add(MlasLoadFloat32x4(buffer));
                MlasStoreFloat32x4(buffer, ActivationFunction.Ac...
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasLogisticActivation`

```

        case MlasLogisticActivation:
        {
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasMaximumFloat32x4`

```
    {
        return MlasMaximumFloat32x4(ZeroFloat32x4, Value);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasMinimumFloat32x4`

```
        Value = MlasMaximumFloat32x4(MinimumBroadcast, Value);
        Value = MlasMinimumFloat32x4(MaximumBroadcast, Value);

```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasMultiplyAddFloat32x4`

```
    {
        Value = MlasMultiplyAddFloat32x4(Value, AlphaBroadcast, BetaBroadcast);
        Value = MlasMinimumFloat32x4(MaximumBroadcast, Value);
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```
    {
        MLAS_FLOAT32X4 ValueTimesAlpha = MlasMultiplyFloat32x4(Value, AlphaBroadcast);

```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasReluActivation`

```
template<>
struct MLAS_ACTIVATION_FUNCTION<MlasReluActivation>
{
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasStoreFloat32x4`

```
                MLAS_FLOAT32X4 Vector = BiasAddition.Add(MlasLoadFloat32x4(buffer));
                MlasStoreFloat32x4(buffer, ActivationFunction.Act...
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasTanhActivation`

```

        case MlasTanhActivation:
        {
```

[↑ Back to docs](activate_cpp_docs.md)

### `MlasZeroFloat32x4`

```
{
    const MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](activate_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](activate_cpp_docs.md)

### `matrix`

```

    This routine steps over the output matrix and invokes the templated bias
    addition and activation functions.
```

[↑ Back to docs](activate_cpp_docs.md)

### `max`

```
#else
        return std::max(Value, 0.0f);
#endif
```

[↑ Back to docs](activate_cpp_docs.md)

### `maximum`

```
        MinimumBroadcast = MlasBroadcastFloat32x4(&Activation->Parameters.Clip.minimum);
        MaximumBroadcast = MlasBroadcastFloat32x4(&Activation...
```

[↑ Back to docs](activate_cpp_docs.md)

### `min`

```
    {
        MinimumBroadcast = MlasBroadcastFloat32x4(&Activation->Parameters.Clip.minimum);
        MaximumBroadcast = MlasBroadcastFloat32x4(&Acti...
```

[↑ Back to docs](activate_cpp_docs.md)

### `minimum`

```
    {
        MinimumBroadcast = MlasBroadcastFloat32x4(&Activation->Parameters.Clip.minimum);
        MaximumBroadcast = MlasBroadcastFloat32x4(&Acti...
```

[↑ Back to docs](activate_cpp_docs.md)

### `mlas`

```

#include "mlasi.h"

```

[↑ Back to docs](activate_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](activate_cpp_docs.md)

### `module`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)


## N

### `NEON`

```

#if defined(MLAS_NEON_INTRINSICS)
#if defined(_WIN32)
```

[↑ Back to docs](activate_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](activate_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](activate_cpp_docs.md)

### `nullptr`

```
{
    if (Bias != nullptr) {
        MlasActivationKernel<ActivationKind, true>(Activation, Buffer, Bias, M, N, ldc);
```

[↑ Back to docs](activate_cpp_docs.md)

### `number`

```

    M - Supplies the number of elements of the bias vector and the number of
        rows in the output matrix.
```

[↑ Back to docs](activate_cpp_docs.md)


## O

### `operation`

```

    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.
```

[↑ Back to docs](activate_cpp_docs.md)

### `optional`

```

    Bias - Supplies the optional bias vector.

```

[↑ Back to docs](activate_cpp_docs.md)

### `optionally`

```
    This routine applies an activation function to the output matrix after
    optionally adding a bias vector.

```

[↑ Back to docs](activate_cpp_docs.md)

### `output`

```

    This routine steps over the output matrix and invokes the templated bias
    addition and activation functions.
```

[↑ Back to docs](activate_cpp_docs.md)

### `over`

```

    This routine steps over the output matrix and invokes the templated bias
    addition and activation functions.
```

[↑ Back to docs](activate_cpp_docs.md)


## P

### `Parameters`

```
    {
        AlphaBroadcast = MlasBroadcastFloat32x4(&Activation->Parameters.LeakyRelu.alpha);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `parameters`

```

    Activation - Supplies the parameters for the activation.

```

[↑ Back to docs](activate_cpp_docs.md)

### `per`

```

    ldc - Supplies the number of elements per row of the output matrix.

```

[↑ Back to docs](activate_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](activate_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](activate_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_cpp_docs.md)

### `return`

```
    {
        return MlasAddFloat32x4(Value, BiasBroadcast);
    }
```

[↑ Back to docs](activate_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_cpp_docs.md)

### `routine`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `routines`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `row`

```
    M - Supplies the number of elements of the bias vector and the number of
        rows in the output matrix.

```

[↑ Back to docs](activate_cpp_docs.md)

### `rows`

```
    M - Supplies the number of elements of the bias vector and the number of
        rows in the output matrix.

```

[↑ Back to docs](activate_cpp_docs.md)

### `runtime_error`

```
        {
            MLAS_THROW_EX(std::runtime_error, "bad mlas activation kind");
            break;
```

[↑ Back to docs](activate_cpp_docs.md)


## S

### `Scalar`

```

            float Scalar = BiasAddition.Add(*buffer);
            *buffer++ = ActivationFunction.Activate(Scalar);
```

[↑ Back to docs](activate_cpp_docs.md)

### `Standard`

```
#else
        // N.B. Standard NEON headers lack an intrinsic for the "vcle #0" form.
        return vbslq_f32(vcleq_f32(Value, ZeroFloat32x4), ValueT...
```

[↑ Back to docs](activate_cpp_docs.md)

### `Step`

```
    //
    // Step through each row of the output matrix.
    //
```

[↑ Back to docs](activate_cpp_docs.md)

### `Supplies`

```

    Activation - Supplies the parameters for the activation.

```

[↑ Back to docs](activate_cpp_docs.md)

### `size_t`

```
    const float* Bias,
    size_t M,
    size_t N,
```

[↑ Back to docs](activate_cpp_docs.md)

### `special`

```

    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.
```

[↑ Back to docs](activate_cpp_docs.md)

### `std`

```
#else
        return std::max(Value, 0.0f);
#endif
```

[↑ Back to docs](activate_cpp_docs.md)

### `steps`

```

    This routine steps over the output matrix and invokes the templated bias
    addition and activation functions.
```

[↑ Back to docs](activate_cpp_docs.md)

### `struct`

```
template<bool AddBias>
struct MLAS_BIAS_ADDITION;

```

[↑ Back to docs](activate_cpp_docs.md)

### `switch`

```
{
    switch (Activation->ActivationKind) {

```

[↑ Back to docs](activate_cpp_docs.md)


## T

### `Templates`

```
//
// Templates for bias addition functions.
//
```

[↑ Back to docs](activate_cpp_docs.md)

### `This`

```

    This module implements the fused activation and bias addition routines.

```

[↑ Back to docs](activate_cpp_docs.md)

### `template`

```

template<bool AddBias>
struct MLAS_BIAS_ADDITION;
```

[↑ Back to docs](activate_cpp_docs.md)

### `templated`

```

    This routine steps over the output matrix and invokes the templated bias
    addition and activation functions.
```

[↑ Back to docs](activate_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_cpp_docs.md)

### `through`

```
    //
    // Step through each row of the output matrix.
    //
```

[↑ Back to docs](activate_cpp_docs.md)

### `to`

```

    Bias - Supplies the optional bias vector.

```

[↑ Back to docs](activate_cpp_docs.md)

### `translates`

```
    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.

```

[↑ Back to docs](activate_cpp_docs.md)

### `true`

```
template<>
struct MLAS_BIAS_ADDITION<true>
{
```

[↑ Back to docs](activate_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_cpp_docs.md)


## V

### `Value`

```

    MLAS_FLOAT32X4 Add(MLAS_FLOAT32X4 Value)
    {
```

[↑ Back to docs](activate_cpp_docs.md)

### `ValueTimesAlpha`

```
    {
        MLAS_FLOAT32X4 ValueTimesAlpha = MlasMultiplyFloat32x4(Value, AlphaBroadcast);

```

[↑ Back to docs](activate_cpp_docs.md)

### `Vector`

```

                MLAS_FLOAT32X4 Vector = BiasAddition.Add(MlasLoadFloat32x4(buffer));
                MlasStoreFloat32x4(buffer, ActivationFunction.Ac...
```

[↑ Back to docs](activate_cpp_docs.md)

### `vbslq_f32`

```
#if defined(_WIN32)
        return vbslq_f32(vcleq_z_f32_ex(Value), ValueTimesAlpha, Value);
#else
```

[↑ Back to docs](activate_cpp_docs.md)

### `vcle`

```
#if defined(_WIN32)
        return vbslq_f32(vcleq_z_f32_ex(Value), ValueTimesAlpha, Value);
#else
```

[↑ Back to docs](activate_cpp_docs.md)

### `vcleq_f32`

```
        // N.B. Standard NEON headers lack an intrinsic for the "vcle #0" form.
        return vbslq_f32(vcleq_f32(Value, ZeroFloat32x4), ValueTimesAl...
```

[↑ Back to docs](activate_cpp_docs.md)

### `vcleq_z_f32_ex`

```
#if defined(_WIN32)
        return vbslq_f32(vcleq_z_f32_ex(Value), ValueTimesAlpha, Value);
#else
```

[↑ Back to docs](activate_cpp_docs.md)

### `vec_cmple`

```
#elif defined(MLAS_VSX_INTRINSICS)
        return vec_sel(ValueTimesAlpha, Value, vec_cmple(ZeroFloat32x4, Value));
#elif defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](activate_cpp_docs.md)

### `vec_sel`

```
#elif defined(MLAS_VSX_INTRINSICS)
        return vec_sel(ValueTimesAlpha, Value, vec_cmple(ZeroFloat32x4, Value));
#elif defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](activate_cpp_docs.md)

### `vector`

```

    Bias - Supplies the optional bias vector.

```

[↑ Back to docs](activate_cpp_docs.md)

### `void`

```

    void LoadNext(const float*& Bias)
    {
```

[↑ Back to docs](activate_cpp_docs.md)


## W

### `which`

```
    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.

```

[↑ Back to docs](activate_cpp_docs.md)

### `while`

```

    while (M-- > 0) {

```

[↑ Back to docs](activate_cpp_docs.md)

### `with`

```

    This routine is invoked for the special case of an identity operation with
    no bias addition, which translates to a no-op.
```

[↑ Back to docs](activate_cpp_docs.md)


## Z

### `ZeroFloat32x4`

```
{
    const MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](activate_cpp_docs.md)


## _

### `_mm_blendv_ps`

```
#elif defined(MLAS_AVX_INTRINSICS)
        return _mm_blendv_ps(ValueTimesAlpha, Value, _mm_cmple_ps(ZeroFloat32x4, Value));
#elif defined(MLAS_SSE2_I...
```

[↑ Back to docs](activate_cpp_docs.md)

### `_mm_cmple_ps`

```
#elif defined(MLAS_AVX_INTRINSICS)
        return _mm_blendv_ps(ValueTimesAlpha, Value, _mm_cmple_ps(ZeroFloat32x4, Value));
#elif defined(MLAS_SSE2_I...
```

[↑ Back to docs](activate_cpp_docs.md)

### `_mm_cvtss_f32`

```
#if defined(MLAS_SSE2_INTRINSICS)
        return _mm_cvtss_f32(Activate(_mm_set_ss(Value)));
#else
```

[↑ Back to docs](activate_cpp_docs.md)

### `_mm_set_ss`

```
#if defined(MLAS_SSE2_INTRINSICS)
        return _mm_cvtss_f32(Activate(_mm_set_ss(Value)));
#else
```

[↑ Back to docs](activate_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
