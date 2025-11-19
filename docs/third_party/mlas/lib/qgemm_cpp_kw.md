# Keywords Index: qgemm.cpp

**Source:** `third_party/mlas/lib/qgemm.cpp`
**Total Keywords:** 281

---


## A

### `AIsSigned`

```

    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Accumulate`

```
            //
            // Accumulate this batch of the column sum buffer into the packed
            // buffer accumulators.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `AlignedBytesRequired`

```
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const size_t AlignedBytesRequired = (BytesRequired + BufferAlignment - 1) &
...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `AlignedK`

```
        (N + MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1) & ~(MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1);
    const size_t AlignedK = (K + PackedK - 1) & ~(PackedK ...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `AlignedN`

```

    const size_t AlignedN =
        (N + MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1) & ~(MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `accumulators`

```
            // Accumulate this batch of the column sum buffer into the packed
            // buffer accumulators.
            //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `across`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `address`

```

    B - Supplies the address of matrix B.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `along`

```
    //
    // Partition the operation along the M dimension.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `and`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `arm64`

```

    // Only have arm64 impl for now
    MLAS_UNREFERENCED_PARAMETER(N);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `attempt`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `auto`

```

    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;
```

[↑ Back to docs](qgemm_cpp_docs.md)


## B

### `BIsPacked`

```

    if (Data->BIsPacked) {
        GemmQuantOperation = GemmQuantDispatch->PackedOperation;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BIsSigned`

```

    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BatchN`

```
    const MLAS_GEMM_QUANT_DATA_PARAMS* DataParams,
    const size_t BatchN,
    MLAS_THREADPOOL* ThreadPool)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BatchedN`

```

            constexpr size_t BatchedN = 128;
            MLAS_DECLSPEC_ALIGN(int32_t ColumnSumBuffer[BatchedN], 64);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BigOperation`

```
        MLAS_SYMM_QGEMM_OPERATION* operation =
            uarch ? dispatch->LitOperation : dispatch->BigOperation;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BlockedM`

```

        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BlockedN`

```

    const size_t BlockedN = (N + MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1) /
        MLAS_QGEMM_STRIDEN_THREAD_ALIGN;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BufferAlignment`

```
        (AlignedN * sizeof(int32_t)) + (AlignedN * AlignedK * sizeof(uint8_t));
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `BytesRequired`

```

    const size_t BytesRequired =
        (AlignedN * sizeof(int32_t)) + (AlignedN * AlignedK * sizeof(uint8_t));
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `batch`

```
            //
            // Accumulate this batch of the column sum buffer into the packed
            // buffer accumulators.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `blk_i`

```
        const auto gemm_i = tid / ThreadsPerGemm;
        const auto blk_i = tid % ThreadsPerGemm;
        MlasGemmQuantThreaded(&WorkBlock, &Shape, &...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `bool`

```
MlasQgemmGetKernelOutputCnt(
    bool AIsSigned,
    bool BIsSigned
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `buffer`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `but`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `bytes`

```

    This routine computes the number of bytes required to pack a matrix with
    the supplied shape and type.
```

[↑ Back to docs](qgemm_cpp_docs.md)


## C

### `Call`

```
        // So our caller handles threaded job partition.
        // Call single threaded operation directly
        auto uarch = MLAS_CPUIDINFO::GetCP...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ColumnSumBuffer`

```

    int32_t* PackedColumnSumBuffer = (int32_t*)PackedB;
    std::fill_n(PackedColumnSumBuffer, AlignedN, 0);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Complexity`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Compute`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `CopyPackBRoutine`

```

            GemmQuantDispatch->CopyPackBRoutine(pb, B + n, ldb, CountN, CountK, ColumnSumBuffer, BIsSigned);

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `CountK`

```

    size_t CountK;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `CountN`

```
    ptrdiff_t ThreadCountM;
    ptrdiff_t ThreadCountN;
};
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Currently`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `caller`

```
    if (ThreadPool == nullptr) {
        // So our caller handles threaded job partition.
        // Call single threaded operation directly
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `can`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `column`

```

    N - Supplies the number of columns of matrix B.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `columns`

```

    N - Supplies the number of columns of matrix B.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `computes`

```

    This routine computes the number of bytes required to pack a matrix with
    the supplied shape and type.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `const`

```
MlasGemmQuantThreaded(
    const MLAS_GEMM_QUANT_WORK_BLOCK* WorkBlock,
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `constexpr`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `containing`

```

    ThreadInfo - Supplies the structure containing the thread task partition info.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `cpp`

```

    qgemm.cpp

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `current`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](qgemm_cpp_docs.md)


## D

### `Data`

```
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
    ptrdiff_t ThreadId
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `DataParams`

```
    const MLAS_GEMM_QUANT_SHAPE_PARAMS& Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* DataParams,
    const size_t BatchN,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Define`

```
//
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Dispatch`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `data`

```

    Data  - Supplies the structure containing the GEMM input and output data layout

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `defined`

```

#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `different`

```
#pragma warning(push)
// We can not make this function constexpr across different platforms
#pragma warning(disable : 26497)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `dimension`

```
    //
    // Partition the operation along the M dimension.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `directly`

```
        // So our caller handles threaded job partition.
        // Call single threaded operation directly
        auto uarch = MLAS_CPUIDINFO::GetCP...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `disable`

```
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
#endif
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `dispatch`

```
{
    const auto* dispatch = MlasGemmQuantGetDispatch(AIsSigned, BIsSigned);
    return int32_t(dispatch->StrideM);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `does`

```
    Returns the number of bytes required to pack the matrix, else zero if the
        current implementation does not support packing.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `double`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](qgemm_cpp_docs.md)


## E

### `each`

```
    // Reserve and initialize storage for the column sum buffer to hold the sums
    // of the elements along each of the columns.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `elements`

```
    // Reserve and initialize storage for the column sum buffer to hold the sums
    // of the elements along each of the columns.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `else`

```
        GemmQuantOperation = GemmQuantDispatch->PackedOperation;
    } else {
        GemmQuantOperation = GemmQuantDispatch->Operation;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `endif`

```
#pragma warning(disable : 26451)
#endif

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `execute`

```
//
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
```

[↑ Back to docs](qgemm_cpp_docs.md)


## F

### `false`

```

    BIsSigned - Supplies true if matrix B is signed data, else false if matrix
        B is unsigned data.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `fill_n`

```
    int32_t* PackedColumnSumBuffer = (int32_t*)PackedB;
    std::fill_n(PackedColumnSumBuffer, AlignedN, 0);
    PackedB = PackedColumnSumBuffer + Ali...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `first`

```

    ldb - Supplies the first dimension of matrix B.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `for`

```

    if (Complexity < double(MLAS_QGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `from`

```

    This routine is invoked from a worker thread to execute a segment of a
    QGEMM operation.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `function`

```
#pragma warning(push)
// We can not make this function constexpr across different platforms
#pragma warning(disable : 26497)
```

[↑ Back to docs](qgemm_cpp_docs.md)


## G

### `GEMM`

```
    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `GemmQuantDispatch`

```

    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `GemmQuantOperation`

```
    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `GetCPUIDInfo`

```
        // Call single threaded operation directly
        auto uarch = MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd();
        MLAS_SYMM...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `GetMlasPlatform`

```

    if (Complexity < double(MLAS_QGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `gemm_i`

```
    MlasTrySimpleParallel(ThreadPool, TargetThreadCount, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
        const auto blk...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](qgemm_cpp_docs.md)


## H

### `handles`

```
    if (ThreadPool == nullptr) {
        // So our caller handles threaded job partition.
        // Call single threaded operation directly
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `have`

```

    // Only have arm64 impl for now
    MLAS_UNREFERENCED_PARAMETER(N);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `hold`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)


## I

### `IsCurrentCoreArmv8NarrowLd`

```
        // Call single threaded operation directly
        auto uarch = MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd();
        MLAS_SYMM...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ifndef`

```
{
#ifndef MLAS_TARGET_ARM64

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `impl`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `implementation`

```
    Returns the number of bytes required to pack the matrix, else zero if the
        current implementation does not support packing.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `implements`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `index`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `info`

```

    ThreadInfo - Supplies the structure containing the thread task partition info.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `initialize`

```
    //
    // Reserve and initialize storage for the column sum buffer to hold the sums
    // of the elements along each of the columns.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `input`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `int32_t`

```

int32_t
MlasQgemmGetKernelOutputCnt(
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `int8_t`

```
    const size_t BytesRequired =
        (AlignedN * sizeof(int32_t)) + (AlignedN * AlignedK * sizeof(uint8_t));
    const size_t BufferAlignment = Ml...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `integer`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `into`

```
            //
            // Accumulate this batch of the column sum buffer into the packed
            // buffer accumulators.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `invoked`

```

    This routine is invoked from a worker thread to execute a segment of a
    QGEMM operation.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `involving`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)


## J

### `job`

```
    if (ThreadPool == nullptr) {
        // So our caller handles threaded job partition.
        // Call single threaded operation directly
```

[↑ Back to docs](qgemm_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `LitOperation`

```
        MLAS_SYMM_QGEMM_OPERATION* operation =
            uarch ? dispatch->LitOperation : dispatch->BigOperation;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `layout`

```

    Data  - Supplies the structure containing the GEMM input and output data layout

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    bool AIsSigned,
```

[↑ Back to docs](qgemm_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasGemmBatch(
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_CPUIDINFO`

```
        // Call single threaded operation directly
        auto uarch = MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd();
        MLAS_SYMM...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_DECLSPEC_ALIGN`

```
            constexpr size_t BatchedN = 128;
            MLAS_DECLSPEC_ALIGN(int32_t ColumnSumBuffer[BatchedN], 64);

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_GEMM_QUANT_DATA_PARAMS`

```
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
    ptrdiff_t ThreadId
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_GEMM_QUANT_OPERATION`

```
    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_GEMM_QUANT_SHAPE_PARAMS`

```
    const MLAS_GEMM_QUANT_WORK_BLOCK* WorkBlock,
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_GEMM_QUANT_WORK_BLOCK`

```

struct MLAS_GEMM_QUANT_WORK_BLOCK {
    ptrdiff_t ThreadCountM;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_QGEMM_STRIDEN_THREAD_ALIGN`

```

    const size_t BlockedN = (N + MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1) /
        MLAS_QGEMM_STRIDEN_THREAD_ALIGN;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_QGEMM_THREAD_COMPLEXITY`

```

    if (Complexity < double(MLAS_QGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_SYMM_QGEMM_DATA_PARAMS`

```
    const MLAS_GEMM_QUANT_SHAPE_PARAMS& Shape,
    const MLAS_SYMM_QGEMM_DATA_PARAMS* DataParams,
    const size_t BatchN,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_SYMM_QGEMM_DISPATCH`

```
{
    const MLAS_SYMM_QGEMM_DISPATCH* dispatch = GetMlasPlatform().SymmQgemmDispatch;
    return int32_t(dispatch->StrideM);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_SYMM_QGEMM_OPERATION`

```
        auto uarch = MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd();
        MLAS_SYMM_QGEMM_OPERATION* operation =
            uarch ? d...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```
{
#ifndef MLAS_TARGET_ARM64

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    const size_t BatchN,
    MLAS_THREADPOOL* ThreadPool)
{
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
    // Only have arm64 impl for now
    MLAS_UNREFERENCED_PARAMETER(N);
    MLAS_UNREFERENCED_PARAMETER(K);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MaximumThreadCount`

```

    if (Complexity < double(MLAS_QGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasBitsOfFp32`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasDivRoundup`

```

        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasGemmBatch`

```
MLASCALL
MlasGemmBatch(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS& Shape,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasGemmPackB`

```
MLASCALL
MlasGemmPackBSize(
    size_t N,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasGemmPackBSize`

```
MLASCALL
MlasGemmPackBSize(
    size_t N,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasGemmQuantGetDispatch`

```

    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasGemmQuantThreaded`

```
void
MlasGemmQuantThreaded(
    const MLAS_GEMM_QUANT_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasGetPreferredBufferAlignment`

```
        (AlignedN * sizeof(int32_t)) + (AlignedN * AlignedK * sizeof(uint8_t));
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasPartitionWork`

```

    MlasPartitionWork(ThreadIdM, WorkBlock->ThreadCountM, M, &RangeStartM, &RangeCountM);

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasQgemmGetKernelOutputCnt`

```
int32_t
MlasQgemmGetKernelOutputCnt(
    bool AIsSigned,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasSymmQgemmBatch`

```
MLASCALL
MlasSymmQgemmBatch(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS& Shape,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasSymmQgemmGetKernelOutputCnt`

```
int32_t
MlasSymmQgemmGetKernelOutputCnt()
{
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasSymmQgemmPackB`

```
MLASCALL
MlasSymmQgemmPackBSize(
    size_t N,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasSymmQgemmPackBSize`

```
MLASCALL
MlasSymmQgemmPackBSize(
    size_t N,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(ThreadPool, TargetThreadCount, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `make`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `matrices`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `matrix`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `max_nc`

```
        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
        if (ma...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `min`

```

    RangeCountN = std::min(N - RangeStartN, RangeCountN);

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `module`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `more`

```
    if ((size_t)MlasGetMaximumThreadCount(ThreadPool) > BatchN) {
        // more than one thread per GEMM

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `multiple`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `multiply`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `not`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `now`

```

    // Only have arm64 impl for now
    MLAS_UNREFERENCED_PARAMETER(N);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `nullptr`

```

    if (ThreadPool == nullptr) {
        // So our caller handles threaded job partition.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `number`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](qgemm_cpp_docs.md)


## O

### `Only`

```

    // Only have arm64 impl for now
    MLAS_UNREFERENCED_PARAMETER(N);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Operation`

```
    const auto* GemmQuantDispatch = MlasGemmQuantGetDispatch(Shape->AIsSigned, Shape->BIsSigned);
    MLAS_GEMM_QUANT_OPERATION* GemmQuantOperation;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `obtained`

```
    This routine packs the supplied matrix B to the supplied packed matrix B
    buffer. The size of the packed buffer was obtained from MlasGemmPackB...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `okay`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `one`

```

    None.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `operation`

```
    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `operations`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `our`

```
    if (ThreadPool == nullptr) {
        // So our caller handles threaded job partition.
        // Call single threaded operation directly
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `output`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_cpp_docs.md)


## P

### `PackedB`

```
    bool BIsSigned,
    void* PackedB
    )
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `PackedColumnSumBuffer`

```

    int32_t* PackedColumnSumBuffer = (int32_t*)PackedB;
    std::fill_n(PackedColumnSumBuffer, AlignedN, 0);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `PackedK`

```

    size_t PackedK = GemmQuantDispatch->PackedK;
    size_t PackedStrideK = GemmQuantDispatch->PackedStrideK;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `PackedOperation`

```
    if (Data->BIsPacked) {
        GemmQuantOperation = GemmQuantDispatch->PackedOperation;
    } else {
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `PackedStrideK`

```
    size_t PackedK = GemmQuantDispatch->PackedK;
    size_t PackedStrideK = GemmQuantDispatch->PackedStrideK;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Partition`

```
    //
    // Partition the operation along the M dimension.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `pack`

```

    This routine computes the number of bytes required to pack a matrix with
    the supplied shape and type.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `packed`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `packing`

```
    Returns the number of bytes required to pack the matrix, else zero if the
        current implementation does not support packing.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `packs`

```

    This routine packs the supplied matrix B to the supplied packed matrix B
    buffer. The size of the packed buffer was obtained from MlasGemmPack...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `parameters`

```
//
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `partition`

```

    ThreadInfo - Supplies the structure containing the thread task partition info.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `partitioned`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `path`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `per`

```
    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `platforms`

```
#pragma warning(push)
// We can not make this function constexpr across different platforms
#pragma warning(disable : 26497)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `pop`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(pop)
#endif
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `pragma`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not v...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ptrdiff_t`

```
struct MLAS_GEMM_QUANT_WORK_BLOCK {
    ptrdiff_t ThreadCountM;
    ptrdiff_t ThreadCountN;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `push`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not v...
```

[↑ Back to docs](qgemm_cpp_docs.md)


## Q

### `QGEMM`

```
    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `qgemm`

```

    qgemm.cpp

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `quantized`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)


## R

### `RangeCountM`

```
    size_t RangeStartM;
    size_t RangeCountM;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `RangeCountN`

```
    size_t RangeStartN;
    size_t RangeCountN;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `RangeStartM`

```

    size_t RangeStartM;
    size_t RangeCountM;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `RangeStartN`

```

    size_t RangeStartN;
    size_t RangeCountN;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Reserve`

```
    //
    // Reserve and initialize storage for the column sum buffer to hold the sums
    // of the elements along each of the columns.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Retrieve`

```
    //
    // Retrieve the packing parameters.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Returns`

```

    Returns the number of bytes required to pack the matrix, else zero if the
        current implementation does not support packing.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `requests`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `required`

```

    This routine computes the number of bytes required to pack a matrix with
    the supplied shape and type.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `return`

```
    const auto* dispatch = MlasGemmQuantGetDispatch(AIsSigned, BIsSigned);
    return int32_t(dispatch->StrideM);
}
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `routine`

```

    This routine is invoked from a worker thread to execute a segment of a
    QGEMM operation.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `rows`

```

    K - Supplies the the number of rows of matrix B.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `run`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](qgemm_cpp_docs.md)


## S

### `SGEMM`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Segment`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Shape`

```
    const MLAS_GEMM_QUANT_WORK_BLOCK* WorkBlock,
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Small`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `StrideM`

```
    const auto* dispatch = MlasGemmQuantGetDispatch(AIsSigned, BIsSigned);
    return int32_t(dispatch->StrideM);
}
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `StrideN`

```
    }
    const size_t StrideN = nc;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `Supplies`

```

    ThreadInfo - Supplies the structure containing the thread task partition info.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `SymmQgemmDispatch`

```
{
    const MLAS_SYMM_QGEMM_DISPATCH* dispatch = GetMlasPlatform().SymmQgemmDispatch;
    return int32_t(dispatch->StrideM);
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `s8s8`

```

    // Only support s8s8 for now
    if (!AIsSigned) {
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `segment`

```
//
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `segmented`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `segments`

```
//
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `shape`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `shapes`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `should`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `signed`

```

    BIsSigned - Supplies true if matrix B is signed data, else false if matrix
        B is unsigned data.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `single`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `size`

```

    size_t RangeStartM;
    size_t RangeCountM;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `size_t`

```

    size_t RangeStartM;
    size_t RangeCountM;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `sizeof`

```
    const size_t BytesRequired =
        (AlignedN * sizeof(int32_t)) + (AlignedN * AlignedK * sizeof(uint8_t));
    const size_t BufferAlignment = Ml...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `skinny`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `slice`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `std`

```

    RangeCountN = std::min(N - RangeStartN, RangeCountN);

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `storage`

```
    //
    // Reserve and initialize storage for the column sum buffer to hold the sums
    // of the elements along each of the columns.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_QUANT_WORK_BLOCK {
    ptrdiff_t ThreadCountM;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `structure`

```

    ThreadInfo - Supplies the structure containing the thread task partition info.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `suggests`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `sum`

```
    //
    // Reserve and initialize storage for the column sum buffer to hold the sums
    // of the elements along each of the columns.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `sums`

```
    //
    // Reserve and initialize storage for the column sum buffer to hold the sums
    // of the elements along each of the columns.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `supplied`

```
    This routine computes the number of bytes required to pack a matrix with
    the supplied shape and type.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `support`

```
    Returns the number of bytes required to pack the matrix, else zero if the
        current implementation does not support packing.

```

[↑ Back to docs](qgemm_cpp_docs.md)


## T

### `TargetThreadCount`

```

    ptrdiff_t TargetThreadCount;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `The`

```
    This routine packs the supplied matrix B to the supplied packed matrix B
    buffer. The size of the packed buffer was obtained from MlasGemmPackB...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `This`

```

    This module implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadCountM`

```
struct MLAS_GEMM_QUANT_WORK_BLOCK {
    ptrdiff_t ThreadCountM;
    ptrdiff_t ThreadCountN;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadCountN`

```
    ptrdiff_t ThreadCountM;
    ptrdiff_t ThreadCountN;
};
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadId`

```
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
    ptrdiff_t ThreadId
    )
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadIdM`

```
{
    const ptrdiff_t ThreadIdM = ThreadId / WorkBlock->ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % WorkBlock->ThreadCountN;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadIdN`

```
    const ptrdiff_t ThreadIdM = ThreadId / WorkBlock->ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % WorkBlock->ThreadCountN;

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadInfo`

```

    ThreadInfo - Supplies the structure containing the thread task partition info.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadPool`

```
    const size_t BatchN,
    MLAS_THREADPOOL* ThreadPool)
{
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `ThreadsPerGemm`

```

    ptrdiff_t ThreadsPerGemm = TargetThreadCount / BatchN;
    if (ThreadsPerGemm < 1) {
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `target`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `task`

```

    ThreadInfo - Supplies the structure containing the thread task partition info.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `than`

```
    if ((size_t)MlasGetMaximumThreadCount(ThreadPool) > BatchN) {
        // more than one thread per GEMM

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `this`

```
            //
            // Accumulate this batch of the column sum buffer into the packed
            // buffer accumulators.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `thread`

```
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
//
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `threaded`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `threads`

```
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
//
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `through`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `tid`

```

    MlasTrySimpleParallel(ThreadPool, TargetThreadCount, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `true`

```

    BIsSigned - Supplies true if matrix B is signed data, else false if matrix
        B is unsigned data.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `type`

```
    This routine computes the number of bytes required to pack a matrix with
    the supplied shape and type.

```

[↑ Back to docs](qgemm_cpp_docs.md)


## U

### `uarch`

```
        // Call single threaded operation directly
        auto uarch = MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd();
        MLAS_SYMM...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `uint8_t`

```
    const size_t BytesRequired =
        (AlignedN * sizeof(int32_t)) + (AlignedN * AlignedK * sizeof(uint8_t));
    const size_t BufferAlignment = Ml...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `unsigned`

```
    BIsSigned - Supplies true if matrix B is signed data, else false if matrix
        B is unsigned data.

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `using`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](qgemm_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](qgemm_cpp_docs.md)

### `valid`

```
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
#pragma warning(disable : 26451)
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `void`

```

void
MlasGemmQuantThreaded(
```

[↑ Back to docs](qgemm_cpp_docs.md)


## W

### `WorkBlock`

```
MlasGemmQuantThreaded(
    const MLAS_GEMM_QUANT_WORK_BLOCK* WorkBlock,
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `warning`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not v...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `was`

```
    This routine packs the supplied matrix B to the supplied packed matrix B
    buffer. The size of the packed buffer was obtained from MlasGemmPackB...
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `which`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `with`

```

    This routine computes the number of bytes required to pack a matrix with
    the supplied shape and type.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `worker`

```
//
// Define the parameters to execute segments of a QGEMM operation on worker
// threads.
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `works`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](qgemm_cpp_docs.md)


## Z

### `ZeroPointA`

```
    bool AIsSigned,
    int32_t ZeroPointA,
    void* PackedB
```

[↑ Back to docs](qgemm_cpp_docs.md)

### `zero`

```

    Returns the number of bytes required to pack the matrix, else zero if the
        current implementation does not support packing.
```

[↑ Back to docs](qgemm_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
