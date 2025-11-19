# Keywords Index: SgemmKernelWasmSimd.cpp

**Source:** `third_party/mlas/lib/wasm_simd/SgemmKernelWasmSimd.cpp`
**Total Keywords:** 141

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Alpha`

```

    MLAS_FLOAT32X4 Alpha = MlasBroadcastFloat32x4(alpha);

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `accumulators`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `address`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `alpha`

```
    size_t ldc,
    float alpha
    )
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `and`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## B

### `BElements0`

```

        MLAS_FLOAT32X4 BElements0;
        MLAS_FLOAT32X4 BElements1;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `BElements1`

```
        MLAS_FLOAT32X4 BElements0;
        MLAS_FLOAT32X4 BElements1;
        MLAS_FLOAT32X4 BElements2;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `BElements2`

```
        MLAS_FLOAT32X4 BElements1;
        MLAS_FLOAT32X4 BElements2;
        MLAS_FLOAT32X4 BElements3;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `BElements3`

```
        MLAS_FLOAT32X4 BElements2;
        MLAS_FLOAT32X4 BElements3;

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `been`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `block`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `bool`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## C

### `Clear`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Compute`

```
        //
        // Compute the 16x1 or 16x2 output block.
        //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `CountK`

```
    float* C,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `CountM`

```
    size_t CountK,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `columns`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `const`

```
MlasSgemmKernel(
    const float* A,
    const float* B,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `cpp`

```

    SgemmKernelWasmSimd.cpp

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `data`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `definition`

```

    alpha - Supplies the scaler multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## E

### `else`

```

        } else {

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `entire`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## F

### `false`

```
    } else {
        RowsHandled = MlasSgemmKernel<ZeroMode, false>(A, B, C, CountK, CountN, lda, ldc, alpha);
    }
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `float`

```
MlasSgemmKernel(
    const float* A,
    const float* B,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `from`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## H

### `handled`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## I

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `lda`

```
    size_t CountN,
    size_t lda,
    size_t ldc,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `ldc`

```
    size_t lda,
    size_t ldc,
    float alpha
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasSgemmKernelZero(
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
{
    MLAS_FLOAT32X4 Row0Block0;
    MLAS_FLOAT32X4 Row0Block1;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasAddFloat32x4`

```
            if (!ZeroMode) {
                Row0Block0 = MlasAddFloat32x4(Row0Block0, MlasLoadFloat32x4(C));
                Row0Block1 = MlasAddFloa...
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```

    MLAS_FLOAT32X4 Alpha = MlasBroadcastFloat32x4(alpha);

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasExtractLaneFloat32x4`

```

            float Row0Block00 = MlasExtractLaneFloat32x4<0>(Row0Block0);
            float Row0Block01 = MlasExtractLaneFloat32x4<1>(Row0Block0);
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasLoadFloat32x4`

```

            BElements0 = MlasLoadFloat32x4(B + 0);
            BElements1 = MlasLoadFloat32x4(B + 4);
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasMultiplyAddFloat32x4`

```

            Row0Block0 = MlasMultiplyAddFloat32x4(BElements0, Row0AElements0, Row0Block0);
            Row0Block1 = MlasMultiplyAddFloat32x4(BElement...
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```

        Row0Block0 = MlasMultiplyFloat32x4(Row0Block0, Alpha);
        Row0Block1 = MlasMultiplyFloat32x4(Row0Block1, Alpha);
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasSgemmCopyPackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasSgemmKernel`

```
size_t
MlasSgemmKernel(
    const float* A,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasSgemmKernelAdd`

```
MLASCALL
MlasSgemmKernelAdd(
    const float* A,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasSgemmKernelZero`

```
MLASCALL
MlasSgemmKernelZero(
    const float* A,
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasSgemmTransposePackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasStoreFloat32x4`

```

            MlasStoreFloat32x4(C, Row0Block0);
            MlasStoreFloat32x4(C + 4, Row0Block1);
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `MlasZeroFloat32x4`

```

        Row0Block0 = MlasZeroFloat32x4();
        Row0Block1 = MlasZeroFloat32x4();
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Multiply`

```

            Row0Block0 = MlasMultiplyAddFloat32x4(BElements0, Row0AElements0, Row0Block0);
            Row0Block1 = MlasMultiplyAddFloat32x4(BElement...
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `multiplier`

```

    alpha - Supplies the scaler multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `number`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `output`

```
        //
        // Compute the 16x1 or 16x2 output block.
        //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## P

### `ProcessTwoRows`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `packed`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `partial`

```
            //
            // Store the partial output block.
            //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0AElements0`

```

        float Row0AElements0;
        float Row0AElements1;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0AElements1`

```
        float Row0AElements0;
        float Row0AElements1;
        float Row1AElements0;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0Block0`

```
{
    MLAS_FLOAT32X4 Row0Block0;
    MLAS_FLOAT32X4 Row0Block1;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0Block00`

```

            float Row0Block00 = MlasExtractLaneFloat32x4<0>(Row0Block0);
            float Row0Block01 = MlasExtractLaneFloat32x4<1>(Row0Block0);
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0Block01`

```
            float Row0Block00 = MlasExtractLaneFloat32x4<0>(Row0Block0);
            float Row0Block01 = MlasExtractLaneFloat32x4<1>(Row0Block0);
    ...
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0Block1`

```
    MLAS_FLOAT32X4 Row0Block0;
    MLAS_FLOAT32X4 Row0Block1;
    MLAS_FLOAT32X4 Row0Block2;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0Block2`

```
    MLAS_FLOAT32X4 Row0Block1;
    MLAS_FLOAT32X4 Row0Block2;
    MLAS_FLOAT32X4 Row0Block3;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row0Block3`

```
    MLAS_FLOAT32X4 Row0Block2;
    MLAS_FLOAT32X4 Row0Block3;

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1AElements0`

```
        float Row0AElements1;
        float Row1AElements0;
        float Row1AElements1;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1AElements1`

```
        float Row1AElements0;
        float Row1AElements1;

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1Block0`

```

    MLAS_FLOAT32X4 Row1Block0;
    MLAS_FLOAT32X4 Row1Block1;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1Block00`

```
            float Row0Block01 = MlasExtractLaneFloat32x4<1>(Row0Block0);
            float Row1Block00;
            float Row1Block01;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1Block01`

```
            float Row1Block00;
            float Row1Block01;

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1Block1`

```
    MLAS_FLOAT32X4 Row1Block0;
    MLAS_FLOAT32X4 Row1Block1;
    MLAS_FLOAT32X4 Row1Block2;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1Block2`

```
    MLAS_FLOAT32X4 Row1Block1;
    MLAS_FLOAT32X4 Row1Block2;
    MLAS_FLOAT32X4 Row1Block3;
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Row1Block3`

```
    MLAS_FLOAT32X4 Row1Block2;
    MLAS_FLOAT32X4 Row1Block3;

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `RowsHandled`

```
{
    size_t RowsHandled;
    
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `return`

```

    return ProcessTwoRows ? 2 : 1;
}
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `SgemmKernelWasmSimd`

```

    SgemmKernelWasmSimd.cpp

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Store`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `Supplies`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `scaler`

```

    alpha - Supplies the scaler multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `see`

```

    alpha - Supplies the scaler multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `size_t`

```
template<bool ZeroMode, bool ProcessTwoRows>
size_t
MlasSgemmKernel(
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## T

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `template`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `true`

```
    if (CountM >= 2) {
        RowsHandled = MlasSgemmKernel<ZeroMode, true>(A, B, C, CountK, CountN, lda, ldc, alpha);
    } else {
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## U

### `UNREFERENCED_PARAMETER`

```
    if (!ProcessTwoRows) {
        UNREFERENCED_PARAMETER(lda);
        UNREFERENCED_PARAMETER(ldc);
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)

### `value`

```
        //
        // Multiply by the alpha value.
        //
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## W

### `while`

```

        while (k >= 2) {

```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


## Z

### `ZeroMode`

```

template<bool ZeroMode, bool ProcessTwoRows>
size_t
```

[↑ Back to docs](SgemmKernelWasmSimd_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
