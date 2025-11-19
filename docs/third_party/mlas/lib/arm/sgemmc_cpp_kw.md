# Keywords Index: sgemmc.cpp

**Source:** `third_party/mlas/lib/arm/sgemmc.cpp`
**Total Keywords:** 144

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `accumulators`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `address`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `alpha`

```
    size_t ldc,
    float alpha
    )
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `and`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## B

### `BElements0`

```

        float32x4_t BElements0;
        float32x4_t BElements1;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `BElements1`

```
        float32x4_t BElements0;
        float32x4_t BElements1;
        float32x4_t BElements2;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `BElements2`

```
        float32x4_t BElements1;
        float32x4_t BElements2;
        float32x4_t BElements3;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `BElements3`

```
        float32x4_t BElements2;
        float32x4_t BElements3;

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `been`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `block`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `bool`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## C

### `Clear`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Compute`

```
        //
        // Compute the 16x1 or 16x2 output block.
        //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `CountK`

```
    float* C,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `CountM`

```
    size_t CountK,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `columns`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `const`

```
MlasSgemmKernel(
    const float* A,
    const float* B,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `cpp`

```

    sgemmc.cpp

```

[↑ Back to docs](sgemmc_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `data`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `definition`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](sgemmc_cpp_docs.md)


## E

### `else`

```

        } else {

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `entire`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## F

### `false`

```
    } else {
        RowsHandled = MlasSgemmKernel<ZeroMode, false>(A, B, C, CountK, CountN, lda, ldc, alpha);
    }
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `float`

```
MlasSgemmKernel(
    const float* A,
    const float* B,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `float32x2_t`

```

        float32x2_t Row0AElements;
        float32x2_t Row1AElements;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `float32x4_t`

```
{
    float32x4_t Row0Block0;
    float32x4_t Row0Block1;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `from`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## H

### `handled`

```

    Returns the number of rows handled.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## I

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](sgemmc_cpp_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `lda`

```
    size_t CountN,
    size_t lda,
    size_t ldc,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `ldc`

```
    size_t lda,
    size_t ldc,
    float alpha
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasSgemmKernelZero(
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `MlasSgemmCopyPackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `MlasSgemmKernel`

```
size_t
MlasSgemmKernel(
    const float* A,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `MlasSgemmKernelAdd`

```
MLASCALL
MlasSgemmKernelAdd(
    const float* A,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `MlasSgemmKernelZero`

```
MLASCALL
MlasSgemmKernelZero(
    const float* A,
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `MlasSgemmTransposePackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Multiply`

```
        //
        // Multiply by the alpha value.
        //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `multiplier`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](sgemmc_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `number`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `output`

```
        //
        // Compute the 16x1 or 16x2 output block.
        //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](sgemmc_cpp_docs.md)


## P

### `ProcessTwoRows`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `packed`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `partial`

```
            //
            // Store the partial output block.
            //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row0AElements`

```

        float32x2_t Row0AElements;
        float32x2_t Row1AElements;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row0Block0`

```
{
    float32x4_t Row0Block0;
    float32x4_t Row0Block1;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row0Block0High`

```

            float32x2_t Row0Block0High;
            float32x2_t Row0Block0Low;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row0Block0Low`

```
            float32x2_t Row0Block0High;
            float32x2_t Row0Block0Low;

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row0Block1`

```
    float32x4_t Row0Block0;
    float32x4_t Row0Block1;
    float32x4_t Row0Block2;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row0Block2`

```
    float32x4_t Row0Block1;
    float32x4_t Row0Block2;
    float32x4_t Row0Block3;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row0Block3`

```
    float32x4_t Row0Block2;
    float32x4_t Row0Block3;

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row1AElements`

```
        float32x2_t Row0AElements;
        float32x2_t Row1AElements;

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row1Block0`

```

    float32x4_t Row1Block0;
    float32x4_t Row1Block1;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row1Block0High`

```

            float32x2_t Row1Block0High;
            float32x2_t Row1Block0Low;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row1Block0Low`

```
            float32x2_t Row1Block0High;
            float32x2_t Row1Block0Low;

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row1Block1`

```
    float32x4_t Row1Block0;
    float32x4_t Row1Block1;
    float32x4_t Row1Block2;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row1Block2`

```
    float32x4_t Row1Block1;
    float32x4_t Row1Block2;
    float32x4_t Row1Block3;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Row1Block3`

```
    float32x4_t Row1Block2;
    float32x4_t Row1Block3;

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `RowsHandled`

```
{
    size_t RowsHandled;

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `return`

```

    return ProcessTwoRows ? 2 : 1;
}
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](sgemmc_cpp_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Store`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `Supplies`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `scalar`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `see`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `sgemmc`

```

    sgemmc.cpp

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `size_t`

```
template<bool ZeroMode, bool ProcessTwoRows>
size_t
MlasSgemmKernel(
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## T

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `template`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `true`

```
    if (CountM >= 2) {
        RowsHandled = MlasSgemmKernel<ZeroMode, true>(A, B, C, CountK, CountN, lda, ldc, alpha);
    } else {
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## U

### `UNREFERENCED_PARAMETER`

```
    if (!ProcessTwoRows) {
        UNREFERENCED_PARAMETER(lda);
        UNREFERENCED_PARAMETER(ldc);
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vadd_f32`

```
                if (!ZeroMode) {
                    Row0Block0Low = vadd_f32(Row0Block0Low, vld1_f32(C));
                }
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vaddq_f32`

```
            if (!ZeroMode) {
                Row0Block0 = vaddq_f32(Row0Block0, vld1q_f32(C));
                Row0Block1 = vaddq_f32(Row0Block1, vld1...
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `value`

```
        //
        // Multiply by the alpha value.
        //
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vdupq_n_f32`

```

        Row0Block0 = vdupq_n_f32(0.0f);
        Row0Block1 = vdupq_n_f32(0.0f);
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vget_high_f32`

```

            Row0Block0High = vget_high_f32(Row0Block0);
            Row0Block0Low = vget_low_f32(Row0Block0);
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vget_low_f32`

```
            Row0Block0High = vget_high_f32(Row0Block0);
            Row0Block0Low = vget_low_f32(Row0Block0);

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vld1_dup_f32`

```

            Row0AElements = vld1_dup_f32(a);

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vld1_f32`

```

            Row0AElements = vld1_f32(a);

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vld1q_f32`

```

            BElements0 = vld1q_f32(B + 0);
            BElements1 = vld1q_f32(B + 4);
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vmlaq_lane_f32`

```

            Row0Block0 = vmlaq_lane_f32(Row0Block0, BElements0, Row0AElements, 0);
            Row0Block1 = vmlaq_lane_f32(Row0Block1, BElements1, Ro...
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vmulq_n_f32`

```

        Row0Block0 = vmulq_n_f32(Row0Block0, alpha);
        Row0Block1 = vmulq_n_f32(Row0Block1, alpha);
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vst1_f32`

```

                vst1_f32(C, Row0Block0Low);
                Row0Block0Low = Row0Block0High;
```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vst1_lane_f32`

```

                vst1_lane_f32(C, Row0Block0Low, 0);

```

[↑ Back to docs](sgemmc_cpp_docs.md)

### `vst1q_f32`

```

            vst1q_f32(C, Row0Block0);
            vst1q_f32(C + 4, Row0Block1);
```

[↑ Back to docs](sgemmc_cpp_docs.md)


## W

### `while`

```

        while (k >= 2) {

```

[↑ Back to docs](sgemmc_cpp_docs.md)


## Z

### `ZeroMode`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](sgemmc_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
