# Keywords Index: qgemm_kernel_amx.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_amx.cpp`
**Total Keywords:** 230

---


## A

### `AIsSigned`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `AMX`

```
/*******************************************************************
 * Packing and Gemm kernels for U8S8 AMX
 ***************************************...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `AVX512VNNI`

```

    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `a_blk`

```
            // Restart A from row start
            const MLAS_GEMM_U8S8_KERNEL_AMX::PackedAType* a_blk = A;
            const MLAS_GEMM_U8S8_KERNEL_A...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `a_next_blk`

```
            const MLAS_GEMM_U8S8_KERNEL_AMX::PackedAType* a_blk = A;
            const MLAS_GEMM_U8S8_KERNEL_AMX::PackedAType* a_next_blk = A + Packed...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `accumulators`

```
    // All 8 tile registers are utilized in the main block.
    // We use Tile 4 - 7 as accumulators, use Tile 2,3 to load
    // 32x64 block from A, ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `amx`

```

    qgemm_kernel_amx.cpp

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `amx_common`

```
#include "qgemm.h"
#include "amx_common.h"

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `and`

```
/*******************************************************************
 * Packing and Gemm kernels for U8S8 AMX
 ***************************************...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `are`

```
{
    // All 8 tile registers are utilized in the main block.
    // We use Tile 4 - 7 as accumulators, use Tile 2,3 to load
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `auto`

```
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * TILE_N - 1);
    const uint32_t nmask...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## B

### `BIsSigned`

```
        int32_t* ColumnSumBuffer,
        bool BIsSigned
        );
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `b_blk`

```
        int32_t* c16_blk = C + ldc * TILE_M;
        const MLAS_GEMM_U8S8_KERNEL_AMX::PackedBType* b_blk = B; // restart B
        const int32_t* col_...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `back`

```

    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `beginning`

```

        int32_t* c_blk = C; // C - beginning of the row
        int32_t* c16_blk = C + ldc * TILE_M;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `block`

```
{
    // All 8 tile registers are utilized in the main block.
    // We use Tile 4 - 7 as accumulators, use Tile 2,3 to load
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `bool`

```
        int32_t* ColumnSumBuffer,
        bool BIsSigned
        );
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `brief`

```
/**
 * @brief move data from Tile buffer to C
 *
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `buffer`

```
/**
 * @brief move data from Tile buffer to C
 *
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `bufsize`

```

    constexpr size_t bufsize =
        std::max(packASize + packBSize, packedASize) + rowSumSize + colSumSize + zpbSize;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
        size_t CountK,
        int32_t* ColumnSumBuffer,
        bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Compute`

```

    // Compute masks for left over N
    // Values are incorrect when there is no leftover
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `CountK`

```
        size_t CountM,
        size_t CountK,
        int32_t* RowSumBuffer
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `CountM`

```
        size_t lda,
        size_t CountM,
        size_t CountK,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `CountN`

```
        size_t ldb,
        size_t CountN,
        size_t CountK,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `c16_blk`

```
        int32_t* c_blk = C; // C - beginning of the row
        int32_t* c16_blk = C + ldc * TILE_M;
        const MLAS_GEMM_U8S8_KERNEL_AMX::PackedBT...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `c_blk`

```
    bool           ZeroMode,
    const int32_t* c_blk,
    size_t         ldc
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `c_ptr`

```
    const __m512i colsum,
    const int32_t* c_ptr,
    const size_t ldc,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `chips`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `col_sum_ptr`

```
        const MLAS_GEMM_U8S8_KERNEL_AMX::PackedBType* b_blk = B; // restart B
        const int32_t* col_sum_ptr = ColumnSumBuffer;
        const int3...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `colb`

```
    uint8_t reserved1[14] = {0};
    uint16_t colb[8] = {0};
    uint8_t reserved2[16] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `colsum`

```
    const int32_t* rowsum_ptr,
    const __m512i colsum,
    const int32_t* c_ptr,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `configure`

```

// Tile configure structure
struct tileconfig_t {
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `const`

```

    static constexpr size_t PackedK = TILE_K;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = TILE_K;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_amx.cpp

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `current_tc`

```
    static thread_local struct tileconfig_t tc = {0};
    struct tileconfig_t current_tc = {0};
    tile_storeconfig(&current_tc);
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## D

### `Dword`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `data`

```
/**
 * @brief move data from Tile buffer to C
 *
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `debugging`

```

    // Use smaller stride for debugging,
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `define`

```

#define TMM0 0
#define TMM1 1
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `does`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## E

### `else`

```
                }
            } else {
                InitTileWithRowColSums(
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## F

### `Fall`

```

    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Filling`

```
                               std::memcmp(&current_tc.rows, &tc.rows, sizeof(uint8_t) * 8) != 0)) {
        // Filling tile configure structure.
    ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `FullMask`

```
    if (CountM < 2 * TILE_M){
        constexpr uint16_t FullMask = 0xFFFF;
        const int leftover_m = static_cast<int>(CountM);
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `for`

```

    This module implements QGEMM kernels for amx.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `from`

```
/**
 * @brief move data from Tile buffer to C
 *
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `future`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## G

### `GEMM`

```

    This module implements QGEMM kernels for amx.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Gemm`

```
/*******************************************************************
 * Packing and Gemm kernels for U8S8 AMX
 ***************************************...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## I

### `InitHalfTileWithRowColSums`

```
void
InitHalfTileWithRowColSums(
    int32_t* Tile,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `InitHalfTileWithRowColSumsZeroPoints`

```
void
InitHalfTileWithRowColSumsZeroPoints(
    int32_t* Tile,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `InitTileWithRowColSums`

```
void
InitTileWithRowColSumsZeroPoints(
    int32_t*       Tile,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `InitTileWithRowColSumsZeroPoints`

```
void
InitTileWithRowColSumsZeroPoints(
    int32_t*       Tile,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `implements`

```

    This module implements QGEMM kernels for amx.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `incorrect`

```
    // Compute masks for left over N
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `inline`

```

static inline
void
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `int`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `int32_t`

```
        size_t CountK,
        int32_t* RowSumBuffer
        );
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `int64_t`

```
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * TILE_N - 1);
    const uint32_t nmask...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `int8_t`

```
struct MLAS_GEMM_U8S8_KERNEL_AMX {
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `into`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## K

### `KPACK`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `kernels`

```

    This module implements QGEMM kernels for amx.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `lda`

```
        const uint8_t* A,
        size_t lda,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `ldb`

```
        const uint8_t* B,
        size_t ldb,
        size_t CountN,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `ldc`

```
        size_t CountN,
        size_t ldc,
        const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `left`

```

    // Compute masks for left over N
    // Values are incorrect when there is no leftover
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `leftover`

```
    // Compute masks for left over N
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `leftover_m`

```
        constexpr uint16_t FullMask = 0xFFFF;
        const int leftover_m = static_cast<int>(CountM);
        const int m0 = std::min(leftover_m, TIL...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `load`

```

        tile_loadconfig(&tc);
    }
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MLASCALL`

```
    void
    MLASCALL
    MlasGemmU8S8CopyPackAAmx(
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE constexpr
int32_t
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAmx = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AMX>,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    // Use smaller stride for debugging,
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
    static constexpr MLAS_GEMM_QUANT_STR...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MLAS_GEMM_U8S8_KERNEL_AMX`

```
 ******************************************************************/
struct MLAS_GEMM_U8S8_KERNEL_AMX {
    typedef uint8_t PackedAType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    MlasGemmU8S8CopyPackAAmx(D, A, lda, CountM, CountK, RowSumBuffer);
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MaskN`

```
    size_t         cntM,
    uint16_t       MaskN,
    const int32_t* rowsum_ptr,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8S8_KERNEL_AMX>(
    MLAS_GEMM_U8S8_KERNEL_AMX::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_U8S8_KERNEL_AMX>(
    MLAS_GEMM_U8S8_KERNEL_AMX::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_U8S8_KERNEL_AMX>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8S8_KERNEL_AMX>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_U8S8_KERNEL_AMX>(
    const MLAS_GEMM_U8S8_KERNEL_AMX::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAmx = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AMX>,
    MlasGemmQuantPackedOperation<MLA...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AMX>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_U8S8_KERNEL_AMX>,
    MlasGemmQuantCopyPackB<MLAS_GE...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmQuantThreadInit`

```
void
MlasGemmQuantThreadInit<MLAS_GEMM_U8S8_KERNEL_AMX>()
{
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmU8S8CopyPackAAmx`

```
    MLASCALL
    MlasGemmU8S8CopyPackAAmx(
        uint8_t* D,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmU8S8CopyPackBAmx`

```
    MLASCALL
    MlasGemmU8S8CopyPackBAmx(
        uint8_t* D,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmU8S8DispatchAmx`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAmx = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AMX>,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasGemmU8S8KernelAvx512Vnni`

```
    size_t
    MlasGemmU8S8KernelAvx512Vnni(
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MlasThreadedBufAlloc`

```

    MlasThreadedBufAlloc(bufsize);

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `MoveTile`

```
void
MoveTile(const int32_t* Tile, size_t cntM, uint16_t MaskN, int32_t* c_ptr, size_t ldc)
{
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `main`

```
{
    // All 8 tile registers are utilized in the main block.
    // We use Tile 4 - 7 as accumulators, use Tile 2,3 to load
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `masks`

```

    // Compute masks for left over N
    // Values are incorrect when there is no leftover
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `max`

```
    constexpr size_t bufsize =
        std::max(packASize + packBSize, packedASize) + rowSumSize + colSumSize + zpbSize;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `memcmp`

```

    if (tc.palette_id == 0 || (std::memcmp(&current_tc.colb, &tc.colb, sizeof(uint16_t) * 8) != 0 &&
                               std::memcmp(&curr...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `min`

```
        const int leftover_m = static_cast<int>(CountM);
        const int m0 = std::min(leftover_m, TILE_M);
        const int m1 = std::max(leftover...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `module`

```

    This module implements QGEMM kernels for amx.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `move`

```
/**
 * @brief move data from Tile buffer to C
 *
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## N

### `NOT`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `neg`

```
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * TILE_N - 1);
    const uint32_t nmask...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `nmask_high`

```
        if (n != 0) {
            const uint16_t nmask_high = static_cast<uint16_t>(nmasks >> 16);

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `nmasks`

```
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * TILE_N - 1);
    const uint32_t nmasks = 0xFFFFFFFFUL >> neg;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `nullptr`

```
            col_sum_ptr += TILE_N;
            if (ZeroPointB != nullptr){
                __m512i zeropoint = _mm512_loadu_si512(zp_ptr);
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t  OffsetBType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef int8_t  OffsetBType;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `over`

```

    // Compute masks for left over N
    // Values are incorrect when there is no leftover
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## P

### `PackedAType`

```
struct MLAS_GEMM_U8S8_KERNEL_AMX {
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `PackedCountK`

```
        int32_t* C,
        size_t PackedCountK,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = TILE_K;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{32, 512, 2048};
};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Packing`

```
/*******************************************************************
 * Packing and Gemm kernels for U8S8 AMX
 ***************************************...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `packing`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `palette_id`

```
struct tileconfig_t {
    uint8_t palette_id = 0;
    uint8_t start_row = 0;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements QGEMM kernels for amx.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_amx.cpp

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `qgemm_kernel_amx`

```

    qgemm_kernel_amx.cpp

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## R

### `Restart`

```

            // Restart A from row start
            const MLAS_GEMM_U8S8_KERNEL_AMX::PackedAType* a_blk = A;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `RowSumBuffer`

```
        size_t CountK,
        int32_t* RowSumBuffer
        );
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `registers`

```
{
    // All 8 tile registers are utilized in the main block.
    // We use Tile 4 - 7 as accumulators, use Tile 2,3 to load
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `reserved1`

```
    uint8_t start_row = 0;
    uint8_t reserved1[14] = {0};
    uint16_t colb[8] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `reserved2`

```
    uint16_t colb[8] = {0};
    uint8_t reserved2[16] = {0};
    uint8_t rows[8] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `reserved3`

```
    uint8_t rows[8] = {0};
    uint8_t reserved3[8] = {0};
};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `restart`

```
        int32_t* c16_blk = C + ldc * TILE_M;
        const MLAS_GEMM_U8S8_KERNEL_AMX::PackedBType* b_blk = B; // restart B
        const int32_t* col_...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `return`

```

    return ZeroPointA;
}
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row`

```
    uint8_t palette_id = 0;
    uint8_t start_row = 0;
    uint8_t reserved1[14] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row0`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row1`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row2`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row3`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row4`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row5`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row6`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `row7`

```
{
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `rows`

```
    uint8_t reserved2[16] = {0};
    uint8_t rows[8] = {0};
    uint8_t reserved3[8] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `rowsum_ptr`

```
    int32_t* Tile,
    const int32_t* rowsum_ptr,
    const __m512i colsum,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## S

### `StridM`

```
    MLAS_GEMM_U8S8_KERNEL_AMX::PackedStrides.K,
    32  // StridM
};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Strides`

```
    // Use smaller stride for debugging,
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
    static constexpr MLAS_GEMM_QUANT_STR...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `size`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `size_t`

```

    static constexpr size_t PackedK = TILE_K;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `sizeof`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `small`

```

    // Use smaller stride for debugging,
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `smaller`

```

    // Use smaller stride for debugging,
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `some`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `start`

```
    uint8_t palette_id = 0;
    uint8_t start_row = 0;
    uint8_t reserved1[14] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `start_row`

```
    uint8_t palette_id = 0;
    uint8_t start_row = 0;
    uint8_t reserved1[14] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = TILE_K;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `static_cast`

```
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * TILE_N - 1);
    const uint32_t nmask...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `std`

```
    constexpr size_t bufsize =
        std::max(packASize + packBSize, packedASize) + rowSumSize + colSumSize + zpbSize;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `stride`

```

    // Use smaller stride for debugging,
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `struct`

```
 ******************************************************************/
struct MLAS_GEMM_U8S8_KERNEL_AMX {
    typedef uint8_t PackedAType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `structure`

```

// Tile configure structure
struct tileconfig_t {
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `support`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## T

### `TILE_K`

```
#define TILE_N 16
#define TILE_K 64

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TILE_M`

```

#define TILE_M 16
#define TILE_N 16
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TILE_N`

```
#define TILE_M 16
#define TILE_N 16
#define TILE_K 64
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM0`

```

#define TMM0 0
#define TMM1 1
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM1`

```
#define TMM0 0
#define TMM1 1
#define TMM2 2
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM2`

```
#define TMM1 1
#define TMM2 2
#define TMM3 3
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM3`

```
#define TMM2 2
#define TMM3 3
#define TMM4 4
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM4`

```
#define TMM3 3
#define TMM4 4
#define TMM5 5
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM5`

```
#define TMM4 4
#define TMM5 5
#define TMM6 6
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM6`

```
#define TMM5 5
#define TMM6 6
#define TMM7 7
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TMM7`

```
#define TMM6 6
#define TMM7 7

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `TODO`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `This`

```

    This module implements QGEMM kernels for amx.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Tile`

```

// Tile configure structure
struct tileconfig_t {
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Tile4`

```
    //
    int32_t Tile4[TILE_M * TILE_N];
    int32_t Tile5[TILE_M * TILE_N];
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Tile5`

```
    int32_t Tile4[TILE_M * TILE_N];
    int32_t Tile5[TILE_M * TILE_N];
    int32_t Tile6[TILE_M * TILE_N];
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Tile6`

```
    int32_t Tile5[TILE_M * TILE_N];
    int32_t Tile6[TILE_M * TILE_N];
    int32_t Tile7[TILE_M * TILE_N];
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Tile7`

```
    int32_t Tile6[TILE_M * TILE_N];
    int32_t Tile7[TILE_M * TILE_N];
    PackedCountK *= TILE_K;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE constexpr
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `there`

```
    // Compute masks for left over N
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `thread_local`

```

    static thread_local struct tileconfig_t tc = {0};
    struct tileconfig_t current_tc = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `tile`

```
// Tile configure structure
struct tileconfig_t {
    uint8_t palette_id = 0;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `tile_dpbusd`

```

                tile_dpbusd(TMM4, TMM2, TMM0);
                tile_dpbusd(TMM6, TMM2, TMM1);
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `tile_loadconfig`

```

        tile_loadconfig(&tc);
    }
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `tile_loadd`

```
                    zeropoint, ZeroMode, c_blk, ldc);
                tile_loadd(TMM4, Tile4, TILE_N * sizeof(int32_t));
                if (m1 != 0){
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `tile_storeconfig`

```
    struct tileconfig_t current_tc = {0};
    tile_storeconfig(&current_tc);

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `tile_stored`

```
            if (m0 == TILE_M) {
		tile_stored(TMM4, c_blk, static_cast<int>(ldc * sizeof(int32_t)));
		tile_stored(TMM6, (void*)(c_blk + TILE_N), stat...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `tileconfig_t`

```
// Tile configure structure
struct tileconfig_t {
    uint8_t palette_id = 0;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `type_t`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `typedef`

```
struct MLAS_GEMM_U8S8_KERNEL_AMX {
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `typename`

```
    constexpr size_t packASize = UpAlignSize(
        Strides.M * Strides.K * sizeof(typename MLAS_GEMM_U8S8_KERNEL_AMX::PackedAType));
    constexpr ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## U

### `U8S8`

```
/*******************************************************************
 * Packing and Gemm kernels for U8S8 AMX
 ***************************************...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `UpAlignSize`

```
    constexpr MLAS_GEMM_QUANT_STRIDES Strides = MLAS_GEMM_U8S8_KERNEL_AMX::Strides;
    constexpr size_t packASize = UpAlignSize(
        Strides.M * ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Use`

```

    // Use smaller stride for debugging,
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{32, 128, 1024};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `uint16_t`

```
    uint8_t reserved1[14] = {0};
    uint16_t colb[8] = {0};
    uint8_t reserved2[16] = {0};
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `uint32_t`

```
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * TILE_N - 1);
    const uint32_t nmasks = 0xFFFFFFFFUL >> neg;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `uint8_t`

```
struct MLAS_GEMM_U8S8_KERNEL_AMX {
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `use`

```
    // All 8 tile registers are utilized in the main block.
    // We use Tile 4 - 7 as accumulators, use Tile 2,3 to load
    // 32x64 block from A, ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `utilized`

```
{
    // All 8 tile registers are utilized in the main block.
    // We use Tile 4 - 7 as accumulators, use Tile 2,3 to load
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## V

### `Values`

```
    // Compute masks for left over N
    // Values are incorrect when there is no leftover
    auto neg = (0LL - static_cast<int64_t>(CountN)) & (2 * ...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `Vertical`

```

#define KPACK (4 / sizeof(type_t))  // Vertical K packing into Dword

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `void`

```

    void
    MLASCALL
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## W

### `What`

```
    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
     */
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `when`

```

    /* Fall back to AVX512VNNI when GEMM size is small
     * TODO!! What if some future AMX chips does NOT support AVX512VNNI?
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## Z

### `ZeroMode`

```
        const int32_t* ZeroPointB,
        bool ZeroMode
        );
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `ZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_U8S8_KERNEL_AMX>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `ZeroPointB`

```
        const int32_t* ColumnSumBuffer,
        const int32_t* ZeroPointB,
        bool ZeroMode
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `zeropoint`

```
    const __m512i colsum,
    const __m512i zeropoint,
    const int32_t* c_ptr,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `zp_ptr`

```
        const int32_t* col_sum_ptr = ColumnSumBuffer;
        const int32_t* zp_ptr = ZeroPointB;

```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


## _

### `__m512i`

```
    const int32_t* rowsum_ptr,
    const __m512i colsum,
    const int32_t* c_ptr,
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_add_epi32`

```
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
    row1 = _mm512_add_epi3...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_loadu_si512`

```
    if (!ZeroMode){
        row0 = _mm512_add_epi32(row0, _mm512_loadu_si512(c_ptr));
        row1 = _mm512_add_epi32(row1, _mm512_loadu_si512(c_ptr+l...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_mask_storeu_epi32`

```
        Tile += TILE_N;
        _mm512_mask_storeu_epi32(c_ptr, MaskN, c);
        c_ptr += ldc;
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_maskz_add_epi32`

```
        row = _mm512_mullo_epi32(zeropoint, row);
        row = _mm512_maskz_add_epi32(MaskN, colsum, row);
        if (!ZeroMode){
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_maskz_loadu_epi32`

```
        if (!ZeroMode){
            __m512i c = _mm512_maskz_loadu_epi32(MaskN, c_blk);
            row = _mm512_maskz_add_epi32(MaskN, row, c);
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_mullo_epi32`

```
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_mullo_epi32(zeropoint, _mm512_set1_epi32(rowsum_ptr[0]));
    row1 = _mm512_mul...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_set1_epi32`

```
    __m512i row0,row1,row2,row3,row4,row5,row6,row7;
    row0 = _mm512_add_epi32(colsum, _mm512_set1_epi32(rowsum_ptr[0]));
    row1 = _mm512_add_epi3...
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)

### `_mm512_storeu_si512`

```
    }
    _mm512_storeu_si512(Tile, row0);
    _mm512_storeu_si512(Tile+16, row1);
```

[↑ Back to docs](qgemm_kernel_amx_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
