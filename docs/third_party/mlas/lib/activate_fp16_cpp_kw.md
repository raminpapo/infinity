# Keywords Index: activate_fp16.cpp

**Source:** `third_party/mlas/lib/activate_fp16.cpp`
**Total Keywords:** 390

---


## A

### `ARow`

```
    auto* CRow = Buffer + StartM * ldc + StartN;
    const auto* ARow = Addon + StartM * ldc + StartN;

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `AVec`

```
        while (n >= 8) {
            MLAS_FLOAT16X8 AVec = MlasLoadFloat16x8(addsrc);
            MLAS_FLOAT16X8 Vector = MlasLoadFloat16x8(buffer);
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Activate`

```

    MLAS_FLOAT16X8 Activate(MLAS_FLOAT16X8 Value) { return Value; }

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Activation`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_HALF_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `ActivationFunction`

```
{
    MLAS_HALF_ACTIVATION_FUNCTION<ActivationKind> ActivationFunction(Activation);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `ActivationKind`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_HALF_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Activation_`

```
    auto* Buffer = reinterpret_cast<_mlas_fp16_*>(C);
    switch (Activation_.ActivationKind) {
        case MlasIdentityActivation: {
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Additionally`

```
        // inputs x outside of [-4.5078125, 4.5078125] (i.e. z outsize [0, 4.5078125]) saturate
        // tanhh(x). Additionally, we fuse addition of...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Addon`

```
    _mlas_fp16_* Buffer,
    const _mlas_fp16_* Addon,
    size_t StartM,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `AlphaBroadcast`

```

    MLAS_FLOAT16X8 AlphaBroadcast;

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `aarch64`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `abs`

```
        //
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `acceleration`

```
#else
// Really dumb implementation when fp16 acceleration is not supported

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `acceptable`

```
        // is valid only within certain bounds
        // (|-z / log(2)| <= 2**10, i.e. |z| <= 0x1.630p+7 = 177.5), but that is acceptable, because
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `according`

```
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f(x) := sign...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `accordingly`

```
        // Create a floating-point number s (scale) such that s == 2**(2n) for inputs which don't
        // cause underflow, i.e. 0 <= z <= 4.5078125...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `accuracy`

```
        // Use Cody-Waite range reduction method (note two constants to represent -ln(2)) to
        // improve accuracy.
        float16x8_t vt = vfm...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `activate_fp16`

```

    activate_fp16.cpp

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `activation`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `addbuf`

```
        if (n > 0) {
            MLAS_FLOAT16X4 addbuf;
            MLAS_FLOAT16X4 buf;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `adding`

```
        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of the...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `addition`

```
        // inputs x outside of [-4.5078125, 4.5078125] (i.e. z outsize [0, 4.5078125]) saturate
        // tanhh(x). Additionally, we fuse addition of...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `addsrc`

```
        auto* buffer = CRow;
        const auto* addsrc = ARow;
        size_t n = CountN;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `algorithm`

```
    {
        // General structure of the algorithm:
        //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `alpha`

```
    {
        const _mlas_fp16_ alpha = MLAS_Float2Half(Activation.Parameters.LeakyRelu.alpha);
        AlphaBroadcast = MlasBroadcastFloat16x8(alpha)...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `also`

```
    // The largest z for which sigmoidh(-z) is normalized.
    // This number is also the largest z for which exph(-z) is normalized.
    const float1...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `and`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `approximation`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x398C)));  // 0x1.630p-1h
    // Coefficients of polynomial approximation
    //   exp(-2t) - 1 ~ ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `architecture`

```
        MLAS_UNREFERENCED_PARAMETER(Activation);
        MLAS_THROW_EX(std::runtime_error, "unsupported target architecture");
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `are`

```
        // sat_cutoff ~= 9.010913. To guarantee this behavior, we clip input z at sat_cutoff, and
        // leverage the fact that for our implementa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `argument`

```

        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of th...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `auto`

```

    auto* CRow = Buffer + StartM * ldc + StartN;

```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## B

### `BD0p`

```
    const float16x8_t vln2_lo_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x8AF4)));  // -0x1.BD0p-13h
    // Coefficient of polynomial ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `BetaBroadcast`

```
    MLAS_FLOAT16X8 AlphaBroadcast;
    MLAS_FLOAT16X8 BetaBroadcast;
    MLAS_FLOAT16X8 MinimumBroadcast;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Buffer`

```
    const MLAS_ACTIVATION& Activation,
    _mlas_fp16_* Buffer,
    size_t StartM,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `back`

```
        // We do it by adding a large number (magic bias), which cause rounding of the result to 1
        // fractional bit, then subtracing the larg...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `bad`

```
        default: {
            MLAS_THROW_EX(std::runtime_error, "bad mlas activation kind");
            return;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `because`

```
        // is valid only within certain bounds
        // (|-z / log(2)| <= 2**10, i.e. |z| <= 0x1.630p+7 = 177.5), but that is acceptable, because
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `behavior`

```
        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this be...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `below`

```

        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `beta`

```
        AlphaBroadcast = MlasBroadcastFloat16x8(alpha);
        const _mlas_fp16_ beta = MLAS_Float2Half(Activation.Parameters.HardSigmoid.beta);
    ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `bias`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `bit`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBC00)));  // -1.0h
    // Mask for the sign bit.
    const uint16x8_t vsign_mask_16x8 = vmovq_n_u...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `bounds`

```
        // fractional bit, then subtracing the large number back. The trick with adding large number
        // is valid only within certain bounds
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `buf`

```
    while (CountM-- > 0) {
        _mlas_fp16_* buffer = CRow;
        size_t n = CountN;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `buffer`

```
    while (CountM-- > 0) {
        _mlas_fp16_* buffer = CRow;
        size_t n = CountN;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `but`

```
        // is valid only within certain bounds
        // (|-z / log(2)| <= 2**10, i.e. |z| <= 0x1.630p+7 = 177.5), but that is acceptable, because
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## C

### `CAdd`

```
    auto* CRow = buffer.data();
    const _mlas_fp16_* CAdd = nullptr;
    if (SumBuf_) {
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `CRow`

```

    auto* CRow = Buffer + StartM * ldc + StartN;

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Clip`

```
template <>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasClipActivation> {
    MLAS_FLOAT16X8 MinimumBroadcast;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Cody`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Coefficient`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x398C)));  // 0x1.630p-1h
    // Coefficients of polynomial approximation
    //   exp(-2t) - 1 ~ ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Coefficients`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x398C)));  // 0x1.630p-1h
    // Coefficients of polynomial approximation
    //   exp(-2t) - 1 ~ ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Compute`

```

        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of th...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Constants`

```
    //
    // Constants for float16x8_t
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `CountM`

```
    size_t StartN,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t ldc
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Create`

```

        // Create a floating-point number s (scale) such that s == 2**(2n) for inputs which don't
        // cause underflow, i.e. 0 <= z <= 4.507812...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `CvtFloat2Half`

```
void
CvtFloat2Half(
    _mlas_fp16_* dest,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `case`

```
    switch (Activation_.ActivationKind) {
        case MlasIdentityActivation: {
            if (SumBuf_) {
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `cause`

```
        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of the...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `certain`

```
        // fractional bit, then subtracing the large number back. The trick with adding large number
        // is valid only within certain bounds
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `clip`

```
        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this be...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `combined`

```
        // cause rounding of the result to an integer, then subtracing the large number back. The
        // first addition is combined with multiplic...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `comparison`

```
        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs a...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `compute`

```
        //
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `const`

```
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasIdentityActivation> {
    MLAS_HALF_ACTIVATION_FUNCTION(const MLAS_ACTIVATION& Activation)
    {
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `constants`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `copysign`

```

        // Reconstruct tanh(x) = copysign(y, x)
        vy = vbslq_f16(vsign_mask_16x8, vx, vy);
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `cpp`

```

    activate_fp16.cpp

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `cutoff`

```
    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UI...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## D

### `Denominator`

```

        // Denominator of the tanh fraction: exp(-2z) + 1 = expm1(-2z) + 2
        const float16x8_t vepo = vaddq_f16(vemo, vtwo_16x8);
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `data`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `default`

```

        default: {
            MLAS_THROW_EX(std::runtime_error, "bad mlas activation kind");
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `defined`

```
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasTanhActivation> {
#if defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `degree`

```

        // Compute degree-3 polynomial approximation for exp(-2t) - 1 on [-log(2)/4, log(2)/4].
        //   P(t) = t * (-2 + t * (c2 + t * c3))
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `denormal`

```

        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `dest`

```
CvtFloat2Half(
    _mlas_fp16_* dest,
    const float* src,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `div`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `doesn`

```
        // tanhh(x). Additionally, we fuse addition of the floating-point exponent bias (15) into
        // the magic bias. Note that addition-subtra...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `don`

```

        // Create a floating-point number s (scale) such that s == 2**(2n) for inputs which don't
        // cause underflow, i.e. 0 <= z <= 4.507812...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `dumb`

```
#else
// Really dumb implementation when fp16 acceleration is not supported

```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## E

### `else`

```
    }
#else
    MLAS_HALF_ACTIVATION_FUNCTION(const MLAS_ACTIVATION& Activation)
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `end`

```
    }
#endif
};
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `endif`

```
    }
#endif
};
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `exp`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `exph`

```
    // The largest z for which sigmoidh(-z) is normalized.
    // This number is also the largest z for which exph(-z) is normalized.
    const float1...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `expm1`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `expm1minus`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `exponent`

```
        // inputs x outside of [-4.5078125, 4.5078125] (i.e. z outsize [0, 4.5078125]) saturate
        // tanhh(x). Additionally, we fuse addition of...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## F

### `FMA`

```
        // cause rounding of the result to an integer, then subtracing the large number back. The
        // first addition is combined with multiplic...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `First`

```
        //
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `For`

```

        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `f16`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `fact`

```
        // sat_cutoff ~= 9.010913. To guarantee this behavior, we clip input z at sat_cutoff, and
        // leverage the fact that for our implementa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `false`

```
        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs a...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `final`

```

        // Subtract the large number back to get final n := round(-z / log(2), 1) as a
        // floating-point number.
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `first`

```
        // cause rounding of the result to an integer, then subtracing the large number back. The
        // first addition is combined with multiplic...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `fixup`

```
        // inputs outside of [-9.703125, 8.3125] (i.e. z outside [0, 9.703125]) underflow or
        // saturate sigmoidh(x). We fixup the result for ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `float`

```

    float Activate(float Value) { return Value; }
};
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `float16x4_t`

```
    //
    // Constants for float16x4_t
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `float16x8_t`

```
    //
    // Constants for float16x8_t
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `floating`

```
        // inputs x outside of [-4.5078125, 4.5078125] (i.e. z outsize [0, 4.5078125]) saturate
        // tanhh(x). Additionally, we fuse addition of...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `for`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `fp16`

```

    activate_fp16.cpp

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `fp16_common`

```

#include "fp16_common.h"

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `fraction`

```
        // We do it by adding a large number (magic bias), which cause rounding of the result to 1
        // fractional bit, then subtracing the larg...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `fractional`

```
        // We do it by adding a large number (magic bias), which cause rounding of the result to 1
        // fractional bit, then subtracing the larg...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `from`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `function`

```
//
// Templates for activation functions.
//
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `functions`

```
//
// Templates for activation functions.
//
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `fuse`

```
        // inputs x outside of [-4.5078125, 4.5078125] (i.e. z outsize [0, 4.5078125]) saturate
        // tanhh(x). Additionally, we fuse addition of...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## G

### `General`

```
    {
        // General structure of the algorithm:
        //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `get`

```

        // Subtract the large number back to get final n := round(-z / log(2), 1) as a
        // floating-point number.
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `guarantee`

```
        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this be...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## H

### `HardSigmoid`

```
template<>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasHardSigmoidActivation>
{
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## I

### `ifdef`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `implementation`

```
        // sat_cutoff ~= 9.010913. To guarantee this behavior, we clip input z at sat_cutoff, and
        // leverage the fact that for our implementa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `implements`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `improve`

```
        // Use Cody-Waite range reduction method (note two constants to represent -ln(2)) to
        // improve accuracy.
        float16x8_t vt = vfm...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `include`

```

#include "fp16_common.h"

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `inline`

```
template<MLAS_ACTIVATION_KIND ActivationKind>
inline
void
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `input`

```

        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this b...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `inputs`

```

        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this b...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `instruction`

```
        // cause rounding of the result to an integer, then subtracing the large number back. The
        // first addition is combined with multiplic...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `integer`

```
        // We do it by adding a large number (magic bias) to the product z * (-1/ln2), which
        // cause rounding of the result to an integer, th...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `into`

```
        // inputs x outside of [-4.5078125, 4.5078125] (i.e. z outsize [0, 4.5078125]) saturate
        // tanhh(x). Additionally, we fuse addition of...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `its`

```
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f(x) := sign...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## K

### `kind`

```
        default: {
            MLAS_THROW_EX(std::runtime_error, "bad mlas activation kind");
            return;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## L

### `Large`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `LeakyRelu`

```
template<>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasLeakyReluActivation>
{
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `large`

```

        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this b...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `largest`

```
    const float16x8_t vone_16x8 = vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x3C00)));  // 1.0h
    // The largest z for which sigmoidh(-z) is normal...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc
    )
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `left`

```
        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs a...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `len`

```
    const float* src,
    size_t len
)
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `leverage`

```
        // sat_cutoff ~= 9.010913. To guarantee this behavior, we clip input z at sat_cutoff, and
        // leverage the fact that for our implementa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `ln2`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBDC5)));  // -0x1.714p+0h
    const float16x8_t vln2_16x8 =
        vreinterpretq_f16_u16(vmovq_n...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `log`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x620F)));  // 0x1.83Cp+9h
    const float16x8_t vminus_log2e_16x8 =
        vreinterpretq_f16_u16(...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `log2e`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x620F)));  // 0x1.83Cp+9h
    const float16x8_t vminus_log2e_16x8 =
        vreinterpretq_f16_u16(...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_ACTIVATION`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_HALF_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_ACTIVATION_KIND`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_HALF_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_F16VEC_INTRINSICS_SUPPORTED`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_FLOAT16X4`

```

    MLAS_FLOAT16X4 Activate(MLAS_FLOAT16X4 Value) { return Value; }

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_FLOAT16X8`

```

    MLAS_FLOAT16X8 Activate(MLAS_FLOAT16X8 Value) { return Value; }

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<MLAS_ACTIVATION_KIND ActivationKind>
MLAS_FORCEINLINE
void
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_FP16`

```
MLAS_HALF_GEMM_ACTIVATION_PROCESSOR::Process(
    MLAS_FP16* C,
    size_t StartM,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_Float2Half`

```
    {
        const _mlas_fp16_ alpha = MLAS_Float2Half(Activation.Parameters.LeakyRelu.alpha);
        AlphaBroadcast = MlasBroadcastFloat16x8(alpha)...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_HALF_ACTIVATION_FUNCTION`

```
template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_HALF_ACTIVATION_FUNCTION;

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_HALF_GEMM_ACTIVATION_PROCESSOR`

```
void
MLAS_HALF_GEMM_ACTIVATION_PROCESSOR::Process(
    MLAS_FP16* C,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_Half2Float`

```
            for (size_t n = 0; n < CountN; n++) {
                CRow[n] += MLAS_Half2Float(CAdd[n]);
            }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasTanhActivation> {
#if defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_TARGET_ARM64EC`

```
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasTanhActivation> {
#if defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_THROW_EX`

```
        MLAS_UNREFERENCED_PARAMETER(Activation);
        MLAS_THROW_EX(std::runtime_error, "unsupported target architecture");
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
    {
        MLAS_UNREFERENCED_PARAMETER(Activation);
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Mask`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBC00)));  // -1.0h
    // Mask for the sign bit.
    const uint16x8_t vsign_mask_16x8 = vmovq_n_u...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MaximumBroadcast`

```
    MLAS_FLOAT16X8 MinimumBroadcast;
    MLAS_FLOAT16X8 MaximumBroadcast;

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MinimumBroadcast`

```
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasClipActivation> {
    MLAS_FLOAT16X8 MinimumBroadcast;
    MLAS_FLOAT16X8 MaximumBroadcast;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasActivation`

```
void
MlasActivationKernel(
    const MLAS_ACTIVATION& Activation,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasActivationKernel`

```
void
MlasActivationKernel(
    const MLAS_ACTIVATION& Activation,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasAddFloat16x4`

```
            addsrc += 4;
            Vector = MlasAddFloat16x4(Vector, AVec);
            Vector = ActivationFunction.Activate(Vector);
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasAddFloat16x8`

```
            addsrc += 8;
            Vector = MlasAddFloat16x8(Vector, AVec);
            Vector = ActivationFunction.Activate(Vector);
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasBitwiseSelectFloat16x4`

```
            MlasMultiplyFloat16x4(Value, MlasToLowHalfFloat16x4(AlphaBroadcast));
        return MlasBitwiseSelectFloat16x4(
            MlasCmpLessEq...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasBitwiseSelectFloat16x8`

```
        MLAS_FLOAT16X8 ValueTimesAlpha = MlasMultiplyFloat16x8(Value, AlphaBroadcast);
        return MlasBitwiseSelectFloat16x8(MlasCmpLessEqualFloat...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasBroadcastFloat16x8`

```
        const _mlas_fp16_ alpha = MLAS_Float2Half(Activation.Parameters.LeakyRelu.alpha);
        AlphaBroadcast = MlasBroadcastFloat16x8(alpha);
    ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasClipActivation`

```
template <>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasClipActivation> {
    MLAS_FLOAT16X8 MinimumBroadcast;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasCmpLessEqualFloat16x4`

```
        return MlasBitwiseSelectFloat16x4(
            MlasCmpLessEqualFloat16x4(Value, MlasToLowHalfFloat16x4(ZeroVec)), ValueTimesAlpha,
           ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasCmpLessEqualFloat16x8`

```
        MLAS_FLOAT16X8 ValueTimesAlpha = MlasMultiplyFloat16x8(Value, AlphaBroadcast);
        return MlasBitwiseSelectFloat16x8(MlasCmpLessEqualFloat...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasHardSigmoidActivation`

```
template<>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasHardSigmoidActivation>
{
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasIdentityActivation`

```
template <>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasIdentityActivation> {
    MLAS_HALF_ACTIVATION_FUNCTION(const MLAS_ACTIVATION& Activation)
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasLeakyReluActivation`

```
template<>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasLeakyReluActivation>
{
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasLoadFloat16x4`

```
        if (n >= 4) {
            MLAS_FLOAT16X4 Vector = MlasLoadFloat16x4(buffer);
            MlasStoreFloat16x4(buffer, ActivationFunction.Activat...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasLoadFloat16x8`

```
        while (n >= 8) {
            MLAS_FLOAT16X8 Vector = MlasLoadFloat16x8(buffer);
            MlasStoreFloat16x8(buffer, ActivationFunction.Acti...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasLogisticActivation`

```
template <>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasLogisticActivation> {
#if defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMaximumFloat16x4`

```
    {
        return MlasMaximumFloat16x4(MlasToLowHalfFloat16x4(ZeroVec), Value);
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMaximumFloat16x8`

```
    {
        return MlasMaximumFloat16x8(ZeroVec, Value);
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMinimumFloat16x4`

```
        Value = MlasMaximumFloat16x4(MlasToLowHalfFloat16x4(MinimumBroadcast), Value);
        Value = MlasMinimumFloat16x4(MlasToLowHalfFloat16x4(Max...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMinimumFloat16x8`

```
        Value = MlasMaximumFloat16x8(MinimumBroadcast, Value);
        Value = MlasMinimumFloat16x8(MaximumBroadcast, Value);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMultiplyAddFloat16x4`

```
    {
        Value = MlasMultiplyAddFloat16x4(Value, MlasToLowHalfFloat16x4(AlphaBroadcast),
                                         MlasToLowHalfFl...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMultiplyAddFloat16x8`

```
    {
        Value = MlasMultiplyAddFloat16x8(Value, AlphaBroadcast, BetaBroadcast);
        Value = MlasMinimumFloat16x8(MaximumBroadcast, Value);
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMultiplyFloat16x4`

```
        MLAS_FLOAT16X4 ValueTimesAlpha =
            MlasMultiplyFloat16x4(Value, MlasToLowHalfFloat16x4(AlphaBroadcast));
        return MlasBitwiseS...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasMultiplyFloat16x8`

```
    {
        MLAS_FLOAT16X8 ValueTimesAlpha = MlasMultiplyFloat16x8(Value, AlphaBroadcast);
        return MlasBitwiseSelectFloat16x8(MlasCmpLessEqua...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasReluActivation`

```
template<>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasReluActivation>
{
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasStoreFloat16x4`

```
            MLAS_FLOAT16X4 Vector = MlasLoadFloat16x4(buffer);
            MlasStoreFloat16x4(buffer, ActivationFunction.Activate(Vector));
          ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasStoreFloat16x8`

```
            MLAS_FLOAT16X8 Vector = MlasLoadFloat16x8(buffer);
            MlasStoreFloat16x8(buffer, ActivationFunction.Activate(Vector));
          ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasStorePartialFloat16x4`

```
            MLAS_FLOAT16X4 res = ActivationFunction.Activate(buf);
            MlasStorePartialFloat16x4(buffer, res, n);
        }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasTanhActivation`

```
template <>
struct MLAS_HALF_ACTIVATION_FUNCTION<MlasTanhActivation> {
#if defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasToLowHalfFloat16x4`

```
    {
        return MlasMaximumFloat16x4(MlasToLowHalfFloat16x4(ZeroVec), Value);
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `MlasZeroFloat16x8`

```
{
    const MLAS_FLOAT16X8 ZeroVec = MlasZeroFloat16x8();

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `magic`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `max`

```
        MinimumBroadcast = MlasBroadcastFloat16x8(min);
        const _mlas_fp16_ max = MLAS_Float2Half(Activation.Parameters.Clip.maximum);
        M...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `maximum`

```
        MinimumBroadcast = MlasBroadcastFloat16x8(min);
        const _mlas_fp16_ max = MLAS_Float2Half(Activation.Parameters.Clip.maximum);
        M...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `memcpy`

```
            MLAS_FLOAT16X4 buf;
            std::memcpy(&buf, buffer, n * sizeof(_mlas_fp16_));
            MLAS_FLOAT16X4 res = ActivationFunction.Ac...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `method`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `min`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `minimum`

```
    {
        const _mlas_fp16_ min = MLAS_Float2Half(Activation.Parameters.Clip.minimum);
        MinimumBroadcast = MlasBroadcastFloat16x8(min);
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `mlas`

```
    {
        const _mlas_fp16_ alpha = MLAS_Float2Half(Activation.Parameters.LeakyRelu.alpha);
        AlphaBroadcast = MlasBroadcastFloat16x8(alpha)...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `mod`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `module`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `multiplication`

```
        // cause rounding of the result to an integer, then subtracing the large number back. The
        // first addition is combined with multiplic...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## N

### `NaN`

```
        // sat_cutoff ~= 9.010913. To guarantee this behavior, we clip input z at sat_cutoff, and
        // leverage the fact that for our implementa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Note`

```
        // tanhh(x). Additionally, we fuse addition of the floating-point exponent bias (15) into
        // the magic bias. Note that addition-subtra...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `neonfp16arith`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `normalized`

```
    const float16x8_t vone_16x8 = vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x3C00)));  // 1.0h
    // The largest z for which sigmoidh(-z) is normal...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `not`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `note`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `nullptr`

```
    auto* CRow = buffer.data();
    const _mlas_fp16_* CAdd = nullptr;
    if (SumBuf_) {
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `number`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## O

### `Output`

```

    _mlas_fp16_* Output = reinterpret_cast<_mlas_fp16_*>(C);
    auto* CRow = buffer.data();
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `only`

```
        // fractional bit, then subtracing the large number back. The trick with adding large number
        // is valid only within certain bounds
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `operation`

```
    //
    // No operation.
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `our`

```
        // sat_cutoff ~= 9.010913. To guarantee this behavior, we clip input z at sat_cutoff, and
        // leverage the fact that for our implementa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `output`

```

        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `outputs`

```
        // For inputs below denormal cutoff, replace output with +0.0f.
        // Note that for NaN inputs, comparison result is false, and outputs a...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `outside`

```
        // (|-z / log(2)| <= 2**10, i.e. |z| <= 0x1.630p+7 = 177.5), but that is acceptable, because
        // inputs x outside of [-4.5078125, 4.507...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `outsize`

```
        // (|-z / log(2)| <= 2**10, i.e. |z| <= 0x1.630p+7 = 177.5), but that is acceptable, because
        // inputs x outside of [-4.5078125, 4.507...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `overflow`

```
        // tanhh(x). Additionally, we fuse addition of the floating-point exponent bias (15) into
        // the magic bias. Note that addition-subtra...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## P

### `Parameters`

```
    {
        const _mlas_fp16_ alpha = MLAS_Float2Half(Activation.Parameters.LeakyRelu.alpha);
        AlphaBroadcast = MlasBroadcastFloat16x8(alpha)...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Ported`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Process`

```
void
MLAS_HALF_GEMM_ACTIVATION_PROCESSOR::Process(
    MLAS_FP16* C,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `p3h2`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `passed`

```
        // leverage the fact that for our implementation tanhf(sat_cutoff) == -1.0h. NaN inputs are
        // passed unchanged.
        vz = vminq_f1...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `point`

```
        // inputs x outside of [-4.5078125, 4.5078125] (i.e. z outsize [0, 4.5078125]) saturate
        // tanhh(x). Additionally, we fuse addition of...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `polynomial`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x398C)));  // 0x1.630p-1h
    // Coefficients of polynomial approximation
    //   exp(-2t) - 1 ~ ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `positive`

```

        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this b...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `product`

```
        // Compute reduced argument n := round(-z / ln2).
        // We do it by adding a large number (magic bias) to the product z * (-1/ln2), which...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## R

### `Really`

```
#else
// Really dumb implementation when fp16 acceleration is not supported

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Reconstruct`

```

        // Reconstruct the exp(-2z) - 1 value:
        //   exp(-2z) - 1 = s * (t * (-2 + t * (c2 + t * c3)) + 1) - 1
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `range`

```
        // the magic bias. Note that addition-subtraction of the large number doesn't cause overflow
        // for inputs in this range.
        floa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `reduced`

```

        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of th...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `reduction`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `reinterpret_cast`

```
{
    auto* Buffer = reinterpret_cast<_mlas_fp16_*>(C);
    switch (Activation_.ActivationKind) {
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `replace`

```
        // First we compute f[-z] := exp(-z) / (1 + exp(-z)) where z = abs(x),
        // then replace result with 1 - f[-z] if x >= 0.
        const ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `represent`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `res`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `result`

```
        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of the...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `return`

```

    MLAS_FLOAT16X8 Activate(MLAS_FLOAT16X8 Value) { return Value; }

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `round`

```

        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of th...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `rounding`

```
        // Compute reduced argument n := round(-z / log(2), 1).
        // We do it by adding a large number (magic bias), which cause rounding of the...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `routines`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `rr1`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `rr2`

```
    //
    // Ported from XNNPACK (f16-sigmoid-aarch64-neonfp16arith-rr2-p3-div.c).
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `runtime_error`

```
        MLAS_UNREFERENCED_PARAMETER(Activation);
        MLAS_THROW_EX(std::runtime_error, "unsupported target architecture");
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## S

### `StartM`

```
    _mlas_fp16_* Buffer,
    size_t StartM,
    size_t StartN,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `StartN`

```
    size_t StartM,
    size_t StartN,
    size_t CountM,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Subtract`

```

        // Subtract the large number back to get final n := round(-z / log(2), 1) as a
        // floating-point number.
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `SumBuf_`

```
        case MlasIdentityActivation: {
            if (SumBuf_) {
                MlasActivationKernel<MlasIdentityActivation>(
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `sat_cutoff`

```
    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UI...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `saturate`

```

    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `saturated`

```

    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `saturates`

```

        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this b...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `scale`

```

        // Create a floating-point number s (scale) such that s == 2**(2n) for inputs which don't
        // cause underflow, i.e. 0 <= z <= 4.507812...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `set`

```
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f(x) := sign...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `sigmoid`

```
    //
    // Ported from XNNPACK (f16-sigmoid-aarch64-neonfp16arith-rr2-p3-div.c).
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `sigmoidh`

```
    const float16x8_t vone_16x8 = vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x3C00)));  // 1.0h
    // The largest z for which sigmoidh(-z) is normal...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `sign`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBC00)));  // -1.0h
    // Mask for the sign bit.
    const uint16x8_t vsign_mask_16x8 = vmovq_n_u...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `single`

```
        // cause rounding of the result to an integer, then subtracing the large number back. The
        // first addition is combined with multiplic...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `size_t`

```
    _mlas_fp16_* Buffer,
    size_t StartM,
    size_t StartN,
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `sizeof`

```
            MLAS_FLOAT16X4 buf;
            std::memcpy(&buf, buffer, n * sizeof(_mlas_fp16_));
            MLAS_FLOAT16X4 res = ActivationFunction.Ac...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `smallest`

```

    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `src`

```
        auto* buffer = CRow;
        const auto* addsrc = ARow;
        size_t n = CountN;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `std`

```
        MLAS_UNREFERENCED_PARAMETER(Activation);
        MLAS_THROW_EX(std::runtime_error, "unsupported target architecture");
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `struct`

```
template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_HALF_ACTIVATION_FUNCTION;

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `structure`

```
    {
        // General structure of the algorithm:
        //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `subtracing`

```
        // We do it by adding a large number (magic bias), which cause rounding of the result to 1
        // fractional bit, then subtracing the larg...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `subtraction`

```
        // tanhh(x). Additionally, we fuse addition of the floating-point exponent bias (15) into
        // the magic bias. Note that addition-subtra...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `such`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `supported`

```
        MLAS_UNREFERENCED_PARAMETER(Activation);
        MLAS_THROW_EX(std::runtime_error, "unsupported target architecture");
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `switch`

```
    auto* Buffer = reinterpret_cast<_mlas_fp16_*>(C);
    switch (Activation_.ActivationKind) {
        case MlasIdentityActivation: {
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## T

### `Templates`

```
//
// Templates for activation functions.
//
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `The`

```

    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `This`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `tanh`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `tanhf`

```
        // sat_cutoff ~= 9.010913. To guarantee this behavior, we clip input z at sat_cutoff, and
        // leverage the fact that for our implementa...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `tanhh`

```

    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `target`

```
        MLAS_UNREFERENCED_PARAMETER(Activation);
        MLAS_THROW_EX(std::runtime_error, "unsupported target architecture");
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `template`

```

template<MLAS_ACTIVATION_KIND ActivationKind>
struct MLAS_HALF_ACTIVATION_FUNCTION;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `that`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `then`

```
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f(x) := sign...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `this`

```
        // The function saturates at -1 for large positive inputs: tanhh(-z) == -1.0h for z >=
        // sat_cutoff ~= 9.010913. To guarantee this be...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `trick`

```
        // We do it by adding a large number (magic bias), which cause rounding of the result to 1
        // fractional bit, then subtracing the larg...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `two`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4008)));  // 0x1.020p+1h
    const float16x8_t vtwo_16x8 = vreinterpretq_f16_u16(vmovq_n_u16(UINT...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `types`

```

    This module implements the activation routines for fp16 data types

```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## U

### `UINT16_C`

```
    const float16x8_t vsat_cutoff_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that u...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Use`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `uint16x4_t`

```
    // Mask for the sign bit.
    const uint16x4_t vsign_mask_16x4 = vmov_n_u16(UINT16_C(0x8000));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `uint16x8_t`

```
    // Mask for the sign bit.
    const uint16x8_t vsign_mask_16x8 = vmovq_n_u16(UINT16_C(0x8000));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `ulp`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp(magic bias) == 0.5 and magic bias === ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `unchanged`

```
        // leverage the fact that for our implementation tanhf(sat_cutoff) == -1.0h. NaN inputs are
        // passed unchanged.
        vz = vminq_f1...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `underflow`

```
        // Create a floating-point number s (scale) such that s == 2**(2n) for inputs which don't
        // cause underflow, i.e. 0 <= z <= 4.5078125...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `unsupported`

```
        MLAS_UNREFERENCED_PARAMETER(Activation);
        MLAS_THROW_EX(std::runtime_error, "unsupported target architecture");
    }
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## V

### `Value`

```

    MLAS_FLOAT16X8 Activate(MLAS_FLOAT16X8 Value) { return Value; }

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `ValueTimesAlpha`

```
    {
        MLAS_FLOAT16X8 ValueTimesAlpha = MlasMultiplyFloat16x8(Value, AlphaBroadcast);
        return MlasBitwiseSelectFloat16x8(MlasCmpLessEqua...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `Vector`

```
        while (n >= 8) {
            MLAS_FLOAT16X8 Vector = MlasLoadFloat16x8(buffer);
            MlasStoreFloat16x8(buffer, ActivationFunction.Acti...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vabs_f16`

```
        // then set its sign according to the sign of x: f(x) := sign(x) * abs(y).
        float16x4_t vz = vabs_f16(vx);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vabsq_f16`

```
        // then set its sign according to the sign of x: f(x) := sign(x) * abs(y).
        float16x8_t vz = vabsq_f16(vx);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vadd_f16`

```
        const float16x4_t vts = vmul_f16(vt, vs);
        const float16x4_t vsmo = vadd_f16(vs, vminus_one_16x4);
        const float16x4_t vemo = vfm...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vaddq_f16`

```
        const float16x8_t vts = vmulq_f16(vt, vs);
        const float16x8_t vsmo = vaddq_f16(vs, vminus_one_16x8);
        const float16x8_t vemo = v...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `valid`

```
        // fractional bit, then subtracing the large number back. The trick with adding large number
        // is valid only within certain bounds
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `value`

```

        // Reconstruct the exp(-2z) - 1 value:
        //   exp(-2z) - 1 = s * (t * (-2 + t * (c2 + t * c3)) + 1) - 1
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vbic_u16`

```
        vf = vreinterpret_f16_u16(
            vbic_u16(vreinterpret_u16_f16(vf), vcagt_f16(vx, vdenorm_cutoff_16x4)));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vbicq_u16`

```
        vf = vreinterpretq_f16_u16(
            vbicq_u16(vreinterpretq_u16_f16(vf), vcagtq_f16(vx, vdenorm_cutoff_16x8)));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vbsl_f16`

```
        // Reconstruct tanh(x) = copysign(y, x)
        vy = vbsl_f16(vsign_mask_16x4, vx, vy);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vbslq_f16`

```
        // Reconstruct tanh(x) = copysign(y, x)
        vy = vbslq_f16(vsign_mask_16x8, vx, vy);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vc2_16x4`

```
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0xBD5B)));  // -0x1.56Cp+0h
    const float16x4_t vc2_16x4 = vreinterpret_f16_u16(vmov_n_u16(UINT16_C...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vc2_16x8`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBD5B)));  // -0x1.56Cp+0h
    const float16x8_t vc2_16x8 =
        vreinterpretq_f16_u16(vmovq_n_...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vc3_16x4`

```
    // on [-log(2)/4, log(2)/4]
    const float16x4_t vc3_16x4 =
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0xBD5B)));  // -0x1.56Cp+0h
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vc3_16x8`

```
    // on [-log(2)/4, log(2)/4]
    const float16x8_t vc3_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBD5B)));  // -0x1.56Cp+0h
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vcagt_f16`

```
        vf = vreinterpret_f16_u16(
            vbic_u16(vreinterpret_u16_f16(vf), vcagt_f16(vx, vdenorm_cutoff_16x4)));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vcagtq_f16`

```
        vf = vreinterpretq_f16_u16(
            vbicq_u16(vreinterpretq_u16_f16(vf), vcagtq_f16(vx, vdenorm_cutoff_16x8)));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vclt_f16`

```
        // Reconstruct sigmoid(x) = x < 0 ? sigmoid(-z) : 1.0 - sigmoid(-z)
        const uint16x4_t vm = vclt_f16(vx, vreinterpret_f16_u16(vmov_n_u16...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vcltq_f16`

```
        // Reconstruct sigmoid(x) = x < 0 ? sigmoid(-z) : 1.0 - sigmoid(-z)
        const uint16x8_t vm = vcltq_f16(vx, vreinterpretq_f16_u16(vmovq_n_...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vdenorm_cutoff_16x4`

```
    // This number is also the largest z for which exph(-z) is normalized.
    const float16x4_t vdenorm_cutoff_16x4 =
        vreinterpret_f16_u16(vm...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vdenorm_cutoff_16x8`

```
    // This number is also the largest z for which exph(-z) is normalized.
    const float16x8_t vdenorm_cutoff_16x8 =
        vreinterpretq_f16_u16(v...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vdiv_f16`

```
        // Reconstruct y = expm1(-2z) / (expm1(-2z) + 2)
        float16x4_t vy = vdiv_f16(vemo, vepo);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vdivq_f16`

```
        // Reconstruct y = expm1(-2z) / (expm1(-2z) + 2)
        float16x8_t vy = vdivq_f16(vemo, vepo);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vector`

```

#include <vector>

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vemo`

```
        const float16x8_t vsmo = vaddq_f16(vs, vminus_one_16x8);
        const float16x8_t vemo = vfmsq_f16(vsmo, vp, vts);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vepo`

```
        // Denominator of the tanh fraction: exp(-2z) + 1 = expm1(-2z) + 2
        const float16x8_t vepo = vaddq_f16(vemo, vtwo_16x8);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `very`

```
        // inputs outside of [-9.703125, 8.3125] (i.e. z outside [0, 9.703125]) underflow or
        // saturate sigmoidh(x). We fixup the result for ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vfma_f16`

```
        // for inputs in this range.
        float16x4_t vn = vfma_f16(vmagic_bias_16x4, vz, vminus_log2e_16x4);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vfmaq_f16`

```
        // for inputs in this range.
        float16x8_t vn = vfmaq_f16(vmagic_bias_16x8, vz, vminus_log2e_16x8);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vfms_f16`

```
        float16x4_t vp = vfma_f16(vc2_16x4, vc3_16x4, vt);
        vp = vfms_f16(vtwo_16x4, vp, vt);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vfmsq_f16`

```
        float16x8_t vp = vfmaq_f16(vc2_16x8, vc3_16x8, vt);
        vp = vfmsq_f16(vtwo_16x8, vp, vt);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vln2_16x4`

```
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0xBDC5)));  // -0x1.714p+0h
    const float16x4_t vln2_16x4 =
        vreinterpret_f16_u16(vmov_n_u16...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vln2_16x8`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBDC5)));  // -0x1.714p+0h
    const float16x8_t vln2_16x8 =
        vreinterpretq_f16_u16(vmovq_n...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vln2_hi_16x4`

```
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0xBDC5)));  // -0x1.714p+0h
    const float16x4_t vln2_hi_16x4 =
        vreinterpret_f16_u16(vmov_n_...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vln2_hi_16x8`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0xBDC5)));  // -0x1.714p+0h
    const float16x8_t vln2_hi_16x8 =
        vreinterpretq_f16_u16(vmov...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vln2_lo_16x4`

```
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0x398C)));  // 0x1.630p-1h
    const float16x4_t vln2_lo_16x4 =
        vreinterpret_f16_u16(vmov_n_u...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vln2_lo_16x8`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x398C)));  // 0x1.630p-1h
    const float16x8_t vln2_lo_16x8 =
        vreinterpretq_f16_u16(vmovq...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vmagic_bias_16x4`

```
    // Large number such that ulp(magic bias) == 0.5 and magic bias === 7.5 mod 2**8.
    const float16x4_t vmagic_bias_16x4 =
        vreinterpret_f1...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vmagic_bias_16x8`

```
    // Large number such that ulp(magic bias) == 0.5 and magic bias === 7.5 mod 2**8.
    const float16x8_t vmagic_bias_16x8 =
        vreinterpretq_f...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vmin_f16`

```
        // passed unchanged.
        vz = vmin_f16(vz, vsat_cutoff_16x4);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vminq_f16`

```
        // passed unchanged.
        vz = vminq_f16(vz, vsat_cutoff_16x8);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vminus_log2e_16x4`

```
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0x620F)));  // 0x1.83Cp+9h
    const float16x4_t vminus_log2e_16x4 =
        vreinterpret_f16_u16(vmo...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vminus_log2e_16x8`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x620F)));  // 0x1.83Cp+9h
    const float16x8_t vminus_log2e_16x8 =
        vreinterpretq_f16_u16(...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vminus_one_16x4`

```
    const float16x4_t vtwo_16x4 = vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0x4000)));  // 2.0h
    const float16x4_t vminus_one_16x4 =
        vreinte...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vminus_one_16x8`

```
    const float16x8_t vtwo_16x8 = vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4000)));  // 2.0h
    const float16x8_t vminus_one_16x8 =
        vrein...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vmov_n_u16`

```
    const float16x4_t vsat_cutoff_16x4 =
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vmovq_n_u16`

```
    const float16x8_t vsat_cutoff_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that u...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vmul_f16`

```
        //                = (s - 1) - (t * s) * p
        const float16x4_t vts = vmul_f16(vt, vs);
        const float16x4_t vsmo = vadd_f16(vs, vmin...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vmulq_f16`

```
        //                = (s - 1) - (t * s) * p
        const float16x8_t vts = vmulq_f16(vt, vs);
        const float16x8_t vsmo = vaddq_f16(vs, vm...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `void`

```
inline
void
MlasActivationKernel(
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vone_16x4`

```
    const float16x4_t vc2_16x4 = vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0x3808)));  // 0x1.020p-1h
    const float16x4_t vone_16x4 = vreinterpret_f1...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vone_16x8`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x3808)));  // 0x1.020p-1h
    const float16x8_t vone_16x8 = vreinterpretq_f16_u16(vmovq_n_u16(UINT...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpret_f16_s16`

```
        // cause underflow, i.e. 0 <= z <= 4.5078125, and -7 <= n <= 0 accordingly.
        const float16x4_t vs = vreinterpret_f16_s16(vshl_n_s16(vre...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpret_f16_u16`

```
    const float16x4_t vsat_cutoff_16x4 =
        vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that ulp...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpret_s16_f16`

```
        // cause underflow, i.e. 0 <= z <= 4.5078125, and -7 <= n <= 0 accordingly.
        const float16x4_t vs = vreinterpret_f16_s16(vshl_n_s16(vre...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpret_u16_f16`

```
        vf = vreinterpret_f16_u16(
            vbic_u16(vreinterpret_u16_f16(vf), vcagt_f16(vx, vdenorm_cutoff_16x4)));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpretq_f16_s16`

```
        // cause underflow, i.e. 0 <= z <= 4.5078125, and -7 <= n <= 0 accordingly.
        const float16x8_t vs = vreinterpretq_f16_s16(vshlq_n_s16(v...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpretq_f16_u16`

```
    const float16x8_t vsat_cutoff_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4482)));  // 0x1.208p+2h
    // Large number such that u...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpretq_s16_f16`

```
        // cause underflow, i.e. 0 <= z <= 4.5078125, and -7 <= n <= 0 accordingly.
        const float16x8_t vs = vreinterpretq_f16_s16(vshlq_n_s16(v...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vreinterpretq_u16_f16`

```
        vf = vreinterpretq_f16_u16(
            vbicq_u16(vreinterpretq_u16_f16(vf), vcagtq_f16(vx, vdenorm_cutoff_16x8)));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vsat_cutoff_16x4`

```
    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x4_t vsat_cutoff_16x4 =
        vreinterpret_f16_u16(vmov_n_u16(UINT...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vsat_cutoff_16x8`

```
    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
        vreinterpretq_f16_u16(vmovq_n_u16(UI...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vshl_n_s16`

```
        // cause underflow, i.e. 0 <= z <= 4.5078125, and -7 <= n <= 0 accordingly.
        const float16x4_t vs = vreinterpret_f16_s16(vshl_n_s16(vre...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vshlq_n_s16`

```
        // cause underflow, i.e. 0 <= z <= 4.5078125, and -7 <= n <= 0 accordingly.
        const float16x8_t vs = vreinterpretq_f16_s16(vshlq_n_s16(v...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vsign_mask_16x4`

```
    // Mask for the sign bit.
    const uint16x4_t vsign_mask_16x4 = vmov_n_u16(UINT16_C(0x8000));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vsign_mask_16x8`

```
    // Mask for the sign bit.
    const uint16x8_t vsign_mask_16x8 = vmovq_n_u16(UINT16_C(0x8000));

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vsmo`

```
        const float16x8_t vts = vmulq_f16(vt, vs);
        const float16x8_t vsmo = vaddq_f16(vs, vminus_one_16x8);
        const float16x8_t vemo = v...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vsub_f16`

```
        // floating-point number.
        vn = vsub_f16(vn, vmagic_bias_16x4);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vsubq_f16`

```
        // floating-point number.
        vn = vsubq_f16(vn, vmagic_bias_16x8);

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vts`

```
        //                = (s - 1) - (t * s) * p
        const float16x8_t vts = vmulq_f16(vt, vs);
        const float16x8_t vsmo = vaddq_f16(vs, vm...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vtwo_16x4`

```
    const float16x4_t vc2_16x4 = vreinterpret_f16_u16(vmov_n_u16(UINT16_C(0x4008)));  // 0x1.020p+1h
    const float16x4_t vtwo_16x4 = vreinterpret_f1...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `vtwo_16x8`

```
        vreinterpretq_f16_u16(vmovq_n_u16(UINT16_C(0x4008)));  // 0x1.020p+1h
    const float16x8_t vtwo_16x8 = vreinterpretq_f16_u16(vmovq_n_u16(UINT...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## W

### `Waite`

```
        // Compute reduced argument t := z - n * log(2). Note that -t = -z - n * log(2).
        // Use Cody-Waite range reduction method (note two co...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `when`

```
#else
// Really dumb implementation when fp16 acceleration is not supported

```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `where`

```
        //
        // First we compute y := expm1(-2z) / (2 + expm1(-2z)) where z = abs(x),
        // then set its sign according to the sign of x: f...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `which`

```

    // The smallest z for which tanhh(-z) is saturated at -1.0h.
    const float16x8_t vsat_cutoff_16x8 =
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `while`

```

    while (CountM-- > 0) {
        _mlas_fp16_* buffer = CRow;
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `with`

```
        // We do it by adding a large number (magic bias), which cause rounding of the result to 1
        // fractional bit, then subtracing the larg...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)

### `within`

```
        // fractional bit, then subtracing the large number back. The trick with adding large number
        // is valid only within certain bounds
  ...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## X

### `XNNPACK`

```
    //
    // Ported from XNNPACK (f16-tanh-aarch64-neonfp16arith-expm1minus-rr1-p3h2-div.c)
    //
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## Z

### `ZeroVec`

```
{
    const MLAS_FLOAT16X8 ZeroVec = MlasZeroFloat16x8();

```

[↑ Back to docs](activate_fp16_cpp_docs.md)


## _

### `_mlas_fp16_`

```
    {
        const _mlas_fp16_ alpha = MLAS_Float2Half(Activation.Parameters.LeakyRelu.alpha);
        AlphaBroadcast = MlasBroadcastFloat16x8(alpha)...
```

[↑ Back to docs](activate_fp16_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
