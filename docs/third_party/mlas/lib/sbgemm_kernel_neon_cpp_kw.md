# Keywords Index: sbgemm_kernel_neon.cpp

**Source:** `third_party/mlas/lib/sbgemm_kernel_neon.cpp`
**Total Keywords:** 203

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `AlignedN`

```

    const size_t AlignedN = (CountN + PackedN - 1) & ~(PackedN - 1);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Amazon`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `affiliates`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `alignment`

```
    contiguous for better locality inside the SBGEMM kernels. The remaining
    rows and columns are padded to 4 and 2 alignment.
*/
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `along`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `and`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `are`

```

    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `arm_neon`

```

#include "arm_neon.h"
#include "mlasi.h"
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `auto`

```
{
    const auto* dispatch = MlasSBGemmGetDispatch();
    if (dispatch == nullptr) return;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## B

### `Bias`

```
MLAS_FORCEINLINE void
MlasSBGemmKernel<MLAS_SBGEMM_KERNEL_NEON>(size_t CountM, size_t CountN, size_t CountK, const float* A, size_t lda, const bfloat1...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `b_inc`

```
            const float* b = B;
            size_t b_inc = 0;
            if ((CountN & 4) != 0) {
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `better`

```
    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
    ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `beyond`

```
    MLAS_SBGEMM_KERNEL_NEON::KernelMaxM,
    32  // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `bf16`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `bfloat16`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `bfloat16_t`

```
void
MlasSBGemmConvertCopyPackB(bfloat16_t* D, const float* B, size_t ldb, size_t CountN, size_t CountK)
{
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `bfloat16x8_t`

```

            bfloat16x8_t t0t1_l_4h = vcvtq_low_bf16_f32(t0_l);
            bfloat16x8_t t0t1_l_8h = vcvtq_high_bf16_f32(t0t1_l_4h, t1_l);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `blocks`

```
    //
    // Copy data from matrix B into the destination buffer 4x2 blocks at a
    // time.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `bool`

```
struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorize...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `break`

```
                        t2_h = MlasLoadFloat32x4(&b[ldb * 2 + 4]);
                        break;
                    case 2:
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `buffer`

```
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `bytes`

```
    MLAS_SBGEMM_KERNEL_NEON::KernelMaxM,
    32  // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## C

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `CountK`

```
void
MlasSBGemmConvertCopyPackB(bfloat16_t* D, const float* B, size_t ldb, size_t CountN, size_t CountK)
{
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `CountM`

```
MLAS_FORCEINLINE void
MlasSBGemmKernel<MLAS_SBGEMM_KERNEL_NEON>(size_t CountM, size_t CountN, size_t CountK, const float* A, size_t lda, const bfloat1...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `CountN`

```
void
MlasSBGemmConvertCopyPackB(bfloat16_t* D, const float* B, size_t ldb, size_t CountN, size_t CountK)
{
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `can`

```
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static c...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `case`

```
                switch (y) {
                    case 3:
                        t0_l = MlasLoadFloat32x4(&b[ldb * 0]);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `columns`

```
    contiguous for better locality inside the SBGEMM kernels. The remaining
    rows and columns are padded to 4 and 2 alignment.
*/
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `com`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `const`

```
struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorize...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `constexpr`

```
struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorize...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `contiguous`

```
    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
    ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `converts`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `copies`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `cpp`

```

    sbgemm_kernel_neon.cpp

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## D

### `data`

```
    //
    // Copy data from matrix B into the destination buffer 4x2 blocks at a
    // time.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `defined`

```

#if defined(__aarch64__) && defined(__linux__)

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `destination`

```
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `dimension`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `dispatch`

```
{
    const auto* dispatch = MlasSBGemmGetDispatch();
    if (dispatch == nullptr) return;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## E

### `each`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `elements`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `else`

```
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_BF16();
#else
    return false;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `end`

```
    return false;
#endif
}
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `endif`

```
    return false;
#endif
}
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## F

### `false`

```
#else
    return false;
#endif
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `float`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `float32x2_t`

```
            if ((CountN & 2) != 0) {
                float32x2_t t0 = {0x0, 0x0};
                float32x2_t t1 = {0x0, 0x0};
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `float32x2x2_t`

```

                float32x2x2_t z0 = vzip_f32(t0, t2);
                float32x2x2_t z1 = vzip_f32(t1, t3);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `float32x4_t`

```

                float32x4_t tt0 = vcombine_f32(o0.val[0], o0.val[1]);
                float32x4_t tt1 = vcombine_f32(o1.val[0], o1.val[1]);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `float32x4x2_t`

```

            float32x4x2_t z0_l = vzipq_f32(t0_l, t2_l);
            float32x4x2_t z1_l = vzipq_f32(t1_l, t3_l);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `for`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `fp32`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `from`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## G

### `GEMM`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `GetCPUIDInfo`

```
#if defined(MLAS_TARGET_ARM64)
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_BF16();
#else
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## H

### `HasArmNeon_BF16`

```
#if defined(MLAS_TARGET_ARM64)
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_BF16();
#else
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `handling`

```
    //
    // Special case the handling of the remaining columns less than 8 elements
    // wide.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## I

### `Inc`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `implements`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `include`

```

#include "arm_neon.h"
#include "mlasi.h"
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `inside`

```
    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
    ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `int`

```
    //
    // Copy data from matrix B into the destination buffer 4x2 blocks at a
    // time.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `into`

```
    //
    // Copy data from matrix B into the destination buffer 4x2 blocks at a
    // time.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `its`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## K

### `K_block_size`

```
    //
    size_t K_block_size;
    constexpr MLAS_SBGEMM_STRIDES Strides = KernelType::Strides;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `KernelMaxM`

```
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static c...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `KernelType`

```

template <typename KernelType>
void
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `kernel`

```

    sbgemm_kernel_neon.cpp

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `kernels`

```
    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
    ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `lda`

```
MLAS_FORCEINLINE void
MlasSBGemmKernel<MLAS_SBGEMM_KERNEL_NEON>(size_t CountM, size_t CountN, size_t CountK, const float* A, size_t lda, const bfloat1...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `ldb`

```
void
MlasSBGemmConvertCopyPackB(bfloat16_t* D, const float* B, size_t ldb, size_t CountN, size_t CountK)
{
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `ldc`

```
MLAS_FORCEINLINE void
MlasSBGemmKernel<MLAS_SBGEMM_KERNEL_NEON>(size_t CountM, size_t CountN, size_t CountK, const float* A, size_t lda, const bfloat1...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `less`

```
    //
    // Special case the handling of the remaining columns less than 8 elements
    // wide.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `locality`

```
    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
    ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLASCALL`

```

bool MLASCALL
MlasBf16AccelerationSupported()
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_CPUIDINFO`

```
#if defined(MLAS_TARGET_ARM64)
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_BF16();
#else
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
        while (y > 0) {
            MLAS_FLOAT32X4 t0_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t0_h = MlasZeroFloat32x4();
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
*/
MLAS_FORCEINLINE
void
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_SBGEMM_DISPATCH`

```

const MLAS_SBGEMM_DISPATCH MlasSBGemmDispatchNeon = {
    MlasSBGemmOperation<MLAS_SBGEMM_KERNEL_NEON>,
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_SBGEMM_KERNEL_NEON`

```

struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_SBGEMM_STRIDES`

```
    static constexpr size_t PackedN = MLAS_SGEMM_STRIDEN_THREAD_ALIGN;
    static constexpr MLAS_SBGEMM_STRIDES Strides{128, 128, 256};  // M:N:K
};
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_SGEMM_STRIDEN_THREAD_ALIGN`

```
    static constexpr size_t PackedK = 4;
    static constexpr size_t PackedN = MLAS_SGEMM_STRIDEN_THREAD_ALIGN;
    static constexpr MLAS_SBGEMM_STRID...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```
{
#if defined(MLAS_TARGET_ARM64)
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_BF16();
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasBf16AccelerationSupported`

```
bool MLASCALL
MlasBf16AccelerationSupported()
{
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasLoadFloat32x4`

```
            if (y >= 4) {
                t0_l = MlasLoadFloat32x4(&b[ldb * 0]);
                t0_h = MlasLoadFloat32x4(&b[ldb * 0 + 4]);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSBGemmConvertCopyPackB`

```
void
MlasSBGemmConvertCopyPackB(bfloat16_t* D, const float* B, size_t ldb, size_t CountN, size_t CountK)
{
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSBGemmConvertPackB`

```
void
MlasSBGemmConvertPackB(
    bfloat16_t* PackedB, const float* B, size_t ldb, size_t CountN, size_t CountK
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSBGemmDispatchNeon`

```

const MLAS_SBGEMM_DISPATCH MlasSBGemmDispatchNeon = {
    MlasSBGemmOperation<MLAS_SBGEMM_KERNEL_NEON>,
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSBGemmGetDispatch`

```
{
    const auto* dispatch = MlasSBGemmGetDispatch();
    if (dispatch == nullptr) return;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSBGemmKernel`

```
MLAS_FORCEINLINE void
MlasSBGemmKernel<MLAS_SBGEMM_KERNEL_NEON>(size_t CountM, size_t CountN, size_t CountK, const float* A, size_t lda, const bfloat1...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSBGemmOperation`

```
const MLAS_SBGEMM_DISPATCH MlasSBGemmDispatchNeon = {
    MlasSBGemmOperation<MLAS_SBGEMM_KERNEL_NEON>,
    MlasSBGemmConvertPackB<MLAS_SBGEMM_KERNEL_...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSbgemmKernelAdd`

```
        } else {
            RowsHandled = MlasSbgemmKernelAdd(A, B, C, CountK, CountM, CountN, lda, ldc, Bias);
        }
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasSbgemmKernelZero`

```
        if (ZeroMode) {
            RowsHandled = MlasSbgemmKernelZero(A, B, C, CountK, CountM, CountN, lda, ldc, Bias);
        } else {
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `MlasZeroFloat32x4`

```
        while (y > 0) {
            MLAS_FLOAT32X4 t0_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t0_h = MlasZeroFloat32x4();
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `matrix`

```
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `max`

```
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static c...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `may`

```
    MLAS_SBGEMM_KERNEL_NEON::KernelMaxM,
    32  // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `min`

```
    for (size_t k = 0; k < CountK; k += K_block_size) {
        K_block_size = std::min(CountK - k, Strides.K);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `mlasi`

```
#include "arm_neon.h"
#include "mlasi.h"
#include "sbgemm.h"
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `module`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `neon`

```

    sbgemm_kernel_neon.cpp

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `nullptr`

```
    const auto* dispatch = MlasSBGemmGetDispatch();
    if (dispatch == nullptr) return;

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## O

### `o0_h`

```
            float32x4x2_t z1_h = vzipq_f32(t1_h, t3_h);
            float32x4x2_t o0_h = vzipq_f32(z0_h.val[0], z1_h.val[0]);
            float32x4x2_...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `o0_l`

```
            float32x4x2_t z1_l = vzipq_f32(t1_l, t3_l);
            float32x4x2_t o0_l = vzipq_f32(z0_l.val[0], z1_l.val[0]);
            float32x4x2_...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `o1_h`

```
            float32x4x2_t o0_h = vzipq_f32(z0_h.val[0], z1_h.val[0]);
            float32x4x2_t o1_h = vzipq_f32(z0_h.val[1], z1_h.val[1]);
          ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `o1_l`

```
            float32x4x2_t o0_l = vzipq_f32(z0_l.val[0], z1_l.val[0]);
            float32x4x2_t o1_l = vzipq_f32(z0_l.val[1], z1_l.val[1]);
          ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## P

### `PackNeeded`

```
struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorize...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `PackedB`

```
MlasSBGemmConvertPackB(
    bfloat16_t* PackedB, const float* B, size_t ldb, size_t CountN, size_t CountK
)
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `PackedK`

```
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static constexpr size_t PackedK = 4;
    static const...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `PackedN`

```
    static constexpr size_t PackedK = 4;
    static constexpr size_t PackedN = MLAS_SGEMM_STRIDEN_THREAD_ALIGN;
    static constexpr MLAS_SBGEMM_STRID...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `packed`

```
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `padded`

```
    contiguous for better locality inside the SBGEMM kernels. The remaining
    rows and columns are padded to 4 and 2 alignment.
*/
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `physically`

```

    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `precision`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `process`

```
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static c...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## R

### `Reserved`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Rights`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `RowsHandled`

```
    while (CountM > 0) {
        size_t RowsHandled;
        if (ZeroMode) {
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `read`

```
    MLAS_SBGEMM_KERNEL_NEON::KernelMaxM,
    32  // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `remaining`

```
    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
    ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `return`

```
#if defined(MLAS_TARGET_ARM64)
    return MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_BF16();
#else
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `routine`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `rows`

```
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static c...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## S

### `SBGEMM`

```

struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Special`

```
    //
    // Special case the handling of the remaining columns less than 8 elements
    // wide.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedN = MLAS_SGEMM_STRIDEN_THREAD_ALIGN;
    static constexpr MLAS_SBGEMM_STRIDES Strides{128, 128, 256};  // M:N:K
};
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `sbgemm`

```

    sbgemm_kernel_neon.cpp

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `sbgemm_kernel_neon`

```

    sbgemm_kernel_neon.cpp

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `size_t`

```
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static c...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `slice`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `source`

```
/*
    This routine converts fp32 to bf16 and copies elements from the source
     matrix to the destination packed buffer.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `static`

```
struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorize...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `static_cast`

```
        const float* b = B;
        int y = static_cast<int>(CountK);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `std`

```
    for (size_t k = 0; k < CountK; k += K_block_size) {
        K_block_size = std::min(CountK - k, Strides.K);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `struct`

```

struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `switch`

```
            } else {
                switch (y) {
                    case 3:
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## T

### `The`

```
    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
    ...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `This`

```

    This module implements bfloat16 precision GEMM kernel for neon.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0_h`

```
            MLAS_FLOAT32X4 t0_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t0_h = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t1_l = MlasZe...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0_l`

```
        while (y > 0) {
            MLAS_FLOAT32X4 t0_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t0_h = MlasZeroFloat32x4();
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0t1_4h`

```

                bfloat16x8_t t0t1_4h = vcvtq_low_bf16_f32(t0);
                bfloat16x8_t t0t1_8h = vcvtq_high_bf16_f32(t0t1_4h, t1);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0t1_8h`

```
                bfloat16x8_t t0t1_4h = vcvtq_low_bf16_f32(t0);
                bfloat16x8_t t0t1_8h = vcvtq_high_bf16_f32(t0t1_4h, t1);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0t1_h_4h`

```

            bfloat16x8_t t0t1_h_4h = vcvtq_low_bf16_f32(t0_h);
            bfloat16x8_t t0t1_h_8h = vcvtq_high_bf16_f32(t0t1_h_4h, t1_h);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0t1_h_8h`

```
            bfloat16x8_t t0t1_h_4h = vcvtq_low_bf16_f32(t0_h);
            bfloat16x8_t t0t1_h_8h = vcvtq_high_bf16_f32(t0t1_h_4h, t1_h);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0t1_l_4h`

```

            bfloat16x8_t t0t1_l_4h = vcvtq_low_bf16_f32(t0_l);
            bfloat16x8_t t0t1_l_8h = vcvtq_high_bf16_f32(t0t1_l_4h, t1_l);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t0t1_l_8h`

```
            bfloat16x8_t t0t1_l_4h = vcvtq_low_bf16_f32(t0_l);
            bfloat16x8_t t0t1_l_8h = vcvtq_high_bf16_f32(t0t1_l_4h, t1_l);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t1_h`

```
            MLAS_FLOAT32X4 t1_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t1_h = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t2_l = MlasZe...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t1_l`

```
            MLAS_FLOAT32X4 t0_h = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t1_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t1_h = MlasZe...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2_h`

```
            MLAS_FLOAT32X4 t2_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t2_h = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t3_l = MlasZe...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2_l`

```
            MLAS_FLOAT32X4 t1_h = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t2_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t2_h = MlasZe...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2t3_4h`

```

                bfloat16x8_t t2t3_4h = vcvtq_low_bf16_f32(t2);
                bfloat16x8_t t2t3_8h = vcvtq_high_bf16_f32(t2t3_4h, t3);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2t3_8h`

```
                bfloat16x8_t t2t3_4h = vcvtq_low_bf16_f32(t2);
                bfloat16x8_t t2t3_8h = vcvtq_high_bf16_f32(t2t3_4h, t3);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2t3_h_4h`

```

            bfloat16x8_t t2t3_h_4h = vcvtq_low_bf16_f32(t2_h);
            bfloat16x8_t t2t3_h_8h = vcvtq_high_bf16_f32(t2t3_h_4h, t3_h);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2t3_h_8h`

```
            bfloat16x8_t t2t3_h_4h = vcvtq_low_bf16_f32(t2_h);
            bfloat16x8_t t2t3_h_8h = vcvtq_high_bf16_f32(t2t3_h_4h, t3_h);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2t3_l_4h`

```

            bfloat16x8_t t2t3_l_4h = vcvtq_low_bf16_f32(t2_l);
            bfloat16x8_t t2t3_l_8h = vcvtq_high_bf16_f32(t2t3_l_4h, t3_l);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t2t3_l_8h`

```
            bfloat16x8_t t2t3_l_4h = vcvtq_low_bf16_f32(t2_l);
            bfloat16x8_t t2t3_l_8h = vcvtq_high_bf16_f32(t2t3_l_4h, t3_l);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t3_h`

```
            MLAS_FLOAT32X4 t3_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t3_h = MlasZeroFloat32x4();

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t3_l`

```
            MLAS_FLOAT32X4 t2_h = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t3_l = MlasZeroFloat32x4();
            MLAS_FLOAT32X4 t3_h = MlasZe...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t_4h`

```

                bfloat16x8_t t_4h = vcvtq_low_bf16_f32(tt0);
                bfloat16x8_t t_8h = vcvtq_high_bf16_f32(t_4h, tt1);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `t_8h`

```
                bfloat16x8_t t_4h = vcvtq_low_bf16_f32(tt0);
                bfloat16x8_t t_8h = vcvtq_high_bf16_f32(t_4h, tt1);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `template`

```

template <typename KernelType>
void
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `than`

```
    //
    // Special case the handling of the remaining columns less than 8 elements
    // wide.
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `through`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `time`

```
    // Copy data from matrix B into the destination buffer 4x2 blocks at a
    // time.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `true`

```
struct MLAS_SBGEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorize...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `tt0`

```

                float32x4_t tt0 = vcombine_f32(o0.val[0], o0.val[1]);
                float32x4_t tt1 = vcombine_f32(o1.val[0], o1.val[1]);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `tt1`

```
                float32x4_t tt0 = vcombine_f32(o0.val[0], o0.val[1]);
                float32x4_t tt1 = vcombine_f32(o1.val[0], o1.val[1]);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `typename`

```

template <typename KernelType>
void
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `unrolled`

```

    4x2 elements from the source matrix are unrolled to be physically
    contiguous for better locality inside the SBGEMM kernels. The remaining
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## V

### `val`

```
            float32x4x2_t z1_l = vzipq_f32(t1_l, t3_l);
            float32x4x2_t o0_l = vzipq_f32(z0_l.val[0], z1_l.val[0]);
            float32x4x2_...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vcombine_f32`

```

                float32x4_t tt0 = vcombine_f32(o0.val[0], o0.val[1]);
                float32x4_t tt1 = vcombine_f32(o1.val[0], o1.val[1]);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vcvtq_high_bf16_f32`

```
            bfloat16x8_t t0t1_l_4h = vcvtq_low_bf16_f32(t0_l);
            bfloat16x8_t t0t1_l_8h = vcvtq_high_bf16_f32(t0t1_l_4h, t1_l);

```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vcvtq_low_bf16_f32`

```

            bfloat16x8_t t0t1_l_4h = vcvtq_low_bf16_f32(t0_l);
            bfloat16x8_t t0t1_l_8h = vcvtq_high_bf16_f32(t0t1_l_4h, t1_l);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vectorized`

```
    static constexpr bool PackNeeded = true;
    static constexpr size_t KernelMaxM = 8;  // max # rows the vectorized kernel can process
    static c...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vld1_f32`

```
                if (y >= 4) {
                    t0 = vld1_f32(&b[ldb * 0]);
                    t1 = vld1_f32(&b[ldb * 1]);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
MlasSBGemmConvertCopyPackB(bfloat16_t* D, const float* B, size_t ldb, size_t CountN, size_t CountK)
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vst1q_bf16`

```

            vst1q_bf16(&D[0], t0t1_l_8h);
            vst1q_bf16(&D[8], t2t3_l_8h);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vzip_f32`

```

                float32x2x2_t z0 = vzip_f32(t0, t2);
                float32x2x2_t z1 = vzip_f32(t1, t3);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `vzipq_f32`

```

            float32x4x2_t z0_l = vzipq_f32(t0_l, t2_l);
            float32x4x2_t z1_l = vzipq_f32(t1_l, t3_l);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## W

### `while`

```
    //
    while (CountN >= 8) {
        const float* b = B;
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `wide`

```
    // Special case the handling of the remaining columns less than 8 elements
    // wide.
    //
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


## Z

### `ZeroMode`

```
MLAS_FORCEINLINE void
MlasSBGemmKernel<MLAS_SBGEMM_KERNEL_NEON>(size_t CountM, size_t CountN, size_t CountK, const float* A, size_t lda, const bfloat1...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `z0_h`

```

            float32x4x2_t z0_h = vzipq_f32(t0_h, t2_h);
            float32x4x2_t z1_h = vzipq_f32(t1_h, t3_h);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `z0_l`

```

            float32x4x2_t z0_l = vzipq_f32(t0_l, t2_l);
            float32x4x2_t z1_l = vzipq_f32(t1_l, t3_l);
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `z1_h`

```
            float32x4x2_t z0_h = vzipq_f32(t0_h, t2_h);
            float32x4x2_t z1_h = vzipq_f32(t1_h, t3_h);
            float32x4x2_t o0_h = vzipq...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)

### `z1_l`

```
            float32x4x2_t z0_l = vzipq_f32(t0_l, t2_l);
            float32x4x2_t z1_l = vzipq_f32(t1_l, t3_l);
            float32x4x2_t o0_l = vzipq...
```

[↑ Back to docs](sbgemm_kernel_neon_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
