# Keywords Index: qgemm_kernel_udot.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_udot.cpp`
**Total Keywords:** 229

---


## A

### `AIsSigned`

```
    int32_t* RowSumBuffer,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Also`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `above`

```
        //
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `added`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    uint8_t PaddedMatrixAData[16];

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `addition`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `aligned`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `all`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `and`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `are`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `arm64_neon`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `assembly`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## B

### `BIsSigned`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `BitFlipVector`

```
    uint8x8_t BytesRow[4],
    uint8x16_t BitFlipVector,
    uint32x4_t ColumnSums[2]
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `BytesRow`

```
    MLAS_GEMM_U8X8_KERNEL_UDOT::PackedBType* D,
    uint8x8_t BytesRow[4],
    uint8x16_t BitFlipVector,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `bcopy0`

```

            const uint8_t* bcopy0 = &b[ldb * 0];
            const uint8_t* bcopy1 = &b[ldb * 1];
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `bcopy1`

```
            const uint8_t* bcopy0 = &b[ldb * 0];
            const uint8_t* bcopy1 = &b[ldb * 1];
            const uint8_t* bcopy2 = &b[ldb * 2];
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `bcopy2`

```
            const uint8_t* bcopy1 = &b[ldb * 1];
            const uint8_t* bcopy2 = &b[ldb * 2];
            const uint8_t* bcopy3 = &b[ldb * 3];
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `bcopy3`

```
            const uint8_t* bcopy2 = &b[ldb * 2];
            const uint8_t* bcopy3 = &b[ldb * 3];

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `block`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `bool`

```
        const int32_t* ZeroPointB,
        bool ZeroMode
        );
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `buffer`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `buffers`

```
    //
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kern...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `build`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `bundles`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `byte`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `bytes`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `ColumnSumVector`

```
        const int32_t* RowSumVector,
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `ColumnSums`

```
    uint8x16_t BitFlipVector,
    uint32x4_t ColumnSums[2]
    )
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `CountK`

```
        int32_t* C,
        size_t PackedCountK,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `CountM`

```
        size_t PackedCountK,
        size_t CountM,
        size_t CountN,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `CountN`

```
        size_t CountM,
        size_t CountN,
        size_t ldc,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `columns`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `common`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `const`

```
    MlasGemmU8X8KernelUdot(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `converted`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_udot.cpp

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## D

### `DOT`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Define`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `date`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `defined`

```

#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `defining`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `doesn`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## E

### `eight`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `else`

```
        vst1q_lane_u32(reinterpret_cast<uint32_t*>(RowSumBuffer), RowSums, 0);
#else
        *RowSumBuffer = int32_t(vaddvq_u32(RowSums));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `endif`

```
        *RowSumBuffer = int32_t(vaddvq_u32(RowSums));
#endif
    }
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `environments`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `extra`

```
    //
    // If CountN is not aligned to a multiple of four, then the extra columns
    // are padded with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## F

### `fallback`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `following`

```
    // a series of 16 byte vectors where four rows are interleaved with the
    // following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `for`

```

            for (size_t kk = 0; kk < k; kk++) {
                PaddedMatrixAData[kk] = a[kk];
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `four`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `from`

```
    //
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kern...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## H

### `have`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `here`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## I

### `Interleave`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `implements`

```

    This module implements udot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `int32_t`

```
        const uint8_t* B,
        int32_t* C,
        size_t PackedCountK,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `interleaved`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `intermediate`

```
        //
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `intrinsics`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## K

### `kernel`

```

    qgemm_kernel_udot.cpp

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `kernels`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `ldc`

```
        size_t CountN,
        size_t ldc,
        const int32_t* RowSumVector,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `load`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `local`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `loop`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MLASCALL`

```
    size_t
    MLASCALL
    MlasGemmU8X8KernelUdot(
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE
int32_t
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUdot = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_UDOT>,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MLAS_GEMM_U8X8_KERNEL_UDOT`

```

struct MLAS_GEMM_U8X8_KERNEL_UDOT
{
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    uint8_t PaddedMatrixAData[16];
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_UDOT>(
    MLAS_GEMM_U8X8_KERNEL_UDOT::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_U8X8_KERNEL_UDOT>(
    MLAS_GEMM_U8X8_KERNEL_UDOT::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_UDOT>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_U8X8_KERNEL_UDOT>(
    const MLAS_GEMM_U8X8_KERNEL_UDOT::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUdot = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_UDOT>,
    MlasGemmQuantPackedOperation<M...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_UDOT>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_U8X8_KERNEL_UDOT>,
    MlasGemmQuantCopyPackB<MLAS_...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmU8X8CopyPackBProcessUdot`

```
void
MlasGemmU8X8CopyPackBProcessUdot(
    MLAS_GEMM_U8X8_KERNEL_UDOT::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmU8X8DispatchUdot`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUdot = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_UDOT>,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `MlasGemmU8X8KernelUdot`

```
    MLASCALL
    MlasGemmU8X8KernelUdot(
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `make`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `matrix`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `module`

```

    This module implements udot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `multiple`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## N

### `NEON`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `new`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `not`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `number`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef uint8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef uint8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `odd`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `one`

```
    //
    // Process one row of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `operation`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `order`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `output`

```
        //
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `PackedCountK`

```
        int32_t* C,
        size_t PackedCountK,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{ 24, 128, 384 };
};
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `PackedVector`

```

            uint8x16_t PackedVector = vld1q_u8(PaddedMatrixAData);
            vst1q_u8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `PaddedMatrixAData`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    uint8_t PaddedMatrixAData[16];

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `PaddedMatrixBData`

```
        size_t k = CountK;
        uint8_t PaddedMatrixBData[32];
        uint32x4_t ColumnSums[2];
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Process`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `packed`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `pad`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `padded`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `padded_end`

```
            uint8_t* padded = PaddedMatrixBData;
            uint8_t* padded_end = padded + CountN;

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `pairwise`

```
        // all build environments using VS2019 have the up-to-date arm64_neon.h,
        // so fallback to pairwise addition.
        RowSums = vpaddq...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `pattern`

```
    // a series of 16 byte vectors where four rows are interleaved with the
    // following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `processed`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `prototypes`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements udot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_udot.cpp

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `qgemm_kernel_udot`

```

    qgemm_kernel_udot.cpp

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## R

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `RowSumVector`

```
        size_t ldc,
        const int32_t* RowSumVector,
        const int32_t* ColumnSumVector,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `RowSums`

```
        size_t k = CountK;
        uint32x4_t RowSums0 = vmovq_n_u32(0);
        uint32x4_t RowSums1 = vmovq_n_u32(0);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `RowSums0`

```
        size_t k = CountK;
        uint32x4_t RowSums0 = vmovq_n_u32(0);
        uint32x4_t RowSums1 = vmovq_n_u32(0);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `RowSums1`

```
        uint32x4_t RowSums0 = vmovq_n_u32(0);
        uint32x4_t RowSums1 = vmovq_n_u32(0);

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `registers`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `reinterpret_cast`

```
        while (k >= 16) {
            uint32x4_t v0 = vld1q_u32(reinterpret_cast<const uint32_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `remaining`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `repeated`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `return`

```

    return ZeroPointB;
}
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `routines`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `row`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `rows`

```
    //
    // Process 8 rows of matrix A.
    // 
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## S

### `Signed`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `series`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `share`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `size_t`

```

    size_t
    MLASCALL
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `stack`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 256 };
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_U8X8_KERNEL_UDOT
{
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## T

### `The`

```
    //
    // The buffer is packed as a series of 16 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `This`

```

    This module implements udot QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `then`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `times`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `two`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `typedef`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## U

### `UDOT`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `udot`

```

    qgemm_kernel_udot.cpp

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint16x8x2_t`

```
    uint8x16x2_t zw = vzipq_u8(v02, v13);
    uint16x8x2_t zd = vzipq_u16(vreinterpretq_u16_u8(zw.val[0]), vreinterpretq_u16_u8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint32_t`

```
        while (k >= 16) {
            uint32x4_t v0 = vld1q_u32(reinterpret_cast<const uint32_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint32x2_t`

```
        size_t k = CountK;
        uint32x2_t RowSums = vmov_n_u32(0);

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint32x4_t`

```
        size_t k = CountK;
        uint32x4_t RowSums0 = vmovq_n_u32(0);
        uint32x4_t RowSums1 = vmovq_n_u32(0);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint8_t`

```
    MlasGemmU8X8KernelUdot(
        const uint8_t* A,
        const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint8x16_t`

```

            uint8x16_t PackedVector = vld1q_u8(PaddedMatrixAData);
            vst1q_u8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint8x16x2_t`

```

    uint8x16x2_t zw = vzipq_u8(v02, v13);
    uint16x8x2_t zd = vzipq_u16(vreinterpretq_u16_u8(zw.val[0]), vreinterpretq_u16_u8(zw.val[1]));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `uint8x8_t`

```

            uint8x8_t PackedVector = vld1_u8(PaddedMatrixAData);
            vst1_u8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `unsigned`

```
    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
   ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `using`

```
        // as VS2019 added new intrinsics to make the operation work. Also, not
        // all build environments using VS2019 have the up-to-date arm...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## V

### `VS2019`

```
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to make the operation work. ...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `v02`

```
{
    uint8x16_t v02 = veorq_u8(vcombine_u8(BytesRow[0], BytesRow[2]), BitFlipVector);
    uint8x16_t v13 = veorq_u8(vcombine_u8(BytesRow[1], BytesRow...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `v13`

```
    uint8x16_t v02 = veorq_u8(vcombine_u8(BytesRow[0], BytesRow[2]), BitFlipVector);
    uint8x16_t v13 = veorq_u8(vcombine_u8(BytesRow[1], BytesRow[3...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vaddvq_u32`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `val`

```
    uint8x16x2_t zw = vzipq_u8(v02, v13);
    uint16x8x2_t zd = vzipq_u16(vreinterpretq_u16_u8(zw.val[0]), vreinterpretq_u16_u8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vcombine_u8`

```
{
    uint8x16_t v02 = veorq_u8(vcombine_u8(BytesRow[0], BytesRow[2]), BitFlipVector);
    uint8x16_t v13 = veorq_u8(vcombine_u8(BytesRow[1], BytesRow...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vdupq_n_u8`

```
    const uint8x16_t ZeroVector = vmovq_n_u8(0);
    const uint8x16_t BitFlipVector = vdupq_n_u8(BIsSigned ? 0x80 : 0);
    uint8x8_t BytesRow[4];
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vector`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vectors`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `veorq_u8`

```
{
    uint8x16_t v02 = veorq_u8(vcombine_u8(BytesRow[0], BytesRow[2]), BitFlipVector);
    uint8x16_t v13 = veorq_u8(vcombine_u8(BytesRow[1], BytesRow...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vget_low_u8`

```
            BytesRow[0] = vld1_u8(&b[ldb * 0]);
            BytesRow[1] = (k >= 2) ? vld1_u8(&b[ldb * 1]) : vget_low_u8(BitFlipVector);
            By...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vld1_u8`

```

            RowSums = vpadal_u16(RowSums, vpaddl_u8(vld1_u8(D)));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vld1q_u32`

```
        while (k >= 16) {
            uint32x4_t v0 = vld1q_u32(reinterpret_cast<const uint32_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vld1q_u8`

```

            RowSums0 = vpadalq_u16(RowSums0, vpaddlq_u8(vld1q_u8(D)));
            RowSums1 = vpadalq_u16(RowSums1, vpaddlq_u8(vld1q_u8(&D[16])));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vmov_n_u32`

```
        size_t k = CountK;
        uint32x2_t RowSums = vmov_n_u32(0);

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vmov_n_u8`

```

            vst1_u8(PaddedMatrixAData, vmov_n_u8(0));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vmovq_n_u32`

```
        size_t k = CountK;
        uint32x4_t RowSums0 = vmovq_n_u32(0);
        uint32x4_t RowSums1 = vmovq_n_u32(0);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vmovq_n_u8`

```

            vst1q_u8(d, vmovq_n_u8(0));
            vst1q_u8(&d[16], vmovq_n_u8(0));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `void`

```
template<>
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_UDOT>(
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vpadal_u16`

```

            RowSums = vpadal_u16(RowSums, vpaddl_u8(vld1_u8(D)));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vpadalq_u16`

```

            RowSums0 = vpadalq_u16(RowSums0, vpaddlq_u8(vreinterpretq_u8_u32(v0)));
            RowSums0 = vpadalq_u16(RowSums0, vpaddlq_u8(vreinterp...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vpaddl_u8`

```

            RowSums = vpadal_u16(RowSums, vpaddl_u8(vld1_u8(D)));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vpaddlq_u8`

```

            RowSums0 = vpadalq_u16(RowSums0, vpaddlq_u8(vreinterpretq_u8_u32(v0)));
            RowSums0 = vpadalq_u16(RowSums0, vpaddlq_u8(vreinterp...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vpaddq_u32`

```
        // so fallback to pairwise addition.
        RowSums = vpaddq_u32(RowSums, RowSums);
        RowSums = vpaddq_u32(RowSums, RowSums);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vreinterpret_s32_u32`

```

        vst1_s32(RowSumBuffer, vreinterpret_s32_u32(RowSums));
        RowSumBuffer += 2;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vreinterpretq_s32_u32`

```

        vst1q_s32(RowSumBuffer, vreinterpretq_s32_u32(RowSums0));
        vst1q_s32(&RowSumBuffer[4], vreinterpretq_s32_u32(RowSums1));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vreinterpretq_u16_u8`

```
    uint8x16x2_t zw = vzipq_u8(v02, v13);
    uint16x8x2_t zd = vzipq_u16(vreinterpretq_u16_u8(zw.val[0]), vreinterpretq_u16_u8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vreinterpretq_u8_u16`

```

    vst1q_u8(&D[0], vreinterpretq_u8_u16(zd.val[0]));
    vst1q_u8(&D[16], vreinterpretq_u8_u16(zd.val[1]));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vreinterpretq_u8_u32`

```

            vst1q_u8(&D[0], vreinterpretq_u8_u32(v0));
            vst1q_u8(&D[16], vreinterpretq_u8_u32(v4));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vst1_s32`

```

        vst1_s32(RowSumBuffer, vreinterpret_s32_u32(RowSums));
        RowSumBuffer += 2;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vst1_u8`

```

            vst1_u8(PaddedMatrixAData, vmov_n_u8(0));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vst1q_lane_u32`

```
        RowSums = vpaddq_u32(RowSums, RowSums);
        vst1q_lane_u32(reinterpret_cast<uint32_t*>(RowSumBuffer), RowSums, 0);
#else
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vst1q_s32`

```

        vst1q_s32(RowSumBuffer, vreinterpretq_s32_u32(RowSums0));
        vst1q_s32(&RowSumBuffer[4], vreinterpretq_s32_u32(RowSums1));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vst1q_u8`

```

            vst1q_u8(&D[0], vreinterpretq_u8_u32(v0));
            vst1q_u8(&D[16], vreinterpretq_u8_u32(v4));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vzip1q_u32`

```

            uint32x4_t z0 = vzip1q_u32(v0, v2);
            uint32x4_t z1 = vzip2q_u32(v0, v2);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vzip2q_u32`

```
            uint32x4_t z0 = vzip1q_u32(v0, v2);
            uint32x4_t z1 = vzip2q_u32(v0, v2);
            uint32x4_t z2 = vzip1q_u32(v1, v3);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vzipq_u16`

```
    uint8x16x2_t zw = vzipq_u8(v02, v13);
    uint16x8x2_t zd = vzipq_u16(vreinterpretq_u16_u8(zw.val[0]), vreinterpretq_u16_u8(zw.val[1]));

```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `vzipq_u8`

```

    uint8x16x2_t zw = vzipq_u8(v02, v13);
    uint16x8x2_t zd = vzipq_u16(vreinterpretq_u16_u8(zw.val[0]), vreinterpretq_u16_u8(zw.val[1]));
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## W

### `where`

```
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interleaved wi...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `while`

```

    while (CountM >= 8) {
        const uint8_t* a0 = A;
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `with`

```
    // 
    // DOT kernels load 8x4 block of A with two vector registers. So A is packed
    // a series of 16 byte vectors where four rows are interl...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `work`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `workaround`

```
#if defined(_M_ARM64)
        // N.B. The workaround of defining a local vaddvq_u32 doesn't work here
        // as VS2019 added new intrinsics to mak...
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `write`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `written`

```
//
// Define the prototypes of the NEON UDOT routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


## Z

### `Zero`

```
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
        bool ZeroMode
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `ZeroMode`

```
        const int32_t* ZeroPointB,
        bool ZeroMode
        );
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `ZeroPointB`

```
        const int32_t* ColumnSumVector,
        const int32_t* ZeroPointB,
        bool ZeroMode
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `ZeroVector`

```
{
    const uint8x16_t ZeroVector = vmovq_n_u8(0);
    const uint8x16_t BitFlipVector = vdupq_n_u8(BIsSigned ? 0x80 : 0);
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `zero`

```
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)

### `zeroes`

```
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_udot_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
