# Keywords Index: qgemm_kernel_sse41.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_sse41.cpp`
**Total Keywords:** 196

---


## A

### `ABroadcast`

```
MlasGemmU8X8MultiplyAccumulateRowSse41(
    __m128i ABroadcast,
    const MLAS_GEMM_U8S8_KERNEL_SSE41::PackedBType* B,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `AElements`

```

            __m128i AElements = _mm_loadu_si128((__m128i*)a);
            __m128i ABroadcast;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `AIsSigned`

```
    int32_t* RowSumBuffer,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `AccumulatorValue`

```

                int32_t AccumulatorValue = _mm_cvtsi128_si32(Accumulators[0]);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Accumulators`

```
    __m128i OnesWordBroadcast,
    __m128i Accumulators[2]
)
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `accumulating`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `accumulator`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `accumulators`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `add`

```
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `after`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `aligned`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `alignment`

```
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `and`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `are`

```
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `assembly`

```
    MLAS_GEMM_U8S8_KERNEL_SSE41::PackedStrides.K,
    1  // assembly kernel M stride
};
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## B

### `BElements0`

```
{
    __m128i BElements0 = _mm_load_si128((__m128i*) & B[0]);
    __m128i BElements1 = _mm_load_si128((__m128i*) & B[16]);
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `BElements1`

```
    __m128i BElements0 = _mm_load_si128((__m128i*) & B[0]);
    __m128i BElements1 = _mm_load_si128((__m128i*) & B[16]);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `BIsSigned`

```
    int32_t* ColumnSumBuffer,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Broadcast`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Bytes`

```

            __m128i Bytes = _mm_loadl_epi64((const __m128i*) & a[0]);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `BytesRows`

```
    MLAS_GEMM_U8S8_KERNEL_SSE41::PackedBType* D,
    __m128i BytesRows[4],
    __m128i OnesByteBroadcast,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `bit`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `block`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `bool`

```
    int32_t* RowSumBuffer,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `buffer`

```
        //
        // Copy the source bytes to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `but`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `bytes`

```
        //
        // Copy the source bytes to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `ColumnSums`

```
    __m128i OnesWordBroadcast,
    __m128i ColumnSums[2]
)
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK,
    int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `CountM`

```
    size_t lda,
    size_t CountM,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `CountN`

```
    size_t ldb,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `code`

```
// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that envi...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `column`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `columns`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `const`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `copy_n`

```

            std::copy_n(&a[0], k, &D[0]);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_sse41.cpp

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `current`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## D

### `data`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to main...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `does`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## E

### `each`

```
        //
        // Broadcast each quad of 8-bit values from the matrix A and multiply
        // with the quad of 8-bit values from matrix B, and a...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `else`

```
        }
        else {

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `environment`

```
// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that envi...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `extra`

```
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## F

### `for`

```

    This module implements QGEMM kernels for sse41.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `from`

```
        //
        // Broadcast each quad of 8-bit values from the matrix A and multiply
        // with the quad of 8-bit values from matrix B, and a...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## H

### `has`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to main...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## I

### `Initialize`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Interleave`

```
{
    __m128i PairsInterleaved0 = _mm_unpacklo_epi8(BytesRows[0], BytesRows[1]);
    __m128i PairsInterleaved1 = _mm_unpacklo_epi8(BytesRows[2], Bytes...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Intermediate0`

```

    __m128i Intermediate0 = _mm_maddubs_epi16(ABroadcast, BElements0);
    __m128i Intermediate1 = _mm_maddubs_epi16(ABroadcast, BElements1);
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Intermediate1`

```
    __m128i Intermediate0 = _mm_maddubs_epi16(ABroadcast, BElements0);
    __m128i Intermediate1 = _mm_maddubs_epi16(ABroadcast, BElements1);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `implements`

```

    This module implements QGEMM kernels for sse41.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `int32_t`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `int8_t`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `intermediate`

```
        // with the quad of 8-bit values from matrix B, and add the 32-bit
        // intermediate into the accumulator registers.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `into`

```
        // with the quad of 8-bit values from matrix B, and add the 32-bit
        // intermediate into the accumulator registers.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `intrinsics`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## K

### `kernel`

```

    qgemm_kernel_sse41.cpp

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `kernels`

```

    This module implements QGEMM kernels for sse41.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `loop`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchSse41 = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_SSE41>,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MLAS_GEMM_U8S8_KERNEL_SSE41`

```

struct MLAS_GEMM_U8S8_KERNEL_SSE41
{
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MSVC`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8S8_KERNEL_SSE41>(
    MLAS_GEMM_U8S8_KERNEL_SSE41::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_U8S8_KERNEL_SSE41>(
    MLAS_GEMM_U8S8_KERNEL_SSE41::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_U8S8_KERNEL_SSE41>(
    const MLAS_GEMM_U8S8_KERNEL_SSE41::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchSse41 = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_SSE41>,
    MlasGemmQuantPackedOperation...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_SSE41>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_U8S8_KERNEL_SSE41>,
    MlasGemmQuantCopyPackB<MLA...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmU8S8DispatchSse41`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchSse41 = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_SSE41>,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmU8X8CopyPackBProcessSse41`

```
void
MlasGemmU8X8CopyPackBProcessSse41(
    MLAS_GEMM_U8S8_KERNEL_SSE41::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `MlasGemmU8X8MultiplyAccumulateRowSse41`

```
void
MlasGemmU8X8MultiplyAccumulateRowSse41(
    __m128i ABroadcast,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `maintain`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `matrix`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `min`

```

            size_t k = std::min(CountK, MLAS_GEMM_U8S8_KERNEL_SSE41::PackedK);
            CountK -= k;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `module`

```

    This module implements QGEMM kernels for sse41.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `multiple`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `multiply`

```
        //
        // Broadcast each quad of 8-bit values from the matrix A and multiply
        // with the quad of 8-bit values from matrix B, and a...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `not`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `nullptr`

```

        if (ZeroPointB != nullptr) {
            Accumulators[0] = _mm_mullo_epi32(Accumulators[0], _mm_loadu_si128((const __m128i*) & ZeroPointB[0])...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `OnesByteBroadcast`

```
    __m128i BytesRows[4],
    __m128i OnesByteBroadcast,
    __m128i OnesWordBroadcast,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `OnesWordBroadcast`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Output`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `only`

```
// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that envi...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `optionally`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `ordering`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to main...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `output`

```
            //
            // Output the remaining partial output block.
            //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{ 24, 128, 128 };
};
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PaddedMatrixBData`

```
        __m128i ColumnSums[2];
        uint8_t PaddedMatrixBData[32];

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PairsInterleaved0`

```
{
    __m128i PairsInterleaved0 = _mm_unpacklo_epi8(BytesRows[0], BytesRows[1]);
    __m128i PairsInterleaved1 = _mm_unpacklo_epi8(BytesRows[2], Bytes...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PairsInterleaved1`

```
    __m128i PairsInterleaved0 = _mm_unpacklo_epi8(BytesRows[0], BytesRows[1]);
    __m128i PairsInterleaved1 = _mm_unpacklo_epi8(BytesRows[2], BytesRo...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PairwiseAdd0`

```

    __m128i PairwiseAdd0 = _mm_maddubs_epi16(OnesByteBroadcast, QuadsInterleaved0);
    __m128i PairwiseAdd1 = _mm_maddubs_epi16(OnesByteBroadcast, Q...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `PairwiseAdd1`

```
    __m128i PairwiseAdd0 = _mm_maddubs_epi16(OnesByteBroadcast, QuadsInterleaved0);
    __m128i PairwiseAdd1 = _mm_maddubs_epi16(OnesByteBroadcast, Qu...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Process`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `packed`

```
        //
        // Copy the source bytes to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `padded`

```
        // but CountK is aligned up to a multiple of 4 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `partial`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements QGEMM kernels for sse41.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `QuadsInterleaved0`

```

    __m128i QuadsInterleaved0 = _mm_unpacklo_epi16(PairsInterleaved0, PairsInterleaved1);
    __m128i QuadsInterleaved1 = _mm_unpackhi_epi16(PairsInt...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `QuadsInterleaved1`

```
    __m128i QuadsInterleaved0 = _mm_unpacklo_epi16(PairsInterleaved0, PairsInterleaved1);
    __m128i QuadsInterleaved1 = _mm_unpackhi_epi16(PairsInte...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_sse41.cpp

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `qgemm_kernel_sse41`

```

    qgemm_kernel_sse41.cpp

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `quad`

```
        //
        // Broadcast each quad of 8-bit values from the matrix A and multiply
        // with the quad of 8-bit values from matrix B, and a...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## R

### `Reduce`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `ReductionVector`

```
        size_t k = CountK;
        __m128i ReductionVector = ZeroVector;

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `registers`

```
        // with the quad of 8-bit values from matrix B, and add the 32-bit
        // intermediate into the accumulator registers.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `remaining`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `require`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `restrict`

```
// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that envi...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `return`

```

    return 1;
}
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `row`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `rows`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## S

### `SSE`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `same`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to main...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `single`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `size_t`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `source`

```
        //
        // Copy the source bytes to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `sse41`

```

    qgemm_kernel_sse41.cpp

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `stack`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `std`

```

            std::copy_n(&a[0], k, &D[0]);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `stride`

```
    MLAS_GEMM_U8S8_KERNEL_SSE41::PackedStrides.K,
    1  // assembly kernel M stride
};
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_U8S8_KERNEL_SSE41
{
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `sums`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## T

### `The`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 4 to main...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `This`

```

    This module implements QGEMM kernels for sse41.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `template`

```

template<>
void
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `that`

```
// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that envi...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `this`

```
// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that envi...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `turning`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `typedef`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## U

### `uint8_t`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `use`

```

// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that env...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## V

### `values`

```
        //
        // Broadcast each quad of 8-bit values from the matrix A and multiply
        // with the quad of 8-bit values from matrix B, and a...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `void`

```
template<>
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8S8_KERNEL_SSE41>(
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## W

### `Windows`

```
// N.B. MSVC does not require turning on SSE 4.1 intrinsics and the current use
// for this code is Windows only, so restrict this kernel to that envi...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `Words`

```

            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);
            ReductionVector = _mm_add_epi32(ReductionVector, _mm_madd_epi16(Words, ...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `while`

```

    while (CountM > 0) {

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `with`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `write`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## Z

### `ZeroMode`

```
    const int32_t* ZeroPointB,
    bool ZeroMode
    )
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `ZeroPointB`

```
    const int32_t* ColumnSumBuffer,
    const int32_t* ZeroPointB,
    bool ZeroMode
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `ZeroVector`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `zero`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


## _

### `__m128i`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_add_epi32`

```
            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);
            ReductionVector = _mm_add_epi32(ReductionVector, _mm_madd_epi16(Words, O...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_cvtsi128_si32`

```

        *RowSumBuffer++ = _mm_cvtsi128_si32(ReductionVector);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_hadd_epi32`

```

        ReductionVector = _mm_hadd_epi32(ReductionVector, ReductionVector);
        ReductionVector = _mm_hadd_epi32(ReductionVector, ReductionVector...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_load_si128`

```
{
    __m128i BElements0 = _mm_load_si128((__m128i*) & B[0]);
    __m128i BElements1 = _mm_load_si128((__m128i*) & B[16]);
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_loadl_epi64`

```

            __m128i Bytes = _mm_loadl_epi64((const __m128i*) & a[0]);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_loadu_si128`

```
        if (ZeroPointB != nullptr) {
            Accumulators[0] = _mm_mullo_epi32(Accumulators[0], _mm_loadu_si128((const __m128i*) & ZeroPointB[0]))...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_madd_epi16`

```
            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);
            ReductionVector = _mm_add_epi32(ReductionVector, _mm_madd_epi16(Words, O...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_maddubs_epi16`

```

    __m128i PairwiseAdd0 = _mm_maddubs_epi16(OnesByteBroadcast, QuadsInterleaved0);
    __m128i PairwiseAdd1 = _mm_maddubs_epi16(OnesByteBroadcast, Q...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_mullo_epi32`

```
        if (ZeroPointB != nullptr) {
            Accumulators[0] = _mm_mullo_epi32(Accumulators[0], _mm_loadu_si128((const __m128i*) & ZeroPointB[0]))...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_set1_epi16`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_set1_epi32`

```

        Accumulators[0] = _mm_set1_epi32(RowSumBuffer[0]);
        Accumulators[1] = Accumulators[0];
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_set1_epi8`

```
{
    const __m128i OnesByteBroadcast = _mm_set1_epi8(1);
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_setzero_si128`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_shuffle_epi32`

```

            ABroadcast = _mm_shuffle_epi32(AElements, _MM_SHUFFLE(0, 0, 0, 0));
            MlasGemmU8X8MultiplyAccumulateRowSse41(ABroadcast, &B[0],...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_storel_epi64`

```

            _mm_storel_epi64((__m128i*) & D[0], Bytes);

```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_storeu_si128`

```

    _mm_storeu_si128((__m128i*) & D[0], QuadsInterleaved0);
    _mm_storeu_si128((__m128i*) & D[16], QuadsInterleaved1);
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_unpackhi_epi16`

```
    __m128i QuadsInterleaved0 = _mm_unpacklo_epi16(PairsInterleaved0, PairsInterleaved1);
    __m128i QuadsInterleaved1 = _mm_unpackhi_epi16(PairsInte...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_unpacklo_epi16`

```

    __m128i QuadsInterleaved0 = _mm_unpacklo_epi16(PairsInterleaved0, PairsInterleaved1);
    __m128i QuadsInterleaved1 = _mm_unpackhi_epi16(PairsInt...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)

### `_mm_unpacklo_epi8`

```

            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);
            ReductionVector = _mm_add_epi32(ReductionVector, _mm_madd_epi16(Words, ...
```

[↑ Back to docs](qgemm_kernel_sse41_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
