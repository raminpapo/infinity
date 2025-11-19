# Keywords Index: erf.cpp

**Source:** `third_party/mlas/lib/erf.cpp`
**Total Keywords:** 189

---


## A

### `AbsValue`

```
        MLAS_FLOAT32X4 SignMask = MlasAndFloat32x4(Value, NegZero);
        MLAS_FLOAT32X4 AbsValue = MlasAndNotFloat32x4(NegZero, Value);
        Abs...
```

[↑ Back to docs](erf_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](erf_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](erf_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](erf_cpp_docs.md)

### `algorithm`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `and`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `assembly`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](erf_cpp_docs.md)


## B

### `Bundles`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](erf_cpp_docs.md)

### `base`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](erf_cpp_docs.md)

### `below`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)

### `bigger`

```

        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_bi...
```

[↑ Back to docs](erf_cpp_docs.md)

### `buffer`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](erf_cpp_docs.md)

### `building`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](erf_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](erf_cpp_docs.md)

### `calculate`

```

    // Independent parameters to calculate Exp for Erff()
    88.3762626647950f,
```

[↑ Back to docs](erf_cpp_docs.md)

### `calculation`

```

        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_bi...
```

[↑ Back to docs](erf_cpp_docs.md)

### `clear`

```

        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_bi...
```

[↑ Back to docs](erf_cpp_docs.md)

### `coefficients`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `com`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)

### `compute`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)

### `computes`

```

    This routine computes the error function.

```

[↑ Back to docs](erf_cpp_docs.md)

### `const`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](erf_cpp_docs.md)

### `constants`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](erf_cpp_docs.md)

### `cpp`

```

    erf.cpp

```

[↑ Back to docs](erf_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](erf_cpp_docs.md)

### `defined`

```
{
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().ErfKernelRoutine(Input, Output, N);
```

[↑ Back to docs](erf_cpp_docs.md)

### `different`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)


## E

### `ErfBIG_P0`

```
    float ErfReserved0;
    float ErfBIG_P0;
    float ErfBIG_P1;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfBIG_P1`

```
    float ErfBIG_P0;
    float ErfBIG_P1;
    float ErfBIG_P2;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfBIG_P2`

```
    float ErfBIG_P1;
    float ErfBIG_P2;
    float ErfBIG_P3;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfBIG_P3`

```
    float ErfBIG_P2;
    float ErfBIG_P3;
    float ErfBIG_P4;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfBIG_P4`

```
    float ErfBIG_P3;
    float ErfBIG_P4;
    float ErfBIG_P5;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfBIG_P5`

```
    float ErfBIG_P4;
    float ErfBIG_P5;
    float ErfBIG_P6_Minus_One;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfBIG_P6_Minus_One`

```
    float ErfBIG_P5;
    float ErfBIG_P6_Minus_One;
    float ErfNegZero;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfKernelRoutine`

```
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().ErfKernelRoutine(Input, Output, N);
#else
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfNegZero`

```
    float ErfBIG_P6_Minus_One;
    float ErfNegZero;
    float ErfOne;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfOne`

```
    float ErfNegZero;
    float ErfOne;

```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfReserved0`

```
    float ErfSMALL_P5_Minus_One;
    float ErfReserved0;
    float ErfBIG_P0;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfSMALL_P0`

```
    float ErfSplitBoundary;
    float ErfSMALL_P0;
    float ErfSMALL_P1;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfSMALL_P1`

```
    float ErfSMALL_P0;
    float ErfSMALL_P1;
    float ErfSMALL_P2;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfSMALL_P2`

```
    float ErfSMALL_P1;
    float ErfSMALL_P2;
    float ErfSMALL_P3;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfSMALL_P3`

```
    float ErfSMALL_P2;
    float ErfSMALL_P3;
    float ErfSMALL_P4;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfSMALL_P4`

```
    float ErfSMALL_P3;
    float ErfSMALL_P4;
    float ErfSMALL_P5_Minus_One;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfSMALL_P5_Minus_One`

```
    float ErfSMALL_P4;
    float ErfSMALL_P5_Minus_One;
    float ErfReserved0;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfSplitBoundary`

```
    float ErfUpperAbsRange;
    float ErfSplitBoundary;
    float ErfSMALL_P0;
```

[↑ Back to docs](erf_cpp_docs.md)

### `ErfUpperAbsRange`

```
MLAS_INTERNAL_DATA const struct {
    float ErfUpperAbsRange;
    float ErfSplitBoundary;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Erff`

```

    // Independent parameters to calculate Exp for Erff()
    88.3762626647950f,
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp`

```

    float Exp_UpperRange;
    float Exp_LowerRange;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_C`

```
    float Exp_P6;
    float Exp_C;
    int32_t Exp_X7F;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_Log2Reciprocal`

```
    float Exp_LowerRange;
    float Exp_Log2Reciprocal;
    float Exp_log2_hi;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_LowerRange`

```
    float Exp_UpperRange;
    float Exp_LowerRange;
    float Exp_Log2Reciprocal;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_P0`

```
    float Exp_log2_lo;
    float Exp_P0;
    float Exp_P1;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_P1`

```
    float Exp_P0;
    float Exp_P1;
    float Exp_P2;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_P2`

```
    float Exp_P1;
    float Exp_P2;
    float Exp_P3;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_P3`

```
    float Exp_P2;
    float Exp_P3;
    float Exp_P4;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_P4`

```
    float Exp_P3;
    float Exp_P4;
    float Exp_P5;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_P5`

```
    float Exp_P4;
    float Exp_P5;
    float Exp_P6;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_P6`

```
    float Exp_P5;
    float Exp_P6;
    float Exp_C;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_UpperRange`

```

    float Exp_UpperRange;
    float Exp_LowerRange;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_X7F`

```
    float Exp_C;
    int32_t Exp_X7F;
} MlasErfConstants = {
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_log2_hi`

```
    float Exp_Log2Reciprocal;
    float Exp_log2_hi;
    float Exp_log2_lo;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Exp_log2_lo`

```
    float Exp_log2_hi;
    float Exp_log2_lo;
    float Exp_P0;
```

[↑ Back to docs](erf_cpp_docs.md)

### `efficient`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `elements`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](erf_cpp_docs.md)

### `else`

```
        }
        else {
            float SquareValue = AbsValue * AbsValue;
```

[↑ Back to docs](erf_cpp_docs.md)

### `endif`

```
    MlasErfKernel(Input, Output, N);
#endif
}
```

[↑ Back to docs](erf_cpp_docs.md)

### `erf`

```

    erf.cpp

```

[↑ Back to docs](erf_cpp_docs.md)

### `erff`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)

### `error`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)

### `exp`

```

        // 1.0 - exp(-r_big), no need to do min()
        r_big = MlasXorFloat32x4(r_big, MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero)); // -r...
```

[↑ Back to docs](erf_cpp_docs.md)

### `exp_c`

```
        r_big = MlasMaximumFloat32x4(MlasBroadcastFloat32x4(MlasErfConstants.Exp_LowerRange), r_big);
        MLAS_FLOAT32X4 exp_c = MlasBroadcastFloa...
```

[↑ Back to docs](erf_cpp_docs.md)


## F

### `FMA3`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](erf_cpp_docs.md)

### `fabsf`

```
        float Value = *Input++;
        float AbsValue = fabsf(Value);

```

[↑ Back to docs](erf_cpp_docs.md)

### `faithfully`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)

### `float`

```
MLAS_INTERNAL_DATA const struct {
    float ErfUpperAbsRange;
    float ErfSplitBoundary;
```

[↑ Back to docs](erf_cpp_docs.md)

### `for`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)

### `found`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)

### `function`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)


## G

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().ErfKernelRoutine(Input, Output, N);
#else
```

[↑ Back to docs](erf_cpp_docs.md)

### `generic`

```

    This routine implements the generic kernel for the error function.

```

[↑ Back to docs](erf_cpp_docs.md)


## H

### `https`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)

### `hyperbolic`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)


## I

### `INT`

```

MLAS_INTERNAL_DATA const struct {
    float ErfUpperAbsRange;
```

[↑ Back to docs](erf_cpp_docs.md)

### `Independent`

```

    // Independent parameters to calculate Exp for Erff()
    88.3762626647950f,
```

[↑ Back to docs](erf_cpp_docs.md)

### `Input`

```
MlasErfKernel(
    const float* Input,
    float* Output,
```

[↑ Back to docs](erf_cpp_docs.md)

### `implementation`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `implementations`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](erf_cpp_docs.md)

### `implements`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](erf_cpp_docs.md)

### `input`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](erf_cpp_docs.md)

### `instruction`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)

### `int`

```
    float Exp_C;
    int32_t Exp_X7F;
} MlasErfConstants = {
```

[↑ Back to docs](erf_cpp_docs.md)

### `int32_t`

```
    float Exp_C;
    int32_t Exp_X7F;
} MlasErfConstants = {
```

[↑ Back to docs](erf_cpp_docs.md)

### `into`

```

        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_bi...
```

[↑ Back to docs](erf_cpp_docs.md)


## K

### `kernel`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](erf_cpp_docs.md)

### `kernels`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](erf_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](erf_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](erf_cpp_docs.md)

### `ldexpf`

```

            r = 1.0f - ldexpf(y, (int)r);
            r = (Value <= -0.0f) ? -r : r;
```

[↑ Back to docs](erf_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](erf_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasErfKernel(
```

[↑ Back to docs](erf_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
    while (N >= 4) {
        MLAS_FLOAT32X4 Value = MlasLoadFloat32x4(Input);
        MLAS_FLOAT32X4 NegZero = MlasBroadcastFloat32x4(MlasErfConstants...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MLAS_INTERNAL_DATA`

```

MLAS_INTERNAL_DATA const struct {
    float ErfUpperAbsRange;
```

[↑ Back to docs](erf_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```
{
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().ErfKernelRoutine(Input, Output, N);
```

[↑ Back to docs](erf_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasAndFloat32x4`

```
        MLAS_FLOAT32X4 NegZero = MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero);
        MLAS_FLOAT32X4 SignMask = MlasAndFloat32x4(Value, NegZer...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasAndNotFloat32x4`

```
        MLAS_FLOAT32X4 SignMask = MlasAndFloat32x4(Value, NegZero);
        MLAS_FLOAT32X4 AbsValue = MlasAndNotFloat32x4(NegZero, Value);
        Abs...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```
        MLAS_FLOAT32X4 Value = MlasLoadFloat32x4(Input);
        MLAS_FLOAT32X4 NegZero = MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero);
       ...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasComputeErf`

```
MLASCALL
MlasComputeErf(
    const float* Input,
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasErfConstants`

```
    int32_t Exp_X7F;
} MlasErfConstants = {
    3.925f,
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasErfKernel`

```
MLASCALL
MlasErfKernel(
    const float* Input,
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasGreaterThanFloat32x4`

```
        r_small = MlasMultiplyAddFloat32x4(r_small, AbsValue, AbsValue);
        MLAS_FLOAT32X4 split_mask = MlasGreaterThanFloat32x4(AbsValue, MlasBr...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasLoadFloat32x4`

```
    while (N >= 4) {
        MLAS_FLOAT32X4 Value = MlasLoadFloat32x4(Input);
        MLAS_FLOAT32X4 NegZero = MlasBroadcastFloat32x4(MlasErfConstants...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasMaximumFloat32x4`

```
        r_big = MlasXorFloat32x4(r_big, MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero)); // -r_big
        r_big = MlasMaximumFloat32x4(MlasBroad...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasMinimumFloat32x4`

```
        MLAS_FLOAT32X4 AbsValue = MlasAndNotFloat32x4(NegZero, Value);
        AbsValue = MlasMinimumFloat32x4(MlasBroadcastFloat32x4(MlasErfConstants...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasMultiplyAddFloat32x4`

```
        MLAS_FLOAT32X4 r_small = MlasBroadcastFloat32x4(MlasErfConstants.ErfSMALL_P0);
        r_small = MlasMultiplyAddFloat32x4(r_small, SquareValue...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```
        AbsValue = MlasMinimumFloat32x4(MlasBroadcastFloat32x4(MlasErfConstants.ErfUpperAbsRange), AbsValue);
        MLAS_FLOAT32X4 SquareValue = Mla...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasOrFloat32x4`

```
        // merge two splits results
        y = MlasOrFloat32x4(r_small, y);
        y = MlasOrFloat32x4(y, SignMask);
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasPowerOf2Float32x4`

```
        // 1.0 - exp(fx) * 2^INT(r)
        y = MlasMultiplyFloat32x4(y, MlasPowerOf2Float32x4(r));
        y = MlasSubtractFloat32x4(MlasBroadcastFlo...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasStoreFloat32x4`

```

        MlasStoreFloat32x4(Output, y);

```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasSubtractFloat32x4`

```
        MLAS_FLOAT32X4 r = MlasMultiplyAddFloat32x4(MlasBroadcastFloat32x4(MlasErfConstants.Exp_Log2Reciprocal), r_big, exp_c);
        r = MlasSubtra...
```

[↑ Back to docs](erf_cpp_docs.md)

### `MlasXorFloat32x4`

```
        // 1.0 - exp(-r_big), no need to do min()
        r_big = MlasXorFloat32x4(r_big, MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero)); // -r_...
```

[↑ Back to docs](erf_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](erf_cpp_docs.md)

### `max`

```

            r_big = std::max(-r_big, MlasErfConstants.Exp_LowerRange);
            r = MlasErfConstants.Exp_Log2Reciprocal * r_big + MlasErfConstants...
```

[↑ Back to docs](erf_cpp_docs.md)

### `merge`

```

        // merge two splits results
        y = MlasOrFloat32x4(r_small, y);
```

[↑ Back to docs](erf_cpp_docs.md)

### `min`

```

        // 1.0 - exp(-r_big), no need to do min()
        r_big = MlasXorFloat32x4(r_big, MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero)); // -r...
```

[↑ Back to docs](erf_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](erf_cpp_docs.md)

### `module`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](erf_cpp_docs.md)

### `NegZero`

```
    float ErfBIG_P6_Minus_One;
    float ErfNegZero;
    float ErfOne;
```

[↑ Back to docs](erf_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](erf_cpp_docs.md)

### `need`

```

        // 1.0 - exp(-r_big), no need to do min()
        r_big = MlasXorFloat32x4(r_big, MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero)); // -r...
```

[↑ Back to docs](erf_cpp_docs.md)

### `newer`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](erf_cpp_docs.md)

### `number`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](erf_cpp_docs.md)


## O

### `Our`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)

### `Output`

```
    const float* Input,
    float* Output,
    size_t N
```

[↑ Back to docs](erf_cpp_docs.md)

### `output`

```

    Output - Supplies the output buffer.

```

[↑ Back to docs](erf_cpp_docs.md)


## P

### `parameters`

```

    // Independent parameters to calculate Exp for Erff()
    88.3762626647950f,
```

[↑ Back to docs](erf_cpp_docs.md)

### `platform`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)

### `polynomial`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `process`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](erf_cpp_docs.md)


## Q

### `questions`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](erf_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](erf_cpp_docs.md)

### `r_big`

```
        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_big...
```

[↑ Back to docs](erf_cpp_docs.md)

### `r_small`

```

        MLAS_FLOAT32X4 r_small = MlasBroadcastFloat32x4(MlasErfConstants.ErfSMALL_P0);
        r_small = MlasMultiplyAddFloat32x4(r_small, SquareValu...
```

[↑ Back to docs](erf_cpp_docs.md)

### `requires`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](erf_cpp_docs.md)

### `results`

```

        // merge two splits results
        y = MlasOrFloat32x4(r_small, y);
```

[↑ Back to docs](erf_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](erf_cpp_docs.md)

### `rounded`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)

### `routine`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)

### `routines`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)


## S

### `SSE2`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](erf_cpp_docs.md)

### `SignMask`

```
        MLAS_FLOAT32X4 NegZero = MlasBroadcastFloat32x4(MlasErfConstants.ErfNegZero);
        MLAS_FLOAT32X4 SignMask = MlasAndFloat32x4(Value, NegZer...
```

[↑ Back to docs](erf_cpp_docs.md)

### `SquareValue`

```
        AbsValue = MlasMinimumFloat32x4(MlasBroadcastFloat32x4(MlasErfConstants.ErfUpperAbsRange), AbsValue);
        MLAS_FLOAT32X4 SquareValue = Mla...
```

[↑ Back to docs](erf_cpp_docs.md)

### `Supplies`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](erf_cpp_docs.md)

### `same`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `set`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)

### `sets`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)

### `size_t`

```
    float* Output,
    size_t N
    )
```

[↑ Back to docs](erf_cpp_docs.md)

### `smaller`

```

        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_bi...
```

[↑ Back to docs](erf_cpp_docs.md)

### `specific`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)

### `split_mask`

```
        r_small = MlasMultiplyAddFloat32x4(r_small, AbsValue, AbsValue);
        MLAS_FLOAT32X4 split_mask = MlasGreaterThanFloat32x4(AbsValue, MlasBr...
```

[↑ Back to docs](erf_cpp_docs.md)

### `splits`

```

        // merge two splits results
        y = MlasOrFloat32x4(r_small, y);
```

[↑ Back to docs](erf_cpp_docs.md)

### `stackoverflow`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-fa...
```

[↑ Back to docs](erf_cpp_docs.md)

### `std`

```
        if (AbsValue > MlasErfConstants.ErfSplitBoundary) {
            AbsValue = std::min(MlasErfConstants.ErfUpperAbsRange, AbsValue);
            ...
```

[↑ Back to docs](erf_cpp_docs.md)

### `struct`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)

### `such`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](erf_cpp_docs.md)


## T

### `The`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)

### `This`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)

### `tangent`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](erf_cpp_docs.md)

### `target`

```
    Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementation below
    tar...
```

[↑ Back to docs](erf_cpp_docs.md)

### `targets`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](erf_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](erf_cpp_docs.md)

### `two`

```

        // merge two splits results
        y = MlasOrFloat32x4(r_small, y);
```

[↑ Back to docs](erf_cpp_docs.md)

### `typically`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](erf_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](erf_cpp_docs.md)

### `usage`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)

### `use`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)

### `uses`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in: https://stackoverflow.com/questions/35148198/efficient-f...
```

[↑ Back to docs](erf_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](erf_cpp_docs.md)

### `value`

```

        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_bi...
```

[↑ Back to docs](erf_cpp_docs.md)

### `versions`

```
    found in: https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff
    Our usage requires b...
```

[↑ Back to docs](erf_cpp_docs.md)

### `void`

```

void
MLASCALL
```

[↑ Back to docs](erf_cpp_docs.md)


## W

### `while`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](erf_cpp_docs.md)

### `written`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](erf_cpp_docs.md)


## Z

### `zero`

```

        AbsValue = MlasAndFloat32x4(split_mask, AbsValue); // clear smaller value into zero for bigger number calculation
        MLAS_FLOAT32X4 r_bi...
```

[↑ Back to docs](erf_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
