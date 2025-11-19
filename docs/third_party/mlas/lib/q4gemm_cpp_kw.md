# Keywords Index: q4gemm.cpp

**Source:** `third_party/mlas/lib/q4gemm.cpp`
**Total Keywords:** 143

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `and`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `assumption`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `auto`

```
{
    auto* dispatch = GetMlasPlatform().Q8Q4GemmDispatch;
    dispatch->Quants[QType](Qblob, A, M, K, lda, ThreadPool);
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## B

### `BatchN`

```
    const size_t K,
    const size_t BatchN,
    const ParamBlockType* DataParams,
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `BlkQ4Sym128`

```
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK2>(M, K);
        case BlkQ4Sym128:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_B...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `BlkQ4Sym64`

```
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK1>(M, K);
        case BlkQ4Sym64:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BL...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `BlkQ4Zp8`

```
    switch (QType) {
        case BlkQ4Zp8:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK1>(M, K);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `BlockedM`

```

        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `blk_i`

```
        const auto gemm_i = tid / ThreadsPerGemm;
        const auto blk_i = tid % ThreadsPerGemm;
        auto Data = &DataParams[gemm_i];
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## C

### `Complexity`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Compute`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `can`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `case`

```
    switch (QType) {
        case BlkQ4Zp8:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK1>(M, K);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `compressed`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `const`

```
    void* Qblob,
    const float* A,
    size_t M,
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `constexpr`

```

    if constexpr (std::is_same_v<ParamBlockType, MLAS_Q4_GEMM_DATA_PARAMS>)
    {
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `cpp`

```

    q4gemm.cpp

```

[↑ Back to docs](q4gemm_cpp_docs.md)


## D

### `Data`

```
    const size_t BatchN,
    const ParamBlockType* DataParams,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `DataParams`

```
    const size_t BatchN,
    const ParamBlockType* DataParams,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `default`

```
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK4>(M, K);
        default:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK0>(M, K...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `dispatch`

```
{
    auto* dispatch = GetMlasPlatform().Q8Q4GemmDispatch;
    dispatch->Quants[QType](Qblob, A, M, K, lda, ThreadPool);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `double`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](q4gemm_cpp_docs.md)


## E

### `else`

```
    }
    else {
        operation = GetMlasPlatform().Q8Q4GemmDispatch->Operations[QType];
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## F

### `FpQ4GemmDispatch`

```
    {
        operation = GetMlasPlatform().FpQ4GemmDispatch->Operations[QType];
    }
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `float`

```
    void* Qblob,
    const float* A,
    size_t M,
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `for`

```
{
    if (GetMlasPlatform().Q8Q4GemmDispatch == nullptr) {
        return 0;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `fp32`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## G

### `GEMM`

```
{
    //const MLAS_Q4GEMM_DISPATCH* dispatch = MlasQ4GemmGetDispatch();
    //MLAS_Q4GEMM_OPERATION* operation = dispatch->Operation;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `GetMlasPlatform`

```
{
    if (GetMlasPlatform().Q8Q4GemmDispatch == nullptr) {
        return 0;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `gemm_i`

```
    if (ThreadPool == nullptr) {
        for (size_t gemm_i = 0; gemm_i < BatchN; gemm_i++) {
            auto Data = &DataParams[gemm_i];
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## H

### `hand`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## I

### `implements`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `include`

```

#include "q4gemm.h"

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `int`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `is_same_v`

```

    if constexpr (std::is_same_v<ParamBlockType, MLAS_Q4_GEMM_DATA_PARAMS>)
    {
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `lda`

```
    size_t K,
    size_t lda,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasQ80BlkQuantSize(MLAS_BLK_QUANT_TYPE QType, size_t M, size_t K)
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_BLK_QUANT_TYPE`

```
MLASCALL
MlasQ80BlkQuantSize(MLAS_BLK_QUANT_TYPE QType, size_t M, size_t K)
{
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<typename ParamBlockType>
MLAS_FORCEINLINE
void
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q4GEMM_DISPATCH`

```
{
    //const MLAS_Q4GEMM_DISPATCH* dispatch = MlasQ4GemmGetDispatch();
    //MLAS_Q4GEMM_OPERATION* operation = dispatch->Operation;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q4GEMM_OPERATION`

```
    //const MLAS_Q4GEMM_DISPATCH* dispatch = MlasQ4GemmGetDispatch();
    //MLAS_Q4GEMM_OPERATION* operation = dispatch->Operation;
    void (*operati...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q4TYPE_BLK0`

```
        default:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK0>(M, K);
    }
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q4TYPE_BLK1`

```
        case BlkQ4Zp8:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK1>(M, K);
        case BlkQ4Sym64:
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q4TYPE_BLK2`

```
        case BlkQ4Sym64:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK2>(M, K);
        case BlkQ4Sym128:
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q4TYPE_BLK4`

```
        case BlkQ4Sym128:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK4>(M, K);
        default:
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q4_GEMM_DATA_PARAMS`

```

    if constexpr (std::is_same_v<ParamBlockType, MLAS_Q4_GEMM_DATA_PARAMS>)
    {
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_Q8Q4_GEMM_DATA_PARAMS`

```
    const size_t BatchN,
    const MLAS_Q8Q4_GEMM_DATA_PARAMS* DataParams,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_QGEMM_STRIDEN_THREAD_ALIGN`

```
        if (max_nc < nc) {
            nc = std::min(nc, MlasDivRoundup(max_nc, MLAS_QGEMM_STRIDEN_THREAD_ALIGN) *
                                  M...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_QGEMM_THREAD_COMPLEXITY`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    size_t lda,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool) * 8;

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasDivRoundup`

```

        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool) * 8;

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasQ4GemmBatch`

```
void
MlasQ4GemmBatchDriver(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasQ4GemmBatchDriver`

```
void
MlasQ4GemmBatchDriver(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasQ4GemmGetDispatch`

```
{
    //const MLAS_Q4GEMM_DISPATCH* dispatch = MlasQ4GemmGetDispatch();
    //MLAS_Q4GEMM_OPERATION* operation = dispatch->Operation;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasQ80BlkQuant`

```
MLASCALL
MlasQ80BlkQuantSize(MLAS_BLK_QUANT_TYPE QType, size_t M, size_t K)
{
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasQ80BlkQuantSize`

```
MLASCALL
MlasQ80BlkQuantSize(MLAS_BLK_QUANT_TYPE QType, size_t M, size_t K)
{
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasQ80BlkQuantSizeImpl`

```
        case BlkQ4Zp8:
            return MlasQ80BlkQuantSizeImpl<MLAS_Q4TYPE_BLK1>(M, K);
        case BlkQ4Sym64:
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasQ8Q4GemmBatch`

```
MLASCALL
MlasQ8Q4GemmBatch(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(ThreadPool, ThreadsPerGemm * BatchN, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `matrix`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `max_nc`

```
        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
        if (ma...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `memory`

```
    tensor can be pre-packed and compressed using int-4 quantization to save
    memory.
--*/
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `min`

```
        if (max_nc < nc) {
            nc = std::min(nc, MlasDivRoundup(max_nc, MLAS_QGEMM_STRIDEN_THREAD_ALIGN) *
                                  M...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `module`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `more`

```
    if (ThreadsPerGemm > 1) {
        // more than one thread per GEMM

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `multiplication`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `nullptr`

```
{
    if (GetMlasPlatform().Q8Q4GemmDispatch == nullptr) {
        return 0;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `number`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## O

### `Operation`

```
    //const MLAS_Q4GEMM_DISPATCH* dispatch = MlasQ4GemmGetDispatch();
    //MLAS_Q4GEMM_OPERATION* operation = dispatch->Operation;
    void (*operati...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Operations`

```
    {
        operation = GetMlasPlatform().FpQ4GemmDispatch->Operations[QType];
    }
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `one`

```
    if (ThreadsPerGemm > 1) {
        // more than one thread per GEMM

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `operation`

```
    //const MLAS_Q4GEMM_DISPATCH* dispatch = MlasQ4GemmGetDispatch();
    //MLAS_Q4GEMM_OPERATION* operation = dispatch->Operation;
    void (*operati...
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## P

### `ParamBlockType`

```

template<typename ParamBlockType>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `packed`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `path`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `per`

```
    //const MLAS_Q4GEMM_DISPATCH* dispatch = MlasQ4GemmGetDispatch();
    //MLAS_Q4GEMM_OPERATION* operation = dispatch->Operation;
    void (*operati...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `pre`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `ptrdiff_t`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](q4gemm_cpp_docs.md)


## Q

### `Q8Q4GemmDispatch`

```
{
    if (GetMlasPlatform().Q8Q4GemmDispatch == nullptr) {
        return 0;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `QType`

```
MLASCALL
MlasQ80BlkQuantSize(MLAS_BLK_QUANT_TYPE QType, size_t M, size_t K)
{
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Qblob`

```
    MLAS_BLK_QUANT_TYPE QType,
    void* Qblob,
    const float* A,
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Quants`

```
    auto* dispatch = GetMlasPlatform().Q8Q4GemmDispatch;
    dispatch->Quants[QType](Qblob, A, M, K, lda, ThreadPool);
}
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `q4gemm`

```

    q4gemm.cpp

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `quantization`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## R

### `RangeCountM`

```
        const size_t RangeStartM = ThreadIdM * StrideM;
        const size_t RangeCountM = std::min(M - RangeStartM, (size_t)StrideM);

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `RangeCountN`

```
        const size_t RangeStartN = ThreadIdN * StrideN;
        const size_t RangeCountN = std::min(N - RangeStartN, (size_t)StrideN);

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `RangeStartM`

```

        const size_t RangeStartM = ThreadIdM * StrideM;
        const size_t RangeCountM = std::min(M - RangeStartM, (size_t)StrideM);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `RangeStartN`

```

        const size_t RangeStartN = ThreadIdN * StrideN;
        const size_t RangeCountN = std::min(N - RangeStartN, (size_t)StrideN);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `requests`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `return`

```
    if (GetMlasPlatform().Q8Q4GemmDispatch == nullptr) {
        return 0;
    }
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `run`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## S

### `SGEMM`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `Small`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `StrideM`

```

    constexpr size_t StrideM = 128;

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `StrideN`

```
    }
    const size_t StrideN = nc;

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `save`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `should`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `side`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `single`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `size_t`

```

size_t
MLASCALL
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `std`

```

    if constexpr (std::is_same_v<ParamBlockType, MLAS_Q4_GEMM_DATA_PARAMS>)
    {
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `switch`

```
    }
    switch (QType) {
        case BlkQ4Zp8:
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## T

### `TargetThreadCount`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `The`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `This`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `ThreadCountM`

```

    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `ThreadCountN`

```
    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
    ThreadsPerGemm = ThreadCou...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `ThreadIdM`

```
        const ptrdiff_t ThreadIdN = blk_i / ThreadCountM;
        const ptrdiff_t ThreadIdM = blk_i % ThreadCountM;

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `ThreadIdN`

```

        const ptrdiff_t ThreadIdN = blk_i / ThreadCountM;
        const ptrdiff_t ThreadIdM = blk_i % ThreadCountM;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `ThreadPool`

```
    size_t lda,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `ThreadsPerGemm`

```

    ptrdiff_t ThreadsPerGemm = TargetThreadCount / BatchN;
    if (ThreadsPerGemm < 1) {
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `target`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `template`

```

template<typename ParamBlockType>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `tensor`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `than`

```
    if (ThreadsPerGemm > 1) {
        // more than one thread per GEMM

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `thread`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `threaded`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `threads`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `tid`

```

    MlasTrySimpleParallel(ThreadPool, ThreadsPerGemm * BatchN, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `typename`

```

template<typename ParamBlockType>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `using`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## V

### `void`

```

void
MLASCALL
```

[↑ Back to docs](q4gemm_cpp_docs.md)


## W

### `weight`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_cpp_docs.md)

### `with`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
