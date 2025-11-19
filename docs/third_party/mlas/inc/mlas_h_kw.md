# Keywords Index: mlas.h

**Source:** `third_party/mlas/inc/mlas.h`
**Total Keywords:** 500

---


## A

### `AIsSigned`

```
 *
 ** NOTE: AIsSigned == true is not supported on non-ARM devices for now.
 **       AIsSigned == true is supported on ARM devices when BIsSigned is ...
```

[↑ Back to docs](mlas_h_docs.md)

### `AIsfp32`

```
    const MLAS_HALF_GEMM_POSTPROCESSOR* OutputProcessor = nullptr;
    bool AIsfp32 = false;             /**< matrix A is fp32, needs to be casted int...
```

[↑ Back to docs](mlas_h_docs.md)

### `APPLE`

```
#if defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
#if !defined(__APPLE__)
// Had to temporary disable fp16 under APPLE ARM64, as compilin...
```

[↑ Back to docs](mlas_h_docs.md)

### `ARM`

```

#if (defined(_M_AMD64) && !defined(_M_ARM64EC)) || defined(__x86_64__)
#define MLAS_TARGET_AMD64
```

[↑ Back to docs](mlas_h_docs.md)

### `ARM64`

```

#if (defined(_M_AMD64) && !defined(_M_ARM64EC)) || defined(__x86_64__)
#define MLAS_TARGET_AMD64
```

[↑ Back to docs](mlas_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](mlas_h_docs.md)

### `AccumulateBuffer`

```
    size_t ImageSize,
    int32_t* AccumulateBuffer
    );
```

[↑ Back to docs](mlas_h_docs.md)

### `AccumulateMode`

```
    ZeroMode,       // overwrite the output buffer
    AccumulateMode, // accumulate to the output buffer
};
```

[↑ Back to docs](mlas_h_docs.md)

### `Activation`

```
//
// Activation routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `ActivationKind`

```
    MlasHardSigmoidActivation,
    MlasActivationKindCount,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `Activation_`

```
        const MLAS_FP16* SumBuf = nullptr)
       : Activation_(Activation), SumBuf_(SumBuf)
    {}
```

[↑ Back to docs](mlas_h_docs.md)

### `Address`

```
 * @param[in]  K        Number of rows
 * @param[in]  B        Address of matrix B
 * @param[in]  ldb      leading dimension of input matrix B
```

[↑ Back to docs](mlas_h_docs.md)

### `Algebra`

```
//
// Basic Linear Algebra Subprograms (BLAS) types.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `Algorithm`

```
enum MLAS_CONV_ALGORITHM {
    MlasConvAlgorithmGemmDirect,
    MlasConvAlgorithmExpandThenGemm,
```

[↑ Back to docs](mlas_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_h_docs.md)

### `And`

```
 * Supplied sum tensor must be the same layout as the GEMM output tensor.
 * And the supplied sum tensor will be added to the tensor before activation...
```

[↑ Back to docs](mlas_h_docs.md)

### `Any`

```

// Any type with size=2 should work
using MLAS_FP16 = onnxruntime::MLFloat16;
```

[↑ Back to docs](mlas_h_docs.md)

### `Array`

```
 * @param [IN]  Shape        A single shape descriptor for all the multiplications
 * @param [IN]  DataParams   Array of data descriptors for the matr...
```

[↑ Back to docs](mlas_h_docs.md)

### `Avg`

```
/**
 * @brief Avg Pooling for fp16 nhwc
 * @param Input         Indirect buffer to activations
```

[↑ Back to docs](mlas_h_docs.md)

### `Avoid`

```
//
// N.B. Avoid including ONNX Runtime headers here to keep the dependencies for
// standalone MLAS test executables smaller.
```

[↑ Back to docs](mlas_h_docs.md)

### `acceleration`

```
/**
 * @brief Whether current CPU supports FP16 acceleration.
*/
```

[↑ Back to docs](mlas_h_docs.md)

### `accumulate`

```
    ZeroMode,       // overwrite the output buffer
    AccumulateMode, // accumulate to the output buffer
};
```

[↑ Back to docs](mlas_h_docs.md)

### `accumulation`

```
 * @param [IN] Shape        A single shape descriptor for all multiplicatons.
                            Currently A and B must be signed, and accumu...
```

[↑ Back to docs](mlas_h_docs.md)

### `across`

```
 *        input must be same: M, N, K, BIsSigned must be the
 *        same across all parameter blocks.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `activation`

```
// own job partition. Since filters (right hand side B matrix) is usually
// small in size, activations are divided horizontally. We need to provide
/...
```

[↑ Back to docs](mlas_h_docs.md)

### `activations`

```
// own job partition. Since filters (right hand side B matrix) is usually
// small in size, activations are divided horizontally. We need to provide
/...
```

[↑ Back to docs](mlas_h_docs.md)

### `add`

```
struct MLAS_SGEMM_DATA_PARAMS {
    const float* A = nullptr; /**< Supplies the address of matrix A */
    size_t lda = 0;           /**< Supplies the...
```

[↑ Back to docs](mlas_h_docs.md)

### `added`

```
 * @param OutputLeadingDimension    Output matrix leading dimension
 * @param Bias                      Optional bias vector, to be added
            ...
```

[↑ Back to docs](mlas_h_docs.md)

### `adding`

```
    size_t DilationShape[3];
    size_t Padding[6];
    size_t StrideShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `address`

```
struct MLAS_SGEMM_DATA_PARAMS {
    const float* A = nullptr; /**< Supplies the address of matrix A */
    size_t lda = 0;           /**< Supplies the...
```

[↑ Back to docs](mlas_h_docs.md)

### `advanced`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)

### `algebra`

```
    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.

```

[↑ Back to docs](mlas_h_docs.md)

### `all`

```
//
// Define the calling convention for Windows targets.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `alpha`

```
        struct {
            float alpha;
        } LeakyRelu;
```

[↑ Back to docs](mlas_h_docs.md)

### `also`

```
 ** NOTE: AIsSigned == true is not supported on non-ARM devices for now.
 **       AIsSigned == true is supported on ARM devices when BIsSigned is als...
```

[↑ Back to docs](mlas_h_docs.md)

### `and`

```

    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlas_h_docs.md)

### `architecture`

```
//
// Define the target architecture.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `are`

```
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation flag.
// When building an...
```

[↑ Back to docs](mlas_h_docs.md)

### `array`

```
                     of rows of matrix B.
 * @param Data       A array of matrices data parameters
 * @param BatchSize  Supplies number of multiplicat...
```

[↑ Back to docs](mlas_h_docs.md)


## B

### `BIsPacked`

```
    float beta = 0.0f;        /**< Supplies the scalar beta multiplier (see SGEMM definition) */
    bool BIsPacked = false;   /**< Whether B is pre-p...
```

[↑ Back to docs](mlas_h_docs.md)

### `BIsSigned`

```
 ** NOTE: AIsSigned == true is not supported on non-ARM devices for now.
 **       AIsSigned == true is supported on ARM devices when BIsSigned is als...
```

[↑ Back to docs](mlas_h_docs.md)

### `BIsfp32`

```
    bool AIsfp32 = false;             /**< matrix A is fp32, needs to be casted into fp16*/
    bool BIsfp32 = false;             /**< matrix B is fp3...
```

[↑ Back to docs](mlas_h_docs.md)

### `BLAS`

```
//
// Basic Linear Algebra Subprograms (BLAS) types.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `Basic`

```
//
// Basic Linear Algebra Subprograms (BLAS) types.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `Batch`

```
/**
 * @brief  Batched single precision matrix/matrix multiply operation (SGEMM)
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `BatchCount`

```
    size_t Dimensions;
    size_t BatchCount;
    size_t GroupCount;
```

[↑ Back to docs](mlas_h_docs.md)

### `BatchN`

```
 * @param [IN]  DataParams   Array of data descriptors for the matrices.
 * @param [IN]  BatchN       Size of the parameters array, also number of mul...
```

[↑ Back to docs](mlas_h_docs.md)

### `BatchSize`

```
 * @param Data       A array of matrices data parameters
 * @param BatchSize  Supplies number of multiplications in this batch
 * @param ThreadPool Su...
```

[↑ Back to docs](mlas_h_docs.md)

### `Batched`

```
/**
 * @brief  Batched single precision matrix/matrix multiply operation (SGEMM)
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `Beta`

```
    size_t K;
    float Beta;
    MLAS_CONV_ALGORITHM Algorithm;
```

[↑ Back to docs](mlas_h_docs.md)

### `Bfloat16`

```
/**
 * @brief Whether current CPU supports Bfloat16(bf16) acceleration.
 */
```

[↑ Back to docs](mlas_h_docs.md)

### `Bias`

```
    float* Buffer,
    const float* Bias,
    size_t M,
```

[↑ Back to docs](mlas_h_docs.md)

### `Bias_`

```
            Scale_(Scale),
            Bias_(Bias),
            OutputMode_(Mode),
```

[↑ Back to docs](mlas_h_docs.md)

### `Buffer`

```
MLASCALL
MlasGetPreferredBufferAlignment(
    void
```

[↑ Back to docs](mlas_h_docs.md)

### `base`

```
 * @param ThreadPool Supplies the thread pool object to use, else nullptr if the
                     base library threading support should be used.
 ...
```

[↑ Back to docs](mlas_h_docs.md)

### `batch`

```
 * @param Data       A array of matrices data parameters
 * @param BatchSize  Supplies number of multiplications in this batch
 * @param ThreadPool Su...
```

[↑ Back to docs](mlas_h_docs.md)

### `batches`

```
 * @param[in]  K       column size of matrix A and row size of matrix B
 * @param[in]  BatchN  number of batches
 * @param[inout]  DataParams  An arra...
```

[↑ Back to docs](mlas_h_docs.md)

### `batching`

```
 * @brief Batched GEMM, for multiplying multiple pairs of matrices.
 * Note:  We only support uniform batching, so shapes and types of the
 *        i...
```

[↑ Back to docs](mlas_h_docs.md)

### `before`

```
 * @param Bias                      Optional bias vector, to be added
                                    to the input before quantization
 * @param S...
```

[↑ Back to docs](mlas_h_docs.md)

### `beta`

```
            float alpha;
            float beta;
        } HardSigmoid;
```

[↑ Back to docs](mlas_h_docs.md)

### `bf16`

```
/**
 * @brief Whether current CPU supports Bfloat16(bf16) acceleration.
 */
```

[↑ Back to docs](mlas_h_docs.md)

### `bfloat16`

```
/**
 * @brief bfloat16 precision activation functions, with optional sum tensor.
 * Supplied sum tensor must be the same layout as the GEMM output ten...
```

[↑ Back to docs](mlas_h_docs.md)

### `bias`

```
 * @brief Requantize a block of the intermediate buffer to the output buffer,
 *        optionally adding the supplied bias
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `bigger`

```
 * intrincic, all of them with stride val 1. We use
 * a slightly bigger value to improve cache reuse.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `binary`

```
// the source files require a hardware specific compilation flag.
// When building an universial binary for APPLE, this flag would
// cause trouble fo...
```

[↑ Back to docs](mlas_h_docs.md)

### `blfoat16`

```
 * @brief For bfloat16 precision GEMM, convert the float matrix B
 *        to blfoat16 precision and pack it into a packing buffer
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `block`

```
 *        input must be same: M, N, K, BIsSigned must be the
 *        same across all parameter blocks.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `blocks`

```
 *        input must be same: M, N, K, BIsSigned must be the
 *        same across all parameter blocks.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `bool`

```
*/
bool
MLASCALL
```

[↑ Back to docs](mlas_h_docs.md)

### `brief`

```
/**
 * @brief Return whether the current CPU has over saturation problem
 *        when computing u8s8 matrix multiplication
```

[↑ Back to docs](mlas_h_docs.md)

### `buffer`

```
enum class MLAS_QGEMM_OUTPUT_MODE {
    ZeroMode,       // overwrite the output buffer
    AccumulateMode, // accumulate to the output buffer
```

[↑ Back to docs](mlas_h_docs.md)

### `building`

```
// the source files require a hardware specific compilation flag.
// When building an universial binary for APPLE, this flag would
// cause trouble fo...
```

[↑ Back to docs](mlas_h_docs.md)

### `but`

```
/**
 * @brief   Batched QGEMM. Similar to MlasGemmBatch, but right hand side matrix
 *          must be symmetrically quantized and prepacked.
```

[↑ Back to docs](mlas_h_docs.md)


## C

### `CBLAS_DIAG`

```
typedef enum { CblasUpper=121, CblasLower=122 } CBLAS_UPLO;
typedef enum { CblasNonUnit=131, CblasUnit=132 } CBLAS_DIAG;
typedef enum { CblasLeft=141,...
```

[↑ Back to docs](mlas_h_docs.md)

### `CBLAS_ENUM_DEFINED_H`

```

#ifndef CBLAS_ENUM_DEFINED_H
#define CBLAS_ENUM_DEFINED_H
```

[↑ Back to docs](mlas_h_docs.md)

### `CBLAS_SIDE`

```
typedef enum { CblasNonUnit=131, CblasUnit=132 } CBLAS_DIAG;
typedef enum { CblasLeft=141, CblasRight=142} CBLAS_SIDE;
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `CBLAS_TRANSPOSE`

```
#define CBLAS_ENUM_DEFINED_H
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, Cbl...
```

[↑ Back to docs](mlas_h_docs.md)

### `CBLAS_UPLO`

```
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, CblasLower=122 } CBLAS_UPLO;
typ...
```

[↑ Back to docs](mlas_h_docs.md)

### `CPU`

```
/**
 * @brief Return whether the current CPU has over saturation problem
 *        when computing u8s8 matrix multiplication
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasConjTrans`

```
#define CBLAS_ENUM_DEFINED_H
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, Cbl...
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasLeft`

```
typedef enum { CblasNonUnit=131, CblasUnit=132 } CBLAS_DIAG;
typedef enum { CblasLeft=141, CblasRight=142} CBLAS_SIDE;
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasLower`

```
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, CblasLower=122 } CBLAS_UPLO;
typ...
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasNoTrans`

```
#define CBLAS_ENUM_DEFINED_H
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, Cbl...
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasNonUnit`

```
typedef enum { CblasUpper=121, CblasLower=122 } CBLAS_UPLO;
typedef enum { CblasNonUnit=131, CblasUnit=132 } CBLAS_DIAG;
typedef enum { CblasLeft=141,...
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasRight`

```
typedef enum { CblasNonUnit=131, CblasUnit=132 } CBLAS_DIAG;
typedef enum { CblasLeft=141, CblasRight=142} CBLAS_SIDE;
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasTrans`

```
#define CBLAS_ENUM_DEFINED_H
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, Cbl...
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasUnit`

```
typedef enum { CblasUpper=121, CblasLower=122 } CBLAS_UPLO;
typedef enum { CblasNonUnit=131, CblasUnit=132 } CBLAS_DIAG;
typedef enum { CblasLeft=141,...
```

[↑ Back to docs](mlas_h_docs.md)

### `CblasUpper`

```
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, CblasLower=122 } CBLAS_UPLO;
typ...
```

[↑ Back to docs](mlas_h_docs.md)

### `Channels`

```
    size_t GroupCount;
    size_t InputChannels;
    size_t InputShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `Clip`

```
    MlasLogisticActivation,
    MlasClipActivation,
    MlasHardSigmoidActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `Convert`

```
MLASCALL
MlasConvertHalfToFloatBuffer(
    const unsigned short* Source,
```

[↑ Back to docs](mlas_h_docs.md)

### `Convolution`

```
//
// Convolution routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_h_docs.md)

### `Count`

```
    MlasHardSigmoidActivation,
    MlasActivationKindCount,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `CountM`

```
        size_t StartN,
        size_t CountM,
        size_t CountN,
```

[↑ Back to docs](mlas_h_docs.md)

### `CountN`

```
        size_t CountM,
        size_t CountN,
        size_t ldc
```

[↑ Back to docs](mlas_h_docs.md)

### `Currently`

```
// Symmetric QGEMM has limited buffer overrun.
// Currently only supported in ARM64
//
```

[↑ Back to docs](mlas_h_docs.md)

### `cache`

```
 * intrincic, all of them with stride val 1. We use
 * a slightly bigger value to improve cache reuse.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `called`

```
 * Half GEMM is computed tile by tile. When a tile of result matrix
 * is produced, the method Process() is called to process this tile.
 * Parameters...
```

[↑ Back to docs](mlas_h_docs.md)

### `calling`

```
//
// Define the calling convention for Windows targets.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `can`

```
 * @brief Half precision Batched GEMM:  C = A * B + Bias
 *        Either A or B can be fp32 or fp16
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `casted`

```
    const MLAS_HALF_GEMM_POSTPROCESSOR* OutputProcessor = nullptr;
    bool AIsfp32 = false;             /**< matrix A is fp32, needs to be casted int...
```

[↑ Back to docs](mlas_h_docs.md)

### `cause`

```
// When building an universial binary for APPLE, this flag would
// cause trouble for x64 target.

```

[↑ Back to docs](mlas_h_docs.md)

### `changed`

```
 *
 * This needs to be changed if we optimize depthwise
 * kernels.
```

[↑ Back to docs](mlas_h_docs.md)

### `channels`

```
 * @param Output        Supplies the address for the result tensor
 * @param Channels      # of input channels
 * @param OutputCount   # of output pix...
```

[↑ Back to docs](mlas_h_docs.md)

### `class`

```
//
// Forward declare the thread pool implementation class and half precision floating point.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `col`

```
 * @param M          Supplies the number of rows of matrix A and matrix C.
 * @param N          Supplies the number of columns of matrix B and matrix ...
```

[↑ Back to docs](mlas_h_docs.md)

### `column`

```
 * @param M          Supplies the number of rows of matrix A and matrix C.
 * @param N          Supplies the number of columns of matrix B and matrix ...
```

[↑ Back to docs](mlas_h_docs.md)

### `columns`

```
 * @param M          Supplies the number of rows of matrix A and matrix C.
 * @param N          Supplies the number of columns of matrix B and matrix ...
```

[↑ Back to docs](mlas_h_docs.md)

### `com`

```
#if !defined(__APPLE__)
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation f...
```

[↑ Back to docs](mlas_h_docs.md)

### `compilation`

```
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation flag.
// When building an...
```

[↑ Back to docs](mlas_h_docs.md)

### `compiling`

```
#if !defined(__APPLE__)
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation f...
```

[↑ Back to docs](mlas_h_docs.md)

### `computations`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)

### `compute`

```
//
// Miscellaneous compute routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `computed`

```
 *
 * Half GEMM is computed tile by tile. When a tile of result matrix
 * is produced, the method Process() is called to process this tile.
```

[↑ Back to docs](mlas_h_docs.md)

### `computing`

```
 * @brief Return whether the current CPU has over saturation problem
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/cont...
```

[↑ Back to docs](mlas_h_docs.md)

### `concurrency`

```
namespace onnxruntime {
    namespace concurrency {
        class ThreadPool;
```

[↑ Back to docs](mlas_h_docs.md)

### `conjg`

```
// C := alpha * op(A) * op(B) + beta * C
// op(X) = X or op(X) = transpose(X) or op(X) = conjg(transpose(X))
//
```

[↑ Back to docs](mlas_h_docs.md)

### `const`

```
MlasActivation(
    const MLAS_ACTIVATION* Activation,
    float* Buffer,
```

[↑ Back to docs](mlas_h_docs.md)

### `constexpr`

```
#if defined(MLAS_TARGET_ARM64)
constexpr size_t MLAS_SYMM_QGEMM_BUF_OVERRUN = 30;
#else
```

[↑ Back to docs](mlas_h_docs.md)

### `contains`

```

    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlas_h_docs.md)

### `content`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)

### `conv`

```
//
// Define the calling convention for Windows targets.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `convention`

```
//
// Define the calling convention for Windows targets.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `conversion`

```
 * Example implementation of this interface includes activations,
 * conversion from half precision to single precision, etc.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `convert`

```
 * @param[in] float2half  Whether the input is float that
 *                        needs to be converted to half precision
 * @return  size of the pa...
```

[↑ Back to docs](mlas_h_docs.md)

### `converted`

```
 * @param[in] float2half  Whether the input is float that
 *                        needs to be converted to half precision
 * @return  size of the pa...
```

[↑ Back to docs](mlas_h_docs.md)

### `convolution`

```
//
// Symmetric quantized integer convolution routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `count`

```
        size_t,         // Supplies the start col index of matrix
        size_t,         // Supplies the element count per row to process
        siz...
```

[↑ Back to docs](mlas_h_docs.md)

### `cpp`

```
 *
 * These kernels are implemented in qdwconv.cpp using
 * intrincic, all of them with stride val 1. We use
```

[↑ Back to docs](mlas_h_docs.md)

### `cstddef`

```

#include <cstddef>
#include <cstdlib>
```

[↑ Back to docs](mlas_h_docs.md)

### `cstdint`

```
#include <cstdlib>
#include <cstdint>

```

[↑ Back to docs](mlas_h_docs.md)

### `cstdlib`

```
#include <cstddef>
#include <cstdlib>
#include <cstdint>
```

[↑ Back to docs](mlas_h_docs.md)

### `current`

```
/**
 * @brief Return whether the current CPU has over saturation problem
 *        when computing u8s8 matrix multiplication
```

[↑ Back to docs](mlas_h_docs.md)


## D

### `DGEMM`

```
 */
struct MLAS_DGEMM_DATA_PARAMS {
    const double* A = nullptr; /**< Supplies the address of matrix A */
```

[↑ Back to docs](mlas_h_docs.md)

### `Data`

```
                     of rows of matrix B.
 * @param Data       A array of matrices data parameters
 * @param BatchSize  Supplies number of multiplicat...
```

[↑ Back to docs](mlas_h_docs.md)

### `DataParams`

```
{
    MLAS_SGEMM_DATA_PARAMS DataParams;
    DataParams.A = A;
```

[↑ Back to docs](mlas_h_docs.md)

### `DataType`

```
//
template<typename DataType>
void
```

[↑ Back to docs](mlas_h_docs.md)

### `Define`

```
//
// Define the calling convention for Windows targets.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `Depthwise`

```
#if defined(MLAS_TARGET_WASM_SCALAR)
    MlasConvAlgorithmDepthwise,
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `Destination`

```
    const unsigned short* Source,
    float* Destination,
    size_t Count
```

[↑ Back to docs](mlas_h_docs.md)

### `DilationShape`

```
    size_t KernelShape[3];
    size_t DilationShape[3];
    size_t Padding[6];
```

[↑ Back to docs](mlas_h_docs.md)

### `Dimensions`

```
    const MLAS_ACTIVATION* Activation;
    size_t Dimensions;
    size_t BatchCount;
```

[↑ Back to docs](mlas_h_docs.md)

### `Double`

```
/**
 * @brief  Double precision matrix/matrix multiply operation (DGEMM)
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `data`

```

    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlas_h_docs.md)

### `declare`

```
//
// Forward declare the thread pool implementation class and half precision floating point.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `define`

```

#if (_MSC_VER >= 800) || defined(_STDCALL_SUPPORTED)
#define MLASCALL __stdcall
```

[↑ Back to docs](mlas_h_docs.md)

### `defined`

```

#if (_MSC_VER >= 800) || defined(_STDCALL_SUPPORTED)
#define MLASCALL __stdcall
```

[↑ Back to docs](mlas_h_docs.md)

### `definition`

```
    size_t ldc = 0;           /**< Supplies the first dimension of matrix C. */
    float alpha = 1.0f;       /**< Supplies the scalar alpha multiplie...
```

[↑ Back to docs](mlas_h_docs.md)

### `deos`

```
    MlasGemmBatch(TransA,
                  CblasTrans,  // deos not matter when B is packed
                  M, N, K, &DataParams, 1, ThreadPool);
```

[↑ Back to docs](mlas_h_docs.md)

### `dependencies`

```
//
// N.B. Avoid including ONNX Runtime headers here to keep the dependencies for
// standalone MLAS test executables smaller.
```

[↑ Back to docs](mlas_h_docs.md)

### `depthwise`

```
/**
 * @brief Returns the stride M of depthwise conv kernel
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `describe`

```
 * is produced, the method Process() is called to process this tile.
 * Parameters of this method describe the location and shape of the
 * tile.
```

[↑ Back to docs](mlas_h_docs.md)

### `descriptor`

```
 *
 * @param [IN]  Shape        A single shape descriptor for all the multiplications
 * @param [IN]  DataParams   Array of data descriptors for the m...
```

[↑ Back to docs](mlas_h_docs.md)

### `descriptors`

```
 * @param [IN]  Shape        A single shape descriptor for all the multiplications
 * @param [IN]  DataParams   Array of data descriptors for the matr...
```

[↑ Back to docs](mlas_h_docs.md)

### `develop`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)

### `developer`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)

### `devices`

```
 *
 ** NOTE: AIsSigned == true is not supported on non-ARM devices for now.
 **       AIsSigned == true is supported on ARM devices when BIsSigned is ...
```

[↑ Back to docs](mlas_h_docs.md)

### `dimension`

```
    const float* A = nullptr; /**< Supplies the address of matrix A */
    size_t lda = 0;           /**< Supplies the first dimension of matrix A. */...
```

[↑ Back to docs](mlas_h_docs.md)

### `disable`

```
#if !defined(__APPLE__)
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation f...
```

[↑ Back to docs](mlas_h_docs.md)

### `divide`

```
// own job partition. Since filters (right hand side B matrix) is usually
// small in size, activations are divided horizontally. We need to provide
/...
```

[↑ Back to docs](mlas_h_docs.md)

### `divided`

```
// own job partition. Since filters (right hand side B matrix) is usually
// small in size, activations are divided horizontally. We need to provide
/...
```

[↑ Back to docs](mlas_h_docs.md)

### `documentation`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)

### `does`

```
#endif // ARM64
#endif // Visual Studio 16 or earlier does not support fp16 intrinsic

```

[↑ Back to docs](mlas_h_docs.md)

### `double`

```
/**
 * @brief Supply matrices data information to double precision gemm functions
 */
```

[↑ Back to docs](mlas_h_docs.md)


## E

### `Either`

```
 * @brief Half precision Batched GEMM:  C = A * B + Bias
 *        Either A or B can be fp32 or fp16
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `ElementCount`

```
MLASCALL
MlasQLinearSafePaddingElementCount(
    size_t ElementSize,
```

[↑ Back to docs](mlas_h_docs.md)

### `ElementSize`

```
MlasQLinearSafePaddingElementCount(
    size_t ElementSize,
    size_t ElementCount
```

[↑ Back to docs](mlas_h_docs.md)

### `Example`

```
 *
 * Example implementation of this interface includes activations,
 * conversion from half precision to single precision, etc.
```

[↑ Back to docs](mlas_h_docs.md)

### `ExpandThenGemmSegmented`

```
    MlasConvAlgorithmExpandThenGemm,
    MlasConvAlgorithmExpandThenGemmSegmented,
#if defined(MLAS_TARGET_WASM_SCALAR)
```

[↑ Back to docs](mlas_h_docs.md)

### `each`

```
                            mode not supported
 * @param [IN] DataParams   Array of data descriptors, one for each multiplication
 *                  ...
```

[↑ Back to docs](mlas_h_docs.md)

### `earlier`

```
#endif // ARM64
#endif // Visual Studio 16 or earlier does not support fp16 intrinsic

```

[↑ Back to docs](mlas_h_docs.md)

### `either`

```
 * @brief Bfloat16 precision Batched GEMM:  C = A * B + Bias
 *        Either B can be either fp32 or bf16
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `element`

```
        size_t,         // Supplies the start col index of matrix
        size_t,         // Supplies the element count per row to process
        siz...
```

[↑ Back to docs](mlas_h_docs.md)

### `else`

```
#define MLASCALL __stdcall
#else
#define MLASCALL
```

[↑ Back to docs](mlas_h_docs.md)

### `endif`

```
#define MLASCALL
#endif

```

[↑ Back to docs](mlas_h_docs.md)

### `enum`

```
#define CBLAS_ENUM_DEFINED_H
typedef enum { CblasNoTrans=111, CblasTrans=112, CblasConjTrans=113 } CBLAS_TRANSPOSE;
typedef enum { CblasUpper=121, Cbl...
```

[↑ Back to docs](mlas_h_docs.md)

### `etc`

```
 * Example implementation of this interface includes activations,
 * conversion from half precision to single precision, etc.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `except`

```
 * @brief Data parameters for half precision GEMM routine
 *        All except C are [in] parameters
*/
```

[↑ Back to docs](mlas_h_docs.md)

### `executables`

```
// N.B. Avoid including ONNX Runtime headers here to keep the dependencies for
// standalone MLAS test executables smaller.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `extern`

```

extern "C"
void
```

[↑ Back to docs](mlas_h_docs.md)


## F

### `FP16`

```
// Any type with size=2 should work
using MLAS_FP16 = onnxruntime::MLFloat16;

```

[↑ Back to docs](mlas_h_docs.md)

### `FP16_SIZE`

```

constexpr size_t FP16_SIZE = sizeof(uint16_t);

```

[↑ Back to docs](mlas_h_docs.md)

### `Filter`

```
    size_t StrideShape[3];
    size_t FilterCount;
    size_t OutputShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `FilterCount`

```
    size_t StrideShape[3];
    size_t FilterCount;
    size_t OutputShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `FilterIsSigned`

```
    int32_t FilterZeroPoint,
    bool FilterIsSigned,
    int32_t* Output,
```

[↑ Back to docs](mlas_h_docs.md)

### `FilterShape`

```
MlasReorderFilterOIHWBiBo(
    const int64_t* FilterShape,
    const float* S,
```

[↑ Back to docs](mlas_h_docs.md)

### `FilterZeroPoint`

```
    const void* Filter,
    int32_t FilterZeroPoint,
    bool FilterIsSigned,
```

[↑ Back to docs](mlas_h_docs.md)

### `For`

```
//
// Forward declare the thread pool implementation class and half precision floating point.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `Forward`

```
//
// Forward declare the thread pool implementation class and half precision floating point.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `FullRowCount`

```
    size_t RowCount,
    size_t FullRowCount
    );
```

[↑ Back to docs](mlas_h_docs.md)

### `facilitate`

```
// small in size, activations are divided horizontally. We need to provide
// kernel stride units to facilitate the divide.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `false`

```
    float beta = 0.0f;        /**< Supplies the scalar beta multiplier (see SGEMM definition) */
    bool BIsPacked = false;   /**< Whether B is pre-p...
```

[↑ Back to docs](mlas_h_docs.md)

### `files`

```
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation flag.
// When building an...
```

[↑ Back to docs](mlas_h_docs.md)

### `filter`

```
// Convolution operators (or maybe others in the future) need to do their
// own job partition. Since filters (right hand side B matrix) is usually
//...
```

[↑ Back to docs](mlas_h_docs.md)

### `filters`

```
// Convolution operators (or maybe others in the future) need to do their
// own job partition. Since filters (right hand side B matrix) is usually
//...
```

[↑ Back to docs](mlas_h_docs.md)

### `first`

```
    const float* A = nullptr; /**< Supplies the address of matrix A */
    size_t lda = 0;           /**< Supplies the first dimension of matrix A. */...
```

[↑ Back to docs](mlas_h_docs.md)

### `flag`

```
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation flag.
// When building an...
```

[↑ Back to docs](mlas_h_docs.md)

### `float`

```
//
// Forward declare the thread pool implementation class and half precision floating point.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `float2half`

```
 * @param[in] K   Number of rows
 * @param[in] float2half  Whether the input is float that
 *                        needs to be converted to half pre...
```

[↑ Back to docs](mlas_h_docs.md)

### `floating`

```
//
// Forward declare the thread pool implementation class and half precision floating point.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `for`

```
    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.

```

[↑ Back to docs](mlas_h_docs.md)

### `fp16`

```
#if !defined(__APPLE__)
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation f...
```

[↑ Back to docs](mlas_h_docs.md)

### `fp32`

```
    const MLAS_HALF_GEMM_POSTPROCESSOR* OutputProcessor = nullptr;
    bool AIsfp32 = false;             /**< matrix A is fp32, needs to be casted int...
```

[↑ Back to docs](mlas_h_docs.md)

### `from`

```
 * Example implementation of this interface includes activations,
 * conversion from half precision to single precision, etc.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `functions`

```
/**
 * @brief Supply matrices data information to single precision gemm functions
 */
```

[↑ Back to docs](mlas_h_docs.md)

### `future`

```
//
// Convolution operators (or maybe others in the future) need to do their
// own job partition. Since filters (right hand side B matrix) is usually
```

[↑ Back to docs](mlas_h_docs.md)


## G

### `GEMM`

```
#if defined(MLAS_TARGET_AMD64) || defined (MLAS_TARGET_POWER)
#define MLAS_SUPPORTS_GEMM_DOUBLE
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `GemmDirect`

```
enum MLAS_CONV_ALGORITHM {
    MlasConvAlgorithmGemmDirect,
    MlasConvAlgorithmExpandThenGemm,
```

[↑ Back to docs](mlas_h_docs.md)

### `GroupCount`

```
    size_t BatchCount;
    size_t GroupCount;
    size_t InputChannels;
```

[↑ Back to docs](mlas_h_docs.md)

### `gemm`

```
/**
 * @brief Supply matrices data information to single precision gemm functions
 */
```

[↑ Back to docs](mlas_h_docs.md)

### `guide`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)


## H

### `Had`

```
#if !defined(__APPLE__)
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation f...
```

[↑ Back to docs](mlas_h_docs.md)

### `Half`

```
//
// Half-precision floating-point routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `HardSigmoid`

```
    MlasClipActivation,
    MlasHardSigmoidActivation,
    MlasActivationKindCount,
```

[↑ Back to docs](mlas_h_docs.md)

### `HasBias`

```
private:
    template<bool HasBias, MLAS_QGEMM_OUTPUT_MODE Mode, MLAS_QUANTIZATION_GRANULARITY QuantGran>
    inline
```

[↑ Back to docs](mlas_h_docs.md)

### `half`

```
//
// Forward declare the thread pool implementation class and half precision floating point.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `hand`

```
/**
 * @brief   Batched QGEMM. Similar to MlasGemmBatch, but right hand side matrix
 *          must be symmetrically quantized and prepacked.
```

[↑ Back to docs](mlas_h_docs.md)

### `hardware`

```
// Had to temporary disable fp16 under APPLE ARM64, as compiling
// the source files require a hardware specific compilation flag.
// When building an...
```

[↑ Back to docs](mlas_h_docs.md)

### `has`

```
/**
 * @brief Return whether the current CPU has over saturation problem
 *        when computing u8s8 matrix multiplication
```

[↑ Back to docs](mlas_h_docs.md)

### `headers`

```
//
// N.B. Avoid including ONNX Runtime headers here to keep the dependencies for
// standalone MLAS test executables smaller.
```

[↑ Back to docs](mlas_h_docs.md)

### `here`

```
//
// N.B. Avoid including ONNX Runtime headers here to keep the dependencies for
// standalone MLAS test executables smaller.
```

[↑ Back to docs](mlas_h_docs.md)

### `horizontally`

```
// own job partition. Since filters (right hand side B matrix) is usually
// small in size, activations are divided horizontally. We need to provide
/...
```

[↑ Back to docs](mlas_h_docs.md)

### `html`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)

### `https`

```
 *        when computing u8s8 matrix multiplication
 * https://www.intel.com/content/www/us/en/develop/documentation/onednn-developer-guide-and-refere...
```

[↑ Back to docs](mlas_h_docs.md)


## I

### `ImageSize`

```
    size_t Channels,
    size_t ImageSize,
    int32_t* AccumulateBuffer
```

[↑ Back to docs](mlas_h_docs.md)

### `Indicates`

```
    size_t K = 0;                  /**< Supplies the column size of matrix A and row size of matrix B */
    bool AIsSigned = false;        /**< Indic...
```

[↑ Back to docs](mlas_h_docs.md)

### `Indirect`

```
    const void* InputDirect;
    const void* const* InputIndirection;
    const void* Filter;
```

[↑ Back to docs](mlas_h_docs.md)

### `Input`

```
    size_t GroupCount;
    size_t InputChannels;
    size_t InputShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `InputA`

```
//
// InputA is of size N,
// Input B is of size 1 if IsScalarB == true, otherwise it is of size N
```

[↑ Back to docs](mlas_h_docs.md)

### `InputB`

```
    int32_t ZeroPointA,
    const DataType* InputB,
    float ScaleB,
```

[↑ Back to docs](mlas_h_docs.md)

### `InputChannels`

```
    size_t GroupCount;
    size_t InputChannels;
    size_t InputShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `InputDirect`

```
struct MLAS_CONV_SYM_PARAMS {
    const void* InputDirect;
    const void* const* InputIndirection;
```

[↑ Back to docs](mlas_h_docs.md)

### `InputHeight`

```
MlasNchwcUpsampleLinear(
    size_t InputHeight,
    size_t InputWidth,
```

[↑ Back to docs](mlas_h_docs.md)

### `InputIndirection`

```
    const void* InputDirect;
    const void* const* InputIndirection;
    const void* Filter;
```

[↑ Back to docs](mlas_h_docs.md)

### `InputIsSigned`

```
    int32_t InputZeroPoint,
    bool InputIsSigned,
    const void* Filter,
```

[↑ Back to docs](mlas_h_docs.md)

### `InputLeadingDimension`

```
 * @param Input                     Input matrix
 * @param InputLeadingDimension     Input matrix leading dimension
 * @param Output                  ...
```

[↑ Back to docs](mlas_h_docs.md)

### `InputShape`

```
    size_t InputChannels;
    size_t InputShape[3];
    size_t KernelShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `InputSize`

```
    size_t OutputShape[3];
    size_t InputSize;
    size_t OutputSize;
```

[↑ Back to docs](mlas_h_docs.md)

### `InputWidth`

```
    size_t InputHeight,
    size_t InputWidth,
    size_t OutputWidth,
```

[↑ Back to docs](mlas_h_docs.md)

### `InputZeroPoint`

```
    const void* const* Input,
    int32_t InputZeroPoint,
    bool InputIsSigned,
```

[↑ Back to docs](mlas_h_docs.md)

### `Interface`

```
/**
 * @brief Interface for half gemm post processors.
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `InterpolationHeight`

```
    size_t OutputWidth,
    float InterpolationHeight,
    const float* InterpolationWidth,
```

[↑ Back to docs](mlas_h_docs.md)

### `InterpolationWidth`

```
    float InterpolationHeight,
    const float* InterpolationWidth,
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `IsAccumulateMode`

```
    bool BIsSigned = false;        /**< Indicates whether type of B is int8_t or uint8_t */
    bool IsAccumulateMode = false; /**< Indicates whether ...
```

[↑ Back to docs](mlas_h_docs.md)

### `IsScalarB`

```
// InputA is of size N,
// Input B is of size 1 if IsScalarB == true, otherwise it is of size N
//
```

[↑ Back to docs](mlas_h_docs.md)

### `ifdef`

```

#ifdef MLAS_TARGET_AMD64_IX86

```

[↑ Back to docs](mlas_h_docs.md)


## K

### `KernelShape`

```
    size_t InputShape[3];
    size_t KernelShape[3];
    size_t DilationShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `KernelSize`

```
    size_t OutputCount,
    size_t KernelSize
    );
```

[↑ Back to docs](mlas_h_docs.md)


## L

### `LeadingDimensionOutput`

```
        float* Output,
        size_t LeadingDimensionOutput,
        const float* Scale,
```

[↑ Back to docs](mlas_h_docs.md)

### `LeadingDimensionOutput_`

```
            Output_(Output),
            LeadingDimensionOutput_(LeadingDimensionOutput),
            Scale_(Scale),
```

[↑ Back to docs](mlas_h_docs.md)

### `LeakyRelu`

```
    MlasReluActivation,
    MlasLeakyReluActivation,
    MlasTanhActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `Learning`

```
    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.

```

[↑ Back to docs](mlas_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_h_docs.md)

### `Linear`

```
//
// Basic Linear Algebra Subprograms (BLAS) types.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `LogSoftmax`

```
    size_t D,
    bool LogSoftmax,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](mlas_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS`

```
#if (_MSC_VER >= 800) || defined(_STDCALL_SUPPORTED)
#define MLASCALL __stdcall
#else
```

[↑ Back to docs](mlas_h_docs.md)

### `MLASCALL`

```
#if (_MSC_VER >= 800) || defined(_STDCALL_SUPPORTED)
#define MLASCALL __stdcall
#else
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_ACTIVATION`

```

enum MLAS_ACTIVATION_KIND {
    MlasIdentityActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_ACTIVATION_KIND`

```

enum MLAS_ACTIVATION_KIND {
    MlasIdentityActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_CONV_ALGORITHM`

```

enum MLAS_CONV_ALGORITHM {
    MlasConvAlgorithmGemmDirect,
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_CONV_PARAMETERS`

```

struct MLAS_CONV_PARAMETERS {
    const MLAS_ACTIVATION* Activation;
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_CONV_SYM_PARAMS`

```

struct MLAS_CONV_SYM_PARAMS {
    const void* InputDirect;
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_DGEMM_DATA_PARAMS`

```
 */
struct MLAS_DGEMM_DATA_PARAMS {
    const double* A = nullptr; /**< Supplies the address of matrix A */
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_F16VEC_INTRINSICS_SUPPORTED`

```

#define MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_FP16`

```
// Any type with size=2 should work
using MLAS_FP16 = onnxruntime::MLFloat16;

```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_GEMM_QUANT_DATA_PARAMS`

```

struct MLAS_GEMM_QUANT_DATA_PARAMS {
    const uint8_t* A = nullptr;
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_GEMM_QUANT_SHAPE_PARAMS`

```
*/
struct MLAS_GEMM_QUANT_SHAPE_PARAMS {
    size_t M = 0;                  /**< Supplies the row size of matrix A */
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_HALF_GEMM_2FLOAT_PROCESSOR`

```
*/
class MLAS_HALF_GEMM_2FLOAT_PROCESSOR : public MLAS_HALF_GEMM_POSTPROCESSOR {
public:
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_HALF_GEMM_ACTIVATION_PROCESSOR`

```
*/
class MLAS_HALF_GEMM_ACTIVATION_PROCESSOR : public MLAS_HALF_GEMM_POSTPROCESSOR
{
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_HALF_GEMM_DATA_PARAMS`

```
*/
struct MLAS_HALF_GEMM_DATA_PARAMS {
    const void* A = nullptr;          /**< address of A */
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_HALF_GEMM_POSTPROCESSOR`

```
*/
class MLAS_HALF_GEMM_POSTPROCESSOR {
public:
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_POOLING_KIND`

```

enum MLAS_POOLING_KIND {
    MlasMaximumPooling,
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_QGEMM_OUTPUT_MODE`

```

enum class MLAS_QGEMM_OUTPUT_MODE {
    ZeroMode,       // overwrite the output buffer
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_QGEMM_OUTPUT_PROCESSOR`

```

class MLAS_QGEMM_OUTPUT_PROCESSOR {
public:
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_QGEMM_REQUANT_OUTPUT_PROCESSOR`

```

class MLAS_QGEMM_REQUANT_OUTPUT_PROCESSOR : public MLAS_QGEMM_OUTPUT_PROCESSOR
{
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR`

```

class MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR : public MLAS_QGEMM_OUTPUT_PROCESSOR {
public:
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_QUANTIZATION_GRANULARITY`

```

enum class MLAS_QUANTIZATION_GRANULARITY {
    PerMatrix,
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_SBGEMM_ACTIVATION_PROCESSOR`

```
 */
class MLAS_SBGEMM_ACTIVATION_PROCESSOR : public MLAS_SBGEMM_POSTPROCESSOR
{
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_SBGEMM_DATA_PARAMS`

```
 */
struct MLAS_SBGEMM_DATA_PARAMS {
    const void* A = nullptr;     /**< address of A */
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_SBGEMM_POSTPROCESSOR`

```
 */
class MLAS_SBGEMM_POSTPROCESSOR
{
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_SGEMM_DATA_PARAMS`

```
 */
struct MLAS_SGEMM_DATA_PARAMS {
    const float* A = nullptr; /**< Supplies the address of matrix A */
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_SUPPORTS_GEMM_DOUBLE`

```
#if defined(MLAS_TARGET_AMD64) || defined (MLAS_TARGET_POWER)
#define MLAS_SUPPORTS_GEMM_DOUBLE
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_SYMM_QGEMM_BUF_OVERRUN`

```
#if defined(MLAS_TARGET_ARM64)
constexpr size_t MLAS_SYMM_QGEMM_BUF_OVERRUN = 30;
#else
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_SYMM_QGEMM_DATA_PARAMS`

```
*/
struct MLAS_SYMM_QGEMM_DATA_PARAMS {
    const void* A = nullptr;
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_AMD64`

```
#if (defined(_M_AMD64) && !defined(_M_ARM64EC)) || defined(__x86_64__)
#define MLAS_TARGET_AMD64
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_IX86)
#define MLAS_TARGET_AMD64_IX86
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_ARM`

```
#if defined(_M_ARM64) || defined(__aarch64__)
#define MLAS_TARGET_ARM64
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_ARM64`

```
#if defined(_M_ARM64) || defined(__aarch64__)
#define MLAS_TARGET_ARM64
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_ARM64EC`

```
#if defined(_M_ARM64EC)
#define MLAS_TARGET_ARM64EC
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_ARM_ANY`

```
#if defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC) || defined(MLAS_TARGET_ARM)
#define MLAS_TARGET_ARM_ANY
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_IX86`

```
#if defined(_M_IX86) || defined(__i386__)
#define MLAS_TARGET_IX86
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_LARCH64`

```
#if defined(__loongarch64)
#define MLAS_TARGET_LARCH64
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_POWER`

```
#if defined(__VSX__)
#define MLAS_TARGET_POWER
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_WASM`

```
#if defined(__wasm__)
#define MLAS_TARGET_WASM
#if defined(__wasm_simd128__)
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_WASM_SCALAR`

```
#else
#define MLAS_TARGET_WASM_SCALAR
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_TARGET_WASM_SIMD`

```
#if defined(__wasm_simd128__)
#define MLAS_TARGET_WASM_SIMD
#else
```

[↑ Back to docs](mlas_h_docs.md)

### `MLAS_THREADPOOL`

```

using MLAS_THREADPOOL = onnxruntime::concurrency::ThreadPool;

```

[↑ Back to docs](mlas_h_docs.md)

### `MLFloat16`

```
    };
    struct MLFloat16;
};  // namespace onnxruntime
```

[↑ Back to docs](mlas_h_docs.md)

### `Machine`

```
    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.

```

[↑ Back to docs](mlas_h_docs.md)

### `Matrix`

```
//
// Matrix/matrix multiply routines.
// C := alpha * op(A) * op(B) + beta * C
```

[↑ Back to docs](mlas_h_docs.md)

### `Max`

```
enum MLAS_POOLING_KIND {
    MlasMaximumPooling,
    MlasAveragePoolingExcludePad,
```

[↑ Back to docs](mlas_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](mlas_h_docs.md)

### `Min`

```
MLASCALL
MlasFindMinMaxElement(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `Miscellaneous`

```
//
// Miscellaneous compute routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasActivation`

```
    MlasHardSigmoidActivation,
    MlasActivationKindCount,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasActivationKindCount`

```
    MlasHardSigmoidActivation,
    MlasActivationKindCount,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasAveragePoolingExcludePad`

```
    MlasMaximumPooling,
    MlasAveragePoolingExcludePad,
    MlasAveragePoolingIncludePad,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasAveragePoolingIncludePad`

```
    MlasAveragePoolingExcludePad,
    MlasAveragePoolingIncludePad,
    MlasPoolingKindCount,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasBf16AccelerationSupported`

```
bool MLASCALL
MlasBf16AccelerationSupported();

```

[↑ Back to docs](mlas_h_docs.md)

### `MlasClipActivation`

```
    MlasLogisticActivation,
    MlasClipActivation,
    MlasHardSigmoidActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasComputeErf`

```
MLASCALL
MlasComputeErf(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasComputeExp`

```
MLASCALL
MlasComputeExp(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasComputeLogistic`

```
MLASCALL
MlasComputeLogistic(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasComputeSoftmax`

```
MLASCALL
MlasComputeSoftmax(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasComputeTanh`

```
MLASCALL
MlasComputeTanh(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConv`

```
enum MLAS_CONV_ALGORITHM {
    MlasConvAlgorithmGemmDirect,
    MlasConvAlgorithmExpandThenGemm,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvAlgorithmDepthwise`

```
#if defined(MLAS_TARGET_WASM_SCALAR)
    MlasConvAlgorithmDepthwise,
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvAlgorithmExpandThenGemm`

```
    MlasConvAlgorithmGemmDirect,
    MlasConvAlgorithmExpandThenGemm,
    MlasConvAlgorithmExpandThenGemmSegmented,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvAlgorithmExpandThenGemmSegmented`

```
    MlasConvAlgorithmExpandThenGemm,
    MlasConvAlgorithmExpandThenGemmSegmented,
#if defined(MLAS_TARGET_WASM_SCALAR)
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvAlgorithmGemmDirect`

```
enum MLAS_CONV_ALGORITHM {
    MlasConvAlgorithmGemmDirect,
    MlasConvAlgorithmExpandThenGemm,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvDepthwise`

```
MLASCALL
MlasConvDepthwise(
    const void* const* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvDepthwiseGetKernelOutputCnt`

```
int32_t
MlasConvDepthwiseGetKernelOutputCnt()
{
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvPrepare`

```
void MLASCALL
MlasConvPrepare(MLAS_CONV_PARAMETERS* Parameters,
                size_t Dimensions,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvSym`

```
size_t
MlasConvSymPackWSize(
    size_t GroupCount,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvSymDepthwise`

```
int32_t
MlasConvSymDepthwiseGetKernelOutputCnt(
    bool InputIsSigned
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvSymDepthwiseGetKernelOutputCnt`

```
int32_t
MlasConvSymDepthwiseGetKernelOutputCnt(
    bool InputIsSigned
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvSymFixupInputZeroPoint`

```
int32_t
MlasConvSymFixupInputZeroPoint(
    int32_t zero_point_value,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvSymGetKernelOutputCount`

```
int32_t
MlasConvSymGetKernelOutputCount(
    bool InputIsSigned
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvSymPackW`

```
size_t
MlasConvSymPackWSize(
    size_t GroupCount,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvSymPackWSize`

```
size_t
MlasConvSymPackWSize(
    size_t GroupCount,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasConvertHalfToFloatBuffer`

```
MLASCALL
MlasConvertHalfToFloatBuffer(
    const unsigned short* Source,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasFindMinMaxElement`

```
MLASCALL
MlasFindMinMaxElement(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasFp16AccelerationSupported`

```
bool MLASCALL
MlasFp16AccelerationSupported();

```

[↑ Back to docs](mlas_h_docs.md)

### `MlasFp16Activation`

```
void
MlasFp16Activation(
    const MLAS_ACTIVATION* Activation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasGemm`

```
MLASCALL
MlasGemmBatch(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasGemmBatch`

```
MLASCALL
MlasGemmBatch(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasGemmPackB`

```
MLASCALL
MlasGemmPackBSize(
    size_t N,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasGemmPackBSize`

```
MLASCALL
MlasGemmPackBSize(
    size_t N,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasGetPreferredBufferAlignment`

```
MLASCALL
MlasGetPreferredBufferAlignment(
    void
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasHalfGemmBatch`

```
MLASCALL
MlasHalfGemmBatch(
    const size_t M,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasHalfGemmConvertPackB`

```
MLASCALL
MlasHalfGemmConvertPackB(
    size_t N,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasHalfGemmPackB`

```
MLASCALL
MlasHalfGemmPackBSize(
    size_t N,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasHalfGemmPackBSize`

```
MLASCALL
MlasHalfGemmPackBSize(
    size_t N,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasHardSigmoidActivation`

```
    MlasClipActivation,
    MlasHardSigmoidActivation,
    MlasActivationKindCount,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasIdentityActivation`

```
enum MLAS_ACTIVATION_KIND {
    MlasIdentityActivation,
    MlasReluActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasLeakyReluActivation`

```
    MlasReluActivation,
    MlasLeakyReluActivation,
    MlasTanhActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasLogisticActivation`

```
    MlasTanhActivation,
    MlasLogisticActivation,
    MlasClipActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasMaximumPool`

```
enum MLAS_POOLING_KIND {
    MlasMaximumPooling,
    MlasAveragePoolingExcludePad,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasMaximumPooling`

```
enum MLAS_POOLING_KIND {
    MlasMaximumPooling,
    MlasAveragePoolingExcludePad,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasNchwcConv`

```
MLASCALL
MlasNchwcConv(
    const int64_t* InputShape,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasNchwcGetBlockSize`

```
MLASCALL
MlasNchwcGetBlockSize(
    void
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasNchwcPool`

```
MLASCALL
MlasNchwcPool(
    MLAS_POOLING_KIND PoolingKind,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasNchwcUpsampleLinear`

```
MLASCALL
MlasNchwcUpsampleLinear(
    size_t InputHeight,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasNchwcUpsampleNearest`

```
MLASCALL
MlasNchwcUpsampleNearest(
    const int64_t* InputShape,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasNhwcAvgPool`

```
MLASCALL
MlasNhwcAvgPool(
    const MLAS_FP16* const* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasNhwcMaxPool`

```
MLASCALL
MlasNhwcMaxPool(
    const MLAS_FP16* const* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasPlatformU8S8Overflow`

```
MLASCALL
MlasPlatformU8S8Overflow(
    void
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasPool`

```
    MlasAveragePoolingIncludePad,
    MlasPoolingKindCount,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasPoolingKindCount`

```
    MlasAveragePoolingIncludePad,
    MlasPoolingKindCount,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQLinearAdd`

```
MLASCALL
MlasQLinearAdd(
    const DataType* InputA,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQLinearGlobalAveragePoolNchw`

```
MLASCALL
MlasQLinearGlobalAveragePoolNchw(
    const T8Bits* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQLinearGlobalAveragePoolNhwc`

```
MLASCALL
MlasQLinearGlobalAveragePoolNhwc(
    const T8Bits* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQLinearMul`

```
MLASCALL
MlasQLinearMul(
    const DataType* InputA,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQLinearSafePaddingElementCount`

```
MLASCALL
MlasQLinearSafePaddingElementCount(
    size_t ElementSize,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQgemmGetKernelOutputCnt`

```
int32_t
MlasQgemmGetKernelOutputCnt(
    bool AIsSigned,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQuantizeLinear`

```
MLASCALL
MlasQuantizeLinear(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQuantizeLinearS4`

```
MLASCALL
MlasQuantizeLinearS4(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasQuantizeLinearU4`

```
MLASCALL
MlasQuantizeLinearU4(
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasReluActivation`

```
    MlasIdentityActivation,
    MlasReluActivation,
    MlasLeakyReluActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasReorderFilterOIHWBiBo`

```
MLASCALL
MlasReorderFilterOIHWBiBo(
    const int64_t* FilterShape,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasReorderFilterOIHWBo`

```
MLASCALL
MlasReorderFilterOIHWBo(
    const int64_t* FilterShape,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasReorderInputNchw`

```
MLASCALL
MlasReorderInputNchw(
    const float* S,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasReorderInputNhwc`

```
MLASCALL
MlasReorderInputNhwc(
    const float* S,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasReorderOutputNchw`

```
MLASCALL
MlasReorderOutputNchw(
    const int64_t* OutputShape,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasReorderOutputNhwc`

```
MLASCALL
MlasReorderOutputNhwc(
    const int64_t* OutputShape,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasRequantizeOutput`

```
MLASCALL
MlasRequantizeOutput(
    const int32_t* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasSBGemmBatch`

```
void MLASCALL
MlasSBGemmBatch(const size_t M, const size_t N, const size_t K, const size_t BatchN, const MLAS_SBGEMM_DATA_PARAMS* DataParams, MLAS_THR...
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasSBGemmConvertPackB`

```
void MLASCALL
MlasSBGemmConvertPackB(size_t N, size_t K, const float* B, size_t ldb, void* PackedB);
#endif
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasSBGemmPackBSize`

```
size_t MLASCALL
MlasSBGemmPackBSize(size_t N, size_t K);

```

[↑ Back to docs](mlas_h_docs.md)

### `MlasSymmQgemmBatch`

```
MLASCALL
MlasSymmQgemmBatch(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS& Shape,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasSymmQgemmGetKernelOutputCnt`

```
int32_t
MlasSymmQgemmGetKernelOutputCnt();

```

[↑ Back to docs](mlas_h_docs.md)

### `MlasSymmQgemmPackB`

```
MLASCALL
MlasSymmQgemmPackBSize(
    size_t N,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasSymmQgemmPackBSize`

```
MLASCALL
MlasSymmQgemmPackBSize(
    size_t N,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasTanhActivation`

```
    MlasLeakyReluActivation,
    MlasTanhActivation,
    MlasLogisticActivation,
```

[↑ Back to docs](mlas_h_docs.md)

### `MlasTranspose`

```
MLASCALL
MlasTranspose(
    const uint8_t* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `Mode`

```
enum class MLAS_QGEMM_OUTPUT_MODE {
    ZeroMode,       // overwrite the output buffer
    AccumulateMode, // accumulate to the output buffer
```

[↑ Back to docs](mlas_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](mlas_h_docs.md)

### `Most`

```
 *
 * Most optimized path is Symmetric conv. See
 * MlasConvSymDepthwiseGetKernelOutputCnt(bool)
```

[↑ Back to docs](mlas_h_docs.md)


## N

### `NCHWc`

```
//
// Single precision NCHWc routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `NHWC`

```
 * @brief Indirect Depthwise convolution for fp16
 * @param Input         Supplies the indirect buffer for NHWC input
 * @param Filter        Supplies...
```

[↑ Back to docs](mlas_h_docs.md)

### `NOTE`

```
 *
 ** NOTE: AIsSigned == true is not supported on non-ARM devices for now.
 **       AIsSigned == true is supported on ARM devices when BIsSigned is ...
```

[↑ Back to docs](mlas_h_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](mlas_h_docs.md)

### `Note`

```
 * @brief Batched GEMM, for multiplying multiple pairs of matrices.
 * Note:  We only support uniform batching, so shapes and types of the
 *        i...
```

[↑ Back to docs](mlas_h_docs.md)

### `Number`

```
 *                          B must be prepacked
 * @param [IN] BatchN       Number of multiplications
 * @param [IN] ThreadPool
```

[↑ Back to docs](mlas_h_docs.md)


## O

### `ONNX`

```
//
// N.B. Avoid including ONNX Runtime headers here to keep the dependencies for
// standalone MLAS test executables smaller.
```

[↑ Back to docs](mlas_h_docs.md)

### `Optional`

```
 * @param OutputLeadingDimension    Output matrix leading dimension
 * @param Bias                      Optional bias vector, to be added
            ...
```

[↑ Back to docs](mlas_h_docs.md)

### `Output`

```
    MLAS_QGEMM_SCALE_BIAS_OUTPUT_PROCESSOR(
        float* Output,
        size_t LeadingDimensionOutput,
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputC`

```
    size_t Channels,
    size_t OutputCount,
    size_t KernelSize
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputChannels`

```
    size_t InputChannels,
    size_t OutputChannels,
    size_t KernelSize,
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputCount`

```
    size_t Channels,
    size_t OutputCount,
    size_t KernelSize
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputIsSigned`

```
        int32_t ZeroPoint,
        bool OutputIsSigned)
        : Output_(Output),
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputIsSigned_`

```
          ZeroPoint_(ZeroPoint),
          OutputIsSigned_(OutputIsSigned)
    {
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputLeadingDimension`

```
 * @param Output                    Output matrix
 * @param OutputLeadingDimension    Output matrix leading dimension
 * @param Bias                  ...
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputLeadingDimension_`

```
        : Output_(Output),
          OutputLeadingDimension_(OutputLeadingDimension),
          Bias_(Bias),
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputMode_`

```
            Bias_(Bias),
            OutputMode_(Mode),
            QuantGran_(QuantGran)
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputProcessor`

```
    size_t ldc = 0;
    const MLAS_QGEMM_OUTPUT_PROCESSOR* OutputProcessor = nullptr;
};
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputShape`

```
    size_t FilterCount;
    size_t OutputShape[3];
    size_t InputSize;
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputSize`

```
    size_t InputSize;
    size_t OutputSize;
    size_t K;
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputType`

```

template<typename OutputType>
void
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputWidth`

```
    size_t InputWidth,
    size_t OutputWidth,
    float InterpolationHeight,
```

[↑ Back to docs](mlas_h_docs.md)

### `OutputZeroPoint`

```
    bool PerChannelScale;
    int32_t OutputZeroPoint;
    bool InputIsSigned;
```

[↑ Back to docs](mlas_h_docs.md)

### `Output_`

```
        MLAS_QUANTIZATION_GRANULARITY QuantGran = MLAS_QUANTIZATION_GRANULARITY::PerMatrix) :
            Output_(Output),
            LeadingDimensio...
```

[↑ Back to docs](mlas_h_docs.md)


## P

### `PackedB`

```
 * @param lda         - Supplies the first dimension of matrix A.
 * @param PackedB     - Supplies the address of packed matrix B.
 * @param beta     ...
```

[↑ Back to docs](mlas_h_docs.md)

### `PackedW`

```
    const int8_t* W,
    int8_t* PackedW,
    size_t PackedWSize,
```

[↑ Back to docs](mlas_h_docs.md)

### `PackedWSize`

```
    int8_t* PackedW,
    size_t PackedWSize,
    bool InputIsSigned
```

[↑ Back to docs](mlas_h_docs.md)

### `Padding`

```
    size_t DilationShape[3];
    size_t Padding[6];
    size_t StrideShape[3];
```

[↑ Back to docs](mlas_h_docs.md)

### `Parameters`

```
        float Values[2];
    } Parameters;
};
```

[↑ Back to docs](mlas_h_docs.md)

### `Params`

```
{
    MLAS_SGEMM_DATA_PARAMS DataParams;
    DataParams.A = A;
```

[↑ Back to docs](mlas_h_docs.md)

### `PerChannelScale`

```
    const float* Scale;
    bool PerChannelScale;
    int32_t OutputZeroPoint;
```

[↑ Back to docs](mlas_h_docs.md)

### `PerColumn`

```
    PerMatrix,
    PerColumn,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `PerColumnScale`

```
 * @param Scale                     Quantization scale
 * @param PerColumnScale            true if scale is per-column
 * @param ZeroPoint            ...
```

[↑ Back to docs](mlas_h_docs.md)

### `PerColumnScale_`

```
          Scale_(Scale),
          PerColumnScale_(PerColumnScale),
          ZeroPoint_(ZeroPoint),
```

[↑ Back to docs](mlas_h_docs.md)

### `PerColumnZeroPoints`

```
    bool BIsPacked = false;
    bool PerColumnZeroPoints = false;
    int32_t* C = nullptr;
```

[↑ Back to docs](mlas_h_docs.md)

### `PerMatrix`

```
enum class MLAS_QUANTIZATION_GRANULARITY {
    PerMatrix,
    PerColumn,
```

[↑ Back to docs](mlas_h_docs.md)

### `Platform`

```
//
// Platform routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `Pooling`

```
//
// Pooling routines.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `PoolingKind`

```
    MlasAveragePoolingIncludePad,
    MlasPoolingKindCount,
};
```

[↑ Back to docs](mlas_h_docs.md)

### `PostProc`

```
    size_t KernelSize,
    MLAS_HALF_GEMM_POSTPROCESSOR* PostProc
    );
```

[↑ Back to docs](mlas_h_docs.md)

### `Process`

```
    void
    Process(
        const int32_t*, // Supplies the address of matrix to process
```

[↑ Back to docs](mlas_h_docs.md)

### `ProcessImpl`

```
    void
    ProcessImpl(
        const int32_t* C,
```

[↑ Back to docs](mlas_h_docs.md)


## Q

### `QGEMM`

```

enum class MLAS_QGEMM_OUTPUT_MODE {
    ZeroMode,       // overwrite the output buffer
```

[↑ Back to docs](mlas_h_docs.md)

### `QuantGran`

```
        MLAS_QGEMM_OUTPUT_MODE Mode = MLAS_QGEMM_OUTPUT_MODE::ZeroMode,
        MLAS_QUANTIZATION_GRANULARITY QuantGran = MLAS_QUANTIZATION_GRANULARIT...
```

[↑ Back to docs](mlas_h_docs.md)

### `QuantGran_`

```
            OutputMode_(Mode),
            QuantGran_(QuantGran)
    {
```

[↑ Back to docs](mlas_h_docs.md)

### `Quantization`

```
                                    to the input before quantization
 * @param Scale                     Quantization scale
 * @param PerColumnScale  ...
```

[↑ Back to docs](mlas_h_docs.md)


## R

### `Requantize`

```
/**
 * @brief Requantize a block of the intermediate buffer to the output buffer,
 *        optionally adding the supplied bias
```

[↑ Back to docs](mlas_h_docs.md)

### `Return`

```
/**
 * @brief Return whether the current CPU has over saturation problem
 *        when computing u8s8 matrix multiplication
```

[↑ Back to docs](mlas_h_docs.md)

### `Returns`

```
/**
 * @brief Returns the stride M of depthwise conv kernel
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `RowCount`

```
    size_t InputChannels,
    size_t RowCount,
    size_t FullRowCount
```

[↑ Back to docs](mlas_h_docs.md)

### `RowStride`

```
        float* Output,    /**< address of the output matrix, row major */
        size_t RowStride  /**< row stride of the output matrix */
    ) : Ac...
```

[↑ Back to docs](mlas_h_docs.md)

### `RowStride_`

```
        Output_(Output),
        RowStride_(RowStride)
    {}
```

[↑ Back to docs](mlas_h_docs.md)

### `Runtime`

```
//
// N.B. Avoid including ONNX Runtime headers here to keep the dependencies for
// standalone MLAS test executables smaller.
```

[↑ Back to docs](mlas_h_docs.md)


## S

### `SBGEMM`

```
 *
 * SBGEMM is computed tile by tile. When a tile of result matrix
 * is produced, the method Process() is called to process this tile.
```

[↑ Back to docs](mlas_h_docs.md)

### `SGEMM`

```
 */
struct MLAS_SGEMM_DATA_PARAMS {
    const float* A = nullptr; /**< Supplies the address of matrix A */
```

[↑ Back to docs](mlas_h_docs.md)

### `Scale`

```
        size_t LeadingDimensionOutput,
        const float* Scale,
        const float* Bias,
```

[↑ Back to docs](mlas_h_docs.md)

### `ScaleA`

```
    const DataType* InputA,
    float ScaleA,
    int32_t ZeroPointA,
```

[↑ Back to docs](mlas_h_docs.md)

### `ScaleB`

```
    const DataType* InputB,
    float ScaleB,
    int32_t ZeroPointB,
```

[↑ Back to docs](mlas_h_docs.md)

### `ScaleC`

```
    int32_t ZeroPointB,
    float ScaleC,
    int32_t ZeroPointC,
```

[↑ Back to docs](mlas_h_docs.md)

### `ScaleInput`

```
    const T8Bits* Input,
    float ScaleInput,
    int32_t ZeroPointInput,
```

[↑ Back to docs](mlas_h_docs.md)

### `ScaleOutput`

```
    T8Bits* Output,
    float ScaleOutput,
    int32_t ZeroPointOutput,
```

[↑ Back to docs](mlas_h_docs.md)

### `Scale_`

```
            LeadingDimensionOutput_(LeadingDimensionOutput),
            Scale_(Scale),
            Bias_(Bias),
```

[↑ Back to docs](mlas_h_docs.md)

### `Scales`

```
    const int64_t* InputShape,
    const int64_t* Scales,
    const float* Input,
```

[↑ Back to docs](mlas_h_docs.md)

### `See`

```
 *
 * Most optimized path is Symmetric conv. See
 * MlasConvSymDepthwiseGetKernelOutputCnt(bool)
```

[↑ Back to docs](mlas_h_docs.md)

### `Shape`

```
 *
 * @param [IN]  Shape        A single shape descriptor for all the multiplications
 * @param [IN]  DataParams   Array of data descriptors for the m...
```

[↑ Back to docs](mlas_h_docs.md)

### `Similar`

```
/**
 * @brief   Batched QGEMM. Similar to MlasGemmBatch, but right hand side matrix
 *          must be symmetrically quantized and prepacked.
```

[↑ Back to docs](mlas_h_docs.md)

### `Since`

```
// Convolution operators (or maybe others in the future) need to do their
// own job partition. Since filters (right hand side B matrix) is usually
//...
```

[↑ Back to docs](mlas_h_docs.md)

### `Single`

```
/**
 * @brief  Single precision matrix/matrix multiply operation (SGEMM)
 *
```

[↑ Back to docs](mlas_h_docs.md)

### `Size`

```
 * @param Data       A array of matrices data parameters
 * @param BatchSize  Supplies number of multiplications in this batch
 * @param ThreadPool Su...
```

[↑ Back to docs](mlas_h_docs.md)

### `Source`

```
MlasConvertHalfToFloatBuffer(
    const unsigned short* Source,
    float* Destination,
```

[↑ Back to docs](mlas_h_docs.md)

### `StartM`

```
        const int32_t* C,
        size_t StartM,
        size_t StartN,
```

[↑ Back to docs](mlas_h_docs.md)

### `StartN`

```
        size_t StartM,
        size_t StartN,
        size_t CountM,
```

[↑ Back to docs](mlas_h_docs.md)

### `Stride`

```
    size_t Padding[6];
    size_t StrideShape[3];
    size_t FilterCount;
```

[↑ Back to docs](mlas_h_docs.md)

### `StrideShape`

```
    size_t Padding[6];
    size_t StrideShape[3];
    size_t FilterCount;
```

[↑ Back to docs](mlas_h_docs.md)

### `Studio`

```
#endif // ARM64
#endif // Visual Studio 16 or earlier does not support fp16 intrinsic

```

[↑ Back to docs](mlas_h_docs.md)

### `Subprograms`

```
//
// Basic Linear Algebra Subprograms (BLAS) types.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `SumBuf`

```
        const MLAS_ACTIVATION& Activation,
        const MLAS_FP16* SumBuf = nullptr)
       : Activation_(Activation), SumBuf_(SumBuf)
```

[↑ Back to docs](mlas_h_docs.md)

### `SumBuf_`

```
        const MLAS_FP16* SumBuf = nullptr)
       : Activation_(Activation), SumBuf_(SumBuf)
    {}
```

[↑ Back to docs](mlas_h_docs.md)

### `Supplied`

```
 * @brief Half precision activation functions, with optional sum tensor.
 * Supplied sum tensor must be the same layout as the GEMM output tensor.
 * ...
```

[↑ Back to docs](mlas_h_docs.md)

### `Supplies`

```
struct MLAS_SGEMM_DATA_PARAMS {
    const float* A = nullptr; /**< Supplies the address of matrix A */
    size_t lda = 0;           /**< Supplies the...
```

[↑ Back to docs](mlas_h_docs.md)

### `Supply`

```
/**
 * @brief Supply matrices data information to single precision gemm functions
 */
```

[↑ Back to docs](mlas_h_docs.md)

### `Symmetric`

```
//
// Symmetric QGEMM has limited buffer overrun.
// Currently only supported in ARM64
```

[↑ Back to docs](mlas_h_docs.md)


## T

### `T8Bits`

```

template<typename T8Bits>
void
```

[↑ Back to docs](mlas_h_docs.md)

### `TODO`

```
    size_t ldc = 0;
    // TODO!! add re-quantization parameters
};
```

[↑ Back to docs](mlas_h_docs.md)

### `These`

```
 *
 * These kernels are implemented in qdwconv.cpp using
 * intrincic, all of them with stride val 1. We use
```

[↑ Back to docs](mlas_h_docs.md)

### `This`

```

    This module contains the public data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlas_h_docs.md)

### `ThreadCount`

```
    MLAS_CONV_ALGORITHM Algorithm;
    ptrdiff_t ThreadCount;
    union {
```

[↑ Back to docs](mlas_h_docs.md)

### `ThreadPool`

```
    namespace concurrency {
        class ThreadPool;
    };
```

[↑ Back to docs](mlas_h_docs.md)

### `ThreadStrideN`

```
        struct {
            size_t ThreadStrideN;
        } ExpandThenGemmSegmented;
```

[↑ Back to docs](mlas_h_docs.md)

### `TransA`

```
 *
 * @param TransA     Supplies the transpose operation for matrix A.
 * @param TransB     Supplies the transpose operation for matrix B.
```

[↑ Back to docs](mlas_h_docs.md)

### `TransB`

```
 * @param TransA     Supplies the transpose operation for matrix A.
 * @param TransB     Supplies the transpose operation for matrix B.
 * @param M   ...
```

[↑ Back to docs](mlas_h_docs.md)

### `Transpose`

```
//
// Transpose routines.
//
```

[↑ Back to docs](mlas_h_docs.md)


## V

### `Values`

```
        } HardSigmoid;
        float Values[2];
    } Parameters;
```

[↑ Back to docs](mlas_h_docs.md)

### `Visual`

```
#endif // ARM64
#endif // Visual Studio 16 or earlier does not support fp16 intrinsic

```

[↑ Back to docs](mlas_h_docs.md)


## W

### `When`

```
// the source files require a hardware specific compilation flag.
// When building an universial binary for APPLE, this flag would
// cause trouble fo...
```

[↑ Back to docs](mlas_h_docs.md)

### `Whether`

```
    float beta = 0.0f;        /**< Supplies the scalar beta multiplier (see SGEMM definition) */
    bool BIsPacked = false;   /**< Whether B is pre-p...
```

[↑ Back to docs](mlas_h_docs.md)

### `Windows`

```
//
// Define the calling convention for Windows targets.
//
```

[↑ Back to docs](mlas_h_docs.md)

### `WorkingBuffer`

```
                const MLAS_ACTIVATION* Activation,
                size_t* WorkingBufferSize,
                float Beta,
```

[↑ Back to docs](mlas_h_docs.md)

### `WorkingBufferSize`

```
                const MLAS_ACTIVATION* Activation,
                size_t* WorkingBufferSize,
                float Beta,
```

[↑ Back to docs](mlas_h_docs.md)


## Z

### `ZeroBuffer`

```
    int32_t* AccumulateBuffer,
    const T8Bits* ZeroBuffer
    );
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroMode`

```
enum class MLAS_QGEMM_OUTPUT_MODE {
    ZeroMode,       // overwrite the output buffer
    AccumulateMode, // accumulate to the output buffer
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroPoint`

```
    size_t lda = 0;
    uint8_t ZeroPointA = 0;
    const void* B = 0;
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroPointA`

```
    size_t lda = 0;
    uint8_t ZeroPointA = 0;
    const void* B = 0;
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroPointB`

```
    size_t ldb = 0;
    const uint8_t* ZeroPointB = nullptr;
    bool BIsPacked = false;
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroPointC`

```
    float ScaleC,
    int32_t ZeroPointC,
    DataType* OutputC,
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroPointInput`

```
    float ScaleInput,
    int32_t ZeroPointInput,
    T8Bits* Output,
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroPointOutput`

```
    float ScaleOutput,
    int32_t ZeroPointOutput,
    size_t Channels,
```

[↑ Back to docs](mlas_h_docs.md)

### `ZeroPoint_`

```
          PerColumnScale_(PerColumnScale),
          ZeroPoint_(ZeroPoint),
          OutputIsSigned_(OutputIsSigned)
```

[↑ Back to docs](mlas_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
