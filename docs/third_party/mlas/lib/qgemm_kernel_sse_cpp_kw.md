# Keywords Index: qgemm_kernel_sse.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_sse.cpp`
**Total Keywords:** 198

---


## A

### `ABroadcast`

```
MlasGemmU8X8MultiplyAccumulateRowSse(
    __m128i ABroadcast,
    const int16_t* B,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `AElements`

```

            __m128i AElements = _mm_loadu_si128((__m128i*)a);
            __m128i ABroadcast;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `AIsSigned`

```
    int32_t* RowSumBuffer,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `AccumulatorValue`

```

                int32_t AccumulatorValue = _mm_cvtsi128_si32(Accumulators[0]);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Accumulators`

```
    const int16_t* B,
    __m128i Accumulators[2]
)
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `accumulated`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `accumulating`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `accumulator`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `accumulators`

```
        // accumulator. CountK cannot be greater than 128 to avoid overflowing
        // these signed 16-bit accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `add`

```
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);
    uint8_t PaddedMatrixAData[8] = { 0 };

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `after`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `aligned`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `alignment`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `also`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `and`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `are`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `assembly`

```
    0,
    1  // assembly kernel M stride
};
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `avoid`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## B

### `BElements0`

```
{
    __m128i BElements0 = _mm_load_si128((__m128i*) & B[0]);
    __m128i BElements1 = _mm_load_si128((__m128i*) & B[8]);
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `BElements1`

```
    __m128i BElements0 = _mm_load_si128((__m128i*) & B[0]);
    __m128i BElements1 = _mm_load_si128((__m128i*) & B[8]);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `BIsSigned`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `BitFlipVector`

```
    __m128i BytesRow1,
    __m128i BitFlipVector,
    __m128i ColumnSums[2]
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Broadcast`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);
    uint8_t PaddedMatrixAData[8] = { 0 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Bytes`

```

            __m128i Bytes = _mm_loadl_epi64((const __m128i*) & a[0]);
            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `BytesInterleaved`

```
{
    __m128i BytesInterleaved = _mm_unpacklo_epi8(BytesRow0, BytesRow1);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `BytesRow0`

```
    MLAS_GEMM_U8X8_KERNEL_SSE::PackedBType* D,
    __m128i BytesRow0,
    __m128i BytesRow1,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `BytesRow1`

```
    __m128i BytesRow0,
    __m128i BytesRow1,
    __m128i BitFlipVector,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `bcopy`

```

            const uint8_t* bcopy = b;
            uint8_t* padded = PaddedMatrixBData;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `bit`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `bits`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `block`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `bool`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `buffer`

```
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `but`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `bytes`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ColumnSums`

```
    __m128i BitFlipVector,
    __m128i ColumnSums[2]
)
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK,
    int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `CountM`

```
    size_t lda,
    size_t CountM,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `CountN`

```
    size_t ldb,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `cannot`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `column`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `columns`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `const`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_sse.cpp

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## D

### `data`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## E

### `each`

```
        //
        // Broadcast each pair of 16-bit values from the matrix A and multiply
        // with the pair of 16-bit values from matrix B, and...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `else`

```
        }
        else {

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `extend`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `extended`

```
        //
        // These values are also zero-extended and accumulated into an
        // intermediate per-column accumulator. CountK cannot be gre...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `extra`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## F

### `for`

```

    This module implements QGEMM kernels for sse.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `from`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## G

### `greater`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## H

### `has`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## I

### `Initialize`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Interleave`

```
{
    __m128i BytesInterleaved = _mm_unpacklo_epi8(BytesRow0, BytesRow1);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `implements`

```

    This module implements QGEMM kernels for sse.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `int16_t`

```
{
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `int32_t`

```
MLAS_FORCEINLINE constexpr
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_SSE>(
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `int8_t`

```
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `intermediate`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `into`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `iteration`

```
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next iteration.
         ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## K

### `kernel`

```

    qgemm_kernel_sse.cpp

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `kernels`

```

    This module implements QGEMM kernels for sse.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `loop`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE constexpr
int32_t
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchSse = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_SSE>,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MLAS_GEMM_U8X8_KERNEL_SSE`

```

struct MLAS_GEMM_U8X8_KERNEL_SSE
{
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_SSE>(
    MLAS_GEMM_U8X8_KERNEL_SSE::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_U8X8_KERNEL_SSE>(
    MLAS_GEMM_U8X8_KERNEL_SSE::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_SSE>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_U8X8_KERNEL_SSE>(
    const MLAS_GEMM_U8X8_KERNEL_SSE::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchSse = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_SSE>,
    nullptr,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmU8X8CopyPackBProcessSse`

```
void
MlasGemmU8X8CopyPackBProcessSse(
    MLAS_GEMM_U8X8_KERNEL_SSE::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmU8X8DispatchSse`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchSse = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_SSE>,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `MlasGemmU8X8MultiplyAccumulateRowSse`

```
void
MlasGemmU8X8MultiplyAccumulateRowSse(
    __m128i ABroadcast,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `maintain`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `matrix`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `module`

```

    This module implements QGEMM kernels for sse.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `multiple`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `multiply`

```
        //
        // Broadcast each pair of 16-bit values from the matrix A and multiply
        // with the pair of 16-bit values from matrix B, and...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `next`

```
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next iteration.
         ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `nullptr`

```

        if (ZeroPointB != nullptr) {

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `OnesWordBroadcast`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);
    uint8_t PaddedMatrixAData[8] = { 0 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Output`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `optionally`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ordering`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `output`

```
            //
            // Output the remaining partial output block.
            //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `overflowing`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `PackedBType`

```
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{0, 0, 0};
};
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `PaddedMatrixAData`

```
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);
    uint8_t PaddedMatrixAData[8] = { 0 };

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `PaddedMatrixBData`

```
        __m128i ColumnSums[2];
        uint8_t PaddedMatrixBData[16];

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Process`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `packed`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `padded`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `padded_end`

```
            uint8_t* padded = PaddedMatrixAData;
            uint8_t* padded_end = padded + k;

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `pair`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `pairs`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `partial`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `per`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements QGEMM kernels for sse.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_sse.cpp

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `qgemm_kernel_sse`

```

    qgemm_kernel_sse.cpp

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## R

### `Reduce`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ReductionVector`

```
        size_t k = CountK;
        __m128i ReductionVector = ZeroVector;

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `RowSumValue`

```

        int32_t RowSumValue = RowSumBuffer[0];

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `registers`

```
        // with the pair of 16-bit values from matrix B, and add the 32-bit
        // intermediate into the accumulator registers.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `remaining`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `return`

```

    return ZeroPointB;
}
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `rotate`

```
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next iteration.
         ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `row`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `rows`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## S

### `ScaledRowSumBuffer`

```

            int32_t ScaledRowSumBuffer[8];

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `same`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `signed`

```
        // accumulator. CountK cannot be greater than 128 to avoid overflowing
        // these signed 16-bit accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `single`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `size_t`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `source`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `sse`

```

    qgemm_kernel_sse.cpp

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `stack`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `stride`

```
    0,
    1  // assembly kernel M stride
};
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_U8X8_KERNEL_SSE
{
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `sums`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## T

### `The`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `These`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `This`

```

    This module implements QGEMM kernels for sse.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE constexpr
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `than`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `these`

```
        // accumulator. CountK cannot be greater than 128 to avoid overflowing
        // these signed 16-bit accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `typedef`

```
{
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## U

### `uint8_t`

```
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `using`

```
        //
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## V

### `values`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `vector`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `void`

```
template<>
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_SSE>(
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## W

### `Words`

```
            __m128i Bytes = _mm_loadl_epi64((const __m128i*) & a[0]);
            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `WordsInterleaved0`

```

    __m128i WordsInterleaved0 = _mm_srai_epi16(_mm_unpacklo_epi8(BytesInterleaved, BytesInterleaved), 8);
    __m128i WordsInterleaved1 = _mm_srai_ep...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `WordsInterleaved1`

```
    __m128i WordsInterleaved0 = _mm_srai_epi16(_mm_unpacklo_epi8(BytesInterleaved, BytesInterleaved), 8);
    __m128i WordsInterleaved1 = _mm_srai_epi...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `while`

```

    while (CountM > 0) {

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `with`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `write`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## Z

### `Zero`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_SSE>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ZeroMode`

```
    const int32_t* ZeroPointB,
    bool ZeroMode
    )
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_SSE>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `ZeroVector`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `zero`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


## _

### `__m128i`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_add_epi16`

```

            ReductionVector = _mm_add_epi16(ReductionVector, Words);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_add_epi32`

```
        ReductionVector = _mm_madd_epi16(ReductionVector, OnesWordBroadcast);
        ReductionVector = _mm_add_epi32(ReductionVector,
               ...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_cvtsi128_si32`

```
            for (size_t pairs = (k + 1) / 2; pairs > 0; pairs--) {
                *((int32_t*)D) = _mm_cvtsi128_si32(Words);
                D += 2;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_load_si128`

```
{
    __m128i BElements0 = _mm_load_si128((__m128i*) & B[0]);
    __m128i BElements1 = _mm_load_si128((__m128i*) & B[8]);
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_loadl_epi64`

```

            __m128i Bytes = _mm_loadl_epi64((const __m128i*) & a[0]);
            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_loadu_si128`

```

            Accumulators[0] = _mm_loadu_si128((__m128i*) & ScaledRowSumBuffer[0]);
            Accumulators[1] = _mm_loadu_si128((__m128i*) & ScaledR...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_madd_epi16`

```

        ReductionVector = _mm_madd_epi16(ReductionVector, OnesWordBroadcast);
        ReductionVector = _mm_add_epi32(ReductionVector,
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_set1_epi16`

```
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);
    uint8_t PaddedMatrixAData[8] = { 0 };
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_set1_epi32`

```
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1);
    const __m128i BitFlipVector = _mm_set1_epi32(BIsSigned ? 0 : 0x80808080);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_setzero_si128`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const __m128i ZeroVector = _mm_setzero_si128();
    const __m128i OnesWordBroadcast = _mm_set1_epi16(1...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_shuffle_epi32`

```
                D += 2;
                Words = _mm_shuffle_epi32(Words, _MM_SHUFFLE(0, 3, 2, 1));
            }
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_srai_epi16`

```

    __m128i WordsInterleaved0 = _mm_srai_epi16(_mm_unpacklo_epi8(BytesInterleaved, BytesInterleaved), 8);
    __m128i WordsInterleaved1 = _mm_srai_ep...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_storel_epi64`

```

                _mm_storel_epi64((__m128i*) & C[0], Accumulators[0]);
                C += 2;
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_storeu_si128`

```

            _mm_storeu_si128((__m128i*) & D[0], Words);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_unpackhi_epi8`

```
    __m128i WordsInterleaved0 = _mm_srai_epi16(_mm_unpacklo_epi8(BytesInterleaved, BytesInterleaved), 8);
    __m128i WordsInterleaved1 = _mm_srai_epi...
```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_unpacklo_epi8`

```
            __m128i Bytes = _mm_loadl_epi64((const __m128i*) & a[0]);
            __m128i Words = _mm_unpacklo_epi8(Bytes, ZeroVector);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)

### `_mm_xor_si128`

```

    BytesInterleaved = _mm_xor_si128(BytesInterleaved, BitFlipVector);

```

[↑ Back to docs](qgemm_kernel_sse_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
