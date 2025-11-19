# Keywords Index: sqnbitgemm_kernel_neon.cpp

**Source:** `third_party/mlas/lib/sqnbitgemm_kernel_neon.cpp`
**Total Keywords:** 472

---


## A

### `ADataBlkPtr`

```
{
    const float* ADataBlkPtr = A;
    std::byte* QuantABlkPtr = QuantA;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ARM`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ARowPtr`

```
    size_t BlkLen,
    const float* ARowPtr,
    const std::byte* QuantBDataColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a0_0`

```

    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a0_1`

```

    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a0_2`

```
    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a0_3`

```
    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a1_0`

```

    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a1_1`

```

    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a1_2`

```
    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a1_3`

```
    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a2_0`

```
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a2_1`

```
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a2_2`

```
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 = vzip2q_f32(a2, a3);  // a2_2 a3_2 a2_3 a3_3

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a2_3`

```
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 = vzip2q_f32(a2, a3);  // a2_2 a3_2 a2_3 a3_3

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a3_0`

```
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a3_1`

```
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a3_2`

```
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 = vzip2q_f32(a2, a3);  // a2_2 a3_2 a2_3 a3_3

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a3_3`

```
    float32x4_t b2 = vzip1q_f32(a2, a3);  // a2_0 a3_0 a2_1 a3_1
    float32x4_t b3 = vzip2q_f32(a2, a3);  // a2_2 a3_2 a2_3 a3_3

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `a_s32`

```

        int32x4_t a_s32[SubBlkLen / 4];
        UnrolledLoop<SubBlkLen / 4>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `abs_a`

```

        float32x4_t abs_a[SubBlkLen / 4];
        UnrolledLoop<SubBlkLen / 4>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `absolute`

```

    float amax = 0.0f;  // max of absolute values of A block

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `acc`

```

    float32x4_t acc[NCols]{};

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `acc0`

```

        float32x4_t acc0{}, acc1{};

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `acc1`

```

        float32x4_t acc0{}, acc1{};

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `accumulator`

```

            // multiply by scale and update accumulator
            acc0 = vfmaq_f32(acc0, dot_f32_0, scale0);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `adjacent`

```
    size_t StrideQuantBData,
    const float* QuantBColScalePtr,                    // pointer to NCols scales of adjacent columns
    [[maybe_unused]...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `algorithm`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `amax`

```

    float amax = 0.0f;  // max of absolute values of A block

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `and`

```

    // handle 4 values at a time
    while (count > 3) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `any`

```
    //
    // Zero out any remaining sub-block elements.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `aren`

```

            // load `SubBlkLen` elements from A, padded with 0's if there aren't enough
            const size_t k_subblk_len = std::min(k_blk_len - ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `arm_neon`

```

#include <arm_neon.h>

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `assert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av0`

```
            // load A
            const int8x16_t av0 = vld1q_s8(Q8BlkData(QuantABlk0));
            const int8x16_t av1 = vld1q_s8(Q8BlkData(QuantABl...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av1`

```
            const int8x16_t av0 = vld1q_s8(Q8BlkData(QuantABlk0));
            const int8x16_t av1 = vld1q_s8(Q8BlkData(QuantABlk1));

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av2`

```
                const int8x16_t av1 = vld1q_s8(QuantADataPtr + 16);
                const int8x16_t av2 = vld1q_s8(QuantADataPtr + 32);
              ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av3`

```
                const int8x16_t av2 = vld1q_s8(QuantADataPtr + 32);
                const int8x16_t av3 = vld1q_s8(QuantADataPtr + 48);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av_hi0`

```
            const int8x16_t av_lo0 = vld1q_s8(Q8BlkData(QuantABlk0));
            const int8x16_t av_hi0 = vld1q_s8(Q8BlkData(QuantABlk0) + 16);
     ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av_hi1`

```
            const int8x16_t av_lo1 = vld1q_s8(Q8BlkData(QuantABlk1));
            const int8x16_t av_hi1 = vld1q_s8(Q8BlkData(QuantABlk1) + 16);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av_lo0`

```
            // load A
            const int8x16_t av_lo0 = vld1q_s8(Q8BlkData(QuantABlk0));
            const int8x16_t av_hi0 = vld1q_s8(Q8BlkData(Qu...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `av_lo1`

```
            const int8x16_t av_hi0 = vld1q_s8(Q8BlkData(QuantABlk0) + 16);
            const int8x16_t av_lo1 = vld1q_s8(Q8BlkData(QuantABlk1));
     ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## B

### `Bias`

```
    size_t StrideQuantBZeroPoint,
    const float* BiasPtr
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `BiasPtr`

```
    size_t StrideQuantBZeroPoint,
    const float* BiasPtr
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `BlkBitWidth`

```

    constexpr size_t BlkBitWidth = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `BlkDataSize`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `BlkLen`

```
    size_t K,
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Block`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBi...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `BlockCountK`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBi...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `BlockStrideQuantB`

```
    size_t CountK,
    size_t BlockStrideQuantB,
    const float* Bias
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `b_data_block_offset`

```
            uint8x8_t bv_packed[NCols];
            const size_t b_data_block_offset = k_idx_in_blk * BlkBitWidth / 8;
            UnrolledLoop<NCols>...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `because`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bit`

```

    sqnbitgemm_kernel_neon.h

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bits`

```
//    This target float range is convenient because the 4-bit source values can be placed directly into the
//    target float bits.
// 2. Subtract th...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `block`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `blocks`

```

    // scales of blocks from 16 adjacent columns
    float scale[16];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bool`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `buffer`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv0`

```

            int8x16_t bv0 = vreinterpretq_s8_u8(vcombine_u8(vget_low_u8(bv_lo01), vget_low_u8(bv_hi01)));
            int8x16_t bv1 = vreinterpretq_s...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv1`

```
            int8x16_t bv0 = vreinterpretq_s8_u8(vcombine_u8(vget_low_u8(bv_lo01), vget_low_u8(bv_hi01)));
            int8x16_t bv1 = vreinterpretq_s8...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv2`

```
                int8x16_t bv1 = vreinterpretq_s8_u8(vshrq_n_u8(bv_packed0, 4));
                int8x16_t bv2 = vreinterpretq_s8_u8(vandq_u8(bv_packed...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv3`

```
                int8x16_t bv2 = vreinterpretq_s8_u8(vandq_u8(bv_packed1, LowMaskU8x16));
                int8x16_t bv3 = vreinterpretq_s8_u8(vshrq_n_u...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_hi0`

```
            const uint8x16_t bv_lo01 = vandq_u8(bv_packed01, LowMaskU8x16);
            const uint8x16_t bv_hi01 = vshrq_n_u8(bv_packed01, 4);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_hi01`

```
            const uint8x16_t bv_lo01 = vandq_u8(bv_packed01, LowMaskU8x16);
            const uint8x16_t bv_hi01 = vshrq_n_u8(bv_packed01, 4);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_hi1`

```
            int8x16_t bv_lo1 = vreinterpretq_s8_u8(vandq_u8(bv_packed1, LowMaskU8x16));
            int8x16_t bv_hi1 = vreinterpretq_s8_u8(vshrq_n_u8(...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_lo0`

```

            const uint8x16_t bv_lo01 = vandq_u8(bv_packed01, LowMaskU8x16);
            const uint8x16_t bv_hi01 = vshrq_n_u8(bv_packed01, 4);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_lo01`

```

            const uint8x16_t bv_lo01 = vandq_u8(bv_packed01, LowMaskU8x16);
            const uint8x16_t bv_hi01 = vshrq_n_u8(bv_packed01, 4);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_lo1`

```
            int8x16_t bv_hi0 = vreinterpretq_s8_u8(vshrq_n_u8(bv_packed0, 4));
            int8x16_t bv_lo1 = vreinterpretq_s8_u8(vandq_u8(bv_packed1,...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_packed`

```
            // load B column vectors
            uint8x8_t bv_packed[NCols];
            const size_t b_data_block_offset = k_idx_in_blk * BlkBitWidth...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_packed0`

```
            // load B
            const uint8x16_t bv_packed01 = vld1q_u8(reinterpret_cast<const uint8_t*>(QuantBDataPtr));

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_packed01`

```
            // load B
            const uint8x16_t bv_packed01 = vld1q_u8(reinterpret_cast<const uint8_t*>(QuantBDataPtr));

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_packed1`

```
            const uint8x16_t bv_packed0 = vld1q_u8(reinterpret_cast<const uint8_t*>(QuantBDataPtr));
            const uint8x16_t bv_packed1 = vld1q_u...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_u16`

```
            // shift left 3 and widen to 16 bits
            uint16x8_t bv_u16[NCols][2];
            UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bv_u8`

```

            uint8x8_t bv_u8[NCols][2];
            UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `byte`

```
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType,
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `byte_pair_idx`

```
            for (size_t kk = 0; kk < BlkLen; kk += SubBlkLen) {
                for (size_t byte_pair_idx = 0; byte_pair_idx < SubBlkBytePairCount; ++...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bytes`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bzp`

```
            // load B zero point
            const int8x16_t bzp0 = vdupq_n_s8(
                HasZeroPoint ? std::to_integer<int8_t>(QuantBZeroPoint...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bzp0`

```
            // load B zero point
            const int8x16_t bzp0 = vdupq_n_s8(
                HasZeroPoint ? std::to_integer<int8_t>(QuantBZeroPoint...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `bzp1`

```
            );
            const int8x16_t bzp1 = vdupq_n_s8(
                HasZeroPoint ? std::to_integer<int8_t>(QuantBZeroPointPtr[0] >> 4) : 8
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## C

### `CRowPtr`

```
    const float* ARowPtr = A;
    float* CRowPtr = C;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Capacity`

```

template <size_t Capacity>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `CompFp32`

```
//
// CompFp32 kernel implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `CompInt8`

```

    const size_t SubBlkLen = (ComputeType == CompInt8)
                                 ? ((BlkLen == 16) ? 16 : 32)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Compute`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ComputeDotProducts_BlkBitWidth4_CompFp32`

```
MLAS_FORCEINLINE void
ComputeDotProducts_BlkBitWidth4_CompFp32(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ComputeType`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `CountK`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBi...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `CountN`

```
    float* C,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `calculation`

```
//
// Workspace size calculation function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `can`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `case`

```
    switch(ComputeType) {
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `cassert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `column`

```

            // load B column vectors
            uint8x8_t bv_packed[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `columns`

```

        // move to next `NCols` columns

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `combine`

```

            // combine 4 bits with float high half template
            UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `combined`

```

            // compute combined scale
            const float32x4_t scale0 = vdupq_n_f32(Q8BlkScale(QuantABlk0) * QuantBScalePtr[0]);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `compute`

```

            // compute combined scale
            const float32x4_t scale0 = vdupq_n_f32(Q8BlkScale(QuantABlk0) * QuantBScalePtr[0]);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `const`

```

    constexpr size_t BlkBitWidth = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `constexpr`

```

    constexpr size_t BlkBitWidth = 4;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `convenient`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `conversion`

```

namespace fp32_conversion
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `convert`

```

            // convert to float
            const float32x4_t dot_f32_0 = vcvtq_f32_s32(dot0);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `count`

```
MLAS_FORCEINLINE void
LoadFloatData(const float* src, size_t count, float32x4_t (&dst)[Capacity / 4])
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `creating`

```

// The high 16 bits of an IEEE 754 32-bit float used as a template for creating float values.
constexpr uint16_t float_high_half_template = 0b0'10000...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## D

### `Dequantize`

```
    //
    // Proceed down 16 column-wide regions of B. Dequantize and write output 16 x 16 elements at a time.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Dst`

```
                                                       // only used if HasZeroPoint is true
    float* DstColPtr
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `DstColPtr`

```
                                                       // only used if HasZeroPoint is true
    float* DstColPtr
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `data`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `data_offset`

```

            const size_t data_offset = n * BlockCountK * BlkDataSize + k_blk * BlkDataSize;
            const std::byte* QuantBData = QuantBDataBegin...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `default`

```
        }
        default: {
            return 0;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `definition`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dequantize`

```

// Block dequantize a 16 x NCols section of B from column major source to row major destination.
template <size_t NCols, bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `destination`

```

// Block dequantize a 16 x NCols section of B from column major source to row major destination.
template <size_t NCols, bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `determine`

```
    //
    // Scan block values first to determine scale.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `directly`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dispatch`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `divisible`

```
{
    static_assert(Capacity % 4 == 0, "Capacity must be divisible by 4.");

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dot`

```

            // quantized dot product
            const int32x4_t dot0 = vdotq_s32(vdupq_n_s32(0), av0, bv0);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dot0`

```
            // quantized dot product
            const int32x4_t dot0 = vdotq_s32(vdupq_n_s32(0), av0, bv0);
            const int32x4_t dot1 = vdotq_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dot1`

```
            const int32x4_t dot0 = vdotq_s32(vdupq_n_s32(0), av0, bv0);
            const int32x4_t dot1 = vdotq_s32(vdupq_n_s32(0), av1, bv1);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dot_f32_0`

```
            // convert to float
            const float32x4_t dot_f32_0 = vcvtq_f32_s32(dot0);
            const float32x4_t dot_f32_1 = vcvtq_f32_s32...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dot_f32_1`

```
            const float32x4_t dot_f32_0 = vcvtq_f32_s32(dot0);
            const float32x4_t dot_f32_1 = vcvtq_f32_s32(dot1);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `down`

```
    //
    // Proceed down 16 column-wide regions of B. Dequantize and write output 16 x 16 elements at a time.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dst`

```
    //   =>
    // dst: | v0 v8 | v1 v9 | v2 vA | v3 vB | v4 vC | v5 vD | v6 vE | v7 vF |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dst0`

```

                    std::byte& dst0 = PackedQuantBData[2 * byte_pair_idx];
                    std::byte& dst1 = PackedQuantBData[2 * byte_pair_idx +...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `dst1`

```
                    std::byte& dst0 = PackedQuantBData[2 * byte_pair_idx];
                    std::byte& dst1 = PackedQuantBData[2 * byte_pair_idx + ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## E

### `ElementCount`

```
    const float* A,
    size_t ElementCount,
    std::byte* QuantA
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `element`

```
        for (size_t k_idx_in_blk = 0; k_idx_in_blk < k_blk_len; k_idx_in_blk += SubBlkLen) {
            // load A row vector elements

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `elements`

```
        for (size_t k_idx_in_blk = 0; k_idx_in_blk < k_blk_len; k_idx_in_blk += SubBlkLen) {
            // load A row vector elements

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `else`

```
                });
            } else {
                const float32x4_t offset_v = vdupq_n_f32(fp32_conversion::offset + 8.0f);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `enough`

```

            // load `SubBlkLen` elements from A, padded with 0's if there aren't enough
            const size_t k_subblk_len = std::min(k_blk_len - ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ensure`

```
            for (size_t kk = 0; kk < kklen; kk += 16) {
                // zero out the 16x16 block in Dst first to ensure zero padding
              ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `existing`

```

        // update existing amax
        amax = std::max(amax, vmaxvq_f32(abs_a[0]));
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `exponent`

```
constexpr uint16_t float_high_half_template = 0b0'10000011'0000000;
//                                           sign|exponent|partial mantissa
//    ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## F

### `FoldAccumulators`

```
MLAS_FORCEINLINE float32x4_t
FoldAccumulators(float32x4_t a0, float32x4_t a1, float32x4_t a2, float32x4_t a3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `For`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `FpData`

```
    size_t BlkLen,
    float* FpData,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `false`

```
    } else {
        SQ4BitGemmM1Kernel_CompFp32_Impl<false>(
            BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `find`

```

        // find amax of SubBlkLen elements
        for (size_t interval = SubBlkLen / 4 / 2; interval > 0; interval /= 2) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `first`

```
            for (size_t kk = 0; kk < kklen; kk += 16) {
                // zero out the 16x16 block in Dst first to ensure zero padding
              ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `float`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `float32x4_t`

```
MLAS_FORCEINLINE void
Transpose4x4(float32x4_t& a0, float32x4_t& a1, float32x4_t& a2, float32x4_t& a3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `float_high_half_template`

```
// The high 16 bits of an IEEE 754 32-bit float used as a template for creating float values.
constexpr uint16_t float_high_half_template = 0b0'100000...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `float_high_half_template_v`

```

const uint16x8_t float_high_half_template_v = vdupq_n_u16(float_high_half_template);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `floats`

```

            // `SubBlkLen` floats of B
            float32x4_t bv[NCols][4];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `for`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `forward`

```
{
    UnrolledLoopIterations(std::forward<IterationFn>(f), std::make_index_sequence<N>());
}
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `fp32_conversion`

```

namespace fp32_conversion
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `from`

```
// Manual conversion to float takes place in two steps:
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target flo...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `function`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## G

### `General`

```
//
// General helpers.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## H

### `HasZeroPoint`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `half`

```
// The high 16 bits of an IEEE 754 32-bit float used as a template for creating float values.
constexpr uint16_t float_high_half_template = 0b0'100000...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `handle`

```

    // handle 4 values at a time
    while (count > 3) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `helpers`

```
//
// General helpers.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `here`

```
//                                           sign|exponent|partial mantissa
//                                              +|131: 2^4|~~~~ <- 4 bits ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `high`

```

// The high 16 bits of an IEEE 754 32-bit float used as a template for creating float values.
constexpr uint16_t float_high_half_template = 0b0'10000...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## I

### `IEEE`

```

// The high 16 bits of an IEEE 754 32-bit float used as a template for creating float values.
constexpr uint16_t float_high_half_template = 0b0'10000...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Includes`

```

        [[maybe_unused]] float offset[NCols];  // Includes zero point and float conversion offset.
                                               // ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Indices`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `IterationFn`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Iterations`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `implementation`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `implements`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `include`

```

#include <arm_neon.h>

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `including`

```
    float scale[16];
    // float conversion offsets (including zero point) of blocks from 16 adjacent columns
    [[maybe_unused]] float offset[16]; ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `increment`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `increments`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `index`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `index_sequence`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `indices`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `instead`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `int`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `int32x4_t`

```

        int32x4_t a_s32[SubBlkLen / 4];
        UnrolledLoop<SubBlkLen / 4>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `int64_t`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `int8`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `int8_t`

```
                                         : (zp_packed & std::byte{0x0F});
                offset[i] = fp32_conversion::offset + std::to_integer<uint8_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `int8x16_t`

```
    for (; k < BlkLen; k += SubBlkLen) {
        const int8x16_t Zeros = vdupq_n_s8(0);
        UnrolledLoop<SubBlkLen / 16>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `integer`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `interval`

```
        // find amax of SubBlkLen elements
        for (size_t interval = SubBlkLen / 4 / 2; interval > 0; interval /= 2) {
            for (size_t i ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `into`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `iteration`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## K

### `Kernel`

```
void
SQ4BitGemmM1Kernel_CompFp32_Impl(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `k_blk`

```
            const size_t n = tid / BlockCountK;
            const size_t k_blk = tid % BlockCountK;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `k_blk_idx`

```
    while (n_cols_remaining > 15) {
        for (size_t k = 0, k_blk_idx = 0; k < CountK; k += BlkLen, ++k_blk_idx) {
            for (size_t nn = 0; ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `k_blk_len`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        const size_t k_blk_len = std::min(CountK - k, BlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `k_blks_remaining`

```

        size_t k_blks_remaining = BlockCountK;
        for (; k_blks_remaining > 1; k_blks_remaining -= 2) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `k_idx_in_blk`

```

        for (size_t k_idx_in_blk = 0; k_idx_in_blk < k_blk_len; k_idx_in_blk += SubBlkLen) {
            // load A row vector elements
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `k_subblk_len`

```
            // load `SubBlkLen` elements from A, padded with 0's if there aren't enough
            const size_t k_subblk_len = std::min(k_blk_len - k...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `kernel`

```

    sqnbitgemm_kernel_neon.h

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `kernels`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `kklen`

```

            const size_t kklen = std::min(CountK - k, BlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `LoadFloatData`

```
MLAS_FORCEINLINE void
LoadFloatData(const float* src, size_t count, float32x4_t (&dst)[Capacity / 4])
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `LowMask`

```

    const uint8x8_t LowMask = vdup_n_u8(0x0F);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `LowMaskU8x16`

```

    const uint8x16_t LowMaskU8x16 = vdupq_n_u8(0x0F);
    const uint8x8_t LowMaskU8x8 = vdup_n_u8(0x0F);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `LowMaskU8x8`

```
    const uint8x16_t LowMaskU8x16 = vdupq_n_u8(0x0F);
    const uint8x8_t LowMaskU8x8 = vdup_n_u8(0x0F);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `left`

```

            // shift left 3 and widen to 16 bits
            uint16x8_t bv_u16[NCols][2];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `less`

```
{
    MLAS_UNREFERENCED_PARAMETER(ComputeType);  // same size regardless of ComputeType

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `like`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `load`

```
        for (size_t k_idx_in_blk = 0; k_idx_in_blk < k_blk_len; k_idx_in_blk += SubBlkLen) {
            // load A row vector elements

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* in...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MLAS_SQNBIT_GEMM_COMPUTE_TYPE`

```
    size_t BlkLen,
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MLAS_SQNBIT_GEMM_DISPATCH`

```

const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchNeon = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    std::byte* PackedQuantBDataBegin,
    MLAS_THREADPOOL* ThreadPool
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(ComputeType);  // same size regardless of ComputeType

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Manual`

```

// Manual conversion to float takes place in two steps:
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Map`

```
// Manual conversion to float takes place in two steps:
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target flo...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MlasDivRoundup`

```

    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBi...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MlasQNBitBlkDataSizeInBytes`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MlasQNBitZeroPointsForBlksSizeInBytes`

```
    const size_t StrideQuantBScale = BlockCountK;
    const size_t StrideQuantBZeroPoint = MlasQNBitZeroPointsForBlksSizeInBytes<BlkBitWidth>(BlockCou...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MlasSQNBitGemmDispatchNeon`

```

const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchNeon = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `MlasTrySimpleParallel`

```

    MlasTrySimpleParallel(
        ThreadPool, Iterations,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `major`

```

// Block dequantize a 16 x NCols section of B from column major source to row major destination.
template <size_t NCols, bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `make_index_sequence`

```
{
    UnrolledLoopIterations(std::forward<IterationFn>(f), std::make_index_sequence<N>());
}
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `mantissa`

```
constexpr uint16_t float_high_half_template = 0b0'10000011'0000000;
//                                           sign|exponent|partial mantissa
//    ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `matrix`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `max`

```

    float amax = 0.0f;  // max of absolute values of A block

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `maybe_unused`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `min`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        const size_t k_blk_len = std::min(CountK - k, BlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `module`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `move`

```

        // move to next `NCols` columns

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `multiplication`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `multiply`

```

            // multiply by scale
            UnrolledLoop<NCols>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `must`

```
{
    static_assert(Capacity % 4 == 0, "Capacity must be divisible by 4.");

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## N

### `NCols`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `NEON`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `n_cols_remaining`

```

    size_t n_cols_remaining = CountN;
    while (n_cols_remaining > 15) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `namespace`

```

namespace
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `nblk`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `next`

```

        // increment pointers to next block
        QuantBData += MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `nullptr`

```

        if (BiasPtr != nullptr) {
            sum = vaddq_f32(sum, vld1q_f32(BiasPtr));
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## O

### `OffsetPtr`

```
    const float* QuantBColScalePtr,                    // pointer to NCols scales of adjacent columns
    [[maybe_unused]] const float* QuantBColOffse...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `offset`

```

            const size_t data_offset = n * BlockCountK * BlkDataSize + k_blk * BlkDataSize;
            const std::byte* QuantBData = QuantBDataBegin...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `offset_v`

```
                UnrolledLoop<NCols>([&](size_t i) {
                    const float32x4_t offset_v = vdupq_n_f32(offset[i]);
                    Unrol...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `offsets`

```
    const float* QuantBColScalePtr,                    // pointer to NCols scales of adjacent columns
    [[maybe_unused]] const float* QuantBColOffse...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `one`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `only`

```
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
                              ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `other`

```

            // increment other block pointers

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `out`

```
    //
    // Proceed down 16 column-wide regions of B. Dequantize and write output 16 x 16 elements at a time.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `output`

```
    //
    // Proceed down 16 column-wide regions of B. Dequantize and write output 16 x 16 elements at a time.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `over`

```

    // left over columns less than `NCols`?
    nblk += NCols;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## P

### `PackedQuantBData`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `PackedQuantBDataBegin`

```
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `PackedQuantBDataSize`

```
    const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBit...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `PerGemmWorkspaceSize`

```
size_t
SQ4BitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Proceed`

```
    //
    // Proceed down 16 column-wide regions of B. Dequantize and write output 16 x 16 elements at a time.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `pack`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `packing`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `padded`

```

            // load `SubBlkLen` elements from A, padded with 0's if there aren't enough
            const size_t k_subblk_len = std::min(k_blk_len - ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `padding`

```
            for (size_t kk = 0; kk < kklen; kk += 16) {
                // zero out the 16x16 block in Dst first to ensure zero padding
              ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `partial`

```
constexpr uint16_t float_high_half_template = 0b0'10000011'0000000;
//                                           sign|exponent|partial mantissa
//    ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `per`

```
    const size_t BlkDataSize = MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    const size_t Iterations = N * BlockCountK;  // one iteration per ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `place`

```

// Manual conversion to float takes place in two steps:
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `placed`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `point`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `pointer`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `pointers`

```

        // increment pointers to next block
        QuantBData += MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `process`

```

    // process blocks in 32-element sub-blocks
    const size_t SubBlksPerBlk = BlkLen / 32;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `product`

```

            // quantized dot product
            const int32x4_t dot0 = vdotq_s32(vdupq_n_s32(0), av0, bv0);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ptrdiff_t`

```
        ThreadPool, Iterations,
        [&](ptrdiff_t tid) {
            const size_t n = tid / BlockCountK;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## Q

### `Q4BitBlkDequantBForSgemm_CompFp32`

```
void
Q4BitBlkDequantBForSgemm_CompFp32_Impl(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Q4BitBlkDequantBForSgemm_CompFp32_Impl`

```
void
Q4BitBlkDequantBForSgemm_CompFp32_Impl(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Q4BitBlkDequantB_16xNCols`

```
MLAS_FORCEINLINE void
Q4BitBlkDequantB_16xNCols(
    const std::byte* QuantBDataPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Q8BlkAlignment`

```
        case CompInt8: {
            return Q8BlkAlignment();
        }
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Q8BlkData`

```

    int8_t* QuantAData = Q8BlkData(QuantA);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Q8BlkScale`

```

    Q8BlkScale(QuantA) = scale;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Q8BlkSize`

```
            const size_t BlockCountK = MlasDivRoundup(K, BlkLen);
            const size_t PerGemmWorkspaceSize = M * BlockCountK * Q8BlkSize(BlkLen);...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantA`

```
    size_t ElementCount,
    std::byte* QuantA
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantABlk0`

```
        for (; k_blks_remaining > 1; k_blks_remaining -= 2) {
            const std::byte* QuantABlk0 = QuantAPtr;
            const std::byte* QuantA...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantABlk1`

```
            const std::byte* QuantABlk0 = QuantAPtr;
            const std::byte* QuantABlk1 = QuantABlk0 + Q8BlkSize(BlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantABlkPtr`

```
    const float* ADataBlkPtr = A;
    std::byte* QuantABlkPtr = QuantA;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantAData`

```

    int8_t* QuantAData = Q8BlkData(QuantA);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantADataPtr`

```

            const int8_t* QuantADataPtr = Q8BlkData(QuantAPtr);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantAPtr`

```
    for (size_t n = 0; n < CountN; ++n) {
        const std::byte* QuantAPtr = QuantA;
        const std::byte* QuantBDataPtr = QuantBDataColPtr;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBColOffsetPtr`

```
    const float* QuantBColScalePtr,                    // pointer to NCols scales of adjacent columns
    [[maybe_unused]] const float* QuantBColOffse...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBColScalePtr`

```
    size_t StrideQuantBData,
    const float* QuantBColScalePtr,                    // pointer to NCols scales of adjacent columns
    [[maybe_unused]...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBData`

```
size_t
SQ4BitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBDataBegin`

```
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType,
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBDataCol`

```
    const float* ARowPtr,
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBDataColPtr`

```
    const float* ARowPtr,
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBDataPtr`

```
Q4BitBlkDequantB_16xNCols(
    const std::byte* QuantBDataPtr,
    size_t StrideQuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBScale`

```
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBScaleCol`

```
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBScaleColPtr`

```
    const std::byte* QuantBDataColPtr,
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBScalePtr`

```
        const std::byte* QuantBDataPtr = QuantBDataColPtr;
        const float* QuantBScalePtr = QuantBScaleColPtr;
        const std::byte* QuantBZer...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
    float* SumPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBZeroPointCol`

```
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
    float* SumPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBZeroPointColPtr`

```
    const float* QuantBScaleColPtr,
    const std::byte* QuantBZeroPointColPtr,
    float* SumPtr,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBZeroPointIdx`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantBZeroPointPtr`

```
        const float* QuantBScalePtr = QuantBScaleColPtr;
        const std::byte* QuantBZeroPointPtr = QuantBZeroPointColPtr;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantizeARow_CompInt8`

```
void
QuantizeARow_CompInt8(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `QuantizeBlock`

```
MLAS_FORCEINLINE void
QuantizeBlock(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Quantized`

```
//
// Quantized B data packing function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `quantization`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `quantized`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## R

### `range`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `range_max`

```

    constexpr float range_max = (1 << 7) - 1;
    const float scale = amax / range_max;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `regardless`

```
{
    MLAS_UNREFERENCED_PARAMETER(ComputeType);  // same size regardless of ComputeType

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `regions`

```
    //
    // Proceed down 16 column-wide regions of B. Dequantize and write output 16 x 16 elements at a time.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `reinterpret`

```
    // a0_0 a1_0 a2_0 a3_0
    a0 = vreinterpretq_f32_f64(vzip1q_f64(vreinterpretq_f64_f32(b0), vreinterpretq_f64_f32(b2)));
    // a0_1 a1_1 a2_1 a3_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `reinterpret_cast`

```
                bv_packed[i] = vld1_u8(
                    reinterpret_cast<const uint8_t*>(QuantBData) + i * StrideQuantBData + b_data_block_offset
...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `remaining`

```

    // handle remaining values
    if (count > 0) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `result`

```
//    target float bits.
// 2. Subtract the conversion offset of 16 from the float result.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `return`

```
    const size_t PackedQuantBDataSize = N * BlockCountK * MlasQNBitBlkDataSizeInBytes(BlkBitWidth, BlkLen);
    return PackedQuantBDataSize;
}
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `row`

```
        for (size_t k_idx_in_blk = 0; k_idx_in_blk < k_blk_len; k_idx_in_blk += SubBlkLen) {
            // load A row vector elements

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## S

### `SQ4BitGemmM1Kernel_CompFp32`

```
void
SQ4BitGemmM1Kernel_CompFp32_Impl(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompFp32_Impl`

```
void
SQ4BitGemmM1Kernel_CompFp32_Impl(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8`

```
void
SQ4BitGemmM1Kernel_CompInt8_Impl_BlkLen16(
    const std::byte* QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_DispatchOnBlkLen`

```
MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompInt8_DispatchOnBlkLen(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_Impl_BlkLen16`

```
void
SQ4BitGemmM1Kernel_CompInt8_Impl_BlkLen16(
    const std::byte* QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_Impl_BlkLen32`

```
void
SQ4BitGemmM1Kernel_CompInt8_Impl_BlkLen32(
    const std::byte* QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_Impl_BlkLenGreaterThan32`

```
void
SQ4BitGemmM1Kernel_CompInt8_Impl_BlkLenGreaterThan32(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmPackQuantBData`

```
size_t
SQ4BitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmPackQuantBDataSize`

```
size_t
SQ4BitGemmPackQuantBDataSize(
    size_t N,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment`

```
size_t
SQ4BitGemmPerGemmWorkspaceAlignment(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize`

```
size_t
SQ4BitGemmPerGemmWorkspaceSize(
    size_t M,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ScalePtr`

```
    size_t StrideQuantBData,
    const float* QuantBColScalePtr,                    // pointer to NCols scales of adjacent columns
    [[maybe_unused]...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Scan`

```
    //
    // Scan block values first to determine scale.
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `StrideQuantBData`

```
    size_t CountK,
    size_t StrideQuantBData,
    size_t StrideQuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `StrideQuantBScale`

```
    size_t StrideQuantBData,
    size_t StrideQuantBScale,
    size_t StrideQuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `StrideQuantBZeroPoint`

```
    size_t StrideQuantBScale,
    size_t StrideQuantBZeroPoint,
    const float* BiasPtr
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SubBlkBytePairCount`

```
    const size_t SubBlkDataSize = SubBlkLen / 2;
    const size_t SubBlkBytePairCount = SubBlkLen / 4;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SubBlkDataSize`

```

    const size_t SubBlkDataSize = SubBlkLen / 2;
    const size_t SubBlkBytePairCount = SubBlkLen / 4;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SubBlkElementCount`

```
    for (k = 0; k < ElementCount; k += SubBlkLen) {
        const size_t SubBlkElementCount = std::min(ElementCount - k, SubBlkLen);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SubBlkLen`

```

    const size_t SubBlkLen = (ComputeType == CompInt8)
                                 ? ((BlkLen == 16) ? 16 : 32)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SubBlksPerBlk`

```
    // process blocks in 32-element sub-blocks
    const size_t SubBlksPerBlk = BlkLen / 32;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Subtract`

```
//    target float bits.
// 2. Subtract the conversion offset of 16 from the float result.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `SumPtr`

```
    const std::byte* QuantBZeroPointColPtr,
    float* SumPtr,
    size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `same`

```
{
    MLAS_UNREFERENCED_PARAMETER(ComputeType);  // same size regardless of ComputeType

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `scale`

```

        float scale[NCols];
        UnrolledLoop<NCols>(
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `scale0`

```
            // compute combined scale
            const float32x4_t scale0 = vdupq_n_f32(Q8BlkScale(QuantABlk0) * QuantBScalePtr[0]);
            cons...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `scale1`

```
            const float32x4_t scale0 = vdupq_n_f32(Q8BlkScale(QuantABlk0) * QuantBScalePtr[0]);
            const float32x4_t scale1 = vdupq_n_f32(Q8B...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `scale_reciprocal`

```
    const float scale = amax / range_max;
    const float scale_reciprocal = scale != 0.0f ? 1.0f / scale : 0.0f;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `scale_v`

```
            UnrolledLoop<NCols>([&](size_t i) {
                const float32x4_t scale_v = vdupq_n_f32(scale[i]);
                UnrolledLoop<4>([&]...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `scales`

```
    size_t StrideQuantBData,
    const float* QuantBColScalePtr,                    // pointer to NCols scales of adjacent columns
    [[maybe_unused]...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `section`

```

// Block dequantize a 16 x NCols section of B from column major source to row major destination.
template <size_t NCols, bool HasZeroPoint>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `shift`

```

            // shift left 3 and widen to 16 bits
            uint16x8_t bv_u16[NCols][2];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `sign`

```
constexpr uint16_t float_high_half_template = 0b0'10000011'0000000;
//                                           sign|exponent|partial mantissa
//    ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `size`

```

size_t
SQ4BitGemmPackQuantBDataSize(
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `size_t`

```

size_t
SQ4BitGemmPackQuantBDataSize(
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `source`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `sqnbitgemm`

```

    sqnbitgemm_kernel_neon.h

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `sqnbitgemm_kernel_neon`

```

    sqnbitgemm_kernel_neon.h

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `sqnbitgemm_q8_block`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_q8_block.h"

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `src`

```
    //
    // src: | v0 v1 | v2 v3 | v4 v5 | v6 v7 | v8 v9 | vA vB | vC vD | vE vF |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `src0`

```
                for (size_t byte_pair_idx = 0; byte_pair_idx < SubBlkBytePairCount; ++byte_pair_idx) {
                    const std::byte src0 = Quan...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `src1`

```
                    const std::byte src0 = QuantBData[byte_pair_idx];
                    const std::byte src1 = QuantBData[byte_pair_idx + SubBlkData...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `static_assert`

```
{
    static_assert(Capacity % 4 == 0, "Capacity must be divisible by 4.");

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `static_cast`

```

    int64_t nblk = static_cast<int64_t>(CountN) - NCols;

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `std`

```
    MLAS_SQNBIT_GEMM_COMPUTE_TYPE ComputeType,
    const std::byte* QuantBDataBegin,
    std::byte* PackedQuantBDataBegin,
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `steps`

```

// Manual conversion to float takes place in two steps:
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `structure`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `sub`

```
            // load `SubBlkLen` elements from A, padded with 0's if there aren't enough
            const size_t k_subblk_len = std::min(k_blk_len - k...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `sub_blk_idx`

```

            for (size_t sub_blk_idx = 0; sub_blk_idx < SubBlksPerBlk; sub_blk_idx += 2) {
                // load A
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `subtract`

```

            // subtract float conversion offset and zero point
            if constexpr (HasZeroPoint) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `sum`

```
    if constexpr (NCols == 4) {
        float32x4_t sum = FoldAccumulators(acc[0], acc[1], acc[2], acc[3]);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `switch`

```

    switch(ComputeType) {
        case CompInt8: {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## T

### `The`

```

// The high 16 bits of an IEEE 754 32-bit float used as a template for creating float values.
constexpr uint16_t float_high_half_template = 0b0'10000...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `This`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for ARM NEON.
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `ThreadPool`

```
    std::byte* PackedQuantBDataBegin,
    MLAS_THREADPOOL* ThreadPool
)
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Transpose4x4`

```
MLAS_FORCEINLINE void
Transpose4x4(float32x4_t& a0, float32x4_t& a1, float32x4_t& a2, float32x4_t& a3)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `takes`

```

// Manual conversion to float takes place in two steps:
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `target`

```
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
//    This target float range is convenient because the 4-bit source values c...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `template`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `than`

```

    // left over columns less than `NCols`?
    nblk += NCols;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `there`

```

            // load `SubBlkLen` elements from A, padded with 0's if there aren't enough
            const size_t k_subblk_len = std::min(k_blk_len - ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `this`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `tid`

```
        ThreadPool, Iterations,
        [&](ptrdiff_t tid) {
            const size_t n = tid / BlockCountK;
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `time`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `to_integer`

```
                                         : (zp_packed & std::byte{0x0F});
                offset[i] = fp32_conversion::offset + std::to_integer<uint8_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `track`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `transposed`

```

    // write, transposed, 16 x NCols values
    if constexpr (NCols == 4) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `true`

```
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index instead of a pointer
                              ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `two`

```

// Manual conversion to float takes place in two steps:
// 1. Map 4-bit values from [0, 15] to float values from [16.0f, 31.0f].
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `typename`

```

template <typename IterationFn, size_t... Indices>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## U

### `UnrolledLoop`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `UnrolledLoopIterations`

```
MLAS_FORCEINLINE void
UnrolledLoopIterations(IterationFn&& f, std::index_sequence<Indices...> /* indices */)
{
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `uint16_t`

```
// The high 16 bits of an IEEE 754 32-bit float used as a template for creating float values.
constexpr uint16_t float_high_half_template = 0b0'100000...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `uint16x8_t`

```

const uint16x8_t float_high_half_template_v = vdupq_n_u16(float_high_half_template);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `uint8_t`

```
                                         : (zp_packed & std::byte{0x0F});
                offset[i] = fp32_conversion::offset + std::to_integer<uint8_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `uint8x16_t`

```

    const uint8x16_t LowMaskU8x16 = vdupq_n_u8(0x0F);
    const uint8x8_t LowMaskU8x8 = vdup_n_u8(0x0F);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `uint8x8_t`

```

    const uint8x8_t LowMask = vdup_n_u8(0x0F);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `update`

```

        // update existing amax
        amax = std::max(amax, vmaxvq_f32(abs_a[0]));
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `used`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `utility`

```
#include <cassert>
#include <utility>

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## V

### `v14`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `v15`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `v16`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `v17`

```
    //   =>
    // dst: | v0  v16 | v1  v17 | ... | v14 v30 | v15 v31 |
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `v28`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `v29`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `v30`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `v31`

```
    //
    // src: | v0  v1  | v2  v3  | ... | v28 v29 | v30 v31 |
    //   =>
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vabsq_f32`

```
        UnrolledLoop<SubBlkLen / 4>([&](size_t i) {
            abs_a[i] = vabsq_f32(a[i]);
        });
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vaddq_f32`

```
    Transpose4x4(a0, a1, a2, a3);
    return vaddq_f32(vaddq_f32(a0, a1), vaddq_f32(a2, a3));
}
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vaddvq_f32`

```
        for (size_t i = 0; i < NCols; ++i) {
            SumPtr[i] = vaddvq_f32(acc[i]);
            if (BiasPtr != nullptr) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `values`

```
    //
    // For SubBlkLen == 16, pack 16 4-bit values (8 bytes) at a time like this:
    //
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vand_u8`

```
            UnrolledLoop<NCols>([&](size_t i) {
                bv_u8[i][0] = vand_u8(bv_packed[i], LowMask);
                bv_u8[i][1] = vshr_n_u8(...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vandq_u8`

```

            const uint8x16_t bv_lo01 = vandq_u8(bv_packed01, LowMaskU8x16);
            const uint8x16_t bv_hi01 = vshrq_n_u8(bv_packed01, 4);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vcombine_u8`

```

            int8x16_t bv0 = vreinterpretq_s8_u8(vcombine_u8(vget_low_u8(bv_lo01), vget_low_u8(bv_hi01)));
            int8x16_t bv1 = vreinterpretq_s...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vcvtaq_s32_f32`

```
        UnrolledLoop<SubBlkLen / 4>([&](size_t i) {
            a_s32[i] = vcvtaq_s32_f32(a[i]);
        });
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vcvtq_f32_s32`

```
            // convert to float
            const float32x4_t dot_f32_0 = vcvtq_f32_s32(dot0);
            const float32x4_t dot_f32_1 = vcvtq_f32_s32...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vdotq_s32`

```
            // quantized dot product
            const int32x4_t dot0 = vdotq_s32(vdupq_n_s32(0), av0, bv0);
            const int32x4_t dot1 = vdotq_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vdup_n_u8`

```

    const uint8x8_t LowMask = vdup_n_u8(0x0F);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_f32`

```
                UnrolledLoop<NCols>([&](size_t i) {
                    const float32x4_t offset_v = vdupq_n_f32(offset[i]);
                    Unrol...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_s32`

```
            // quantized dot product
            const int32x4_t dot0 = vdotq_s32(vdupq_n_s32(0), av0, bv0);
            const int32x4_t dot1 = vdotq_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_s8`

```
    for (; k < BlkLen; k += SubBlkLen) {
        const int8x16_t Zeros = vdupq_n_s8(0);
        UnrolledLoop<SubBlkLen / 16>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_u16`

```

const uint16x8_t float_high_half_template_v = vdupq_n_u16(float_high_half_template);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vdupq_n_u8`

```

    const uint8x16_t LowMaskU8x16 = vdupq_n_u8(0x0F);
    const uint8x8_t LowMaskU8x8 = vdup_n_u8(0x0F);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vector`

```

    size_t vi = 0;  // vector index

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vectors`

```

            // load B column vectors
            uint8x8_t bv_packed[NCols];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vfmaq_f32`

```
            UnrolledLoop<4>([&](size_t j) {
                UnrolledLoop<NCols>([&](size_t i) { acc[i] = vfmaq_f32(acc[i], av[j], bv[i][j]); });
     ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vget_high_u8`

```
            int8x16_t bv0 = vreinterpretq_s8_u8(vcombine_u8(vget_low_u8(bv_lo01), vget_low_u8(bv_hi01)));
            int8x16_t bv1 = vreinterpretq_s8...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vget_low_u16`

```
                constexpr int shift = 16;
                bv[i][0] = vreinterpretq_f32_u32(vshll_n_u16(vget_low_u16(bv_u16[i][0]), shift));
          ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vget_low_u8`

```

            int8x16_t bv0 = vreinterpretq_s8_u8(vcombine_u8(vget_low_u8(bv_lo01), vget_low_u8(bv_hi01)));
            int8x16_t bv1 = vreinterpretq_s...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vgetq_lane_f32`

```
            UnrolledLoop<4>([&](size_t j) {
                DstColPtr[(j * 4 + 0) * 16 + i] = vgetq_lane_f32(bv[i][j], 0);
                DstColPtr[(...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vgetq_lane_s32`

```
        UnrolledLoop<SubBlkLen / 4>([&](size_t i) {
            QuantAData[k + i * 4 + 0] = static_cast<int8_t>(vgetq_lane_s32(a_s32[i], 0));
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vld1_u8`

```
            UnrolledLoop<NCols>([&](size_t i) {
                bv_packed[i] = vld1_u8(
                    reinterpret_cast<const uint8_t*>(QuantBDat...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vld1q_f32`

```
    while (count > 3) {
        dst[vi] = vld1q_f32(src);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vld1q_s8`

```
            // load A
            const int8x16_t av0 = vld1q_s8(Q8BlkData(QuantABlk0));
            const int8x16_t av1 = vld1q_s8(Q8BlkData(QuantABl...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vld1q_u8`

```
            // load B
            const uint8x16_t bv_packed01 = vld1q_u8(reinterpret_cast<const uint8_t*>(QuantBDataPtr));

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vmaxq_f32`

```
            for (size_t i = 0; i < interval; ++i) {
                abs_a[i] = vmaxq_f32(abs_a[i], abs_a[i + interval]);
            }
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vmaxvq_f32`

```
        // update existing amax
        amax = std::max(amax, vmaxvq_f32(abs_a[0]));
    }
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vmulq_f32`

```
                const float32x4_t scale_v = vdupq_n_f32(scale[i]);
                UnrolledLoop<4>([&](size_t j) { bv[i][j] = vmulq_f32(bv[i][j], scal...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vmulq_n_f32`

```
        UnrolledLoop<SubBlkLen / 4>([&](size_t i) {
            a[i] = vmulq_n_f32(a[i], scale_reciprocal);
        });
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `void`

```

void
SQ4BitGemmPackQuantBData(
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vorrq_u16`

```
            UnrolledLoop<NCols>([&](size_t i) {
                bv_u16[i][0] = vorrq_u16(bv_u16[i][0], fp32_conversion::float_high_half_template_v);
 ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_f32_f64`

```
    // a0_0 a1_0 a2_0 a3_0
    a0 = vreinterpretq_f32_f64(vzip1q_f64(vreinterpretq_f64_f32(b0), vreinterpretq_f64_f32(b2)));
    // a0_1 a1_1 a2_1 a3_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_f32_u32`

```
                constexpr int shift = 16;
                bv[i][0] = vreinterpretq_f32_u32(vshll_n_u16(vget_low_u16(bv_u16[i][0]), shift));
          ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_f64_f32`

```
    // a0_0 a1_0 a2_0 a3_0
    a0 = vreinterpretq_f32_f64(vzip1q_f64(vreinterpretq_f64_f32(b0), vreinterpretq_f64_f32(b2)));
    // a0_1 a1_1 a2_1 a3_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vreinterpretq_s8_u8`

```

            int8x16_t bv0 = vreinterpretq_s8_u8(vcombine_u8(vget_low_u8(bv_lo01), vget_low_u8(bv_hi01)));
            int8x16_t bv1 = vreinterpretq_s...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vsetq_lane_f32`

```
    if (count > 0) {
        dst[vi] = vsetq_lane_f32(src[0], dst[vi], 0);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vshll_high_n_u16`

```
                bv[i][0] = vreinterpretq_f32_u32(vshll_n_u16(vget_low_u16(bv_u16[i][0]), shift));
                bv[i][1] = vreinterpretq_f32_u32(vsh...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vshll_n_u16`

```
                constexpr int shift = 16;
                bv[i][0] = vreinterpretq_f32_u32(vshll_n_u16(vget_low_u16(bv_u16[i][0]), shift));
          ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vshll_n_u8`

```
                constexpr int shift = 3;
                bv_u16[i][0] = vshll_n_u8(bv_u8[i][0], shift);
                bv_u16[i][1] = vshll_n_u8(bv_u...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vshr_n_u8`

```
                bv_u8[i][0] = vand_u8(bv_packed[i], LowMask);
                bv_u8[i][1] = vshr_n_u8(bv_packed[i], 4);
            });
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vshrq_n_u8`

```
            const uint8x16_t bv_lo01 = vandq_u8(bv_packed01, LowMaskU8x16);
            const uint8x16_t bv_hi01 = vshrq_n_u8(bv_packed01, 4);

```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vst1q_f32`

```

        vst1q_f32(SumPtr, sum);
    } else {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vst1q_s8`

```
        UnrolledLoop<SubBlkLen / 16>([&](size_t i) {
            vst1q_s8(QuantAData + k + i * 16, Zeros);
        });
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vsubq_f32`

```
                    const float32x4_t offset_v = vdupq_n_f32(offset[i]);
                    UnrolledLoop<4>([&](size_t j) { bv[i][j] = vsubq_f32(bv[i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vsubq_s8`

```
            // subtract B zero point
            bv0 = vsubq_s8(bv0, bzp0);
            bv1 = vsubq_s8(bv1, bzp1);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vzip1q_f32`

```

    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vzip1q_f64`

```
    // a0_0 a1_0 a2_0 a3_0
    a0 = vreinterpretq_f32_f64(vzip1q_f64(vreinterpretq_f64_f32(b0), vreinterpretq_f64_f32(b2)));
    // a0_1 a1_1 a2_1 a3_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vzip2q_f32`

```
    float32x4_t b0 = vzip1q_f32(a0, a1);  // a0_0 a1_0 a0_1 a1_1
    float32x4_t b1 = vzip2q_f32(a0, a1);  // a0_2 a1_2 a0_3 a1_3
    float32x4_t b2 =...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `vzip2q_f64`

```
    // a0_1 a1_1 a2_1 a3_1
    a1 = vreinterpretq_f32_f64(vzip2q_f64(vreinterpretq_f64_f32(b0), vreinterpretq_f64_f32(b2)));
    // a0_2 a1_2 a3_2 a3_...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## W

### `Workspace`

```
//
// Workspace size calculation function implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `while`

```
    // handle 4 values at a time
    while (count > 3) {
        dst[vi] = vld1q_f32(src);
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `wide`

```

            // shift left 3 and widen to 16 bits
            uint16x8_t bv_u16[NCols][2];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `widen`

```

            // shift left 3 and widen to 16 bits
            uint16x8_t bv_u16[NCols][2];
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `with`

```
    const float* QuantBScale = QuantBScaleColPtr;
    [[maybe_unused]] size_t QuantBZeroPointIdx = 0;  // track half byte increments with this index i...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `workspace`

```
        case CompInt8: {
            // workspace buffer is used for block quantization of A to int8
            const size_t BlockCountK = MlasDivRou...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `write`

```

    // write, transposed, 16 x NCols values
    if constexpr (NCols == 4) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


## Z

### `Zero`

```

template <size_t NCols, bool HasZeroPoint>
MLAS_FORCEINLINE void
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `Zeros`

```
    for (; k < BlkLen; k += SubBlkLen) {
        const int8x16_t Zeros = vdupq_n_s8(0);
        UnrolledLoop<SubBlkLen / 16>([&](size_t i) {
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `zero`

```

        [[maybe_unused]] float offset[NCols];  // Includes zero point and float conversion offset.
                                               // ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `zero_v`

```
                // zero out the 16x16 block in Dst first to ensure zero padding
                const float32x4_t zero_v = vdupq_n_f32(0.0f);
        ...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)

### `zp_packed`

```
            UnrolledLoop<NCols>([&](size_t i) {
                const std::byte zp_packed =
                    QuantBZeroPointColPtr[i * StrideQuantB...
```

[↑ Back to docs](sqnbitgemm_kernel_neon_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
