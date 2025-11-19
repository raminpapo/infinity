# Keywords Index: sgemm.cpp

**Source:** `third_party/mlas/lib/sgemm.cpp`
**Total Keywords:** 389

---


## A

### `AVX`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `AVX512F`

```
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `AlignedBytesRequired`

```
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const size_t AlignedBytesRequired = (BytesRequired + BufferAlignment - 1) &
...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `AlignedN`

```
    const void* PackedB,
    size_t AlignedN,
    float beta,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Any`

```
    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any remai...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Apply`

```
    //
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Avoid`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `above`

```
    // Transpose(A*B) = Transpose(B) * Transpose(A), we can apply the same 'small-M'
    // optimization as above, with A and B flipped.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `across`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `address`

```

    C - Supplies the address of matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `aligned`

```

    AlignedN - Supplies the total number of aligned columns for packed matrix B.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `all`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `along`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `alpha`

```
    size_t ldc,
    float alpha,
    bool ZeroMode
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `and`

```
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `apply`

```
    // Because transposition of such vectors doesn't change their layout, and
    // Transpose(A*B) = Transpose(B) * Transpose(A), we can apply the sa...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `are`

```

    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any rema...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `arithmetic`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `auto`

```
{
    auto TransposePackByVector = [&](float *D, const float* B) {

```

[↑ Back to docs](sgemm_cpp_docs.md)


## B

### `BIsPacked`

```

    if (DataParams->BIsPacked) {

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `BatchSize`

```
    const MLAS_SGEMM_DATA_PARAMS* Data,
    size_t BatchSize,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Because`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `BetaBroadcast`

```
{
    MLAS_FLOAT32X4 BetaBroadcast = MlasBroadcastFloat32x4(beta);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `BlockedN`

```

    const size_t BlockedN = (N + MLAS_SGEMM_STRIDEN_THREAD_ALIGN - 1) /
        MLAS_SGEMM_STRIDEN_THREAD_ALIGN;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `BufferAlignment`

```
    const size_t BytesRequired = AlignedN * K * sizeof(float);
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const size_t ...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `BytesRequired`

```

    const size_t BytesRequired = AlignedN * K * sizeof(float);
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `based`

```
    This routine packs the contents of matrix B to the destination buffer. The
    destination buffer should be sized based on MlasGemmPackBSize(). Fo...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `been`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `best`

```
    This routine packs the contents of matrix B to the destination buffer. The
    destination buffer should be sized based on MlasGemmPackBSize(). Fo...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `beta`

```
    size_t ldc,
    float beta
    )
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `better`

```
    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any remai...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `bool`

```
    float alpha,
    bool ZeroMode
    )
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `both`

```
    //
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `buffer`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `bytes`

```

    This routine computes the length in bytes for the packed matrix B buffer.

```

[↑ Back to docs](sgemm_cpp_docs.md)


## C

### `CBLAS_TRANSPOSE`

```
MlasSgemmOperation(
    CBLAS_TRANSPOSE TransA,
    CBLAS_TRANSPOSE TransB,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `CblasNoTrans`

```

    if (M == 1 && TransA == CblasNoTrans && alpha == 1.0f && (beta == 0.0f || beta == 1.0f)) {

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Chance`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Columns`

```

    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any rema...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Complexity`

```

    const double Complexity = double(M) * double(N) * double(K);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Compute`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `CountK`

```
    float* C,
    size_t CountK,
    size_t CountM,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `CountM`

```
    float* C,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t ldc,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `CountX`

```
    size_t CountY,
    size_t CountX
    )
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `CountY`

```
    size_t lda,
    size_t CountY,
    size_t CountX
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Currently`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `calling`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `can`

```
    // Because transposition of such vectors doesn't change their layout, and
    // Transpose(A*B) = Transpose(B) * Transpose(A), we can apply the sa...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `case`

```
    //
    // Special case the handling of the remaining columns less than 16 elements
    // wide.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `change`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `changing`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `column`

```

    CountN - Supplies the number of columns from matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `columns`

```

    CountN - Supplies the number of columns from matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `computes`

```

    This routine computes the length in bytes for the packed matrix B buffer.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `const`

```
    float* D,
    const float* A,
    size_t lda,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `contents`

```

    This routine packs the contents of matrix B to the destination buffer. The
    destination buffer should be sized based on MlasGemmPackBSize(). F...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `contiguous`

```
    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any remai...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `copies`

```

    This routine copies elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `copy`

```

    CountX - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `copy_n`

```

            std::copy_n(b, 4, D);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `could`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `cpp`

```

    sgemm.cpp

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `current`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](sgemm_cpp_docs.md)


## D

### `Data`

```

    const MLAS_SGEMM_DATA_PARAMS* DataParams,
    ptrdiff_t ThreadId
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `DataParams`

```

    const MLAS_SGEMM_DATA_PARAMS* DataParams,
    ptrdiff_t ThreadId
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Define`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Dispatch`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `data`

```
    //
    // Copy data from matrix B into the destination buffer 16 columns at a
    // time.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `define`

```

#define MLAS_SGEMM_TRANSA_ROWS              12

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `defined`

```
        while (n > 0) {
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_ss(c, _mm_mul_ss(_mm_load_ss(c), BetaBroadcast));
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `definition`

```

    beta - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `destination`

```

    This routine transposes elements from the source matrix to the destination
    buffer.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `dimension`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `disable`

```
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
#endif
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `doesn`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `double`

```

    const double Complexity = double(M) * double(N) * double(K);

```

[↑ Back to docs](sgemm_cpp_docs.md)


## E

### `Expand`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `each`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `elements`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `elif`

```

#elif defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_WASM)

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `else`

```
            _mm_store_ss(c, _mm_mul_ss(_mm_load_ss(c), BetaBroadcast));
#else
            *c = *c * beta;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `endif`

```
            *c = *c * beta;
#endif
            c += 1;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `equals`

```
    //
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `execute`

```
//
// Define the parameters to execute segments of a SGEMM operation on worker
// threads.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `exit`

```
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `expand`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](sgemm_cpp_docs.md)


## F

### `FMA3`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `For`

```
    This routine packs the contents of matrix B to the destination buffer. The
    destination buffer should be sized based on MlasGemmPackBSize(). Fo...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `fill_n`

```

            std::fill_n(D, 4, 0.0f);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `first`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `flipped`

```
    // Transpose(A*B) = Transpose(B) * Transpose(A), we can apply the same 'small-M'
    // optimization as above, with A and B flipped.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `float`

```
MlasSgemmMultiplyBeta(
    float* C,
    size_t CountM,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `float32x4x2_t`

```
#if defined(MLAS_NEON_INTRINSICS)
        float32x4x2_t z0 = vzipq_f32(t0, t2);
        float32x4x2_t z1 = vzipq_f32(t1, t3);
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `float32x4x4_t`

```
#if defined(MLAS_NEON_INTRINSICS)
        float32x4x4_t ZeroFloat32x4x4 = { ZeroFloat32x4, ZeroFloat32x4, ZeroFloat32x4, ZeroFloat32x4 };
#endif
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `for`

```
    //
    // Transpose elements from matrix A into the destination buffer for the
    // remaining columns.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `from`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)


## G

### `GemmFloatKernel`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
        RowsHandled = GetMlasPlatform().GemmFloatKer...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `GemmIdx`

```
    {
        ptrdiff_t GemmIdx = tid / ThreadsPerGemm;
        ptrdiff_t ThreadIdx = tid % ThreadsPerGemm;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `GetMlasPlatform`

```
        MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE* SgemmTransposePackB16x4Routine =
            GetMlasPlatform().TransposePackB16x4Routine;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sgemm_cpp_docs.md)


## H

### `Handle`

```

        size_t RowsHandled;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `handling`

```
    //
    // Special case the handling of the remaining columns less than 16 elements
    // wide.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `have`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `hold`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)


## I

### `implements`

```

    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `index`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `inline`

```
template<unsigned N>
inline
void
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `input`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `inside`

```
    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any remai...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `into`

```
    //
    // Transpose elements from matrix A into the destination buffer 4 columns
    // at a time.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `invoked`

```

    This routine is invoked from a worker thread to execute a segment of a
    SGEMM operation.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `involving`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](sgemm_cpp_docs.md)


## K

### `KernelM1Routine`

```

        MLAS_SGEMM_KERNEL_M1_ROUTINE* SgemmKernelM1Routine;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `KernelM1TransposeBRoutine`

```
        } else {
            SgemmKernelM1Routine = GetMlasPlatform().KernelM1TransposeBRoutine;
        }
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `kernel`

```
    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any remai...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `kernels`

```
    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any remai...
```

[↑ Back to docs](sgemm_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `layout`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `lda`

```
    const float* A,
    size_t lda,
    size_t CountY,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ldb`

```
    const float* B,
    size_t ldb,
    size_t CountX,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    float beta
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ldd`

```
{
    size_t ldd = CountX;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `length`

```

    This routine computes the length in bytes for the packed matrix B buffer.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `less`

```
    contiguous for better locality inside the SGEMM kernels. Any remaining
    columns less than 16 elements wide are zero-padded.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `local`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `locality`

```
    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any remai...
```

[↑ Back to docs](sgemm_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasGemmBatch(
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_DECLSPEC_ALIGN`

```
    float PanelA[MLAS_SGEMM_TRANSA_ROWS * MLAS_SGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(float PanelB[MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK], 16 * siz...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
{
    MLAS_FLOAT32X4 BetaBroadcast = MlasBroadcastFloat32x4(beta);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
float*
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```

#if defined(MLAS_NEON_INTRINSICS)
            vst4q_f32(D, vld4q_f32(b));
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_DATA_PARAMS`

```

    const MLAS_SGEMM_DATA_PARAMS* DataParams,
    ptrdiff_t ThreadId
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_KERNEL_M1_ROUTINE`

```

        MLAS_SGEMM_KERNEL_M1_ROUTINE* SgemmKernelM1Routine;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_PACKED_STRIDEK`

```
{
    float PanelA[MLAS_SGEMM_TRANSA_ROWS * MLAS_SGEMM_PACKED_STRIDEK];

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_PACKED_STRIDEN`

```

        CountN = std::min(RangeCountN - n, size_t(MLAS_SGEMM_PACKED_STRIDEN));

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_STRIDEK`

```
{
    float PanelA[MLAS_SGEMM_TRANSA_ROWS * MLAS_SGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(float PanelB[MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK], 16 * s...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_STRIDEN`

```
    float PanelA[MLAS_SGEMM_TRANSA_ROWS * MLAS_SGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(float PanelB[MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK], 16 * siz...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_STRIDEN_THREAD_ALIGN`

```

    const size_t BlockedN = (N + MLAS_SGEMM_STRIDEN_THREAD_ALIGN - 1) /
        MLAS_SGEMM_STRIDEN_THREAD_ALIGN;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_THREAD_COMPLEXITY`

```

    if (Complexity < double(MLAS_SGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_TRANSA_ROWS`

```

#define MLAS_SGEMM_TRANSA_ROWS              12

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE`

```

        MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE* SgemmTransposePackB16x4Routine =
            GetMlasPlatform().TransposePackB16x4Routine;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
        while (n > 0) {
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_ss(c, _mm_mul_ss(_mm_load_ss(c), BetaBroadcast));
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```

#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
        RowsHandled = GetMlasPlatform().GemmFloatKe...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```

#elif defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_WASM)

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_TARGET_LARCH64`

```

#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_TARGET_POWER`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
        RowsHandled = GetMlasPlatform().GemmFloatKe...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_TARGET_WASM`

```

#if !defined(MLAS_TARGET_WASM_SCALAR)

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_TARGET_WASM_SCALAR`

```

#if !defined(MLAS_TARGET_WASM_SCALAR)

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    size_t BatchSize,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MaximumThreadCount`

```

    if (Complexity < double(MLAS_SGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```
{
    MLAS_FLOAT32X4 BetaBroadcast = MlasBroadcastFloat32x4(beta);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasGemmBatch`

```
MLASCALL
MlasGemmBatch(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasGemmPackB`

```
MLASCALL
MlasGemmPackBSize(
    size_t N,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasGemmPackBSize`

```
MLASCALL
MlasGemmPackBSize(
    size_t N,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasGemvFloatKernel`

```
        if (TransB == CblasNoTrans) {
            MlasGemvFloatKernel(A, B, C, K, N, ldb, (beta == 0.0f));
            return;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasGetPreferredBufferAlignment`

```
    const size_t BytesRequired = AlignedN * K * sizeof(float);
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const size_t ...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasInterleaveHighFloat32x4`

```
        MLAS_FLOAT32X4 z0 = MlasInterleaveLowFloat32x4(t0, t2);
        MLAS_FLOAT32X4 z1 = MlasInterleaveHighFloat32x4(t0, t2);
        MLAS_FLOAT32X...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasInterleaveLowFloat32x4`

```
#else
        MLAS_FLOAT32X4 z0 = MlasInterleaveLowFloat32x4(t0, t2);
        MLAS_FLOAT32X4 z1 = MlasInterleaveHighFloat32x4(t0, t2);
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasLoadFloat32x4`

```
        while (n >= 4) {
            MlasStoreFloat32x4(c, MlasMultiplyFloat32x4(MlasLoadFloat32x4(c), BetaBroadcast));
            c += 4;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```
        while (n >= 4) {
            MlasStoreFloat32x4(c, MlasMultiplyFloat32x4(MlasLoadFloat32x4(c), BetaBroadcast));
            c += 4;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasPartitionWork`

```

    MlasPartitionWork(ThreadIdM, ThreadCountM, M, &RangeStartM, &RangeCountM);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmCopyPackB`

```
void
MlasSgemmCopyPackB(
    float* D,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmKernelAdd`

```
        } else {
            RowsHandled = MlasSgemmKernelAdd(A, B, C, CountK, CountM, CountN, lda, ldc, alpha);
        }
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmKernelLoop`

```
float*
MlasSgemmKernelLoop(
    const float* A,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmKernelZero`

```
        if (ZeroMode) {
            RowsHandled = MlasSgemmKernelZero(A, B, C, CountK, CountM, CountN, lda, ldc, alpha);
        } else {
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmMultiplyBeta`

```
void
MlasSgemmMultiplyBeta(
    float* C,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmOperation`

```
void
MlasSgemmOperation(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmPackedOperation`

```
void
MlasSgemmPackedOperation(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmThreaded`

```
void
MlasSgemmThreaded(
    const ptrdiff_t ThreadCountM,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmTransposeA`

```
void
MlasSgemmTransposeA(
    float* D,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmTransposePackB`

```
void
MlasSgemmTransposePackBNx4(
    float* D,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasSgemmTransposePackBNx4`

```
void
MlasSgemmTransposePackBNx4(
    float* D,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasStoreAlignedFloat32x4`

```

            MlasStoreAlignedFloat32x4(&D[0], t0);
            MlasStoreAlignedFloat32x4(&D[4], t1);
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasStoreFloat32x4`

```
        while (n >= 4) {
            MlasStoreFloat32x4(c, MlasMultiplyFloat32x4(MlasLoadFloat32x4(c), BetaBroadcast));
            c += 4;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasStoreLaneFloat32x4`

```
#else
                MlasStoreLaneFloat32x4<0>(&d[0], t0);
                MlasStoreLaneFloat32x4<0>(&d[1], t1);
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(ThreadPool,
        ThreadsPerGemm * static_cast<ptrdiff_t>(BatchSize),
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `MlasZeroFloat32x4`

```

        MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Multiply`

```
void
MlasSgemmMultiplyBeta(
    float* C,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `matrices`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `matrix`

```

    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `maximum`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `memory`

```
    // referenced multiple times, so using a local packed buffer is a wasted
    // memory copy.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `min`

```

        CountN = std::min(N - n, StrideN);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `module`

```

    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `multiple`

```
    // Handle the special case of a small M. The data from matrix B is not
    // referenced multiple times, so using a local packed buffer is a waste...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `multiplication`

```

    M, N, K - Supplies the shape of the multiplication

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `multiplier`

```

    beta - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `multiplies`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `multiply`

```

    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](sgemm_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `needed`

```
        //
        // Multiply the output matrix by beta as needed.
        //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `needs`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `next`

```

    Returns the next address of matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `not`

```
    //
    // Handle the special case of a small M. The data from matrix B is not
    // referenced multiple times, so using a local packed buffer is ...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `nullptr`

```

        if (SgemmKernelM1Routine != nullptr) {
            SgemmKernelM1Routine(A, B, C, K, N, ldb, beta);
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `number`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)


## O

### `okay`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `operation`

```
    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `operations`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `optimization`

```
    // Transpose(A*B) = Transpose(B) * Transpose(A), we can apply the same 'small-M'
    // optimization as above, with A and B flipped.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `output`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `overflow`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](sgemm_cpp_docs.md)


## P

### `PackedB`

```
    size_t lda,
    const void* PackedB,
    size_t AlignedN,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `PanelA`

```
{
    float PanelA[MLAS_SGEMM_TRANSA_ROWS * MLAS_SGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(float PanelB[MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK], 16 * s...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `PanelB`

```
    float PanelA[MLAS_SGEMM_TRANSA_ROWS * MLAS_SGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(float PanelB[MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK], 16 * siz...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Partition`

```
    //
    // Partition the operation along the M dimension.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `packed`

```
    This routine copies elements from the source matrix to the destination
    packed buffer.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `packs`

```

    This routine packs the contents of matrix B to the destination buffer. The
    destination buffer should be sized based on MlasGemmPackBSize(). F...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `padded`

```
    contiguous for better locality inside the SGEMM kernels. Any remaining
    columns less than 16 elements wide are zero-padded.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `panel`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `parameters`

```
//
// Define the parameters to execute segments of a SGEMM operation on worker
// threads.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `partition`

```

    ThreadCountM - Supplies the total thread partition on the M dimension.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `partitioned`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `path`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `per`

```
    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `performance`

```
    destination buffer should be sized based on MlasGemmPackBSize(). For best
    performance, the destination buffer should be aligned to the value r...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `physically`

```

    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any rema...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `pop`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(pop)
#endif
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `position`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `pragma`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `precision`

```

    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `processed`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `processes`

```
//
// N.B. AVX processes a maximum of 4 rows, FMA3 processes a maximum of 6
// rows, and AVX512F processes a maximum of 12 rows.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ptrdiff_t`

```
MlasSgemmThreaded(
    const ptrdiff_t ThreadCountM,
    const ptrdiff_t ThreadCountN,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `push`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](sgemm_cpp_docs.md)


## R

### `RangeCountM`

```
    size_t RangeStartM;
    size_t RangeCountM;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `RangeCountN`

```
    size_t RangeStartN,
    size_t RangeCountN,
    size_t K,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `RangeStartM`

```

    size_t RangeStartM;
    size_t RangeCountM;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `RangeStartN`

```
    size_t M,
    size_t RangeStartN,
    size_t RangeCountN,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Returns`

```

    Returns the next address of matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `RowsHandled`

```

        size_t RowsHandled;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `RowsRemaining`

```
                const float* a = A + k * lda;
                size_t RowsRemaining = M;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `RowsTransposed`

```

                    size_t RowsTransposed = std::min(RowsRemaining, size_t(MLAS_SGEMM_TRANSA_ROWS));

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `reduced`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `referenced`

```
    // Handle the special case of a small M. The data from matrix B is not
    // referenced multiple times, so using a local packed buffer is a waste...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `remaining`

```
    // Transpose elements from matrix A into the destination buffer for the
    // remaining columns.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `requests`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `required`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `return`

```

    return C;
}
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `returned`

```
    destination buffer should be sized based on MlasGemmPackBSize(). For best
    performance, the destination buffer should be aligned to the value r...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `routine`

```

    This routine multiplies all elements of the output matrix by the beta
    scalar value.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `row`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `rows`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `run`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sgemm_cpp_docs.md)


## S

### `SGEMM`

```
    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Segment`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `SgemmKernelM1Routine`

```

        MLAS_SGEMM_KERNEL_M1_ROUTINE* SgemmKernelM1Routine;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `SgemmTransposePackB16x4Routine`

```

        MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE* SgemmTransposePackB16x4Routine =
            GetMlasPlatform().TransposePackB16x4Routine;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `SliceStartN`

```

        const size_t SliceStartN = RangeStartN + n;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Small`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Special`

```
    //
    // Special case the handling of the remaining columns less than 16 elements
    // wide.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `StrideK`

```
    size_t StrideN = MLAS_SGEMM_STRIDEN;
    size_t StrideK = MLAS_SGEMM_STRIDEK;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `StrideN`

```

    size_t StrideN = MLAS_SGEMM_STRIDEN;
    size_t StrideK = MLAS_SGEMM_STRIDEK;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Supplies`

```

    C - Supplies the address of matrix C.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `same`

```
    // Because transposition of such vectors doesn't change their layout, and
    // Transpose(A*B) = Transpose(B) * Transpose(A), we can apply the sa...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `scalar`

```
    This routine multiplies all elements of the output matrix by the beta
    scalar value.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `see`

```

    beta - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `segment`

```
//
// Define the parameters to execute segments of a SGEMM operation on worker
// threads.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `segmented`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `segments`

```
//
// Define the parameters to execute segments of a SGEMM operation on worker
// threads.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `sgemm`

```

    sgemm.cpp

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `shape`

```

    M, N, K - Supplies the shape of the multiplication

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `should`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `single`

```

    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `size`

```
    float* C,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `size_t`

```
    float* C,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `sized`

```
    This routine packs the contents of matrix B to the destination buffer. The
    destination buffer should be sized based on MlasGemmPackBSize(). Fo...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `sizeof`

```
    float PanelA[MLAS_SGEMM_TRANSA_ROWS * MLAS_SGEMM_STRIDEK];
    MLAS_DECLSPEC_ALIGN(float PanelB[MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK], 16 * siz...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `skinny`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `slice`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `slices`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `small`

```
    //
    // Handle the special case of a small M. The data from matrix B is not
    // referenced multiple times, so using a local packed buffer is ...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `source`

```

    This routine transposes elements from the source matrix to the destination
    buffer.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `special`

```
    //
    // Handle the special case of K equals zero. Apply the beta multiplier to
    // the output matrix and exit.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `starting`

```

    RangeStartN - Supplies the starting column from packed matrix B.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `static_cast`

```
    MlasTrySimpleParallel(ThreadPool,
        ThreadsPerGemm * static_cast<ptrdiff_t>(BatchSize),
        [=](ptrdiff_t tid)
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `std`

```

            std::copy_n(b, 4, D);

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `step`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `steps`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `stride`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `strides`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `such`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)


## T

### `TargetThreadCount`

```

    ptrdiff_t TargetThreadCount;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `This`

```

    This module implements the single precision matrix/matrix multiply
    operation (SGEMM).
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadCountM`

```
MlasSgemmThreaded(
    const ptrdiff_t ThreadCountM,
    const ptrdiff_t ThreadCountN,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadCountN`

```
    const ptrdiff_t ThreadCountM,
    const ptrdiff_t ThreadCountN,
    const CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadId`

```
    const MLAS_SGEMM_DATA_PARAMS* DataParams,
    ptrdiff_t ThreadId
    )
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadIdM`

```

    const ptrdiff_t ThreadIdM = ThreadId / ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % ThreadCountN;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadIdN`

```
    const ptrdiff_t ThreadIdM = ThreadId / ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % ThreadCountN;

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadIdx`

```
        ptrdiff_t GemmIdx = tid / ThreadsPerGemm;
        ptrdiff_t ThreadIdx = tid % ThreadsPerGemm;
        MlasSgemmThreaded(ThreadCountM, ThreadCo...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadPool`

```
    size_t BatchSize,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ThreadsPerGemm`

```

    ptrdiff_t ThreadsPerGemm = (TargetThreadCount + BatchSize - 1) / BatchSize;
    ptrdiff_t ThreadCountM;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `TransA`

```
MlasSgemmOperation(
    CBLAS_TRANSPOSE TransA,
    CBLAS_TRANSPOSE TransB,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `TransB`

```
    CBLAS_TRANSPOSE TransA,
    CBLAS_TRANSPOSE TransB,
    size_t M,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `Transpose`

```
void
MlasSgemmTransposeA(
    float* D,
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `TransposePackB16x4Routine`

```

        MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE* SgemmTransposePackB16x4Routine =
            GetMlasPlatform().TransposePackB16x4Routine;
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `TransposePackByVector`

```
{
    auto TransposePackByVector = [&](float *D, const float* B) {

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `t10`

```
            float t9 = b[ldb * 9];
            float t10 = b[ldb * 10];
            float t11 = b[ldb * 11];
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `t11`

```
            float t10 = b[ldb * 10];
            float t11 = b[ldb * 11];
            float t12 = b[ldb * 12];
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `t12`

```
            float t11 = b[ldb * 11];
            float t12 = b[ldb * 12];
            float t13 = b[ldb * 13];
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `t13`

```
            float t12 = b[ldb * 12];
            float t13 = b[ldb * 13];
            float t14 = b[ldb * 14];
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `t14`

```
            float t13 = b[ldb * 13];
            float t14 = b[ldb * 14];
            float t15 = b[ldb * 15];
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `t15`

```
            float t14 = b[ldb * 14];
            float t15 = b[ldb * 15];

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `target`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `template`

```

template<unsigned N>
inline
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `than`

```
    contiguous for better locality inside the SGEMM kernels. Any remaining
    columns less than 16 elements wide are zero-padded.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `that`

```
    //
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `their`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `thread`

```
// Define the parameters to execute segments of a SGEMM operation on worker
// threads.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `threaded`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `threads`

```
// Define the parameters to execute segments of a SGEMM operation on worker
// threads.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `through`

```

    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `tid`

```
        ThreadsPerGemm * static_cast<ptrdiff_t>(BatchSize),
        [=](ptrdiff_t tid)
    {
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `time`

```
    // Transpose elements from matrix A into the destination buffer 4 columns
    // at a time.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `times`

```
    // Handle the special case of a small M. The data from matrix B is not
    // referenced multiple times, so using a local packed buffer is a waste...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `total`

```

    AlignedN - Supplies the total number of aligned columns for packed matrix B.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `transpose`

```
//
// Define the number of rows from matrix A to transpose to a local buffer.
//
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `transposed`

```

    4 columns of N rows from the source matrix are transposed to N columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `transposes`

```

    This routine transposes elements from the source matrix to the destination
    buffer.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `transposing`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `transposition`

```
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't change...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](sgemm_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `unrolled`

```

    Columns of 16 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SGEMM kernels. Any rema...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `unsigned`

```

template<unsigned N>
inline
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `until`

```
    This routine steps through the rows of the input and output matrices calling
    the kernel until all rows have been processed.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `used`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `utilization`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sgemm_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `val`

```
    This routine multiplies all elements of the output matrix by the beta
    scalar value.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `value`

```
    This routine multiplies all elements of the output matrix by the beta
    scalar value.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `vectors`

```
    //
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `vld4q_f32`

```
#if defined(MLAS_NEON_INTRINSICS)
            vst4q_f32(D, vld4q_f32(b));
#else
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `void`

```

void
MlasSgemmMultiplyBeta(
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `vst4q_f32`

```
#if defined(MLAS_NEON_INTRINSICS)
            vst4q_f32(D, vld4q_f32(b));
#else
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `vzipq_f32`

```
#if defined(MLAS_NEON_INTRINSICS)
        float32x4x2_t z0 = vzipq_f32(t0, t2);
        float32x4x2_t z1 = vzipq_f32(t1, t3);
```

[↑ Back to docs](sgemm_cpp_docs.md)


## W

### `warning`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `wasted`

```
    // Handle the special case of a small M. The data from matrix B is not
    // referenced multiple times, so using a local packed buffer is a waste...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `when`

```
    //
    // Handle the case when both B and C are column-vectors that are contiguous in memory.
    // Because transposition of such vectors doesn't...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `which`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `while`

```

    while (CountM-- > 0) {

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `wide`

```
    contiguous for better locality inside the SGEMM kernels. Any remaining
    columns less than 16 elements wide are zero-padded.

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `with`

```
    // Transpose(A*B) = Transpose(B) * Transpose(A), we can apply the same 'small-M'
    // optimization as above, with A and B flipped.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `worker`

```
//
// Define the parameters to execute segments of a SGEMM operation on worker
// threads.
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `works`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sgemm_cpp_docs.md)


## Z

### `ZeroFloat32x4`

```

        MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ZeroFloat32x4x4`

```
#if defined(MLAS_NEON_INTRINSICS)
        float32x4x4_t ZeroFloat32x4x4 = { ZeroFloat32x4, ZeroFloat32x4, ZeroFloat32x4, ZeroFloat32x4 };
#endif
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `ZeroMode`

```
    float alpha,
    bool ZeroMode
    )
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `zero`

```
    contiguous for better locality inside the SGEMM kernels. Any remaining
    columns less than 16 elements wide are zero-padded.

```

[↑ Back to docs](sgemm_cpp_docs.md)


## _

### `_mm_load_ss`

```
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_ss(c, _mm_mul_ss(_mm_load_ss(c), BetaBroadcast));
#else
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `_mm_mul_ss`

```
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_ss(c, _mm_mul_ss(_mm_load_ss(c), BetaBroadcast));
#else
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `_mm_store_ss`

```
#if defined(MLAS_SSE2_INTRINSICS)
            _mm_store_ss(c, _mm_mul_ss(_mm_load_ss(c), BetaBroadcast));
#else
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `_mm_storeh_pi`

```
                _mm_storel_pi((__m64*)&d[0], v0);
                _mm_storeh_pi((__m64*)&d[16], v0);
                _mm_storel_pi((__m64*)&d[32], v1)...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `_mm_storel_pi`

```
                __m128 v1 = _mm_unpackhi_ps(t0, t1);
                _mm_storel_pi((__m64*)&d[0], v0);
                _mm_storeh_pi((__m64*)&d[16], v...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `_mm_unpackhi_ps`

```
                __m128 v0 = _mm_unpacklo_ps(t0, t1);
                __m128 v1 = _mm_unpackhi_ps(t0, t1);
                _mm_storel_pi((__m64*)&d[0],...
```

[↑ Back to docs](sgemm_cpp_docs.md)

### `_mm_unpacklo_ps`

```
#if defined(MLAS_SSE2_INTRINSICS)
                __m128 v0 = _mm_unpacklo_ps(t0, t1);
                __m128 v1 = _mm_unpackhi_ps(t0, t1);
```

[↑ Back to docs](sgemm_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
