# Keywords Index: DgemmKernelPOWER10.cpp

**Source:** `third_party/mlas/lib/power/DgemmKernelPOWER10.cpp`
**Total Keywords:** 156

---


## A

### `A2Broadcast`

```
    MLAS_FLOAT64X2 ABroadcast[RowCount],
    MLAS_FLOAT64X2 A2Broadcast[RowCount],
    const double* B,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `A2Row`

```
        double ARow[RowCount] = { 0 };
        double A2Row[RowCount] = { 0 };
        __vector_quad acc[8];
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `A2pair`

```
    typedef __vector unsigned char vec_t;
    __vector_pair A2pair, Apair;
#if (defined(__GNUC__) && (__GNUC__ == 10 && __GNUC_MINOR__ <= 3))
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `A3Broadcast`

```
        MLAS_FLOAT64X2 A2Broadcast[RowCount] = { 0 };
        MLAS_FLOAT64X2 A3Broadcast[RowCount] = { 0 };
        MLAS_FLOAT64X2 A4Broadcast[RowCoun...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `A4Broadcast`

```
        MLAS_FLOAT64X2 A3Broadcast[RowCount] = { 0 };
        MLAS_FLOAT64X2 A4Broadcast[RowCount] = { 0 };
        double ARow[RowCount] = { 0 };
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `ABroadcast`

```
    MLAS_FLOAT64X2 AElements[RowCount],
    MLAS_FLOAT64X2 ABroadcast[RowCount]
    )
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `AElements`

```
#include "DgemmKernelpower.h"
struct MlasDgemmBroadcastAElementsMMA
{
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `ARow`

```
    Iteration(
        double ARow[RowCount],
        const double* A,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Accumulators`

```
    Iteration(
        MLAS_FLOAT64X2 Accumulators[RowCount],
        MLAS_FLOAT64X2 AlphaBroadcast
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `AlphaBroadcast`

```
        size_t ldc,
        MLAS_FLOAT64X2 AlphaBroadcast,
        bool ZeroMode
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Apair`

```
    typedef __vector unsigned char vec_t;
    __vector_pair A2pair, Apair;
#if (defined(__GNUC__) && (__GNUC__ == 10 && __GNUC_MINOR__ <= 3))
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `acc`

```
MlasDgemmComputeBlockMMA(
    __vector_quad acc[8],
    MLAS_FLOAT64X2 ABroadcast[RowCount],
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `accumulators`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `address`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `alpha`

```
    size_t ldc,
    double alpha,
    bool ZeroMode
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `and`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## B

### `BElements`

```
{
    MLAS_FLOAT64X2 BElements[4];
    typedef __vector unsigned char vec_t;
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `been`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `block`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `bool`

```
        MLAS_FLOAT64X2 AlphaBroadcast,
        bool ZeroMode
        )
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## C

### `Clear`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Compute`

```
void
MlasDgemmComputeAElements(
    MLAS_FLOAT64X2 AElements[RowCount],
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `CountM`

```
    const double* B,
    size_t CountM
    )
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `char`

```
    MLAS_FLOAT64X2 BElements[4];
    typedef __vector unsigned char vec_t;
    __vector_pair A2pair, Apair;
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `columns`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `const`

```
        double ARow[RowCount],
        const double* A,
        size_t lda
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `cpp`

```

    DgemmKernelPower.cpp

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `DgemmKernelPower`

```

    DgemmKernelPower.cpp

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `DgemmKernelpower`

```

#include "DgemmKernelpower.h"
struct MlasDgemmBroadcastAElementsMMA
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `data`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `defined`

```
    __vector_pair A2pair, Apair;
#if (defined(__GNUC__) && (__GNUC__ == 10 && __GNUC_MINOR__ <= 3))
#if (__BYTE_ORDER__ != __ORDER_BIG_ENDIAN__)
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `definition`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `double`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## E

### `elif`

```
#endif
#elif (defined(__GNUC__) && (__GNUC__ == 11 && __GNUC_MINOR__ <= 2))
    Apair = *reinterpret_cast<__vector_pair *>(&ABroadcast[0]);
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `else`

```
    }
#else
    __builtin_mma_assemble_pair (&Apair, reinterpret_cast<vec_t>(ABroadcast[0]), reinterpret_cast<vec_t>(ABroadcast[1]));
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `endif`

```
    }
#endif
#elif (defined(__GNUC__) && (__GNUC__ == 11 && __GNUC_MINOR__ <= 2))
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `entire`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## F

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `for`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `from`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## H

### `handled`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## I

### `Iteration`

```
    void
    Iteration(
        double ARow[RowCount],
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `implements`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `include`

```

#include "DgemmKernelpower.h"
struct MlasDgemmBroadcastAElementsMMA
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `into`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `kernels`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## L

### `Lane`

```
};
template<unsigned Lane>
struct MlasDgemmStoreScalarMMA
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `lda`

```
        const double* A,
        size_t lda
        )
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `ldc`

```
        double* C,
        size_t ldc,
        MLAS_FLOAT64X2 AlphaBroadcast,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasDgemmKernelPOWER10(
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MLAS_FLOAT64X2`

```
MlasDgemmComputeAElements(
    MLAS_FLOAT64X2 AElements[RowCount],
    MLAS_FLOAT64X2 ABroadcast[RowCount]
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
    static
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasBroadcastFloat64x2`

```
    size_t RowsHandled;
    MLAS_FLOAT64X2 AlphaBroadcast = MlasBroadcastFloat64x2(alpha);
    if (CountM >= 8) {
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmBroadcastAElementsMMA`

```
#include "DgemmKernelpower.h"
struct MlasDgemmBroadcastAElementsMMA
{
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmComputeAElements`

```
void
MlasDgemmComputeAElements(
    MLAS_FLOAT64X2 AElements[RowCount],
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmComputeBlockMMA`

```
void
MlasDgemmComputeBlockMMA(
    __vector_quad acc[8],
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmCopyPackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmKernelPOWER10`

```
MLASCALL
MlasDgemmKernelPOWER10(
    const double* A,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmMMAProcessCount`

```
size_t
MlasDgemmMMAProcessCount(
    const double* A,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmMultiplyAlphaTrailingMMA`

```

struct MlasDgemmMultiplyAlphaTrailingMMA
{
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmProcessCount`

```
    } else if (CountM >= 2) {
        RowsHandled = MlasDgemmProcessCount<2>(A, B, C, CountK, CountN, lda, ldc, AlphaBroadcast, ZeroMode);
    } else ...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmStoreScalarMMA`

```
template<unsigned Lane>
struct MlasDgemmStoreScalarMMA
{
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmStoreVectorMMA`

```
template<size_t VectorCount>
struct MlasDgemmStoreVectorMMA
{
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasDgemmTransposePackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasFgemmLoadAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmLoadAElements>()(AElements, a, lda);
            MlasDgemmComputeAElements<RowCount>(AElements, ABroadc...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasLoadFloat64x2`

```
#endif
    BElements[0] = MlasLoadFloat64x2(B);
    BElements[1] = MlasLoadFloat64x2(B + 2);
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasLoopUnroll`

```

            MlasLoopUnroll<RowCount, MlasFgemmLoadAElements>()(AElements, a, lda);
            MlasDgemmComputeAElements<RowCount>(AElements, ABroadc...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `MlasMultiplyFloat64x2`

```
    {
        Accumulators[Row] = MlasMultiplyFloat64x2(Accumulators[Row], AlphaBroadcast);
    }
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `matrix`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `module`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `multiplier`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `multiply`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `number`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## O

### `operation`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `output`

```
        //
        // Compute the output block.
        //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## P

### `packed`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `partial`

```
            //
            // Store the partial output block.
            //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `precision`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## R

### `Result`

```
    Iteration(
        MLAS_FLOAT64X2 Result[4],
        double* C,
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Row`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `RowCount`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `RowsHandled`

```
{
    size_t RowsHandled;
    MLAS_FLOAT64X2 AlphaBroadcast = MlasBroadcastFloat64x2(alpha);
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `reinterpret_cast`

```
#if (__BYTE_ORDER__ != __ORDER_BIG_ENDIAN__)
    __builtin_mma_assemble_pair (&Apair, reinterpret_cast<vec_t>(ABroadcast[1]), reinterpret_cast<vec_t>(...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `remaining`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `return`

```

    return CountM;
}
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## S

### `Store`

```
template<size_t VectorCount>
struct MlasDgemmStoreVectorMMA
{
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `Supplies`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `scalar`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `see`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `set`

```
        //
        __builtin_mma_xxsetaccz(&acc[0]);
        __builtin_mma_xxsetaccz(&acc[1]);
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `size_t`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `static`

```
    MLAS_FORCEINLINE
    static
    void
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `struct`

```
#include "DgemmKernelpower.h"
struct MlasDgemmBroadcastAElementsMMA
{
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## T

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `This`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `template`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `typedef`

```
    MLAS_FLOAT64X2 BElements[4];
    typedef __vector unsigned char vec_t;
    __vector_pair A2pair, Apair;
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## U

### `unaligned`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `unsigned`

```
    MLAS_FLOAT64X2 BElements[4];
    typedef __vector unsigned char vec_t;
    __vector_pair A2pair, Apair;
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## V

### `Value`

```
        double* c = C + Row * ldc + Lane;
        double Value = Accumulators[Row][Lane];
        if (!ZeroMode) {
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `VectorCount`

```
}
template<size_t VectorCount>
struct MlasDgemmStoreVectorMMA
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `vec_mergee`

```
{
    ABroadcast[0] = vec_mergee (AElements[0], AElements[1]);
    ABroadcast[1] = vec_mergee (AElements[2], AElements[3]);
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `vec_mergeo`

```
    ABroadcast[1] = vec_mergee (AElements[2], AElements[3]);
    ABroadcast[2] = vec_mergeo (AElements[0], AElements[1]);
    ABroadcast[3] = vec_merg...
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `vec_t`

```
    MLAS_FLOAT64X2 BElements[4];
    typedef __vector unsigned char vec_t;
    __vector_pair A2pair, Apair;
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `void`

```
    static
    void
    Iteration(
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## W

### `while`

```
        //
        while (k >= 4) {

```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


## Z

### `ZeroMode`

```
        MLAS_FLOAT64X2 AlphaBroadcast,
        bool ZeroMode
        )
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPOWER10_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
