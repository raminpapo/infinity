# Keywords Index: sqnbitgemm_kernel_avx_common_fp32.h

**Source:** `third_party/mlas/lib/sqnbitgemm_kernel_avx_common_fp32.h`
**Total Keywords:** 228

---


## A

### `acc_lo`

```
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `acc_lo0`

```
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `acc_lo1`

```
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
            __m512 acc_lo2 = _mm512_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `acc_lo2`

```
            __m512 acc_lo1 = _mm512_setzero_ps();
            __m512 acc_lo2 = _mm512_setzero_ps();
            __m512 acc_lo3 = _mm512_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `acc_lo3`

```
            __m512 acc_lo2 = _mm512_setzero_ps();
            __m512 acc_lo3 = _mm512_setzero_ps();

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `acc_x`

```

            __m128 acc_x = FoldAccumulators(acc_lo0, acc_lo1, acc_lo2, acc_lo3);
            if (Bias != nullptr) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `all`

```
                        // increment b_data_ptr by 2 * MLAS_QUANT4_BLK_UNIT32 if subblk is odd
                        // so that all v0-63 of the pac...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `are`

```

        // Prepare pointers for the next row
        C += ldc;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `array`

```

                // expand 4b into byte array
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `assert`

```
    // We process 32 quantized values in a batch.
    // assert(BlkLen % 32 == 0)
    constexpr size_t BlkBitWidth4 = 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `auto`

```

        auto* sum_ptr = C;
        const auto* bias_ptr = Bias;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `av_hi`

```
                    mask = mask >> 16;
                    __m512 av_hi = mask == 0 ? _mm512_setzero_ps()
                                            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `av_lo`

```
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
                __m512 av_lo = _mm512_maskz_loadu_ps(__mmask16(mask), A + k);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## B

### `Bias`

```
        size_t BlockCountK,
        const float* Bias,
        size_t lda,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `BiasPtr`

```
        //*//
        ////const float* BiasPtr = Bias;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `BlkBitWidth4`

```
    // assert(BlkLen % 32 == 0)
    constexpr size_t BlkBitWidth4 = 4;
    constexpr size_t NCols = 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `BlkLen`

```
    size_t
    MlasQ4GemmKernelBlkLen16Avx512f(
        const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `BlkLen16`

```
    size_t
    MlasQ4GemmKernelBlkLen16Avx512f(
        const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `BlockCountK`

```
        size_t CountK,
        size_t BlockCountK,
        const float* Bias,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `b0ptr`

```

                const __m128i* b0ptr = (const __m128i*)(b_blk_data_ptr);
                const __m128i* b1ptr = (const __m128i*)(b_blk_data_ptr + Str...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `b1ptr`

```
                const __m128i* b0ptr = (const __m128i*)(b_blk_data_ptr);
                const __m128i* b1ptr = (const __m128i*)(b_blk_data_ptr + Stri...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `b2ptr`

```
                const __m128i* b1ptr = (const __m128i*)(b_blk_data_ptr + StrideQuantBData * 1);
                const __m128i* b2ptr = (const __m128i*...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `b3ptr`

```
                const __m128i* b2ptr = (const __m128i*)(b_blk_data_ptr + StrideQuantBData * 2);
                const __m128i* b3ptr = (const __m128i*...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `b_blk_data_ptr`

```
            //*//
            const std::byte* b_blk_data_ptr = QuantBDataColPtr;
            const float* s = QuantBScaleColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `b_data_ptr`

```
                        // load 64 weights at once, parse to get v0 - v31 if subblk is even, otherwise get v32 - v63
                        // increm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `b_ptr`

```
                float scale_v[4];
                const __m128i* b_ptr[4];
                for (int64_t nn = 0; nn < nblk; nn++) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `batch`

```
{
    // We process 32 quantized values in a batch.
    // assert(BlkLen % 32 == 0)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bias_ptr`

```
        auto* sum_ptr = C;
        const auto* bias_ptr = Bias;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bit`

```
#pragma once
#include "sqnbitgemm.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bool`

```

template <bool HasZeroPoint>
MLAS_FORCEINLINE
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf`

```
                // Convert to 32-bit int -> float 32
                __m512 bvf_0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_0));
               ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_0`

```
                // Convert to 32-bit int -> float 32
                __m512 bvf_0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_0));
               ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_1`

```
                __m512 bvf_0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_0));
                __m512 bvf_1 = _mm512_cvtepi32_ps(_mm512_cvtepi16_ep...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_2`

```
                __m512 bvf_1 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_1));
                __m512 bvf_2 = _mm512_cvtepi32_ps(_mm512_cvtepi16_ep...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_3`

```
                __m512 bvf_2 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_2));
                __m512 bvf_3 = _mm512_cvtepi32_ps(_mm512_cvtepi16_ep...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_hi`

```
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
                    __m512 bvf_hi0 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_hi0`

```
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
                    __m512 bvf_hi0 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_hi1`

```
                    __m512 bvf_lo1 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo1));
                    __m512 bvf_hi1 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_hi2`

```
                    __m512 bvf_lo2 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo2));
                    __m512 bvf_hi2 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_hi3`

```
                    __m512 bvf_lo3 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo3));
                    __m512 bvf_hi3 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_lo`

```
                    // Convert to 32-bit int -> float 32
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
   ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_lo0`

```
                    // Convert to 32-bit int -> float 32
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
   ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_lo1`

```
                    __m512 bvf_hi0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi0));
                    __m512 bvf_lo1 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_lo2`

```
                    __m512 bvf_hi1 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi1));
                    __m512 bvf_lo2 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvf_lo3`

```
                    __m512 bvf_hi2 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi2));
                    __m512 bvf_lo3 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvi4`

```
                // SubBlkLen = 16: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |
                const __m128i bvi4_0 = _mm_loadl_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvi4_0`

```
                // SubBlkLen = 16: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |
                const __m128i bvi4_0 = _mm_loadl_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvi4_1`

```
                const __m128i bvi4_0 = _mm_loadl_epi64(b0ptr++);
                const __m128i bvi4_1 = _mm_loadl_epi64(b1ptr++);
                cons...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvi4_2`

```
                const __m128i bvi4_1 = _mm_loadl_epi64(b1ptr++);
                const __m128i bvi4_2 = _mm_loadl_epi64(b2ptr++);
                cons...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bvi4_3`

```
                const __m128i bvi4_2 = _mm_loadl_epi64(b2ptr++);
                const __m128i bvi4_3 = _mm_loadl_epi64(b3ptr++);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `byte`

```
        const float* A,
        const std::byte* QuantBData,
        const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bytes`

```
                __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_0, 4), lowMask), 8);
                __m128i bytes0 = _mm_add_epi8(u...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bytes0`

```
                __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_0, 4), lowMask), 8);
                __m128i bytes0 = _mm_add_epi8(u...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bytes1`

```
                upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_1, 4), lowMask), 8);
                __m128i bytes1 = _mm_add_epi8(upper, lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bytes2`

```
                upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_2, 4), lowMask), 8);
                __m128i bytes2 = _mm_add_epi8(upper, lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `bytes3`

```
                upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_3, 4), lowMask), 8);
                __m128i bytes3 = _mm_add_epi8(upper, lo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## C

### `CRowPtr`

```

        ////float* SumPtr = CRowPtr;
        //*//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `Convert`

```

                // Convert to 16-bit int
                const __m256i vx16_0 = _mm256_cvtepi8_epi16(bytes0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `CountK`

```
        size_t CountN,
        size_t CountK,
        size_t BlockCountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `CountM`

```
        float* C,
        size_t CountM,
        size_t CountN,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `CountN`

```
        size_t CountM,
        size_t CountN,
        size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `col`

```

                // Load B col vectors of 16 of 4b
                // SubBlkLen = 16: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `columns`

```

            // move to next 4 columns
            sum_ptr += 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `condition`

```

                    // TODO: void condition on is_lower
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + Q...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `const`

```
    MlasQ4GemmKernelBlkLen16Avx512f(
        const float* A,
        const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `constexpr`

```
    // assert(BlkLen % 32 == 0)
    constexpr size_t BlkBitWidth4 = 4;
    constexpr size_t NCols = 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `count_half_4`

```
                        const __m256i bvi4_3 = _mm256_loadu_si256((__m256i const*)(b3ptr));
                        const int count_half_4 =
         ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## D

### `dst`

```
                    if constexpr (IsBlkLen64Layout) {
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## E

### `each`

```

        // for each row of A, reset B pointers
        const std::byte* QuantBDataColPtr = QuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `eight`

```
                    // Subtract 8 from the integers
                    const __m128i eight = _mm_set1_epi8(8);
                    bytes0 = _mm_sub_e...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `else`

```
                    bytes3 = _mm_sub_epi8(bytes3, _mm_set1_epi8(zp));
                } else {
                    // Subtract 8 from the integers
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `even`

```
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                        // load 64 weights at once, parse to get v0 - ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `expand`

```

                // expand 4b into byte array
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## F

### `FoldAccumulators`

```

            __m128 acc_x = FoldAccumulators(acc_lo0, acc_lo1, acc_lo2, acc_lo3);
            if (Bias != nullptr) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `float`

```
    MlasQ4GemmKernelBlkLen16Avx512f(
        const float* A,
        const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `floats`

```

                // Load A row vector of 16 floats
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `for`

```

    for (size_t m = 0; m < CountM; m++) {
        //*//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `from`

```

                // Subtract zero-point from the integers
                if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## G

### `get`

```
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                        // load 64 weights at once, parse to get v0 - ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## H

### `HasZeroPoint`

```

template <bool HasZeroPoint>
MLAS_FORCEINLINE
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `half`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## I

### `IsBlkLen64Layout`

```

template <bool HasZeroPoint, bool IsBlkLen64Layout>
MLAS_FORCEINLINE
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `include`

```
#pragma once
#include "sqnbitgemm.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `increment`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `increments`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `index`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `instead`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `int`

```

template <bool HasZeroPoint>
MLAS_FORCEINLINE
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `int64_t`

```

        int64_t nblk = (int64_t)(CountN)-4;
        while (nblk >= 0) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `int8_t`

```
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + QuantBZeroPointIdx / 2];
                    uint8_t zp = ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `integers`

```

                // Subtract zero-point from the integers
                if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `into`

```

                // expand 4b into byte array
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `is_lower`

```
                    // Subtract zero-point from the integers
                    bool is_lower = (QuantBZeroPointIdx & 1) == 0;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## K

### `kklen`

```
            for (size_t k = 0; k < CountK; k += BlkLen16) {
                size_t kklen = std::min(CountK - k, BlkLen16);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `klen`

```
            for (size_t k = 0; k < CountK; k += BlkLen16) {
                size_t kklen = std::min(CountK - k, BlkLen16);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## L

### `Load`

```

                // Load A row vector of 16 floats
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `lda`

```
        const float* Bias,
        size_t lda,
        size_t ldc
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `ldc`

```
        size_t lda,
        size_t ldc
    )
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `left`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `less`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `load`

```
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
                __m512 av_lo = _mm512_maskz_loadu_ps(__mmask16(mask), A + k);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `lower`

```
                // expand 4b into byte array
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
                __m128i upper = _mm_bslli...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## M

### `MLAS_FORCEINLINE`

```
template <bool HasZeroPoint>
MLAS_FORCEINLINE
    size_t
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `MLAS_QUANT4_BLK_UNIT32`

```
    constexpr size_t NCols = 4;
    constexpr size_t MLAS_QUANT4_BLK_UNIT32 = 32;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `MlasQ4GemmKernelBlkLen16Avx512f`

```
    size_t
    MlasQ4GemmKernelBlkLen16Avx512f(
        const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `MlasQ4GemmKernelBlkLen32PlusAvx512f`

```
    size_t
    MlasQ4GemmKernelBlkLen32PlusAvx512f(
        size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `MlasQNBitBlkDataSizeInBytes`

```

    const size_t StrideQuantBData = BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t StrideQuantBScale = BlockCoun...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `MlasQNBitZeroPointsForBlksSizeInBytes`

```
    const size_t StrideQuantBScale = BlockCountK;
    const size_t StrideQuantBZeroPoint = MlasQNBitZeroPointsForBlksSizeInBytes<BlkBitWidth4>(BlockCo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `mask`

```
                // Load A row vector of 16 floats
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
                __m512 av_lo = _mm512_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `maybe_unused`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `min`

```
            for (size_t k = 0; k < CountK; k += BlkLen16) {
                size_t kklen = std::min(CountK - k, BlkLen16);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `move`

```

            // move to next 4 columns
            sum_ptr += 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## N

### `NCols`

```
    constexpr size_t BlkBitWidth4 = 4;
    constexpr size_t NCols = 4;
    constexpr size_t BlkLen16 = 16;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `nblk`

```

        int64_t nblk = (int64_t)(CountN)-4;
        while (nblk >= 0) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `next`

```

            // move to next 4 columns
            sum_ptr += 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `nullptr`

```
            __m128 acc_x = FoldAccumulators(acc_lo0, acc_lo1, acc_lo2, acc_lo3);
            if (Bias != nullptr) {
                acc_x = _mm_add_ps...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## O

### `odd`

```
                        // load 64 weights at once, parse to get v0 - v31 if subblk is even, otherwise get v32 - v63
                        // increm...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `once`

```
#pragma once
#include "sqnbitgemm.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `otherwise`

```
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                        // load 64 weights at once, parse to get v0 - ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `over`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## P

### `Prepare`

```

        // Prepare pointers for the next row
        C += ldc;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `pack`

```
                    // TODO: void condition on is_lower
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + Qu...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `parse`

```
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                        // load 64 weights at once, parse to get v0 - ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `point`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `pointer`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `pointers`

```

        // for each row of A, reset B pointers
        const std::byte* QuantBDataColPtr = QuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `pragma`

```
#pragma once
#include "sqnbitgemm.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `process`

```
{
    // We process 32 quantized values in a batch.
    // assert(BlkLen % 32 == 0)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `processed`

```
                        // increment b_data_ptr by 2 * MLAS_QUANT4_BLK_UNIT32 if subblk is odd
                        // so that all v0-63 of the pac...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## Q

### `QuantBData`

```
        const float* A,
        const std::byte* QuantBData,
        const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `QuantBDataColPtr`

```
        // for each row of A, reset B pointers
        const std::byte* QuantBDataColPtr = QuantBData;
        const float* QuantBScaleColPtr = QuantB...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `QuantBScale`

```
        const std::byte* QuantBData,
        const float* QuantBScale,
        const std::byte* QuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `QuantBScaleColPtr`

```
        const std::byte* QuantBDataColPtr = QuantBData;
        const float* QuantBScaleColPtr = QuantBScale;
        const std::byte* QuantBZeroPoint...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `QuantBZeroPoint`

```
        const float* QuantBScale,
        const std::byte* QuantBZeroPoint,
        float* C,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `QuantBZeroPointColPtr`

```
        const float* QuantBScaleColPtr = QuantBScale;
        const std::byte* QuantBZeroPointColPtr = QuantBZeroPoint;

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `QuantBZeroPointIdx`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `quantized`

```
{
    // We process 32 quantized values in a batch.
    // assert(BlkLen % 32 == 0)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## R

### `reset`

```

        // for each row of A, reset B pointers
        const std::byte* QuantBDataColPtr = QuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `return`

```
    }
    return CountM;
}
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `row`

```

        // for each row of A, reset B pointers
        const std::byte* QuantBDataColPtr = QuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## S

### `StrideQuantBData`

```

    const size_t StrideQuantBData = BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t StrideQuantBScale = BlockCoun...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `StrideQuantBScale`

```
    const size_t StrideQuantBData = BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBitWidth4, BlkLen16);
    const size_t StrideQuantBScale = BlockCount...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `StrideQuantBZeroPoint`

```
    const size_t StrideQuantBScale = BlockCountK;
    const size_t StrideQuantBZeroPoint = MlasQNBitZeroPointsForBlksSizeInBytes<BlkBitWidth4>(BlockCo...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `SubBlkLen`

```
                // Load B col vectors of 16 of 4b
                // SubBlkLen = 16: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `Subtract`

```

                // Subtract zero-point from the integers
                if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `SumPtr`

```

        ////float* SumPtr = CRowPtr;
        //*//
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `scale_16_ps`

```
                    __m512 bvf = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16));
                    __m512 scale_16_ps = _mm512_set1_ps(scale_v[nn])...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `scale_ps`

```

                __m512 scale_ps = _mm512_set1_ps(scale_v0);
                bvf_0 = _mm512_mul_ps(bvf_0, scale_ps);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `scale_v`

```

                const float scale_v0 = *(s);
                const float scale_v1 = *(s + StrideQuantBScale * 1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `scale_v0`

```

                const float scale_v0 = *(s);
                const float scale_v1 = *(s + StrideQuantBScale * 1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `scale_v1`

```
                const float scale_v0 = *(s);
                const float scale_v1 = *(s + StrideQuantBScale * 1);
                const float scale_v2...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `scale_v2`

```
                const float scale_v1 = *(s + StrideQuantBScale * 1);
                const float scale_v2 = *(s + StrideQuantBScale * 2);
            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `scale_v3`

```
                const float scale_v2 = *(s + StrideQuantBScale * 2);
                const float scale_v3 = *(s + StrideQuantBScale * 3);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `size_t`

```
MLAS_FORCEINLINE
    size_t
    MlasQ4GemmKernelBlkLen16Avx512f(
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `sqnbitgemm`

```
#pragma once
#include "sqnbitgemm.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `std`

```
        const float* A,
        const std::byte* QuantBData,
        const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `subblk`

```
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                        // load 64 weights at once, parse to get v0 - ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `sum_ptr`

```

        auto* sum_ptr = C;
        const auto* bias_ptr = Bias;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## T

### `TODO`

```

                    // TODO: void condition on is_lower
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + Q...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `template`

```

template <bool HasZeroPoint>
MLAS_FORCEINLINE
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `than`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `that`

```
                        // increment b_data_ptr by 2 * MLAS_QUANT4_BLK_UNIT32 if subblk is odd
                        // so that all v0-63 of the pac...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `the`

```

                // Subtract zero-point from the integers
                if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `this`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `to_integer`

```
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + QuantBZeroPointIdx / 2];
                    uint8_t zp = ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `track`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## U

### `uint32_t`

```
                // Load A row vector of 16 floats
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
                __m512 av_lo = _mm512_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `uint8_t`

```
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + QuantBZeroPointIdx / 2];
                    uint8_t zp = ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `upper`

```
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
                __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_0, 4...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## V

### `v30`

```
                    if constexpr (IsBlkLen64Layout) {
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `v31`

```
                    if constexpr (IsBlkLen64Layout) {
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `v32`

```
                    if constexpr (IsBlkLen64Layout) {
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `v33`

```
                    if constexpr (IsBlkLen64Layout) {
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `v62`

```
                    if constexpr (IsBlkLen64Layout) {
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `v63`

```
                    if constexpr (IsBlkLen64Layout) {
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `values`

```
{
    // We process 32 quantized values in a batch.
    // assert(BlkLen % 32 == 0)
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vector`

```

                // Load A row vector of 16 floats
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vectors`

```

                // Load B col vectors of 16 of 4b
                // SubBlkLen = 16: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `void`

```

                    // TODO: void condition on is_lower
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + Q...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16`

```
                // Convert to 16-bit int
                const __m256i vx16_0 = _mm256_cvtepi8_epi16(bytes0);
                const __m256i vx16_1 = _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_0`

```
                // Convert to 16-bit int
                const __m256i vx16_0 = _mm256_cvtepi8_epi16(bytes0);
                const __m256i vx16_1 = _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_1`

```
                const __m256i vx16_0 = _mm256_cvtepi8_epi16(bytes0);
                const __m256i vx16_1 = _mm256_cvtepi8_epi16(bytes1);
            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_2`

```
                const __m256i vx16_1 = _mm256_cvtepi8_epi16(bytes1);
                const __m256i vx16_2 = _mm256_cvtepi8_epi16(bytes2);
            ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_3`

```
                const __m256i vx16_2 = _mm256_cvtepi8_epi16(bytes2);
                const __m256i vx16_3 = _mm256_cvtepi8_epi16(bytes3);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_hi`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 0));
                    const __m256i vx16_hi0 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_hi0`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 0));
                    const __m256i vx16_hi0 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_hi1`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes1, 0));
                    const __m256i vx16_hi1 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_hi2`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes2, 0));
                    const __m256i vx16_hi2 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_hi3`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes3, 0));
                    const __m256i vx16_hi3 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_lo`

```
                    // Convert to 16-bit int
                    const __m256i vx16_lo0 =
                        _mm256_cvtepi8_epi16(_mm256_extracti...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_lo0`

```
                    // Convert to 16-bit int
                    const __m256i vx16_lo0 =
                        _mm256_cvtepi8_epi16(_mm256_extracti...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_lo1`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 1));
                    const __m256i vx16_lo1 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_lo2`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes1, 1));
                    const __m256i vx16_lo2 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `vx16_lo3`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes2, 1));
                    const __m256i vx16_lo3 =
                      ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## W

### `weights`

```
                        // dst: | v0  v32 | v1  v33 | ... | v30 v62 | v31 v63 |
                        // load 64 weights at once, parse to get v0 - ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `while`

```
        int64_t nblk = (int64_t)(CountN)-4;
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `with`

```

    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## Z

### `zero`

```
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `zp_packed`

```
                    // TODO: void condition on is_lower
                    std::byte zp_packed = QuantBZeroPointColPtr[0 * StrideQuantBZeroPoint + Qu...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


## _

### `__m128i`

```

    const __m128i lowMask = _mm_set1_epi8(0xF);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `__m256i`

```
                // Convert to 16-bit int
                const __m256i vx16_0 = _mm256_cvtepi8_epi16(bytes0);
                const __m256i vx16_1 = _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_and_si256`

```
                            4 * ((kk % (2 * MLAS_QUANT4_BLK_UNIT32)) / MLAS_QUANT4_BLK_UNIT32);
                        bytes0 = _mm256_and_si256(_mm2...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_cvtepi8_epi16`

```
                // Convert to 16-bit int
                const __m256i vx16_0 = _mm256_cvtepi8_epi16(bytes0);
                const __m256i vx16_1 = _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_extracti128_si256`

```
                    const __m256i vx16_lo0 =
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 0));
                    co...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_loadu_si256`

```
                        // so that all v0-63 of the pack are processed.
                        const __m256i bvi4_0 = _mm256_loadu_si256((__m256i con...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_set1_epi8`

```

    const __m256i lowMask = _mm256_set1_epi8(0xF);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_set_m128i`

```
                        // expand 4b into byte array
                        bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
           ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_srli_epi16`

```
                            4 * ((kk % (2 * MLAS_QUANT4_BLK_UNIT32)) / MLAS_QUANT4_BLK_UNIT32);
                        bytes0 = _mm256_and_si256(_mm2...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm256_sub_epi8`

```

                        bytes0 = _mm256_sub_epi8(bytes0, _mm256_set1_epi8(zp));

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_cvtepi16_epi32`

```
                // Convert to 32-bit int -> float 32
                __m512 bvf_0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_0));
               ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_cvtepi32_ps`

```
                // Convert to 32-bit int -> float 32
                __m512 bvf_0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_0));
               ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_fmadd_ps`

```

                acc_lo0 = _mm512_fmadd_ps(bvf_0, av_lo, acc_lo0);
                acc_lo1 = _mm512_fmadd_ps(bvf_1, av_lo, acc_lo1);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_maskz_loadu_ps`

```
                uint32_t mask = 0xffff >> (BlkLen16 - kklen);
                __m512 av_lo = _mm512_maskz_loadu_ps(__mmask16(mask), A + k);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_mul_ps`

```
                __m512 scale_ps = _mm512_set1_ps(scale_v0);
                bvf_0 = _mm512_mul_ps(bvf_0, scale_ps);
                scale_ps = _mm512_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_reduce_add_ps`

```
            for (int64_t nn = 0; nn < nblk; nn++) {
                sum_ptr[nn] = _mm512_reduce_add_ps(acc_lo[nn]);
                sum_ptr[nn] += Bia...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_set1_ps`

```

                __m512 scale_ps = _mm512_set1_ps(scale_v0);
                bvf_0 = _mm512_mul_ps(bvf_0, scale_ps);
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm512_setzero_ps`

```
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_add_epi8`

```
                __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_0, 4), lowMask), 8);
                __m128i bytes0 = _mm_add_epi8(u...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_add_ps`

```
            if (Bias != nullptr) {
                acc_x = _mm_add_ps(acc_x, _mm_loadu_ps(bias_ptr));
            }
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_and_si128`

```
                // expand 4b into byte array
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
                __m128i upper = _mm_bslli...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_bslli_si128`

```
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
                __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_0, 4...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_loadl_epi64`

```
                // SubBlkLen = 16: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |
                const __m128i bvi4_0 = _mm_loadl_...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_loadu_ps`

```
            if (Bias != nullptr) {
                acc_x = _mm_add_ps(acc_x, _mm_loadu_ps(bias_ptr));
            }
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_loadu_si128`

```
                    } else {
                        const __m128i bvi4_0 = _mm_loadu_si128(b0ptr++);
                        const __m128i bvi4_1 = _...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_set1_epi8`

```

    const __m128i lowMask = _mm_set1_epi8(0xF);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_srli_epi16`

```
                __m128i lower = _mm_and_si128(bvi4_0, lowMask);
                __m128i upper = _mm_bslli_si128(_mm_and_si128(_mm_srli_epi16(bvi4_0, 4...
```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_storeu_ps`

```
            }
            _mm_storeu_ps(sum_ptr, acc_x);

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)

### `_mm_sub_epi8`

```

                    bytes0 = _mm_sub_epi8(bytes0, _mm_set1_epi8(zp));

```

[↑ Back to docs](sqnbitgemm_kernel_avx_common_fp32_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
