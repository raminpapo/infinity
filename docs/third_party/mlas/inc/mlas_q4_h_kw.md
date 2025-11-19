# Keywords Index: mlas_q4.h

**Source:** `third_party/mlas/inc/mlas_q4.h`
**Total Keywords:** 251

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `After`

```
/**
 * @brief Blockwise 2 bits or 4 bits quantization. After quantization, the weights and zero points
 *        are packed row-wise. In terms of the ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `access`

```
 *        parameters (scales, zero points) are packed into separate matrices
 *        all in column major layout for faster access during subsequent ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `address`

```
struct MLAS_Q4_GEMM_DATA_PARAMS {
    const float* A = nullptr;        /**< address of A (float32 matrix)*/
    const void* B = nullptr;         /**< ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `algorithm`

```
#include <math.h>
#include <algorithm>

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `all`

```
 *        parameters (scales, zero points) are packed into separate matrices
 *        all in column major layout for faster access during subsequent ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `and`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `are`

```
 *        B must be a quantized and packed int4 blob
 *        All except C are [in] parameters
 */
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `array`

```
 * @param[in]  BatchN  number of batches
 * @param[inout]  DataParams  An array (size BatchN) of parameter blocks
 * @param[in]  ThreadPool
```

[↑ Back to docs](mlas_q4_h_docs.md)


## B

### `BatchN`

```
 * @param[in]  K       column size of matrix A and row size of matrix B
 * @param[in]  BatchN  number of batches
 * @param[inout]  DataParams  An arra...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Batched`

```
/**
 * @brief Batched GEMM:  C = A * B + Bias
 *        A must be a float32 matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Bias`

```
 * @brief Data parameters for Q4 GEMM routine
 *        C = A * B + Bias
 *        A must be a float32 matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `BlkQ4Sym`

```
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `BlkQ4Sym128`

```
    BlkQ4Sym64 = 2,  /*!< int4 Symmetric Block Quantization, 64 values per block*/
    BlkQ4Sym128 = 4  /*!< int4 Symmetric Block Quantization, 128 va...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `BlkQ4Sym64`

```
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_point is int8 type */
    BlkQ4Sym64 = 2,  /*!< int4 Symmetric Block Quantization, 64 values p...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `BlkQ4Zp8`

```
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_point is int8 t...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Block`

```
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Blockwise`

```
////////////////////////////////////////////////////////////
// Blockwise quantization and dequantization where quantization
// parameters are packed ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `batches`

```
 * @param[in]  K       column size of matrix A and row size of matrix B
 * @param[in]  BatchN  number of batches
 * @param[inout]  DataParams  An arra...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `bit`

```
*/
template <typename T, int qbits>
void
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `bits`

```
*/
template <typename T, int qbits>
void
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `blob`

```
 *        A must be a float32 matrix
 *        B must be a quantized and packed int4 blob
 *        All except C are [in] parameters
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `block`

```
    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `block_size`

```
/**
 * @brief For quantization type <T, block_size, columnwise>, and
 *        matrix shape [rows, columns], compute the shape of the
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `blocked`

```
    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `blocks`

```
/**
 * @brief Prepack and Quantize fp32 weight tensor to int4 blocks
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `blockwise`

```
/**
 * @brief Transpose blockwise quantized tensors. The src tensors are row major. src weights and zero
 *        points are packed row-wise. The dst...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `bool`

```
    int block_size,
    bool columnwise,
    int rows,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `brief`

```
/**
 * @brief Define types of block quantization
 */
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `buffer`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `buffers`

```
// Blockwise quantization and dequantization where quantization
// parameters are packed into separate buffers.
//
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `bytes`

```
/**
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)


## C

### `Calculate`

```
/**
 * @brief Calculate the buffer size needed for int8 block quantize
 * @param[in]  QType   Type of block quantization used
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Compute`

```
/**
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Computes`

```
/**
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `column`

```
 * @param QType  type of block quantization
 * @param N      the number of columns of matrix B.
 * @param K      the number of rows of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `columns`

```
 * @param QType  type of block quantization
 * @param N      the number of columns of matrix B.
 * @param K      the number of rows of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `columnwise`

```
/**
 * @brief For quantization type <T, block_size, columnwise>, and
 *        matrix shape [rows, columns], compute the shape of the
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `compress`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `compute`

```
 * @brief For quantization type <T, block_size, columnwise>, and
 *        matrix shape [rows, columns], compute the shape of the
 *        quantizati...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `const`

```
    void* PackedBuf,
    const float* FpData,
    size_t N,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `contains`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `current`

```
 * @param[in]  K       Number of columns of the input matrix
 * @return    buffer size (in bytes) needed, 0 if not yet supported on current hardware
*...
```

[↑ Back to docs](mlas_q4_h_docs.md)


## D

### `Data`

```
 * @param PackedBuf  destination buffer
 * @param FpData     the pointer to fp32 matrix
 * @param N          the number of columns of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `DataParams`

```
 * @param[in]  BatchN  number of batches
 * @param[inout]  DataParams  An array (size BatchN) of parameter blocks
 * @param[in]  ThreadPool
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Define`

```
/**
 * @brief Define types of block quantization
 */
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `data`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dequantization`

```
    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dequantize`

```
/**
 * @brief Unpack and dequantize from int4 to fp32, reverse operation of
 *        MlasQ4GemmPackB
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dequantized`

```
 *
 * @tparam ElementT     type of the dequantized matrix element, usually floating point
 * @tparam qbits        number of bits used for quantization...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `destination`

```
 * @param QType      type of block quantization
 * @param PackedBuf  destination buffer
 * @param FpData     the pointer to fp32 matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dimension`

```
 * @param K          the number of rows of matrix B.
 * @param ldb        leading dimension of B
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dst`

```
 *
 * @param dst                   points to the quantized matrix, shape [rows, columns] column major
 * @param scales                points to the sc...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dst_scales`

```
 * @param dst_weights       points to the quantized matrix, column major. Packed column-wise.
 * @param dst_scales        points to the scales matrix,...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dst_weights`

```
 * @param src_zero_points   points to the zero_points matrix, row major. Packed row-wise.
 * @param dst_weights       points to the quantized matrix, ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `dst_zero_points`

```
 * @param dst_scales        points to the scales matrix, column major
 * @param dst_zero_points   points to the zero_points matrix, column major. Pack...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `during`

```
 *        parameters (scales, zero points) are packed into separate matrices
 *        all in column major layout for faster access during subsequent ...
```

[↑ Back to docs](mlas_q4_h_docs.md)


## E

### `ElementT`

```
 *
 * @tparam ElementT             type of the input matrix element, usually floating point
 * @tparam qbits                number of bits used for qu...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `each`

```
 *
 * @param qbits                             The bit width of each quantized value.
 * @param block_size                        The number of quanti...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `element`

```
 * @param[out] q_data_size_in_bytes         The size in bytes of the quantized data.
 * @param[out] q_scale_num_elements         The size in elements ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `elements`

```
 * @param[out] q_data_size_in_bytes         The size in bytes of the quantized data.
 * @param[out] q_scale_num_elements         The size in elements ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `enum`

```
 */
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `except`

```
 *        B must be a quantized and packed int4 blob
 *        All except C are [in] parameters
 */
```

[↑ Back to docs](mlas_q4_h_docs.md)


## F

### `For`

```
/**
 * @brief For quantization type <T, block_size, columnwise>, and
 *        matrix shape [rows, columns], compute the shape of the
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `FpData`

```
 * @param PackedBuf  destination buffer
 * @param FpData     the pointer to fp32 matrix
 * @param N          the number of columns of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `false`

```
 * @param block_size                        The number of quantized values in a block.
 * @param columnwise                        Whether a block con...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `faster`

```
 *        parameters (scales, zero points) are packed into separate matrices
 *        all in column major layout for faster access during subsequent ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `float`

```
    void* PackedBuf,
    const float* FpData,
    size_t N,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `float32`

```
 *        C = A * B + Bias
 *        A must be a float32 matrix
 *        B must be a quantized and packed int4 blob
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `floating`

```
 *
 * @tparam ElementT             type of the input matrix element, usually floating point
 * @tparam qbits                number of bits used for qu...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `for`

```
    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `fp32`

```
/**
 * @brief Prepack and Quantize fp32 weight tensor to int4 blocks
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `from`

```
/**
 * @brief Unpack and dequantize from int4 to fp32, reverse operation of
 *        MlasQ4GemmPackB
```

[↑ Back to docs](mlas_q4_h_docs.md)


## G

### `GEMM`

```
/**
 * @brief Data parameters for Q4 GEMM routine
 *        C = A * B + Bias
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Given`

```
/**
 * @brief Given an input float 2-D matrix, perform blocked int8 quantize
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)


## H

### `hardware`

```
 * @param[in]  K       Number of columns of the input matrix
 * @return    buffer size (in bytes) needed, 0 if not yet supported on current hardware
*...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `have`

```
 * @brief Blockwise 2 bits or 4 bits quantization. After quantization, the weights and zero points
 *        are packed row-wise. In terms of the qbit...
```

[↑ Back to docs](mlas_q4_h_docs.md)


## I

### `Int4`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `include`

```

#include "mlas.h"
#include "mlas_gemm_postprocessor.h"
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `inout`

```
 * @param[in]  BatchN  number of batches
 * @param[inout]  DataParams  An array (size BatchN) of parameter blocks
 * @param[in]  ThreadPool
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `input`

```
 * @param[in]  QType   Type of block quantization used
 * @param[in]  M       Number of rows of the input matrix
 * @param[in]  K       Number of colu...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `int`

```
    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `int4`

```
    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `int8`

```
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_point is int8 t...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `into`

```
// Blockwise quantization and dequantization where quantization
// parameters are packed into separate buffers.
//
```

[↑ Back to docs](mlas_q4_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `language`

```
    Int4 block quantization is used to compress weight tensors of large
    language models.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `large`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `layout`

```
 * quantized matrix [q_rows, q_cols]. The quantized matrix
 * is in column major layout, with bits packed on the column.
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `lda`

```
    float* C = nullptr;              /**< address of result matrix */
    size_t lda = 0;                  /**< leading dimension of A */
    size_t l...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `ldb`

```
 * @param K          the number of rows of matrix B.
 * @param ldb        leading dimension of B
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `ldc`

```
    size_t lda = 0;                  /**< leading dimension of A */
    size_t ldc = 0;                  /**< leading dimension of C*/
    const MLAS_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `leading`

```
 * @param K          the number of rows of matrix B.
 * @param ldb        leading dimension of B
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `leading_dimension`

```
 * @param columns
 * @param leading_dimension
 * @param thread_pool
```

[↑ Back to docs](mlas_q4_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasQ4GemmPackBSize(
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MLAS_BLK_QUANT_TYPE`

```
    BlkQ4Sym128 = 4  /*!< int4 Symmetric Block Quantization, 128 values per block*/
} MLAS_BLK_QUANT_TYPE;

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MLAS_GEMM_POSTPROCESSOR`

```
    size_t ldc = 0;                  /**< leading dimension of C*/
    const MLAS_GEMM_POSTPROCESSOR<float>* OutputProcessor = nullptr;
};
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MLAS_Q4_GEMM_DATA_PARAMS`

```
 */
struct MLAS_Q4_GEMM_DATA_PARAMS {
    const float* A = nullptr;        /**< address of A (float32 matrix)*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MLAS_Q8Q4_GEMM_DATA_PARAMS`

```
 */
struct MLAS_Q8Q4_GEMM_DATA_PARAMS {
    const void* A = nullptr;     /**< address of A (quantized int8 blob)*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MLAS_THREADPOOL`

```
    const MLAS_Q4_GEMM_DATA_PARAMS* DataParams,
    MLAS_THREADPOOL* ThreadPool = nullptr
    );
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasBlockwiseQuantMetaShape`

```
void
MlasBlockwiseQuantMetaShape(
    int block_size,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasBlockwiseQuantizedBufferSizes`

```
void MLASCALL
MlasBlockwiseQuantizedBufferSizes(
    int qbits,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasBlockwiseQuantizedShape`

```
void
MlasBlockwiseQuantizedShape(
    int block_size,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasDequantizeBlockwise`

```
void
MlasDequantizeBlockwise(
    ElementT* dst,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQ4GemmBatch`

```
void MLASCALL
MlasQ4GemmBatch(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQ4GemmPackB`

```
MLASCALL
MlasQ4GemmPackBSize(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQ4GemmPackBSize`

```
MLASCALL
MlasQ4GemmPackBSize(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQ4GemmUnPackB`

```
MLASCALL
MlasQ4GemmUnPackB(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQ80BlkQuant`

```
MLASCALL
MlasQ80BlkQuantSize(MLAS_BLK_QUANT_TYPE QType, size_t M, size_t K);

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQ80BlkQuantSize`

```
MLASCALL
MlasQ80BlkQuantSize(MLAS_BLK_QUANT_TYPE QType, size_t M, size_t K);

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQ8Q4GemmBatch`

```
void MLASCALL
MlasQ8Q4GemmBatch(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQDQQuantizeBlockwise`

```
void
MlasQDQQuantizeBlockwise(
    const Tin* src,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQDQTransposeBlockwiseQuantized`

```
void
MlasQDQTransposeBlockwiseQuantized(
    const uint8_t* src_weights,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `MlasQuantizeBlockwise`

```
void
MlasQuantizeBlockwise(
    uint8_t* dst,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `major`

```
 * quantized matrix [q_rows, q_cols]. The quantized matrix
 * is in column major layout, with bits packed on the column.
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `math`

```

#include <math.h>
#include <algorithm>
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `matrices`

```
 * @brief Blockwise 4 bits quantization, resulting elements and quantization
 *        parameters (scales, zero points) are packed into separate matri...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `matrix`

```
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
 * @param QType  type of block quantization
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `meta_cols`

```
 *        matrix shape [rows, columns], compute the shape of the
 *        quantization parameter matrix [meta_rows, meta_cols]
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `meta_rows`

```
 *        matrix shape [rows, columns], compute the shape of the
 *        quantization parameter matrix [meta_rows, meta_cols]
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `mlas`

```

    mlas_q4.h

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `mlas_gemm_postprocessor`

```
#include "mlas.h"
#include "mlas_gemm_postprocessor.h"

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `mlas_q4`

```

    mlas_q4.h

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `models`

```
    Int4 block quantization is used to compress weight tensors of large
    language models.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `module`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `multiple`

```
 *        scales and zero_points have the same shape.
 *        columns must be multiple of 8 / qbits.
 * @tparam Tin
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `multiplication`

```
 *        all in column major layout for faster access during subsequent matrix
 *        multiplication.
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `must`

```
 *        C = A * B + Bias
 *        A must be a float32 matrix
 *        B must be a quantized and packed int4 blob
```

[↑ Back to docs](mlas_q4_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Number`

```
 * @param[in]  QType   Type of block quantization used
 * @param[in]  M       Number of rows of the input matrix
 * @param[in]  K       Number of colu...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `needed`

```
/**
 * @brief Calculate the buffer size needed for int8 block quantize
 * @param[in]  QType   Type of block quantization used
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `not`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `nullptr`

```
struct MLAS_Q4_GEMM_DATA_PARAMS {
    const float* A = nullptr;        /**< address of A (float32 matrix)*/
    const void* B = nullptr;         /**< ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `number`

```
/**
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)


## O

### `Optional`

```
 * @param[out] q_scale_num_elements         The size in elements of the scale quantization parameters.
 * @param[out] q_zero_point_size_in_bytes   The...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Output`

```
    size_t ldc = 0;                  /**< leading dimension of C*/
    const MLAS_GEMM_POSTPROCESSOR<float>* OutputProcessor = nullptr;
};
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `OutputProcessor`

```
    size_t ldc = 0;                  /**< leading dimension of C*/
    const MLAS_GEMM_POSTPROCESSOR<float>* OutputProcessor = nullptr;
};
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `operation`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `out`

```
/**
 * @brief Data parameters for Q4 GEMM routine
 *        C = A * B + Bias
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `output`

```
 * @param QType     Type of block quantization used
 * @param Qblob     Pointer to the output buffer
 * @param A         Pointer to the float matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)


## P

### `Packed`

```
 * @param QType      type of block quantization
 * @param PackedBuf  destination buffer
 * @param FpData     the pointer to fp32 matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `PackedBuf`

```
 * @param QType      type of block quantization
 * @param PackedBuf  destination buffer
 * @param FpData     the pointer to fp32 matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Pointer`

```
 * @param QType     Type of block quantization used
 * @param Qblob     Pointer to the output buffer
 * @param A         Pointer to the float matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Prepack`

```
/**
 * @brief Prepack and Quantize fp32 weight tensor to int4 blocks
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `pack`

```
/**
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `packed`

```
 * @param FpData     destination buffer, the fp32 matrix
 * @param PackedBuf  int4 quantized and packed data
 * @param N          the number of column...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `packing`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `param`

```
 *        a weight matrix
 * @param QType  type of block quantization
 * @param N      the number of columns of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `parameter`

```
/**
 * @brief Data parameters for Q4 GEMM routine
 *        C = A * B + Bias
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `parameters`

```
/**
 * @brief Data parameters for Q4 GEMM routine
 *        C = A * B + Bias
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `per`

```
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_point is int8 type */
    BlkQ4Sym64 = 2,  /*!< int4 Symmetric Block Quantization, 64 values p...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `perform`

```
/**
 * @brief Given an input float 2-D matrix, perform blocked int8 quantize
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `point`

```
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `pointer`

```
 * @param PackedBuf  destination buffer
 * @param FpData     the pointer to fp32 matrix
 * @param N          the number of columns of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `points`

```
 * @brief Blockwise 4 bits quantization, resulting elements and quantization
 *        parameters (scales, zero points) are packed into separate matri...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `procedure`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `prototypes`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `public`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)


## Q

### `Q8Q4`

```
/**
 * @brief Data parameters for Q8Q4 GEMM routine
 *        C = A * B + Bias
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `QType`

```
 *        a weight matrix
 * @param QType  type of block quantization
 * @param N      the number of columns of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Qblob`

```
 * @param QType     Type of block quantization used
 * @param Qblob     Pointer to the output buffer
 * @param A         Pointer to the float matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Quantization`

```
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Quantize`

```
/**
 * @brief Prepack and Quantize fp32 weight tensor to int4 blocks
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `q_cols`

```
 * matrix shape [rows, columns], compute the shape of the
 * quantized matrix [q_rows, q_cols]. The quantized matrix
 * is in column major layout, wit...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `q_data_size_in_bytes`

```
 * @param columns                           Number of matrix columns.
 * @param[out] q_data_size_in_bytes         The size in bytes of the quantized d...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `q_rows`

```
 * matrix shape [rows, columns], compute the shape of the
 * quantized matrix [q_rows, q_cols]. The quantized matrix
 * is in column major layout, wit...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `q_scale_num_elements`

```
 * @param[out] q_data_size_in_bytes         The size in bytes of the quantized data.
 * @param[out] q_scale_num_elements         The size in elements ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `q_zero_point_size_in_bytes`

```
 * @param[out] q_scale_num_elements         The size in elements of the scale quantization parameters.
 * @param[out] q_zero_point_size_in_bytes   The...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `qbits`

```
*/
template <typename T, int qbits>
void
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `quant_block_size`

```
 * @param columns
 * @param quant_block_size  number of elements in a quantize block
 * @param thread_pool
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `quantization`

```
    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `quantize`

```
/**
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `quantized`

```
 * @param FpData     destination buffer, the fp32 matrix
 * @param PackedBuf  int4 quantized and packed data
 * @param N          the number of column...
```

[↑ Back to docs](mlas_q4_h_docs.md)


## R

### `required`

```
/**
 * @brief Computes the number of bytes required to pack and int4-quantize
 *        a weight matrix
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `result`

```
    const float* Bias = nullptr;     /**< address of Bias, vector size N */
    float* C = nullptr;              /**< address of result matrix */
    ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `resulting`

```
/**
 * @brief Blockwise 4 bits quantization, resulting elements and quantization
 *        parameters (scales, zero points) are packed into separate m...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `return`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `reverse`

```
/**
 * @brief Unpack and dequantize from int4 to fp32, reverse operation of
 *        MlasQ4GemmPackB
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `routine`

```
/**
 * @brief Data parameters for Q4 GEMM routine
 *        C = A * B + Bias
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `row`

```
 * @param N      the number of columns of matrix B.
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the o...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `rows`

```
 * @param N      the number of columns of matrix B.
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the o...
```

[↑ Back to docs](mlas_q4_h_docs.md)


## S

### `Symmetric`

```
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `same`

```
 * @param src                   points to the floating point matrix, to be quantized, row major shape [rows, columns]
 * @param block_size            ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `scale`

```
 * @param[out] q_data_size_in_bytes         The size in bytes of the quantized data.
 * @param[out] q_scale_num_elements         The size in elements ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `scales`

```
 * @brief Blockwise 4 bits quantization, resulting elements and quantization
 *        parameters (scales, zero points) are packed into separate matri...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `separate`

```
// Blockwise quantization and dequantization where quantization
// parameters are packed into separate buffers.
//
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `shape`

```
 * @brief For quantization type <T, block_size, columnwise>, and
 *        matrix shape [rows, columns], compute the shape of the
 *        quantizati...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `share`

```
 * @param src                   points to the floating point matrix, to be quantized, row major shape [rows, columns]
 * @param block_size            ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `size`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `size_t`

```
*/
size_t
MLASCALL
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `sizes`

```
/**
 * @brief Compute the sizes of the quantized data and quantization parameter buffers.
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `src`

```
 * @param zero_points           points to the zero_points matrix, column major
 * @param src                   points to the floating point matrix, to...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `src_scales`

```
 *                          In uint8_t type, shape is [rows, columns * qbits / 8].
 * @param src_scales        points to the scales matrix, row major
...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `src_weights`

```
 * @tparam qbits            number of bits used for quantization, 2 or 4
 * @param src_weights       points to the quantized matrix, row major, shape ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `src_zero_points`

```
 * @param src_scales        points to the scales matrix, row major
 * @param src_zero_points   points to the zero_points matrix, row major. Packed row...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `struct`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `structures`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `subsequent`

```
 *        parameters (scales, zero points) are packed into separate matrices
 *        all in column major layout for faster access during subsequent ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `supported`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)


## T

### `The`

```
 * matrix shape [rows, columns], compute the shape of the
 * quantized matrix [q_rows, q_cols]. The quantized matrix
 * is in column major layout, wit...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `This`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `ThreadPool`

```
 * @param[inout]  DataParams  An array (size BatchN) of parameter blocks
 * @param[in]  ThreadPool
 * @return
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Tin`

```
 *        columns must be multiple of 8 / qbits.
 * @tparam Tin
 * @tparam qbits            number of bits used for quantization, 2 or 4
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Transpose`

```
/**
 * @brief Transpose blockwise quantized tensors. The src tensors are row major. src weights and zero
 *        points are packed row-wise. The dst...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `Type`

```
 *        a weight matrix
 * @param QType  type of block quantization
 * @param N      the number of columns of matrix B.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `template`

```
*/
template <typename T, int qbits>
void
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `tensor`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `tensors`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `terms`

```
 * @brief Blockwise 2 bits or 4 bits quantization. After quantization, the weights and zero points
 *        are packed row-wise. In terms of the qbit...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `thread_pool`

```
 * @param leading_dimension
 * @param thread_pool
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `tparam`

```
 *
 * @tparam T
 * @tparam qbits
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `true`

```
 * @param block_size                        The number of quantized values in a block.
 * @param columnwise                        Whether a block con...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `type`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `typedef`

```
 */
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `typename`

```
*/
template <typename T, int qbits>
void
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `types`

```

    This module contains the public data structures and procedure prototypes
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](mlas_q4_h_docs.md)


## U

### `Unpack`

```
/**
 * @brief Unpack and dequantize from int4 to fp32, reverse operation of
 *        MlasQ4GemmPackB
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `uint8_t`

```
MlasQuantizeBlockwise(
    uint8_t* dst,
    ElementT* scales,
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_q4_h_docs.md)

### `unsupported`

```
 *
 * If the qbits or block_size values are unsupported the output sizes will be zero.
 */
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `used`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `usually`

```
 *
 * @tparam ElementT             type of the input matrix element, usually floating point
 * @tparam qbits                number of bits used for qu...
```

[↑ Back to docs](mlas_q4_h_docs.md)


## V

### `value`

```
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_point is int8 type */
    BlkQ4Sym64 = 2,  /*!< int4 Symmetric Block Quantization, 64 values p...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `values`

```
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_point is int8 type */
    BlkQ4Sym64 = 2,  /*!< int4 Symmetric Block Quantization, 64 values p...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `vector`

```
    const void* B = nullptr;         /**< address of B (quantized and packed int4 blob)*/
    const float* Bias = nullptr;     /**< address of Bias, v...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `void`

```
*/
void
MLASCALL
```

[↑ Back to docs](mlas_q4_h_docs.md)


## W

### `Whether`

```
 * @param block_size                        The number of quantized values in a block.
 * @param columnwise                        Whether a block con...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `weight`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `weights`

```
/**
 * @brief Blockwise 2 bits or 4 bits quantization. After quantization, the weights and zero points
 *        are packed row-wise. In terms of the ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `when`

```
 * @param block_size            size of the block to quantize, elements from the same block share the same scale and zero point
 * @param columnwise  ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `where`

```
////////////////////////////////////////////////////////////
// Blockwise quantization and dequantization where quantization
// parameters are packed ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `width`

```
 *
 * @param qbits                             The bit width of each quantized value.
 * @param block_size                        The number of quanti...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `will`

```
 *
 * If the qbits or block_size values are unsupported the output sizes will be zero.
 */
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `wise`

```
////////////////////////////////////////////////////////////
// Blockwise quantization and dequantization where quantization
// parameters are packed ...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `with`

```
 * quantized matrix [q_rows, q_cols]. The quantized matrix
 * is in column major layout, with bits packed on the column.
 *
```

[↑ Back to docs](mlas_q4_h_docs.md)


## Y

### `yet`

```
 * @param K      the number of rows of matrix B.
 * @return size of the packing buffer, 0 if the operation is not yet supported.
*/
```

[↑ Back to docs](mlas_q4_h_docs.md)


## Z

### `zero`

```
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `zero_point`

```
typedef enum {
    BlkQ4Sym = 0,    /*!< int4 Symmetric Block Quantization, zero_point = 0 */
    BlkQ4Zp8 = 1,    /*!< int4 Block Quantization, zero_...
```

[↑ Back to docs](mlas_q4_h_docs.md)

### `zero_points`

```
 * @param scales                points to the scales matrix, column major
 * @param zero_points           points to the zero_points matrix, column maj...
```

[↑ Back to docs](mlas_q4_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
