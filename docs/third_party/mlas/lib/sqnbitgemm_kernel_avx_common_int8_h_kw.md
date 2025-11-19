# Keywords Index: sqnbitgemm_kernel_avx_common_int8.h

**Source:** `third_party/mlas/lib/sqnbitgemm_kernel_avx_common_int8.h`
**Total Keywords:** 280

---


## A

### `AccumulateFunctionType`

```

template <bool HasZeroPoint, AccumulateFunctionType<HasZeroPoint> accumulator>
void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Add`

```

            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `a_byte_hi`

```
            ablob += 32;
            const __m256i a_byte_hi = _mm256_loadu_si256((const __m256i*)ablob);
            ablob += 32;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `a_byte_lo`

```
            // Load A row vector
            const __m256i a_byte_lo = _mm256_loadu_si256((const __m256i*)ablob);
            ablob += 32;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `a_scale`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        const float a_scale = Q8BlkScale(ablob);
        ablob += sizeof(float);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `able`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `ablob`

```

    const std::byte* ablob = QuantARowPtr;
    const auto* b = QuantBDataColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `acc`

```

    __m256 acc[NCols];
    UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `acc0`

```
        __m256
            acc0 = _mm256_setzero_ps(),
            acc1 = _mm256_setzero_ps(),
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `acc1`

```
            acc0 = _mm256_setzero_ps(),
            acc1 = _mm256_setzero_ps(),
            acc2 = _mm256_setzero_ps(),
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `acc2`

```
            acc1 = _mm256_setzero_ps(),
            acc2 = _mm256_setzero_ps(),
            acc3 = _mm256_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `acc3`

```
            acc2 = _mm256_setzero_ps(),
            acc3 = _mm256_setzero_ps();

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `acc_x`

```
    if constexpr (NCols == 4) {
        __m128 acc_x = FoldAccumulators(acc[0], acc[1], acc[2], acc[3]);
        if (BiasPtr != nullptr) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `accumulator`

```

template <bool HasZeroPoint, AccumulateFunctionType<HasZeroPoint> accumulator>
void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `add`

```
            const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi[i], 4), low_mask), 8);
            bv_epi16[i] = _mm256_cvtepi8_epi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `algorithm`

```
#pragma once
#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `all`

```
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `array`

```

        // expand 4b into byte array
        __m256i bv_epi16[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `assert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `auto`

```
    const std::byte* ablob = QuantARowPtr;
    const auto* b = QuantBDataColPtr;
    const float* s = QuantBScaleColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `av0_32_epi8`

```
            // Load A row vector
            const __m256i av0_32_epi8 = _mm256_loadu_si256((const __m256i*)ablob);
            ablob += 32;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `av1_32_epi8`

```
            ablob += 32;
            const __m256i av1_32_epi8 = _mm256_loadu_si256((const __m256i*)ablob);
            ablob += 32;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `av_0_epi8`

```
            // load A:
            const __m256i av_0_epi8 = _mm256_loadu_si256((const __m256i*)Q8BlkData(QuantABlk0));
            const __m256i av_1...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `av_1_epi8`

```
            const __m256i av_0_epi8 = _mm256_loadu_si256((const __m256i*)Q8BlkData(QuantABlk0));
            const __m256i av_1_epi8 = _mm256_loadu_si...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `av_epi16`

```
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
        __m256i av_epi16 = _mm256_cvtepi8_epi16(av_epi8);
        ablob += Blk...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `av_epi8`

```
        // Load A row vector
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
        __m256i av_epi16 = _mm256_cvtepi8_epi16(a...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## B

### `Bias`

```
    size_t BlockStrideQuantB,
    const float* Bias
);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BiasPtr`

```
    size_t StrideQuantBZeroPoint,
    const float* BiasPtr
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BlkBitWidth`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BlkBitWidth4`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BlkLen`

```
SQ4BitGemmM1Kernel_CompInt8_avx2(
    size_t BlkLen,
    const std::byte* QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BlkLen16`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BlkLens`

```
{
    // TODO: make it work with all BlkLens
    assert(BlkLen >= 64);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BlockCountK`

```

    const size_t BlockCountK = BlockStrideQuantB;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `BlockStrideQuantB`

```
    size_t CountK,
    size_t BlockStrideQuantB,
    const float* Bias
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `b_blk_data_ptr`

```
    const std::byte* ablob = QuantARowPtr;
    const std::byte* b_blk_data_ptr = QuantBDataColPtr;
    const float* blk_scale_ptr = QuantBScaleColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bit`

```

#include "sqnbitgemm.h"
#include "sqnbitgemm_kernel_avx_common.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `blk_scale_ptr`

```
    const std::byte* b_blk_data_ptr = QuantBDataColPtr;
    const float* blk_scale_ptr = QuantBScaleColPtr;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `blobs`

```

        // Load 4 B column vectors (quantized to int4 blobs)
        __m128i bvi[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `block`

```
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_q8_block.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bool`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bptr`

```

        std::byte* bptr[NCols];
        UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bptr0`

```

        const std::byte* bptr0 = (b_blk_data_ptr + StrideQuantBData * 0);
        const std::byte* bptr1 = (b_blk_data_ptr + StrideQuantBData * 1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bptr1`

```
        const std::byte* bptr0 = (b_blk_data_ptr + StrideQuantBData * 0);
        const std::byte* bptr1 = (b_blk_data_ptr + StrideQuantBData * 1);
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bptr2`

```
        const std::byte* bptr1 = (b_blk_data_ptr + StrideQuantBData * 1);
        const std::byte* bptr2 = (b_blk_data_ptr + StrideQuantBData * 2);
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bptr3`

```
        const std::byte* bptr2 = (b_blk_data_ptr + StrideQuantBData * 2);
        const std::byte* bptr3 = (b_blk_data_ptr + StrideQuantBData * 3);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bv0_32_epi8`

```
            bptr0 += SubBlkStep;
            __m256i bv0_32_epi8 = _mm256_and_si256(bv, low_mask);
            __m256i bv1_32_epi8 = _mm256_and_si256(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bv1_32_epi8`

```
            __m256i bv0_32_epi8 = _mm256_and_si256(bv, low_mask);
            __m256i bv1_32_epi8 = _mm256_and_si256(_mm256_srli_epi16(bv, 4), low_mas...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bv_epi16`

```
        // expand 4b into byte array
        __m256i bv_epi16[NCols];
        UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bv_hi_epi8`

```
            __m256i bv_lo_epi8 = _mm256_and_si256(bv, low_mask);
            __m256i bv_hi_epi8 = _mm256_and_si256(_mm256_srli_epi16(bv, 4), low_mask)...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bv_lo_epi8`

```
            bptr0 += SubBlkStep;
            __m256i bv_lo_epi8 = _mm256_and_si256(bv, low_mask);
            __m256i bv_hi_epi8 = _mm256_and_si256(_m...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `bvi`

```
        // Load 4 B column vectors (quantized to int4 blobs)
        __m128i bvi[NCols];
        UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `byte`

```
    size_t BlkLen,
    const std::byte* QuantA,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## C

### `CRowPtr`

```
    const std::byte* QuantARowPtr = QuantA;
    float* CRowPtr = C;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Col0`

```

            // Col0
            const float& scale_00 = scale_a0 * QuantBScalePtr[0];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Col1`

```

            // Col1
            const float& scale_10 = scale_a0 * (QuantBScalePtr + StrideQuantBScale)[0];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Col2`

```

            // Col2
            const float& scale_20 = scale_a0 * (QuantBScalePtr + 2 * StrideQuantBScale)[0];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Col3`

```

            // Col3
            const float& scale_30 = scale_a0 * (QuantBScalePtr + 3 * StrideQuantBScale)[0];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen64_NCols1`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen64_NCols1(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen64_NCols4`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen64_NCols4(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `CountK`

```
    size_t CountN,
    size_t CountK,
    size_t BlockStrideQuantB,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `CountN`

```
    float* C,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `cassert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `causes`

```
        if constexpr (HasZeroPoint) {
            // TODO: this block causes near 30% of the computation.
            bool is_lower = (QuantBZeroPoint...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `column`

```

        // Load 4 B column vectors (quantized to int4 blobs)
        __m128i bvi[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `columns`

```

        // move to next `NCols` columns

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `computation`

```
        if constexpr (HasZeroPoint) {
            // TODO: this block causes near 30% of the computation.
            bool is_lower = (QuantBZeroPoint...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `const`

```
    size_t BlkLen,
    const std::byte* QuantA,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `constexpr`

```
{
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `conversion`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## D

### `DotQuadFunctionType`

```

using DotQuadFunctionType = __m256 (*)(
    const __m256i, const __m256i, const __m256i, const __m256i
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `dot_quad`

```

template <bool HasZeroPoint, DotQuadFunctionType dot_quad>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `dst`

```
            // Load B column vectors (quantized to int4 blobs)
            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
            __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## E

### `Extract`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `eight`

```
        } else {
            const __m256i eight = _mm256_set1_epi16(8);
            UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `elements`

```
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `else`

```
            });
        } else {
            const __m256i eight = _mm256_set1_epi16(8);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `expand`

```

        // expand 4b into byte array
        __m256i bv_epi16[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## F

### `FoldAccumulators`

```
    if constexpr (NCols == 4) {
        __m128 acc_x = FoldAccumulators(acc[0], acc[1], acc[2], acc[3]);
        if (BiasPtr != nullptr) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `factor`

```
            // TODO: this block causes near 30% of the computation.
            // The solution proposed by @yufenglee is to factor out scaleB * zp
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `false`

```
            accumulator(av_0_epi8, reinterpret_cast<const __m128i*>(QuantBDataPtr), low_mask, zero, QuantBZeroPointPtr, true, scale_00, acc0);
       ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `float`

```
    const std::byte* QuantBData,
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `following`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `for`

```

    for (size_t k = 0; k < CountK; k += BlkLen) {
        const float a_scale = Q8BlkScale(ablob);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `from`

```

        // Subtract zero-point from the integers
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `function`

```

// TODO: is this able to be inlined if DotQuadFunctionType is a function pointer?
template <bool HasZeroPoint, DotQuadFunctionType dot_quad>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## H

### `HasZeroPoint`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Horizontally`

```
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `half`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `high`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `hsum_float_8`

```

        *SumPtr = hsum_float_8(acc0);
        if (BiasPtr) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## I

### `implementation`

```
{
    // port from neon implementation
    constexpr size_t BlkBitWidth = 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `include`

```
#pragma once
#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `increment`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `increments`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `index`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `inlined`

```

// TODO: is this able to be inlined if DotQuadFunctionType is a function pointer?
template <bool HasZeroPoint, DotQuadFunctionType dot_quad>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `instead`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `int4`

```

        // Load 4 B column vectors (quantized to int4 blobs)
        __m128i bvi[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `int64_t`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `int8_t`

```

        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `integers`

```

        // Subtract zero-point from the integers
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `into`

```

        // expand 4b into byte array
        __m256i bv_epi16[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `is_lower`

```
            // TODO: this block causes near 30% of the computation.
            bool is_lower = (QuantBZeroPointIdx & 1) == 0;
            std::byte z...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## K

### `k_blks_remaining`

```

        size_t k_blks_remaining = BlockCountK;
        for (; k_blks_remaining > 1; k_blks_remaining -= 2) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## L

### `Load`

```

        // Load A row vector
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `left`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `less`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `load`

```
        UnrolledLoop<NCols>([&](size_t i) {
            bvi[i] = _mm_loadl_epi64((__m128i const*)bptr[i]);
            bptr[i] += SubBlkStep;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `low_mask`

```
    constexpr size_t SubBlkLen = 16;
    const __m128i low_mask = _mm_set1_epi8(0xF);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `lower`

```
        UnrolledLoop<NCols>([&](size_t i) {
            const __m128i lower = _mm_and_si128(bvi[i], low_mask);
            const __m128i upper = _mm_b...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## M

### `MLAS_FORCEINLINE`

```
template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Manual`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `MlasQNBitBlkDataSizeInBytes`

```
    constexpr size_t BlkBitWidth = 4;
    constexpr size_t SubBlkStep = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, SubBlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `MlasQNBitZeroPointsForBlksSizeInBytes`

```
    const size_t StrideQuantBScale = BlockCountK;
    const size_t StrideQuantBZeroPoint = MlasQNBitZeroPointsForBlksSizeInBytes<BlkBitWidth4>(BlockCo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `make`

```
{
    // TODO: make it work with all BlkLens
    assert(BlkLen >= 64);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `maybe_unused`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `min`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        size_t ck = std::min(CountK - k, BlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `move`

```

        // move to next `NCols` columns

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `mul_sum_s8_quads_float_avx2`

```
            __m256 sum_ps = dot_quad(bv_lo_epi8, bv_hi_epi8, a_byte_lo, a_byte_hi);
            //__m256 sum_ps = mul_sum_s8_quads_float_avx2(bv_lo_ep...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## N

### `NCols`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `NCols4`

```
{
    constexpr size_t NCols4 = 4;
    constexpr size_t BlkBitWidth4 = 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `nblk`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `near`

```
        if constexpr (HasZeroPoint) {
            // TODO: this block causes near 30% of the computation.
            bool is_lower = (QuantBZeroPoint...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `neon`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `next`

```

        // move to next `NCols` columns

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `not`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `nullptr`

```
        __m128 acc_x = FoldAccumulators(acc[0], acc[1], acc[2], acc[3]);
        if (BiasPtr != nullptr) {
            acc_x = _mm_add_ps(acc_x, _mm_l...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## O

### `offset`

```

        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `once`

```
#pragma once
#include <algorithm>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `only`

```
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPoi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `out`

```
            // TODO: this block causes near 30% of the computation.
            // The solution proposed by @yufenglee is to factor out scaleB * zp
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `over`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## P

### `packing`

```
            // The solution proposed by @yufenglee is to factor out scaleB * zp
            // while packing A. Will do this in next PR.
            b...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `point`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `pointer`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `pointers`

```

            // increment block pointers
            QuantAPtr += Q8BlkSize(BlkLen) * 2;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `port`

```
{
    // port from neon implementation
    constexpr size_t BlkBitWidth = 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `pragma`

```
#pragma once
#include <algorithm>
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `prod_8_epi32`

```
        UnrolledLoop<NCols>([&](size_t i) {
            __m256i prod_8_epi32 = _mm256_madd_epi16(bv_epi16[i], av_epi16);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `prod_8_ps`

```

            const __m256 prod_8_ps = _mm256_cvtepi32_ps(prod_8_epi32);
            acc[i] = _mm256_fmadd_ps(_mm256_set1_ps(scale_v[i]), prod_8_ps, ac...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `proposed`

```
            // TODO: this block causes near 30% of the computation.
            // The solution proposed by @yufenglee is to factor out scaleB * zp
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## Q

### `Q8BlkData`

```
            // load A:
            const __m256i av_0_epi8 = _mm256_loadu_si256((const __m256i*)Q8BlkData(QuantABlk0));
            const __m256i av_1...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Q8BlkScale`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        const float a_scale = Q8BlkScale(ablob);
        ablob += sizeof(float);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Q8BlkSize`

```
            const std::byte* QuantABlk0 = QuantAPtr;
            const std::byte* QuantABlk1 = QuantABlk0 + Q8BlkSize(BlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantA`

```
    size_t BlkLen,
    const std::byte* QuantA,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantABlk0`

```
        for (; k_blks_remaining > 1; k_blks_remaining -= 2) {
            const std::byte* QuantABlk0 = QuantAPtr;
            const std::byte* QuantA...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantABlk1`

```
            const std::byte* QuantABlk0 = QuantAPtr;
            const std::byte* QuantABlk1 = QuantABlk0 + Q8BlkSize(BlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantAPtr`

```
    while (nblk >= 0) {
        const std::byte* QuantAPtr = QuantA;
        const std::byte* QuantBDataPtr = QuantBDataColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantARowPtr`

```
    size_t BlkLen,
    const std::byte* QuantARowPtr,
    const std::byte* QuantBDataColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBData`

```
    const std::byte* QuantA,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBDataColPtr`

```
    const std::byte* QuantARowPtr,
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBDataPtr`

```
        const std::byte* QuantAPtr = QuantA;
        const std::byte* QuantBDataPtr = QuantBDataColPtr;
        const float* QuantBScalePtr = QuantBSc...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBScale`

```
    const std::byte* QuantBData,
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBScaleColPtr`

```
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBScalePtr`

```
        const std::byte* QuantBDataPtr = QuantBDataColPtr;
        const float* QuantBScalePtr = QuantBScaleColPtr;
        const std::byte* QuantBZer...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
    float* C,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBZeroPointColPtr`

```
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
    float* SumPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBZeroPointIdx`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `QuantBZeroPointPtr`

```
        const float* QuantBScalePtr = QuantBScaleColPtr;
        const std::byte* QuantBZeroPointPtr = QuantBZeroPointColPtr;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `quantized`

```

        // Load 4 B column vectors (quantized to int4 blobs)
        __m128i bvi[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## R

### `ready`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `reinterpret_cast`

```
            const float& scale_01 = scale_a1 * QuantBScalePtr[1];
            accumulator(av_0_epi8, reinterpret_cast<const __m128i*>(QuantBDataPtr), ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `resulting`

```
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `row`

```

        // Load A row vector
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## S

### `SQ4BitGemmM1Kernel_BlkLen16_CompInt8_Impl`

```
void
SQ4BitGemmM1Kernel_BlkLen16_CompInt8_Impl(
    const std::byte* QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl`

```
void
SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl(
    const std::byte* QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl`

```
void
SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_avx2`

```
void
SQ4BitGemmM1Kernel_CompInt8_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `StrideQuantBData`

```
    size_t CountK,
    size_t StrideQuantBData,
    size_t StrideQuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `StrideQuantBScale`

```
    size_t StrideQuantBData,
    size_t StrideQuantBScale,
    size_t StrideQuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `StrideQuantBZeroPoint`

```
    size_t StrideQuantBScale,
    size_t StrideQuantBZeroPoint,
    const float* BiasPtr
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `SubBlkLen`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `SubBlkLen64`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen64_NCols4(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `SubBlkStep`

```
    constexpr size_t BlkBitWidth = 4;
    constexpr size_t SubBlkStep = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, SubBlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Subtract`

```

        // Subtract zero-point from the integers
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `SumPtr`

```
    const std::byte* QuantBZeroPointColPtr,
    float* SumPtr,
    size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `Suppress`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_00`

```
            // Col0
            const float& scale_00 = scale_a0 * QuantBScalePtr[0];
            const float& scale_01 = scale_a1 * QuantBScalePtr[1]...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_01`

```
            const float& scale_00 = scale_a0 * QuantBScalePtr[0];
            const float& scale_01 = scale_a1 * QuantBScalePtr[1];
            accumu...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_10`

```
            // Col1
            const float& scale_10 = scale_a0 * (QuantBScalePtr + StrideQuantBScale)[0];
            const float& scale_11 = scale_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_11`

```
            const float& scale_10 = scale_a0 * (QuantBScalePtr + StrideQuantBScale)[0];
            const float& scale_11 = scale_a1 * (QuantBScalePtr...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_20`

```
            // Col2
            const float& scale_20 = scale_a0 * (QuantBScalePtr + 2 * StrideQuantBScale)[0];
            const float& scale_21 = sc...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_21`

```
            const float& scale_20 = scale_a0 * (QuantBScalePtr + 2 * StrideQuantBScale)[0];
            const float& scale_21 = scale_a1 * (QuantBScal...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_30`

```
            // Col3
            const float& scale_30 = scale_a0 * (QuantBScalePtr + 3 * StrideQuantBScale)[0];
            const float& scale_31 = sc...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_31`

```
            const float& scale_30 = scale_a0 * (QuantBScalePtr + 3 * StrideQuantBScale)[0];
            const float& scale_31 = scale_a1 * (QuantBScal...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_a0`

```

            const float& scale_a0 = Q8BlkScale(QuantABlk0);
            const float& scale_a1 = Q8BlkScale(QuantABlk1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_a1`

```
            const float& scale_a0 = Q8BlkScale(QuantABlk0);
            const float& scale_a1 = Q8BlkScale(QuantABlk1);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_v`

```

        float scale_v[NCols];
        UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_v0`

```
        float
            scale_v0 = (*(blk_scale_ptr + StrideQuantBScale * 0)) * a_scale,
            scale_v1 = (*(blk_scale_ptr + StrideQuantBScale...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_v1`

```
            scale_v0 = (*(blk_scale_ptr + StrideQuantBScale * 0)) * a_scale,
            scale_v1 = (*(blk_scale_ptr + StrideQuantBScale * 1)) * a_sca...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_v2`

```
            scale_v1 = (*(blk_scale_ptr + StrideQuantBScale * 1)) * a_scale,
            scale_v2 = (*(blk_scale_ptr + StrideQuantBScale * 2)) * a_sca...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `scale_v3`

```
            scale_v2 = (*(blk_scale_ptr + StrideQuantBScale * 2)) * a_scale,
            scale_v3 = (*(blk_scale_ptr + StrideQuantBScale * 3)) * a_sca...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `size_t`

```
SQ4BitGemmM1Kernel_CompInt8_avx2(
    size_t BlkLen,
    const std::byte* QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `sizeof`

```
        const float a_scale = Q8BlkScale(ablob);
        ablob += sizeof(float);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `solution`

```
            // TODO: this block causes near 30% of the computation.
            // The solution proposed by @yufenglee is to factor out scaleB * zp
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `sqnbitgemm`

```

#include "sqnbitgemm.h"
#include "sqnbitgemm_kernel_avx_common.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `sqnbitgemm_kernel_avx_common`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_q8_block.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `sqnbitgemm_q8_block`

```
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_q8_block.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `static_cast`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `std`

```
    size_t BlkLen,
    const std::byte* QuantA,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `sum_ps`

```
            bv1_32_epi8 = _mm256_sub_epi8(bv1_32_epi8, zp_epi8);
            __m256 sum_ps = dot_quad(bv0_32_epi8, bv1_32_epi8, av0_32_epi8, av1_32_ep...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## T

### `TODO`

```
{
    // TODO: make it work with all BlkLens
    assert(BlkLen >= 64);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `The`

```
            // TODO: this block causes near 30% of the computation.
            // The solution proposed by @yufenglee is to factor out scaleB * zp
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `template`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `than`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `the`

```

        // Subtract zero-point from the integers
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `this`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `to_integer`

```
                                         : (zp_packed & std::byte{0x0F});
                offset[i] = std::to_integer<uint8_t>(zp);
            });
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `together`

```

            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `track`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `true`

```
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPoi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `two`

```

            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## U

### `UnrolledLoop`

```
    __m256 acc[NCols];
    UnrolledLoop<NCols>([&](size_t i) {
        acc[i] = _mm256_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `uint8_t`

```

        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `unpack`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `unused`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `upper`

```
            const __m128i lower = _mm_and_si128(bvi[i], low_mask);
            const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi[...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `used`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `using`

```

using DotQuadFunctionType = __m256 (*)(
    const __m256i, const __m256i, const __m256i, const __m256i
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `utility`

```
#include <cassert>
#include <utility>

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## V

### `v30`

```
            // Load B column vectors (quantized to int4 blobs)
            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
            __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `v31`

```
            // Load B column vectors (quantized to int4 blobs)
            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
            __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `v32`

```
            // Load B column vectors (quantized to int4 blobs)
            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
            __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `v33`

```
            // Load B column vectors (quantized to int4 blobs)
            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
            __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `v62`

```
            // Load B column vectors (quantized to int4 blobs)
            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
            __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `v63`

```
            // Load B column vectors (quantized to int4 blobs)
            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
            __m256i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `variable`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `vector`

```

        // Load A row vector
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `vectors`

```

        // Load 4 B column vectors (quantized to int4 blobs)
        __m128i bvi[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `vhigh`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `vlow`

```
        UnrolledLoop<NCols>([&](size_t i) {
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `void`

```

void
SQ4BitGemmM1Kernel_CompInt8_avx2(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `vsum`

```
            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## W

### `Will`

```
            // The solution proposed by @yufenglee is to factor out scaleB * zp
            // while packing A. Will do this in next PR.
            b...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `warnings`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `while`

```

    while (nblk >= 0) {
        ComputeDotProducts_BlkBitWidth4_CompInt8_SubBlkLen16<NCols4, HasZeroPoint>(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `with`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `work`

```
{
    // TODO: make it work with all BlkLens
    assert(BlkLen >= 64);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## Y

### `yet`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `yufenglee`

```
            // TODO: this block causes near 30% of the computation.
            // The solution proposed by @yufenglee is to factor out scaleB * zp
  ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## Z

### `zero`

```
    UnrolledLoop<NCols>([&](size_t i) {
        acc[i] = _mm256_setzero_ps();
    });
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `zp0`

```

        uint8_t zp0, zp1, zp2, zp3;
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `zp1`

```

        uint8_t zp0, zp1, zp2, zp3;
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `zp2`

```

        uint8_t zp0, zp1, zp2, zp3;
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `zp3`

```

        uint8_t zp0, zp1, zp2, zp3;
        if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `zp_epi8`

```
            __m256i bv1_32_epi8 = _mm256_and_si256(_mm256_srli_epi16(bv, 4), low_mask);
            __m256i zp_epi8 = _mm256_set1_epi8(zp0);
         ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `zp_packed`

```
            UnrolledLoop<NCols>([&](size_t i) {
                const std::byte zp_packed =
                    QuantBZeroPointColPtr[i * StrideQuantB...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


## _

### `__m128i`

```
    constexpr size_t SubBlkLen = 16;
    const __m128i low_mask = _mm_set1_epi8(0xF);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `__m256`

```

    __m256 acc[NCols];
    UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `__m256i`

```
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
        __m256i av_epi16 = _mm256_cvtepi8_epi16(av_epi8);
        ablob += Blk...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_and_si256`

```
            bptr0 += SubBlkStep;
            __m256i bv0_32_epi8 = _mm256_and_si256(bv, low_mask);
            __m256i bv1_32_epi8 = _mm256_and_si256(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_castps256_ps128`

```
        UnrolledLoop<NCols>([&](size_t i) {
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_cvtepi32_ps`

```

            const __m256 prod_8_ps = _mm256_cvtepi32_ps(prod_8_epi32);
            acc[i] = _mm256_fmadd_ps(_mm256_set1_ps(scale_v[i]), prod_8_ps, ac...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_cvtepi8_epi16`

```
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
        __m256i av_epi16 = _mm256_cvtepi8_epi16(av_epi8);
        ablob += Blk...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_extractf128_ps`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_fmadd_ps`

```
            const __m256 prod_8_ps = _mm256_cvtepi32_ps(prod_8_epi32);
            acc[i] = _mm256_fmadd_ps(_mm256_set1_ps(scale_v[i]), prod_8_ps, acc...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_loadu_si256`

```
            // load A:
            const __m256i av_0_epi8 = _mm256_loadu_si256((const __m256i*)Q8BlkData(QuantABlk0));
            const __m256i av_1...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_madd_epi16`

```
        UnrolledLoop<NCols>([&](size_t i) {
            __m256i prod_8_epi32 = _mm256_madd_epi16(bv_epi16[i], av_epi16);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_set1_epi16`

```
            UnrolledLoop<NCols>([&](size_t i) {
                bv_epi16[i] = _mm256_sub_epi16(bv_epi16[i], _mm256_set1_epi16(offset[i]));
           ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_set1_epi8`

```
    // const __m256i zero = _mm256_setzero_si256();
    const __m256i low_mask = _mm256_set1_epi8(0xF);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_set1_ps`

```
            const __m256 prod_8_ps = _mm256_cvtepi32_ps(prod_8_epi32);
            acc[i] = _mm256_fmadd_ps(_mm256_set1_ps(scale_v[i]), prod_8_ps, acc...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_setzero_ps`

```
    UnrolledLoop<NCols>([&](size_t i) {
        acc[i] = _mm256_setzero_ps();
    });
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_setzero_si256`

```

    const __m256i zero = _mm256_setzero_si256();
    const __m128i low_mask = _mm_set1_epi8(0xF);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_srli_epi16`

```
            __m256i bv0_32_epi8 = _mm256_and_si256(bv, low_mask);
            __m256i bv1_32_epi8 = _mm256_and_si256(_mm256_srli_epi16(bv, 4), low_mas...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_sub_epi16`

```
            UnrolledLoop<NCols>([&](size_t i) {
                bv_epi16[i] = _mm256_sub_epi16(bv_epi16[i], _mm256_set1_epi16(offset[i]));
           ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm256_sub_epi8`

```
            __m256i zp_epi8 = _mm256_set1_epi8(zp0);
            bv0_32_epi8 = _mm256_sub_epi8(bv0_32_epi8, zp_epi8);
            bv1_32_epi8 = _mm256...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_add_epi8`

```
            const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi[i], 4), low_mask), 8);
            bv_epi16[i] = _mm256_cvtepi8_epi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_add_ps`

```
        if (BiasPtr != nullptr) {
            acc_x = _mm_add_ps(acc_x, _mm_loadu_ps(BiasPtr));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_and_si128`

```
        UnrolledLoop<NCols>([&](size_t i) {
            const __m128i lower = _mm_and_si128(bvi[i], low_mask);
            const __m128i upper = _mm_b...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_bslli_si128`

```
            const __m128i lower = _mm_and_si128(bvi[i], low_mask);
            const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi[...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_hadd_ps`

```
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm_hadd_ps(vsum, vsum);
            vsum = _mm_hadd_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_lddqu_si128`

```
        // Load A row vector
        const __m128i av_epi8 = _mm_lddqu_si128((const __m128i*)ablob);
        __m256i av_epi16 = _mm256_cvtepi8_epi16(a...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_loadl_epi64`

```
        UnrolledLoop<NCols>([&](size_t i) {
            bvi[i] = _mm_loadl_epi64((__m128i const*)bptr[i]);
            bptr[i] += SubBlkStep;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_loadu_ps`

```
        if (BiasPtr != nullptr) {
            acc_x = _mm_add_ps(acc_x, _mm_loadu_ps(BiasPtr));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_set1_epi8`

```
    constexpr size_t SubBlkLen = 16;
    const __m128i low_mask = _mm_set1_epi8(0xF);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_srli_epi16`

```
            const __m128i lower = _mm_and_si128(bvi[i], low_mask);
            const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi[...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_store_ss`

```

            _mm_store_ss(&SumPtr[i], vsum);
            SumPtr[i] += BiasPtr == nullptr ? 0.0f : BiasPtr[i];
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)

### `_mm_storeu_ps`

```
        }
        _mm_storeu_ps(SumPtr, acc_x);
    } else {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_int8_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
