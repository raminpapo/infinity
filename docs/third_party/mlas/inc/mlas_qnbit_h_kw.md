# Keywords Index: mlas_qnbit.h

**Source:** `third_party/mlas/inc/mlas_qnbit.h`
**Total Keywords:** 184

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Address`

```
 * @param[inout]    DataParams      An array (size BatchN) of parameter blocks
 * @param[in]       Workspace       Address of intermediate workspace b...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `accumulator`

```
    CompUndef = 0, /*!< undef */
    CompFp32,      /*!< input fp32, accumulator fp32 */
    CompFp16,      /*!< input fp16, accumulator fp16 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `accuracy`

```
/**
 * @brief Define compute types of block quantization, in order of decreasing accuracy.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `actual`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `address`

```
struct MLAS_SQNBIT_GEMM_DATA_PARAMS {
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;              ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `and`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `apply`

```

    ///< optional post processing to apply to result matrix
    MLAS_GEMM_POSTPROCESSOR<float>* PostProcessor = nullptr;
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `array`

```
 * @param[in]       ComputeType     GEMM compute type (e.g., multiplying float or int8 values)
 * @param[inout]    DataParams      An array (size Batc...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `available`

```
/**
 * @brief Determines whether a float32/quantized n-bit int GEMM implementation is available on the current platform.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## B

### `BatchN`

```
 * @param[in]       K               column size of matrix A and row size of matrix B
 * @param[in]       BatchN          number of batches
 * @param[i...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Batched`

```
/**
 * @brief Batched GEMM:  C = A * B + Bias
 *        A must be a float32 matrix
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Bias`

```
    const void* QuantBZeroPoint = nullptr;  ///< optional address of zero point values of quantized B, one per block
    const float* Bias = nullptr; ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `BlkBitWidth`

```
 * @param[in]       BatchN          number of batches
 * @param[in]       BlkBitWidth     quantized value bit width (e.g., 4 means 4 bit ints)
 * @par...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `BlkLen`

```
 * @param[in]       BlkBitWidth     quantized value bit width (e.g., 4 means 4 bit ints)
 * @param[in]       BlkLen          number of quantized value...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `batches`

```
 * @param[in]       K               column size of matrix A and row size of matrix B
 * @param[in]       BatchN          number of batches
 * @param[i...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `bf16`

```
    CompFp16,      /*!< input fp16, accumulator fp16 */
    CompBf16,      /*!< input bf16, accumulator fp32 */
    CompInt8,      /*!< input int8, ac...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `bit`

```

    mlas_qnbit.h

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `block`

```
    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `blocked`

```
    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `blocks`

```
 * @param[in]       ComputeType     GEMM compute type (e.g., multiplying float or int8 values)
 * @param[inout]    DataParams      An array (size Batc...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `bool`

```
 */
bool MLASCALL
MlasIsSQNBitGemmAvailable(
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `brief`

```
/**
 * @brief Define compute types of block quantization, in order of decreasing accuracy.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `buffer`

```
 *        Call MlasSQNBitGemmPackQuantBDataSize() with the same parameters to determine whether
 *          MLAS_SQNBIT_GEMM_DATA_PARAMS::QuantBData i...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `bytes`

```
                                    If MlasSQNBitGemmBatchWorkspaceSize() returns a non-zero value, this must be a
                                   ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## C

### `Call`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `CompBf16`

```
    CompFp16,      /*!< input fp16, accumulator fp16 */
    CompBf16,      /*!< input bf16, accumulator fp32 */
    CompInt8,      /*!< input int8, ac...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `CompFp16`

```
    CompFp32,      /*!< input fp32, accumulator fp32 */
    CompFp16,      /*!< input fp16, accumulator fp16 */
    CompBf16,      /*!< input bf16, ac...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `CompFp32`

```
    CompUndef = 0, /*!< undef */
    CompFp32,      /*!< input fp32, accumulator fp32 */
    CompFp16,      /*!< input fp16, accumulator fp16 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `CompInt8`

```
    CompBf16,      /*!< input bf16, accumulator fp32 */
    CompInt8,      /*!< input int8, accumulator int32 */

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `CompLeastAccurate`

```
    CompMostAccurate = CompUndef,
    CompLeastAccurate = CompInt8,
} MLAS_SQNBIT_GEMM_COMPUTE_TYPE;
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `CompMostAccurate`

```

    CompMostAccurate = CompUndef,
    CompLeastAccurate = CompInt8,
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `CompUndef`

```
typedef enum {
    CompUndef = 0, /*!< undef */
    CompFp32,      /*!< input fp32, accumulator fp32 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `ComputeType`

```
 * @param[in]       BlkLen          number of quantized values per block
 * @param[in]       ComputeType     GEMM compute type (e.g., multiplying floa...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `called`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `calling`

```
 * @brief Gets the size in bytes of the packed quantized B data.
 * If non-zero, the quantized B data must first be packed by calling MlasSQNBitGemmPa...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `column`

```
 * @param[in]       M               row size of matrix A and C
 * @param[in]       N               column size of matrix B and C
 * @param[in]       K...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `compress`

```

    N-bit block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `compute`

```
/**
 * @brief Define compute types of block quantization, in order of decreasing accuracy.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `const`

```
struct MLAS_SQNBIT_GEMM_DATA_PARAMS {
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;              ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `contains`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `current`

```
/**
 * @brief Determines whether a float32/quantized n-bit int GEMM implementation is available on the current platform.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## D

### `Data`

```
/**
 * @brief Data parameters for float/n-bit quantized int GEMM routine.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `DataParams`

```
 *        Call MlasSQNBitGemmPackQuantBDataSize() with the same parameters to determine whether
 *          MLAS_SQNBIT_GEMM_DATA_PARAMS::QuantBData i...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Define`

```
/**
 * @brief Define compute types of block quantization, in order of decreasing accuracy.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Determines`

```
/**
 * @brief Determines whether a float32/quantized n-bit int GEMM implementation is available on the current platform.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `data`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `decreasing`

```
/**
 * @brief Define compute types of block quantization, in order of decreasing accuracy.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `determine`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `dimension`

```
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;                         ///< leading dimension of A...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `directly`

```
 * this size, and then that packed quantized B data buffer must be passed to MlasSQNBitGemmBatch().
 * If zero, MlasSQNBitGemmPackQuantBData() must no...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## E

### `enum`

```
 */
typedef enum {
    CompUndef = 0, /*!< undef */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `expects`

```
/**
 * @brief Packs the quantized B data in a format that the kernel expects.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## F

### `first`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `float`

```
/**
 * @brief Data parameters for float/n-bit quantized int GEMM routine.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `float32`

```
struct MLAS_SQNBIT_GEMM_DATA_PARAMS {
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;              ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `for`

```
    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `format`

```
/**
 * @brief Packs the quantized B data in a format that the kernel expects.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `fp16`

```
    CompFp32,      /*!< input fp32, accumulator fp32 */
    CompFp16,      /*!< input fp16, accumulator fp16 */
    CompBf16,      /*!< input bf16, ac...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `fp32`

```
    CompUndef = 0, /*!< undef */
    CompFp32,      /*!< input fp32, accumulator fp32 */
    CompFp16,      /*!< input fp16, accumulator fp16 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `function`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## G

### `GEMM`

```
    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Gets`

```
/**
 * @brief Gets the size in bytes of the intermediate workspace buffer required by the float32/quantized n-bit int GEMM
 * implementation. If zero,...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## I

### `implementation`

```
/**
 * @brief Determines whether a float32/quantized n-bit int GEMM implementation is available on the current platform.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `include`

```

#include "mlas.h"
#include "mlas_gemm_postprocessor.h"
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `inout`

```
 * @param[in]       ComputeType     GEMM compute type (e.g., multiplying float or int8 values)
 * @param[inout]    DataParams      An array (size Batc...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `input`

```
    CompUndef = 0, /*!< undef */
    CompFp32,      /*!< input fp32, accumulator fp32 */
    CompFp16,      /*!< input fp16, accumulator fp16 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `int`

```
    CompBf16,      /*!< input bf16, accumulator fp32 */
    CompInt8,      /*!< input int8, accumulator int32 */

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `int32`

```
    CompBf16,      /*!< input bf16, accumulator fp32 */
    CompInt8,      /*!< input int8, accumulator int32 */

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `int8`

```
    CompBf16,      /*!< input bf16, accumulator fp32 */
    CompInt8,      /*!< input int8, accumulator int32 */

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `intermediate`

```
 *        Call MlasSQNBitGemmBatchWorkspaceSize() with the same parameters to determine whether `Workspace` should
 *          point to an intermediat...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `ints`

```
 * @param[in]       BatchN          number of batches
 * @param[in]       BlkBitWidth     quantized value bit width (e.g., 4 means 4 bit ints)
 * @par...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## K

### `kernel`

```
/**
 * @brief Packs the quantized B data in a format that the kernel expects.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `language`

```
    N-bit block quantization is used to compress weight tensors of large
    language models.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `large`

```

    N-bit block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `last`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `lda`

```
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;                         ///< leading dimension of A...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `ldc`

```
    float* C = nullptr;                     ///< address of result matrix
    size_t ldc = 0;                         ///< leading dimension of C

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `leading`

```
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;                         ///< leading dimension of A...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `least`

```
                                    If MlasSQNBitGemmBatchWorkspaceSize() returns a non-zero value, this must be a
                                   ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MLASCALL`

```
 */
void MLASCALL
MlasSQNBitGemmBatch(
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MLAS_GEMM_POSTPROCESSOR`

```
    ///< optional post processing to apply to result matrix
    MLAS_GEMM_POSTPROCESSOR<float>* PostProcessor = nullptr;
};
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MLAS_SQNBIT_GEMM_COMPUTE_TYPE`

```
    CompLeastAccurate = CompInt8,
} MLAS_SQNBIT_GEMM_COMPUTE_TYPE;

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MLAS_SQNBIT_GEMM_DATA_PARAMS`

```
 */
struct MLAS_SQNBIT_GEMM_DATA_PARAMS {
    const float* A = nullptr;               ///< address of A (float32 matrix)
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MLAS_THREADPOOL`

```
    void* Workspace,
    MLAS_THREADPOOL* ThreadPool = nullptr
);
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MlasIsSQNBitGemmAvailable`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MlasSQNBitGemmBatch`

```
 *
 *        Call MlasSQNBitGemmBatchWorkspaceSize() with the same parameters to determine whether `Workspace` should
 *          point to an intermed...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MlasSQNBitGemmBatchWorkspaceSize`

```
 *
 *        Call MlasSQNBitGemmBatchWorkspaceSize() with the same parameters to determine whether `Workspace` should
 *          point to an intermed...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MlasSQNBitGemmPackQuantBData`

```
 *
 *        Call MlasSQNBitGemmPackQuantBDataSize() with the same parameters to determine whether
 *          MLAS_SQNBIT_GEMM_DATA_PARAMS::QuantBDat...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `MlasSQNBitGemmPackQuantBDataSize`

```
 *
 *        Call MlasSQNBitGemmPackQuantBDataSize() with the same parameters to determine whether
 *          MLAS_SQNBIT_GEMM_DATA_PARAMS::QuantBDat...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `many`

```
                                    If MlasSQNBitGemmBatchWorkspaceSize() returns a non-zero value, this must be a
                                   ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `matrix`

```
struct MLAS_SQNBIT_GEMM_DATA_PARAMS {
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;              ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `may`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `means`

```
 * @param[in]       BatchN          number of batches
 * @param[in]       BlkBitWidth     quantized value bit width (e.g., 4 means 4 bit ints)
 * @par...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `mlas`

```

    mlas_qnbit.h

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `mlas_gemm_postprocessor`

```
#include "mlas.h"
#include "mlas_gemm_postprocessor.h"

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `mlas_qnbit`

```

    mlas_qnbit.h

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `models`

```
    N-bit block quantization is used to compress weight tensors of large
    language models.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `module`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `multiplying`

```
 * @param[in]       BlkLen          number of quantized values per block
 * @param[in]       ComputeType     GEMM compute type (e.g., multiplying floa...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `must`

```
 * @brief Batched GEMM:  C = A * B + Bias
 *        A must be a float32 matrix
 *        B must be a quantized and packed n-bit int matrix
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `non`

```
 * @param[in]       Workspace       Address of intermediate workspace buffer.
                                    If MlasSQNBitGemmBatchWorkspaceSize(...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `not`

```
 * this size, and then that packed quantized B data buffer must be passed to MlasSQNBitGemmBatch().
 * If zero, MlasSQNBitGemmPackQuantBData() must no...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `nullptr`

```
struct MLAS_SQNBIT_GEMM_DATA_PARAMS {
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;              ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `number`

```
 * @param[in]       K               column size of matrix A and row size of matrix B
 * @param[in]       BatchN          number of batches
 * @param[i...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## O

### `Otherwise`

```
                                    If MlasSQNBitGemmBatchWorkspaceSize() returns a non-zero value, this must be a
                                   ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `one`

```
    const void* QuantBData = nullptr;       ///< address of quantized B (quantized n-bit int values)
    const float* QuantBScale = nullptr;     ///< ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `optional`

```
    const float* QuantBScale = nullptr;     ///< address of scale values of quantized B, one per block
    const void* QuantBZeroPoint = nullptr;  ///...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `order`

```
/**
 * @brief Define compute types of block quantization, in order of decreasing accuracy.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `out`

```
/**
 * @brief Data parameters for float/n-bit quantized int GEMM routine.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## P

### `PackedQuantBData`

```
 * @param[in]   QuantBData          quantized B data
 * @param[out]  PackedQuantBData    packed quantized B data
 * @param[in]   ThreadPool          o...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `Packs`

```
/**
 * @brief Packs the quantized B data in a format that the kernel expects.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `PostProcessor`

```
    ///< optional post processing to apply to result matrix
    MLAS_GEMM_POSTPROCESSOR<float>* PostProcessor = nullptr;
};
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `packed`

```
 *        A must be a float32 matrix
 *        B must be a quantized and packed n-bit int matrix
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `param`

```
/**
 * @brief Data parameters for float/n-bit quantized int GEMM routine.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `parameter`

```
/**
 * @brief Data parameters for float/n-bit quantized int GEMM routine.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `parameters`

```
/**
 * @brief Data parameters for float/n-bit quantized int GEMM routine.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `passed`

```
 * If non-zero, the quantized B data must first be packed by calling MlasSQNBitGemmPackQuantBData() with a buffer of
 * this size, and then that packe...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `per`

```
    const void* QuantBData = nullptr;       ///< address of quantized B (quantized n-bit int values)
    const float* QuantBScale = nullptr;     ///< ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `platform`

```
/**
 * @brief Determines whether a float32/quantized n-bit int GEMM implementation is available on the current platform.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `point`

```
    const float* QuantBScale = nullptr;     ///< address of scale values of quantized B, one per block
    const void* QuantBZeroPoint = nullptr;  ///...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `pool`

```
                                    buffer with at least that many bytes. Otherwise, it may be nullptr.
 * @param[in]       ThreadPool      optional t...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `post`

```
#include "mlas.h"
#include "mlas_gemm_postprocessor.h"

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `procedure`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `processing`

```

    ///< optional post processing to apply to result matrix
    MLAS_GEMM_POSTPROCESSOR<float>* PostProcessor = nullptr;
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `prototypes`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `public`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## Q

### `QuantBData`

```
    size_t lda = 0;                         ///< leading dimension of A
    const void* QuantBData = nullptr;       ///< address of quantized B (quant...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `QuantBScale`

```
    const void* QuantBData = nullptr;       ///< address of quantized B (quantized n-bit int values)
    const float* QuantBScale = nullptr;     ///< ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScale = nullptr;     ///< address of scale values of quantized B, one per block
    const void* QuantBZeroPoint = nullptr;  ///...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `quantization`

```

    N-bit block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `quantized`

```
    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## R

### `required`

```
/**
 * @brief Gets the size in bytes of the intermediate workspace buffer required by the float32/quantized n-bit int GEMM
 * implementation. If zero,...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `result`

```
    const float* Bias = nullptr;            ///< optional address of Bias, vector size N
    float* C = nullptr;                     ///< address of r...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `returns`

```
 * @param[in]       Workspace       Address of intermediate workspace buffer.
                                    If MlasSQNBitGemmBatchWorkspaceSize(...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `routine`

```
/**
 * @brief Data parameters for float/n-bit quantized int GEMM routine.
 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `row`

```
 *
 * @param[in]       M               row size of matrix A and C
 * @param[in]       N               column size of matrix B and C
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## S

### `same`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `scale`

```
    const void* QuantBData = nullptr;       ///< address of quantized B (quantized n-bit int values)
    const float* QuantBScale = nullptr;     ///< ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `should`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `size`

```
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;                         ///< leading dimension of A...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `size_t`

```
    const float* A = nullptr;               ///< address of A (float32 matrix)
    size_t lda = 0;                         ///< leading dimension of A...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `special`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `struct`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `structures`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## T

### `This`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `ThreadPool`

```
                                    buffer with at least that many bytes. Otherwise, it may be nullptr.
 * @param[in]       ThreadPool      optional t...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `tensors`

```

    N-bit block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `that`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `then`

```
 * If non-zero, the quantized B data must first be packed by calling MlasSQNBitGemmPackQuantBData() with a buffer of
 * this size, and then that packe...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `this`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `thread`

```
                                    buffer with at least that many bytes. Otherwise, it may be nullptr.
 * @param[in]       ThreadPool      optional t...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `type`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `typedef`

```
 */
typedef enum {
    CompUndef = 0, /*!< undef */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `types`

```

    This module contains the public data structures and procedure prototypes
    for blocked n-bit quantized GEMM.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## U

### `undef`

```
typedef enum {
    CompUndef = 0, /*!< undef */
    CompFp32,      /*!< input fp32, accumulator fp32 */
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `use`

```

    N-bit block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `used`

```

    N-bit block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## V

### `value`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `values`

```

    // special values that should be the first and last actual values

```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `vector`

```
    const void* QuantBZeroPoint = nullptr;  ///< optional address of zero point values of quantized B, one per block
    const float* Bias = nullptr; ...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `void`

```
    size_t lda = 0;                         ///< leading dimension of A
    const void* QuantBData = nullptr;       ///< address of quantized B (quant...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## W

### `Workspace`

```
 *
 *        Call MlasSQNBitGemmBatchWorkspaceSize() with the same parameters to determine whether `Workspace` should
 *          point to an intermed...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `weight`

```

    N-bit block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `whether`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `width`

```
 * @param[in]       BatchN          number of batches
 * @param[in]       BlkBitWidth     quantized value bit width (e.g., 4 means 4 bit ints)
 * @par...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `with`

```
 *
 *        Call MlasIsSQNBitGemmAvailable() with the same parameters to determine whether this function may be called.
 *
```

[↑ Back to docs](mlas_qnbit_h_docs.md)

### `workspace`

```
 *        Call MlasSQNBitGemmBatchWorkspaceSize() with the same parameters to determine whether `Workspace` should
 *          point to an intermediat...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


## Z

### `zero`

```
    const float* QuantBScale = nullptr;     ///< address of scale values of quantized B, one per block
    const void* QuantBZeroPoint = nullptr;  ///...
```

[↑ Back to docs](mlas_qnbit_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
