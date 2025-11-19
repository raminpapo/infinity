# Keywords Index: sqnbitgemm_kernel_avx_common.h

**Source:** `third_party/mlas/lib/sqnbitgemm_kernel_avx_common.h`
**Total Keywords:** 281

---


## A

### `AccumulateFunctionType`

```
template <bool HasZeroPoint>
using AccumulateFunctionType = void (*)(
    const __m256i, const __m128i*, const __m128i, const __m256i, const std::byte...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Also`

```
    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc0`

```
load_and_mul_sum_s8_quads_with_zp_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, c...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc1`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m256& acc0, const __m256& acc1, const __m256& acc2, const __m256& acc3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc2`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m256& acc0, const __m256& acc1, const __m256& acc2, const __m256& acc3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc3`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m256& acc0, const __m256& acc1, const __m256& acc2, const __m256& acc3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc_hi01`

```
    __m256 acc_lo01 = _mm256_unpacklo_ps(acc0, acc1);
    __m256 acc_hi01 = _mm256_unpackhi_ps(acc0, acc1);
    __m256 acc_lo23 = _mm256_unpacklo_ps(a...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc_hi0123`

```
    );
    __m256 acc_hi0123 = _mm256_castpd_ps(
        _mm256_unpackhi_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23))
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc_hi23`

```
    __m256 acc_lo23 = _mm256_unpacklo_ps(acc2, acc3);
    __m256 acc_hi23 = _mm256_unpackhi_ps(acc2, acc3);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc_lo01`

```
{
    __m256 acc_lo01 = _mm256_unpacklo_ps(acc0, acc1);
    __m256 acc_hi01 = _mm256_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc_lo0123`

```

    __m256 acc_lo0123 = _mm256_castpd_ps(
        _mm256_unpacklo_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23))
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc_lo23`

```
    __m256 acc_hi01 = _mm256_unpackhi_ps(acc0, acc1);
    __m256 acc_lo23 = _mm256_unpacklo_ps(acc2, acc3);
    __m256 acc_hi23 = _mm256_unpackhi_ps(a...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `acc_y`

```

    __m128 acc_y =
        _mm_add_ps(_mm256_extractf128_ps(acc_lo0123, 0), _mm256_extractf128_ps(acc_lo0123, 1));
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `accumulate_mul_sum_avx2`

```
// TODO: refactor load_and_mul_sum_s8_quads_with_zp_avx512vnni, load_and_mul_sum_s8_quads_with_zp_avx2
// and accumulate_mul_sum_avx512vnni, accumulat...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `accumulate_mul_sum_avx512vnni`

```
// TODO: refactor load_and_mul_sum_s8_quads_with_zp_avx512vnni, load_and_mul_sum_s8_quads_with_zp_avx2
// and accumulate_mul_sum_avx512vnni, accumulat...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `accumulated`

```
// this function load and unpack 32 4b weights (packed for BlkLen32) and dot product it with 32
// epi8 input. dot products are accumulated into acc0....
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `and`

```
// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are fi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `are`

```
// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are fi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `assert`

```

    assert(BlkLen >= 16 && BlkLen % 16 == 0);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `av0_32_epi8`

```
dot_quad_avx512vnni(
    const __m256i bv0_32_epi8, const __m256i bv1_32_epi8, const __m256i av0_32_epi8, const __m256i av1_32_epi8
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `av1_32_epi8`

```
dot_quad_avx512vnni(
    const __m256i bv0_32_epi8, const __m256i bv1_32_epi8, const __m256i av0_32_epi8, const __m256i av1_32_epi8
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `av_0_epi8`

```
load_and_mul_sum_s8_quads_with_zp_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, c...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## B

### `Bias`

```
    size_t BlockStrideQuantB,
    const float* Bias
);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `BlkBitWidth`

```

    constexpr size_t BlkBitWidth = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `BlkDataSize`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `BlkLen`

```
    size_t K,
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `BlkLen32`

```

// this function load and unpack 32 4b weights (packed for BlkLen32) and dot product it with 32
// epi8 input. dot products are accumulated into acc0...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `BlockCountK`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `BlockStrideQuantB`

```
    const size_t CountK,
    const size_t BlockStrideQuantB
);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `below`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bit`

```
#pragma once
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `blklen`

```
// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are fi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `blobk`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `block`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bool`

```

template <bool HasZeroPoint>
int8_t MLAS_FORCEINLINE
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `brief`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `buffer`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bv0_32_epi8`

```
dot_quad_avx512vnni(
    const __m256i bv0_32_epi8, const __m256i bv1_32_epi8, const __m256i av0_32_epi8, const __m256i av1_32_epi8
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bv1_32_epi8`

```
dot_quad_avx512vnni(
    const __m256i bv0_32_epi8, const __m256i bv1_32_epi8, const __m256i av0_32_epi8, const __m256i av1_32_epi8
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bv_0_epi8`

```
    const __m128i bv_hi0 = _mm_and_si128(_mm_srli_epi16(bv_packed0, 4), low_mask);  // 16, 17, 18, 19,...
    __m256i bv_0_epi8 = _mm256_set_m128i(bv_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bv_hi0`

```
    const __m128i bv_lo0 = _mm_and_si128(bv_packed0, low_mask);                     // 0, 1, 2, 3,...
    const __m128i bv_hi0 = _mm_and_si128(_mm_srl...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bv_lo0`

```
    // const __m128i low_mask = _mm_set1_epi8(15);
    const __m128i bv_lo0 = _mm_and_si128(bv_packed0, low_mask);                     // 0, 1, 2, 3,....
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bv_packed0`

```
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(QuantBDataPtr))...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `byte`

```
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE /* ComputeType*/,
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `byte_pair_idx`

```
            for (size_t kk = 0; kk < BlkLen; kk += SubBlkLen) {
                for (size_t byte_pair_idx = 0; byte_pair_idx < SubBlkBytePairCount; ++...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bytes`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `bzp0`

```

    const __m256i bzp0 = _mm256_set1_epi8(zp);
    bv_0_epi8 = _mm256_sub_epi8(bv_0_epi8, bzp0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## C

### `CompInt8`

```
    switch(ComputeType) {
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `ComputeType`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `CountK`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `CountN`

```
    const std::byte* QuantBZeroPoint,
    const size_t CountN,
    const size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `calculation`

```
//
// Workspace size calculation function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `called`

```
// epi8 input. dot products are accumulated into acc0.
// This function is called for Int8 precision with BlkLen = 32.
template <bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `case`

```
    switch(ComputeType) {
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `code`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `combined_scale`

```
accumulate_mul_sum_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, const std::byte*...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `const`

```

    constexpr size_t BlkBitWidth = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `constexpr`

```

    constexpr size_t BlkBitWidth = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `create`

```
{
    // Perform multiplication and create 16-bit values
    const __m256i ones = _mm256_set1_epi16(1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `creating`

```
    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## D

### `data`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `data_offset`

```

            const size_t data_offset = n * BlockCountK * BlkDataSize + k_blk * BlkDataSize;
            const std::byte* QuantBData = QuantBDataBegin...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `default`

```
        }
        default: {
            return 0;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dot`

```

// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are f...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dot_0_epi32`

```
    // quantized dot product
    __m256i dot_0_epi32 = _mm256_dpbusd_epi32(
        zero, _mm256_sign_epi8(bv_0_epi8, bv_0_epi8), _mm256_sign_epi8(av_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dot_16_epi16`

```
    // quantized dot product
    __m256i dot_16_epi16 = _mm256_maddubs_epi16(
        _mm256_sign_epi8(bv_0_epi8, bv_0_epi8), _mm256_sign_epi8(av_0_ep...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dot_quad_avx2`

```
static MLAS_FORCEINLINE __m256
dot_quad_avx2(
    const __m256i b0, const __m256i b1, const __m256i a0, const __m256i a1
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dot_quad_avx512vnni`

```
static MLAS_FORCEINLINE __m256
dot_quad_avx512vnni(
    const __m256i bv0_32_epi8, const __m256i bv1_32_epi8, const __m256i av0_32_epi8, const __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dst`

```
    //   =>
    // dst: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dst0`

```

                    std::byte& dst0 = PackedQuantBData[2 * byte_pair_idx];
                    std::byte& dst1 = PackedQuantBData[2 * byte_pair_idx +...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `dst1`

```
                    std::byte& dst0 = PackedQuantBData[2 * byte_pair_idx];
                    std::byte& dst1 = PackedQuantBData[2 * byte_pair_idx + ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## E

### `else`

```
        return is_lower_half_byte_zp ? std::to_integer<int8_t>((*QuantBZeroPointPtr) & std::byte{0x0F}) : std::to_integer<int8_t>((*QuantBZeroPointPtr...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `epi8`

```

// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are f...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `epi8s`

```

// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are f...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## F

### `FoldAccumulators`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m256& acc0, const __m256& acc1, const __m256& acc2, const __m256& acc3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `For`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `FpData`

```
    const size_t BlkLen,
    float* FpData,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `faster`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `filled`

```
// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are fi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `float`

```
    const size_t BlkLen,
    float* FpData,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `for`

```

            for (size_t kk = 0; kk < BlkLen; kk += SubBlkLen) {
                for (size_t byte_pair_idx = 0; byte_pair_idx < SubBlkBytePairCount; +...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `forward`

```
{
    UnrolledLoopIterations(std::forward<IterationFn>(f), std::make_index_sequence<N>());
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `function`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## G

### `General`

```
//
// General helpers.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `get_zp`

```
int8_t MLAS_FORCEINLINE
get_zp(bool is_lower_half_byte_zp, const std::byte* QuantBZeroPointPtr)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## H

### `HasZeroPoint`

```

template <bool HasZeroPoint>
int8_t MLAS_FORCEINLINE
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Horizontally`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `helpers`

```
//
// General helpers.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `here`

```
    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `hsum_float_8`

```
static inline float
hsum_float_8(const __m256 x)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## I

### `Indices`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Int8`

```
    switch(ComputeType) {
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `IterationFn`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Iterations`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `implementation`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `include`

```
#pragma once
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `index_sequence`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `indices`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `inline`

```

static inline float
hsum_float_8(const __m256 x)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `input`

```
// this function load and unpack 32 4b weights (packed for BlkLen32) and dot product it with 32
// epi8 input. dot products are accumulated into acc0....
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `int8`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `int8_t`

```
load_and_mul_sum_s8_quads_with_zp_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, c...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `into`

```
// this function load and unpack 32 4b weights (packed for BlkLen32) and dot product it with 32
// epi8 input. dot products are accumulated into acc0....
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `is`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `is_lower_half_byte_zp`

```
int8_t MLAS_FORCEINLINE
get_zp(bool is_lower_half_byte_zp, const std::byte* QuantBZeroPointPtr)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `iteration`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## K

### `k_blk`

```
            const size_t n = tid / BlockCountK;
            const size_t k_blk = tid % BlockCountK;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## L

### `like`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `load`

```
// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are fi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `load_and_mul_sum_s8_quads_with_zp_avx2`

```

// TODO: refactor load_and_mul_sum_s8_quads_with_zp_avx512vnni, load_and_mul_sum_s8_quads_with_zp_avx2
// and accumulate_mul_sum_avx512vnni, accumula...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `load_and_mul_sum_s8_quads_with_zp_avx512vnni`

```

// TODO: refactor load_and_mul_sum_s8_quads_with_zp_avx512vnni, load_and_mul_sum_s8_quads_with_zp_avx2
// and accumulate_mul_sum_avx512vnni, accumula...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `low_mask`

```
load_and_mul_sum_s8_quads_with_zp_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, c...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## M

### `MLAS_FORCEINLINE`

```
template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* in...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `MLAS_SQNBIT_GEMM_COMPUTE_TYPE`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `MLAS_THREADPOOL`

```
    std::byte* PackedQuantBDataBegin,
    MLAS_THREADPOOL* ThreadPool
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(ComputeType);  // same size regardless of ComputeType

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `MlasDivRoundup`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `MlasQNBitBlkDataSizeInBytes`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(
        ThreadPool, Iterations,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `make_index_sequence`

```
{
    UnrolledLoopIterations(std::forward<IterationFn>(f), std::make_index_sequence<N>());
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `multiplication`

```
{
    // Perform multiplication and create 16-bit values
    const __m256i ones = _mm256_set1_epi16(1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## N

### `namespace`

```

namespace
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## O

### `once`

```
#pragma once
#include "sqnbitgemm.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `one`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `ones`

```
    // Perform multiplication and create 16-bit values
    const __m256i ones = _mm256_set1_epi16(1);
    __m256i sum_epi16 = _mm256_maddubs_epi16(_mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## P

### `PackedQuantBData`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `PackedQuantBDataBegin`

```
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `PackedQuantBDataSize`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `PerGemmWorkspaceSize`

```
static size_t
SQ4BitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Perform`

```
{
    // Perform multiplication and create 16-bit values
    const __m256i ones = _mm256_set1_epi16(1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `pack`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `packed`

```
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(QuantBDataPtr))...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `packing`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `pairs`

```

// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are f...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `passing`

```
    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `per`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `pragma`

```
#pragma once
#include "sqnbitgemm.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `precision`

```

// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are f...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `product`

```

// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are f...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `products`

```
// this function load and unpack 32 4b weights (packed for BlkLen32) and dot product it with 32
// epi8 input. dot products are accumulated into acc0....
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `ptrdiff_t`

```
        ThreadPool, Iterations,
        [&](ptrdiff_t tid) {
            const size_t n = tid / BlockCountK;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## Q

### `Q4BitBlkDequantBForSgemm_CompFp32_avx2`

```
void
Q4BitBlkDequantBForSgemm_CompFp32_avx2(
    const size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Q8BlkAlignment`

```
        case CompInt8: {
            return Q8BlkAlignment();
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Q8BlkSize`

```
            const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
            const size_t PerGemmWorkspaceSize = M * BlockCountK * Q8BlkSize(BlkLen);...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `QuantA`

```
    size_t BlkLen,
    const std::byte* QuantA,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `QuantBData`

```
static size_t
SQ4BitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `QuantBDataBegin`

```
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE /* ComputeType*/,
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `QuantBDataPtr`

```
load_and_mul_sum_s8_quads_with_zp_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, c...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `QuantBScale`

```
    const std::byte* QuantBData,
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
    const size_t CountN,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `QuantBZeroPointPtr`

```
int8_t MLAS_FORCEINLINE
get_zp(bool is_lower_half_byte_zp, const std::byte* QuantBZeroPointPtr)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Quantized`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `quantization`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `quantized`

```
    bv_0_epi8 = _mm256_sub_epi8(bv_0_epi8, bzp0);
    // quantized dot product
    __m256i dot_0_epi32 = _mm256_dpbusd_epi32(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## R

### `refactor`

```

// TODO: refactor load_and_mul_sum_s8_quads_with_zp_avx512vnni, load_and_mul_sum_s8_quads_with_zp_avx2
// and accumulate_mul_sum_avx512vnni, accumula...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `regardless`

```
{
    MLAS_UNREFERENCED_PARAMETER(ComputeType);  // same size regardless of ComputeType

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `reinterpret_cast`

```
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(QuantBDataPtr))...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `res`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `results`

```
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
 */
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `return`

```
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    return PackedQuantBDataSize;
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `returned`

```
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
 */
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## S

### `SQ4BitGemmM1Kernel_CompInt8_avx2`

```
void
SQ4BitGemmM1Kernel_CompInt8_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `SQ4BitGemmPackQuantBData`

```
static size_t
SQ4BitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `SQ4BitGemmPackQuantBDataSize`

```
static size_t
SQ4BitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment`

```
static size_t
SQ4BitGemmPerGemmWorkspaceAlignment(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize`

```
static size_t
SQ4BitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `SubBlkBytePairCount`

```
    const size_t SubBlkDataSize = SubBlkLen / 2;
    const size_t SubBlkBytePairCount = SubBlkLen / 4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `SubBlkDataSize`

```

    const size_t SubBlkDataSize = SubBlkLen / 2;
    const size_t SubBlkBytePairCount = SubBlkLen / 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `SubBlkLen`

```

    size_t SubBlkLen = (BlkLen == 16) ? 16 : (BlkLen == 32 ? 32 : 64);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `Suppress`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `same`

```
{
    MLAS_UNREFERENCED_PARAMETER(ComputeType);  // same size regardless of ComputeType

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `scale0`

```
load_and_mul_sum_s8_quads_with_zp_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, c...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `size`

```

static size_t
SQ4BitGemmPackQuantBDataSize(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `size_t`

```

static size_t
SQ4BitGemmPackQuantBDataSize(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `sqnbitgemm`

```
#pragma once
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `sqnbitgemm_q8_block`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `src`

```
    //
    // src: | v0 v1 | v2 v3 | v4 v5 | v6 v7 | v8 v9 | vA vB | vC vD | vE vF |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `src0`

```
                for (size_t byte_pair_idx = 0; byte_pair_idx < SubBlkBytePairCount; ++byte_pair_idx) {
                    const std::byte src0 = Quan...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `src1`

```
                    const std::byte src0 = QuantBData[byte_pair_idx];
                    const std::byte src1 = QuantBData[byte_pair_idx + SubBlkData...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `static`

```

static size_t
SQ4BitGemmPackQuantBDataSize(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `std`

```
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE /* ComputeType*/,
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `store`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `sum`

```
    const __m256i zero = _mm256_setzero_si256();
    __m256i sum_8_epi32 = _mm256_dpbusd_epi32(zero, _mm256_sign_epi8(bv0_32_epi8, bv0_32_epi8), _mm25...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `sum_8_epi32`

```
    const __m256i zero = _mm256_setzero_si256();
    __m256i sum_8_epi32 = _mm256_dpbusd_epi32(zero, _mm256_sign_epi8(bv0_32_epi8, bv0_32_epi8), _mm25...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `sum_epi16`

```
    const __m256i ones = _mm256_set1_epi16(1);
    __m256i sum_epi16 = _mm256_maddubs_epi16(_mm256_sign_epi8(b0, b0), _mm256_sign_epi8(a0, b0));
    _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `sum_ps`

```
    );
    const __m256 sum_ps = _mm256_cvtepi32_ps(dot_0_epi32);
    acc0 = _mm256_fmadd_ps(sum_ps, scale0, acc0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `summed_pair_epi32`

```
    __m256i sum_epi16 = _mm256_maddubs_epi16(_mm256_sign_epi8(b0, b0), _mm256_sign_epi8(a0, b0));
    __m256i summed_pair_epi32 = _mm256_madd_epi16(on...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `supprisingly`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `switch`

```

    switch(ComputeType) {
        case CompInt8: {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## T

### `TODO`

```

// TODO: refactor load_and_mul_sum_s8_quads_with_zp_avx512vnni, load_and_mul_sum_s8_quads_with_zp_avx2
// and accumulate_mul_sum_avx512vnni, accumula...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `This`

```
// epi8 input. dot products are accumulated into acc0.
// This function is called for Int8 precision with BlkLen = 32.
template <bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `ThreadPool`

```
    std::byte* PackedQuantBDataBegin,
    MLAS_THREADPOOL* ThreadPool
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `template`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `than`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `that`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `the`

```

    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `this`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `tid`

```
        ThreadPool, Iterations,
        [&](ptrdiff_t tid) {
            const size_t n = tid / BlockCountK;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `time`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `to_integer`

```
    if constexpr (HasZeroPoint) {
        return is_lower_half_byte_zp ? std::to_integer<int8_t>((*QuantBZeroPointPtr) & std::byte{0x0F}) : std::to_in...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `typename`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## U

### `UnrolledLoop`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `UnrolledLoopIterations`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `unpack`

```
    // supprisingly this code that works with __m128i is 2-3% faster than the blobk below with __m256i
    // to unpack bv_packed0. Also passing in lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `unused`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `used`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `using`

```
template <bool HasZeroPoint>
using AccumulateFunctionType = void (*)(
    const __m256i, const __m128i*, const __m128i, const __m256i, const std::byte...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## V

### `v14`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v15`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v16`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v17`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v28`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v29`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v30`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v31`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v32`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 | v32 v33 | v34 v33 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v33`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 | v32 v33 | v34 v33 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v34`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 | v32 v33 | v34 v33 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v46`

```
    // | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v47`

```
    // | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v48`

```
    // | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v49`

```
    // | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v62`

```
    //   =>
    // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `v63`

```
    //   =>
    // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `values`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `variable`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `vector`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `vectors`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `void`

```

static void
SQ4BitGemmPackQuantBData(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## W

### `Workspace`

```
//
// Workspace size calculation function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `warnings`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `weights`

```
// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are fi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `with`

```

// this function is used to dot product 2 pairs of 32 epi8s. it is used with Int8 precision
// and blklen >= 64. In this case, 64 of 4b weights are f...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `works`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `workspace`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## Z

### `zero`

```
{
    const __m256i zero = _mm256_setzero_si256();
    __m256i sum_8_epi32 = _mm256_dpbusd_epi32(zero, _mm256_sign_epi8(bv0_32_epi8, bv0_32_epi8), _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


## _

### `__m128i`

```
load_and_mul_sum_s8_quads_with_zp_avx512vnni(
    const __m256i av_0_epi8, const __m128i* QuantBDataPtr, const __m128i low_mask, const __m256i zero, c...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `__m256`

```
// and blklen >= 64. In this case, 64 of 4b weights are filled with one load.
static MLAS_FORCEINLINE __m256
dot_quad_avx512vnni(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `__m256i`

```
dot_quad_avx512vnni(
    const __m256i bv0_32_epi8, const __m256i bv1_32_epi8, const __m256i av0_32_epi8, const __m256i av1_32_epi8
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `__m512`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_add_epi32`

```
    sum_epi16 = _mm256_maddubs_epi16(_mm256_sign_epi8(b1, b1), _mm256_sign_epi8(a1, b1));
    summed_pair_epi32 = _mm256_add_epi32(_mm256_madd_epi16(o...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_add_ps`

```
    );
    acc_lo0123 = _mm256_add_ps(acc_lo0123, acc_hi0123);
    acc_hi0123 = _mm256_castpd_ps(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_and_si256`

```
    // const __m256i low_mask = _mm256_set1_epi8(15);
    // bv_0_epi8 = _mm256_and_si256(low_mask, bv_0_epi8);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_castpd_ps`

```

    __m256 acc_lo0123 = _mm256_castpd_ps(
        _mm256_unpacklo_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23))
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_castps256_ps128`

```
    __m128 res = _mm256_extractf128_ps(x, 1);
    res = _mm_add_ps(res, _mm256_castps256_ps128(x));
    res = _mm_add_ps(res, _mm_movehl_ps(res, res))...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_castps_pd`

```
    __m256 acc_lo0123 = _mm256_castpd_ps(
        _mm256_unpacklo_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23))
    );
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_cvtepi32_ps`

```
    sum_8_epi32 = _mm256_dpbusd_epi32(sum_8_epi32, _mm256_sign_epi8(bv1_32_epi8, bv1_32_epi8), _mm256_sign_epi8(av1_32_epi8, bv1_32_epi8));
    return...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_dpbusd_epi32`

```
    const __m256i zero = _mm256_setzero_si256();
    __m256i sum_8_epi32 = _mm256_dpbusd_epi32(zero, _mm256_sign_epi8(bv0_32_epi8, bv0_32_epi8), _mm25...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_extractf128_ps`

```
    __m128 acc_y =
        _mm_add_ps(_mm256_extractf128_ps(acc_lo0123, 0), _mm256_extractf128_ps(acc_lo0123, 1));
    return acc_y;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_extractf32x4_ps`

```
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
    return _mm_add_ps(_mm256_extractf32x4_ps(acc_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_fmadd_ps`

```
    const __m256 sum_ps = _mm256_cvtepi32_ps(dot_0_epi32);
    acc0 = _mm256_fmadd_ps(sum_ps, scale0, acc0);
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_madd_epi16`

```
    __m256i sum_epi16 = _mm256_maddubs_epi16(_mm256_sign_epi8(b0, b0), _mm256_sign_epi8(a0, b0));
    __m256i summed_pair_epi32 = _mm256_madd_epi16(on...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_maddubs_epi16`

```
    const __m256i ones = _mm256_set1_epi16(1);
    __m256i sum_epi16 = _mm256_maddubs_epi16(_mm256_sign_epi8(b0, b0), _mm256_sign_epi8(a0, b0));
    _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_set1_epi16`

```
    // Perform multiplication and create 16-bit values
    const __m256i ones = _mm256_set1_epi16(1);
    __m256i sum_epi16 = _mm256_maddubs_epi16(_mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_set1_epi8`

```
    //__m256i bv_0_epi8 = _mm256_set_m128i(_mm_srli_epi16(bv_packed0, 4), bv_packed0);
    // const __m256i low_mask = _mm256_set1_epi8(15);
    // bv...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_set1_ps`

```
{
    const __m256 scale0 = _mm256_set1_ps(combined_scale);
    const int8_t zp = get_zp<HasZeroPoint>(is_lower_half_byte_zp, QuantBZeroPointPtr);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_set_m128i`

```
    const __m128i bv_hi0 = _mm_and_si128(_mm_srli_epi16(bv_packed0, 4), low_mask);  // 16, 17, 18, 19,...
    __m256i bv_0_epi8 = _mm256_set_m128i(bv_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_setzero_si256`

```
{
    const __m256i zero = _mm256_setzero_si256();
    __m256i sum_8_epi32 = _mm256_dpbusd_epi32(zero, _mm256_sign_epi8(bv0_32_epi8, bv0_32_epi8), _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_sign_epi8`

```
    const __m256i zero = _mm256_setzero_si256();
    __m256i sum_8_epi32 = _mm256_dpbusd_epi32(zero, _mm256_sign_epi8(bv0_32_epi8, bv0_32_epi8), _mm25...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_sub_epi8`

```
    const __m256i bzp0 = _mm256_set1_epi8(zp);
    bv_0_epi8 = _mm256_sub_epi8(bv_0_epi8, bzp0);
    // quantized dot product
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_unpackhi_pd`

```
    __m256 acc_hi0123 = _mm256_castpd_ps(
        _mm256_unpackhi_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23))
    );
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_unpackhi_ps`

```
    __m256 acc_lo01 = _mm256_unpacklo_ps(acc0, acc1);
    __m256 acc_hi01 = _mm256_unpackhi_ps(acc0, acc1);
    __m256 acc_lo23 = _mm256_unpacklo_ps(a...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_unpacklo_pd`

```
    __m256 acc_lo0123 = _mm256_castpd_ps(
        _mm256_unpacklo_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23))
    );
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm256_unpacklo_ps`

```
{
    __m256 acc_lo01 = _mm256_unpacklo_ps(acc0, acc1);
    __m256 acc_hi01 = _mm256_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_add_ps`

```
    );
    acc_lo0123 = _mm512_add_ps(acc_lo0123, acc_hi0123);
    acc_hi0123 = _mm512_castpd_ps(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_castpd_ps`

```

    __m512 acc_lo0123 = _mm512_castpd_ps(
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23))
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_castps_pd`

```
    __m512 acc_lo0123 = _mm512_castpd_ps(
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23))
    );
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_extractf32x8_ps`

```
    __m256 acc_y =
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
    return _mm_add_ps(_mm256_e...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_unpackhi_pd`

```
    __m512 acc_hi0123 = _mm512_castpd_ps(
        _mm512_unpackhi_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23))
    );
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_unpackhi_ps`

```
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
    __m512 acc_lo23 = _mm512_unpacklo_ps(a...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_unpacklo_pd`

```
    __m512 acc_lo0123 = _mm512_castpd_ps(
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23))
    );
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm512_unpacklo_ps`

```
{
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_add_ps`

```
    __m128 acc_y =
        _mm_add_ps(_mm256_extractf128_ps(acc_lo0123, 0), _mm256_extractf128_ps(acc_lo0123, 1));
    return acc_y;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_add_ss`

```
    res = _mm_add_ps(res, _mm_movehl_ps(res, res));
    res = _mm_add_ss(res, _mm_movehdup_ps(res));
    return _mm_cvtss_f32(res);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_and_si128`

```
    // const __m128i low_mask = _mm_set1_epi8(15);
    const __m128i bv_lo0 = _mm_and_si128(bv_packed0, low_mask);                     // 0, 1, 2, 3,....
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_cvtss_f32`

```
    res = _mm_add_ss(res, _mm_movehdup_ps(res));
    return _mm_cvtss_f32(res);
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_loadu_si128`

```
    // | v32 v48 | v33 v49 | ... | v46 v62 | v47 v63 |
    const __m128i bv_packed0 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(QuantBDataPtr))...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_movehdup_ps`

```
    res = _mm_add_ps(res, _mm_movehl_ps(res, res));
    res = _mm_add_ss(res, _mm_movehdup_ps(res));
    return _mm_cvtss_f32(res);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_movehl_ps`

```
    res = _mm_add_ps(res, _mm256_castps256_ps128(x));
    res = _mm_add_ps(res, _mm_movehl_ps(res, res));
    res = _mm_add_ss(res, _mm_movehdup_ps(re...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_set1_epi8`

```
    // to unpack bv_packed0. Also passing in low_mask is faster than creating it here by 2%.
    // const __m128i low_mask = _mm_set1_epi8(15);
    co...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)

### `_mm_srli_epi16`

```
    const __m128i bv_lo0 = _mm_and_si128(bv_packed0, low_mask);                     // 0, 1, 2, 3,...
    const __m128i bv_hi0 = _mm_and_si128(_mm_srl...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
