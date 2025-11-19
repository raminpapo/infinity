# Keywords Index: q4gemm.h

**Source:** `third_party/mlas/lib/q4gemm.h`
**Total Keywords:** 154

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](q4gemm_h_docs.md)

### `AddBiasAvx`

```
MLAS_FORCEINLINE void
AddBiasAvx(const float* Bias, float* C, size_t CountM, size_t CountN, size_t ldc);

```

[↑ Back to docs](q4gemm_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `a_row`

```
            float* c_blk = C + n;
            const float* a_row = A;

```

[↑ Back to docs](q4gemm_h_docs.md)

### `along`

```
            //
            // Step through each slice of matrix A along the M dimension.
            //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `and`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `auto`

```
            while (RowsRemaining > 0) {
                auto RowsHandled = MlasQ4GemmKernel<Q4TYPE, KERNEL>(
                    a_row, b_col, c_blk, ...
```

[↑ Back to docs](q4gemm_h_docs.md)


## B

### `Bias`

```
    size_t ldc,
    const float* Bias
);
```

[↑ Back to docs](q4gemm_h_docs.md)

### `BlkLen`

```

    const size_t k_blks = MlasDivRoundup(K, Q4TYPE::BlkLen);
    const size_t ldb = k_blks * Q4TYPE::BlobSize;
```

[↑ Back to docs](q4gemm_h_docs.md)

### `BlobSize`

```
    const size_t k_blks = MlasDivRoundup(K, Q4TYPE::BlkLen);
    const size_t ldb = k_blks * Q4TYPE::BlobSize;
    const float* A = DataParams->A + Ra...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `b_col`

```
            const float* bias = (Bias == nullptr) ? nullptr : Bias + RangeStartN + n;
            const uint8_t* b_col = PackedB + (RangeStartN + n) *...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `bias`

```
            //
            const float* bias = (Bias == nullptr) ? nullptr : Bias + RangeStartN + n;
            const uint8_t* b_col = PackedB + (Ran...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `blob`

```
    point values, calculates their quantization parameters, and saves
    the parameters and the quantized data in a blob.
--*/
```

[↑ Back to docs](q4gemm_h_docs.md)

### `block`

```

    int4 block quantization gemm kernel template declarations.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `brief`

```
/**
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
```

[↑ Back to docs](q4gemm_h_docs.md)

### `bufsize`

```
    constexpr size_t StrideN = 32;
    size_t bufsize = k_blks * Q4TYPE::BlkLen * StrideN * sizeof(float);
    MlasThreadedBufAlloc(bufsize);
```

[↑ Back to docs](q4gemm_h_docs.md)

### `byte`

```
/**
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
```

[↑ Back to docs](q4gemm_h_docs.md)


## C

### `Compute`

```
/**
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `CountK`

```
    size_t CountN,
    size_t CountK,
    size_t lda,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `CountM`

```
    float* C,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `c_blk`

```
            const uint8_t* b_col = PackedB + (RangeStartN + n) * ldb;
            float* c_blk = C + n;
            const float* a_row = A;
```

[↑ Back to docs](q4gemm_h_docs.md)

### `calculates`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `compress`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4gemm_h_docs.md)

### `const`

```
MlasQ4GemmKernel(
    const float* A,
    const uint8_t* PackedB,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `constexpr`

```

    constexpr size_t StrideN = 32;
    size_t bufsize = k_blks * Q4TYPE::BlkLen * StrideN * sizeof(float);
```

[↑ Back to docs](q4gemm_h_docs.md)


## D

### `DataParams`

```
    const size_t K,
    const MLAS_Q4_GEMM_DATA_PARAMS* DataParams,
    const size_t RangeStartM,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `data`

```
    point values, calculates their quantization parameters, and saves
    the parameters and the quantized data in a blob.
--*/
```

[↑ Back to docs](q4gemm_h_docs.md)

### `declarations`

```

    int4 block quantization gemm kernel template declarations.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `defined`

```
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `dequant_b`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());
    //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `dimension`

```
            //
            // Step through each slice of matrix A along the M dimension.
            //
```

[↑ Back to docs](q4gemm_h_docs.md)


## E

### `each`

```
            //
            // Step through each slice of matrix A along the M dimension.
            //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `else`

```
                a_row, dequant_b, c_blk, K, RowsRemaining, CountN, lda, ldc, 1.f, true);
#else
            auto RowsHandled = MlasSgemmKernelZero(a_ro...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `endif`

```
                                                   CountN, lda, ldc, 1.f);
#endif

```

[↑ Back to docs](q4gemm_h_docs.md)


## F

### `FpData`

```
void
MlasBlkQ4DequantB(float* FpData, const uint8_t* PackedB, size_t CountN, size_t CountK, size_t ldb);

```

[↑ Back to docs](q4gemm_h_docs.md)

### `float`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `floating`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `for`

```
        size_t CountN;
        for (size_t n = 0; n < RangeCountN; n += CountN) {
            CountN = std::min(RangeCountN - n, (size_t)128);
```

[↑ Back to docs](q4gemm_h_docs.md)

### `fp32`

```
/**
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
```

[↑ Back to docs](q4gemm_h_docs.md)


## G

### `GemmFloatKernel`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto RowsHandled = GetMlasPlatform().Gem...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto RowsHandled = GetMlasPlatform().Gem...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `gemm`

```

    q4gemm.h

```

[↑ Back to docs](q4gemm_h_docs.md)

### `get`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());
    //
```

[↑ Back to docs](q4gemm_h_docs.md)


## I

### `Int4`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4gemm_h_docs.md)

### `include`

```

#include "q4common.h"

```

[↑ Back to docs](q4gemm_h_docs.md)

### `int4`

```

    int4 block quantization gemm kernel template declarations.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `int8_t`

```
    const float* A,
    const uint8_t* PackedB,
    float* C,
```

[↑ Back to docs](q4gemm_h_docs.md)


## K

### `KBlocks`

```
{
    const size_t KBlocks = MlasDivRoundup(K, QType::BlkLen);

```

[↑ Back to docs](q4gemm_h_docs.md)

### `KERNEL`

```

template<typename Q4TYPE, typename KERNEL>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_h_docs.md)

### `k_blks`

```

    const size_t k_blks = MlasDivRoundup(K, Q4TYPE::BlkLen);
    const size_t ldb = k_blks * Q4TYPE::BlobSize;
```

[↑ Back to docs](q4gemm_h_docs.md)

### `kernel`

```

    int4 block quantization gemm kernel template declarations.

```

[↑ Back to docs](q4gemm_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `language`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `large`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4gemm_h_docs.md)

### `lda`

```
    size_t CountK,
    size_t lda,
    size_t ldb,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `ldb`

```
    size_t lda,
    size_t ldb,
    size_t ldc,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `ldc`

```
    size_t ldb,
    size_t ldc,
    const float* Bias
```

[↑ Back to docs](q4gemm_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLASCALL`

```
template <typename Q4TYPE, typename KERNEL>
void MLASCALL
MlasQ4GemmOperation(
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_FORCEINLINE`

```
template<typename Q4TYPE, typename KERNEL>
MLAS_FORCEINLINE
size_t
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_FPQ4GEMM_DISPATCH`

```

struct MLAS_FPQ4GEMM_DISPATCH {
    MLAS_Q4GEMM_OPERATION** Operations;
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_Q4GEMM_OPERATION`

```
void
(MLAS_Q4GEMM_OPERATION)(
    const size_t K,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_Q4_GEMM_DATA_PARAMS`

```
    const size_t K,
    const MLAS_Q4_GEMM_DATA_PARAMS* DataParams,
    const size_t RangeStartM,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_Q80_BLKQUANT`

```
void
(MLAS_Q80_BLKQUANT)(
    void* Qblob,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_Q8Q4GEMM_DISPATCH`

```

struct MLAS_Q8Q4GEMM_DISPATCH {
    MLAS_Q80_BLKQUANT** Quants;
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_Q8Q4GEMM_OPERATION`

```
void
(MLAS_Q8Q4GEMM_OPERATION)(
    const size_t K,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_Q8Q4_GEMM_DATA_PARAMS`

```
    const size_t K,
    const MLAS_Q8Q4_GEMM_DATA_PARAMS* DataParams,
    const size_t RangeStartM,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_TARGET_LARCH64`

```
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_TARGET_POWER`

```
        while (RowsRemaining > 0) {
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || defined(MLAS_TARGET_LARCH64)
            auto...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MLAS_THREADPOOL`

```
    size_t lda,
    MLAS_THREADPOOL* ThreadPool
    );
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasBlkQ4DequantB`

```
void
MlasBlkQ4DequantB(float* FpData, const uint8_t* PackedB, size_t CountN, size_t CountK, size_t ldb);

```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasDivRoundup`

```

    const size_t k_blks = MlasDivRoundup(K, Q4TYPE::BlkLen);
    const size_t ldb = k_blks * Q4TYPE::BlobSize;
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasQ4GemmKernel`

```
size_t
MlasQ4GemmKernel(
    const float* A,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasQ4GemmOperation`

```
void MLASCALL
MlasQ4GemmOperation(
    const size_t K,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasQ80BlkQuantSizeImpl`

```
constexpr size_t
MlasQ80BlkQuantSizeImpl(size_t M, size_t K)
{
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasQ8Q4GemmKernel`

```
size_t
MlasQ8Q4GemmKernel(
    const int8_t* QuantA,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasQ8Q4GemmOperation`

```
void MLASCALL
MlasQ8Q4GemmOperation(
    const size_t K,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasSgemmKernelZero`

```
#else
            auto RowsHandled = MlasSgemmKernelZero(a_row, dequant_b, c_blk, K, RowsRemaining,
                                                  ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `MlasThreadedBufAlloc`

```
    size_t bufsize = k_blks * Q4TYPE::BlkLen * StrideN * sizeof(float);
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<floa...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](q4gemm_h_docs.md)

### `matrix`

```
            //
            // Step through each slice of matrix A along the M dimension.
            //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `min`

```
        for (size_t n = 0; n < RangeCountN; n += CountN) {
            CountN = std::min(RangeCountN - n, (size_t)128);

```

[↑ Back to docs](q4gemm_h_docs.md)

### `models`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `multiple`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `must`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](q4gemm_h_docs.md)

### `NumBlocks`

```

    const size_t NumBlocks = M * KBlocks;

```

[↑ Back to docs](q4gemm_h_docs.md)

### `nullptr`

```
            //
            const float* bias = (Bias == nullptr) ? nullptr : Bias + RangeStartN + n;
            const uint8_t* b_col = PackedB + (Ran...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `number`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)


## O

### `Operations`

```
struct MLAS_FPQ4GEMM_DISPATCH {
    MLAS_Q4GEMM_OPERATION** Operations;
};
```

[↑ Back to docs](q4gemm_h_docs.md)

### `OutputProcessor`

```

                if (DataParams->OutputProcessor != nullptr) {
                    DataParams->OutputProcessor->Process(
```

[↑ Back to docs](q4gemm_h_docs.md)

### `one`

```
/**
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
```

[↑ Back to docs](q4gemm_h_docs.md)


## P

### `PackedB`

```
    const float* A,
    const uint8_t* PackedB,
    float* C,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Process`

```

                if (DataParams->OutputProcessor != nullptr) {
                    DataParams->OutputProcessor->Process(
```

[↑ Back to docs](q4gemm_h_docs.md)

### `parameters`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `per`

```
void MLASCALL
MlasQ4GemmOperation(
    const size_t K,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `point`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)


## Q

### `Q4TYPE`

```

template<typename Q4TYPE, typename KERNEL>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Q4Type`

```

template <typename Q4Type, typename KERNEL>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Q8BlobUnitSize`

```
constexpr size_t
Q8BlobUnitSize()
{
```

[↑ Back to docs](q4gemm_h_docs.md)

### `QType`

```
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
 * @return
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Qblob`

```
(MLAS_Q80_BLKQUANT)(
    void* Qblob,
    const float* A,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `QuantA`

```
MlasQ8Q4GemmKernel(
    const int8_t* QuantA,
    const uint8_t* PackedB,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `Quants`

```
struct MLAS_Q8Q4GEMM_DISPATCH {
    MLAS_Q80_BLKQUANT** Quants;
    MLAS_Q8Q4GEMM_OPERATION** Operations;
```

[↑ Back to docs](q4gemm_h_docs.md)

### `q4common`

```

#include "q4common.h"

```

[↑ Back to docs](q4gemm_h_docs.md)

### `q4gemm`

```

    q4gemm.h

```

[↑ Back to docs](q4gemm_h_docs.md)

### `quantization`

```

    int4 block quantization gemm kernel template declarations.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `quantized`

```
    point values, calculates their quantization parameters, and saves
    the parameters and the quantized data in a blob.
--*/
```

[↑ Back to docs](q4gemm_h_docs.md)


## R

### `RangeCountM`

```
    const size_t RangeStartM,
    const size_t RangeCountM,
    const size_t RangeStartN,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `RangeCountN`

```
    const size_t RangeStartN,
    const size_t RangeCountN
)
```

[↑ Back to docs](q4gemm_h_docs.md)

### `RangeStartM`

```
    const MLAS_Q4_GEMM_DATA_PARAMS* DataParams,
    const size_t RangeStartM,
    const size_t RangeCountM,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `RangeStartN`

```
    const size_t RangeCountM,
    const size_t RangeStartN,
    const size_t RangeCountN
```

[↑ Back to docs](q4gemm_h_docs.md)

### `RowsHandled`

```
            while (RowsRemaining > 0) {
                auto RowsHandled = MlasQ4GemmKernel<Q4TYPE, KERNEL>(
                    a_row, b_col, c_blk, ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `RowsRemaining`

```

            size_t RowsRemaining = RangeCountM;
            while (RowsRemaining > 0) {
```

[↑ Back to docs](q4gemm_h_docs.md)

### `reinterpret_cast`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());
    //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `return`

```
        }
        return;
    }
```

[↑ Back to docs](q4gemm_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_h_docs.md)


## S

### `Step`

```
            //
            // Step through each slice of matrix A along the M dimension.
            //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `StrideN`

```

    constexpr size_t StrideN = 32;
    size_t bufsize = k_blks * Q4TYPE::BlkLen * StrideN * sizeof(float);
```

[↑ Back to docs](q4gemm_h_docs.md)

### `saves`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `scale`

```
/**
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
```

[↑ Back to docs](q4gemm_h_docs.md)

### `size`

```
MLAS_FORCEINLINE
size_t
MlasQ4GemmKernel(
```

[↑ Back to docs](q4gemm_h_docs.md)

### `size_t`

```
MLAS_FORCEINLINE
size_t
MlasQ4GemmKernel(
```

[↑ Back to docs](q4gemm_h_docs.md)

### `sizeof`

```
    constexpr size_t StrideN = 32;
    size_t bufsize = k_blks * Q4TYPE::BlkLen * StrideN * sizeof(float);
    MlasThreadedBufAlloc(bufsize);
```

[↑ Back to docs](q4gemm_h_docs.md)

### `slice`

```
            //
            // Step through each slice of matrix A along the M dimension.
            //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `std`

```
        for (size_t n = 0; n < RangeCountN; n += CountN) {
            CountN = std::min(RangeCountN - n, (size_t)128);

```

[↑ Back to docs](q4gemm_h_docs.md)

### `struct`

```

struct MLAS_FPQ4GEMM_DISPATCH {
    MLAS_Q4GEMM_OPERATION** Operations;
```

[↑ Back to docs](q4gemm_h_docs.md)


## T

### `ThreadPool`

```
    size_t lda,
    MLAS_THREADPOOL* ThreadPool
    );
```

[↑ Back to docs](q4gemm_h_docs.md)

### `ThreadedBufHolder`

```
    MlasThreadedBufAlloc(bufsize);
    auto* dequant_b = reinterpret_cast<float*>(ThreadedBufHolder.get());
    //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `takes`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `template`

```

    int4 block quantization gemm kernel template declarations.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `tensors`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4gemm_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `their`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `through`

```
            //
            // Step through each slice of matrix A along the M dimension.
            //
```

[↑ Back to docs](q4gemm_h_docs.md)

### `tparam`

```
 * @brief Compute the size of a quantized block, one byte per value + fp32 scale
 * @tparam QType
 * @return
```

[↑ Back to docs](q4gemm_h_docs.md)

### `true`

```
            auto RowsHandled = GetMlasPlatform().GemmFloatKernel(
                a_row, dequant_b, c_blk, K, RowsRemaining, CountN, lda, ldc, 1.f, tr...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `typedef`

```

typedef
void
```

[↑ Back to docs](q4gemm_h_docs.md)

### `typename`

```

template<typename Q4TYPE, typename KERNEL>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_h_docs.md)


## U

### `uint8_t`

```
    const float* A,
    const uint8_t* PackedB,
    float* C,
```

[↑ Back to docs](q4gemm_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_h_docs.md)

### `used`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4gemm_h_docs.md)


## V

### `value`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `values`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4gemm_h_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
MlasBlkQ4DequantB(float* FpData, const uint8_t* PackedB, size_t CountN, size_t CountK, size_t ldb);
```

[↑ Back to docs](q4gemm_h_docs.md)


## W

### `weight`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4gemm_h_docs.md)

### `while`

```
            size_t RowsRemaining = RangeCountM;
            while (RowsRemaining > 0) {
                auto RowsHandled = MlasQ4GemmKernel<Q4TYPE, KE...
```

[↑ Back to docs](q4gemm_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
