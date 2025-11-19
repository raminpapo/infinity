# Keywords Index: tanh.cpp

**Source:** `third_party/mlas/lib/tanh.cpp`
**Total Keywords:** 157

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `algorithm`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `alpha_1`

```
    float UpperRange;
    float alpha_13;
    float alpha_11;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `alpha_11`

```
    float alpha_13;
    float alpha_11;
    float alpha_9;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `alpha_13`

```
    float UpperRange;
    float alpha_13;
    float alpha_11;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `alpha_3`

```
    float alpha_5;
    float alpha_3;
    float alpha_1;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `alpha_5`

```
    float alpha_7;
    float alpha_5;
    float alpha_3;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `alpha_7`

```
    float alpha_9;
    float alpha_7;
    float alpha_5;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `alpha_9`

```
    float alpha_11;
    float alpha_9;
    float alpha_7;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `and`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `are`

```

        MLAS_FLOAT32X4 ValueSquared = MlasMultiplyFloat32x4(Value, Value);

```

[↑ Back to docs](tanh_cpp_docs.md)

### `assembly`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](tanh_cpp_docs.md)


## B

### `Bundles`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)

### `base`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `because`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `below`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `beta_0`

```
    float beta_2;
    float beta_0;
} MlasTanhConstants = {
```

[↑ Back to docs](tanh_cpp_docs.md)

### `beta_2`

```
    float beta_4;
    float beta_2;
    float beta_0;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `beta_4`

```
    float beta_6;
    float beta_4;
    float beta_2;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `beta_6`

```
    float alpha_1;
    float beta_6;
    float beta_4;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `buffer`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `building`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `carries`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `clear`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `coefficients`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `compute`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `computes`

```

    This routine computes the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `const`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)

### `constants`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)

### `cpp`

```

    tanh.cpp

```

[↑ Back to docs](tanh_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `defined`

```
{
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().TanhKernelRoutine(Input, Output, N);
```

[↑ Back to docs](tanh_cpp_docs.md)

### `different`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)


## E

### `Eigen`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `elements`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `else`

```
    GetMlasPlatform().TanhKernelRoutine(Input, Output, N);
#else
    MlasTanhKernel(Input, Output, N);
```

[↑ Back to docs](tanh_cpp_docs.md)

### `endif`

```
    MlasTanhKernel(Input, Output, N);
#endif
}
```

[↑ Back to docs](tanh_cpp_docs.md)

### `ensure`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `exists`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)


## F

### `FMA3`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](tanh_cpp_docs.md)

### `float`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)

### `floating`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)

### `for`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `found`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `from`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `function`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)


## G

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().TanhKernelRoutine(Input, Output, N);
#else
```

[↑ Back to docs](tanh_cpp_docs.md)

### `generic`

```

    This routine implements the generic kernel for the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)


## H

### `hyperbolic`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)


## I

### `Input`

```
MlasTanhKernel(
    const float* Input,
    float* Output,
```

[↑ Back to docs](tanh_cpp_docs.md)

### `implementation`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `implementations`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](tanh_cpp_docs.md)

### `implements`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](tanh_cpp_docs.md)

### `input`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `instruction`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `involved`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)


## K

### `kernel`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)

### `kernels`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `LowerRange`

```
MLAS_INTERNAL_DATA const struct {
    float LowerRange;
    float UpperRange;
```

[↑ Back to docs](tanh_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasTanhKernel(
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MLAS_FLOAT32X4`

```

        MLAS_FLOAT32X4 Value = MlasLoadFloat32x4(Input);

```

[↑ Back to docs](tanh_cpp_docs.md)

### `MLAS_INTERNAL_DATA`

```

MLAS_INTERNAL_DATA const struct {
    float LowerRange;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```
{
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().TanhKernelRoutine(Input, Output, N);
```

[↑ Back to docs](tanh_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```

        Value = MlasMaximumFloat32x4(MlasBroadcastFloat32x4(MlasTanhConstants.LowerRange), Value);
        Value = MlasMinimumFloat32x4(MlasBroadcast...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasComputeTanh`

```
MLASCALL
MlasComputeTanh(
    const float* Input,
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasDivideFloat32x4`

```

        MlasStoreFloat32x4(Output, MlasDivideFloat32x4(p, q));

```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasLoadFloat32x4`

```

        MLAS_FLOAT32X4 Value = MlasLoadFloat32x4(Input);

```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasMaximumFloat32x4`

```

        Value = MlasMaximumFloat32x4(MlasBroadcastFloat32x4(MlasTanhConstants.LowerRange), Value);
        Value = MlasMinimumFloat32x4(MlasBroadcast...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasMinimumFloat32x4`

```
        Value = MlasMaximumFloat32x4(MlasBroadcastFloat32x4(MlasTanhConstants.LowerRange), Value);
        Value = MlasMinimumFloat32x4(MlasBroadcastF...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasMultiplyAddFloat32x4`

```
        MLAS_FLOAT32X4 p;
        p = MlasMultiplyAddFloat32x4(ValueSquared, MlasBroadcastFloat32x4(MlasTanhConstants.alpha_13),
            MlasBroad...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```

        MLAS_FLOAT32X4 ValueSquared = MlasMultiplyFloat32x4(Value, Value);

```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasStoreFloat32x4`

```

        MlasStoreFloat32x4(Output, MlasDivideFloat32x4(p, q));

```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasTanhConstants`

```
    float beta_0;
} MlasTanhConstants = {
    -9.0f,
```

[↑ Back to docs](tanh_cpp_docs.md)

### `MlasTanhKernel`

```
MLASCALL
MlasTanhKernel(
    const float* Input,
```

[↑ Back to docs](tanh_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `max`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `min`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](tanh_cpp_docs.md)

### `modification`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `module`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)


## N

### `NaN`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `NaNs`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `newer`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](tanh_cpp_docs.md)

### `number`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](tanh_cpp_docs.md)


## O

### `Our`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `Output`

```
    const float* Input,
    float* Output,
    size_t N
```

[↑ Back to docs](tanh_cpp_docs.md)

### `odd`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `output`

```

    Output - Supplies the output buffer.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `outputs`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)


## P

### `platform`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `point`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)

### `polynomial`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `process`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](tanh_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `reference`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `requires`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `results`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `return`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `routine`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `routines`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)


## S

### `SSE2`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `Supplies`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `same`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `set`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `sets`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `size_t`

```
    float* Output,
    size_t N
    )
```

[↑ Back to docs](tanh_cpp_docs.md)

### `specific`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `std`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `step`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `struct`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `such`

```
    targets the base instruction set (typically SSE2) while assembly
    implementations target newer instruction sets (such as FMA3).

```

[↑ Back to docs](tanh_cpp_docs.md)


## T

### `TanhKernelRoutine`

```
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().TanhKernelRoutine(Input, Output, N);
#else
```

[↑ Back to docs](tanh_cpp_docs.md)

### `The`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `This`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `tangent`

```

    This module implements routines to compute the hyperbolic tangent function.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `tanh`

```

    tanh.cpp

```

[↑ Back to docs](tanh_cpp_docs.md)

### `target`

```
    found in Eigen. Our usage requires building platform specific versions of
    the algorithm to target different instruction sets. The implementati...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `targets`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `test`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `that`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `they`

```
        // when NaNs are involved, and it's clear from the test's reference outputs that 
        // they want a NaN on output whenever the input is a...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `through`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `two`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `typically`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](tanh_cpp_docs.md)


## U

### `UpperRange`

```
    float LowerRange;
    float UpperRange;
    float alpha_13;
```

[↑ Back to docs](tanh_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](tanh_cpp_docs.md)

### `unreliable`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `usage`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `use`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `uses`

```

    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific vers...
```

[↑ Back to docs](tanh_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](tanh_cpp_docs.md)

### `ValueSquared`

```

        MLAS_FLOAT32X4 ValueSquared = MlasMultiplyFloat32x4(Value, Value);

```

[↑ Back to docs](tanh_cpp_docs.md)

### `v_tmp`

```
        // they want a NaN on output whenever the input is a NaN.
        float v_tmp;
        v_tmp = (Value < MlasTanhConstants.LowerRange) ? MlasTa...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `value`

```

        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `versions`

```
    This implementation uses the same polynomial coefficients and algorithm as
    found in Eigen. Our usage requires building platform specific versi...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `void`

```

void
MLASCALL
```

[↑ Back to docs](tanh_cpp_docs.md)


## W

### `want`

```
        // when NaNs are involved, and it's clear from the test's reference outputs that 
        // they want a NaN on output whenever the input is a...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `when`

```
        // without modification because "std::min" and "std::max" return unreliable results 
        // when NaNs are involved, and it's clear from th...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `whenever`

```
        // when NaNs are involved, and it's clear from the test's reference outputs that 
        // they want a NaN on output whenever the input is a...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `while`

```
    the algorithm to target different instruction sets. The implementation below
    targets the base instruction set (typically SSE2) while assembly
...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `without`

```
        // This odd two-step process exists to ensure an input value of NaN carries through 
        // without modification because "std::min" and "s...
```

[↑ Back to docs](tanh_cpp_docs.md)

### `written`

```
//
// Bundles the floating point constants for use by kernels written in assembly.
//
```

[↑ Back to docs](tanh_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
