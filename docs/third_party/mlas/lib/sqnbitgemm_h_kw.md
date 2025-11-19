# Keywords Index: sqnbitgemm.h

**Source:** `third_party/mlas/lib/sqnbitgemm.h`
**Total Keywords:** 190

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `adjacent`

```
     * @param       CountK              Number of columns of A and rows of B.
     * @param       BlockStrideQuantB   Number of blocks between adjacen...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `alignment`

```
    /**
     * @brief Gets the required byte alignment of the per-GEMM intermediate workspace.
     *
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `and`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `are`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## B

### `Bias`

```
     * @param       BlockStrideQuantB   Number of blocks between adjacent columns of the quantized B matrix.
     * @param       Bias                B...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Binary`

```
     * @param       QuantA              Supplies the quantized A matrix.
                                        Binary data containing block quantize...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `BlkBitWidth`

```
constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
{
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `BlkCount`

```
constexpr MLAS_FORCEINLINE size_t
MlasQNBitZeroPointsForBlksSizeInBytes(size_t BlkCount)
{
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `BlkLen`

```
constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
{
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Block`

```
     * @param       CountK              Number of columns of A and rows of B.
     * @param       BlockStrideQuantB   Number of blocks between adjacen...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `BlockStrideQuantB`

```
     * @param       CountK              Number of columns of A and rows of B.
     * @param       BlockStrideQuantB   Number of blocks between adjacen...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `between`

```
     * @param       CountK              Number of columns of A and rows of B.
     * @param       BlockStrideQuantB   Number of blocks between adjacen...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `bit`

```

    sqnbitgemm.h

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `block`

```
    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `blocks`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `brief`

```
    /**
     * @brief Gets the required size in bytes of the per-GEMM intermediate workspace.
     *        Returns a size of zero if no intermediate ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `buffer`

```
     * @param       BlkLen              Number of values in a block.
     * @param[out]  FpData              Supplies the output buffer for the dequan...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `but`

```
     *                                  elements. Only the first (CountN + 16 - 1) / 16 * 16 * CountK elements are
     *                             ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `byte`

```
    if constexpr (BlkBitWidth <= 4) {
        return MlasDivRoundup(BlkCount, 2);  // 2 blocks per byte
    } else {
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `bytes`

```
    /**
     * @brief Gets the required size in bytes of the per-GEMM intermediate workspace.
     *        Returns a size of zero if no intermediate ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## C

### `CompFp32`

```
    //
    // CompFp32 kernel function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `CompInt8`

```
    //
    // CompInt8 kernel function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `ComputeType`

```
        size_t BlkLen,
        MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
    );
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `CountK`

```
     * @param       CountN              Number of columns of B and C.
     * @param       CountK              Number of columns of A and rows of B.
  ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `CountN`

```
     * @param[out]  C                   Supplies the output C matrix.
     * @param       CountN              Number of columns of B and C.
     * @pa...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `calculation`

```
    //
    // Workspace size calculation function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `can`

```
     *                                  elements. Only the first (CountN + 16 - 1) / 16 * 16 * CountK elements are
     *                             ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `case`

```
     *        B is block quantized and column major.
     *        This kernel handles the special case where M, the number of rows of A and C, is 1.
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `column`

```
     * @param[in]   M               row size of matrix A and C
     * @param[in]   N               column size of matrix B and C
     * @param[in]   K...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `columns`

```
     * @param[out]  C                   Supplies the output C matrix.
     * @param       CountN              Number of columns of B and C.
     * @pa...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `compute`

```
     * @param[in]   BlkLen          number of quantized values per block
     * @param[in]   ComputeType     GEMM compute type (e.g., multiplying floa...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `const`

```

constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `constexpr`

```

constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `containing`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## D

### `Dequantize`

```
    /**
     * @brief Dequantize B into the format expected by the Sgemm kernel.
     *        B is a quantized 4-bit integer matrix that is block qua...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `data`

```
    //
    // Quantized B data packing function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `dequantized`

```
     * @param       BlkLen              Number of values in a block.
     * @param[out]  FpData              Supplies the output buffer for the dequan...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `dequantizing`

```
     *        B is a quantized 4-bit integer matrix that is block quantized and column major.
     *        This is equivalent to dequantizing B and t...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `dispatch`

```
//
// Kernel dispatch structure.
//
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `divided`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## E

### `each`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `elements`

```
     *                                      (CountN + 16 - 1) / 16 * 16 * (CountK + BlkLen - 1) / BlkLen * BlkLen
     *                              ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `else`

```
        return MlasDivRoundup(BlkCount, 2);  // 2 blocks per byte
    } else {
        return BlkCount;
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `enough`

```
     * @param[out]  FpData              Supplies the output buffer for the dequantized B float data.
     *                                  It should...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `equivalent`

```
     *        B is a quantized 4-bit integer matrix that is block quantized and column major.
     *        This is equivalent to dequantizing B and t...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `expected`

```
    /**
     * @brief Dequantize B into the format expected by the Sgemm kernel.
     *        B is a quantized 4-bit integer matrix that is block qua...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `extra`

```
     *                                  elements. Only the first (CountN + 16 - 1) / 16 * 16 * CountK elements are
     *                             ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## F

### `FpData`

```
     * @param       BlkLen              Number of values in a block.
     * @param[out]  FpData              Supplies the output buffer for the dequan...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `first`

```
     *                                      (CountN + 16 - 1) / 16 * 16 * (CountK + BlkLen - 1) / BlkLen * BlkLen
     *                              ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `float`

```

    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `floats`

```
    /**
     * @brief Block quantize values from one row of matrix A from floats to quantized 8-bit integers.
     *
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `for`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `format`

```
    /**
     * @brief Dequantize B into the format expected by the Sgemm kernel.
     *        B is a quantized 4-bit integer matrix that is block qua...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `from`

```
    /**
     * @brief Block quantize values from one row of matrix A from floats to quantized 8-bit integers.
     *
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `function`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `functions`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## G

### `GEMM`

```

struct MLAS_SQNBIT_GEMM_DISPATCH {
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Gets`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## H

### `handles`

```
     *        B is block quantized and column major.
     *        This kernel handles the special case where M, the number of rows of A and C, is 1.
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `has`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `have`

```
     * @param[out]  FpData              Supplies the output buffer for the dequantized B float data.
     *                                  It should...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `helper`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## I

### `implementation`

```
     *                                  elements. Only the first (CountN + 16 - 1) / 16 * 16 * CountK elements are
     *                             ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `implementing`

```
    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `include`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `includes`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `int8`

```
     * @param[in]   BlkLen          number of quantized values per block
     * @param[in]   ComputeType     GEMM compute type (e.g., multiplying floa...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `integer`

```
    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `integers`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `intermediate`

```
    /**
     * @brief Gets the required size in bytes of the per-GEMM intermediate workspace.
     *        Returns a size of zero if no intermediate ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `into`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `its`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## K

### `Kernel`

```
//
// Kernel dispatch structure.
//
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `kernel`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `length`

```
     * @param       BlockStrideQuantB   Number of blocks between adjacent columns of the quantized B matrix.
     * @param       Bias                B...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MLAS_FORCEINLINE`

```

constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MLAS_SQNBIT_GEMM_COMPUTE_TYPE`

```
        size_t BlkLen,
        MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
    );
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MLAS_SQNBIT_GEMM_DISPATCH`

```

struct MLAS_SQNBIT_GEMM_DISPATCH {
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MLAS_THREADPOOL`

```
        std::byte* PackedQuantBDataBegin,
        MLAS_THREADPOOL* ThreadPool
    );
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MlasDivRoundup`

```
    if constexpr (BlkBitWidth <= 4) {
        return MlasDivRoundup(BlkCount, 2);  // 2 blocks per byte
    } else {
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MlasQNBitBlkDataSizeInBytes`

```
constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
{
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MlasQNBitZeroPointsForBlksSizeInBytes`

```
constexpr MLAS_FORCEINLINE size_t
MlasQNBitZeroPointsForBlksSizeInBytes(size_t BlkCount)
{
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MlasSQNBitGemmPackQuantBData`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MlasSQNBitGemmPackQuantBDataSize`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `MlasSgemmCopyPackB`

```
     *        B is a quantized 4-bit integer matrix that is block quantized and column major.
     *        This is equivalent to dequantizing B and t...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Multiply`

```
    /**
     * @brief Multiply float matrix A with quantized 4-bit integer matrix B.
     *        B is block quantized and column major.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `major`

```
     * @brief Multiply float matrix A with quantized 4-bit integer matrix B.
     *        B is block quantized and column major.
     *        This k...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `matrix`

```

    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `meaning`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `mlas_qnbit`

```

#include "mlas_qnbit.h"
#include "mlasi.h"
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `mlasi`

```
#include "mlas_qnbit.h"
#include "mlasi.h"

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `module`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `multiplication`

```

    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `multiplying`

```
     * @param[in]   BlkLen          number of quantized values per block
     * @param[in]   ComputeType     GEMM compute type (e.g., multiplying floa...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Number`

```
     *
     * @param       BlkLen              Number of values in a block.
     * @param       A                   Supplies the A matrix.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `needed`

```
     * @brief Gets the required size in bytes of the per-GEMM intermediate workspace.
     *        Returns a size of zero if no intermediate workspac...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `nullptr`

```

    SQ4BitGemmPackQuantBDataSize_Fn* SQ4BitGemmPackQuantBDataSize = nullptr;

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `number`

```
     * @param[in]   K               column size of matrix A and row size of matrix B
     * @param[in]   BlkLen          number of quantized values pe...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## O

### `Only`

```
     *                                      (CountN + 16 - 1) / 16 * 16 * (CountK + BlkLen - 1) / BlkLen * BlkLen
     *                              ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Optional`

```
     * @param       QuantBScale         Supplies the quantized B matrix block scale values.
     * @param       QuantBZeroPoint     Supplies the quant...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `one`

```
    /**
     * @brief Block quantize values from one row of matrix A from floats to quantized 8-bit integers.
     *
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `optional`

```
    meaning values of B are divided into blocks and each block has its own
    scale and optional zero point.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `out`

```
     * @param       QuantBZeroPoint     Supplies the quantized B matrix block zero point values. Optional.
     * @param[out]  C                   Sup...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `output`

```
     * @param       QuantBZeroPoint     Supplies the quantized B matrix block zero point values. Optional.
     * @param[out]  C                   Sup...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `own`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## P

### `PackedQuantBDataBegin`

```
        const std::byte* QuantBDataBegin,
        std::byte* PackedQuantBDataBegin,
        MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Packs`

```

    /** Packs quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBData(). */
    typedef void(SQ4BitGemmPackQuantBData_Fn)(
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `packed`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `packing`

```
    //
    // Quantized B data packing function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `param`

```
     *
     * @param[in]   M               row size of matrix A and C
     * @param[in]   N               column size of matrix B and C
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `per`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `point`

```
    meaning values of B are divided into blocks and each block has its own
    scale and optional zero point.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `prototypes`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## Q

### `Q4BitBlkDequantBForSgemm_CompFp32`

```
     */
    typedef void(Q4BitBlkDequantBForSgemm_CompFp32_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Q4BitBlkDequantBForSgemm_CompFp32_Fn`

```
     */
    typedef void(Q4BitBlkDequantBForSgemm_CompFp32_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `QuantA`

```
     * @param       BlkLen              Number of values in a block.
     * @param       QuantA              Supplies the quantized A matrix.
        ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `QuantBData`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `QuantBDataBegin`

```
        MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType,
        const std::byte* QuantBDataBegin,
        std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `QuantBScale`

```
     * @param       QuantBData          Supplies the quantized B matrix block data.
     * @param       QuantBScale         Supplies the quantized B m...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `QuantBZeroPoint`

```
     * @param       QuantBScale         Supplies the quantized B matrix block scale values.
     * @param       QuantBZeroPoint     Supplies the quant...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `QuantizeARow_CompInt8`

```
     */
    typedef void(QuantizeARow_CompInt8_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `QuantizeARow_CompInt8_Fn`

```
     */
    typedef void(QuantizeARow_CompInt8_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Quantized`

```
    //
    // Quantized B data packing function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `quantize`

```
    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `quantized`

```
    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## R

### `Returns`

```
     * @brief Gets the required size in bytes of the per-GEMM intermediate workspace.
     *        Returns a size of zero if no intermediate workspac...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `required`

```
    /**
     * @brief Gets the required size in bytes of the per-GEMM intermediate workspace.
     *        Returns a size of zero if no intermediate ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `return`

```
{
    return BlkLen * BlkBitWidth / 8;
}
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `row`

```
     *
     * @param[in]   M               row size of matrix A and C
     * @param[in]   N               column size of matrix B and C
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `rows`

```
     *        B is block quantized and column major.
     *        This kernel handles the special case where M, the number of rows of A and C, is 1.
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `running`

```
     *        B is a quantized 4-bit integer matrix that is block quantized and column major.
     *        This is equivalent to dequantizing B and t...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## S

### `SQ4BitGemmM1Kernel_CompFp32`

```
     */
    typedef void(SQ4BitGemmM1Kernel_CompFp32_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmM1Kernel_CompFp32_Fn`

```
     */
    typedef void(SQ4BitGemmM1Kernel_CompFp32_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8`

```
     */
    typedef void(SQ4BitGemmM1Kernel_CompInt8_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_Fn`

```
     */
    typedef void(SQ4BitGemmM1Kernel_CompInt8_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPackQuantBData`

```
    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQu...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPackQuantBDataSize`

```
    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQu...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPackQuantBDataSize_Fn`

```
    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQu...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPackQuantBData_Fn`

```
    /** Packs quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBData(). */
    typedef void(SQ4BitGemmPackQuantBData_Fn)(
      ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment`

```
     */
    typedef size_t(SQ4BitGemmPerGemmWorkspaceAlignment_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment_Fn`

```
     */
    typedef size_t(SQ4BitGemmPerGemmWorkspaceAlignment_Fn)(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize`

```
     */
    typedef size_t(SQ4BitGemmPerGemmWorkspaceSize_Fn)(
        size_t M,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize_Fn`

```
     */
    typedef size_t(SQ4BitGemmPerGemmWorkspaceSize_Fn)(
        size_t M,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `SQNBitGemm`

```
    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `See`

```

    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Sgemm`

```
    /**
     * @brief Dequantize B into the format expected by the Sgemm kernel.
     *        B is a quantized 4-bit integer matrix that is block qua...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `Supplies`

```
     * @param       BlkLen              Number of values in a block.
     * @param       A                   Supplies the A matrix.
     * @param     ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `scale`

```
    meaning values of B are divided into blocks and each block has its own
    scale and optional zero point.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `should`

```
     * @param[out]  FpData              Supplies the output buffer for the dequantized B float data.
     *                                  It should...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `simplified`

```
     *                                  elements. Only the first (CountN + 16 - 1) / 16 * 16 * CountK elements are
     *                             ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `size`

```

constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `size_t`

```

constexpr MLAS_FORCEINLINE size_t
MlasQNBitBlkDataSizeInBytes(size_t BlkBitWidth, size_t BlkLen)
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `space`

```
    //
    // Workspace size calculation function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `special`

```
     *        B is block quantized and column major.
     *        This kernel handles the special case where M, the number of rows of A and C, is 1.
...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `sqnbitgemm`

```

    sqnbitgemm.h

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `std`

```
        MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType,
        const std::byte* QuantBDataBegin,
        std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `struct`

```
//
// Kernel dispatch structure.
//
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `structure`

```
//
// Kernel dispatch structure.
//
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## T

### `This`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `ThreadPool`

```
        std::byte* PackedQuantBDataBegin,
        MLAS_THREADPOOL* ThreadPool
    );
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `template`

```

template <size_t BlkBitWidth>
constexpr MLAS_FORCEINLINE size_t
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `that`

```
     * @brief Dequantize B into the format expected by the Sgemm kernel.
     *        B is a quantized 4-bit integer matrix that is block quantized a...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `then`

```
     *        B is a quantized 4-bit integer matrix that is block quantized and column major.
     *        This is equivalent to dequantizing B and t...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `type`

```

    This module includes kernel function prototypes and helper functions for
    implementing SQNBitGemm.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `typedef`

```
    /** Gets size of packed quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBDataSize(). */
    typedef size_t(SQ4BitGemmPackQu...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `useful`

```
     *                                  elements. Only the first (CountN + 16 - 1) / 16 * 16 * CountK elements are
     *                             ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## V

### `values`

```
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
    meaning values of B are divided into blocks and each block has its own...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `vector`

```
     * @param       BlockStrideQuantB   Number of blocks between adjacent columns of the quantized B matrix.
     * @param       Bias                B...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `void`

```
    /** Packs quantized B data containing 4-bit integers. See MlasSQNBitGemmPackQuantBData(). */
    typedef void(SQ4BitGemmPackQuantBData_Fn)(
      ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## W

### `Workspace`

```
    //
    // Workspace size calculation function prototypes.
    //
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `where`

```

    SQNBitGemm is a matrix/matrix multiplication, A*B, where A is a float
    matrix and B is a n-bit quantized integer matrix. B is block quantized,
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `with`

```
    /**
     * @brief Multiply float matrix A with quantized 4-bit integer matrix B.
     *        B is block quantized and column major.
```

[↑ Back to docs](sqnbitgemm_h_docs.md)

### `workspace`

```
    /**
     * @brief Gets the required size in bytes of the per-GEMM intermediate workspace.
     *        Returns a size of zero if no intermediate ...
```

[↑ Back to docs](sqnbitgemm_h_docs.md)


## Z

### `zero`

```
    meaning values of B are divided into blocks and each block has its own
    scale and optional zero point.

```

[↑ Back to docs](sqnbitgemm_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
