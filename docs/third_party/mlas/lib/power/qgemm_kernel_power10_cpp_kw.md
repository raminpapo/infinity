# Keywords Index: qgemm_kernel_power10.cpp

**Source:** `third_party/mlas/lib/power/qgemm_kernel_power10.cpp`
**Total Keywords:** 205

---


## A

### `AIsSigned`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc0`

```
MlasQgemmComputeMMA(
    __vector_quad *acc0,
    __vector_quad *acc1,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc1`

```
    __vector_quad *acc0,
    __vector_quad *acc1,
    __vector unsigned char *va,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc2`

```
        int32_t *C1;
        __vector_quad acc0, acc1, acc2, acc3, acc4, acc5, acc6, acc7;
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc3`

```
        int32_t *C1;
        __vector_quad acc0, acc1, acc2, acc3, acc4, acc5, acc6, acc7;
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc4`

```
        int32_t *C1;
        __vector_quad acc0, acc1, acc2, acc3, acc4, acc5, acc6, acc7;
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc5`

```
        int32_t *C1;
        __vector_quad acc0, acc1, acc2, acc3, acc4, acc5, acc6, acc7;
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc6`

```
        int32_t *C1;
        __vector_quad acc0, acc1, acc2, acc3, acc4, acc5, acc6, acc7;
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `acc7`

```
        int32_t *C1;
        __vector_quad acc0, acc1, acc2, acc3, acc4, acc5, acc6, acc7;
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `accumulator`

```
        //
        // Initialize the accumulators with zero.
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `accumulators`

```
        //
        // Initialize the accumulators with zero.
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `aligned`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `are`

```
    //
    // Unsigned buffers are converted to signed buffers in order to
    // share a common kernel.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## B

### `BIsSigned`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `BitFlipValue`

```
{
    [[maybe_unused]] constexpr uint8_t BitFlipValue = (BIsSigned ? 0x80 : 0);
    typedef __vector unsigned char vec_t;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `block`

```
        //
        // Compute the output block using POWER10 MMA builtins.
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `bool`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `buffer`

```
    //
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `buffers`

```
    //
    // Unsigned buffers are converted to signed buffers in order to
    // share a common kernel.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `builtins`

```
        //
        // Compute the output block using POWER10 MMA builtins.
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `byte`

```
    //
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
#define INC_BUFFER(cnt) \
   ColumnSumBuffer += cnt; \
   if (ZeroPointB != nullptr) { \
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Compute`

```
void
MlasQgemmComputeMMA(
    __vector_quad *acc0,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK,
    int32_t* RowSumBuffer
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `CountM`

```
    size_t lda,
    size_t CountM,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `CountN`

```
    size_t ldb,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `char`

```
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec_t;

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `cnt`

```

#define INC_BUFFER(cnt) \
   ColumnSumBuffer += cnt; \
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `columns`

```

    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `columnsum`

```
    __vector signed int vsum0, vsum1, vsum2, vsum3;
    __vector signed int columnsum = *reinterpret_cast<const __vector int32_t *>(&ColumnSumBuffer[p...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `common`

```
    // Unsigned buffers are converted to signed buffers in order to
    // share a common kernel.
    // This pattern is repeated (CountK / 4) times.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `const`

```
    typedef uint8_t OffsetBType;
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `const_cast`

```
        while (k >= 16) {
            vec_t *va = const_cast<vec_t *>(reinterpret_cast<const vec_t *>(a));
            vec_t *vb = const_cast<vec_t *>...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `constexpr`

```
    typedef uint8_t OffsetBType;
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `converted`

```
    //
    // Unsigned buffers are converted to signed buffers in order to
    // share a common kernel.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_power10.cpp

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## D

### `define`

```

#define INC_BUFFER(cnt) \
   ColumnSumBuffer += cnt; \
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## E

### `eight`

```

    // Process eight rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `else`

```
                     *reinterpret_cast<vec_t *>(&D[64]) = vx;
                } else if (yval >= 8) {
                     *reinterpret_cast<vec_t *>(...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## F

### `Flip`

```
{
    constexpr uint8_t Flip = (AIsSigned ? 0 : 0x80);
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `false`

```
    } else {
        MlasGemmQuantCopyPackA8x8<__vector unsigned char, false>(D, A, lda, CountM, CountK, RowSumBuffer);
    }
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `for`

```

    This module implements QGEMM kernel for POWER10.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `four`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `from`

```

    // Copy columns from matrix B to the packed buffer. Signed buffers are
    // converted to unsigned buffers in order to share a common kernel.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## G

### `getting`

```
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## H

### `help`

```
    //
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## I

### `INC_BUFFER`

```

#define INC_BUFFER(cnt) \
   ColumnSumBuffer += cnt; \
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Initialize`

```
        //
        // Initialize the accumulators with zero.
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `implements`

```

    This module implements QGEMM kernel for POWER10.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `int`

```
#include "qgemm.h"
#include <inttypes.h>

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `int32_t`

```
MLAS_FORCEINLINE constexpr
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_QUANT_KERNEL_POWER10>(
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `int8_t`

```
{
    typedef int8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `into`

```
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `inttypes`

```
#include "qgemm.h"
#include <inttypes.h>

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## K

### `Kernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_QUANT_KERNEL_POWER10>(
    const MLAS_GEMM_QUANT_KERNEL_POWER10::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `kernel`

```

    qgemm_kernel_power10.cpp

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## L

### `Lane`

```
};
template<size_t Lane>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `ldc`

```
    int32_t* C,
    size_t ldc,
    size_t row,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `loop`

```

    // Process eight rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE constexpr
int32_t
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemm8X8DispatchPOWER10 = {
    MlasGemmQuantOperation<MLAS_GEMM_QUANT_KERNEL_POWER10>,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MLAS_GEMM_QUANT_KERNEL_POWER10`

```

struct MLAS_GEMM_QUANT_KERNEL_POWER10
{
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MLAS_INT32X4`

```
    (
    MLAS_INT32X4 result[4],
    int32_t* C,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MMA`

```
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemm8X8DispatchPOWER10`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemm8X8DispatchPOWER10 = {
    MlasGemmQuantOperation<MLAS_GEMM_QUANT_KERNEL_POWER10>,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA8x8(
    MLAS_GEMM_QUANT_KERNEL_POWER10::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantCopyPackA8x8`

```
void
MlasGemmQuantCopyPackA8x8(
    MLAS_GEMM_QUANT_KERNEL_POWER10::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB8x8(
    MLAS_GEMM_QUANT_KERNEL_POWER10::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantCopyPackB8x8`

```
void
MlasGemmQuantCopyPackB8x8(
    MLAS_GEMM_QUANT_KERNEL_POWER10::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_QUANT_KERNEL_POWER10>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_QUANT_KERNEL_POWER10>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_QUANT_KERNEL_POWER10>(
    const MLAS_GEMM_QUANT_KERNEL_POWER10::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemm8X8DispatchPOWER10 = {
    MlasGemmQuantOperation<MLAS_GEMM_QUANT_KERNEL_POWER10>,
    MlasGemmQuantPackedOpera...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_QUANT_KERNEL_POWER10>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_QUANT_KERNEL_POWER10>,
    MlasGemmQuantCopyPac...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasQgemmComputeMMA`

```
void
MlasQgemmComputeMMA(
    __vector_quad *acc0,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasQgemmStoreScalarMMA`

```
void
MlasQgemmStoreScalarMMA(
    MLAS_INT32X4 result[4],
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `MlasQgemmStoreVectorMMA`

```
void
MlasQgemmStoreVectorMMA
    (
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Mval`

```
    }
    size_t Mval = CountM;
    if (Mval >= 8) {
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `mask`

```
    constexpr uint8_t Flip = (AIsSigned ? 0 : 0x80);
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `matrix`

```

    // Process eight rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `maybe_unused`

```
{
    [[maybe_unused]] constexpr uint8_t BitFlipValue = (BIsSigned ? 0x80 : 0);
    typedef __vector unsigned char vec_t;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `module`

```

    This module implements QGEMM kernel for POWER10.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `multiple`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `not`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `nullptr`

```
   ColumnSumBuffer += cnt; \
   if (ZeroPointB != nullptr) { \
       ZeroPointB += cnt; \
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef int8_t OffsetAType;
    typedef uint8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `OffsetBType`

```
    typedef int8_t OffsetAType;
    typedef uint8_t OffsetBType;
    static constexpr size_t PackedK = 4;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Output`

```
            //
            // Output the remaining partial output block.
            //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `order`

```
    //
    // Unsigned buffers are converted to signed buffers in order to
    // share a common kernel.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `output`

```
        //
        // Compute the output block using POWER10 MMA builtins.
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## P

### `POWER10`

```

    This module implements QGEMM kernel for POWER10.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `PackedAType`

```
{
    typedef int8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `PackedBType`

```
    typedef int8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef int8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `PackedK`

```
    typedef uint8_t OffsetBType;
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{ 16, 128, 128 };
};
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Process`

```

    // Process eight rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `packed`

```
    //
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `padded`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `partial`

```
            //
            // Output the remaining partial output block.
            //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `pattern`

```
    // share a common kernel.
    // This pattern is repeated (CountK / 4) times.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `pos`

```
    const int32_t* ZeroPointB,
    int pos
    )
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements QGEMM kernel for POWER10.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_power10.cpp

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `qgemm_kernel_power10`

```

    qgemm_kernel_power10.cpp

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## R

### `RowCount`

```
{
    size_t RowCount;
    __vector signed int vsum0, vsum1, vsum2, vsum3;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer
    )
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `reinterpret_cast`

```
    constexpr uint8_t Flip = (AIsSigned ? 0 : 0x80);
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `remaining`

```

    // Process remaining rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `repeated`

```
    // share a common kernel.
    // This pattern is repeated (CountK / 4) times.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `result`

```
    (
    MLAS_INT32X4 result[4],
    int32_t* C,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `result1`

```
        MLAS_INT32X4 result[4] = {0};
        MLAS_INT32X4 result1[4] = {0};
        size_t k = PackedCountK * MLAS_GEMM_QUANT_KERNEL_POWER10::PackedK...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `return`

```
    }
    return ZeroPointA;
}
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `row`

```

    // Process eight rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `rows`

```

    // Process eight rows of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## S

### `Signed`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Store`

```
void
MlasQgemmStoreVectorMMA
    (
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `series`

```
    //
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `share`

```
    // Unsigned buffers are converted to signed buffers in order to
    // share a common kernel.
    // This pattern is repeated (CountK / 4) times.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `signed`

```
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec_t;

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `size_t`

```
    typedef uint8_t OffsetBType;
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `static`

```
    typedef uint8_t OffsetBType;
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 256, 384 };
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `stride`

```
    MLAS_GEMM_QUANT_KERNEL_POWER10::PackedStrides.K,
    8 // Kernel M stride
};
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_QUANT_KERNEL_POWER10
{
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `sum`

```
        const uint8_t *a = A;
        __vector signed int vsum = { 0 };
        __vector signed int vsum2 = { 0 };
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## T

### `The`

```
    //
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `This`

```

    This module implements QGEMM kernel for POWER10.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `template`

```
   }
template<>
MLAS_FORCEINLINE constexpr
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `then`

```
    //
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `times`

```
    // share a common kernel.
    // This pattern is repeated (CountK / 4) times.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `true`

```
    if (AIsSigned) {
        MlasGemmQuantCopyPackA8x8<__vector signed char, true>(D, A, lda, CountM, CountK, RowSumBuffer);
    } else {
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `typedef`

```
{
    typedef int8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `typename`

```

template<typename Vtype, bool AIsSigned>
void
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## U

### `Unsigned`

```
    //
    // Unsigned buffers are converted to signed buffers in order to
    // share a common kernel.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `uint8_t`

```
    typedef int8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef int8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `unsigned`

```
    [[maybe_unused]] constexpr uint8_t BitFlipValue = (BIsSigned ? 0x80 : 0);
    typedef __vector unsigned char vec_t;
    Vtype vmask = reinterpret_...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `using`

```
        //
        // Compute the output block using POWER10 MMA builtins.
        //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## V

### `VectorCount`

```

template<size_t VectorCount>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `Vtype`

```

template<typename Vtype, bool AIsSigned>
void
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vb1`

```
            Vtype vb = vmask;
            __vector int vb1 = reinterpret_cast<__vector int>(vb);
            vb1[0] = *reinterpret_cast<const int *>(&...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_add`

```
                b4 = vec_mergel(t2, t4);
                vec_t vx1 = BIsSigned ? reinterpret_cast<vec_t>(vec_add(b1, vmask)) :
                       ...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_mergee`

```
            Vtype vx =
               reinterpret_cast<Vtype>(vec_mergee(reinterpret_cast<__vector int>(a1),
                           reinterpret_ca...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_mergeh`

```
                Vtype b4 = *reinterpret_cast<const Vtype *>(&b[ldb*3]);
                Vtype t1 = vec_mergeh(b1, b3);
                Vtype t2 = vec_...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_mergel`

```
                Vtype t1 = vec_mergeh(b1, b3);
                Vtype t2 = vec_mergel(b1, b3);
                Vtype t3 = vec_mergeh(b2, b4);
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_mergeo`

```
            Vtype vx2 =
               reinterpret_cast<Vtype>(vec_mergeo(reinterpret_cast<__vector int>(a1),
                           reinterpret_c...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_perm`

```
                __vector int vb = {b1, b2, b3, b4};
                Vtype vx = vec_perm(reinterpret_cast<Vtype>(vb), reinterpret_cast<Vtype>(vb), mask...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_splats`

```
    constexpr uint8_t Flip = (AIsSigned ? 0 : 0x80);
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_sub`

```
              AIsSigned ? reinterpret_cast<vec_t>(vx4) :
                          reinterpret_cast<vec_t>(vec_sub(vx4, vmask));
            vsum = ve...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_sum4s`

```
                          reinterpret_cast<vec_t>(vec_sub(vx4, vmask));
            vsum = vec_sum4s(vxx, vsum);
            *reinterpret_cast<vec_t *...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_t`

```
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec_t;

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vec_xxpermdi`

```
                           reinterpret_cast<__vector int>(a4)));
            Vtype vx4 = vec_xxpermdi(vx, vx1, 0);
            Vtype vx5 = vec_xxpermd...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vector`

```
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec_t;

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vectors`

```
    //
    // The buffer is packed as a series of 4x4 byte vectors to help
    // in getting into MMA loop.
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vmask`

```
    constexpr uint8_t Flip = (AIsSigned ? 0 : 0x80);
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `void`

```
template<typename Vtype, bool AIsSigned>
void
MlasGemmQuantCopyPackA8x8(
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vsum`

```
        const uint8_t *a = A;
        __vector signed int vsum = { 0 };
        __vector signed int vsum2 = { 0 };
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vsum0`

```
    size_t RowCount;
    __vector signed int vsum0, vsum1, vsum2, vsum3;
    __vector signed int columnsum = *reinterpret_cast<const __vector int32_t ...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vsum1`

```
    size_t RowCount;
    __vector signed int vsum0, vsum1, vsum2, vsum3;
    __vector signed int columnsum = *reinterpret_cast<const __vector int32_t ...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vsum2`

```
        __vector signed int vsum = { 0 };
        __vector signed int vsum2 = { 0 };
        size_t y = CountK;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vsum3`

```
        __vector unsigned int vsum2 = {0};
        __vector unsigned int vsum3 = {0};
        __vector unsigned int vsum4 = {0};
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vsum4`

```
        __vector unsigned int vsum3 = {0};
        __vector unsigned int vsum4 = {0};
        size_t y = CountK;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx0`

```
            Vtype vx7 = vec_xxpermdi(vx2, vx3, 3);
            vec_t vx0 =
              AIsSigned ? reinterpret_cast<vec_t>(vx4) :
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx1`

```
                           reinterpret_cast<__vector int>(a2)));
            Vtype vx1 =
               reinterpret_cast<Vtype>(vec_mergee(reinterpret...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx10`

```
            Vtype vx9 = vec_xxpermdi(vx2, vx3, 0);
            Vtype vx10 = vec_xxpermdi(vx, vx1, 3);
            Vtype vx11 = vec_xxpermdi(vx2, vx3, ...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx11`

```
            Vtype vx10 = vec_xxpermdi(vx, vx1, 3);
            Vtype vx11 = vec_xxpermdi(vx2, vx3, 3);
            vec_t vxx =
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx2`

```
                           reinterpret_cast<__vector int>(a4)));
            Vtype vx2 =
               reinterpret_cast<Vtype>(vec_mergeo(reinterpret...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx3`

```
                           reinterpret_cast<__vector int>(a2)));
            Vtype vx3 =
               reinterpret_cast<Vtype>(vec_mergeo(reinterpret...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx4`

```
                           reinterpret_cast<__vector int>(a4)));
            Vtype vx4 = vec_xxpermdi(vx, vx1, 0);
            Vtype vx5 = vec_xxpermd...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx5`

```
            Vtype vx4 = vec_xxpermdi(vx, vx1, 0);
            Vtype vx5 = vec_xxpermdi(vx2, vx3, 0);
            Vtype vx6 = vec_xxpermdi(vx, vx1, 3);
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx6`

```
            Vtype vx5 = vec_xxpermdi(vx2, vx3, 0);
            Vtype vx6 = vec_xxpermdi(vx, vx1, 3);
            Vtype vx7 = vec_xxpermdi(vx2, vx3, 3)...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx7`

```
            Vtype vx6 = vec_xxpermdi(vx, vx1, 3);
            Vtype vx7 = vec_xxpermdi(vx2, vx3, 3);
            a1 = *reinterpret_cast<const Vtype *>...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx8`

```
                               reinterpret_cast<__vector int>(a4)));
            Vtype vx8 = vec_xxpermdi(vx, vx1, 0);
            Vtype vx9 = vec_xxp...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vx9`

```
            Vtype vx8 = vec_xxpermdi(vx, vx1, 0);
            Vtype vx9 = vec_xxpermdi(vx2, vx3, 0);
            Vtype vx10 = vec_xxpermdi(vx, vx1, 3)...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `vxx`

```
            Vtype vx11 = vec_xxpermdi(vx2, vx3, 3);
            vec_t vxx =
              AIsSigned ? reinterpret_cast<vec_t>(vx4) :
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## W

### `while`

```
    //
    while (CountM >= 8) {
        const uint8_t *a = A;
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `with`

```
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## Y

### `yval`

```
        }
        size_t yval = y;
        while (y >= 4)
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## Z

### `ZeroMode`

```
    size_t row,
    bool ZeroMode,
    const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `ZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_QUANT_KERNEL_POWER10>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `ZeroPointB`

```
   ColumnSumBuffer += cnt; \
   if (ZeroPointB != nullptr) { \
       ZeroPointB += cnt; \
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `zero`

```
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `zeroes`

```
    // If CountK is not aligned to a multiple of four, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)

### `zeropoint`

```
    if (ZeroPointB != nullptr) {
        __vector signed int zeropoint = *reinterpret_cast<const __vector int32_t *>(&ZeroPointB[pos]);
        if (Ze...
```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


## _

### `__vector`

```
    Vtype vmask = reinterpret_cast<Vtype>(vec_splats(Flip));
    typedef __vector signed char vec_t;

```

[↑ Back to docs](qgemm_kernel_power10_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
