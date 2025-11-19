# Keywords Index: sbgemm.h

**Source:** `third_party/mlas/lib/sbgemm.h`
**Total Keywords:** 294

---


## A

### `ARM64`

```
{
#if defined(MLAS_TARGET_ARM64)
    return &MlasSBGemmDispatchNeon;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sbgemm_h_docs.md)

### `Address`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B in fp32
```

[↑ Back to docs](sbgemm_h_docs.md)

### `AlignedBytesRequired`

```
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const size_t AlignedBytesRequired =
        (BytesRequired + BufferAlignment...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `AlignedK`

```

    const size_t AlignedK = (K + PackedK - 1) & ~(PackedK - 1);
    const size_t AlignedN = (N + PackedN - 1) & ~(PackedN - 1);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `AlignedN`

```
MLAS_FORCEINLINE void
MlasSBGemmPackedOperation(size_t M, size_t RangeStartN, size_t RangeCountN, size_t AlignedN, size_t K, const float* A, size_t ld...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Amazon`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `Avoid`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `across`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `affiliates`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `alignment`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `along`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `and`

```
/**
 * @brief Convert fp32 matrix B to bf16 and pack the data
 *
```

[↑ Back to docs](sbgemm_h_docs.md)

### `auto`

```
    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelB = reinterpret_cast<bfloat16_t*>(p);

```

[↑ Back to docs](sbgemm_h_docs.md)


## B

### `BIsfp32`

```

    if (!DataParams->BIsfp32) {
        MlasSBGemmPackedOperation<KernelType>(
```

[↑ Back to docs](sbgemm_h_docs.md)

### `BatchN`

```
void MLASCALL
MlasSBGemmBatch(const size_t M, const size_t N, const size_t K, const size_t BatchN, const MLAS_SBGEMM_DATA_PARAMS* Data, MLAS_THREADPOO...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Bias`

```
void
MlasSBGemmKernel(const size_t CountM, const size_t CountN, const size_t CountK, const float* A, const size_t lda, const bfloat16_t* B, float* C, ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `BlockedN`

```

    const size_t BlockedN =
        (N + MLAS_SGEMM_STRIDEN_THREAD_ALIGN - 1) / MLAS_SGEMM_STRIDEN_THREAD_ALIGN;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `BufOverRead`

```
    size_t StrideM;
    size_t BufOverRead;
};
```

[↑ Back to docs](sbgemm_h_docs.md)

### `BufferAlignment`

```
    const size_t BytesRequired = AlignedN * AlignedK * sizeof(bfloat16_t) + padding;
    const size_t BufferAlignment = MlasGetPreferredBufferAlignmen...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `BytesRequired`

```
    const size_t AlignedN = (N + PackedN - 1) & ~(PackedN - 1);
    const size_t BytesRequired = AlignedN * AlignedK * sizeof(bfloat16_t) + padding;
 ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `below`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
```

[↑ Back to docs](sbgemm_h_docs.md)

### `better`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `bf16`

```
/**
 * @brief Convert fp32 matrix B to bf16 and pack the data
 *
```

[↑ Back to docs](sbgemm_h_docs.md)

### `bfloat16`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `bfloat16_t`

```
MlasSBGemmConvertPackB(
    bfloat16_t* PackedB, const float* B, size_t ldb, size_t CountN, size_t CountK
);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `bias`

```
            float* c = C + n;
            const float* pbias = ((nullptr == Bias) ? nullptr : Bias + RangeStartN + n);
            MlasSBGemmKernel<Ke...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `bool`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;     ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `brief`

```
/**
 * @brief Define the default striding parameters for
 *        the bfloat16 precision gemm operation
```

[↑ Back to docs](sbgemm_h_docs.md)

### `buffer`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B in fp32
```

[↑ Back to docs](sbgemm_h_docs.md)

### `bytes`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)


## C

### `Complexity`

```

    const double Complexity = double(M) * double(N) * double(K);

```

[↑ Back to docs](sbgemm_h_docs.md)

### `Compute`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Convert`

```
    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
       MlasSBGemmPackedBOffset
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ConvertPackBRoutine`

```
    MLAS_SBGEMM_OPERATION* Operation;                      /**< HalfGemm driver */
    MLAS_SBGEMM_CONVERTPACKB_ROUTINE* ConvertPackBRoutine; /**< Con...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `CountK`

```
 * @param[in]  CountN    # of column to pack
 * @param[in]  CountK    # of rows to pack
 */
```

[↑ Back to docs](sbgemm_h_docs.md)

### `CountM`

```
void
MlasSBGemmKernel(const size_t CountM, const size_t CountN, const size_t CountK, const float* A, const size_t lda, const bfloat16_t* B, float* C, ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `CountN`

```
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pack
 * @param[in]  CountK    # of rows to pack
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Currently`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `can`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `cassert`

```

#include <cassert>
#include <cstdlib>
```

[↑ Back to docs](sbgemm_h_docs.md)

### `cerr`

```
#else
    std::cerr << "SBGemm Kernel is supported only on ARM64 platform.";
    exit(1);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `changing`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `check`

```
            const float* pbias =
                ((nullptr == Bias) ? nullptr : Bias + n);  // TODO: check the SliceNStart

```

[↑ Back to docs](sbgemm_h_docs.md)

### `column`

```
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pack
 * @param[in]  CountK    # of rows to pack
```

[↑ Back to docs](sbgemm_h_docs.md)

### `columns`

```
 * @param PackedB
 * @param DimN       Total columns of the packing buffer
 * @param DimK       Total rows of the packing buffer
```

[↑ Back to docs](sbgemm_h_docs.md)

### `com`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `const`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
```

[↑ Back to docs](sbgemm_h_docs.md)

### `constants`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
```

[↑ Back to docs](sbgemm_h_docs.md)

### `constexpr`

```
{
    constexpr MLAS_SBGEMM_STRIDES Strides = KernelType::Strides;
    size_t PackedStrideN = Strides.N;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `cstdlib`

```
#include <cassert>
#include <cstdlib>

```

[↑ Back to docs](sbgemm_h_docs.md)


## D

### `Data`

```
void
MlasSBGemmOperation(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, const MLAS_SBGEMM...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `DataParams`

```
void
MlasSBGemmOperation(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, const MLAS_SBGEMM...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Define`

```
/**
 * @brief Define the default striding parameters for
 *        the bfloat16 precision gemm operation
```

[↑ Back to docs](sbgemm_h_docs.md)

### `DimK`

```
 * @param DimN       Total columns of the packing buffer
 * @param DimK       Total rows of the packing buffer
 * @param StartN
```

[↑ Back to docs](sbgemm_h_docs.md)

### `DimN`

```
 * @param PackedB
 * @param DimN       Total columns of the packing buffer
 * @param DimK       Total rows of the packing buffer
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Dispatch`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `data`

```
/**
 * @brief Convert fp32 matrix B to bf16 and pack the data
 *
```

[↑ Back to docs](sbgemm_h_docs.md)

### `default`

```
/**
 * @brief Define the default striding parameters for
 *        the bfloat16 precision gemm operation
```

[↑ Back to docs](sbgemm_h_docs.md)

### `define`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `defined`

```

#if defined(__aarch64__) && defined(__linux__)

```

[↑ Back to docs](sbgemm_h_docs.md)

### `defines`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `dependent`

```
/**
 * @brief Hardware dependent dispatch for half precision GEMM
 */
```

[↑ Back to docs](sbgemm_h_docs.md)

### `dim`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `dimension`

```
 * @param[in]  B         Address of source matrix B in fp32
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `dispatch`

```
//
// dispatch structure.
//
```

[↑ Back to docs](sbgemm_h_docs.md)

### `double`

```

    const double Complexity = double(M) * double(N) * double(K);

```

[↑ Back to docs](sbgemm_h_docs.md)

### `driver`

```

    MlasSBGemmOperation is the shared kernel driver.

```

[↑ Back to docs](sbgemm_h_docs.md)


## E

### `Expand`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `each`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `else`

```
        }
    } else {
        while (StrideN > 16 && StrideN / 2 >= N) {
```

[↑ Back to docs](sbgemm_h_docs.md)

### `endif`

```
    exit(1);
#endif
}
```

[↑ Back to docs](sbgemm_h_docs.md)

### `exit`

```
    std::cerr << "SBGemm Kernel is supported only on ARM64 platform.";
    exit(1);
#endif
```

[↑ Back to docs](sbgemm_h_docs.md)

### `expand`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `extern`

```

extern const MLAS_SBGEMM_DISPATCH MlasSBGemmDispatchNeon;

```

[↑ Back to docs](sbgemm_h_docs.md)


## F

### `Find`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](sbgemm_h_docs.md)

### `float`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `following`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
```

[↑ Back to docs](sbgemm_h_docs.md)

### `for`

```
/**
 * @brief Define the default striding parameters for
 *        the bfloat16 precision gemm operation
```

[↑ Back to docs](sbgemm_h_docs.md)

### `fp32`

```
/**
 * @brief Convert fp32 matrix B to bf16 and pack the data
 *
```

[↑ Back to docs](sbgemm_h_docs.md)

### `function`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `functions`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)


## G

### `GEMM`

```
    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).

```

[↑ Back to docs](sbgemm_h_docs.md)

### `GemmIdx`

```
        ThreadPool, ThreadsPerGemm * static_cast<ptrdiff_t>(BatchN), [=](ptrdiff_t tid) {
            ptrdiff_t GemmIdx = tid / ThreadsPerGemm;
      ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `GetMlasPlatform`

```

    if (Complexity < double(MLAS_SBGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `gemm`

```

    sbgemm.h

```

[↑ Back to docs](sbgemm_h_docs.md)

### `get`

```
    MlasThreadedBufAlloc(packBSize);
    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelB = reinterpret_cast<bfloat16_t*>(p);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sbgemm_h_docs.md)


## H

### `HalfGemm`

```
struct MLAS_SBGEMM_DISPATCH {
    MLAS_SBGEMM_OPERATION* Operation;                      /**< HalfGemm driver */
    MLAS_SBGEMM_CONVERTPACKB_ROUTINE*...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Hardware`

```
/**
 * @brief Hardware dependent dispatch for half precision GEMM
 */
```

[↑ Back to docs](sbgemm_h_docs.md)

### `half`

```
/**
 * @brief Hardware dependent dispatch for half precision GEMM
 */
```

[↑ Back to docs](sbgemm_h_docs.md)

### `hold`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `how`

```
 * @brief leading dimension of the packed B buffer
 *        Related to how B is packed
 * @tparam KernelType
```

[↑ Back to docs](sbgemm_h_docs.md)


## I

### `Inc`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `implement`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `include`

```

#include <cassert>
#include <cstdlib>
```

[↑ Back to docs](sbgemm_h_docs.md)

### `input`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `involving`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `its`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_h_docs.md)


## J

### `just`

```
{
    // By default the packed buffer is just a row major
    // K row by N column buffer
```

[↑ Back to docs](sbgemm_h_docs.md)


## K

### `Kernel`

```
       MlasSBGemmPackedBLeadingDim
       MlasSBGemmKernel

```

[↑ Back to docs](sbgemm_h_docs.md)

### `KernelMaxM`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `KernelType`

```
 *
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
```

[↑ Back to docs](sbgemm_h_docs.md)

### `kernel`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
```

[↑ Back to docs](sbgemm_h_docs.md)


## L

### `Leading`

```
       MlasSBGemmPackedBOffset
       MlasSBGemmPackedBLeadingDim
       MlasSBGemmKernel
```

[↑ Back to docs](sbgemm_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `lda`

```
void
MlasSBGemmKernel(const size_t CountM, const size_t CountN, const size_t CountK, const float* A, const size_t lda, const bfloat16_t* B, float* C, ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ldb`

```
 * @param[in]  B         Address of source matrix B in fp32
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ldc`

```
void
MlasSBGemmKernel(const size_t CountM, const size_t CountN, const size_t CountK, const float* A, const size_t lda, const bfloat16_t* B, float* C, ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `leading`

```
/**
 * @brief leading dimension of the packed B buffer
 *        Related to how B is packed
```

[↑ Back to docs](sbgemm_h_docs.md)

### `local`

```
            //
            // Copy a panel of matrix B to a local packed buffer.
            //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `location`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](sbgemm_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLASCALL`

```

size_t MLASCALL
MlasSBGemmPackBSize(size_t N, size_t K)
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_FORCEINLINE`

```
template <typename KernelType>
MLAS_FORCEINLINE const bfloat16_t*
MlasSBGemmPackedBOffset(
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SBGEMM_CONVERTPACKB_ROUTINE`

```

typedef void(MLAS_SBGEMM_CONVERTPACKB_ROUTINE)(
    bfloat16_t* D, const float* B, size_t ldb, size_t CountN, size_t CountK
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SBGEMM_DATA_PARAMS`

```
void
MlasSBGemmOperation(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, const MLAS_SBGEMM...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SBGEMM_DISPATCH`

```
 */
struct MLAS_SBGEMM_DISPATCH {
    MLAS_SBGEMM_OPERATION* Operation;                      /**< HalfGemm driver */
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SBGEMM_OPERATION`

```
//
typedef void(MLAS_SBGEMM_OPERATION)(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, con...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SBGEMM_POSTPROCESSOR`

```
        if (PostProcessor != nullptr) {
            ((MLAS_SBGEMM_POSTPROCESSOR*)PostProcessor)
                ->Process(C + n, M, SliceStartN, M, Co...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SBGEMM_STRIDES`

```
        size_t PackedN;          Packed alignment on the n dim (power of 2)
        MLAS_SBGEMM_STRIDES Strides{128, 128, 256};
--*/
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SBGEMM_THREAD_COMPLEXITY`

```

    if (Complexity < double(MLAS_SBGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SGEMM_STRIDEN_THREAD_ALIGN`

```
    const size_t BlockedN =
        (N + MLAS_SGEMM_STRIDEN_THREAD_ALIGN - 1) / MLAS_SGEMM_STRIDEN_THREAD_ALIGN;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_SGEMM_THREAD_COMPLEXITY`

```
    if (Complexity < double(MLAS_SBGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_TARGET_ARM64`

```
{
#if defined(MLAS_TARGET_ARM64)
    return &MlasSBGemmDispatchNeon;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_THREADPOOL`

```
void MLASCALL
MlasSBGemmBatch(const size_t M, const size_t N, const size_t K, const size_t BatchN, const MLAS_SBGEMM_DATA_PARAMS* Data, MLAS_THREADPOO...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
    // K row by N column buffer
    MLAS_UNREFERENCED_PARAMETER(DimK);
    return PackedB + StartK * DimN + StartN;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Max`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MaximumThreadCount`

```

    if (Complexity < double(MLAS_SBGEMM_THREAD_COMPLEXITY * GetMlasPlatform().MaximumThreadCount)) {
        TargetThreadCount = ptrdiff_t(Complexity...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasGetPreferredBufferAlignment`

```
    const size_t BytesRequired = AlignedN * AlignedK * sizeof(bfloat16_t) + padding;
    const size_t BufferAlignment = MlasGetPreferredBufferAlignmen...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasPartitionWork`

```

    MlasPartitionWork(ThreadIdM, ThreadCountM, M, &RangeStartM, &RangeCountM);

```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmBatch`

```
void MLASCALL
MlasSBGemmBatch(const size_t M, const size_t N, const size_t K, const size_t BatchN, const MLAS_SBGEMM_DATA_PARAMS* Data, MLAS_THREADPOO...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmConvertPackB`

```
    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
       MlasSBGemmPackedBOffset
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmDispatchNeon`

```

extern const MLAS_SBGEMM_DISPATCH MlasSBGemmDispatchNeon;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmGetDispatch`

```
const MLAS_SBGEMM_DISPATCH*
MlasSBGemmGetDispatch()
{
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmKernel`

```
       MlasSBGemmPackedBLeadingDim
       MlasSBGemmKernel

```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmNonPackedOperation`

```
void
MlasSBGemmNonPackedOperation(size_t M, size_t N, size_t K, const float* A, size_t lda, const float* B, size_t ldb, float* C, size_t ldc, const fl...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmOperation`

```

    MlasSBGemmOperation is the shared kernel driver.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmPackBSize`

```
size_t MLASCALL
MlasSBGemmPackBSize(size_t N, size_t K)
{
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmPackedBLeadingDim`

```
       MlasSBGemmPackedBOffset
       MlasSBGemmPackedBLeadingDim
       MlasSBGemmKernel
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmPackedBOffset`

```
       MlasSBGemmConvertPackB
       MlasSBGemmPackedBOffset
       MlasSBGemmPackedBLeadingDim
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasSBGemmPackedOperation`

```
MLAS_FORCEINLINE void
MlasSBGemmPackedOperation(size_t M, size_t RangeStartN, size_t RangeCountN, size_t AlignedN, size_t K, const float* A, size_t ld...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasThreadedBufAlloc`

```
    constexpr size_t packBSize = UpAlignSize(Strides.N * Strides.K * sizeof(bfloat16_t));
    MlasThreadedBufAlloc(packBSize);
    uint8_t* p = Thread...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(
        ThreadPool, ThreadsPerGemm * static_cast<ptrdiff_t>(BatchN), [=](ptrdiff_t tid) {
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sbgemm_h_docs.md)

### `major`

```
{
    // By default the packed buffer is just a row major
    // K row by N column buffer
```

[↑ Back to docs](sbgemm_h_docs.md)

### `matrices`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `matrix`

```
    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).

```

[↑ Back to docs](sbgemm_h_docs.md)

### `min`

```
        const size_t SliceStartN = RangeStartN + n;
        CountN = std::min(RangeCountN - n, PackedStrideN);

```

[↑ Back to docs](sbgemm_h_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](sbgemm_h_docs.md)

### `module`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `multiple`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `multiply`

```
    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).

```

[↑ Back to docs](sbgemm_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sbgemm_h_docs.md)

### `need`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
```

[↑ Back to docs](sbgemm_h_docs.md)

### `needs`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;     ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `new`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
```

[↑ Back to docs](sbgemm_h_docs.md)

### `nullptr`

```
            float* c = C + n;
            const float* pbias = ((nullptr == Bias) ? nullptr : Bias + RangeStartN + n);
            MlasSBGemmKernel<Ke...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `number`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)


## O

### `Operation`

```

    MlasSBGemmOperation is the shared kernel driver.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `OutputProcessor`

```
            RangeCountM, RangeStartN, RangeCountN, BlockedN * MLAS_SGEMM_STRIDEN_THREAD_ALIGN, K, A,
            lda, DataParams->B, C, ldc, bias, (vo...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `okay`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](sbgemm_h_docs.md)

### `only`

```
#else
    std::cerr << "SBGemm Kernel is supported only on ARM64 platform.";
    exit(1);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `operation`

```
    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).

```

[↑ Back to docs](sbgemm_h_docs.md)

### `operations`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `out`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B in fp32
```

[↑ Back to docs](sbgemm_h_docs.md)


## P

### `PackNeeded`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;     ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Packed`

```
       MlasSBGemmConvertPackB
       MlasSBGemmPackedBOffset
       MlasSBGemmPackedBLeadingDim
```

[↑ Back to docs](sbgemm_h_docs.md)

### `PackedB`

```
       MlasSBGemmConvertPackB
       MlasSBGemmPackedBOffset
       MlasSBGemmPackedBLeadingDim
```

[↑ Back to docs](sbgemm_h_docs.md)

### `PackedK`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `PackedN`

```
        size_t PackedK;          Packed alignment on the K dim (power of 2)
        size_t PackedN;          Packed alignment on the n dim (power of 2...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `PackedStrideK`

```
    size_t PackedStrideN = Strides.N;
    size_t PackedStrideK = Strides.K;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `PackedStrideN`

```
    constexpr MLAS_SBGEMM_STRIDES Strides = KernelType::Strides;
    size_t PackedStrideN = Strides.N;
    size_t PackedStrideK = Strides.K;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `PanelB`

```
    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelB = reinterpret_cast<bfloat16_t*>(p);

```

[↑ Back to docs](sbgemm_h_docs.md)

### `Partition`

```
    //
    // Partition the operation along the M dimension.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `PostProcessor`

```
MLAS_FORCEINLINE void
MlasSBGemmPackedOperation(size_t M, size_t RangeStartN, size_t RangeCountN, size_t AlignedN, size_t K, const float* A, size_t ld...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Process`

```
MLAS_FORCEINLINE void
MlasSBGemmPackedOperation(size_t M, size_t RangeStartN, size_t RangeCountN, size_t AlignedN, size_t K, const float* A, size_t ld...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `pack`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;     ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `packed`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;     ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `packing`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B in fp32
```

[↑ Back to docs](sbgemm_h_docs.md)

### `padding`

```

    const auto padding = dispatch->BufOverRead;
    const auto PackedK = dispatch->PackedK;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `panel`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `param`

```
/**
 * @brief Define the default striding parameters for
 *        the bfloat16 precision gemm operation
```

[↑ Back to docs](sbgemm_h_docs.md)

### `parameters`

```
/**
 * @brief Define the default striding parameters for
 *        the bfloat16 precision gemm operation
```

[↑ Back to docs](sbgemm_h_docs.md)

### `partition`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `partitioned`

```
    //
    // Dispatch the partitioned operation.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `path`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `pbias`

```
            float* c = C + n;
            const float* pbias = ((nullptr == Bias) ? nullptr : Bias + RangeStartN + n);
            MlasSBGemmKernel<Ke...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `platform`

```
#else
    std::cerr << "SBGemm Kernel is supported only on ARM64 platform.";
    exit(1);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `power`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](sbgemm_h_docs.md)

### `precision`

```
    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).

```

[↑ Back to docs](sbgemm_h_docs.md)

### `process`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ptrdiff_t`

```
void
MlasSBGemmOperation(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, const MLAS_SBGEMM...
```

[↑ Back to docs](sbgemm_h_docs.md)


## R

### `RangeCountM`

```
    size_t RangeStartM;
    size_t RangeCountM;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `RangeCountN`

```
MLAS_FORCEINLINE void
MlasSBGemmPackedOperation(size_t M, size_t RangeStartN, size_t RangeCountN, size_t AlignedN, size_t K, const float* A, size_t ld...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `RangeStartM`

```
    //
    size_t RangeStartM;
    size_t RangeCountM;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `RangeStartN`

```
MLAS_FORCEINLINE void
MlasSBGemmPackedOperation(size_t M, size_t RangeStartN, size_t RangeCountN, size_t AlignedN, size_t K, const float* A, size_t ld...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Related`

```
 * @brief leading dimension of the packed B buffer
 *        Related to how B is packed
 * @tparam KernelType
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Reserved`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `Rights`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `reinterpret_cast`

```
    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelB = reinterpret_cast<bfloat16_t*>(p);

```

[↑ Back to docs](sbgemm_h_docs.md)

### `requests`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `required`

```
    //
    // Compute the number of bytes required to hold the packed buffer.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `return`

```
 * @param StartK
 * @return  Address of PackedB[StartK, StartN]
 */
```

[↑ Back to docs](sbgemm_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `row`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `rows`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `run`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sbgemm_h_docs.md)


## S

### `SBGEMM`

```
    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).

```

[↑ Back to docs](sbgemm_h_docs.md)

### `SBGemm`

```
    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
       MlasSBGemmPackedBOffset
```

[↑ Back to docs](sbgemm_h_docs.md)

### `SGEMM`

```
    const size_t BlockedN =
        (N + MLAS_SGEMM_STRIDEN_THREAD_ALIGN - 1) / MLAS_SGEMM_STRIDEN_THREAD_ALIGN;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `Segment`

```
    //
    // Segment the operation across multiple threads.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `SliceNStart`

```
            const float* pbias =
                ((nullptr == Bias) ? nullptr : Bias + n);  // TODO: check the SliceNStart

```

[↑ Back to docs](sbgemm_h_docs.md)

### `SliceStartN`

```
    for (size_t n = 0; n < RangeCountN; n += CountN) {
        const size_t SliceStartN = RangeStartN + n;
        CountN = std::min(RangeCountN - n, ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Small`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `StartK`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](sbgemm_h_docs.md)

### `StartN`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `StrideK`

```
    size_t PackedStrideN = Strides.N;
    size_t PackedStrideK = Strides.K;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `StrideM`

```
    size_t PackedN;
    size_t StrideM;
    size_t BufOverRead;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `StrideN`

```
    constexpr MLAS_SBGEMM_STRIDES Strides = KernelType::Strides;
    size_t PackedStrideN = Strides.N;
    size_t PackedStrideK = Strides.K;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Strides`

```
        size_t PackedN;          Packed alignment on the n dim (power of 2)
        MLAS_SBGEMM_STRIDES Strides{128, 128, 256};
--*/
```

[↑ Back to docs](sbgemm_h_docs.md)

### `sbgemm`

```

    sbgemm.h

```

[↑ Back to docs](sbgemm_h_docs.md)

### `segmented`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `set`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `shared`

```

    MlasSBGemmOperation is the shared kernel driver.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `should`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
```

[↑ Back to docs](sbgemm_h_docs.md)

### `single`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `size_t`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `sizeof`

```

    constexpr size_t packBSize = UpAlignSize(Strides.N * Strides.K * sizeof(bfloat16_t));
    MlasThreadedBufAlloc(packBSize);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `skinny`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `slice`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `slices`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `small`

```
    //
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `source`

```
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B in fp32
 * @param[in]  ldb       Leading dimens...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `specialized`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasSBGemmConvertPackB
```

[↑ Back to docs](sbgemm_h_docs.md)

### `static_cast`

```
    MlasTrySimpleParallel(
        ThreadPool, ThreadsPerGemm * static_cast<ptrdiff_t>(BatchN), [=](ptrdiff_t tid) {
            ptrdiff_t GemmIdx = t...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `std`

```
#include <cassert>
#include <cstdlib>

```

[↑ Back to docs](sbgemm_h_docs.md)

### `step`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `stride`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `strides`

```
    //
    // Compute the strides to step through slices of the input matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `striding`

```
/**
 * @brief Define the default striding parameters for
 *        the bfloat16 precision gemm operation
```

[↑ Back to docs](sbgemm_h_docs.md)

### `struct`

```
 */
struct MLAS_SBGEMM_STRIDES {
    size_t M;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `structure`

```
//
// dispatch structure.
//
```

[↑ Back to docs](sbgemm_h_docs.md)

### `supported`

```
#else
    std::cerr << "SBGemm Kernel is supported only on ARM64 platform.";
    exit(1);
```

[↑ Back to docs](sbgemm_h_docs.md)


## T

### `TODO`

```
            const float* pbias =
                ((nullptr == Bias) ? nullptr : Bias + n);  // TODO: check the SliceNStart

```

[↑ Back to docs](sbgemm_h_docs.md)

### `TargetThreadCount`

```

    ptrdiff_t TargetThreadCount;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `This`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadCountM`

```
void
MlasSBGemmOperation(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, const MLAS_SBGEMM...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadCountN`

```
void
MlasSBGemmOperation(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, const MLAS_SBGEMM...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadId`

```
void
MlasSBGemmOperation(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, const MLAS_SBGEMM...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadIdM`

```
{
    const ptrdiff_t ThreadIdM = ThreadId / ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % ThreadCountN;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadIdN`

```
    const ptrdiff_t ThreadIdM = ThreadId / ThreadCountN;
    const ptrdiff_t ThreadIdN = ThreadId % ThreadCountN;

```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadIdx`

```
            ptrdiff_t GemmIdx = tid / ThreadsPerGemm;
            ptrdiff_t ThreadIdx = tid % ThreadsPerGemm;
            operation(ThreadCountM, Thre...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadPool`

```
void MLASCALL
MlasSBGemmBatch(const size_t M, const size_t N, const size_t K, const size_t BatchN, const MLAS_SBGEMM_DATA_PARAMS* Data, MLAS_THREADPOO...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadedBufHolder`

```
    MlasThreadedBufAlloc(packBSize);
    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelB = reinterpret_cast<bfloat16_t*>(p);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `ThreadsPerGemm`

```
    //
    ptrdiff_t ThreadsPerGemm = (TargetThreadCount + BatchN - 1) / BatchN;
    ptrdiff_t ThreadCountM;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `Total`

```
 * @param PackedB
 * @param DimN       Total columns of the packing buffer
 * @param DimK       Total rows of the packing buffer
```

[↑ Back to docs](sbgemm_h_docs.md)

### `target`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `template`

```

    This module defines the set of template functions to implement bfloat16
    precision matrix/matrix multiply operation (SBGEMM).
```

[↑ Back to docs](sbgemm_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `threaded`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `threads`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `through`

```
    //
    // Step through each slice of matrix B along the N dimension.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `tid`

```
    MlasTrySimpleParallel(
        ThreadPool, ThreadsPerGemm * static_cast<ptrdiff_t>(BatchN), [=](ptrdiff_t tid) {
            ptrdiff_t GemmIdx = t...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `tparam`

```
 *
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
```

[↑ Back to docs](sbgemm_h_docs.md)

### `transposing`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `type`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
```

[↑ Back to docs](sbgemm_h_docs.md)

### `typedef`

```
//
typedef void(MLAS_SBGEMM_OPERATION)(const ptrdiff_t ThreadCountM, const ptrdiff_t ThreadCountN, const size_t M, const size_t N, const size_t K, con...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `typename`

```
 */
template <typename KernelType>
void
```

[↑ Back to docs](sbgemm_h_docs.md)


## U

### `UpAlignSize`

```

    constexpr size_t packBSize = UpAlignSize(Strides.N * Strides.K * sizeof(bfloat16_t));
    MlasThreadedBufAlloc(packBSize);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `uint8_t`

```
    MlasThreadedBufAlloc(packBSize);
    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelB = reinterpret_cast<bfloat16_t*>(p);
```

[↑ Back to docs](sbgemm_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_h_docs.md)

### `used`

```
    // for better utilization of the B panel. Avoid changing the K stride if
    // the A panel needs to be used for transposing.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)

### `using`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `utilization`

```
    // Expand the N stride if K is small or expand the K stride if N is small
    // for better utilization of the B panel. Avoid changing the K strid...
```

[↑ Back to docs](sbgemm_h_docs.md)


## V

### `vectorized`

```
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        si...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `void`

```
template <typename KernelType>
void
MlasSBGemmConvertPackB(
```

[↑ Back to docs](sbgemm_h_docs.md)


## W

### `Whether`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether B needs to be packed
        size_t KernelMaxM;     ...
```

[↑ Back to docs](sbgemm_h_docs.md)

### `which`

```
    //
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
```

[↑ Back to docs](sbgemm_h_docs.md)

### `while`

```
    if (N >= K) {
        while (StrideK / 2 >= K) {
            StrideN *= 2;
```

[↑ Back to docs](sbgemm_h_docs.md)

### `works`

```
    // N.B. Currently, the operation is segmented as a 1D partition, which
    // works okay for operations involving skinny matrices.
    //
```

[↑ Back to docs](sbgemm_h_docs.md)


## Z

### `ZeroMode`

```
void
MlasSBGemmKernel(const size_t CountM, const size_t CountN, const size_t CountK, const float* A, const size_t lda, const bfloat16_t* B, float* C, ...
```

[↑ Back to docs](sbgemm_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
