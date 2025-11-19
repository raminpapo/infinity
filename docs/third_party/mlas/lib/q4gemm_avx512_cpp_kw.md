# Keywords Index: q4gemm_avx512.cpp

**Source:** `third_party/mlas/lib/q4gemm_avx512.cpp`
**Total Keywords:** 459

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `AddBiasAvx`

```
void
AddBiasAvx<MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>(
    const float* Bias,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `a_bytes`

```
                    // Load A row vector
                    const __m256i a_bytes = _mm256_loadu_si256((const __m256i*)ablob);
                    ab...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `a_scale`

```
            for (size_t k = 0; k < CountK; k += Q4Type::BlkLen) {
                const float a_scale = *reinterpret_cast<const float*>(ablob);
      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `ablob`

```
            __m256 acc_lo3 = _mm256_setzero_ps();
            const int8_t* ablob = QuantA;
            const auto* b = b_col;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `abs`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc0`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc1`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc2`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc3`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_hi01`

```
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
    __m512 acc_lo23 = _mm512_unpacklo_ps(a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_hi0123`

```
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23)));
    __m512 acc_hi0123 = _mm512_castpd_ps(
        _mm512_unpackhi...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_hi23`

```
    __m512 acc_lo23 = _mm512_unpacklo_ps(acc2, acc3);
    __m512 acc_hi23 = _mm512_unpackhi_ps(acc2, acc3);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo`

```
{
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo0`

```
{
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo01`

```
{
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo0123`

```

    __m512 acc_lo0123 = _mm512_castpd_ps(
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23)));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo1`

```
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
            __m512 acc_lo2 = _mm512_setzero_ps();
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo2`

```
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
    __m512 acc_lo23 = _mm512_unpacklo_ps(acc2, acc3);
    __m512 acc_hi23 = _mm512_unpackhi_ps(a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo23`

```
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
    __m512 acc_lo23 = _mm512_unpacklo_ps(acc2, acc3);
    __m512 acc_hi23 = _mm512_unpackhi_ps(a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_lo3`

```
            __m512 acc_lo2 = _mm512_setzero_ps();
            __m512 acc_lo3 = _mm512_setzero_ps();
            const auto* b = b_col;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_x`

```

            __m128 acc_x = FoldAccumulators(acc_lo0, acc_lo1, acc_lo2, acc_lo3);
            if (Bias != nullptr) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `acc_y`

```

    __m256 acc_y =
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `all`

```
    memory.
    Specificially on x64 avx512
--*/
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `also`

```
                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also neg...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `and`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `array`

```

                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `assumption`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `auto`

```
    for (size_t m = 0; m < CountM; m++) {
        const auto* b_col = PackedB;
        auto* sum_ptr = C;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `av_hi`

```
                    mask = mask >> 16;
                    __m512 av_hi = mask == 0 ? _mm512_setzero_ps()
                                            ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `av_lo`

```
                    uint32_t mask = 0xffffffff >> (MLAS_QUANT4_BLK_UNIT - kklen);
                    __m512 av_lo = _mm512_maskz_loadu_ps(__mmask16(m...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `avx512`

```

    q4gemm_avx512.cpp

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## B

### `Bias`

```
    size_t ldc,
    const float* Bias
    )
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `BlkLen`

```
    static_assert(MLAS_QUANT4_BLK_UNIT == 32);
    static_assert(Q4Type::BlkLen % MLAS_QUANT4_BLK_UNIT == 0);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `BlkQ4DequantBAvx512f`

```
void
BlkQ4DequantBAvx512f(
    float* FpData, const uint8_t* PackedB, size_t CountN, size_t CountK, size_t ldb)
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `BlkQ4Sym128`

```
            return BlkQ4DequantBAvx512f<MLAS_Q4TYPE_BLK2>(FpData, PackedB, CountN, CountK, ldb);
        case BlkQ4Sym128:
            return BlkQ4Deq...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `BlkQ4Sym64`

```
            return BlkQ4DequantBAvx512f<MLAS_Q4TYPE_BLK1>(FpData, PackedB, CountN, CountK, ldb);
        case BlkQ4Sym64:
            return BlkQ4Dequ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `BlkQ4Zp8`

```
    switch (QType) {
        case BlkQ4Zp8:
            return BlkQ4DequantBAvx512f<MLAS_Q4TYPE_BLK1>(FpData, PackedB, CountN, CountK, ldb);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `BlobSize`

```

                b += Q4Type::BlobSize;
            }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Block`

```
////////////////////////////////////////////////////////////
//  Block int8 quantization, currently we only
//  implement symmetric quant, with no zer...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b0ptr`

```

                const __m128i* b0ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b);
                const __m128i* b1ptr = (const __m128i*)MlasQ4BlkData...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b1ptr`

```
                const __m128i* b0ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b);
                const __m128i* b1ptr = (const __m128i*)MlasQ4BlkData<...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b2ptr`

```
                const __m128i* b1ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb);
                const __m128i* b2ptr = (const __m128i*)MlasQ4Bl...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b3ptr`

```
                const __m128i* b2ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 2);
                const __m128i* b3ptr = (const __m128i*)Mlas...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b4ptr`

```
            const __m128i* b3ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 3);
            const __m128i* b4ptr = (const __m128i*)MlasQ4BlkDat...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b5ptr`

```
            const __m128i* b4ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 4);
            const __m128i* b5ptr = (const __m128i*)MlasQ4BlkDat...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b6ptr`

```
            const __m128i* b5ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 5);
            const __m128i* b6ptr = (const __m128i*)MlasQ4BlkDat...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b7ptr`

```
            const __m128i* b6ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 6);
            const __m128i* b7ptr = (const __m128i*)MlasQ4BlkDat...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b8ptr`

```
            const __m128i* b7ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 7);
            const __m128i* b8ptr = (const __m128i*)MlasQ4BlkDat...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b9ptr`

```
            const __m128i* b8ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 8);
            const __m128i* b9ptr = (const __m128i*)MlasQ4BlkDat...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b_bytes`

```
                        const __m128i bvi4 = _mm_loadu_si128(b_ptr[nn]++);
                        __m256i b_bytes = _mm256_set_m128i(_mm_srli_epi16(b...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b_col`

```
    for (size_t m = 0; m < CountM; m++) {
        const auto* b_col = PackedB;
        auto* sum_ptr = C;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `b_ptr`

```
                float scale_v[4];
                const __m128i* b_ptr[4];
                for (int64_t nn = 0; nn < nblk; nn++) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `baptr`

```
            const __m128i* b9ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 9);
            const __m128i* baptr = (const __m128i*)MlasQ4BlkDat...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `batch`

```
{
    // We process 32 quantized values in a batch.
    static_assert(MLAS_QUANT4_BLK_UNIT == 32);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bbptr`

```
            const __m128i* baptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 10);
            const __m128i* bbptr = (const __m128i*)MlasQ4BlkDa...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bcptr`

```
            const __m128i* bbptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 11);
            const __m128i* bcptr = (const __m128i*)MlasQ4BlkDa...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bdptr`

```
            const __m128i* bcptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 12);
            const __m128i* bdptr = (const __m128i*)MlasQ4BlkDa...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `beptr`

```
            const __m128i* bdptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 13);
            const __m128i* beptr = (const __m128i*)MlasQ4BlkDa...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bfptr`

```
            const __m128i* beptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b + ldb * 14);
            const __m128i* bfptr = (const __m128i*)MlasQ4BlkDa...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bias`

```
        auto* sum_ptr = C;
        const auto* bias_ptr = Bias;

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bias_ptr`

```
        auto* sum_ptr = C;
        const auto* bias_ptr = Bias;

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bit`

```

                    // Convert to 16-bit int
                    const __m256i vx16_lo0 =
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `blob`

```
MLAS_FORCEINLINE void
MlasQ80BlkQuantRow(const float* A, void* Qblob, size_t size)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `blobs`

```

                    // Load 4 B column vectors (quantized to int4 blobs)
                    const __m128i bvi4_0 = _mm_loadu_si128(b0ptr++);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `block`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `brief`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi`

```
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
                    __m512 bvf_hi0 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi0`

```
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
                    __m512 bvf_hi0 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi1`

```
                    __m512 bvf_lo1 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo1));
                    __m512 bvf_hi1 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi2`

```
                    __m512 bvf_lo2 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo2));
                    __m512 bvf_hi2 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi3`

```
                    __m512 bvf_lo3 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo3));
                    __m512 bvf_hi3 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi4`

```
                __m512 bvf_lo4 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
                __m512 bvf_hi4 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi5`

```
                __m512 bvf_lo5 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo1));
                __m512 bvf_hi5 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi6`

```
                __m512 bvf_lo6 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo2));
                __m512 bvf_hi6 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi7`

```
                __m512 bvf_lo7 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo3));
                __m512 bvf_hi7 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi8`

```
                __m512 bvf_lo8 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
                __m512 bvf_hi8 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hi9`

```
                __m512 bvf_lo9 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo1));
                __m512 bvf_hi9 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hia`

```
                __m512 bvf_loa = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo2));
                __m512 bvf_hia = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hib`

```
                __m512 bvf_lob = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo3));
                __m512 bvf_hib = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hic`

```
                __m512 bvf_loc = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
                __m512 bvf_hic = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hid`

```
                __m512 bvf_lod = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo1));
                __m512 bvf_hid = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hie`

```
                __m512 bvf_loe = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo2));
                __m512 bvf_hie = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_hif`

```
                __m512 bvf_lof = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo3));
                __m512 bvf_hif = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo`

```
                    // Convert to 32-bit int -> float 32
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
   ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo0`

```
                    // Convert to 32-bit int -> float 32
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
   ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo1`

```
                    __m512 bvf_hi0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi0));
                    __m512 bvf_lo1 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo2`

```
                    __m512 bvf_hi1 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi1));
                    __m512 bvf_lo2 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo3`

```
                    __m512 bvf_hi2 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi2));
                    __m512 bvf_lo3 = _mm512_cvtepi32_ps(_mm5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo4`

```
                // Convert to 32-bit int -> float 32
                __m512 bvf_lo4 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo5`

```
                __m512 bvf_hi4 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi0));
                __m512 bvf_lo5 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo6`

```
                __m512 bvf_hi5 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi1));
                __m512 bvf_lo6 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo7`

```
                __m512 bvf_hi6 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi2));
                __m512 bvf_lo7 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo8`

```
                // Convert to 32-bit int -> float 32
                __m512 bvf_lo8 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lo9`

```
                __m512 bvf_hi8 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi0));
                __m512 bvf_lo9 = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_loa`

```
                __m512 bvf_hi9 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi1));
                __m512 bvf_loa = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lob`

```
                __m512 bvf_hia = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi2));
                __m512 bvf_lob = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_loc`

```
                // Convert to 32-bit int -> float 32
                __m512 bvf_loc = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lod`

```
                __m512 bvf_hic = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi0));
                __m512 bvf_lod = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_loe`

```
                __m512 bvf_hid = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi1));
                __m512 bvf_loe = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvf_lof`

```
                __m512 bvf_hie = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_hi2));
                __m512 bvf_lof = _mm512_cvtepi32_ps(_mm512_cvtep...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4`

```
                    // Load B col vectors
                    const __m128i bvi4_0 = _mm_loadu_si128(b0ptr++);
                    const __m128i bvi4_...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_0`

```
                    // Load B col vectors
                    const __m128i bvi4_0 = _mm_loadu_si128(b0ptr++);
                    const __m128i bvi4_...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_1`

```
                    const __m128i bvi4_0 = _mm_loadu_si128(b0ptr++);
                    const __m128i bvi4_1 = _mm_loadu_si128(b1ptr++);
            ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_2`

```
                    const __m128i bvi4_1 = _mm_loadu_si128(b1ptr++);
                    const __m128i bvi4_2 = _mm_loadu_si128(b2ptr++);
            ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_3`

```
                    const __m128i bvi4_2 = _mm_loadu_si128(b2ptr++);
                    const __m128i bvi4_3 = _mm_loadu_si128(b3ptr++);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_4`

```
                // Load B col vectors
                const __m128i bvi4_4 = _mm_loadu_si128(b4ptr++);
                const __m128i bvi4_5 = _mm_load...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_5`

```
                const __m128i bvi4_4 = _mm_loadu_si128(b4ptr++);
                const __m128i bvi4_5 = _mm_loadu_si128(b5ptr++);
                cons...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_6`

```
                const __m128i bvi4_5 = _mm_loadu_si128(b5ptr++);
                const __m128i bvi4_6 = _mm_loadu_si128(b6ptr++);
                cons...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_7`

```
                const __m128i bvi4_6 = _mm_loadu_si128(b6ptr++);
                const __m128i bvi4_7 = _mm_loadu_si128(b7ptr++);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_8`

```
                // Load B col vectors
                const __m128i bvi4_8 = _mm_loadu_si128(b8ptr++);
                const __m128i bvi4_9 = _mm_load...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_9`

```
                const __m128i bvi4_8 = _mm_loadu_si128(b8ptr++);
                const __m128i bvi4_9 = _mm_loadu_si128(b9ptr++);
                cons...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_a`

```
                const __m128i bvi4_9 = _mm_loadu_si128(b9ptr++);
                const __m128i bvi4_a = _mm_loadu_si128(baptr++);
                cons...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_b`

```
                const __m128i bvi4_a = _mm_loadu_si128(baptr++);
                const __m128i bvi4_b = _mm_loadu_si128(bbptr++);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_c`

```
                // Load B col vectors
                const __m128i bvi4_c = _mm_loadu_si128(bcptr++);
                const __m128i bvi4_d = _mm_load...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_d`

```
                const __m128i bvi4_c = _mm_loadu_si128(bcptr++);
                const __m128i bvi4_d = _mm_loadu_si128(bdptr++);
                cons...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_e`

```
                const __m128i bvi4_d = _mm_loadu_si128(bdptr++);
                const __m128i bvi4_e = _mm_loadu_si128(beptr++);
                cons...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bvi4_f`

```
                const __m128i bvi4_e = _mm_loadu_si128(beptr++);
                const __m128i bvi4_f = _mm_loadu_si128(bfptr++);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `byte`

```

                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bytes`

```
                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bytes0`

```
                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bytes1`

```
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
                    __m256i bytes1 = _mm256_set_m128i(_mm_sr...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bytes2`

```
                    __m256i bytes1 = _mm256_set_m128i(_mm_srli_epi16(bvi4_1, 4), bvi4_1);
                    __m256i bytes2 = _mm256_set_m128i(_mm_sr...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `bytes3`

```
                    __m256i bytes2 = _mm256_set_m128i(_mm_srli_epi16(bvi4_2, 4), bvi4_2);
                    __m256i bytes3 = _mm256_set_m128i(_mm_sr...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## C

### `Compute`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Conversion`

```
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    /* Conversion to float is a no-op on x86-64 */
    return _mm_cvtss_f32(x3...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Convert`

```

                    // Convert to 16-bit int
                    const __m256i vx16_lo0 =
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `CountK`

```
    size_t CountN,
    size_t CountK,
    size_t lda,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `CountM`

```
    float* C,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `can`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `case`

```
    switch (QType) {
        case BlkQ4Zp8:
            return BlkQ4DequantBAvx512f<MLAS_Q4TYPE_BLK1>(FpData, PackedB, CountN, CountK, ldb);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `ceil`

```
{
    const size_t parts = (size_t)ceil(double(M) * K / (16.0 * 1024));
    const size_t TargetThreadCnt =
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `col`

```
    for (size_t m = 0; m < CountM; m++) {
        const auto* b_col = PackedB;
        auto* sum_ptr = C;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `column`

```

            // move to next 4 columns
            b_col += 4 * ldb;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `columns`

```

            // move to next 4 columns
            b_col += 4 * ldb;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `compensate`

```
                    // b vals to make it all positive, and then also negate the
                    // corresponding a vals to compensate
            ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `compressed`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `const`

```
struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
};
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `constexpr`

```
struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
};
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `corresponding`

```
                    // b vals to make it all positive, and then also negate the
                    // corresponding a vals to compensate
            ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `cpp`

```

    q4gemm_avx512.cpp

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `currently`

```
////////////////////////////////////////////////////////////
//  Block int8 quantization, currently we only
//  implement symmetric quant, with no zer...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## D

### `Dequantize`

```
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4Gemm...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `data`

```
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4Gemm...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `default`

```
            return BlkQ4DequantBAvx512f<MLAS_Q4TYPE_BLK4>(FpData, PackedB, CountN, CountK, ldb);
        default:
            return BlkQ4DequantBAvx5...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `dest`

```
Transpose16x16Avx512(
    float* dest,
    __m512i r0,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `double`

```
{
    const size_t parts = (size_t)ceil(double(M) * K / (16.0 * 1024));
    const size_t TargetThreadCnt =
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `dst`

```
        const __m512 mul = _mm512_set1_ps(inverse_scale);
        __m128i* dst = reinterpret_cast<__m128i*>(blob);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## E

### `eight`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `else`

```
                            _mm256_set1_epi8(MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(b + ldb * 3)));
                    } else {
                       ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `equivalent`

```
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4GemmUnPackB and then
 *        Mlas...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `expand`

```

                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## F

### `FoldAccumulators`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `For`

```
/**
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `FpData`

```
BlkQ4DequantBAvx512f(
    float* FpData, const uint8_t* PackedB, size_t CountN, size_t CountK, size_t ldb)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `float`

```
MlasQ4GemmKernelAvx512f(
    const float* A,
    const uint8_t* PackedB,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `floats`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `for`

```

    for (size_t m = 0; m < CountM; m++) {
        const auto* b_col = PackedB;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `fp32`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `from`

```

                    // Subtract zero-point from the integers
                    if constexpr (std::is_same_v<Q4Type, MLAS_Q4TYPE_BLK1>) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## H

### `Horizontally`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `hand`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## I

### `immintrin`

```
#include <type_traits>
#include <immintrin.h>

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `implement`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `implements`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `include`

```

#include "q4gemm.h"

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `inline`

```

static inline float
mm256_reduce_add_ps(__m256& x)
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `int`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `int32`

```
                    // Load A row vectors
                    uint32_t mask = 0xffffffff >> (MLAS_QUANT4_BLK_UNIT - kklen);
                    __m512...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `int4`

```

                    // Load 4 B column vectors (quantized to int4 blobs)
                    const __m128i bvi4_0 = _mm_loadu_si128(b0ptr++);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `int64_t`

```

        int64_t nblk = (int64_t)(CountN) - 4;
        while (nblk >= 0) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `int8`

```
    const float* A,
    const uint8_t* PackedB,
    float* C,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `int8_t`

```
    const float* A,
    const uint8_t* PackedB,
    float* C,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `integer`

```

                    // Subtract zero-point from the integers
                    if constexpr (std::is_same_v<Q4Type, MLAS_Q4TYPE_BLK1>) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `integers`

```

                    // Subtract zero-point from the integers
                    if constexpr (std::is_same_v<Q4Type, MLAS_Q4TYPE_BLK1>) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `into`

```

                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `intp`

```
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4Gemm...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `inverse_scale`

```

        const float inverse_scale = (maxScalar != 0.0f) ? 127.f / maxScalar : 0.0f;
        const __m512 mul = _mm512_set1_ps(inverse_scale);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `is_same_v`

```
                    // Subtract zero-point from the integers
                    if constexpr (std::is_same_v<Q4Type, MLAS_Q4TYPE_BLK1>) {
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## K

### `kernel`

```
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4GemmUnPackB and then
 *        Mlas...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `kklen`

```
                for (size_t kk = 0; kk < ck; kk += MLAS_QUANT4_BLK_UNIT) {
                    size_t kklen = std::min((size_t)MLAS_QUANT4_BLK_UNIT, c...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `klen`

```
                for (size_t kk = 0; kk < ck; kk += MLAS_QUANT4_BLK_UNIT) {
                    size_t kklen = std::min((size_t)MLAS_QUANT4_BLK_UNIT, c...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Load`

```

                    // Load A row vectors
                    uint32_t mask = 0xffffffff >> (MLAS_QUANT4_BLK_UNIT - kklen);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `lda`

```
    size_t CountK,
    size_t lda,
    size_t ldb,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `ldb`

```
    size_t lda,
    size_t ldb,
    size_t ldc,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `ldc`

```
    size_t ldb,
    size_t ldc,
    const float* Bias
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `left`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `less`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `linesize`

```
        std::max(std::min(parts, (size_t)MlasGetMaximumThreadCount(ThreadPool)), (size_t)1);
    const size_t linesize = MlasQ80BlkQuantSizeImpl<QType...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_BLK_QUANT_TYPE`

```
MlasBlkQ4DequantSgemmPackB(
    MLAS_BLK_QUANT_TYPE QType,
    float* FpData,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
 */
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_FPQ4GEMM_DISPATCH`

```

const MLAS_FPQ4GEMM_DISPATCH MlasFpQ4GemmDispatchAvx512 = {
    Q4Operations_avx512vnni
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI`

```

struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q4GEMM_OPERATION`

```

static MLAS_Q4GEMM_OPERATION* Q4Operations_avx512vnni[] = {
    MlasQ4GemmOperation<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q4TYPE_BLK0`

```
size_t
MlasQ4GemmKernel<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>(
    const float* A,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q4TYPE_BLK1`

```
                    // Subtract zero-point from the integers
                    if constexpr (std::is_same_v<Q4Type, MLAS_Q4TYPE_BLK1>) {
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q4TYPE_BLK2`

```
size_t
MlasQ4GemmKernel<MLAS_Q4TYPE_BLK2,MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>(
    const float* A,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q4TYPE_BLK4`

```
size_t
MlasQ4GemmKernel<MLAS_Q4TYPE_BLK4,MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>(
    const float* A,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q80_BLKQUANT`

```

static MLAS_Q80_BLKQUANT* Q80Quant_avx512vnni[] = {
    Q80BlkQuant<MLAS_Q4TYPE_BLK0>,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q8Q4GEMM_DISPATCH`

```

const MLAS_Q8Q4GEMM_DISPATCH MlasQ8Q4GemmDispatchAvx512vnni = {
    Q80Quant_avx512vnni,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_Q8Q4GEMM_OPERATION`

```

static MLAS_Q8Q4GEMM_OPERATION* Q8Q4Operations_avx512vnni[] = {
    MlasQ8Q4GemmOperation<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_QUANT4_BLK_UNIT`

```
    // We process 32 quantized values in a batch.
    static_assert(MLAS_QUANT4_BLK_UNIT == 32);
    static_assert(Q4Type::BlkLen % MLAS_QUANT4_BLK_UN...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MLAS_THREADPOOL`

```
void
Q80BlkQuant(void* Qblob, const float* A, size_t M, size_t K, size_t lda, MLAS_THREADPOOL* ThreadPool)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `M_stride`

```

    size_t M_stride = MlasDivRoundup(M, TargetThreadCnt);
    size_t threads = MlasDivRoundup(M, M_stride);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasBlkQ4DequantB`

```
MLAS_FORCEINLINE void
MlasBlkQ4DequantB<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>(
    float* FpData, const uint8_t* PackedB, size_t CountN...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasBlkQ4DequantSgemmPackB`

```
void
MlasBlkQ4DequantSgemmPackB(
    MLAS_BLK_QUANT_TYPE QType,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasDivRoundup`

```

    size_t M_stride = MlasDivRoundup(M, TargetThreadCnt);
    size_t threads = MlasDivRoundup(M, M_stride);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasFpQ4GemmDispatchAvx512`

```

const MLAS_FPQ4GEMM_DISPATCH MlasFpQ4GemmDispatchAvx512 = {
    Q4Operations_avx512vnni
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```
    const size_t TargetThreadCnt =
        std::max(std::min(parts, (size_t)MlasGetMaximumThreadCount(ThreadPool)), (size_t)1);
    const size_t lines...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ4BlkData`

```

                const __m128i* b0ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b);
                const __m128i* b1ptr = (const __m128i*)MlasQ4BlkData...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ4BlkScale`

```

                const float scale_v0 = MlasQ4BlkScale<Q4Type>(b);
                const float scale_v1 = MlasQ4BlkScale<Q4Type>(b + ldb);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ4BlkZeroPoint`

```
                        bytes0 = _mm256_sub_epi8(
                            bytes0, _mm256_set1_epi8(MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(b)));
    ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ4GemmKernel`

```
size_t
MlasQ4GemmKernelAvx512f(
    const float* A,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ4GemmKernelAvx512f`

```
size_t
MlasQ4GemmKernelAvx512f(
    const float* A,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ4GemmOperation`

```
static MLAS_Q4GEMM_OPERATION* Q4Operations_avx512vnni[] = {
    MlasQ4GemmOperation<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>,
    MlasQ4Ge...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ4GemmUnPackB`

```
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4GemmUnPackB and then
 *        Mlas...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ80BlkQuantRow`

```
MLAS_FORCEINLINE void
MlasQ80BlkQuantRow(const float* A, void* Qblob, size_t size)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ80BlkQuantSizeImpl`

```
        std::max(std::min(parts, (size_t)MlasGetMaximumThreadCount(ThreadPool)), (size_t)1);
    const size_t linesize = MlasQ80BlkQuantSizeImpl<QType...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ8Q4GemmDispatchAvx512vnni`

```

const MLAS_Q8Q4GEMM_DISPATCH MlasQ8Q4GemmDispatchAvx512vnni = {
    Q80Quant_avx512vnni,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ8Q4GemmKernel`

```
size_t
MlasQ8Q4GemmKernelAvx512f(
    const int8_t* QuantA,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ8Q4GemmKernelAvx512f`

```
size_t
MlasQ8Q4GemmKernelAvx512f(
    const int8_t* QuantA,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasQ8Q4GemmOperation`

```
static MLAS_Q8Q4GEMM_OPERATION* Q8Q4Operations_avx512vnni[] = {
    MlasQ8Q4GemmOperation<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>,
    Ml...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasSgemmCopyPackB`

```
 *        in sgemm kernel. equivalent to MlasQ4GemmUnPackB and then
 *        MlasSgemmCopyPackB
 * @param QType
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `MlasTrySimpleParallel`

```
    size_t threads = MlasDivRoundup(M, M_stride);
    MlasTrySimpleParallel(ThreadPool, threads, [&](ptrdiff_t tid) {
        const size_t m = tid * M...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `make`

```
                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also neg...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `mask`

```
                    // Load A row vectors
                    uint32_t mask = 0xffffffff >> (MLAS_QUANT4_BLK_UNIT - kklen);
                    __m512...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `matrix`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `max`

```

        __m512 maxAbs = _mm512_setzero_ps();
        for (size_t kk = 0; kk < step; kk += 16) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `max4`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `max8`

```

        __m256 max8 =
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `memory`

```
    tensor can be pre-packed and compressed using int-4 quantization to save
    memory.
    Specificially on x64 avx512
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `memset`

```
        if (step < QType::BlkLen) {
            memset(blob + step, 0, QType::BlkLen - step);
        }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `min`

```
#include <type_traits>
#include <immintrin.h>

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `mm256_reduce_add_ps`

```
static inline float
mm256_reduce_add_ps(__m256& x)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `module`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `move`

```

            // move to next 4 columns
            b_col += 4 * ldb;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `mul`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `multiplication`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `nblk`

```

        int64_t nblk = (int64_t)(CountN) - 4;
        while (nblk >= 0) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `nearest`

```

            // Round to nearest integer
            v0 = _mm512_roundscale_ps(v0, _MM_ROUND_NEAREST);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `negate`

```

                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also ne...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `negative`

```

                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also ne...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `next`

```

            // move to next 4 columns
            b_col += 4 * ldb;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `nullptr`

```
            __m128 acc_x = FoldAccumulators(acc_lo0, acc_lo1, acc_lo2, acc_lo3);
            if (Bias != nullptr) {
                acc_x = _mm_add_ps...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## O

### `only`

```
////////////////////////////////////////////////////////////
//  Block int8 quantization, currently we only
//  implement symmetric quant, with no zer...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `over`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## P

### `PackedB`

```
    const float* A,
    const uint8_t* PackedB,
    float* C,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Prepare`

```

        // Prepare pointers for the next row
        C += ldc;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `pack`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `packed`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `param`

```
 *        MlasSgemmCopyPackB
 * @param QType
 * @param FpData
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `parts`

```
{
    const size_t parts = (size_t)ceil(double(M) * K / (16.0 * 1024));
    const size_t TargetThreadCnt =
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `point`

```

                    // Subtract zero-point from the integers
                    if constexpr (std::is_same_v<Q4Type, MLAS_Q4TYPE_BLK1>) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `pointers`

```

        // Prepare pointers for the next row
        C += ldc;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `positive`

```
                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also neg...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `pre`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `process`

```
{
    // We process 32 quantized values in a batch.
    static_assert(MLAS_QUANT4_BLK_UNIT == 32);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `ptrdiff_t`

```
    size_t threads = MlasDivRoundup(M, M_stride);
    MlasTrySimpleParallel(ThreadPool, threads, [&](ptrdiff_t tid) {
        const size_t m = tid * M...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `purpose`

```
/**
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## Q

### `Q4Operations_avx512vnni`

```

static MLAS_Q4GEMM_OPERATION* Q4Operations_avx512vnni[] = {
    MlasQ4GemmOperation<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Q4Type`

```

template<typename Q4Type>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Q80BlkQuant`

```
MLAS_FORCEINLINE void
MlasQ80BlkQuantRow(const float* A, void* Qblob, size_t size)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Q80Quant_avx512vnni`

```

static MLAS_Q80_BLKQUANT* Q80Quant_avx512vnni[] = {
    Q80BlkQuant<MLAS_Q4TYPE_BLK0>,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Q8Q4Operations_avx512vnni`

```

static MLAS_Q8Q4GEMM_OPERATION* Q8Q4Operations_avx512vnni[] = {
    MlasQ8Q4GemmOperation<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `QType`

```
 *        MlasSgemmCopyPackB
 * @param QType
 * @param FpData
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Qblob`

```
MLAS_FORCEINLINE void
MlasQ80BlkQuantRow(const float* A, void* Qblob, size_t size)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `QuantA`

```
MlasQ8Q4GemmKernelAvx512f(
    const int8_t* QuantA,
    const uint8_t* PackedB,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Quantize`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `q4gemm`

```

    q4gemm_avx512.cpp

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `q4gemm_avx512`

```

    q4gemm_avx512.cpp

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `quant`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `quantization`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `quantized`

```
{
    // We process 32 quantized values in a batch.
    static_assert(MLAS_QUANT4_BLK_UNIT == 32);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## R

### `Round`

```

            // Round to nearest integer
            v0 = _mm512_roundscale_ps(v0, _MM_ROUND_NEAREST);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `reinterpret_cast`

```
    const __m512 signBit = _mm512_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(Qblob);
    for (size_t k = 0; k < size; k += QType::Bl...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `results`

```
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
 */
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `return`

```
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
 */
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `returned`

```
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
 */
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `row`

```

                    // Load A row vectors
                    uint32_t mask = 0xffffffff >> (MLAS_QUANT4_BLK_UNIT - kklen);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## S

### `Specificially`

```
    memory.
    Specificially on x64 avx512
--*/
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `StrideM`

```
struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
};
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Subtract`

```

                    // Subtract zero-point from the integers
                    if constexpr (std::is_same_v<Q4Type, MLAS_Q4TYPE_BLK1>) {
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `save`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale`

```

                const float scale_v0 = MlasQ4BlkScale<Q4Type>(b);
                const float scale_v1 = MlasQ4BlkScale<Q4Type>(b + ldb);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v`

```

                const float scale_v0 = MlasQ4BlkScale<Q4Type>(b);
                const float scale_v1 = MlasQ4BlkScale<Q4Type>(b + ldb);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v0`

```

                const float scale_v0 = MlasQ4BlkScale<Q4Type>(b);
                const float scale_v1 = MlasQ4BlkScale<Q4Type>(b + ldb);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v1`

```
                const float scale_v0 = MlasQ4BlkScale<Q4Type>(b);
                const float scale_v1 = MlasQ4BlkScale<Q4Type>(b + ldb);
            ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v2`

```
                const float scale_v1 = MlasQ4BlkScale<Q4Type>(b + ldb);
                const float scale_v2 = MlasQ4BlkScale<Q4Type>(b + ldb * 2);
  ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v3`

```
                const float scale_v2 = MlasQ4BlkScale<Q4Type>(b + ldb * 2);
                const float scale_v3 = MlasQ4BlkScale<Q4Type>(b + ldb * 3)...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v4`

```
            const float scale_v3 = MlasQ4BlkScale<Q4Type>(b + ldb * 3);
            const float scale_v4 = MlasQ4BlkScale<Q4Type>(b + ldb * 4);
      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v5`

```
            const float scale_v4 = MlasQ4BlkScale<Q4Type>(b + ldb * 4);
            const float scale_v5 = MlasQ4BlkScale<Q4Type>(b + ldb * 5);
      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v6`

```
            const float scale_v5 = MlasQ4BlkScale<Q4Type>(b + ldb * 5);
            const float scale_v6 = MlasQ4BlkScale<Q4Type>(b + ldb * 6);
      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v7`

```
            const float scale_v6 = MlasQ4BlkScale<Q4Type>(b + ldb * 6);
            const float scale_v7 = MlasQ4BlkScale<Q4Type>(b + ldb * 7);
      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v8`

```
            const float scale_v7 = MlasQ4BlkScale<Q4Type>(b + ldb * 7);
            const float scale_v8 = MlasQ4BlkScale<Q4Type>(b + ldb * 8);
      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_v9`

```
            const float scale_v8 = MlasQ4BlkScale<Q4Type>(b + ldb * 8);
            const float scale_v9 = MlasQ4BlkScale<Q4Type>(b + ldb * 9);
      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_va`

```
            const float scale_v9 = MlasQ4BlkScale<Q4Type>(b + ldb * 9);
            const float scale_va = MlasQ4BlkScale<Q4Type>(b + ldb * 10);
     ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_vb`

```
            const float scale_va = MlasQ4BlkScale<Q4Type>(b + ldb * 10);
            const float scale_vb = MlasQ4BlkScale<Q4Type>(b + ldb * 11);
    ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_vc`

```
            const float scale_vb = MlasQ4BlkScale<Q4Type>(b + ldb * 11);
            const float scale_vc = MlasQ4BlkScale<Q4Type>(b + ldb * 12);
    ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_vd`

```
            const float scale_vc = MlasQ4BlkScale<Q4Type>(b + ldb * 12);
            const float scale_vd = MlasQ4BlkScale<Q4Type>(b + ldb * 13);
    ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_ve`

```
            const float scale_vd = MlasQ4BlkScale<Q4Type>(b + ldb * 13);
            const float scale_ve = MlasQ4BlkScale<Q4Type>(b + ldb * 14);
    ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `scale_vf`

```
            const float scale_ve = MlasQ4BlkScale<Q4Type>(b + ldb * 14);
            const float scale_vf = MlasQ4BlkScale<Q4Type>(b + ldb * 15);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sgemm`

```
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4GemmUnPackB and then
 *        Mlas...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `side`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `signed`

```

                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also ne...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `size`

```
struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
};
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `size_t`

```
struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
};
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sizeof`

```
        *reinterpret_cast<float*>(blob) = scale;
        blob += sizeof(float);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `src`

```
        const size_t m = tid * M_stride;
        const float* src = A + lda * m;
        uint8_t* dst = reinterpret_cast<uint8_t*>(Qblob) + m * linesi...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `static`

```
struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
};
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `static_assert`

```
    // We process 32 quantized values in a batch.
    static_assert(MLAS_QUANT4_BLK_UNIT == 32);
    static_assert(Q4Type::BlkLen % MLAS_QUANT4_BLK_UN...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `std`

```
            for (size_t k = 0; k < CountK; k += Q4Type::BlkLen) {
                size_t ck = std::min(CountK - k, Q4Type::BlkLen);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `step`

```
    for (size_t k = 0; k < size; k += QType::BlkLen) {
        const size_t step = std::min(QType::BlkLen, size - k);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `store`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `struct`

```

struct MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI {
    static constexpr size_t StrideM = 256;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sum`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sum_ptr`

```
        const auto* b_col = PackedB;
        auto* sum_ptr = C;
        const auto* bias_ptr = Bias;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `summed_pairs`

```
                    // corresponding a vals to compensate
                    const __m256i summed_pairs0 = _mm256_dpbusd_epi32(
                     ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `summed_pairs0`

```
                    // corresponding a vals to compensate
                    const __m256i summed_pairs0 = _mm256_dpbusd_epi32(
                     ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `summed_pairs1`

```
                        zero, _mm256_sign_epi8(bytes0, bytes0), _mm256_sign_epi8(a_bytes, bytes0));
                    const __m256i summed_pairs1 = ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `summed_pairs2`

```
                        zero, _mm256_sign_epi8(bytes1, bytes1), _mm256_sign_epi8(a_bytes, bytes1));
                    const __m256i summed_pairs2 = ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `summed_pairs3`

```
                        zero, _mm256_sign_epi8(bytes2, bytes2), _mm256_sign_epi8(a_bytes, bytes2));
                    const __m256i summed_pairs3 = ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sums0`

```

                    const __m256 sums0 = _mm256_cvtepi32_ps(summed_pairs0);
                    const __m256 sums1 = _mm256_cvtepi32_ps(summed_pairs1...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sums1`

```
                    const __m256 sums0 = _mm256_cvtepi32_ps(summed_pairs0);
                    const __m256 sums1 = _mm256_cvtepi32_ps(summed_pairs1)...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sums2`

```
                    const __m256 sums1 = _mm256_cvtepi32_ps(summed_pairs1);
                    const __m256 sums2 = _mm256_cvtepi32_ps(summed_pairs2)...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `sums3`

```
                    const __m256 sums2 = _mm256_cvtepi32_ps(summed_pairs2);
                    const __m256 sums3 = _mm256_cvtepi32_ps(summed_pairs3)...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `switch`

```
{
    switch (QType) {
        case BlkQ4Zp8:
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `symmetric`

```
//  Block int8 quantization, currently we only
//  implement symmetric quant, with no zero-point

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## T

### `TargetThreadCnt`

```
    const size_t parts = (size_t)ceil(double(M) * K / (16.0 * 1024));
    const size_t TargetThreadCnt =
        std::max(std::min(parts, (size_t)Mlas...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `The`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `This`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `ThreadPool`

```
void
Q80BlkQuant(void* Qblob, const float* A, size_t M, size_t K, size_t lda, MLAS_THREADPOOL* ThreadPool)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `Transpose16x16Avx512`

```
void
Transpose16x16Avx512(
    float* dest,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `template`

```

template<typename Q4Type>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `tensor`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `testing`

```
/**
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `than`

```

        // left over columns less than 4 ?
        nblk += 4;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `them`

```
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4Gemm...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `then`

```
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4Gemm...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `these`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `threads`

```
    size_t M_stride = MlasDivRoundup(M, TargetThreadCnt);
    size_t threads = MlasDivRoundup(M, M_stride);
    MlasTrySimpleParallel(ThreadPool, thre...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `tid`

```
    size_t threads = MlasDivRoundup(M, M_stride);
    MlasTrySimpleParallel(ThreadPool, threads, [&](ptrdiff_t tid) {
        const size_t m = tid * M...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `type_traits`

```

#include <type_traits>
#include <immintrin.h>
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `typename`

```

template<typename Q4Type>
MLAS_FORCEINLINE
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## U

### `uint32_t`

```
                    // Load A row vectors
                    uint32_t mask = 0xffffffff >> (MLAS_QUANT4_BLK_UNIT - kklen);
                    __m512...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `uint8_t`

```
    const float* A,
    const uint8_t* PackedB,
    float* C,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `unsigned`

```

                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also ne...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `use`

```
 * @brief For testing purpose,
 *        Dequantize the data intp fp32, and then pack them for use
 *        in sgemm kernel. equivalent to MlasQ4Gemm...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `using`

```
    weight tensor (right hand side). The assumption is the right hand side
    tensor can be pre-packed and compressed using int-4 quantization to sav...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## V

### `vals`

```
                    // to use vnni unsigned x signed int, negate all negative
                    // b vals to make it all positive, and then also neg...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `values`

```
{
    // We process 32 quantized values in a batch.
    static_assert(MLAS_QUANT4_BLK_UNIT == 32);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vector`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vectors`

```
/**
 * @brief Horizontally sum 4 vectors and store
 *        the results in the returned vector
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vnni`

```

static MLAS_Q4GEMM_OPERATION* Q4Operations_avx512vnni[] = {
    MlasQ4GemmOperation<MLAS_Q4TYPE_BLK0, MLAS_FP_Q4_GEMM_KERNEL_AVX512VNNI>,
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
Transpose16x16Avx512(
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_hi`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 0));
                    const __m256i vx16_hi0 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_hi0`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 0));
                    const __m256i vx16_hi0 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_hi1`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes1, 0));
                    const __m256i vx16_hi1 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_hi2`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes2, 0));
                    const __m256i vx16_hi2 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_hi3`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes3, 0));
                    const __m256i vx16_hi3 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_lo`

```
                    // Convert to 16-bit int
                    const __m256i vx16_lo0 =
                        _mm256_cvtepi8_epi16(_mm256_extracti...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_lo0`

```
                    // Convert to 16-bit int
                    const __m256i vx16_lo0 =
                        _mm256_cvtepi8_epi16(_mm256_extracti...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_lo1`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 1));
                    const __m256i vx16_lo1 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_lo2`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes1, 1));
                    const __m256i vx16_lo2 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `vx16_lo3`

```
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes2, 1));
                    const __m256i vx16_lo3 =
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## W

### `weight`

```
    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `while`

```
        int64_t nblk = (int64_t)(CountN) - 4;
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `with`

```

    This module implements the fp32 matrix multiplication with compressed
    weight tensor (right hand side). The assumption is the right hand side
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## X

### `x128`

```
    /* ( x3+x7, x2+x6, x1+x5, x0+x4 ) */
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(x, 1), _mm256_castps256_ps128(x));
    /* ( -, -, x1...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `x32`

```
    /* ( -, -, -, x0+x1+x2+x3+x4+x5+x6+x7 ) */
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    /* Conversion to float is a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `x64`

```
    memory.
    Specificially on x64 avx512
--*/
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `x86`

```
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    /* Conversion to float is a no-op on x86-64 */
    return _mm_cvtss_f32(x3...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## Z

### `zero`

```
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


## _

### `__m128`

```
 */
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `__m128i`

```

                const __m128i* b0ptr = (const __m128i*)MlasQ4BlkData<Q4Type>(b);
                const __m128i* b1ptr = (const __m128i*)MlasQ4BlkData...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `__m256`

```

    __m256 acc_y =
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `__m256i`

```

    const __m256i lowMask = _mm256_set1_epi8(0xF);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `__m512`

```
static MLAS_FORCEINLINE __m128
FoldAccumulators(const __m512& acc0, const __m512& acc1, const __m512& acc2, const __m512& acc3)
{
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_add_ps`

```
    __m256 acc_y =
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
    return _mm_add_ps(_mm256_e...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_and_si256`

```
                    __m256i bytes3 = _mm256_set_m128i(_mm_srli_epi16(bvi4_3, 4), bvi4_3);
                    bytes0 = _mm256_and_si256(lowMask, bytes...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_castpd_ps`

```

    __m256 acc_lo0123 = _mm256_castpd_ps(
        _mm256_unpacklo_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23)));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_castps256_ps128`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_castps_pd`

```
    __m256 acc_lo0123 = _mm256_castpd_ps(
        _mm256_unpacklo_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23)));
    __m256 acc_hi0123 =...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_cvtepi32_ps`

```

                    const __m256 sums0 = _mm256_cvtepi32_ps(summed_pairs0);
                    const __m256 sums1 = _mm256_cvtepi32_ps(summed_pairs1...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_cvtepi8_epi16`

```
                    const __m256i vx16_lo0 =
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 0));
                    co...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_dpbusd_epi32`

```
                    // corresponding a vals to compensate
                    const __m256i summed_pairs0 = _mm256_dpbusd_epi32(
                     ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_extractf128_ps`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_extractf32x4_ps`

```
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
    return _mm_add_ps(_mm256_extractf32x4_ps(acc_...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_extracti128_si256`

```
                    const __m256i vx16_lo0 =
                        _mm256_cvtepi8_epi16(_mm256_extracti128_si256(bytes0, 0));
                    co...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_fmadd_ps`

```
                    const __m256 sums3 = _mm256_cvtepi32_ps(summed_pairs3);
                    acc_lo0 = _mm256_fmadd_ps(_mm256_set1_ps(scale_v0), su...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_loadu_si256`

```
                    // Load A row vector
                    const __m256i a_bytes = _mm256_loadu_si256((const __m256i*)ablob);
                    ab...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_max_ps`

```
        __m256 max8 =
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_p...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_set1_epi8`

```

    const __m256i lowMask = _mm256_set1_epi8(0xF);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_set1_ps`

```
                    const __m256 sums3 = _mm256_cvtepi32_ps(summed_pairs3);
                    acc_lo0 = _mm256_fmadd_ps(_mm256_set1_ps(scale_v0), su...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_set_m128i`

```
                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_setzero_ps`

```
        while (nblk >= 0) {
            __m256 acc_lo0 = _mm256_setzero_ps();
            __m256 acc_lo1 = _mm256_setzero_ps();
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_setzero_si256`

```

    const __m256i zero = _mm256_setzero_si256();
    const __m256i lowMask = _mm256_set1_epi8(0xF);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_sign_epi8`

```
                    const __m256i summed_pairs0 = _mm256_dpbusd_epi32(
                        zero, _mm256_sign_epi8(bytes0, bytes0), _mm256_sign_epi...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_sub_epi8`

```
                        // Subtract zero-point from the integers
                        bytes0 = _mm256_sub_epi8(
                            bytes0,...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_unpackhi_pd`

```
    __m256 acc_hi0123 = _mm256_castpd_ps(
        _mm256_unpackhi_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23)));
    acc_lo0123 = _mm256...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_unpackhi_ps`

```
    __m256 acc_lo01 = _mm256_unpacklo_ps(acc0, acc1);
    __m256 acc_hi01 = _mm256_unpackhi_ps(acc0, acc1);
    __m256 acc_lo23 = _mm256_unpacklo_ps(a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_unpacklo_pd`

```
    __m256 acc_lo0123 = _mm256_castpd_ps(
        _mm256_unpacklo_pd(_mm256_castps_pd(acc_lo01), _mm256_castps_pd(acc_lo23)));
    __m256 acc_hi0123 =...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm256_unpacklo_ps`

```
{
    __m256 acc_lo01 = _mm256_unpacklo_ps(acc0, acc1);
    __m256 acc_hi01 = _mm256_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_add_ps`

```
        _mm512_unpackhi_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23)));
    acc_lo0123 = _mm512_add_ps(acc_lo0123, acc_hi0123);
    acc_h...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_andnot_ps`

```
            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
        }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_castpd_ps`

```

    __m512 acc_lo0123 = _mm512_castpd_ps(
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23)));
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_castps_pd`

```
    __m512 acc_lo0123 = _mm512_castpd_ps(
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23)));
    __m512 acc_hi0123 =...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_castps_si512`

```
                bvf_hif = _mm512_mul_ps(bvf_hif, s);
                Transpose16x16Avx512(FpData, _mm512_castps_si512(bvf_lo0),
                      ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_cvtepi16_epi32`

```
                    // Convert to 32-bit int -> float 32
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
   ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_cvtepi32_epi8`

```
            // Convert int32 to int8
            _mm_storeu_si128(dst++, _mm512_cvtepi32_epi8(i0));
        }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_cvtepi32_ps`

```
                    // Convert to 32-bit int -> float 32
                    __m512 bvf_lo0 = _mm512_cvtepi32_ps(_mm512_cvtepi16_epi32(vx16_lo0));
   ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_cvtps_epi32`

```
            // Convert floats to integers
            __m512i i0 = _mm512_cvtps_epi32(v0);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_extractf32x8_ps`

```
    __m256 acc_y =
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
    return _mm_add_ps(_mm256_e...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_fmadd_ps`

```

                    acc_lo0 = _mm512_fmadd_ps(bvf_lo0, av_lo, acc_lo0);
                    acc_lo0 = _mm512_fmadd_ps(bvf_hi0, av_hi, acc_lo0);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_maskz_loadu_ps`

```
                    uint32_t mask = 0xffffffff >> (MLAS_QUANT4_BLK_UNIT - kklen);
                    __m512 av_lo = _mm512_maskz_loadu_ps(__mmask16(m...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_max_ps`

```
            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
        }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_mul_ps`

```
                    __m512 s = _mm512_set1_ps(scale_v0);
                    bvf_lo0 = _mm512_mul_ps(bvf_lo0, s);
                    bvf_hi0 = _mm512...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_reduce_add_ps`

```
            for (int64_t nn = 0; nn < nblk; nn++) {
                sum_ptr[nn] = _mm512_reduce_add_ps(acc_lo[nn]);
                sum_ptr[nn] += Bia...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_roundscale_ps`

```
            // Round to nearest integer
            v0 = _mm512_roundscale_ps(v0, _MM_ROUND_NEAREST);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_set1_ps`

```

                    __m512 s = _mm512_set1_ps(scale_v0);
                    bvf_lo0 = _mm512_mul_ps(bvf_lo0, s);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_setzero_ps`

```
        while (nblk >= 0) {
            __m512 acc_lo0 = _mm512_setzero_ps();
            __m512 acc_lo1 = _mm512_setzero_ps();
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_shuffle_i32x4`

```
    t0 =
        _mm512_shuffle_i32x4(r0, r4, 0x88);  //   0  16  32  48   8  24  40  56  64  80  96  112 ...
    t1 = _mm512_shuffle_i32x4(r1, r5, 0x...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_storeu_si512`

```

    _mm512_storeu_si512(dest, r0);
    dest += 16;
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpackhi_epi32`

```
        r0, r1);  //   0  16   1  17   4  20   5  21   8  24   9  25  12  28  13  29
    t1 = _mm512_unpackhi_epi32(
        r0, r1);  //   2  18   3 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpackhi_epi64`

```
    r0 = _mm512_unpacklo_epi64(t0, t2);  //   0  16  32  48 ...
    r1 = _mm512_unpackhi_epi64(t0, t2);  //   1  17  33  49 ...
    r2 = _mm512_unpack...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpackhi_pd`

```
    __m512 acc_hi0123 = _mm512_castpd_ps(
        _mm512_unpackhi_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23)));
    acc_lo0123 = _mm512...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpackhi_ps`

```
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
    __m512 acc_lo23 = _mm512_unpacklo_ps(a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpacklo_epi32`

```

    t0 = _mm512_unpacklo_epi32(
        r0, r1);  //   0  16   1  17   4  20   5  21   8  24   9  25  12  28  13  29
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpacklo_epi64`

```

    r0 = _mm512_unpacklo_epi64(t0, t2);  //   0  16  32  48 ...
    r1 = _mm512_unpackhi_epi64(t0, t2);  //   1  17  33  49 ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpacklo_pd`

```
    __m512 acc_lo0123 = _mm512_castpd_ps(
        _mm512_unpacklo_pd(_mm512_castps_pd(acc_lo01), _mm512_castps_pd(acc_lo23)));
    __m512 acc_hi0123 =...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm512_unpacklo_ps`

```
{
    __m512 acc_lo01 = _mm512_unpacklo_ps(acc0, acc1);
    __m512 acc_hi01 = _mm512_unpackhi_ps(acc0, acc1);
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_add_ps`

```
        _mm256_add_ps(_mm512_extractf32x8_ps(acc_lo0123, 0), _mm512_extractf32x8_ps(acc_lo0123, 1));
    return _mm_add_ps(_mm256_extractf32x4_ps(acc_...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_add_ss`

```
    /* ( -, -, -, x0+x1+x2+x3+x4+x5+x6+x7 ) */
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    /* Conversion to float is a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_cvtss_f32`

```
        max4 = _mm_max_ss(max4, _mm_movehdup_ps(max4));
        const float maxScalar = _mm_cvtss_f32(max4);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_loadu_ps`

```
            if (Bias != nullptr) {
                acc_x = _mm_add_ps(acc_x, _mm_loadu_ps(bias_ptr));
            }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_loadu_si128`

```
                    // Load B col vectors
                    const __m128i bvi4_0 = _mm_loadu_si128(b0ptr++);
                    const __m128i bvi4_...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_max_ps`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_max_ss`

```
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, max4));
        max4 = _mm_max_ss(max4, _mm_movehdup_ps(max4));
        const float maxScalar = _m...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_movehdup_ps`

```
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, max4));
        max4 = _mm_max_ss(max4, _mm_movehdup_ps(max4));
        const float maxScalar = _m...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_movehl_ps`

```
        __m128 max4 = _mm_max_ps(_mm256_extractf128_ps(max8, 1), _mm256_castps256_ps128(max8));
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, ma...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_shuffle_ps`

```
    /* ( -, -, -, x0+x1+x2+x3+x4+x5+x6+x7 ) */
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    /* Conversion to float is a...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_srli_epi16`

```
                    // expand 4b into byte array
                    __m256i bytes0 = _mm256_set_m128i(_mm_srli_epi16(bvi4_0, 4), bvi4_0);
           ...
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_storeu_ps`

```
            }
            _mm_storeu_ps(sum_ptr, acc_x);

```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)

### `_mm_storeu_si128`

```
            // Convert int32 to int8
            _mm_storeu_si128(dst++, _mm512_cvtepi32_epi8(i0));
        }
```

[↑ Back to docs](q4gemm_avx512_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
