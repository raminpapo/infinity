# Keywords Index: sqnbitgemm.cpp

**Source:** `third_party/mlas/lib/sqnbitgemm.cpp`
**Total Keywords:** 277

---


## A

### `ARowPtr`

```

        const float* ARowPtr = data.A;
        std::byte* QuantARowPtr = static_cast<std::byte*>(Workspace) + gemm_idx * PerGemmWorkspaceStride;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `AddBiasForGemm`

```
MLAS_FORCEINLINE void
AddBiasForGemm(const float* Bias, float* C, size_t CountM, size_t CountN, size_t ldc)
{
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Alignment`

```
size_t
SQNBitGemmPerGemmWorkspaceAlignment(
    size_t BlkBitWidth,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `a_row`

```

            const float* a_row = A;
            const std::byte* b_col = QuantBData + n * ldb;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `acc_x`

```

            MLAS_FLOAT32X4 acc_x = MlasLoadFloat32x4(sum);
            acc_x = MlasAddFloat32x4(acc_x, MlasLoadFloat32x4(bias));
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `agnostic`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `alignment`

```
    //
    // Ensure `Workspace` has correct alignment.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `along`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `and`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `array`

```
    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
  ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `auto`

```
{
    const auto* Dispatch = GetMlasPlatform().SQNBitGemmDispatch;
    if (Dispatch == nullptr) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## B

### `BatchN`

```
    size_t K,
    size_t BatchN,
    size_t BlkBitWidth,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Bias`

```
MLAS_FORCEINLINE void
AddBiasForGemm(const float* Bias, float* C, size_t CountM, size_t CountN, size_t ldc)
{
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `BlkBitWidth`

```
GetSQNBitGemmVariant(
    size_t BlkBitWidth,
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `BlkLen`

```
    size_t BlkBitWidth,
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `BlockCountK`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t QuantAStride = BlockCountK * Q8BlkSize(BlkLen);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `BlockedM`

```

        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `b_col`

```
            const float* a_row = A;
            const std::byte* b_col = QuantBData + n * ldb;
            const float* b_col_scale = QuantBScale + n ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `b_col_scale`

```
            const std::byte* b_col = QuantBData + n * ldb;
            const float* b_col_scale = QuantBScale + n * k_blks;
            const std::byt...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `b_col_zp`

```
            const float* b_col_scale = QuantBScale + n * k_blks;
            const std::byte* b_col_zp =
                (QuantBZeroPoint == nullptr) ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `before`

```
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 compute is improved.
        SQ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `bias`

```
    for (size_t m = 0; m < CountM; m++) {
        const float* bias = Bias;
        float* sum = C;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `bit`

```

    sqnbitgemm.cpp

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `blk_i`

```
        const auto gemm_i = tid / ThreadsPerGemm;
        const auto blk_i = tid % ThreadsPerGemm;
        const auto* Data = &DataParams[gemm_i];
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `bool`

```

bool MLASCALL
MlasIsSQNBitGemmAvailable(
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `bufsize`

```
    constexpr size_t StrideN = 32;
    size_t bufsize = k_blks * BlkLen * StrideN * sizeof(float);
    MlasThreadedBufAlloc(bufsize);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `byte`

```
            ComputeType,
            static_cast<const std::byte*>(QuantBData),
            static_cast<std::byte*>(PackedQuantBData),
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## C

### `CompFp32`

```

    SQNBitGemmVariant_BitWidth4_CompFp32 = 0,
    SQNBitGemmVariant_BitWidth4_CompInt8,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `CompInt8`

```
    SQNBitGemmVariant_BitWidth4_CompFp32 = 0,
    SQNBitGemmVariant_BitWidth4_CompInt8,

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `CompUndef`

```
        if (ComputeType == CompFp32 ||
            ComputeType == CompUndef) {  // treat CompUndef (undefined) as CompFp32
            return SQNBitGe...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Complexity`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Compute`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ComputeOperation`

```

    const auto ComputeOperation = OperationMap[Variant].SQNBitGemm;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ComputeType`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `CountM`

```
MLAS_FORCEINLINE void
AddBiasForGemm(const float* Bias, float* C, size_t CountM, size_t CountN, size_t ldc)
{
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `CountN`

```
MLAS_FORCEINLINE void
AddBiasForGemm(const float* Bias, float* C, size_t CountM, size_t CountN, size_t ldc)
{
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `c_blk`

```
                (QuantBZeroPoint == nullptr) ? nullptr : QuantBZeroPoint + n * k_blks_zp_bytes;
            float* c_blk = C + n;
            const fl...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `calls`

```

    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `case`

```
    switch (Variant) {
        case SQNBitGemmVariant_BitWidth4_CompFp32: {
            return Dispatch->SQ4BitGemmM1Kernel_CompFp32 != nullptr &&
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `cases`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `compute`

```
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 compute is improved.
        SQ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `const`

```
{
    const auto* Dispatch = GetMlasPlatform().SQNBitGemmDispatch;
    if (Dispatch == nullptr) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `constexpr`

```
{
    constexpr size_t BlkBitWidth = 4;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `correct`

```
    //
    // Ensure `Workspace` has correct alignment.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `cpp`

```

    sqnbitgemm.cpp

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## D

### `Data`

```
size_t MLASCALL
MlasSQNBitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `DataParams`

```
    size_t K,
    const MLAS_SQNBIT_GEMM_DATA_PARAMS* DataParams,
    void* PerGemmWorkspace,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Dispatch`

```
{
    const auto* Dispatch = GetMlasPlatform().SQNBitGemmDispatch;
    if (Dispatch == nullptr) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `data`

```
    MlasTrySimpleParallel(ThreadPool, BatchN, [&](ptrdiff_t gemm_idx) {
        const auto& data = DataParams[gemm_idx];

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `default`

```
        }
        default: {
            return false;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `defined`

```
        if (ComputeType == CompFp32 ||
            ComputeType == CompUndef) {  // treat CompUndef (undefined) as CompFp32
            return SQNBitGe...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `dequant_b`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `dimension`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `double`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## E

### `End`

```

    // End of valid variants

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Ensure`

```
    //
    // Ensure `Workspace` has correct alignment.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `each`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `element`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `else`

```
            return SQNBitGemmVariant_BitWidth4_CompFp32;
        } else if (ComputeType == CompInt8) {
            return SQNBitGemmVariant_BitWidth4_...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `endif`

```
            auto RowsHandled = MlasSgemmKernelZero(a_row, dequant_b, c_blk, K, RowsRemaining, CountN, lda, ldc, 1.f);
#endif

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ensure`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `entrypoint`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `enum`

```

enum SQNBitGemmVariant {
    SQNBitGemmVariantInvalid = -1,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `experiment`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## F

### `false`

```
    if (Dispatch == nullptr) {
        return false;
    }
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `faster`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `float`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `for`

```
{
    const auto* Dispatch = GetMlasPlatform().SQNBitGemmDispatch;
    if (Dispatch == nullptr) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `fp32`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `functions`

```
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well as some SQNBitGemm-related query functions.
--*/
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## G

### `GEMM`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `GemmFloatKernel`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto RowsHandled = GetMlasPlatform().Gem...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `GetMlasPlatform`

```
{
    const auto* Dispatch = GetMlasPlatform().SQNBitGemmDispatch;
    if (Dispatch == nullptr) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `GetSQNBitGemmVariant`

```
SQNBitGemmVariant
GetSQNBitGemmVariant(
    size_t BlkBitWidth,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `gemm_i`

```

    MlasTrySimpleParallel(ThreadPool, BatchN, [&](ptrdiff_t gemm_idx) {
        const auto& data = DataParams[gemm_idx];
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `gemm_idx`

```

    MlasTrySimpleParallel(ThreadPool, BatchN, [&](ptrdiff_t gemm_idx) {
        const auto& data = DataParams[gemm_idx];
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `get`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## H

### `hardware`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `has`

```
    //
    // Ensure `Workspace` has correct alignment.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## I

### `InitializeWorkspace`

```

typedef void(InitializeWorkspaceFn)(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `InitializeWorkspaceFn`

```

typedef void(InitializeWorkspaceFn)(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `InitializeWorkspaceOperation`

```

    if (const auto InitializeWorkspaceOperation = OperationMap[Variant].InitializeWorkspace;
        InitializeWorkspaceOperation != nullptr) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `InitializeWorkspace_CompInt8`

```
void
InitializeWorkspace_CompInt8(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Its`

```
    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
  ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ifdef`

```
{
#ifdef MLAS_TARGET_AMD64_IX86
    if (RangeCountM != 1) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `implementation`

```

    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `implements`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `improved`

```
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 compute is improved.
        SQ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `include`

```

#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `int8`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `integer`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `its`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## K

### `Keep`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `k_blks`

```

    const size_t k_blks = MlasDivRoundup(K, BlkLen);
    const size_t ldb = k_blks * MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `k_blks_zp_bytes`

```
    const size_t ldb = k_blks * MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t k_blks_zp_bytes = MlasQNBitZeroPointsForBlksSizeInB...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `kernel`

```

    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `last`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `lda`

```

    const size_t lda = DataParams->lda;
    const size_t ldc = DataParams->ldc;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ldb`

```
    const size_t k_blks = MlasDivRoundup(K, BlkLen);
    const size_t ldb = k_blks * MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ldc`

```
MLAS_FORCEINLINE void
AddBiasForGemm(const float* Bias, float* C, size_t CountM, size_t CountN, size_t ldc)
{
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLASCALL`

```

bool MLASCALL
MlasIsSQNBitGemmAvailable(
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_FLOAT32X4`

```

            MLAS_FLOAT32X4 acc_x = MlasLoadFloat32x4(sum);
            acc_x = MlasAddFloat32x4(acc_x, MlasLoadFloat32x4(bias));
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE void
AddBiasForGemm(const float* Bias, float* C, size_t CountM, size_t CountN, size_t ldc)
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_QGEMM_STRIDEN_THREAD_ALIGN`

```
            nc = std::min(
                nc, MlasDivRoundup(max_nc, MLAS_QGEMM_STRIDEN_THREAD_ALIGN) *
                        MLAS_QGEMM_STRIDEN_TH...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_QGEMM_THREAD_COMPLEXITY`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_SQNBIT_GEMM_COMPUTE_TYPE`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_SQNBIT_GEMM_DATA_PARAMS`

```
    size_t K,
    const MLAS_SQNBIT_GEMM_DATA_PARAMS* DataParams,
    void* PerGemmWorkspace,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_TARGET_LARCH64`

```
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_TARGET_POWER`

```
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    void* PackedQuantBData,
    MLAS_THREADPOOL* ThreadPool
)
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```

    MLAS_UNREFERENCED_PARAMETER(PerGemmWorkspace);

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool) * 8;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasAddFloat32x4`

```
            MLAS_FLOAT32X4 acc_x = MlasLoadFloat32x4(sum);
            acc_x = MlasAddFloat32x4(acc_x, MlasLoadFloat32x4(bias));
            MlasStore...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasDivRoundup`

```
    const auto Alignment = SQNBitGemmPerGemmWorkspaceAlignment(BlkBitWidth, BlkLen, ComputeType);
    return MlasDivRoundup(Size, Alignment) * Alignme...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool) * 8;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasIsSQNBitGemmAvailable`

```
bool MLASCALL
MlasIsSQNBitGemmAvailable(
    size_t BlkBitWidth,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasLoadFloat32x4`

```

            MLAS_FLOAT32X4 acc_x = MlasLoadFloat32x4(sum);
            acc_x = MlasAddFloat32x4(acc_x, MlasLoadFloat32x4(bias));
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasQNBitBlkDataSizeInBytes`

```
    const size_t k_blks = MlasDivRoundup(K, BlkLen);
    const size_t ldb = k_blks * MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasQNBitZeroPointsForBlksSizeInBytes`

```
    const size_t ldb = k_blks * MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t k_blks_zp_bytes = MlasQNBitZeroPointsForBlksSizeInB...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasSQNBitGemmBatch`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasSQNBitGemmBatchWorkspaceSize`

```
size_t MLASCALL
MlasSQNBitGemmBatchWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasSQNBitGemmPackQuantBData`

```
size_t MLASCALL
MlasSQNBitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasSQNBitGemmPackQuantBDataSize`

```
size_t MLASCALL
MlasSQNBitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasSgemmKernelZero`

```
#else
            auto RowsHandled = MlasSgemmKernelZero(a_row, dequant_b, c_blk, K, RowsRemaining, CountN, lda, ldc, 1.f);
#endif
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasStoreFloat32x4`

```
            acc_x = MlasAddFloat32x4(acc_x, MlasLoadFloat32x4(bias));
            MlasStoreFloat32x4(sum, acc_x);
            bias += 4;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasThreadedBufAlloc`

```
    size_t bufsize = k_blks * BlkLen * StrideN * sizeof(float);
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(Thre...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(ThreadPool, BatchN, [&](ptrdiff_t gemm_idx) {
        const auto& data = DataParams[gemm_idx];
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `matrix`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `max_nc`

```
        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
        if (ma...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `min`

```
        for (size_t n = 0; n < RangeCountN; n += CountN) {
            CountN = std::min(RangeCountN - n, size_t{128});

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `module`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `more`

```
    if (ThreadsPerGemm > 1) {
        // more than one thread per GEMM

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `multiplication`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `naive`

```

    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `namespace`

```

namespace
{
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `nullptr`

```
    const auto* Dispatch = GetMlasPlatform().SQNBitGemmDispatch;
    if (Dispatch == nullptr) {
        return false;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `number`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## O

### `OperationMap`

```

constexpr auto OperationMap = []() {
    std::array<Operations, SQNBitGemmVariantCount> ops;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Operations`

```

struct Operations {
    InitializeWorkspaceFn* InitializeWorkspace = nullptr;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `one`

```
    if (ThreadsPerGemm > 1) {
        // more than one thread per GEMM

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `operation`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ops`

```
constexpr auto OperationMap = []() {
    std::array<Operations, SQNBitGemmVariantCount> ops;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `optimized`

```
    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
    size_t ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## P

### `PackedQuantBData`

```
    const void* QuantBData,
    void* PackedQuantBData,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `PerGemmWorkspace`

```
size_t
SQNBitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `PerGemmWorkspaceStride`

```
size_t
SQNBitGemmPerGemmWorkspaceStride(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `PostProcessor`

```

            if (DataParams->PostProcessor != nullptr) {
                DataParams->PostProcessor->Process(
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Process`

```

            if (DataParams->PostProcessor != nullptr) {
                DataParams->PostProcessor->Process(
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `path`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `per`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `perf`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ptrdiff_t`

```

    MlasTrySimpleParallel(ThreadPool, BatchN, [&](ptrdiff_t gemm_idx) {
        const auto& data = DataParams[gemm_idx];
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## Q

### `Q4BitBlkDequantBForSgemm_CompFp32`

```
            return Dispatch->SQ4BitGemmM1Kernel_CompFp32 != nullptr &&
                   Dispatch->Q4BitBlkDequantBForSgemm_CompFp32 != nullptr;
    ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Q8BlkSize`

```

    const size_t lda = k_blks * Q8BlkSize(BlkLen);
    const size_t ldc = DataParams->ldc;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantA`

```

    const std::byte* QuantA = static_cast<const std::byte*>(PerGemmWorkspace) + RangeStartM * lda;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantARowPtr`

```
        const float* ARowPtr = data.A;
        std::byte* QuantARowPtr = static_cast<std::byte*>(Workspace) + gemm_idx * PerGemmWorkspaceStride;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantAStride`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t QuantAStride = BlockCountK * Q8BlkSize(BlkLen);

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantBData`

```
size_t MLASCALL
MlasSQNBitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantBScale`

```
    const std::byte* QuantBData = static_cast<const std::byte*>(DataParams->QuantBData) + RangeStartN * ldb;
    const float* QuantBScale = DataParams...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScale = DataParams->QuantBScale + RangeStartN * k_blks;
    const std::byte* QuantBZeroPoint =
        (DataParams->QuantBZeroP...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantizeARow`

```
            return Dispatch->SQ4BitGemmM1Kernel_CompInt8 != nullptr &&
                   Dispatch->QuantizeARow_CompInt8 != nullptr;
        }
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `QuantizeARow_CompInt8`

```
            return Dispatch->SQ4BitGemmM1Kernel_CompInt8 != nullptr &&
                   Dispatch->QuantizeARow_CompInt8 != nullptr;
        }
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `quantized`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `query`

```
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well as some SQNBitGemm-related query functions.
--*/
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## R

### `RangeCountM`

```
    size_t RangeStartM,
    size_t RangeCountM,
    size_t RangeStartN,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `RangeCountN`

```
    size_t RangeStartN,
    size_t RangeCountN
);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `RangeStartM`

```
    void* PerGemmWorkspace,
    size_t RangeStartM,
    size_t RangeCountM,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `RangeStartN`

```
    size_t RangeCountM,
    size_t RangeStartN,
    size_t RangeCountN
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Replace`

```
    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
    size_t ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `RowsHandled`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto RowsHandled = GetMlasPlatform().Gem...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `RowsRemaining`

```

        size_t RowsRemaining = RangeCountM;
        while (RowsRemaining > 0) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `reinterpret_cast`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `related`

```
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well as some SQNBitGemm-related query functions.
--*/
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `repeatedly`

```

    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `requests`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `return`

```
            ComputeType == CompUndef) {  // treat CompUndef (undefined) as CompFp32
            return SQNBitGemmVariant_BitWidth4_CompFp32;
        }...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `route`

```
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 compute is improved.
        SQ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `run`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## S

### `SGEMM`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompFp32`

```
        case SQNBitGemmVariant_BitWidth4_CompFp32: {
            return Dispatch->SQ4BitGemmM1Kernel_CompFp32 != nullptr &&
                   Dispatc...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8`

```
        case SQNBitGemmVariant_BitWidth4_CompInt8: {
            return Dispatch->SQ4BitGemmM1Kernel_CompInt8 != nullptr &&
                   Dispatc...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemmPackQuantBData`

```

    if (BlkBitWidth == 4 && Dispatch->SQ4BitGemmPackQuantBDataSize != nullptr) {
        return Dispatch->SQ4BitGemmPackQuantBDataSize(
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemmPackQuantBDataSize`

```

    if (BlkBitWidth == 4 && Dispatch->SQ4BitGemmPackQuantBDataSize != nullptr) {
        return Dispatch->SQ4BitGemmPackQuantBDataSize(
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment`

```

    if (BlkBitWidth == 4 && Dispatch->SQ4BitGemmPerGemmWorkspaceAlignment != nullptr) {
        return Dispatch->SQ4BitGemmPerGemmWorkspaceAlignment(...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize`

```

    if (BlkBitWidth == 4 && Dispatch->SQ4BitGemmPerGemmWorkspaceSize != nullptr) {
        return Dispatch->SQ4BitGemmPerGemmWorkspaceSize(M, N, K, B...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemm_CompFp32`

```
void
SQ4BitGemm_CompFp32(
    const size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQ4BitGemm_CompInt8`

```
void
SQ4BitGemm_CompInt8(
    const size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemm`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmDispatch`

```
{
    const auto* Dispatch = GetMlasPlatform().SQNBitGemmDispatch;
    if (Dispatch == nullptr) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmFn`

```

typedef void(SQNBitGemmFn)(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmPerGemmWorkspaceAlignment`

```
size_t
SQNBitGemmPerGemmWorkspaceAlignment(
    size_t BlkBitWidth,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmPerGemmWorkspaceSize`

```
size_t
SQNBitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmPerGemmWorkspaceStride`

```
size_t
SQNBitGemmPerGemmWorkspaceStride(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmVariant`

```

enum SQNBitGemmVariant {
    SQNBitGemmVariantInvalid = -1,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmVariantCount`

```
    // Its value is used as an array size.
    SQNBitGemmVariantCount,
};
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmVariantInvalid`

```
enum SQNBitGemmVariant {
    SQNBitGemmVariantInvalid = -1,

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmVariant_BitWidth4_CompFp32`

```

    SQNBitGemmVariant_BitWidth4_CompFp32 = 0,
    SQNBitGemmVariant_BitWidth4_CompInt8,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `SQNBitGemmVariant_BitWidth4_CompInt8`

```
    SQNBitGemmVariant_BitWidth4_CompFp32 = 0,
    SQNBitGemmVariant_BitWidth4_CompInt8,

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Size`

```
size_t
SQNBitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Small`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `StrideM`

```

    constexpr size_t StrideM = 128;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `StrideN`

```

    constexpr size_t StrideN = 32;
    size_t bufsize = k_blks * BlkLen * StrideN * sizeof(float);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `should`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `shows`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `single`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `size`

```
    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
  ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `size_t`

```
GetSQNBitGemmVariant(
    size_t BlkBitWidth,
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `sizeof`

```
    constexpr size_t StrideN = 32;
    size_t bufsize = k_blks * BlkLen * StrideN * sizeof(float);
    MlasThreadedBufAlloc(bufsize);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `slice`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `some`

```
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well as some SQNBitGemm-related query functions.
--*/
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `sqnbitgemm`

```

    sqnbitgemm.cpp

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `sqnbitgemm_q8_block`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `static_cast`

```
            ComputeType,
            static_cast<const std::byte*>(QuantBData),
            static_cast<std::byte*>(PackedQuantBData),
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `std`

```
            ComputeType,
            static_cast<const std::byte*>(QuantBData),
            static_cast<std::byte*>(PackedQuantBData),
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `struct`

```

struct Operations {
    InitializeWorkspaceFn* InitializeWorkspace = nullptr;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `sum`

```
        const float* bias = Bias;
        float* sum = C;
        for (size_t n = 0; n < CountN; n += 4) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `switch`

```

    switch (Variant) {
        case SQNBitGemmVariant_BitWidth4_CompFp32: {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## T

### `TODO`

```
    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
    size_t ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `TargetThreadCount`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `This`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ThreadCountM`

```

    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ThreadCountN`

```
    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
    ThreadsPerGemm = ThreadCou...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ThreadIdM`

```
        const ptrdiff_t ThreadIdN = blk_i / ThreadCountM;
        const ptrdiff_t ThreadIdM = blk_i % ThreadCountM;

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ThreadIdN`

```

        const ptrdiff_t ThreadIdN = blk_i / ThreadCountM;
        const ptrdiff_t ThreadIdM = blk_i % ThreadCountM;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ThreadPool`

```
    void* PackedQuantBData,
    MLAS_THREADPOOL* ThreadPool
)
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ThreadedBufHolder`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `ThreadsPerGemm`

```

    ptrdiff_t ThreadsPerGemm = TargetThreadCount / BatchN;
    if (ThreadsPerGemm < 1) {
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `target`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `than`

```
    if (RangeCountM != 1) {
        // perf experiment shows fp32 is faster than int8 in M > 1 cases.
        // route to fp32 compute before int8 com...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `that`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `this`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `thread`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `threaded`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `threads`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `through`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `tid`

```

    MlasTrySimpleParallel(ThreadPool, ThreadsPerGemm * BatchN, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `treat`

```
        if (ComputeType == CompFp32 ||
            ComputeType == CompUndef) {  // treat CompUndef (undefined) as CompFp32
            return SQNBitGe...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `true`

```
            auto RowsHandled = GetMlasPlatform().GemmFloatKernel(
                a_row, dequant_b, c_blk, K, RowsRemaining, CountN, lda, ldc, 1.f, tr...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `typedef`

```

typedef void(SQNBitGemmFn)(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## U

### `uintptr_t`

```
        const size_t Alignment = SQNBitGemmPerGemmWorkspaceAlignment(BlkBitWidth, BlkLen, ComputeType);
        const uintptr_t WorkspaceAddress = rei...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `undefined`

```
        if (ComputeType == CompFp32 ||
            ComputeType == CompUndef) {  // treat CompUndef (undefined) as CompFp32
            return SQNBitGe...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `used`

```
    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
  ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `using`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## V

### `Valid`

```

    // Valid variants

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `Variant`

```

enum SQNBitGemmVariant {
    SQNBitGemmVariantInvalid = -1,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `valid`

```
enum SQNBitGemmVariant {
    SQNBitGemmVariantInvalid = -1,

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `value`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `values`

```

    // Keep this element last and ensure that its value is the number of valid SQNBitGemmVariant values.
    // Its value is used as an array size.
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `variants`

```

    // Valid variants

```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `void`

```

void MLASCALL
MlasSQNBitGemmPackQuantBData(
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


## W

### `Workspace`

```
size_t
SQNBitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `WorkspaceAddress`

```
        const size_t Alignment = SQNBitGemmPerGemmWorkspaceAlignment(BlkBitWidth, BlkLen, ComputeType);
        const uintptr_t WorkspaceAddress = rei...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `WorkspaceSize`

```
size_t
SQNBitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `well`

```
    multiplication hardware agnostic entrypoint, MlasSQNBitGemmBatch,
    as well as some SQNBitGemm-related query functions.
--*/
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `while`

```
        size_t RowsRemaining = RangeCountM;
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || d...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)

### `with`

```
    // This is a naive M > 1 implementation that repeatedly calls the M=1 kernel.
    // TODO Replace it with an optimized implementation.
    size_t ...
```

[↑ Back to docs](sqnbitgemm_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
