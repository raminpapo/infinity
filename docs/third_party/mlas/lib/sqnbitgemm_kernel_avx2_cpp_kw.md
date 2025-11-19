# Keywords Index: sqnbitgemm_kernel_avx2.cpp

**Source:** `third_party/mlas/lib/sqnbitgemm_kernel_avx2.cpp`
**Total Keywords:** 406

---


## A

### `ARowPtr`

```
    size_t BlkLen,
    const float* ARowPtr,
    const std::byte* QuantBDataColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Add`

```

            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `abs`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm256_max_ps(maxAbs, _mm256_andnot_ps(signBit, v0));
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `acc`

```
        } else if (BlkLen == 32) {
            SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl<HasZeroPoint, accumulate_mul_sum_avx2<HasZeroPoint>>(
       ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `acc_x`

```
    if constexpr (NCols == 4) {
        __m128 acc_x = FoldAccumulators(acc[0], acc[1], acc[2], acc[3]);
        if (bias_ptr != nullptr) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `accumulate_mul_sum_avx2`

```
        } else if (BlkLen == 32) {
            SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl<HasZeroPoint, accumulate_mul_sum_avx2<HasZeroPoint>>(
       ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `add`

```
                    const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi, 4), low_mask), 8);
                    __m128i weight_16_e...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `algorithm`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `all`

```
                            // at the end of subblk loop, increment b_data_ptr by 2 * subblk_data_size_in_bytes if subblk % 2 == 1
                   ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `and`

```
                    __m128i bvi = _mm_loadl_epi64((__m128i const*)(b_data_ptr + col_ * b_data_col_stride_in_bytes));
                    const __m128i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `any`

```
                // TODO: avoid _mm_set1_epi8
                //__m128i lower_mask_epi8 = _mm_cmpeq_epi16(bvi4, bvi4); // can use any __m128i
         ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `are`

```
                            // at the end of subblk loop, increment b_data_ptr by 2 * subblk_data_size_in_bytes if subblk % 2 == 1
                   ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `assert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `av0_8_ps`

```
            int n_to_read = std::min(kklen, 8);
            __m256 av0_8_ps = load_float_n_avx2(ARowPtr + k + kk, n_to_read);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `av1_8_ps`

```
            n_to_read = std::min(kklen - 8, 8);
            __m256 av1_8_ps = load_float_n_avx2(ARowPtr + k + kk + 8, n_to_read);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `av2_8_ps`

```
            n_to_read = std::min(kklen - 16, 8);
            __m256 av2_8_ps = load_float_n_avx2(ARowPtr + k + kk + 16, n_to_read);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `av3_8_ps`

```
            n_to_read = std::min(kklen - 24, 8);
            __m256 av3_8_ps = load_float_n_avx2(ARowPtr + k + kk + 24, n_to_read);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `av_hi`

```
            n_to_read = std::min(kklen - 8, 8);
            __m256 av_hi = load_float_n_avx2(ARowPtr + k + kk + 8, n_to_read);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `av_lo`

```
            int n_to_read = std::min(kklen, 8);
            __m256 av_lo = load_float_n_avx2(ARowPtr + k + kk, n_to_read);
            n_to_read = std...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `avoid`

```

                // TODO: avoid _mm_set1_epi8
                //__m128i lower_mask_epi8 = _mm_cmpeq_epi16(bvi4, bvi4); // can use any __m128i
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `avx2`

```

    sqnbitgemm_kernel_avx2.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## B

### `Bias`

```
    size_t BlockStrideQuantB,
    const float* Bias
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `BiasPtr`

```

    const float* BiasPtr = Bias;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `BlkBitWidth4`

```
    constexpr size_t BlkLen16 = 16;
    constexpr size_t BlkBitWidth4 = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `BlkLen`

```
MLAS_FORCEINLINE void
Q4BitBlkDequantBForSgemmBlkLen16_CompFp32_avx2(
    float* FpData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `BlkLen16`

```
MLAS_FORCEINLINE void
Q4BitBlkDequantBForSgemmBlkLen16_CompFp32_avx2(
    float* FpData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `BlockCountK`

```
    const size_t CountK,
    const size_t BlockCountK
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `BlockStrideQuantB`

```
    const size_t CountK,
    const size_t BlockStrideQuantB
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `b_blk_data_col_ptr`

```

        std::byte* b_blk_data_col_ptr[NCols];
        UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `b_blk_data_ptr`

```

    const std::byte* b_blk_data_ptr = QuantBDataColPtr;
    const float* s = QuantBScaleColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `b_data_col_stride_in_bytes`

```
    constexpr size_t blk_data_size_in_bytes = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t b_data_col_stride_in_bytes = Block...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `b_data_ptr`

```
            }
            const std::byte* b_data_ptr = QuantBData + col * b_data_col_stride_in_bytes + k * blk_data_size_in_bytes;
            const ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bias_ptr`

```
    size_t StrideQuantBZeroPoint,
    const float* bias_ptr
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bit`

```

    sqnbitgemm_kernel_avx2.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bits`

```
                // SubBlkLen = 32: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                // Load B col vectors. get SubBlkLen(16) 4 bits qua...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `blk_data_size_in_bytes`

```

    constexpr size_t blk_data_size_in_bytes = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t b_data_col_stride_in_bytes = Bloc...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `blks`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `blob`

```
    const __m256 signBit = _mm256_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(QuantA);
    for (size_t k = 0; k < CountK; k += BlkLen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `block`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm256_max_ps(maxAbs, _mm256_andnot_ps(signBit, v0));
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bool`

```
    // TODO: constexpr use temaplte parameter
    /*constexpr*/ const bool HasZeroPoint = QuantBZeroPoint != nullptr;
    const size_t zp_col_stride_i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv0_16_epi16`

```
                // Convert to 16 float32
                const __m256i bv0_16_epi16 = _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bv_32_epi8, 0));
 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv0_8_ps`

```

                __m256 bv0_8_ps =
                    _mm256_cvtepi32_ps(_mm256_cvtepi16_epi32(_mm256_extracti128_si256(bv0_16_epi16, 0)));
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv1_16_epi16`

```
                const __m256i bv0_16_epi16 = _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bv_32_epi8, 0));
                const __m256i bv1_16_epi16...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv1_8_ps`

```
                    _mm256_cvtepi32_ps(_mm256_cvtepi16_epi32(_mm256_extracti128_si256(bv0_16_epi16, 0)));
                __m256 bv1_8_ps =
          ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv2_8_ps`

```
                    _mm256_cvtepi32_ps(_mm256_cvtepi16_epi32(_mm256_extracti128_si256(bv0_16_epi16, 1)));
                __m256 bv2_8_ps =
          ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv3_8_ps`

```
                    _mm256_cvtepi32_ps(_mm256_cvtepi16_epi32(_mm256_extracti128_si256(bv1_16_epi16, 0)));
                __m256 bv3_8_ps =
          ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv_32_epi8`

```
                // Load B col vectors. get SubBlkLen32 4b quantized weights from each column
                __m256i bv_32_epi8;
                if co...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv_epi16`

```
                const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4, 4), lower_mask_epi8), 8);
                __m256i bv_epi16 = ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv_hi`

```
                const __m128i bv_lo = _mm256_extractf128_si256(bv_epi16, 0);
                const __m128i bv_hi = _mm256_extractf128_si256(bv_epi16, ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bv_lo`

```
                // Convert to 16 epi16 to 16 float32
                const __m128i bv_lo = _mm256_extractf128_si256(bv_epi16, 0);
                cons...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bvf_hi`

```
                __m256 bvf_lo = _mm256_cvtepi32_ps(_mm256_cvtepi16_epi32(bv_lo));
                __m256 bvf_hi = _mm256_cvtepi32_ps(_mm256_cvtepi16_e...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bvf_lo`

```

                __m256 bvf_lo = _mm256_cvtepi32_ps(_mm256_cvtepi16_epi32(bv_lo));
                __m256 bvf_hi = _mm256_cvtepi32_ps(_mm256_cvtepi16_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bvi`

```
                    // dst: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |
                    __m128i bvi = _mm_loadl_epi64((__m12...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `bvi4`

```
                // Load B col vectors. get SubBlkLen(16) 4 bits quantized features from each column
                __m128i bvi4 = _mm_loadl_epi64((__...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `byte`

```
    float* FpData,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## C

### `CRowPtr`

```
    const float* ARowPtr = A;
    float* CRowPtr = C;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Compute`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkLen16_CompFp32_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `ComputeDotProducts_BlkLen16_CompFp32_avx2`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkLen16_CompFp32_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `ComputeDotProducts_BlkLen32Plus_CompFp32_avx2`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkLen32Plus_CompFp32_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Convert`

```

                // Convert to 16 epi16 to 16 float32
                const __m128i bv_lo = _mm256_extractf128_si256(bv_epi16, 0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `CountK`

```
    const size_t CountN,
    const size_t CountK,
    const size_t BlockCountK
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `CountN`

```
    const std::byte* QuantBZeroPoint,
    const size_t CountN,
    const size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `can`

```
                // TODO: avoid _mm_set1_epi8
                //__m128i lower_mask_epi8 = _mm_cmpeq_epi16(bvi4, bvi4); // can use any __m128i
         ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `cassert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `col`

```
    constexpr size_t blk_data_size_in_bytes = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t b_data_col_stride_in_bytes = Block...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `col_`

```
    constexpr size_t blk_data_size_in_bytes = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t b_data_col_stride_in_bytes = Block...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `cols`

```
    for (size_t col = 0; col < CountN; col += NCols8) {
        const int cols = std::min((int)NCols8, (int)CountN - (int)col);
        for (size_t k ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `column`

```

    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  /...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `columns`

```

    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  /...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `const`

```
__m256
load_float_n_avx2(const float* data, int n)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `constexpr`

```
{
    constexpr size_t BlkLen16 = 16;
    constexpr size_t BlkBitWidth4 = 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `conversion`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `convert_2_ps_to_epi8`

```
MLAS_FORCEINLINE __m128i
convert_2_ps_to_epi8(__m256 v0, __m256 v1)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `count`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `count_half_4`

```

    [[maybe_unused]] int count_half_4 = 0;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `cpp`

```

    sqnbitgemm_kernel_avx2.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `current`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## D

### `data`

```
__m256
load_float_n_avx2(const float* data, int n)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `definition`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `dequantized`

```
                            // at the end of subblk loop, increment b_data_ptr by 2 * subblk_data_size_in_bytes if subblk % 2 == 1
                   ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `dispatch`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `dot_quad_avx2`

```
        } else {
            SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl<HasZeroPoint, dot_quad_avx2>(
                BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `dst`

```
            const size_t tile_count = col / GemmFloatKernelWidth16;
            float* dst_ptr = FpData + (tile_count * CountK + k * BlkLen16) * GemmF...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `dst_ptr`

```
            const size_t tile_count = col / GemmFloatKernelWidth16;
            float* dst_ptr = FpData + (tile_count * CountK + k * BlkLen16) * GemmF...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## E

### `Extract`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `each`

```
                // SubBlkLen = 32: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                // Load B col vectors. get SubBlkLen(16) 4 bits qua...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `eight`

```

            __m256i weight_16_epi16[NCols8];
            __m256 scale_8_ps[NCols8];
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `elements`

```
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `else`

```
                        weight_16_epi8 = _mm_sub_epi8(weight_16_epi8, _mm_set1_epi8(zp));
                    } else {
                        const _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `end`

```
                            // load 64 weights at once, parse to get v0 - v31 if subblk % 2 == 0, otherwise get v32 - v63
                            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `epi16`

```

            __m256i weight_16_epi16[NCols8];
            __m256 scale_8_ps[NCols8];
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## F

### `FoldAccumulators`

```
    if constexpr (NCols == 4) {
        __m128 acc_x = FoldAccumulators(acc[0], acc[1], acc[2], acc[3]);
        if (bias_ptr != nullptr) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `FpData`

```
Q4BitBlkDequantBForSgemmBlkLen16_CompFp32_avx2(
    float* FpData,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `false`

```
    } else if (BlkLen == 32) {
        Q4BitBlkDequantBForSgemmBlkLen32AndMore_CompFp32_avx2<false>(
            BlkLen, FpData, QuantBData, QuantBSca...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `features`

```
                // SubBlkLen = 32: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                // Load B col vectors. get SubBlkLen(16) 4 bits qua...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `float`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `float32`

```

                // Convert to 16 epi16 to 16 float32
                const __m128i bv_lo = _mm256_extractf128_si256(bv_epi16, 0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `float8`

```

            // Load 4 float8 from A
            int n_to_read = std::min(kklen, 8);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `floats`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `flow`

```

// TODO: flow MlasQ4GemmKernelBlkLen16Avx512f to improve perf
template <bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `following`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `for`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `from`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## G

### `GemmFloatKernel`

```
    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  //...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `GemmFloatKernelWidth16`

```
    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  //...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `get`

```
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                            // load 64 weights at once, parse to g...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## H

### `HasZeroPoint`

```
    // TODO: constexpr use temaplte parameter
    /*constexpr*/ const bool HasZeroPoint = QuantBZeroPoint != nullptr;
    const size_t zp_col_stride_i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Horizontally`

```
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `half`

```
            if (col % GemmFloatKernelWidth16 >= NCols8) {
                // for the second half to 16 width tile
                dst_ptr += NCols8;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `handle`

```
    for (size_t col = 0; col < CountN; col += NCols8) {
        // TODO: handle last tile with cols < NCols8
        const size_t cols = std::min(NCol...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `high`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## I

### `IsBlkLen64Layout`

```

template <bool IsBlkLen64Layout>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `i_8`

```
                        if (i_of_2 == 0) {
                            __m256i weight_i_8_epi32 = _mm256_cvtepi16_epi32(_mm256_extracti128_si256(weigh...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `i_of_2`

```
            });
            for (int i_of_2 = 0; i_of_2 < 2; i_of_2++) {
                __m256 weight_8_ps[8];
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `i_of_2th`

```

                // next i_of_2th row
                const size_t ij_offset_in_k = i_of_2 * 8 * GemmFloatKernelWidth16;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `i_of_4`

```
                });
                for (int i_of_4 = 0; i_of_4 < 4; i_of_4++) {
                    __m256 weight_8_ps[8];
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `ij_offset_in_k`

```
                // next i_of_2th row
                const size_t ij_offset_in_k = i_of_2 * 8 * GemmFloatKernelWidth16;
                __m256 weight_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `implements`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `improve`

```

// TODO: flow MlasQ4GemmKernelBlkLen16Avx512f to improve perf
template <bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `include`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `increment`

```
                            // load 64 weights at once, parse to get v0 - v31 if subblk % 2 == 0, otherwise get v32 - v63
                            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `increments`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `index`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `instead`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `int`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `int32_t`

```
    }
    static const int32_t mask_buffer[16] = {-1, -1, -1, -1, -1, -1, -1, -1, 0, 0, 0, 0, 0, 0, 0, 0};
    const __m256i load_mask = _mm256_loadu_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `int64_t`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `int8_t`

```
                        std::byte zp_packed = *(zp_ptr + col_ * zp_col_stride_in_bytes);
                        uint8_t zp = std::to_integer<int8_t>(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `integer`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `integers`

```

                // Subtract zero-point from the integers
                if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `inverse_scale`

```

        const float inverse_scale = (maxScalar != 0.0f) ? 127.f / maxScalar : 0.0f;
        const __m256 mul = _mm256_set1_ps(inverse_scale);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `is_lower`

```
            const std::byte* zp_ptr = QuantBZeroPoint + col * zp_col_stride_in_bytes + k / 2;
            bool is_lower = (k % 2) == 0;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `isolate`

```
                // lower_mask_epi8 = _mm_packus_epi16(lower_mask_epi8, lower_mask_epi8);
                __m128i lower_mask_epi8 = _mm_set1_epi8(0x0F)...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## K

### `Kernel`

```
    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  //...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `kernels`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `kklen`

```
        for (size_t kk = 0; kk < ck; kk += SubBlkLen16) {
            int kklen = std::min((int)SubBlkLen16, (int)(ck - kk));

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `klen`

```
        for (size_t kk = 0; kk < ck; kk += SubBlkLen16) {
            int kklen = std::min((int)SubBlkLen16, (int)(ck - kk));

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Load`

```

            // Load A row vectors
            int n_to_read = std::min(kklen, 8);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `last`

```
    for (size_t col = 0; col < CountN; col += NCols8) {
        // TODO: handle last tile with cols < NCols8
        const size_t cols = std::min(NCol...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `left`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `less`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `load`

```
__m256
load_float_n_avx2(const float* data, int n)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `load_float_n_avx2`

```
__m256
load_float_n_avx2(const float* data, int n)
{
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `load_mask`

```
    static const int32_t mask_buffer[16] = {-1, -1, -1, -1, -1, -1, -1, -1, 0, 0, 0, 0, 0, 0, 0, 0};
    const __m256i load_mask = _mm256_loadu_si256(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `loop`

```
                            // load 64 weights at once, parse to get v0 - v31 if subblk % 2 == 0, otherwise get v32 - v63
                            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `low_mask`

```
    constexpr size_t GemmFloatKernelWidth16 = 16;  // mlas GemmFloatKernel requires B with width 16
    const __m128i low_mask = _mm_set1_epi8(0xF);
 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `lower`

```
            const std::byte* zp_ptr = QuantBZeroPoint + col * zp_col_stride_in_bytes + k / 2;
            bool is_lower = (k % 2) == 0;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `lower_mask_epi8`

```
                // TODO: avoid _mm_set1_epi8
                //__m128i lower_mask_epi8 = _mm_cmpeq_epi16(bvi4, bvi4); // can use any __m128i
         ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MLASCALL`

```

void MLASCALL
QuantizeARow_CompInt8_avx2(
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
__m256
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MLAS_SQNBIT_GEMM_DISPATCH`

```
//
const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx2 = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Manual`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Mask`

```
                // lower_mask_epi8 = _mm_packus_epi16(lower_mask_epi8, lower_mask_epi8);
                __m128i lower_mask_epi8 = _mm_set1_epi8(0x0F)...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MlasQ4GemmKernelBlkLen16Avx512f`

```

// TODO: flow MlasQ4GemmKernelBlkLen16Avx512f to improve perf
template <bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MlasQ4GemmKernelBlkLen32PlusAvx512f`

```

// TODO: flow MlasQ4GemmKernelBlkLen32PlusAvx512f to improve perf
template <size_t NCols, bool HasZeroPoint, bool IsBlkLen64Layout>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MlasQ80BlkQuantRow`

```
{
    // port from MlasQ80BlkQuantRow
    assert(BlkLen % 16 == 0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MlasQNBitBlkDataSizeInBytes`

```

    constexpr size_t blk_data_size_in_bytes = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t b_data_col_stride_in_bytes = Bloc...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MlasQNBitZeroPointsForBlksSizeInBytes`

```
    /*constexpr*/ const bool HasZeroPoint = QuantBZeroPoint != nullptr;
    const size_t zp_col_stride_in_bytes = MlasQNBitZeroPointsForBlksSizeInByte...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `MlasSQNBitGemmDispatchAvx2`

```
//
const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx2 = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `mask_buffer`

```
    }
    static const int32_t mask_buffer[16] = {-1, -1, -1, -1, -1, -1, -1, -1, 0, 0, 0, 0, 0, 0, 0, 0};
    const __m256i load_mask = _mm256_loadu_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `matrix`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `max`

```

        __m256 maxAbs = _mm256_setzero_ps();
        for (size_t kk = 0; kk < step; kk += 8) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `max4`

```

        __m128 max4 = _mm_max_ps(_mm256_extractf128_ps(maxAbs, 1), _mm256_castps256_ps128(maxAbs));
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `maybe_unused`

```

    [[maybe_unused]] int count_half_4 = 0;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `memset`

```
        if (step < BlkLen) {
            memset(blob + step, 0, BlkLen - step);
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `min`

```
    for (size_t col = 0; col < CountN; col += NCols8) {
        const int cols = std::min((int)NCols8, (int)CountN - (int)col);
        for (size_t k ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `mlas`

```
    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  //...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `module`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `move`

```

        // move to next `NCols` columns

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `mul`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `multiplication`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `multiply`

```

                // multiply by scale
                __m256 scale_ps = _mm256_set1_ps(scale_v[i]);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## N

### `NCols`

```

    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  /...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `NCols4`

```
    constexpr size_t BlkBitWidth4 = 4;
    constexpr size_t NCols4 = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `NCols8`

```

    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  /...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `n_to_read`

```
            // Load A row vectors
            int n_to_read = std::min(kklen, 8);
            __m256 av_lo = load_float_n_avx2(ARowPtr + k + kk, n_to_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `nblk`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `neon`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `next`

```

                // next i_of_2th row
                const size_t ij_offset_in_k = i_of_2 * 8 * GemmFloatKernelWidth16;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `not`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `nullptr`

```
    // TODO: constexpr use temaplte parameter
    /*constexpr*/ const bool HasZeroPoint = QuantBZeroPoint != nullptr;
    const size_t zp_col_stride_i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## O

### `offset`

```
                // next i_of_2th row
                const size_t ij_offset_in_k = i_of_2 * 8 * GemmFloatKernelWidth16;
                __m256 weight_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `once`

```
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                            // load 64 weights at once, parse to g...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `only`

```
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPoi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `otherwise`

```
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                            // load 64 weights at once, parse to g...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `over`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## P

### `pack`

```
                    if (HasZeroPoint) {
                        std::byte zp_packed = *(zp_ptr + col_ * zp_col_stride_in_bytes);
                     ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `parameter`

```
    const size_t b_data_col_stride_in_bytes = BlockCountK * blk_data_size_in_bytes;
    // TODO: constexpr use temaplte parameter
    /*constexpr*/ co...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `parse`

```
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                            // load 64 weights at once, parse to g...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `perf`

```

// TODO: flow MlasQ4GemmKernelBlkLen16Avx512f to improve perf
template <bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `plus`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `point`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `pointer`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `port`

```
{
    // port from MlasQ80BlkQuantRow
    assert(BlkLen % 16 == 0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `process`

```

    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  /...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `processed`

```
                    // increment b_data_ptr by 2 * SubBlkStep16 if kk % (2 * SubBlkLen32) == 1
                    // so that all v0-63 of the pack ar...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## Q

### `Q4BitBlkDequantBForSgemmBlkLen16_CompFp32_avx2`

```
MLAS_FORCEINLINE void
Q4BitBlkDequantBForSgemmBlkLen16_CompFp32_avx2(
    float* FpData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Q4BitBlkDequantBForSgemmBlkLen32AndMore_CompFp32_avx2`

```
MLAS_FORCEINLINE void
Q4BitBlkDequantBForSgemmBlkLen32AndMore_CompFp32_avx2(
    const size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Q4BitBlkDequantBForSgemm_CompFp32`

```
MLAS_FORCEINLINE void
Q4BitBlkDequantBForSgemm_CompFp32_avx2(
    const size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Q4BitBlkDequantBForSgemm_CompFp32_avx2`

```
MLAS_FORCEINLINE void
Q4BitBlkDequantBForSgemm_CompFp32_avx2(
    const size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantA`

```
    size_t BlkLen,
    const std::byte* QuantA,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantB`

```
    float* FpData,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantBData`

```
    float* FpData,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantBDataColPtr`

```
    const float* ARowPtr,
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantBScale`

```
    const std::byte* QuantBData,
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantBScaleColPtr`

```
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
    const size_t CountN,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantBZeroPointColPtr`

```
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
    float* sum_ptr,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantBZeroPointIdx`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Quantize`

```
void MLASCALL
QuantizeARow_CompInt8_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantizeARow_CompInt8`

```
void MLASCALL
QuantizeARow_CompInt8_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `QuantizeARow_CompInt8_avx2`

```
void MLASCALL
QuantizeARow_CompInt8_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `quantized`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## R

### `ready`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `reinterpret_cast`

```
    const __m256 signBit = _mm256_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(QuantA);
    for (size_t k = 0; k < CountK; k += BlkLen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `requires`

```
    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  //...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `resulting`

```
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `return`

```
    if (n <= 0) {
        return _mm256_setzero_ps();
    }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `row`

```

                // next i_of_2th row
                const size_t ij_offset_in_k = i_of_2 * 8 * GemmFloatKernelWidth16;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `rows`

```
    constexpr size_t GemmFloatKernelWidth16 = 16;  // mlas GemmFloatKernel requires B with width 16
    constexpr size_t SubblkLen32 = 32;            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## S

### `SQ4BitGemmM1Kernel_BlkLen16_CompFp32_avx2`

```
void
SQ4BitGemmM1Kernel_BlkLen16_CompFp32_avx2(
    const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen16_CompInt8_Impl`

```
        if (BlkLen == 16) {
            SQ4BitGemmM1Kernel_BlkLen16_CompInt8_Impl<HasZeroPoint>(
                QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen32Plus_CompFp32_avx2`

```
void
SQ4BitGemmM1Kernel_BlkLen32Plus_CompFp32_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl`

```
        } else if (BlkLen == 32) {
            SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl<HasZeroPoint, accumulate_mul_sum_avx2<HasZeroPoint>>(
       ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl`

```
        } else {
            SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl<HasZeroPoint, dot_quad_avx2>(
                BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompFp32`

```
MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompFp32_avx2`

```
MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8`

```
void
SQ4BitGemmM1Kernel_CompInt8_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_avx2`

```
void
SQ4BitGemmM1Kernel_CompInt8_avx2(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmPackQuantBData`

```

    d.SQ4BitGemmPackQuantBDataSize = SQ4BitGemmPackQuantBDataSize;
    d.SQ4BitGemmPackQuantBData = SQ4BitGemmPackQuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmPackQuantBDataSize`

```

    d.SQ4BitGemmPackQuantBDataSize = SQ4BitGemmPackQuantBDataSize;
    d.SQ4BitGemmPackQuantBData = SQ4BitGemmPackQuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment`

```
    d.SQ4BitGemmPerGemmWorkspaceSize = SQ4BitGemmPerGemmWorkspaceSize;
    d.SQ4BitGemmPerGemmWorkspaceAlignment = SQ4BitGemmPerGemmWorkspaceAlignment...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize`

```

    d.SQ4BitGemmPerGemmWorkspaceSize = SQ4BitGemmPerGemmWorkspaceSize;
    d.SQ4BitGemmPerGemmWorkspaceAlignment = SQ4BitGemmPerGemmWorkspaceAlignmen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `StrideQuantBData`

```
    size_t CountK,
    size_t StrideQuantBData,
    size_t StrideQuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `StrideQuantBScale`

```
    size_t StrideQuantBData,
    size_t StrideQuantBScale,
    size_t StrideQuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `StrideQuantBZeroPoint`

```
    size_t StrideQuantBScale,
    size_t StrideQuantBZeroPoint,
    const float* bias_ptr
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SubBlkLen`

```
    constexpr size_t BlkBitWidth4 = 4;
    constexpr size_t SubBlkLen16 = 16;
    constexpr size_t SubBlkStep8 = MlasQNBitBlkDataSizeInBytes(BlkBitWid...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SubBlkLen16`

```
    constexpr size_t BlkBitWidth4 = 4;
    constexpr size_t SubBlkLen16 = 16;
    constexpr size_t SubBlkStep8 = MlasQNBitBlkDataSizeInBytes(BlkBitWid...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SubBlkLen32`

```
    constexpr size_t BlkBitWidth4 = 4;
    constexpr size_t SubBlkLen32 = 32;
    constexpr size_t SubBlkStep16 = MlasQNBitBlkDataSizeInBytes(BlkBitWi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SubBlkStep16`

```
    constexpr size_t SubBlkLen32 = 32;
    constexpr size_t SubBlkStep16 = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, SubBlkLen32);
    static_assert(S...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SubBlkStep8`

```
    constexpr size_t SubBlkLen16 = 16;
    constexpr size_t SubBlkStep8 = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, SubBlkLen16);
    static_assert(Su...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SubblkLen32`

```
    constexpr size_t GemmFloatKernelWidth16 = 16;  // mlas GemmFloatKernel requires B with width 16
    constexpr size_t SubblkLen32 = 32;            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Subtract`

```

                // Subtract zero-point from the integers
                if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `SumPtr`

```

    float* SumPtr = CRowPtr;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `Suppress`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `scale`

```
            const std::byte* b_data_ptr = QuantBData + col * b_data_col_stride_in_bytes + k * blk_data_size_in_bytes;
            const float* scale_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `scale_8_ps`

```
            __m256i weight_16_epi16[NCols8];
            __m256 scale_8_ps[NCols8];
            UnrolledLoop<NCols8>([&](size_t col_) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `scale_ps`

```
                // multiply by scale
                __m256 scale_ps = _mm256_set1_ps(scale_v[i]);
                bvf_lo = _mm256_mul_ps(bvf_lo, scal...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `scale_ptr`

```
            const std::byte* b_data_ptr = QuantBData + col * b_data_col_stride_in_bytes + k * blk_data_size_in_bytes;
            const float* scale_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `scale_v`

```

        float scale_v[NCols];
        UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `second`

```
            if (col % GemmFloatKernelWidth16 >= NCols8) {
                // for the second half to 16 width tile
                dst_ptr += NCols8;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `size_t`

```
    const std::byte* QuantBZeroPoint,
    const size_t CountN,
    const size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `sizeof`

```
        *reinterpret_cast<float*>(blob) = scale;
        blob += sizeof(float);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `sqnbitgemm`

```

    sqnbitgemm_kernel_avx2.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `sqnbitgemm_kernel_avx2`

```

    sqnbitgemm_kernel_avx2.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_kernel_avx_common_int8.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common_int8`

```
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_kernel_avx_common_int8.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `static`

```
    }
    static const int32_t mask_buffer[16] = {-1, -1, -1, -1, -1, -1, -1, -1, 0, 0, 0, 0, 0, 0, 0, 0};
    const __m256i load_mask = _mm256_loadu_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `static_assert`

```
    constexpr size_t SubBlkStep8 = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, SubBlkLen16);
    static_assert(SubBlkStep8 == 8);  // 16 * 4 / 8

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `static_cast`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols4;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `std`

```
    float* FpData,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `step`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        const size_t step = std::min(BlkLen, CountK - k);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `store`

```
                }
                // transpose and store
                __m256 a0 = _mm256_unpacklo_ps(weight_8_ps[0], weight_8_ps[1]);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `structure`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `subblk`

```
    const size_t blk_data_size_in_bytes = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen);
    const size_t subblk_data_size_in_bytes = MlasQNBitBlk...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `subblk_data_size_in_bytes`

```
    const size_t blk_data_size_in_bytes = MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen);
    const size_t subblk_data_size_in_bytes = MlasQNBitBlk...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `sum_ptr`

```
    const std::byte* QuantBZeroPointColPtr,
    float* sum_ptr,
    size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## T

### `TODO`

```
    const size_t b_data_col_stride_in_bytes = BlockCountK * blk_data_size_in_bytes;
    // TODO: constexpr use temaplte parameter
    /*constexpr*/ co...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `This`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `temaplte`

```
    const size_t b_data_col_stride_in_bytes = BlockCountK * blk_data_size_in_bytes;
    // TODO: constexpr use temaplte parameter
    /*constexpr*/ co...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `template`

```

template <bool IsBlkLen64Layout>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `than`

```

    // left over columns less than `NCols`?
    nblk += NCols4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `that`

```
                            // at the end of subblk loop, increment b_data_ptr by 2 * subblk_data_size_in_bytes if subblk % 2 == 1
                   ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `these`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `this`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `tile`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `tile_count`

```
            // count # of tiles plus blks of the current tile from top
            const size_t tile_count = col / GemmFloatKernelWidth16;
           ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `tiles`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `time`

```

    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  /...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `to_integer`

```
                        std::byte zp_packed = *(zp_ptr + col_ * zp_col_stride_in_bytes);
                        uint8_t zp = std::to_integer<int8_t>(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `together`

```

            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `top`

```
        for (size_t k = 0; k < BlockCountK; k++) {
            // count # of tiles plus blks of the current tile from top
            const size_t til...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `track`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
    // only used if HasZeroPo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `transpose`

```
                }
                // transpose and store
                __m256 a0 = _mm256_unpacklo_ps(weight_8_ps[0], weight_8_ps[1]);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `true`

```
    } else {
        Q4BitBlkDequantBForSgemmBlkLen32AndMore_CompFp32_avx2<true>(
            BlkLen, FpData, QuantBData, QuantBScale, QuantBZeroPoint...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `two`

```

            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## U

### `UnrolledLoop`

```
            __m256 scale_8_ps[NCols8];
            UnrolledLoop<NCols8>([&](size_t col_) {
                if ((int)col_ < cols) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `uint8_t`

```
                        std::byte zp_packed = *(zp_ptr + col_ * zp_col_stride_in_bytes);
                        uint8_t zp = std::to_integer<int8_t>(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `unpack`

```
                // transpose and store
                __m256 a0 = _mm256_unpacklo_ps(weight_8_ps[0], weight_8_ps[1]);
                __m256 a1 = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `unpacked`

```
                const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4, 4), lower_mask_epi8), 8);
                __m256i bv_epi16 = ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `unused`

```

    [[maybe_unused]] int count_half_4 = 0;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `upper`

```
                    const __m128i lower = _mm_and_si128(bvi, low_mask);
                    const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_sr...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `use`

```
    const size_t b_data_col_stride_in_bytes = BlockCountK * blk_data_size_in_bytes;
    // TODO: constexpr use temaplte parameter
    /*constexpr*/ co...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `used`

```

    [[maybe_unused]] int count_half_4 = 0;

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `utility`

```
#include <cassert>
#include <utility>

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## V

### `v0_8_epi16`

```

    __m128i v0_8_epi16 = _mm_packs_epi32(_mm256_extractf128_si256(v0_8_epi32, 0), _mm256_extractf128_si256(v0_8_epi32, 1));
    __m128i v1_8_epi16 = ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v0_8_epi32`

```
{
    __m256i v0_8_epi32 = _mm256_cvtps_epi32(v0);
    __m256i v1_8_epi32 = _mm256_cvtps_epi32(v1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v14`

```
                        } else {
                            // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                            __m12...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v15`

```
                        } else {
                            // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                            __m12...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v16`

```
                        } else {
                            // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                            __m12...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v17`

```
                        } else {
                            // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                            __m12...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v1_8_epi16`

```
    __m128i v0_8_epi16 = _mm_packs_epi32(_mm256_extractf128_si256(v0_8_epi32, 0), _mm256_extractf128_si256(v0_8_epi32, 1));
    __m128i v1_8_epi16 = _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v1_8_epi32`

```
    __m256i v0_8_epi32 = _mm256_cvtps_epi32(v0);
    __m256i v1_8_epi32 = _mm256_cvtps_epi32(v1);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v30`

```
                        if constexpr (IsBlkLen64Layout) {
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v31`

```
                        if constexpr (IsBlkLen64Layout) {
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v32`

```
                        if constexpr (IsBlkLen64Layout) {
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v33`

```
                        if constexpr (IsBlkLen64Layout) {
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v62`

```
                        if constexpr (IsBlkLen64Layout) {
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `v63`

```
                        if constexpr (IsBlkLen64Layout) {
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `variable`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `vector`

```

            // Load A row vectors
            int n_to_read = std::min(kklen, 8);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `vectors`

```

            // Load A row vectors
            int n_to_read = std::min(kklen, 8);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `vhigh`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `vlow`

```
        UnrolledLoop<NCols>([&](size_t i) {
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `void`

```

MLAS_FORCEINLINE void
Q4BitBlkDequantBForSgemmBlkLen16_CompFp32_avx2(
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `vsum`

```
            // Add the two 128-bit vectors together
            __m128 vsum = _mm_add_ps(vlow, vhigh);
            // Horizontally add the elements of...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## W

### `warnings`

```
    if constexpr (!HasZeroPoint) {
        // Suppress unused variable warnings
        (void)QuantBZeroPointColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_16_epi16`

```

            __m256i weight_16_epi16[NCols8];
            __m256 scale_8_ps[NCols8];
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_16_epi8`

```
                    const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi, 4), low_mask), 8);
                    __m128i weight_16_e...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_32_epi8`

```
            for (size_t subblk = 0; subblk < BlkLen / SubblkLen32; subblk++) {
                __m256i weight_32_epi8[NCols8];
                __m256 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_8_ps`

```
            for (int i_of_2 = 0; i_of_2 < 2; i_of_2++) {
                __m256 weight_8_ps[8];
                for (size_t col_ = 0; col_ < 8; col_++...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_i_16_epi16`

```
                            if (i_of_4 == 0) {
                                __m256i weight_i_16_epi16 = _mm256_cvtepi8_epi16(_mm256_extracti128_si2...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_i_8_epi32`

```
                        if (i_of_2 == 0) {
                            __m256i weight_i_8_epi32 = _mm256_cvtepi16_epi32(_mm256_extracti128_si256(weigh...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_i_j_8_epi32`

```
                                __m256i weight_i_16_epi16 = _mm256_cvtepi8_epi16(_mm256_extracti128_si256(weight_32_epi8[col_], 0));
                 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weight_transposed_8_ps`

```
                const size_t ij_offset_in_k = i_of_2 * 8 * GemmFloatKernelWidth16;
                __m256 weight_transposed_8_ps = _mm256_permute2f128...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `weights`

```
                            // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                            // load 64 weights at once, parse to g...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `while`

```

    while (nblk >= 0) {
        ComputeDotProducts_BlkLen16_CompFp32_avx2<NCols4, HasZeroPoint>(
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `width`

```
    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  //...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `with`

```
    constexpr size_t NCols8 = 8;                   // process NCols8 columns of QuantB at a time
    constexpr size_t GemmFloatKernelWidth16 = 16;  //...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## X

### `x64`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx2.

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## Y

### `yet`

```
        [[maybe_unused]] uint8_t offset[NCols];
        // not ready for "Manual conversion to float" in neon yet. following neon to unpack to uint8_t...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## Z

### `zero`

```
    if (n <= 0) {
        return _mm256_setzero_ps();
    }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `zp_col_stride_in_bytes`

```
    /*constexpr*/ const bool HasZeroPoint = QuantBZeroPoint != nullptr;
    const size_t zp_col_stride_in_bytes = MlasQNBitZeroPointsForBlksSizeInByte...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `zp_packed`

```
                    if (HasZeroPoint) {
                        std::byte zp_packed = *(zp_ptr + col_ * zp_col_stride_in_bytes);
                     ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `zp_ptr`

```
            const float* scale_ptr = QuantBScale + col * BlockCountK + k;
            const std::byte* zp_ptr = QuantBZeroPoint + col * zp_col_stride_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


## _

### `__m128i`

```
    constexpr size_t GemmFloatKernelWidth16 = 16;  // mlas GemmFloatKernel requires B with width 16
    const __m128i low_mask = _mm_set1_epi8(0xF);
 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `__m256`

```
MLAS_FORCEINLINE
__m256
load_float_n_avx2(const float* data, int n)
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `__m256i`

```
    static const int32_t mask_buffer[16] = {-1, -1, -1, -1, -1, -1, -1, -1, 0, 0, 0, 0, 0, 0, 0, 0};
    const __m256i load_mask = _mm256_loadu_si256(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_and_si256`

```
                            const __m256i bvi = _mm256_loadu_si256((__m256i const*)(b_data_ptr + col_ * b_data_col_stride_in_bytes));
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_andnot_ps`

```
            // Compute max(abs(e)) for the block
            maxAbs = _mm256_max_ps(maxAbs, _mm256_andnot_ps(signBit, v0));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_castps256_ps128`

```
        UnrolledLoop<NCols>([&](size_t i) {
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_castsi256_si128`

```
                            __m128i bvi = _mm_loadu_si128((__m128i const*)(b_data_ptr + col_ * b_data_col_stride_in_bytes));
                         ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_cvtepi16_epi32`

```
                        if (i_of_2 == 0) {
                            __m256i weight_i_8_epi32 = _mm256_cvtepi16_epi32(_mm256_extracti128_si256(weigh...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_cvtepi32_ps`

```
                            __m256i weight_i_8_epi32 = _mm256_cvtepi16_epi32(_mm256_extracti128_si256(weight_16_epi16[col_], 0));
                    ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_cvtepi8_epi16`

```
                    }
                    weight_16_epi16[col_] = _mm256_cvtepi8_epi16(weight_16_epi8);
                    scale_8_ps[col_] = _mm256_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_cvtps_epi32`

```
{
    __m256i v0_8_epi32 = _mm256_cvtps_epi32(v0);
    __m256i v1_8_epi32 = _mm256_cvtps_epi32(v1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_extractf128_ps`

```
            __m128 vlow = _mm256_castps256_ps128(acc[i]);
            __m128 vhigh = _mm256_extractf128_ps(acc[i], 1);  // Extract high 128 bit

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_extractf128_si256`

```
                // Convert to 16 epi16 to 16 float32
                const __m128i bv_lo = _mm256_extractf128_si256(bv_epi16, 0);
                cons...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_extracti128_si256`

```
                        if (i_of_2 == 0) {
                            __m256i weight_i_8_epi32 = _mm256_cvtepi16_epi32(_mm256_extracti128_si256(weigh...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_fmadd_ps`

```
                // c[m,n] += a[m,k] * b[k,n]
                acc[i] = _mm256_fmadd_ps(bvf_lo, av_lo, acc[i]);
                acc[i] = _mm256_fmadd_ps...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_loadu_si256`

```
    static const int32_t mask_buffer[16] = {-1, -1, -1, -1, -1, -1, -1, -1, 0, 0, 0, 0, 0, 0, 0, 0};
    const __m256i load_mask = _mm256_loadu_si256(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_maskload_ps`

```
    const __m256i load_mask = _mm256_loadu_si256((const __m256i*)(mask_buffer + 8 - n));
    return _mm256_maskload_ps(data, load_mask);
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_max_ps`

```
            // Compute max(abs(e)) for the block
            maxAbs = _mm256_max_ps(maxAbs, _mm256_andnot_ps(signBit, v0));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_mul_ps`

```
                            __m256i weight_i_8_epi32 = _mm256_cvtepi16_epi32(_mm256_extracti128_si256(weight_16_epi16[col_], 0));
                    ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_permute2f128_ps`

```
                const size_t ij_offset_in_k = i_of_2 * 8 * GemmFloatKernelWidth16;
                __m256 weight_transposed_8_ps = _mm256_permute2f128...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_round_ps`

```
            v0 = _mm256_mul_ps(v0, mul);
            v0 = _mm256_round_ps(v0, _MM_ROUND_NEAREST);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_set1_epi16`

```
                    // Subtract zero-point from the integers
                    __m256i zp = _mm256_set1_epi16(offset[i]);
                    bv_epi...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_set1_epi8`

```

    const __m256i low_mask = _mm256_set1_epi8(0xF);
    for (size_t col = 0; col < CountN; col += NCols8) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_set1_ps`

```
                    weight_16_epi16[col_] = _mm256_cvtepi8_epi16(weight_16_epi8);
                    scale_8_ps[col_] = _mm256_set1_ps(*(scale_ptr + ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_set_m128i`

```
                            __m128i upper = _mm_and_si128(_mm_srli_epi16(bvi, 4), _mm256_castsi256_si128(low_mask));
                            weigh...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_setzero_ps`

```
    if (n <= 0) {
        return _mm256_setzero_ps();
    }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_setzero_si256`

```
                } else {
                    weight_16_epi16[col_] = _mm256_setzero_si256();
                    scale_8_ps[col_] = _mm256_setzero_ps(...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_shuffle_ps`

```

                __m256 b0 = _mm256_shuffle_ps(a0, a2, _MM_SHUFFLE(1, 0, 1, 0));
                __m256 b1 = _mm256_shuffle_ps(a0, a2, _MM_SHUFFLE(3, ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_srli_epi16`

```
                            const __m256i bvi = _mm256_loadu_si256((__m256i const*)(b_data_ptr + col_ * b_data_col_stride_in_bytes));
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_storeu_ps`

```
                __m256 weight_transposed_8_ps = _mm256_permute2f128_ps(b0, b4, 0x20);
                _mm256_storeu_ps(dst_ptr + ij_offset_in_k + 0 * ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_sub_epi16`

```
                    __m256i zp = _mm256_set1_epi16(offset[i]);
                    bv_epi16 = _mm256_sub_epi16(bv_epi16, zp);
                } else {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_sub_epi8`

```
                            uint8_t zp = std::to_integer<int8_t>(is_lower ? (zp_packed & std::byte{0x0F}) : (zp_packed >> 4));
                       ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_unpackhi_ps`

```
                __m256 a0 = _mm256_unpacklo_ps(weight_8_ps[0], weight_8_ps[1]);
                __m256 a1 = _mm256_unpackhi_ps(weight_8_ps[0], weight_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm256_unpacklo_ps`

```
                // transpose and store
                __m256 a0 = _mm256_unpacklo_ps(weight_8_ps[0], weight_8_ps[1]);
                __m256 a1 = _mm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_add_epi8`

```
                    const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi, 4), low_mask), 8);
                    __m128i weight_16_e...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_add_ps`

```
        if (bias_ptr != nullptr) {
            acc_x = _mm_add_ps(acc_x, _mm_loadu_ps(bias_ptr));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_and_si128`

```
                    __m128i bvi = _mm_loadl_epi64((__m128i const*)(b_data_ptr + col_ * b_data_col_stride_in_bytes));
                    const __m128i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_bslli_si128`

```
                    const __m128i lower = _mm_and_si128(bvi, low_mask);
                    const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_sr...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_cmpeq_epi16`

```
                // TODO: avoid _mm_set1_epi8
                //__m128i lower_mask_epi8 = _mm_cmpeq_epi16(bvi4, bvi4); // can use any __m128i
         ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_cvtss_f32`

```
        max4 = _mm_max_ss(max4, _mm_shuffle_ps(max4, max4, 1));
        const float maxScalar = _mm_cvtss_f32(max4);

```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_hadd_ps`

```
            // Horizontally add the elements of the resulting 128-bit vector
            vsum = _mm_hadd_ps(vsum, vsum);
            vsum = _mm_hadd_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_loadl_epi64`

```
                    // dst: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |
                    __m128i bvi = _mm_loadl_epi64((__m12...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_loadu_ps`

```
        if (bias_ptr != nullptr) {
            acc_x = _mm_add_ps(acc_x, _mm_loadu_ps(bias_ptr));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_loadu_si128`

```
                            // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
                            __m128i bvi = _mm_loadu_si128((__m128i...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_max_ps`

```

        __m128 max4 = _mm_max_ps(_mm256_extractf128_ps(maxAbs, 1), _mm256_castps256_ps128(maxAbs));
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_max_ss`

```
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, max4));
        max4 = _mm_max_ss(max4, _mm_shuffle_ps(max4, max4, 1));
        const float maxSca...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_movehl_ps`

```
        __m128 max4 = _mm_max_ps(_mm256_extractf128_ps(maxAbs, 1), _mm256_castps256_ps128(maxAbs));
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_packs_epi16`

```

    return _mm_packs_epi16(v0_8_epi16, v1_8_epi16);
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_packs_epi32`

```

    __m128i v0_8_epi16 = _mm_packs_epi32(_mm256_extractf128_si256(v0_8_epi32, 0), _mm256_extractf128_si256(v0_8_epi32, 1));
    __m128i v1_8_epi16 = ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_packus_epi16`

```
                // lower_mask_epi8 = _mm_srli_epi16(lower_mask_epi8, 13);
                // lower_mask_epi8 = _mm_packus_epi16(lower_mask_epi8, lower...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_set1_epi8`

```
    constexpr size_t GemmFloatKernelWidth16 = 16;  // mlas GemmFloatKernel requires B with width 16
    const __m128i low_mask = _mm_set1_epi8(0xF);
 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_shuffle_ps`

```
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, max4));
        max4 = _mm_max_ss(max4, _mm_shuffle_ps(max4, max4, 1));
        const float maxSca...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_srli_epi16`

```
                    const __m128i lower = _mm_and_si128(bvi, low_mask);
                    const __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_sr...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_store_ss`

```

            _mm_store_ss(&sum_ptr[i], vsum);
            sum_ptr[i] += bias_ptr == nullptr ? 0.0f : bias_ptr[i];
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_storeu_ps`

```
        }
        _mm_storeu_ps(sum_ptr, acc_x);
    } else {
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_storeu_si128`

```
            __m128i i_8 = convert_2_ps_to_epi8(v0, v1);
            _mm_storeu_si128(dst++, i_8);
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)

### `_mm_sub_epi8`

```
                        uint8_t zp = std::to_integer<int8_t>(is_lower ? (zp_packed & std::byte{0x0F}) : (zp_packed >> 4));
                        wei...
```

[↑ Back to docs](sqnbitgemm_kernel_avx2_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
