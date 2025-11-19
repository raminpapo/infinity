# Keywords Index: qgemm_kernel_sdot.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_sdot.cpp`
**Total Keywords:** 255

---


## A

### `AIsSigned`

```
    int32_t* RowSumBuffer,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Also`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `above`

```
        //
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `added`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    int8_t PaddedMatrixAData[16];

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `addition`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `aligned`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `all`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `and`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `are`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `arm64_neon`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `assembly`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## B

### `BIsSigned`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `But`

```
    // So we process B data similar with MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>
    // But twice as wide and twice as deep:
    //     16 ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `BytesRow`

```
    int8_t* D,
    int8x8_t BytesRow[4],
    int32x4_t ColumnSums[2]
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `bcopy0`

```

            const int8_t* bcopy0 = &b[ldb * 0];
            const int8_t* bcopy1 = &b[ldb * 1];
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `bcopy1`

```
            const int8_t* bcopy0 = &b[ldb * 0];
            const int8_t* bcopy1 = &b[ldb * 1];
            const int8_t* bcopy2 = &b[ldb * 2];
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `bcopy2`

```
            const int8_t* bcopy1 = &b[ldb * 1];
            const int8_t* bcopy2 = &b[ldb * 2];
            const int8_t* bcopy3 = &b[ldb * 3];
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `bcopy3`

```
            const int8_t* bcopy2 = &b[ldb * 2];
            const int8_t* bcopy3 = &b[ldb * 3];

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `block`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `bool`

```
        const int32_t* ZeroPointB,
        bool ZeroMode
        );
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `brief`

```
/**
 * @brief Type parameter for symmetric qgemm
 */
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `buffer`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `build`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `bundles`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `byte`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `bytes`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ColumnSumVector`

```
        const int32_t* RowSumVector,
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ColumnSums`

```
    int8x8_t BytesRow[4],
    int32x4_t ColumnSums[2]
    )
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ColumnSums0`

```
        size_t k = CountK;
        int32x4_t ColumnSums0[2];
        int32x4_t ColumnSums1[2];
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ColumnSums1`

```
        int32x4_t ColumnSums0[2];
        int32x4_t ColumnSums1[2];

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `CountK`

```
        int32_t* C,
        size_t PackedCountK,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `CountM`

```
        size_t PackedCountK,
        size_t CountM,
        size_t CountN,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `CountN`

```
        size_t CountM,
        size_t CountN,
        size_t ldc,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `code`

```

    //  Kernel MlasSymQgemmS8KernelSdot code loads 4x16 B block like:
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `columns`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `const`

```
    MlasGemmS8S8KernelSDot(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `core`

```
/**
 * @brief Type parameter for symmetric qgemm, little core
 */
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_sdot.cpp

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## D

### `DOT`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `D_uint8_t`

```
MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>(
    MLAS_GEMM_S8S8_KERNEL_SDOT::PackedAType* D_uint8_t,
    const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Define`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Dst`

```
MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>(
    MLAS_GEMM_S8S8_KERNEL_SDOT::PackedBType* Dst,
    const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `data`

```
    //
    // So we process B data similar with MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>
    // But twice as wide and twice as deep:
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `date`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `deep`

```
    // So we process B data similar with MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>
    // But twice as wide and twice as deep:
    //     16 ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `defined`

```

#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `defining`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `dimension`

```
    //      [ M4 M5 M6 M7 N4 N5 N6 N7 O4 O5 O6 O7 P4 P5 P6 P7 ]
    //      .... repeat 4 times on K dimension ....
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `divid`

```
        size_t remain = (MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT::PackedK - (CountK & mask)) & mask;
        remain = remain >> 2; // divid by 4
        for (...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `doesn`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## E

### `eight`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `else`

```
        vst1q_lane_s32(reinterpret_cast<int32_t*>(RowSumBuffer), RowSums, 0);
#else
        *RowSumBuffer = int32_t(vaddvq_s32(RowSums));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `endif`

```
        *RowSumBuffer = int32_t(vaddvq_s32(RowSums));
#endif
    }
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `environments`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `extra`

```
    //
    // If CountN is not aligned to a multiple of eight, then the extra columns
    // are padded with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## F

### `fallback`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `following`

```
    // a series of 16 byte vectors where four rows are interleaved with the
    // following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `for`

```

            for (size_t kk = 0; kk < k; kk++) {
                PaddedMatrixAData[kk] = a[kk];
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `four`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `from`

```
    //
    // Copy columns from matrix B to the packed buffer.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## H

### `have`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `here`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## I

### `Interleave`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `implements`

```

    This module implements sdot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int16x8x2_t`

```
    int8x16x2_t zw = vzipq_s8(v02, v13);
    int16x8x2_t zd = vzipq_s16(vreinterpretq_s16_s8(zw.val[0]), vreinterpretq_s16_s8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int32_t`

```
        const uint8_t* B,
        int32_t* C,
        size_t PackedCountK,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int32x2_t`

```
        size_t k = CountK;
        int32x2_t RowSums = vmov_n_s32(0);

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int32x4_t`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int8_t`

```
    MlasGemmS8S8KernelSDot(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int8x16_t`

```

            int8x16_t PackedVector = vld1q_s8(PaddedMatrixAData);
            vst1q_s8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int8x16x2_t`

```

    int8x16x2_t zw = vzipq_s8(v02, v13);
    int16x8x2_t zd = vzipq_s16(vreinterpretq_s16_s8(zw.val[0]), vreinterpretq_s16_s8(zw.val[1]));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `int8x8_t`

```

            int8x8_t PackedVector = vld1_s8(PaddedMatrixAData);
            vst1_s8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `interleaved`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `intermediate`

```
        //
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `intrinsics`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## K

### `Kernel`

```
    MLASCALL
    MlasGemmS8S8KernelSDot(
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `kernel`

```

    qgemm_kernel_sdot.cpp

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `kernels`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ldc`

```
        size_t CountN,
        size_t ldc,
        const int32_t* RowSumVector,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `like`

```

    //  Kernel MlasSymQgemmS8KernelSdot code loads 4x16 B block like:
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `little`

```
/**
 * @brief Type parameter for symmetric qgemm, little core
 */
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `load`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `loads`

```

    //  Kernel MlasSymQgemmS8KernelSdot code loads 4x16 B block like:
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `local`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `loop`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLASCALL`

```
    size_t
    MLASCALL
    MlasGemmS8S8KernelSDot(
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE
int32_t
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSdot = {
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SDOT>,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_GEMM_S8S8_KERNEL_SDOT`

```

struct MLAS_GEMM_S8S8_KERNEL_SDOT
{
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT`

```
 */
struct MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT {
    typedef uint8_t PackedAType;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT_LIT`

```
 */
struct MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT_LIT {
    static constexpr size_t PackedK = MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT::PackedK;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_SYMM_QGEMM_DISPATCH`

```

const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchSdot = {
    MlasSymmQGemmPackedOperation<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT_LIT>,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(BIsSigned);
    return ZeroPointB;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>(
    MLAS_GEMM_S8S8_KERNEL_SDOT::PackedAType* D_uint8_t,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>(
    MLAS_GEMM_S8S8_KERNEL_SDOT::PackedBType* Dst,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_S8S8_KERNEL_SDOT>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_S8S8_KERNEL_SDOT>(
    const MLAS_GEMM_S8S8_KERNEL_SDOT::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSdot = {
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SDOT>,
    MlasGemmQuantPackedOperation<M...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SDOT>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_S8S8_KERNEL_SDOT>,
    MlasGemmQuantCopyPackB<MLAS_...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmS8S8CopyPackBProcessSDot`

```
void
MlasGemmS8S8CopyPackBProcessSDot(
    int8_t* D,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmS8S8DispatchSdot`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSdot = {
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SDOT>,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasGemmS8S8KernelSDot`

```
    MLASCALL
    MlasGemmS8S8KernelSDot(
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasSymQgemmS8KernelSdot`

```

    //  Kernel MlasSymQgemmS8KernelSdot code loads 4x16 B block like:
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasSymQgemmS8KernelSdotLd64`

```
    MLASCALL
    MlasSymQgemmS8KernelSdotLd64(
        const int8_t* A,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasSymmQGemmKernel`

```
MLAS_FORCEINLINE
size_t MlasSymmQGemmKernel<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>(
    const int8_t* A,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasSymmQGemmPackedOperation`

```
const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchSdot = {
    MlasSymmQGemmPackedOperation<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT_LIT>,
    MlasSymmQGem...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `MlasSymmQgemmS8DispatchSdot`

```

const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchSdot = {
    MlasSymmQGemmPackedOperation<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT_LIT>,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `make`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `mask`

```
        //
        constexpr size_t mask = MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT::PackedK - 1;
        size_t remain = (MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT::Pac...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `matrix`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `module`

```

    This module implements sdot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `multiple`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## N

### `NEON`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `new`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `not`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `number`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef int8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `OffsetBType`

```
    typedef int8_t OffsetAType;
    typedef int8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `odd`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `one`

```
    //
    // Process one row of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `operation`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `output`

```
        //
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef int8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `PackedCountK`

```
        int32_t* C,
        size_t PackedCountK,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{ 24, 128, 384 };
};
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `PackedVector`

```

            int8x16_t PackedVector = vld1q_s8(PaddedMatrixAData);
            vst1q_s8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `PaddedMatrixAData`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    int8_t PaddedMatrixAData[16];

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `PaddedMatrixBData`

```
        size_t k = CountK;
        int8_t PaddedMatrixBData[32];
        int32x4_t ColumnSums[2];
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Process`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Prototype`

```
extern "C" {
    // Prototype of SDOT symmetric qgemm kernel in assembly

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `packed`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `pad`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `padded`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `padded_end`

```
            int8_t* padded = PaddedMatrixBData;
            int8_t* padded_end = padded + CountN;

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `pairwise`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `parameter`

```
/**
 * @brief Type parameter for symmetric qgemm
 */
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `pattern`

```
    // a series of 16 byte vectors where four rows are interleaved with the
    // following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `process`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `processed`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `prototypes`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements sdot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_sdot.cpp

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `qgemm_kernel_sdot`

```

    qgemm_kernel_sdot.cpp

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## R

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `RowSumVector`

```
        size_t ldc,
        const int32_t* RowSumVector,
        const int32_t* ColumnSumVector,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `RowSums`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `RowSums0`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `RowSums1`

```
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `registers`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `reinterpret_cast`

```
{
    int8_t* D = reinterpret_cast<int8_t*>(D_uint8_t);
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `remain`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `remaining`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `repeat`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `repeated`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `return`

```
    MLAS_UNREFERENCED_PARAMETER(BIsSigned);
    return ZeroPointB;
}
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `routines`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `row`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `rows`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## S

### `SDOT`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Stride`

```
    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `StrideM`

```
    MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>,
    4,  // StrideM
    MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT::PackedK
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `sdot`

```

    qgemm_kernel_sdot.cpp

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `series`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `similar`

```
    //
    // So we process B data similar with MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>
    // But twice as wide and twice as deep:
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `size_t`

```

    size_t
    MLASCALL
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `stack`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_S8S8_KERNEL_SDOT
{
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `symmetric`

```
/**
 * @brief Type parameter for symmetric qgemm
 */
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## T

### `The`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `This`

```

    This module implements sdot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `Type`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `then`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `times`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `twice`

```
    // So we process B data similar with MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>
    // But twice as wide and twice as deep:
    //     16 ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `two`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `typedef`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## U

### `uint8_t`

```
    MlasGemmS8S8KernelSDot(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `using`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## V

### `VS2019`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `v02`

```
{
    int8x16_t v02 = vcombine_s8(BytesRow[0], BytesRow[2]);
    int8x16_t v13 = vcombine_s8(BytesRow[1], BytesRow[3]);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `v13`

```
    int8x16_t v02 = vcombine_s8(BytesRow[0], BytesRow[2]);
    int8x16_t v13 = vcombine_s8(BytesRow[1], BytesRow[3]);

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vaddvq_s32`

```
#else
        *RowSumBuffer = int32_t(vaddvq_s32(RowSums));
#endif
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vaddvq_u32`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `val`

```
    int8x16x2_t zw = vzipq_s8(v02, v13);
    int16x8x2_t zd = vzipq_s16(vreinterpretq_s16_s8(zw.val[0]), vreinterpretq_s16_s8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vcombine_s8`

```
{
    int8x16_t v02 = vcombine_s8(BytesRow[0], BytesRow[2]);
    int8x16_t v13 = vcombine_s8(BytesRow[1], BytesRow[3]);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vector`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vectors`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vget_low_s8`

```
            BytesRow[0] = vld1_s8(&b[ldb * 0]);
            BytesRow[1] = (k >= 2) ? vld1_s8(&b[ldb * 1]) : vget_low_s8(ZeroVector);
            Bytes...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vld1_s8`

```

            RowSums = vpadal_s16(RowSums, vpaddl_s8(vld1_s8(D)));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vld1q_s32`

```
        while (k >= 16) {
            int32x4_t v0 = vld1q_s32(reinterpret_cast<const int32_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vld1q_s8`

```

            RowSums0 = vpadalq_s16(RowSums0, vpaddlq_s8(vld1q_s8(D)));
            RowSums1 = vpadalq_s16(RowSums1, vpaddlq_s8(vld1q_s8(&D[16])));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vmov_n_s32`

```
        size_t k = CountK;
        int32x2_t RowSums = vmov_n_s32(0);

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vmov_n_s8`

```

            vst1_s8(PaddedMatrixAData, vmov_n_s8(0));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vmovq_n_s32`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vmovq_n_s8`

```

            vst1q_s8(d, vmovq_n_s8(0));
            vst1q_s8(&d[16], vmovq_n_s8(0));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `void`

```
template<>
void
MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>(
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vpadal_s16`

```

            RowSums = vpadal_s16(RowSums, vpaddl_s8(vld1_s8(D)));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vpadalq_s16`

```

            RowSums0 = vpadalq_s16(RowSums0, vpaddlq_s8(vreinterpretq_s8_s32(v0)));
            RowSums0 = vpadalq_s16(RowSums0, vpaddlq_s8(vreinterp...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vpaddl_s8`

```

            RowSums = vpadal_s16(RowSums, vpaddl_s8(vld1_s8(D)));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vpaddlq_s8`

```

            RowSums0 = vpadalq_s16(RowSums0, vpaddlq_s8(vreinterpretq_s8_s32(v0)));
            RowSums0 = vpadalq_s16(RowSums0, vpaddlq_s8(vreinterp...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vpaddq_s32`

```
        // so fallback to pairwise addition.
        RowSums = vpaddq_s32(RowSums, RowSums);
        RowSums = vpaddq_s32(RowSums, RowSums);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vreinterpretq_s16_s8`

```
    int8x16x2_t zw = vzipq_s8(v02, v13);
    int16x8x2_t zd = vzipq_s16(vreinterpretq_s16_s8(zw.val[0]), vreinterpretq_s16_s8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vreinterpretq_s8_s16`

```

    vst1q_s8(&D[0], vreinterpretq_s8_s16(zd.val[0]));
    vst1q_s8(&D[16], vreinterpretq_s8_s16(zd.val[1]));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vreinterpretq_s8_s32`

```

            vst1q_s8(&D[0], vreinterpretq_s8_s32(v0));
            vst1q_s8(&D[16], vreinterpretq_s8_s32(v4));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vst1_s32`

```

        vst1_s32(RowSumBuffer, RowSums);
        RowSumBuffer += 2;
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vst1_s8`

```

            vst1_s8(PaddedMatrixAData, vmov_n_s8(0));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vst1q_lane_s32`

```
        RowSums = vpaddq_s32(RowSums, RowSums);
        vst1q_lane_s32(reinterpret_cast<int32_t*>(RowSumBuffer), RowSums, 0);
#else
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vst1q_s32`

```

        vst1q_s32(RowSumBuffer, RowSums0);
        vst1q_s32(&RowSumBuffer[4], RowSums1);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vst1q_s8`

```

            vst1q_s8(&D[0], vreinterpretq_s8_s32(v0));
            vst1q_s8(&D[16], vreinterpretq_s8_s32(v4));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vzip1q_s32`

```

            int32x4_t z0 = vzip1q_s32(v0, v2);
            int32x4_t z1 = vzip2q_s32(v0, v2);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vzip2q_s32`

```
            int32x4_t z0 = vzip1q_s32(v0, v2);
            int32x4_t z1 = vzip2q_s32(v0, v2);
            int32x4_t z2 = vzip1q_s32(v1, v3);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vzipq_s16`

```
    int8x16x2_t zw = vzipq_s8(v02, v13);
    int16x8x2_t zd = vzipq_s16(vreinterpretq_s16_s8(zw.val[0]), vreinterpretq_s16_s8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `vzipq_s8`

```

    int8x16x2_t zw = vzipq_s8(v02, v13);
    int16x8x2_t zd = vzipq_s16(vreinterpretq_s16_s8(zw.val[0]), vreinterpretq_s16_s8(zw.val[1]));
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## W

### `where`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `while`

```

    while (CountM >= 8) {
        const int8_t* a0 = reinterpret_cast<const int8_t*>(A);
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `wide`

```
    // So we process B data similar with MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>
    // But twice as wide and twice as deep:
    //     16 ...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `with`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `work`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `workaround`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `write`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `written`

```
//
// Define the prototypes of the NEON SDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


## Z

### `Zero`

```
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
        bool ZeroMode
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ZeroMode`

```
        const int32_t* ZeroPointB,
        bool ZeroMode
        );
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ZeroPointB`

```
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
        bool ZeroMode
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `ZeroVector`

```
    int8_t* D = reinterpret_cast<int8_t*>(Dst);
    const int8x16_t ZeroVector = vmovq_n_s8(0);
    int8x8_t BytesRow[4];
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `zero`

```
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)

### `zeroes`

```
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_sdot_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
