# Keywords Index: qgemm_kernel_neon.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_neon.cpp`
**Total Keywords:** 262

---


## A

### `AIsSigned`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ARM32`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `AlignedCountK`

```
    const uint8x8_t ZeroVector = vmov_n_u8(0);
    const size_t AlignedCountK =
        (CountK + MLAS_GEMM_U8X8_KERNEL_NEON::PackedK - 1) & ~(MLAS_GE...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Also`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `added`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `addition`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `aligned`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `all`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `are`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `arm64_neon`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `assembly`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## B

### `BIsSigned`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `BitFlip4Bytes`

```
    const uint8_t BitFlipByte = 0x80;
    const uint32_t BitFlip4Bytes = 0x80808080;
    const uint32x4_t BitFlipVector = vdupq_n_u32(BitFlip4Bytes);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `BitFlipByte`

```
{
    const uint8_t BitFlipByte = 0x80;
    const uint32_t BitFlip4Bytes = 0x80808080;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `BitFlipVector`

```
    const uint32_t BitFlip4Bytes = 0x80808080;
    const uint32x4_t BitFlipVector = vdupq_n_u32(BitFlip4Bytes);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `BytesRow`

```
{
    uint8x8_t BytesRow = veor_u8(vld1_u8(B), BitFlipVector);
    vst1_u8(D, BytesRow);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `been`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `bool`

```
        const int32_t* ZeroPointB,
        bool ZeroMode
        );
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `buffer`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `buffers`

```
    //
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kern...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `build`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `byte`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `bytes`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ColumnSumVector`

```
        const int32_t* RowSumVector,
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ColumnSums`

```
    uint8x8_t BitFlipVector,
    uint32x4_t ColumnSums[2]
)
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ColumnSums0`

```
        size_t k = CountK;
        int32x4_t ColumnSums0 = vdupq_n_s32(0);
        int32x4_t ColumnSums1 = vdupq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ColumnSums1`

```
        int32x4_t ColumnSums0 = vdupq_n_s32(0);
        int32x4_t ColumnSums1 = vdupq_n_s32(0);
        int32x4_t ColumnSums2 = vdupq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ColumnSums2`

```
        int32x4_t ColumnSums1 = vdupq_n_s32(0);
        int32x4_t ColumnSums2 = vdupq_n_s32(0);
        int32x4_t ColumnSums3 = vdupq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ColumnSums3`

```
        int32x4_t ColumnSums2 = vdupq_n_s32(0);
        int32x4_t ColumnSums3 = vdupq_n_s32(0);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `CountK`

```
        int32_t* C,
        size_t PackedCountK,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `CountM`

```
        size_t PackedCountK,
        size_t CountM,
        size_t CountN,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `CountN`

```
        size_t CountM,
        size_t CountN,
        size_t ldc,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `columns`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `common`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `const`

```
    MlasGemmU8X8KernelNeon(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `converted`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_neon.cpp

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## D

### `Define`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `date`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `defined`

```

#if defined(MLAS_NEON32_INTRINSICS)
            uint32x4x2_t z0 = vzipq_u32(v0, v2);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `defining`

```
#elif defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to m...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `doesn`

```
#elif defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to m...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## E

### `elif`

```
        vst1_lane_u32(reinterpret_cast<uint32_t*>(RowSumBuffer), RowSumsLow, 0);
#elif defined(_M_ARM64)
        // N.B. The workaround of defining a ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `else`

```
            v3 = z3.val[1];
#else
            uint32x4_t z0 = vzip1q_u32(v0, v2);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `endif`

```
            v3 = vzip2q_u32(z1, z3);
#endif

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `environments`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `extra`

```
    //
    // If CountN is not aligned to a multiple of four, then the extra columns
    // are padded with zeroes.
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## F

### `fallback`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `false`

```
    } else {
        MlasGemmQuantCopyPackAU8X8Neon<false>(D, A, lda, CountM, CountK, RowSumBuffer);
    }
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `following`

```
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `for`

```

    This module implements QGEMM kernel for neon.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `four`

```
    //
    // Process four rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `from`

```
    //
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kern...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## H

### `has`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `have`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `here`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## I

### `implements`

```

    This module implements QGEMM kernel for neon.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `int32_t`

```
        const uint8_t* B,
        int32_t* C,
        size_t PackedCountK,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `int32x4_t`

```
    const uint32_t BitFlip4Bytes = 0x80808080;
    const uint32x4_t BitFlipVector = vdupq_n_u32(BitFlip4Bytes);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `int8`

```
    MlasGemmU8X8KernelNeon(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `int8_t`

```
    MlasGemmU8X8KernelNeon(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `int8x16_t`

```

            uint8x16_t v = vld1q_u8(a);
            a += 16;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `interleaved`

```
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `intrinsics`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## K

### `Kernel`

```
    MLASCALL
    MlasGemmU8X8KernelNeon(
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `kernel`

```

    qgemm_kernel_neon.cpp

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ldc`

```
        size_t CountN,
        size_t ldc,
        const int32_t* RowSumVector,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `local`

```
#elif defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to m...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `loop`

```
    //
    // Process four rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLASCALL`

```
    size_t
    MLASCALL
    MlasGemmU8X8KernelNeon(
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template <>
MLAS_FORCEINLINE
int32_t
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchNeon = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_NEON>,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_GEMM_U8X8_KERNEL_NEON`

```

struct MLAS_GEMM_U8X8_KERNEL_NEON
{
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_GEMM_X8S8_KERNEL_NEON`

```

struct MLAS_GEMM_X8S8_KERNEL_NEON {
    typedef uint8_t PackedAType;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_NEON32_INTRINSICS`

```

#if defined(MLAS_NEON32_INTRINSICS)
            uint32x4x2_t z0 = vzipq_u32(v0, v2);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_SYMM_QGEMM_DISPATCH`

```

const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchNeon = {
    MlasSymmQGemmPackedOperation<MLAS_GEMM_X8S8_KERNEL_NEON>,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```

#if defined(MLAS_TARGET_ARM64)
/*-------------------------
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```

        MLAS_UNREFERENCED_PARAMETER(BitFlipByte);
        MLAS_UNREFERENCED_PARAMETER(BitFlip4Bytes);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackAU8X8Neon(
    MLAS_GEMM_U8X8_KERNEL_NEON::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantCopyPackAU8X8Neon`

```
void
MlasGemmQuantCopyPackAU8X8Neon(
    MLAS_GEMM_U8X8_KERNEL_NEON::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantCopyPackAX8S8Neon`

```
void
MlasGemmQuantCopyPackAX8S8Neon(
    MLAS_GEMM_X8S8_KERNEL_NEON::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_U8X8_KERNEL_NEON>(
    MLAS_GEMM_U8X8_KERNEL_NEON::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_U8X8_KERNEL_NEON>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_NEON>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_U8X8_KERNEL_NEON>(
    const MLAS_GEMM_U8X8_KERNEL_NEON::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchNeon = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_NEON>,
    MlasGemmQuantPackedOperation<M...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_NEON>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_U8X8_KERNEL_NEON>,
    MlasGemmQuantCopyPackB<MLAS_...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmS8S8KernelNeon`

```
    MLASCALL
    MlasGemmS8S8KernelNeon(
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmU8X8CopyPackBProcessNeon`

```
void
MlasGemmU8X8CopyPackBProcessNeon(
    uint8_t* D,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmU8X8DispatchNeon`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchNeon = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_NEON>,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmU8X8KernelNeon`

```
    MLASCALL
    MlasGemmU8X8KernelNeon(
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasGemmX8S8DispatchNeon`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmX8S8DispatchNeon = {
    MlasGemmQuantOperation<MLAS_GEMM_X8S8_KERNEL_NEON>,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasSymQgemmS8KernelNeon`

```
    MLASCALL
    MlasSymQgemmS8KernelNeon(
        const int8_t* A,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasSymmQGemmKernel`

```
MLAS_FORCEINLINE
size_t MlasSymmQGemmKernel<MLAS_GEMM_X8S8_KERNEL_NEON>(
    const int8_t* A,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasSymmQGemmPackedOperation`

```
const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchNeon = {
    MlasSymmQGemmPackedOperation<MLAS_GEMM_X8S8_KERNEL_NEON>,
    MlasSymmQGemmPackedOp...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `MlasSymmQgemmS8DispatchNeon`

```

const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchNeon = {
    MlasSymmQGemmPackedOperation<MLAS_GEMM_X8S8_KERNEL_NEON>,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `make`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `matrix`

```
    //
    // Process four rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `module`

```

    This module implements QGEMM kernel for neon.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `multiple`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## N

### `NEON`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `neon`

```

    qgemm_kernel_neon.cpp

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `new`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `not`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef uint8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef uint8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `one`

```
    //
    // Process one row of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `operation`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `order`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `PackedCountK`

```
        int32_t* C,
        size_t PackedCountK,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{ 24, 128, 256 };
};
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `PaddedMatrixBData`

```
        const uint8_t* b = B;
        uint8_t PaddedMatrixBData[8];
        uint32x4_t ColumnSums[2];
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Process`

```
    //
    // Process four rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Prototype`

```
extern "C" {
    // Prototype of NEON s8 kernel in assembly

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `packed`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `padded`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `pairwise`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `pattern`

```
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ported`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `prototypes`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements QGEMM kernel for neon.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_neon.cpp

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `qgemm_kernel_neon`

```

    qgemm_kernel_neon.cpp

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## R

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer
    )
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `RowSumVector`

```
        size_t ldc,
        const int32_t* RowSumVector,
        const int32_t* ColumnSumVector,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `RowSums`

```
        size_t k = CountK;
        uint32x4_t RowSums = vmovq_n_u32(0);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `RowSums0`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vdupq_n_s32(0);
        int32x4_t RowSums1 = vdupq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `RowSums1`

```
        int32x4_t RowSums0 = vdupq_n_s32(0);
        int32x4_t RowSums1 = vdupq_n_s32(0);
        int32x4_t RowSums2 = vdupq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `RowSums2`

```
        int32x4_t RowSums1 = vdupq_n_s32(0);
        int32x4_t RowSums2 = vdupq_n_s32(0);
        int32x4_t RowSums3 = vdupq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `RowSums3`

```
        int32x4_t RowSums2 = vdupq_n_s32(0);
        int32x4_t RowSums3 = vdupq_n_s32(0);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `RowSumsLow`

```
#if defined(MLAS_NEON32_INTRINSICS)
        uint32x2_t RowSumsLow = vpadd_u32(vget_high_u32(RowSums), vget_low_u32(RowSums));
        RowSumsLow = vpa...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `reinterpret_cast`

```

            uint32x4_t v0 = vld1q_u32(reinterpret_cast<const uint32_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `remaining`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `repeated`

```
    //
    // This pattern is repeated (CountK / 4) times.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `return`

```

    return ZeroPointA;
}
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `routines`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `row`

```
    //
    // Process four rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `rows`

```
    //
    // Process four rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## S

### `Signed`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Stride`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `StrideM`

```
    MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>,
    4,   // StrideM
    MLAS_GEMM_X8S8_KERNEL_NEON::PackedK
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `series`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `share`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `signed`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `size_t`

```

    size_t
    MLASCALL
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `stack`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_U8X8_KERNEL_NEON
{
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## T

### `The`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `This`

```

    This module implements QGEMM kernel for neon.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `template`

```

template <>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `then`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `times`

```
    //
    // This pattern is repeated (CountK / 4) times.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `toolset`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `true`

```
    if (AIsSigned) {
        MlasGemmQuantCopyPackAU8X8Neon<true>(D, A, lda, CountM, CountK, RowSumBuffer);
    } else {
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `two`

```
    //
    // Process two rows of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `typedef`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## U

### `uint16x8_t`

```

    uint16x8_t WordsRow = vmovl_u8(BytesRow);
    ColumnSums[0] = vaddq_u32(ColumnSums[0], vmovl_u16(vget_low_u16(WordsRow)));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `uint32_t`

```
    const uint8_t BitFlipByte = 0x80;
    const uint32_t BitFlip4Bytes = 0x80808080;
    const uint32x4_t BitFlipVector = vdupq_n_u32(BitFlip4Bytes);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `uint32x2_t`

```
        size_t k = CountK;
        uint32x2_t RowSums = vmov_n_u32(0);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `uint32x4_t`

```
    const uint32_t BitFlip4Bytes = 0x80808080;
    const uint32x4_t BitFlipVector = vdupq_n_u32(BitFlip4Bytes);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `uint32x4x2_t`

```
#if defined(MLAS_NEON32_INTRINSICS)
            uint32x4x2_t z0 = vzipq_u32(v0, v2);
            uint32x4x2_t z1 = vzipq_u32(v1, v3);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `uint8_t`

```
    MlasGemmU8X8KernelNeon(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `uint8x16_t`

```

            uint8x16_t v = vld1q_u8(a);
            a += 16;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `uint8x8_t`

```
    const uint8_t* B,
    uint8x8_t BitFlipVector,
    uint32x4_t ColumnSums[2]
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `unsigned`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `using`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## V

### `VS2019`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vaddq_u32`

```
    uint16x8_t WordsRow = vmovl_u8(BytesRow);
    ColumnSums[0] = vaddq_u32(ColumnSums[0], vmovl_u16(vget_low_u16(WordsRow)));
#if defined(MLAS_NEON32...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vaddvq_s32`

```
#else
        *RowSumBuffer = vaddvq_s32(RowSums0);
#endif
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vaddvq_u32`

```
#elif defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to m...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `val`

```

            v0 = z0.val[0];
            v1 = z0.val[1];
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vdup_n_u8`

```
{
    const uint8x8_t BitFlipVector = vdup_n_u8(BIsSigned ? 0x80 : 0);
    const uint8x8_t ZeroVector = vmov_n_u8(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_s32`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vdupq_n_s32(0);
        int32x4_t RowSums1 = vdupq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_u32`

```
    const uint32_t BitFlip4Bytes = 0x80808080;
    const uint32x4_t BitFlipVector = vdupq_n_u32(BitFlip4Bytes);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_u8`

```
{
    const uint8x16_t BitFlipVector = vdupq_n_u8(0x80);
    if constexpr (AIsSigned) {
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vector`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vectors`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `veor_u8`

```
{
    uint8x8_t BytesRow = veor_u8(vld1_u8(B), BitFlipVector);
    vst1_u8(D, BytesRow);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `veorq_u32`

```

                v0 = veorq_u32(v0, BitFlipVector);
                v1 = veorq_u32(v1, BitFlipVector);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `veorq_u8`

```
            if constexpr (AIsSigned) {
                v = veorq_u8(v, vreinterpretq_u8_u32(BitFlipVector));
            }
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vget_high_u16`

```
#if defined(MLAS_NEON32_INTRINSICS)
    ColumnSums[1] = vaddq_u32(ColumnSums[1], vmovl_u16(vget_high_u16(WordsRow)));
#else
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vget_high_u32`

```
#if defined(MLAS_NEON32_INTRINSICS)
        uint32x2_t RowSumsLow = vpadd_u32(vget_high_u32(RowSums), vget_low_u32(RowSums));
        RowSumsLow = vpa...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vget_low_s32`

```

        vst1_s32(RowSumBuffer, vget_low_s32(RowSums0));
        RowSumBuffer += 2;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vget_low_u16`

```
    uint16x8_t WordsRow = vmovl_u8(BytesRow);
    ColumnSums[0] = vaddq_u32(ColumnSums[0], vmovl_u16(vget_low_u16(WordsRow)));
#if defined(MLAS_NEON32...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vget_low_u32`

```
#if defined(MLAS_NEON32_INTRINSICS)
        uint32x2_t RowSumsLow = vpadd_u32(vget_high_u32(RowSums), vget_low_u32(RowSums));
        RowSumsLow = vpa...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vld1_u8`

```

            RowSums = vpadal_u16(RowSums, vpaddl_u8(vld1_u8(&D[0])));

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vld1q_u32`

```

            uint32x4_t v0 = vld1q_u32(reinterpret_cast<const uint32_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vld1q_u8`

```

            RowSums = vpadalq_u16(RowSums, vpaddlq_u8(vld1q_u8(&D[0])));

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vmov_n_u32`

```
        size_t k = CountK;
        uint32x2_t RowSums = vmov_n_u32(0);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vmov_n_u8`

```

            vst1_u8(&D[0], vmov_n_u8(0));

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vmovl_high_u16`

```
#else
    ColumnSums[1] = vaddq_u32(ColumnSums[1], vmovl_high_u16(WordsRow));
#endif
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vmovl_u16`

```
    uint16x8_t WordsRow = vmovl_u8(BytesRow);
    ColumnSums[0] = vaddq_u32(ColumnSums[0], vmovl_u16(vget_low_u16(WordsRow)));
#if defined(MLAS_NEON32...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vmovl_u8`

```

    uint16x8_t WordsRow = vmovl_u8(BytesRow);
    ColumnSums[0] = vaddq_u32(ColumnSums[0], vmovl_u16(vget_low_u16(WordsRow)));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vmovq_n_u32`

```
        size_t k = CountK;
        uint32x4_t RowSums = vmovq_n_u32(0);

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vmovq_n_u8`

```

            vst1q_u8(&D[0], vmovq_n_u8(0));

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `void`

```
template<bool AIsSigned>
void
MlasGemmQuantCopyPackAU8X8Neon(
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpadal_u16`

```

            RowSums = vpadal_u16(RowSums, vpaddl_u8(vld1_u8(&D[0])));

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpadalq_s16`

```

            RowSums0 = vpadalq_s16(RowSums0, vpaddlq_s8(v0));
            RowSums1 = vpadalq_s16(RowSums1, vpaddlq_s8(v1));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpadalq_u16`

```

            RowSums = vpadalq_u16(RowSums, vpaddlq_u8(vreinterpretq_u8_u32(v0)));
            RowSums = vpadalq_u16(RowSums, vpaddlq_u8(vreinterpretq...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpadd_u32`

```
#if defined(MLAS_NEON32_INTRINSICS)
        uint32x2_t RowSumsLow = vpadd_u32(vget_high_u32(RowSums), vget_low_u32(RowSums));
        RowSumsLow = vpa...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpaddl_u8`

```

            RowSums = vpadal_u16(RowSums, vpaddl_u8(vld1_u8(&D[0])));

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpaddlq_s8`

```

            RowSums0 = vpadalq_s16(RowSums0, vpaddlq_s8(v0));
            RowSums1 = vpadalq_s16(RowSums1, vpaddlq_s8(v1));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpaddlq_u8`

```

            RowSums = vpadalq_u16(RowSums, vpaddlq_u8(vreinterpretq_u8_u32(v0)));
            RowSums = vpadalq_u16(RowSums, vpaddlq_u8(vreinterpretq...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpaddq_s32`

```

        RowSums0 = vpaddq_s32(RowSums0, RowSums1);
        RowSums2 = vpaddq_s32(RowSums2, RowSums3);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vpaddq_u32`

```
        // so fallback to pairwise addition.
        RowSums = vpaddq_u32(RowSums, RowSums);
        RowSums = vpaddq_u32(RowSums, RowSums);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vreinterpret_s32_u32`

```

        vst1_s32(RowSumBuffer, vreinterpret_s32_u32(RowSums));
        RowSumBuffer += 2;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_s32_u32`

```

        vst1q_s32(RowSumBuffer, vreinterpretq_s32_u32(RowSums));
        RowSumBuffer += 4;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_s8_u8`

```

                v0 = vreinterpretq_s8_u8(vld1q_u8(a0));
                a0 += 16;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_u8_s8`

```

            vst1q_u8(&D[0], vreinterpretq_u8_s8(v0));
            vst1q_u8(&D[16], vreinterpretq_u8_s8(v1));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_u8_u32`

```

            vst1q_u8(&D[0], vreinterpretq_u8_u32(v0));
            vst1q_u8(&D[16], vreinterpretq_u8_u32(v1));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vst1_lane_u32`

```
        RowSumsLow = vpadd_u32(RowSumsLow, RowSumsLow);
        vst1_lane_u32(reinterpret_cast<uint32_t*>(RowSumBuffer), RowSumsLow, 0);
#elif defined...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vst1_s32`

```

        vst1_s32(RowSumBuffer, vreinterpret_s32_u32(RowSums));
        RowSumBuffer += 2;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vst1_u8`

```

            vst1_u8(&D[0], vmov_n_u8(0));

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vst1q_lane_s32`

```
        RowSums0 = vpaddq_s32(RowSums0, RowSums0);
        vst1q_lane_s32(RowSumBuffer, RowSums0, 0);
#else
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vst1q_lane_u32`

```
        RowSums = vpaddq_u32(RowSums, RowSums);
        vst1q_lane_u32(reinterpret_cast<uint32_t*>(RowSumBuffer), RowSums, 0);
#else
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vst1q_s32`

```

        vst1q_s32(RowSumBuffer, vreinterpretq_s32_u32(RowSums));
        RowSumBuffer += 4;
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vst1q_u8`

```

            vst1q_u8(&D[0], vreinterpretq_u8_u32(v0));
            vst1q_u8(&D[16], vreinterpretq_u8_u32(v1));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vzip1q_u32`

```
#else
            uint32x4_t z0 = vzip1q_u32(v0, v2);
            uint32x4_t z1 = vzip2q_u32(v0, v2);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vzip2q_u32`

```
            uint32x4_t z0 = vzip1q_u32(v0, v2);
            uint32x4_t z1 = vzip2q_u32(v0, v2);
            uint32x4_t z2 = vzip1q_u32(v1, v3);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `vzipq_u32`

```
#if defined(MLAS_NEON32_INTRINSICS)
            uint32x4x2_t z0 = vzipq_u32(v0, v2);
            uint32x4x2_t z1 = vzipq_u32(v1, v3);
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## W

### `Windows`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `WordsRow`

```

    uint16x8_t WordsRow = vmovl_u8(BytesRow);
    ColumnSums[0] = vaddq_u32(ColumnSums[0], vmovl_u16(vget_low_u16(WordsRow)));
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `where`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `while`

```

    while (CountM >= 4) {

```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `with`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `work`

```
#elif defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to m...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `workaround`

```
#elif defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to m...
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `written`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


## Z

### `ZeroMode`

```
        const int32_t* ZeroPointB,
        bool ZeroMode
        );
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_U8X8_KERNEL_NEON>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ZeroPointB`

```
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
        bool ZeroMode
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `ZeroVector`

```
    const uint8x8_t BitFlipVector = vdup_n_u8(BIsSigned ? 0x80 : 0);
    const uint8x8_t ZeroVector = vmov_n_u8(0);
    const size_t AlignedCountK =
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `zero`

```
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)

### `zeroes`

```
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_neon_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
