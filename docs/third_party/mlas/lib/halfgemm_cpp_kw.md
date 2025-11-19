# Keywords Index: halfgemm.cpp

**Source:** `third_party/mlas/lib/halfgemm.cpp`
**Total Keywords:** 205

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Activation_`

```
        CvtHalf2Float(Output, CRow, CountN);
        MlasActivation(&Activation_, Output, nullptr, 1, CountN, ldc);
        CRow += ldc;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `AlignedBytesRequired`

```
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const size_t AlignedBytesRequired =
        (BytesRequired + BufferAlignment...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `AlignedK`

```
    }
    const size_t AlignedK = (K + PackedK - 1) & ~(PackedK - 1);
    const size_t BytesRequired = N * AlignedK * FP16_SIZE + padding;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `auto`

```
        for (size_t gemm_i = 0; gemm_i < BatchN; gemm_i++) {
            auto Data = &DataParams[gemm_i];
            operation(N, K, Data, 0, M, 0, N...
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## B

### `BatchN`

```
    const size_t K,
    const size_t BatchN,
    const MLAS_HALF_GEMM_DATA_PARAMS* DataParams,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Bias`

```
    size_t ldc,
    const _mlas_fp16_* Bias,
    const _mlas_fp16_* A,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `BlockedM`

```

        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `BufOverRead`

```
    const auto* dispatch = MlasHalfGemmGetDispatch();
    const auto padding = dispatch->BufOverRead;
    const auto PackedK = dispatch->PackededK;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `BufferAlignment`

```
    const size_t BytesRequired = N * AlignedK * FP16_SIZE + padding;
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const s...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `BytesRequired`

```
    const size_t AlignedK = (K + PackedK - 1) & ~(PackedK - 1);
    const size_t BytesRequired = N * AlignedK * FP16_SIZE + padding;
    const size_t ...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `blk_i`

```
        const auto gemm_i = tid / ThreadsPerGemm;
        const auto blk_i = tid % ThreadsPerGemm;
        auto Data = &DataParams[gemm_i];
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `bool`

```

bool MLASCALL
MlasFp16AccelerationSupported()
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `buf`

```

    float16x4_t buf;
    std::memcpy(&buf, src, len * sizeof(_mlas_fp16_));
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## C

### `CRow`

```
    float* Output = Output_;
    const auto* CRow = reinterpret_cast<const _mlas_fp16_*>(C);
    CRow += StartM * ldc + StartN;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Complexity`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Compute`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ConvertPackBRoutine`

```
    const auto* dispatch = MlasHalfGemmGetDispatch();
    dispatch->ConvertPackBRoutine((_mlas_fp16_*)PackedB, B, ldb, N, K);
}
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `CopyPackBRoutine`

```
    const auto PackedK = dispatch->PackededK;
    if (!float2half && dispatch->CopyPackBRoutine == nullptr) {
        // No packing routine provided
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK
)
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `CountM`

```

    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `CountN`

```
    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
    ThreadsPerGemm = ThreadCou...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `CvtHalf2Float`

```
void
CvtHalf2Float(
    float* dest,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `can`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
    static...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `const`

```
MlasHalfGemmBatch(
    const size_t M,
    const size_t N,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `constexpr`

```

    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `cpp`

```

    half gemm.cpp

```

[↑ Back to docs](halfgemm_cpp_docs.md)


## D

### `Data`

```
    const size_t BatchN,
    const MLAS_HALF_GEMM_DATA_PARAMS* DataParams,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `DataParams`

```
    const size_t BatchN,
    const MLAS_HALF_GEMM_DATA_PARAMS* DataParams,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Dummy`

```
//
// Dummy C++ implementation that runs very slowly
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `dest`

```
CvtHalf2Float(
    float* dest,
    const _mlas_fp16_* src,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `dispatch`

```
{
    const MLAS_HALFGEMM_DISPATCH* dispatch = MlasHalfGemmGetDispatch();
    MLAS_HALFGEMM_OPERATION* operation = dispatch->Operation;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `double`

```

    const double Complexity = double(M) * double(N) * double(K) * double(BatchN);

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `down`

```
            for (size_t k = 0; k < CountK; k++) {
                auto down = MLAS_Float2Half(MLAS_Half2Float(*a) * MLAS_Half2Float(*b) + sum);
      ...
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## E

### `else`

```
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasFp16VectorAcceleration();
#else
    return false;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `endif`

```
    return false;
#endif
}
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `exception`

```

#include <exception>

```

[↑ Back to docs](halfgemm_cpp_docs.md)


## F

### `FP16_SIZE`

```
    const size_t AlignedK = (K + PackedK - 1) & ~(PackedK - 1);
    const size_t BytesRequired = N * AlignedK * FP16_SIZE + padding;
    const size_t ...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `false`

```
#else
    return false;
#endif
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `float`

```
#include "mlasi.h"
#include "mlas_float16.h"

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `float16x4_t`

```
    while (len >= 4) {
        const auto* srcPtr = reinterpret_cast<const float16x4_t*>(src);
        auto* dstPtr = reinterpret_cast<float32x4_t*>(d...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `float2half`

```
    size_t K,
    bool float2half
    )
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `float32x4_t`

```
        const auto* srcPtr = reinterpret_cast<const float16x4_t*>(src);
        auto* dstPtr = reinterpret_cast<float32x4_t*>(dest);
        *dstPtr =...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `float64_t`

```
        auto wide = vreinterpretq_f64_f32(res);
        vst1q_lane_f64((float64_t*)dest, wide, 0);
        res = vreinterpretq_f32_f64(vdupq_laneq_f64...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `for`

```
    if (ThreadPool == nullptr) {
        for (size_t gemm_i = 0; gemm_i < BatchN; gemm_i++) {
            auto Data = &DataParams[gemm_i];
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `fp16`

```

    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## G

### `GEMM`

```
    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `GetCPUIDInfo`

```
#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasFp16VectorAcceleration();
#else
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `gemm`

```

    half gemm.cpp

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `gemm_i`

```
    if (ThreadPool == nullptr) {
        for (size_t gemm_i = 0; gemm_i < BatchN; gemm_i++) {
            auto Data = &DataParams[gemm_i];
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## H

### `HasFp16VectorAcceleration`

```
#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasFp16VectorAcceleration();
#else
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `half`

```

    half gemm.cpp

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `halfgemm`

```

#include "halfgemm.h"

```

[↑ Back to docs](halfgemm_cpp_docs.md)


## I

### `Implementations`

```
//
//  Post Processor Implementations
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ifdef`

```
{
#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasFp16VectorAcceleration();
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `implementation`

```
//
// Dummy C++ implementation that runs very slowly
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `implements`

```

    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "mlas_float16.h"
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## K

### `KernelMaxM`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
    static...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `kernel`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
    static...
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `lda`

```
    const float* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ldb`

```
    const MLAS_FP16* B,
    size_t ldb,
    void* PackedB
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc
    ) const
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `len`

```
    const _mlas_fp16_* src,
    size_t len
)
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLASCALL`

```

bool MLASCALL
MlasFp16AccelerationSupported()
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_CPUIDINFO`

```
#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasFp16VectorAcceleration();
#else
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_F16VEC_INTRINSICS_SUPPORTED`

```
{
#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasFp16VectorAcceleration();
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_FP16`

```
    size_t K,
    const MLAS_FP16* B,
    size_t ldb,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_Float2Half`

```
        for (size_t k = 0; k < CountK; k++) {
            *D++ = MLAS_Float2Half(*(A + m * lda + k));
        }
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_HALFGEMM_DISPATCH`

```
{
    const MLAS_HALFGEMM_DISPATCH* dispatch = MlasHalfGemmGetDispatch();
    MLAS_HALFGEMM_OPERATION* operation = dispatch->Operation;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_HALFGEMM_OPERATION`

```
    const MLAS_HALFGEMM_DISPATCH* dispatch = MlasHalfGemmGetDispatch();
    MLAS_HALFGEMM_OPERATION* operation = dispatch->Operation;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_HALF_GEMM_2FLOAT_PROCESSOR`

```
void
MLAS_HALF_GEMM_2FLOAT_PROCESSOR::Process(
    MLAS_FP16* C,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_HALF_GEMM_DATA_PARAMS`

```
    const size_t BatchN,
    const MLAS_HALF_GEMM_DATA_PARAMS* DataParams,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_HALF_GEMM_KERNEL_DEFAULT`

```

struct MLAS_HALF_GEMM_KERNEL_DEFAULT {

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_HALF_GEMM_STRIDES`

```

    static constexpr MLAS_HALF_GEMM_STRIDES Strides{8, 16, 32};
};
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_Half2Float`

```
    for (size_t i = 0; i < len; i++) {
        *dest++ = MLAS_Half2Float(*src++);
    }
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_QGEMM_STRIDEN_THREAD_ALIGN`

```
        if (max_nc < nc) {
            nc = std::min(nc, MlasDivRoundup(nc, max_nc * MLAS_QGEMM_STRIDEN_THREAD_ALIGN) *
                              ...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_QGEMM_THREAD_COMPLEXITY`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```
{
#ifdef MLAS_TARGET_ARM64
    while (len >= 4) {
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    const MLAS_HALF_GEMM_DATA_PARAMS* DataParams,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasActivation`

```
        CvtHalf2Float(Output, CRow, CountN);
        MlasActivation(&Activation_, Output, nullptr, 1, CountN, ldc);
        CRow += ldc;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasDivRoundup`

```

        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasFp16AccelerationSupported`

```
bool MLASCALL
MlasFp16AccelerationSupported()
{
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t MaximumThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasGetPreferredBufferAlignment`

```
    const size_t BytesRequired = N * AlignedK * FP16_SIZE + padding;
    const size_t BufferAlignment = MlasGetPreferredBufferAlignment();
    const s...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmBatch`

```
MLASCALL
MlasHalfGemmBatch(
    const size_t M,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmConvertPackA`

```
void
MlasHalfGemmConvertPackA<MLAS_HALF_GEMM_KERNEL_DEFAULT>(
    _mlas_fp16_* D,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmConvertPackB`

```
MLASCALL
MlasHalfGemmConvertPackB(
    size_t N,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmDispatchDefault`

```

const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchDefault = {
    MlasHalfGemmOperation<MLAS_HALF_GEMM_KERNEL_DEFAULT>,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmGetDispatch`

```
{
    const MLAS_HALFGEMM_DISPATCH* dispatch = MlasHalfGemmGetDispatch();
    MLAS_HALFGEMM_OPERATION* operation = dispatch->Operation;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmKernel`

```
void
MlasHalfGemmKernel<MLAS_HALF_GEMM_KERNEL_DEFAULT>(
    size_t CountM,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmOperation`

```
const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchDefault = {
    MlasHalfGemmOperation<MLAS_HALF_GEMM_KERNEL_DEFAULT>,
    nullptr,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmPackB`

```
MLASCALL
MlasHalfGemmPackBSize(
    size_t N,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasHalfGemmPackBSize`

```
MLASCALL
MlasHalfGemmPackBSize(
    size_t N,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(ThreadPool, ThreadsPerGemm * BatchN, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `matrix`

```

    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `max`

```
        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
        if (ma...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `max_nc`

```
        const size_t BlockedM = MlasDivRoundup(M, StrideM);
        const size_t max_nc = MlasDivRoundup(N * BlockedM, ThreadsPerGemm);
        if (ma...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `memcpy`

```
    float16x4_t buf;
    std::memcpy(&buf, src, len * sizeof(_mlas_fp16_));
    float32x4_t res = vcvt_f32_f16(buf);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `min`

```
        if (max_nc < nc) {
            nc = std::min(nc, MlasDivRoundup(nc, max_nc * MLAS_QGEMM_STRIDEN_THREAD_ALIGN) *
                              ...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `mlas_float16`

```
#include "mlasi.h"
#include "mlas_float16.h"

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "mlas_float16.h"
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `module`

```

    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `more`

```
    if ((size_t)MlasGetMaximumThreadCount(ThreadPool) > BatchN) {
        // more than one thread per GEMM

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `multiply`

```

    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `nullptr`

```

    if (ThreadPool == nullptr) {
        for (size_t gemm_i = 0; gemm_i < BatchN; gemm_i++) {
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `number`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## O

### `Operation`

```
    const MLAS_HALFGEMM_DISPATCH* dispatch = MlasHalfGemmGetDispatch();
    MLAS_HALFGEMM_OPERATION* operation = dispatch->Operation;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Output`

```
{
    float* Output = Output_;
    const auto* CRow = reinterpret_cast<const _mlas_fp16_*>(C);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Output_`

```
{
    float* Output = Output_;
    const auto* CRow = reinterpret_cast<const _mlas_fp16_*>(C);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `one`

```
    if ((size_t)MlasGetMaximumThreadCount(ThreadPool) > BatchN) {
        // more than one thread per GEMM

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `operation`

```
    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](halfgemm_cpp_docs.md)


## P

### `PackNeeded`

```

    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `PackedB`

```
    size_t ldb,
    void* PackedB
    )
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `PackedK`

```
    const auto padding = dispatch->BufOverRead;
    const auto PackedK = dispatch->PackededK;
    if (!float2half && dispatch->CopyPackBRoutine == nul...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `PackededK`

```
    const auto padding = dispatch->BufOverRead;
    const auto PackedK = dispatch->PackededK;
    if (!float2half && dispatch->CopyPackBRoutine == nul...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Post`

```
//
//  Post Processor Implementations
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Process`

```
//
//  Post Processor Implementations
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Processor`

```
//
//  Post Processor Implementations
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `packing`

```
    if (!float2half && dispatch->CopyPackBRoutine == nullptr) {
        // No packing routine provided
        return 0;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `padding`

```
    const auto* dispatch = MlasHalfGemmGetDispatch();
    const auto padding = dispatch->BufOverRead;
    const auto PackedK = dispatch->PackededK;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `path`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `per`

```
    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `precision`

```

    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `process`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
    static...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `provided`

```
    if (!float2half && dispatch->CopyPackBRoutine == nullptr) {
        // No packing routine provided
        return 0;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ptrdiff_t`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](halfgemm_cpp_docs.md)


## Q

### `QGEMM`

```
    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).

```

[↑ Back to docs](halfgemm_cpp_docs.md)


## R

### `RangeCountM`

```
        const size_t RangeStartM = ThreadIdM * StrideM;
        const size_t RangeCountM = std::min(M - RangeStartM, (size_t)StrideM);

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `RangeCountN`

```
        const size_t RangeStartN = ThreadIdN * StrideN;
        const size_t RangeCountN = std::min(N - RangeStartN, (size_t)StrideN);

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `RangeStartM`

```

        const size_t RangeStartM = ThreadIdM * StrideM;
        const size_t RangeCountM = std::min(M - RangeStartM, (size_t)StrideM);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `RangeStartN`

```

        const size_t RangeStartN = ThreadIdN * StrideN;
        const size_t RangeCountN = std::min(N - RangeStartN, (size_t)StrideN);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `RowStride_`

```
    CRow += StartM * ldc + StartN;
    Output += StartM * RowStride_ + StartN;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `reinterpret_cast`

```
    while (len >= 4) {
        const auto* srcPtr = reinterpret_cast<const float16x4_t*>(src);
        auto* dstPtr = reinterpret_cast<float32x4_t*>(d...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `requests`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `res`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `return`

```
#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasFp16VectorAcceleration();
#else
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `routine`

```
    if (!float2half && dispatch->CopyPackBRoutine == nullptr) {
        // No packing routine provided
        return 0;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `rows`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
    static...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `run`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `runs`

```
//
// Dummy C++ implementation that runs very slowly
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## S

### `SGEMM`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Small`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `StartM`

```

        const size_t RangeStartM = ThreadIdM * StrideM;
        const size_t RangeCountM = std::min(M - RangeStartM, (size_t)StrideM);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `StartN`

```

        const size_t RangeStartN = ThreadIdN * StrideN;
        const size_t RangeCountN = std::min(N - RangeStartN, (size_t)StrideN);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `StrideM`

```

    const size_t StrideM = dispatch->StrideM;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `StrideN`

```
    }
    const size_t StrideN = nc;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `Strides`

```

    static constexpr MLAS_HALF_GEMM_STRIDES Strides{8, 16, 32};
};
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `should`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `single`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `size_t`

```
MlasHalfGemmBatch(
    const size_t M,
    const size_t N,
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `sizeof`

```
    float16x4_t buf;
    std::memcpy(&buf, src, len * sizeof(_mlas_fp16_));
    float32x4_t res = vcvt_f32_f16(buf);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `slowly`

```
//
// Dummy C++ implementation that runs very slowly
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `src`

```
    float* dest,
    const _mlas_fp16_* src,
    size_t len
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `static`

```

    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `std`

```
        if (max_nc < nc) {
            nc = std::min(nc, MlasDivRoundup(nc, max_nc * MLAS_QGEMM_STRIDEN_THREAD_ALIGN) *
                              ...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `struct`

```

struct MLAS_HALF_GEMM_KERNEL_DEFAULT {

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `sum`

```

            float sum = Bias == nullptr ? 0.0f : MLAS_Half2Float(Bias[n]);
            if (!ZeroMode) {
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## T

### `TargetThreadCount`

```

    ptrdiff_t TargetThreadCount = ptrdiff_t(Complexity / double(MLAS_QGEMM_THREAD_COMPLEXITY)) + 1;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `This`

```

    This module implements the half precision (fp16) matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ThreadCountM`

```

    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ThreadCountN`

```
    const size_t ThreadCountM = MlasDivRoundup(M, StrideM);
    const size_t ThreadCountN = MlasDivRoundup(N, StrideN);
    ThreadsPerGemm = ThreadCou...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ThreadIdM`

```
        const ptrdiff_t ThreadIdN = blk_i / ThreadCountM;
        const ptrdiff_t ThreadIdM = blk_i % ThreadCountM;

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ThreadIdN`

```

        const ptrdiff_t ThreadIdN = blk_i / ThreadCountM;
        const ptrdiff_t ThreadIdM = blk_i % ThreadCountM;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ThreadPool`

```
    const MLAS_HALF_GEMM_DATA_PARAMS* DataParams,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `ThreadsPerGemm`

```

    ptrdiff_t ThreadsPerGemm = TargetThreadCount / BatchN;
    if (ThreadsPerGemm < 1) {
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `target`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `than`

```
    if ((size_t)MlasGetMaximumThreadCount(ThreadPool) > BatchN) {
        // more than one thread per GEMM

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `that`

```
//
// Dummy C++ implementation that runs very slowly
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `thread`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `threaded`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `threads`

```
    //
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single thre...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `tid`

```

    MlasTrySimpleParallel(ThreadPool, ThreadsPerGemm * BatchN, [&](ptrdiff_t tid) {
        const auto gemm_i = tid / ThreadsPerGemm;
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `using`

```
    // Compute the number of target threads given the complexity of the SGEMM
    // operation. Small requests should run using the single threaded pa...
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## V

### `vcvt_f32_f16`

```
        auto* dstPtr = reinterpret_cast<float32x4_t*>(dest);
        *dstPtr = vcvt_f32_f16(*srcPtr);
        src += 4;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `vdupq_laneq_f64`

```
        vst1q_lane_f64((float64_t*)dest, wide, 0);
        res = vreinterpretq_f32_f64(vdupq_laneq_f64(wide, 1));
        dest += 2;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `vectorized`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 128; // max # rows the vectorized kernel can process
    static...
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `very`

```
//
// Dummy C++ implementation that runs very slowly
//
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `void`

```

void
MLASCALL
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `vreinterpretq_f32_f64`

```
        vst1q_lane_f64((float64_t*)dest, wide, 0);
        res = vreinterpretq_f32_f64(vdupq_laneq_f64(wide, 1));
        dest += 2;
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `vreinterpretq_f64_f32`

```
    if ((len & 2) != 0) {
        auto wide = vreinterpretq_f64_f32(res);
        vst1q_lane_f64((float64_t*)dest, wide, 0);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `vst1q_lane_f32`

```
    if ((len & 1) != 0) {
        vst1q_lane_f32(dest, res, 0);
    }
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `vst1q_lane_f64`

```
        auto wide = vreinterpretq_f64_f32(res);
        vst1q_lane_f64((float64_t*)dest, wide, 0);
        res = vreinterpretq_f32_f64(vdupq_laneq_f64...
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## W

### `while`

```
#ifdef MLAS_TARGET_ARM64
    while (len >= 4) {
        const auto* srcPtr = reinterpret_cast<const float16x4_t*>(src);
```

[↑ Back to docs](halfgemm_cpp_docs.md)

### `wide`

```
    if ((len & 2) != 0) {
        auto wide = vreinterpretq_f64_f32(res);
        vst1q_lane_f64((float64_t*)dest, wide, 0);
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## Z

### `ZeroMode`

```
    size_t ldb,
    const bool ZeroMode)
{
```

[↑ Back to docs](halfgemm_cpp_docs.md)


## _

### `_mlas_fp16_`

```
    const auto* dispatch = MlasHalfGemmGetDispatch();
    dispatch->CopyPackBRoutine((_mlas_fp16_*)PackedB, (const _mlas_fp16_*)B, ldb, N, K);
}
```

[↑ Back to docs](halfgemm_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
