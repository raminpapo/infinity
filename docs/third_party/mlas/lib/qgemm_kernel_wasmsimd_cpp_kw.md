# Keywords Index: qgemm_kernel_wasmsimd.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_wasmsimd.cpp`
**Total Keywords:** 201

---


## A

### `ABroadcast`

```
MlasGemmU8X8MultiplyAccumulateRowWasmSimd(
    v128_t ABroadcast,
    const int16_t* B,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `AElements`

```

            v128_t AElements = wasm_v128_load((v128_t*)a);
            v128_t ABroadcast;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `AIsSigned`

```
    int32_t* RowSumBuffer,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `AccumulatorValue`

```

                int32_t AccumulatorValue = wasm_i32x4_extract_lane(Accumulators[0], 0);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Accumulators`

```
    const int16_t* B,
    v128_t Accumulators[2]
)
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `accumulated`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `accumulating`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `accumulator`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `accumulators`

```
        // accumulator. CountK cannot be greater than 128 to avoid overflowing
        // these signed 16-bit accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `add`

```
    const v128_t OnesWordBroadcast = wasm_i16x8_splat(1);
    uint8_t PaddedMatrixAData[8] = { 0 };

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `after`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `aligned`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `alignment`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `also`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `and`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `are`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `avoid`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## B

### `BElements0`

```
{
    v128_t BElements0 = wasm_v128_load(&B[0]);
    v128_t BElements1 = wasm_v128_load(&B[8]);
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `BElements1`

```
    v128_t BElements0 = wasm_v128_load(&B[0]);
    v128_t BElements1 = wasm_v128_load(&B[8]);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `BIsSigned`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `BitFlipVector`

```
    v128_t BytesRow1,
    v128_t BitFlipVector,
    v128_t ColumnSums[2]
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Broadcast`

```
    const v128_t ZeroVector = wasm_i64x2_const(0, 0);
    const v128_t OnesWordBroadcast = wasm_i16x8_splat(1);
    uint8_t PaddedMatrixAData[8] = { 0...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Bytes`

```

            v128_t Bytes = wasm_v128_load64_zero(&a[0]);
            v128_t Words = wasm_i8x16_unpacklo(Bytes, ZeroVector);
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `BytesInterleaved`

```
{
    v128_t BytesInterleaved = wasm_i8x16_unpacklo(BytesRow0, BytesRow1);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `BytesRow0`

```
    MLAS_GEMM_U8X8_KERNEL_WASMSIMD::PackedBType* D,
    v128_t BytesRow0,
    v128_t BytesRow1,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `BytesRow1`

```
    v128_t BytesRow0,
    v128_t BytesRow1,
    v128_t BitFlipVector,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `bcopy`

```

            const uint8_t* bcopy = b;
            uint8_t* padded = PaddedMatrixBData;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `bit`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `bits`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `block`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `bool`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `buffer`

```
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `but`

```
// wasm implementation of "_mm_unpacklo_epi8"
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpacklo(v128_t a, v128_t b) {
    ret...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `bytes`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ColumnSums`

```
    v128_t BitFlipVector,
    v128_t ColumnSums[2]
)
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK,
    int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `CountM`

```
    size_t lda,
    size_t CountM,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `CountN`

```
    size_t ldb,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `cannot`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `column`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `columns`

```
    //
    // Process 8 columns of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `const`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_wasmsimd.cpp

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## D

### `data`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## E

### `each`

```
        //
        // Broadcast each pair of 16-bit values from the matrix A and multiply
        // with the pair of 16-bit values from matrix B, and...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `else`

```
        }
        else {

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `extend`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `extended`

```
        //
        // These values are also zero-extended and accumulated into an
        // intermediate per-column accumulator. CountK cannot be gre...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `extra`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## F

### `for`

```

    This module implements QGEMM kernel for WebAssembly SIMD128.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `from`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## G

### `greater`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## H

### `has`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## I

### `Initialize`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Interleave`

```
{
    v128_t BytesInterleaved = wasm_i8x16_unpacklo(BytesRow0, BytesRow1);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `implementation`

```

// wasm implementation of "_mm_unpacklo_epi8"
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpacklo(v128_t a, v128_t b) {
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `implements`

```

    This module implements QGEMM kernel for WebAssembly SIMD128.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `int16_t`

```
{
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `int32_t`

```
MLAS_FORCEINLINE
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `int8_t`

```
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `intermediate`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `into`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `iteration`

```
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next iteration.
         ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## K

### `kernel`

```

    qgemm_kernel_wasmsimd.cpp

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `loop`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE
int32_t
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchWasmSimd = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MLAS_GEMM_U8X8_KERNEL_WASMSIMD`

```

struct MLAS_GEMM_U8X8_KERNEL_WASMSIMD
{
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const v128_t ZeroVector = wasm_i64x2_const(0, 0);
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
    MLAS_GEMM_U8X8_KERNEL_WASMSIMD::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
    MLAS_GEMM_U8X8_KERNEL_WASMSIMD::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
    const MLAS_GEMM_U8X8_KERNEL_WASMSIMD::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchWasmSimd = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>,
    nullptr,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmU8X8CopyPackBProcessWasmSimd`

```
void
MlasGemmU8X8CopyPackBProcessWasmSimd(
    MLAS_GEMM_U8X8_KERNEL_WASMSIMD::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmU8X8DispatchWasmSimd`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchWasmSimd = {
    MlasGemmQuantOperation<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `MlasGemmU8X8MultiplyAccumulateRowWasmSimd`

```
void
MlasGemmU8X8MultiplyAccumulateRowWasmSimd(
    v128_t ABroadcast,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `maintain`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `matrix`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `module`

```

    This module implements QGEMM kernel for WebAssembly SIMD128.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `multiple`

```
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `multiply`

```
        //
        // Broadcast each pair of 16-bit values from the matrix A and multiply
        // with the pair of 16-bit values from matrix B, and...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `next`

```
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next iteration.
         ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `nullptr`

```

        if (ZeroPointB != nullptr) {

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `OnesWordBroadcast`

```
    const v128_t ZeroVector = wasm_i64x2_const(0, 0);
    const v128_t OnesWordBroadcast = wasm_i16x8_splat(1);
    uint8_t PaddedMatrixAData[8] = { 0...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Output`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `optionally`

```
        //
        // Output the accumulator block after optionally accumulating the values
        // from matrix C.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ordering`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `output`

```
            //
            // Output the remaining partial output block.
            //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `overflowing`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `PackedBType`

```
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{0, 0, 0};
};
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `PaddedMatrixAData`

```
    const v128_t OnesWordBroadcast = wasm_i16x8_splat(1);
    uint8_t PaddedMatrixAData[8] = { 0 };

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `PaddedMatrixBData`

```
        v128_t ColumnSums[2];
        uint8_t PaddedMatrixBData[16];

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Process`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `packed`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `padded`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `padded_end`

```
            uint8_t* padded = PaddedMatrixAData;
            uint8_t* padded_end = padded + k;

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `pair`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `pairs`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `partial`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `per`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements QGEMM kernel for WebAssembly SIMD128.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_wasmsimd.cpp

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `qgemm_kernel_wasmsimd`

```

    qgemm_kernel_wasmsimd.cpp

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## R

### `Reduce`

```
        //
        // Reduce the partial accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ReductionVector`

```
        size_t k = CountK;
        v128_t ReductionVector = ZeroVector;

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `RowSumValue`

```

        int32_t RowSumValue = RowSumBuffer[0];

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `registers`

```
        // with the pair of 16-bit values from matrix B, and add the 32-bit
        // intermediate into the accumulator registers.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `remaining`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `return`

```
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpacklo(v128_t a, v128_t b) {
    return wasm_i8x16_shuffle(a, b, 0, 16, 1, 17, 2, ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `rotate`

```
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next iteration.
         ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `row`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `rows`

```
        //
        // Interleave rows of matrix B and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## S

### `SIMD128`

```

    This module implements QGEMM kernel for WebAssembly SIMD128.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ScaledRowSumBuffer`

```

            int32_t ScaledRowSumBuffer[8];

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `same`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `signed`

```
        // accumulator. CountK cannot be greater than 128 to avoid overflowing
        // these signed 16-bit accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `single`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `size_t`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `source`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `stack`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 2;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 12, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `stride`

```
    0,
    4 // multiple of kernel stride M
};
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_U8X8_KERNEL_WASMSIMD
{
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `sums`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## T

### `The`

```
        //
        // The packed buffer has the same data ordering as the source bytes,
        // but CountK is aligned up to a multiple of 2 to main...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `These`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `This`

```

    This module implements QGEMM kernel for WebAssembly SIMD128.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `than`

```
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 to avoid ov...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `these`

```
        // accumulator. CountK cannot be greater than 128 to avoid overflowing
        // these signed 16-bit accumulators.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `typedef`

```
{
    typedef int16_t PackedAType;
    typedef int16_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## U

### `uint8_t`

```
    typedef int16_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `using`

```
        //
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## V

### `v128_t`

```
// wasm implementation of "_mm_unpacklo_epi8"
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpacklo(v128_t a, v128_t b) {
    ret...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `values`

```
        //
        // These 16-bit values are also accumulated into an intermediate per-row
        // accumulator. CountK cannot be greater than 128 ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `vector`

```
            //
            // Copy pairs of 16-bit values from the vector to the packed
            // buffer and rotate the vector for the next itera...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `void`

```
template<>
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## W

### `WebAssembly`

```

    This module implements QGEMM kernel for WebAssembly SIMD128.

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `Words`

```
            v128_t Bytes = wasm_v128_load64_zero(&a[0]);
            v128_t Words = wasm_i8x16_unpacklo(Bytes, ZeroVector);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `WordsInterleaved0`

```

    v128_t WordsInterleaved0 = wasm_i16x8_shr(wasm_i8x16_unpacklo(BytesInterleaved, BytesInterleaved), 8);
    v128_t WordsInterleaved1 = wasm_i16x8_...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `WordsInterleaved1`

```
    v128_t WordsInterleaved0 = wasm_i16x8_shr(wasm_i8x16_unpacklo(BytesInterleaved, BytesInterleaved), 8);
    v128_t WordsInterleaved1 = wasm_i16x8_s...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm`

```

    qgemm_kernel_wasmsimd.cpp

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i16x8_add`

```

            ReductionVector = wasm_i16x8_add(ReductionVector, Words);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i16x8_shr`

```

    v128_t WordsInterleaved0 = wasm_i16x8_shr(wasm_i8x16_unpacklo(BytesInterleaved, BytesInterleaved), 8);
    v128_t WordsInterleaved1 = wasm_i16x8_...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i16x8_splat`

```
    const v128_t ZeroVector = wasm_i64x2_const(0, 0);
    const v128_t OnesWordBroadcast = wasm_i16x8_splat(1);
    uint8_t PaddedMatrixAData[8] = { 0...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i32x4_add`

```
        ReductionVector = wasm_i32x4_dot_i16x8(ReductionVector, OnesWordBroadcast);
        ReductionVector = wasm_i32x4_add(ReductionVector,
        ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i32x4_dot_i16x8`

```

        ReductionVector = wasm_i32x4_dot_i16x8(ReductionVector, OnesWordBroadcast);
        ReductionVector = wasm_i32x4_add(ReductionVector,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i32x4_extract_lane`

```
            for (size_t pairs = (k + 1) / 2; pairs > 0; pairs--) {
                *((int32_t*)D) = wasm_i32x4_extract_lane(Words, 0);
               ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i32x4_shuffle`

```
                D += 2;
                Words = wasm_i32x4_shuffle(Words, wasm_i32x4_splat(0), 1, 2, 3, 0);
            }
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i32x4_splat`

```
                D += 2;
                Words = wasm_i32x4_shuffle(Words, wasm_i32x4_splat(0), 1, 2, 3, 0);
            }
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i64x2_const`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const v128_t ZeroVector = wasm_i64x2_const(0, 0);
    const v128_t OnesWordBroadcast = wasm_i16x8_spla...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i8x16_shuffle`

```
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpacklo(v128_t a, v128_t b) {
    return wasm_i8x16_shuffle(a, b, 0, 16, 1, 17, 2, ...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i8x16_unpackhi`

```
// wasm implementation of "_mm_unpackhi_epi8"
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpackhi(v128_t a, v128_t b) {
    ret...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_i8x16_unpacklo`

```
// wasm implementation of "_mm_unpacklo_epi8"
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpacklo(v128_t a, v128_t b) {
    ret...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_v128_load`

```

            v128_t Bytes = wasm_v128_load64_zero(&a[0]);
            v128_t Words = wasm_i8x16_unpacklo(Bytes, ZeroVector);
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_v128_load64_zero`

```

            v128_t Bytes = wasm_v128_load64_zero(&a[0]);
            v128_t Words = wasm_i8x16_unpacklo(Bytes, ZeroVector);
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_v128_store`

```

            wasm_v128_store(&D[0], Words);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_v128_store64_lane`

```

                wasm_v128_store64_lane(&C[0], Accumulators[0], 0);
                C += 2;
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `wasm_v128_xor`

```

    BytesInterleaved = wasm_v128_xor(BytesInterleaved, BitFlipVector);

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `while`

```

    while (CountM > 0) {

```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `with`

```
        //
        // Initialize the accumulators with the row and column sums.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `write`

```
        //
        // Zero extend the source bytes to 16-bits and write to the packed
        // buffer.
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## Z

### `Zero`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ZeroMode`

```
    const int32_t* ZeroPointB,
    bool ZeroMode
    )
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8X8_KERNEL_WASMSIMD>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `ZeroVector`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    const v128_t ZeroVector = wasm_i64x2_const(0, 0);
    const v128_t OnesWordBroadcast = wasm_i16x8_spla...
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `zero`

```
        // but CountK is aligned up to a multiple of 2 to maintain 32-bit
        // alignment. All extra bytes are zero-padded.
        //
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


## _

### `_mm_unpackhi_epi8`

```

// wasm implementation of "_mm_unpackhi_epi8"
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpackhi(v128_t a, v128_t b) {
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)

### `_mm_unpacklo_epi8`

```

// wasm implementation of "_mm_unpacklo_epi8"
v128_t __attribute__((__always_inline__, __nodebug__)) wasm_i8x16_unpacklo(v128_t a, v128_t b) {
```

[↑ Back to docs](qgemm_kernel_wasmsimd_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
