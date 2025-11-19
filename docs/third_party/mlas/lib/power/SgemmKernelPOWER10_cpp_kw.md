# Keywords Index: SgemmKernelPOWER10.cpp

**Source:** `third_party/mlas/lib/power/SgemmKernelPOWER10.cpp`
**Total Keywords:** 149

---


## A

### `A2Broadcast`

```
    MLAS_FLOAT32X4 ABroadcast,
    MLAS_FLOAT32X4 A2Broadcast,
    const float* B,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `ABroadcast`

```
    Iteration(
        MLAS_FLOAT32X4 ABroadcast[RowCount],
        const float* A,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `AElements`

```
#include "SgemmKernelpower.h"
struct MlasSgemmBroadcastAElementsMMA
{
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Accumulators`

```
    Iteration(
        MLAS_FLOAT32X4 Accumulators[RowCount],
        MLAS_FLOAT32X4 AlphaBroadcast
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `AlphaBroadcast`

```
        size_t ldc,
        MLAS_FLOAT32X4 AlphaBroadcast,
        bool ZeroMode
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `acc`

```
MlasSgemmComputeBlockMMA(
    __vector_quad acc[8],
    MLAS_FLOAT32X4 ABroadcast,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `accumulators`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `address`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `alpha`

```
    size_t ldc,
    float alpha,
    bool ZeroMode
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `and`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## B

### `BElements`

```
{
    MLAS_FLOAT32X4 BElements[4];
    typedef __vector unsigned char  vec_t;
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `been`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `block`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `bool`

```
        MLAS_FLOAT32X4 AlphaBroadcast,
        bool ZeroMode
        )
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## C

### `Clear`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Compute`

```
void
MlasSgemmComputeAElements(
    MLAS_FLOAT32X4 AElements[RowCount],
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `CountM`

```
    const float* B,
    size_t CountM
    )
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `char`

```
    MLAS_FLOAT32X4 BElements[4];
    typedef __vector unsigned char  vec_t;

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `columns`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `const`

```
        MLAS_FLOAT32X4 ABroadcast[RowCount],
        const float* A,
        size_t lda
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `cpp`

```

    SgemmKernelPower.cpp

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `data`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `definition`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## E

### `else`

```
            rowC[0] = Result[Row] * AlphaBroadcast;
        } else {
            rowC = reinterpret_cast<MLAS_FLOAT32X4 *>(&C[Row * ldc + VectorCount]...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `entire`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## F

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `float`

```
        MLAS_FLOAT32X4 ABroadcast[RowCount],
        const float* A,
        size_t lda
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `from`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## H

### `handled`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## I

### `Iteration`

```
    void
    Iteration(
        MLAS_FLOAT32X4 ABroadcast[RowCount],
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `include`

```

#include "SgemmKernelpower.h"
struct MlasSgemmBroadcastAElementsMMA
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `into`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## L

### `Lane`

```
};
template<unsigned Lane>
struct MlasSgemmStoreScalarMMA
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `lda`

```
        const float* A,
        size_t lda
        )
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `ldc`

```
        float* C,
        size_t ldc,
        MLAS_FLOAT32X4 AlphaBroadcast,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasSgemmKernelPOWER10(
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
    Iteration(
        MLAS_FLOAT32X4 ABroadcast[RowCount],
        const float* A,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
    static
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```
    size_t RowsHandled;
    MLAS_FLOAT32X4 AlphaBroadcast = MlasBroadcastFloat32x4(alpha);

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasFgemmLoadAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmLoadAElements>()(AElements, a, lda);
            MlasSgemmComputeAElements<RowCount>(AElements, ABroadc...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasLoadFloat32x4`

```

    BElements[0] = MlasLoadFloat32x4(B);
    BElements[1] = MlasLoadFloat32x4(B + 4);
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasLoopUnroll`

```

            MlasLoopUnroll<RowCount, MlasFgemmLoadAElements>()(AElements, a, lda);
            MlasSgemmComputeAElements<RowCount>(AElements, ABroadc...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```
    {
        Accumulators[Row] = MlasMultiplyFloat32x4(Accumulators[Row], AlphaBroadcast);
    }
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmBroadcastAElementsMMA`

```
#include "SgemmKernelpower.h"
struct MlasSgemmBroadcastAElementsMMA
{
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmComputeAElements`

```
void
MlasSgemmComputeAElements(
    MLAS_FLOAT32X4 AElements[RowCount],
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmComputeBlockMMA`

```
void
MlasSgemmComputeBlockMMA(
    __vector_quad acc[8],
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmCopyPackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmKernelPOWER10`

```
MLASCALL
MlasSgemmKernelPOWER10(
    const float* A,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmMMAProcessCount`

```
size_t
MlasSgemmMMAProcessCount(
    const float* A,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmMultiplyAlphaTrailingMMA`

```

struct MlasSgemmMultiplyAlphaTrailingMMA
{
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmProcessCount`

```
    } else if (CountM >= 2) {
        RowsHandled = MlasSgemmProcessCount<2>(A, B, C, CountK, CountN, lda, ldc, AlphaBroadcast, ZeroMode);
    } else ...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmStoreScalarMMA`

```
template<unsigned Lane>
struct MlasSgemmStoreScalarMMA
{
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmStoreVectorMMA`

```
template<size_t VectorCount>
struct MlasSgemmStoreVectorMMA
{
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `MlasSgemmTransposePackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `multiplier`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `number`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `output`

```
        //
        // Compute the output block.
        //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## P

### `packed`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `partial`

```
            //
            // Store the partial output block.
            //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## R

### `Result`

```
    Iteration(
        MLAS_FLOAT32X4 Result[4],
        float* C,
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Row`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `RowCount`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `RowsHandled`

```
{
    size_t RowsHandled;
    MLAS_FLOAT32X4 AlphaBroadcast = MlasBroadcastFloat32x4(alpha);
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `reinterpret_cast`

```
    BElements[3] = MlasLoadFloat32x4(B + 12);
   __builtin_mma_xvf32gerpp (&acc[0], reinterpret_cast<vec_t>(ABroadcast), reinterpret_cast<vec_t>(BElem...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `remaining`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `return`

```

    return CountM;
}
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `SgemmKernelPower`

```

    SgemmKernelPower.cpp

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `SgemmKernelpower`

```

#include "SgemmKernelpower.h"
struct MlasSgemmBroadcastAElementsMMA
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Store`

```
template<size_t VectorCount>
struct MlasSgemmStoreVectorMMA
{
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `Supplies`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `scalar`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `see`

```

    alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `set`

```
        //
        __builtin_mma_xxsetaccz(&acc[0]);
        __builtin_mma_xxsetaccz(&acc[1]);
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `size_t`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `static`

```
    MLAS_FORCEINLINE
    static
    void
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `struct`

```
#include "SgemmKernelpower.h"
struct MlasSgemmBroadcastAElementsMMA
{
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## T

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `template`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `typedef`

```
    MLAS_FLOAT32X4 BElements[4];
    typedef __vector unsigned char  vec_t;

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## U

### `unaligned`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `unsigned`

```
    MLAS_FLOAT32X4 BElements[4];
    typedef __vector unsigned char  vec_t;

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## V

### `Value`

```
        float* c = C + Row * ldc + Lane;
        float Value = Accumulators[Row][Lane];
        if (!ZeroMode) {
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `VectorCount`

```
}
template<size_t VectorCount>
struct MlasSgemmStoreVectorMMA
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `vec_mergee`

```
        __vector float a1,a2;
        a1 = vec_mergee (AElements[0], AElements[1]);
        a2 = vec_mergee (AElements[2], AElements[3]);
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `vec_mergeo`

```
        ABroadcast[2] =vec_xxpermdi(a1,a2,3);
        a1 = vec_mergeo (AElements[0], AElements[1]);
        a2 = vec_mergeo (AElements[2], AElements[3...
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `vec_t`

```
    MLAS_FLOAT32X4 BElements[4];
    typedef __vector unsigned char  vec_t;

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `vec_xxpermdi`

```
        a2 = vec_mergee (AElements[2], AElements[3]);
        ABroadcast[0] =vec_xxpermdi(a1,a2,0);
        ABroadcast[2] =vec_xxpermdi(a1,a2,3);
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `void`

```
    static
    void
    Iteration(
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## W

### `while`

```
        //
        while (k >= 4) {

```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


## Z

### `ZeroMode`

```
        MLAS_FLOAT32X4 AlphaBroadcast,
        bool ZeroMode
        )
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelPOWER10_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
