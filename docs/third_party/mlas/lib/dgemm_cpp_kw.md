# Keywords Index: dgemm.cpp

**Source:** `third_party/mlas/lib/dgemm.cpp`
**Total Keywords:** 294

---


## A

### `AVX`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `AVX512F`

```
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Any`

```
    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remain...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Apply`

```
    //
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Avoid`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `across`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `address`

```

    C - Supplies the address of matrix C.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `all`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `along`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `alpha`

```
    size_t ldc,
    double alpha,
    bool ZeroMode
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `and`

```
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `are`

```

    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remai...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `arithmetic`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](dgemm_cpp_docs.md)


## B

### `BatchSize`

```
    const MLAS_DGEMM_DATA_PARAMS* Data,
    size_t BatchSize,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `BetaBroadcast`

```
{
    MLAS_FLOAT64X2 BetaBroadcast = MlasBroadcastFloat64x2(beta);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `BlockedN`

```

    const size_t BlockedN = (N + MLAS_DGEMM_STRIDEN_THREAD_ALIGN - 1) /
        MLAS_DGEMM_STRIDEN_THREAD_ALIGN;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `been`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `beta`

```
    size_t ldc,
    double beta
    )
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `better`

```
    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remain...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `bool`

```
    double alpha,
    bool ZeroMode
    )
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `buffer`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)


## C

### `CBLAS_TRANSPOSE`

```
MlasDgemmOperation(
    CBLAS_TRANSPOSE TransA,
    CBLAS_TRANSPOSE TransB,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `CblasNoTrans`

```

    } else if (TransA == CblasNoTrans) {

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Chance`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Columns`

```

    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remai...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Complexity`

```

    const double Complexity = double(M) * double(N) * double(K);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Compute`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Context`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `CountK`

```
    double* C,
    size_t CountK,
    size_t CountM,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `CountM`

```
    double* C,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t ldc,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `CountX`

```
    size_t CountY,
    size_t CountX
    )
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `CountY`

```
    size_t lda,
    size_t CountY,
    size_t CountX
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Currently`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `calling`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `case`

```
    //
    // Special case the handling of the remaining columns less than 16 elements
    // wide.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `changing`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `columns`

```

    CountN - Supplies the number of columns from matrix C.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `const`

```
    double* D,
    const double* A,
    size_t lda,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `context`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `contiguous`

```
    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remain...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `copies`

```

    This routine copies elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `copy`

```

    CountX - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `could`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `cpp`

```

    dgemm.cpp

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `current`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](dgemm_cpp_docs.md)


## D

### `DGEMM`

```
    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Data`

```
    const size_t K,
    const MLAS_DGEMM_DATA_PARAMS* Data,
    const ptrdiff_t ThreadId
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Define`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Dispatch`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `data`

```
    //
    // Copy data from matrix B into the destination buffer 16 columns at a
    // time.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `define`

```

#define MLAS_DGEMM_TRANSA_ROWS              12

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `defined`

```

#if defined (MLAS_TARGET_AMD64)  || defined (MLAS_TARGET_POWER)

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `definition`

```

    beta - Supplies the scalar beta multiplier (see DGEMM definition).

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `destination`

```

    This routine transposes elements from the source matrix to the destination
    buffer.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `dgemm`

```

    dgemm.cpp

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `dimension`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `disable`

```
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
#endif
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `double`

```

    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)


## E

### `Expand`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `each`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `elements`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `else`

```
            _mm_store_sd(c, _mm_mul_sd(_mm_load_sd(c), BetaBroadcast));
#else
            *c = *c * beta;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `endif`

```
            *c = *c * beta;
#endif
        }
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `equals`

```
    //
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `execute`

```

    This routine is invoked from a worker thread to execute a segment of a
    DGEMM operation.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `exit`

```
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `expand`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](dgemm_cpp_docs.md)


## F

### `FMA3`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `first`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `float64x2x4_t`

```
#if defined(MLAS_NEON64_INTRINSICS)
        float64x2x4_t ZeroFloat64x2x4 = { ZeroFloat64x2, ZeroFloat64x2, ZeroFloat64x2, ZeroFloat64x2 };
#endif
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `for`

```
    //
    // Transpose elements from matrix A into the destination buffer for the
    // remaining columns.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `from`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)


## G

### `GemmDoubleKernel`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
        RowsHandled = GetMlasPlatform().GemmDoubleKe...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `GemmIdx`

```
    MlasTrySimpleParallel(ThreadPool, TotalThreads, [=](ptrdiff_t tid) {
        const ptrdiff_t GemmIdx = tid / ThreadsPerGemm;
        const ptrdiff...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
        RowsHandled = GetMlasPlatform().GemmDoubleKe...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](dgemm_cpp_docs.md)


## H

### `Handle`

```

        size_t RowsHandled;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `handling`

```
    //
    // Special case the handling of the remaining columns less than 16 elements
    // wide.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `have`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](dgemm_cpp_docs.md)


## I

### `implements`

```

    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `index`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `input`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `inside`

```
    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remain...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `into`

```
    //
    // Transpose elements from matrix A into the destination buffer 4 columns
    // at a time.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `invoked`

```

    This routine is invoked from a worker thread to execute a segment of a
    DGEMM operation.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `involving`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](dgemm_cpp_docs.md)


## K

### `kernel`

```
    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remain...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `kernels`

```
    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remain...
```

[↑ Back to docs](dgemm_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `lda`

```
    const double* A,
    size_t lda,
    size_t CountY,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ldb`

```
    const double* B,
    size_t ldb,
    size_t CountX,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    double beta
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ldd`

```
{
    size_t ldd = CountX;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `less`

```
    contiguous for better locality inside the DGEMM kernels. Any remaining
    columns less than 8 elements wide are zero-padded.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `local`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `locality`

```
    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remain...
```

[↑ Back to docs](dgemm_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasGemmBatch(
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_DECLSPEC_ALIGN`

```
    double PanelA[MLAS_DGEMM_TRANSA_ROWS * MLAS_DGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(double PanelB[MLAS_DGEMM_STRIDEN * MLAS_DGEMM_STRIDEK], 8 * si...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_DGEMM_DATA_PARAMS`

```
    const size_t K,
    const MLAS_DGEMM_DATA_PARAMS* Data,
    const ptrdiff_t ThreadId
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_DGEMM_STRIDEK`

```
{
    double PanelA[MLAS_DGEMM_TRANSA_ROWS * MLAS_DGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(double PanelB[MLAS_DGEMM_STRIDEN * MLAS_DGEMM_STRIDEK], 8 * ...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_DGEMM_STRIDEN`

```
    double PanelA[MLAS_DGEMM_TRANSA_ROWS * MLAS_DGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(double PanelB[MLAS_DGEMM_STRIDEN * MLAS_DGEMM_STRIDEK], 8 * si...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_DGEMM_STRIDEN_THREAD_ALIGN`

```

    const size_t BlockedN = (N + MLAS_DGEMM_STRIDEN_THREAD_ALIGN - 1) /
        MLAS_DGEMM_STRIDEN_THREAD_ALIGN;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_DGEMM_THREAD_COMPLEXITY`

```

    if (Complexity < double(MLAS_DGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_DGEMM_TRANSA_ROWS`

```

#define MLAS_DGEMM_TRANSA_ROWS              12

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_FLOAT64X2`

```
{
    MLAS_FLOAT64X2 BetaBroadcast = MlasBroadcastFloat64x2(beta);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
double*
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_NEON64_INTRINSICS`

```

#if defined(MLAS_NEON64_INTRINSICS)
            vst4q_f64(D, vld4q_f64(b));
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
        if (n > 0) {
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_sd(c, _mm_mul_sd(_mm_load_sd(c), BetaBroadcast));
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```

#if defined (MLAS_TARGET_AMD64)  || defined (MLAS_TARGET_POWER)

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
        RowsHandled = GetMlasPlatform().GemmDoubleK...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_TARGET_LARCH64`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
        RowsHandled = GetMlasPlatform().GemmDoubleK...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_TARGET_POWER`

```

#if defined (MLAS_TARGET_AMD64)  || defined (MLAS_TARGET_POWER)

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    size_t BatchSize,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MaximumThreadCount`

```

    if (Complexity < double(MLAS_DGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasBroadcastFloat64x2`

```
{
    MLAS_FLOAT64X2 BetaBroadcast = MlasBroadcastFloat64x2(beta);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmCopyPackB`

```
void
MlasDgemmCopyPackB(
    double* D,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmKernelAdd`

```
        } else {
            RowsHandled = MlasDgemmKernelAdd(A, B, C, CountK, CountM, CountN, lda, ldc, alpha);
        }
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmKernelLoop`

```
double*
MlasDgemmKernelLoop(
    const double* A,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmKernelZero`

```
        if (ZeroMode) {
            RowsHandled = MlasDgemmKernelZero(A, B, C, CountK, CountM, CountN, lda, ldc, alpha);
        } else {
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmMultiplyBeta`

```
void
MlasDgemmMultiplyBeta(
    double* C,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmOperation`

```
void
MlasDgemmOperation(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmThreaded`

```
void
MlasDgemmThreaded(
    const ptrdiff_t ThreadCountM,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmTransposeA`

```
void
MlasDgemmTransposeA(
    double* D,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasDgemmTransposePackB`

```
void
MlasDgemmTransposePackB(
    double* D,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasGemmBatch`

```
MLASCALL
MlasGemmBatch(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasLoadFloat64x2`

```
        while (n >= 2) {
            MlasStoreFloat64x2(c, MlasMultiplyFloat64x2(MlasLoadFloat64x2(c), BetaBroadcast));
            c += 2;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasMultiplyFloat64x2`

```
        while (n >= 2) {
            MlasStoreFloat64x2(c, MlasMultiplyFloat64x2(MlasLoadFloat64x2(c), BetaBroadcast));
            c += 2;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasPartitionWork`

```

    MlasPartitionWork(ThreadIdM, ThreadCountM, M, &RangeStartM, &RangeCountM);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasStoreAlignedFloat64x2`

```

            MlasStoreAlignedFloat64x2(&D[0], t0);
            MlasStoreAlignedFloat64x2(&D[2], t1);
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasStoreFloat64x2`

```
        while (n >= 2) {
            MlasStoreFloat64x2(c, MlasMultiplyFloat64x2(MlasLoadFloat64x2(c), BetaBroadcast));
            c += 2;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasTrySimpleParallel`

```
    const ptrdiff_t TotalThreads = ThreadsPerGemm * static_cast<ptrdiff_t>(BatchSize);
    MlasTrySimpleParallel(ThreadPool, TotalThreads, [=](ptrdiff...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `MlasZeroFloat64x2`

```

        MLAS_FLOAT64X2 ZeroFloat64x2 = MlasZeroFloat64x2();

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Multiply`

```
void
MlasDgemmMultiplyBeta(
    double* C,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `matrices`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `matrix`

```

    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `maximum`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `min`

```

        CountN = std::min(N - n, StrideN);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `module`

```

    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `multiple`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `multiplier`

```

    beta - Supplies the scalar beta multiplier (see DGEMM definition).

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `multiplies`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `multiply`

```

    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](dgemm_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `needed`

```
        //
        // Multiply the output matrix by beta as needed.
        //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `needs`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `next`

```

    Returns the next address of matrix C.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `number`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)


## O

### `okay`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `operation`

```
    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `operations`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `output`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `overflow`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](dgemm_cpp_docs.md)


## P

### `PanelA`

```
{
    double PanelA[MLAS_DGEMM_TRANSA_ROWS * MLAS_DGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(double PanelB[MLAS_DGEMM_STRIDEN * MLAS_DGEMM_STRIDEK], 8 * ...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `PanelB`

```
    double PanelA[MLAS_DGEMM_TRANSA_ROWS * MLAS_DGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(double PanelB[MLAS_DGEMM_STRIDEN * MLAS_DGEMM_STRIDEK], 8 * si...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Partition`

```
    //
    // Partition the operation along the M dimension.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `packed`

```
    This routine copies elements from the source matrix to the destination
    packed buffer.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `padded`

```
    contiguous for better locality inside the DGEMM kernels. Any remaining
    columns less than 8 elements wide are zero-padded.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `panel`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `partition`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `partitioned`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `path`

```
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `per`

```
    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `physically`

```

    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remai...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `pointer`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `pop`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(pop)
#endif
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `pragma`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `precision`

```

    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `processed`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `processes`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ptrdiff_t`

```
MlasDgemmThreaded(
    const ptrdiff_t ThreadCountM,
    const ptrdiff_t ThreadCountN,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `push`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](dgemm_cpp_docs.md)


## R

### `RangeCountM`

```
    size_t RangeStartM;
    size_t RangeCountM;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `RangeCountN`

```
    size_t RangeStartN;
    size_t RangeCountN;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `RangeStartM`

```

    size_t RangeStartM;
    size_t RangeCountM;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `RangeStartN`

```

    size_t RangeStartN;
    size_t RangeCountN;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Returns`

```

    Returns the next address of matrix C.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `RowsHandled`

```

        size_t RowsHandled;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `RowsRemaining`

```
                const double* a = A + k * lda;
                size_t RowsRemaining = M;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `RowsTransposed`

```

                    size_t RowsTransposed = std::min(RowsRemaining, size_t(MLAS_DGEMM_TRANSA_ROWS));

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `reduced`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `remaining`

```
    // Transpose elements from matrix A into the destination buffer for the
    // remaining columns.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `requests`

```
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `return`

```

    return C;
}
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `routine`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `row`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `rows`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `run`

```
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](dgemm_cpp_docs.md)


## S

### `Segment`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Small`

```
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Special`

```
    //
    // Special case the handling of the remaining columns less than 16 elements
    // wide.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `StrideK`

```
    size_t StrideN = MLAS_DGEMM_STRIDEN;
    size_t StrideK = MLAS_DGEMM_STRIDEK;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `StrideN`

```

    size_t StrideN = MLAS_DGEMM_STRIDEN;
    size_t StrideK = MLAS_DGEMM_STRIDEK;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Supplies`

```

    C - Supplies the address of matrix C.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `scalar`

```
    This routine multiplies all elements of the output matrix by the beta
    scalar value.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `see`

```

    beta - Supplies the scalar beta multiplier (see DGEMM definition).

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `segment`

```

    This routine is invoked from a worker thread to execute a segment of a
    DGEMM operation.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `segmented`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `should`

```
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `single`

```

    This routine implements the single precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `size_t`

```
    double* C,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `sizeof`

```
    double PanelA[MLAS_DGEMM_TRANSA_ROWS * MLAS_DGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(double PanelB[MLAS_DGEMM_STRIDEN * MLAS_DGEMM_STRIDEK], 8 * si...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `skinny`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `slice`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `slices`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `small`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `source`

```

    This routine transposes elements from the source matrix to the destination
    buffer.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `special`

```
    //
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `static_cast`

```

    const ptrdiff_t TotalThreads = ThreadsPerGemm * static_cast<ptrdiff_t>(BatchSize);
    MlasTrySimpleParallel(ThreadPool, TotalThreads, [=](ptrdif...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `std`

```

        CountN = std::min(N - n, StrideN);

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `step`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `steps`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `stride`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `strides`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)


## T

### `TargetThreadCount`

```

    ptrdiff_t TargetThreadCount;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `This`

```

    This module implements the double precision matrix/matrix multiply
    operation (DGEMM).
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadCountM`

```
MlasDgemmThreaded(
    const ptrdiff_t ThreadCountM,
    const ptrdiff_t ThreadCountN,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadCountN`

```
    const ptrdiff_t ThreadCountM,
    const ptrdiff_t ThreadCountN,
    const CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadId`

```
    const MLAS_DGEMM_DATA_PARAMS* Data,
    const ptrdiff_t ThreadId
    )
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadIdM`

```

    const ptrdiff_t ThreadIdM = ThreadId / ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % ThreadCountN;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadIdN`

```
    const ptrdiff_t ThreadIdM = ThreadId / ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % ThreadCountN;

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadIdx`

```
        const ptrdiff_t GemmIdx = tid / ThreadsPerGemm;
        const ptrdiff_t ThreadIdx = tid % ThreadsPerGemm;
        MlasDgemmThreaded(ThreadCoun...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadPool`

```
    size_t BatchSize,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ThreadsPerGemm`

```

    ptrdiff_t ThreadsPerGemm = (TargetThreadCount + BatchSize - 1) / BatchSize;
    ptrdiff_t ThreadCountM;
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `TotalThreads`

```

    const ptrdiff_t TotalThreads = ThreadsPerGemm * static_cast<ptrdiff_t>(BatchSize);
    MlasTrySimpleParallel(ThreadPool, TotalThreads, [=](ptrdif...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `TransA`

```
MlasDgemmOperation(
    CBLAS_TRANSPOSE TransA,
    CBLAS_TRANSPOSE TransB,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `TransB`

```
    CBLAS_TRANSPOSE TransA,
    CBLAS_TRANSPOSE TransB,
    size_t M,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `Transpose`

```
void
MlasDgemmTransposeA(
    double* D,
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `target`

```
    //
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `than`

```
    contiguous for better locality inside the DGEMM kernels. Any remaining
    columns less than 8 elements wide are zero-padded.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `thread`

```

    This routine is invoked from a worker thread to execute a segment of a
    DGEMM operation.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `threaded`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `threads`

```
    //
    // Compute the number of target threads given the complexity of the DGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `through`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `tid`

```
    const ptrdiff_t TotalThreads = ThreadsPerGemm * static_cast<ptrdiff_t>(BatchSize);
    MlasTrySimpleParallel(ThreadPool, TotalThreads, [=](ptrdiff...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `time`

```
    // Transpose elements from matrix A into the destination buffer 4 columns
    // at a time.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `transpose`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `transposes`

```

    This routine transposes elements from the source matrix to the destination
    buffer.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `transposing`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](dgemm_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `unrolled`

```

    Columns of 8 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the DGEMM kernels. Any remai...
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `until`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `used`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `utilization`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](dgemm_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `value`

```
    This routine multiplies all elements of the output matrix by the beta
    scalar value.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `vld4q_f64`

```
#if defined(MLAS_NEON64_INTRINSICS)
            vst4q_f64(D, vld4q_f64(b));
#else
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `void`

```

void
MlasDgemmMultiplyBeta(
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `vst4q_f64`

```
#if defined(MLAS_NEON64_INTRINSICS)
            vst4q_f64(D, vld4q_f64(b));
#else
```

[↑ Back to docs](dgemm_cpp_docs.md)


## W

### `warning`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `which`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `while`

```

    while (CountM-- > 0) {

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `wide`

```
    contiguous for better locality inside the DGEMM kernels. Any remaining
    columns less than 8 elements wide are zero-padded.

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `worker`

```

    This routine is invoked from a worker thread to execute a segment of a
    DGEMM operation.
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `works`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](dgemm_cpp_docs.md)


## Z

### `ZeroFloat64x2`

```

        MLAS_FLOAT64X2 ZeroFloat64x2 = MlasZeroFloat64x2();

```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ZeroFloat64x2x4`

```
#if defined(MLAS_NEON64_INTRINSICS)
        float64x2x4_t ZeroFloat64x2x4 = { ZeroFloat64x2, ZeroFloat64x2, ZeroFloat64x2, ZeroFloat64x2 };
#endif
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `ZeroMode`

```
    double alpha,
    bool ZeroMode
    )
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `zero`

```
    contiguous for better locality inside the DGEMM kernels. Any remaining
    columns less than 8 elements wide are zero-padded.

```

[↑ Back to docs](dgemm_cpp_docs.md)


## _

### `_mm_load_sd`

```
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_sd(c, _mm_mul_sd(_mm_load_sd(c), BetaBroadcast));
#else
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `_mm_mul_sd`

```
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_sd(c, _mm_mul_sd(_mm_load_sd(c), BetaBroadcast));
#else
```

[↑ Back to docs](dgemm_cpp_docs.md)

### `_mm_store_sd`

```
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_sd(c, _mm_mul_sd(_mm_load_sd(c), BetaBroadcast));
#else
```

[↑ Back to docs](dgemm_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
