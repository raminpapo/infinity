# Keywords Index: hnsw_simd_func.cppm

**Source:** `src/common/simd/hnsw_simd_func.cppm`
**Total Keywords:** 338

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `abs_sub_epu8_avx2`

```
        __m256i v2 = _mm256_xor_si256(_mm256_loadu_si256((__m256i *)pv2), fix_high_bit);
        __m256i diff_abs = abs_sub_epu8_avx2(v1, v2);
       ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `abs_sub_epu8_avx512`

```
        __m512i v2 = _mm512_xor_si512(_mm512_loadu_si512((__m512i *)pv2), fix_high_bit);
        __m512i diff_abs = abs_sub_epu8_avx512(v1, v2);
     ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `abs_sub_epu8_sse2`

```
        __m128i v2 = _mm_xor_si128(_mm_loadu_si128((__m128i *)pv2), fix_high_bit);
        __m128i diff_abs = abs_sub_epu8_sse2(v1, v2);
        // ge...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `acc`

```
    const u8 *pEnd1 = pv + (dim & ~(31u));
    __m512i acc = _mm512_setzero_si512();
    while (pv < pEnd1) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `add`

```

        mul = _mm512_fmadd_ps(v1, v2, mul);
        norm_v1 = _mm512_fmadd_ps(v1, v1, norm_v1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `add_ip`

```
        // get sum of inner product
        __m512i add_ip = _mm512_madd_epi16(v1, v2);
        sum_ip = _mm512_add_epi32(sum_ip, add_ip);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `add_norm1`

```
        // get sum of norm1
        __m512i add_norm1 = _mm512_madd_epi16(v1, v1);
        sum_norm1 = _mm512_add_epi32(sum_norm1, add_norm1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `add_norm2`

```
        // get sum of norm2
        __m512i add_norm2 = _mm512_madd_epi16(v2, v2);
        sum_norm2 = _mm512_add_epi32(sum_norm2, add_norm2);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `adding`

```
    const int8_t *pEnd1 = pv1 + (dim & ~(63u));
    const __m512i fix_high_bit = _mm512_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `alignas`

```
export float F32CosAVX(const float *pv1, const float *pv2, size_t dim) {
    alignas(64) float MulTmpRes[8];
    alignas(64) float V1TmpRes[8];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `buffer`

```
    const size_t n = sizeof(__m256i) / sizeof(T);
    T buffer[n];
    _mm256_storeu_si256((__m256i *)buffer, value);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `Clang`

```
#if 0
// Clang 20.1.8 doesn't support _mm512_cmpeq_epi8
//#if defined(__AVX512BW__)
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `char`

```
    while (pVect1 < pEnd1) {
        //_mm_prefetch((char*)(pVect2 + 16), _MM_HINT_T0);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `const`

```
template <typename T>
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `cosine`

```
    }
    // return cosine similarity
    return sum_ip_res ? sum_ip_res / sqrt(static_cast<i64>(sum_norm1_res) * static_cast<i64>(sum_norm2_res)) : 0...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `cout`

```
    _mm256_storeu_si256((__m256i *)buffer, value);
    std::cout << "[";
    for (size_t i = 0; i < n; i++) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## D

### `debug`

```

// for debug
template <typename T>
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `defined`

```

#if defined(__AVX512F__)

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `diff`

```
        __m512i v2 = _mm512_xor_si512(_mm512_loadu_si512((__m512i *)pv2), fix_high_bit);
        __m512i diff_abs = abs_sub_epu8_avx512(v1, v2);
     ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `diff_abs`

```
        __m512i v2 = _mm512_xor_si512(_mm512_loadu_si512((__m512i *)pv2), fix_high_bit);
        __m512i diff_abs = abs_sub_epu8_avx512(v1, v2);
     ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `diff_abs_hi`

```
        __m512i diff_abs_lo = _mm512_unpacklo_epi8(diff_abs, _mm512_setzero_si512());
        __m512i diff_abs_hi = _mm512_unpackhi_epi8(diff_abs, _mm...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `diff_abs_lo`

```
        // get square sum of diff_abs
        __m512i diff_abs_lo = _mm512_unpacklo_epi8(diff_abs, _mm512_setzero_si512());
        __m512i diff_abs_h...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `dim`

```

export float F32CosBF(const float *pv1, const float *pv2, size_t dim) {
    float dot_product = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `dim16`

```
export float F32CosAVX512(const float *pv1, const float *pv2, size_t dim) {
    size_t dim16 = dim >> 4;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `dim32`

```
export i32 I8IPAVX(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    size_t dim32 = dim >> 5;
    const int8_t *pend1 = pv1 + (dim32 << 5);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `dim64`

```
export i32 I8IPAVX512(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    size_t dim64 = dim >> 6;
    const int8_t *pend1 = pv1 + (dim64 << 6);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `doesn`

```
#if 0
// Clang 20.1.8 doesn't support _mm512_cmpeq_epi8
//#if defined(__AVX512BW__)
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `dot_product`

```
export float F32CosBF(const float *pv1, const float *pv2, size_t dim) {
    float dot_product = 0;
    float norm1 = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## E

### `Extract`

```

    // Extract the result
    return _mm256_extract_epi32(sum, 0) + _mm256_extract_epi32(sum, 4);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `endl`

```
    }
    std::cout << "]" << std::endl;
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `equivalent`

```
    const int8_t *pEnd1 = pv1 + (dim & ~(63u));
    const __m512i fix_high_bit = _mm512_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `export`

```

export module infinity_core:hnsw_simd_func;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## F

### `F32CosAVX`

```

export float F32CosAVX512(const float *pv1, const float *pv2, size_t dim) {
    size_t dim16 = dim >> 4;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32CosAVX512`

```

export float F32CosAVX512(const float *pv1, const float *pv2, size_t dim) {
    size_t dim16 = dim >> 4;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32CosAVX512Residual`

```

export float F32CosAVX512Residual(const float *pv1, const float *pv2, size_t dim) { return F32CosAVX512(pv1, pv2, dim); }

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32CosAVXResidual`

```

export float F32CosAVXResidual(const float *pv1, const float *pv2, size_t dim) { return F32CosAVX(pv1, pv2, dim); }

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32CosBF`

```

export float F32CosBF(const float *pv1, const float *pv2, size_t dim) {
    float dot_product = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32CosSSE`

```

export float F32CosSSE(const float *pv1, const float *pv2, size_t dim) {
    alignas(16) float MulTmpRes[4];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32CosSSEResidual`

```

export float F32CosSSEResidual(const float *pv1, const float *pv2, size_t dim) { return F32CosSSE(pv1, pv2, dim); }

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32IPAVX`

```

export float F32IPAVX512(const float *pVect1, const float *pVect2, size_t qty) {
    alignas(64) float TmpRes[16];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32IPAVX512`

```

export float F32IPAVX512(const float *pVect1, const float *pVect2, size_t qty) {
    alignas(64) float TmpRes[16];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32IPAVX512Residual`

```

export float F32IPAVX512Residual(const float *pVect1, const float *pVect2, size_t qty) {
    return F32IPAVX512(pVect1, pVect2, qty) + F32IPBF(pVect1...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32IPAVXResidual`

```

export float F32IPAVXResidual(const float *pVect1, const float *pVect2, size_t qty) {
    return F32IPAVX(pVect1, pVect2, qty) + F32IPBF(pVect1 + (qt...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32IPBF`

```

export float F32IPBF(const float *pv1, const float *pv2, size_t dim) {
    float res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32IPSSE`

```

export float F32IPSSE(const float *pVect1, const float *pVect2, size_t qty) {
    alignas(16) float TmpRes[4];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32IPSSEResidual`

```

export float F32IPSSEResidual(const float *pVect1, const float *pVect2, size_t qty) {
    return F32IPSSE(pVect1, pVect2, qty) + F32IPBF(pVect1 + (qt...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32L2AVX`

```

export float F32L2AVX512(const float *pv1, const float *pv2, size_t dim) {
    alignas(64) float TmpRes[16];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32L2AVX512`

```

export float F32L2AVX512(const float *pv1, const float *pv2, size_t dim) {
    alignas(64) float TmpRes[16];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32L2AVX512Residual`

```

export float F32L2AVX512Residual(const float *pv1, const float *pv2, size_t dim) {
    return F32L2AVX512(pv1, pv2, dim) + F32L2BF(pv1 + (dim & ~15),...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32L2AVXResidual`

```

export float F32L2AVXResidual(const float *pv1, const float *pv2, size_t dim) {
    return F32L2AVX(pv1, pv2, dim) + F32L2BF(pv1 + (dim & ~15), pv2 +...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32L2BF`

```

export float F32L2BF(const float *pv1, const float *pv2, size_t dim) {
    float res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32L2SSE`

```

export float F32L2SSE(const float *pv1, const float *pv2, size_t dim) {
    alignas(16) float TmpRes[4];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `F32L2SSEResidual`

```

export float F32L2SSEResidual(const float *pv1, const float *pv2, size_t dim) {
    return F32L2SSE(pv1, pv2, dim) + F32L2BF(pv1 + (dim & ~15), pv2 +...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `fix_high_bit`

```
    const int8_t *pEnd1 = pv1 + (dim & ~(63u));
    const __m512i fix_high_bit = _mm512_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `float`

```

export float F32CosBF(const float *pv1, const float *pv2, size_t dim) {
    float dot_product = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## G

### `get`

```
        __m512i diff_abs = abs_sub_epu8_avx512(v1, v2);
        // get square sum of diff_abs
        __m512i diff_abs_lo = _mm512_unpacklo_epi8(diff_...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## H

### `Horizontal`

```

    // Horizontal add
    sum = _mm256_hadd_epi32(sum, sum);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `highest_bit`

```
    __m512i sum = _mm512_set1_epi32(0);
    const __m512i highest_bit = _mm512_set1_epi8(0x80);
    while (pv1 < pend1) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `hnsw_simd_func`

```

export module infinity_core:hnsw_simd_func;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `hsum_8x32_avx2`

```
    }
    return hsum_8x32_avx2(sum);
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `hsum_epi32_avx512`

```
    }
    return hsum_epi32_avx512(sum);
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `hsum_epi32_sse2`

```
    }
    return hsum_epi32_sse2(sum);
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## I

### `I8CosAVX2`

```
#if defined(__AVX2__)
export float I8CosAVX2(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    const int8_t *pend1 = pv1 + (dim & ~(15u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8CosAVX512BW`

```
#if defined(__AVX512BW__)
export float I8CosAVX512BW(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    const int8_t *pend1 = pv1 + (dim & ~(31u)...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8CosBF`

```

export float I8CosBF(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    int dot_product = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8CosSSE2`

```
#if defined(__SSE2__)
export float I8CosSSE2(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    const int8_t *pend1 = pv1 + (dim & ~(15u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8IPAVX`

```

export i32 I8IPAVX512(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    size_t dim64 = dim >> 6;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8IPAVX512`

```

export i32 I8IPAVX512(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    size_t dim64 = dim >> 6;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8IPAVX512Residual`

```

export i32 I8IPAVX512Residual(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    return I8IPAVX512(pv1, pv2, dim) + I8IPBF(pv1 + (dim & ~63), pv...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8IPAVXResidual`

```

export i32 I8IPAVXResidual(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    return I8IPAVX(pv1, pv2, dim) + I8IPBF(pv1 + (dim & ~31), pv2 + (d...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8IPBF`

```

export i32 I8IPBF(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8IPSSE`

```

export i32 I8IPSSE(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    size_t dim16 = dim >> 4;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8IPSSEResidual`

```

export i32 I8IPSSEResidual(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    return I8IPSSE(pv1, pv2, dim) + I8IPBF(pv1 + (dim & ~15), pv2 + (d...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8L2AVX2`

```
#if defined(__AVX2__)
export i32 I8L2AVX2(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    const int8_t *pEnd1 = pv1 + (dim & ~(31u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8L2AVX2Residual`

```

export i32 I8L2AVX2Residual(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    return I8L2AVX2(pv1, pv2, dim) + I8L2BF(pv1 + (dim & ~31), pv2 + ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8L2AVX512BW`

```
#if defined(__AVX512BW__)
export i32 I8L2AVX512BW(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    const int8_t *pEnd1 = pv1 + (dim & ~(63u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8L2AVX512BWResidual`

```

export i32 I8L2AVX512BWResidual(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    return I8L2AVX512BW(pv1, pv2, dim) + I8L2BF(pv1 + (dim & ~63)...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8L2BF`

```

export i32 I8L2BF(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8L2SSE2`

```
#if defined(__SSE2__)
export i32 I8L2SSE2(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    const int8_t *pEnd1 = pv1 + (dim & ~(15u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `I8L2SSE2Residual`

```

export i32 I8L2SSE2Residual(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    return I8L2SSE2(pv1, pv2, dim) + I8L2BF(pv1 + (dim & ~15), pv2 + ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `i32`

```

export i32 I8IPBF(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `i64`

```
    }
    return dot_product ? dot_product / sqrt(static_cast<i64>(norm1) * static_cast<i64>(norm2)) : 0.0f;
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `import`

```

import :simd_common_tools;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `infinity`

```

export module infinity_core:hnsw_simd_func;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:hnsw_simd_func;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `inline`

```
#if defined(__AVX512F__)
inline __m512i load_8u8_avx512(const u8 *pv) {
    return _mm512_set_epi8(pv[7],
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `inner`

```
        __m512i v2 = _mm512_cvtepi8_epi16(v2_mid);
        // get sum of inner product
        __m512i add_ip = _mm512_madd_epi16(v1, v2);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `int`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `int16_t`

```
    for (size_t i = 0; i < dim; i++) {
        res += (int16_t)(pv1[i]) * pv2[i];
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `int8_t`

```

export i32 I8IPBF(const int8_t *pv1, const int8_t *pv2, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `load_2u8_sse2`

```
#if defined(__SSE2__)
inline __m128i load_2u8_sse2(const u8 *pv) {
    return _mm_setr_epi8(pv[0], pv[0], pv[0], pv[0], pv[0], pv[0], pv[0], pv[0], pv...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `load_4u8_avx2`

```
#if defined(__AVX2__)
inline __m256i load_4u8_avx2(const u8 *pv) {
    return _mm256_setr_epi8(pv[0],
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `load_8u8_avx512`

```
#if defined(__AVX512F__)
inline __m512i load_8u8_avx512(const u8 *pv) {
    return _mm512_set_epi8(pv[7],
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `load_8x16_mask_sse2`

```

inline __m128i load_8x16_mask_sse2() {
    return _mm_setr_epi8(0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80, 0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `load_8x32_mask_avx2`

```

inline __m256i load_8x32_mask_avx2() {
    return _mm256_setr_epi8(0x01,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `load_8x64_mask_avx512`

```

inline __m512i load_8x64_mask_avx512() {
    return _mm512_set_epi8(0x80,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `log_m256`

```
template <typename T>
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `low7`

```

    __m512i v1, v2, msb, low7;
    __m512i sum = _mm512_set1_epi32(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## M

### `MulTmpRes`

```
export float F32CosAVX(const float *pv1, const float *pv2, size_t dim) {
    alignas(64) float MulTmpRes[8];
    alignas(64) float V1TmpRes[8];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `mask`

```
        __m128i v2 = _mm_loadu_si128((__m128i *)pv2);
        __m128i mask1 = _mm_cmplt_epi8(v1, _mm_setzero_si128());
        __m128i mask2 = _mm_cmp...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `mask1`

```
        __m128i v2 = _mm_loadu_si128((__m128i *)pv2);
        __m128i mask1 = _mm_cmplt_epi8(v1, _mm_setzero_si128());
        __m128i mask2 = _mm_cmp...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `mask2`

```
        __m128i mask1 = _mm_cmplt_epi8(v1, _mm_setzero_si128());
        __m128i mask2 = _mm_cmplt_epi8(v2, _mm_setzero_si128());
        __m128i v1_l...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `move`

```
        sum_norm2 = _mm512_add_epi32(sum_norm2, add_norm2);
        // move to next 32 u8 pair
        pv1 += 32;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `msb`

```

    __m512i v1, v2, msb, low7;
    __m512i sum = _mm512_set1_epi32(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `mul`

```

    __m512 mul = _mm512_set1_ps(0);
    __m512 norm_v1 = _mm512_set1_ps(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `mul_hi`

```
        __m512i mul_lo = _mm512_madd_epi16(v1_lo, v2_lo);
        __m512i mul_hi = _mm512_madd_epi16(v1_hi, v2_hi);
        sum = _mm512_add_epi32(sum...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `mul_lo`

```
        __m512i v2_hi = _mm512_unpackhi_epi8(v2, _mm512_setzero_si512());
        __m512i mul_lo = _mm512_madd_epi16(v1_lo, v2_lo);
        __m512i mu...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `mul_res`

```

    float mul_res = _mm512_reduce_add_ps(mul);
    float v1_res = _mm512_reduce_add_ps(norm_v1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `next`

```
        sum_norm2 = _mm512_add_epi32(sum_norm2, add_norm2);
        // move to next 32 u8 pair
        pv1 += 32;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `norm1`

```
    float dot_product = 0;
    float norm1 = 0;
    float norm2 = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `norm2`

```
    float norm1 = 0;
    float norm2 = 0;
    for (size_t i = 0; i < dim; i++) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `norm_v1`

```
    __m512 mul = _mm512_set1_ps(0);
    __m512 norm_v1 = _mm512_set1_ps(0);
    __m512 norm_v2 = _mm512_set1_ps(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `norm_v2`

```
    __m512 norm_v1 = _mm512_set1_ps(0);
    __m512 norm_v2 = _mm512_set1_ps(0);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `ones_16`

```
        __m512i ones_8 = _mm512_set1_epi8(1);
        __m512i ones_16 = _mm512_set1_epi16(1);
        __m512i sum16 = _mm512_maddubs_epi16(mask, ones_...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `ones_8`

```
        __m512i mask = _mm512_and_si512(v1, v2);
        __m512i ones_8 = _mm512_set1_epi8(1);
        __m512i ones_16 = _mm512_set1_epi16(1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## P

### `pair`

```
        sum_norm2 = _mm512_add_epi32(sum_norm2, add_norm2);
        // move to next 32 u8 pair
        pv1 += 32;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `pend1`

```
    size_t dim64 = dim >> 6;
    const int8_t *pend1 = pv1 + (dim64 << 6);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `pend2`

```
    const int8_t *pend1 = pv1 + (dim & ~(31u));
    const int8_t *pend2 = pv1 + dim;
    __m512i sum_ip = _mm512_setzero_si512();
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `product`

```
export float F32CosBF(const float *pv1, const float *pv2, size_t dim) {
    float dot_product = 0;
    float norm1 = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `pv1`

```

export float F32CosBF(const float *pv1, const float *pv2, size_t dim) {
    float dot_product = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `pv2`

```

export float F32CosBF(const float *pv1, const float *pv2, size_t dim) {
    float dot_product = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `pv_b`

```

export i32 U8BinIPBF(const u8 *pv, const u8 *pv_b, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## Q

### `qty`

```

export float F32IPAVX512(const float *pVect1, const float *pVect2, size_t qty) {
    alignas(64) float TmpRes[16];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `qty16`

```

    size_t qty16 = qty / 16;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## R

### `Reduce`

```

    // Reduce add
    return _mm512_reduce_add_epi32(sum);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `residual`

```
    int sum_norm2_res = _mm512_reduce_add_epi32(sum_norm2);
    // residual
    while (pv1 < pend2) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `result`

```

    // Extract the result
    return _mm256_extract_epi32(sum, 0) + _mm256_extract_epi32(sum, 4);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `return`

```
    }
    return dot_product ? dot_product / sqrt(norm1 * norm2) : 0.0f;
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `simd_common_tools`

```

import :simd_common_tools;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `similarity`

```
    }
    // return cosine similarity
    return sum_ip_res ? sum_ip_res / sqrt(static_cast<i64>(sum_norm1_res) * static_cast<i64>(sum_norm2_res)) : 0...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `size_t`

```
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
    T buffer[n];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sizeof`

```
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
    T buffer[n];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sqrt`

```
    }
    return dot_product ? dot_product / sqrt(norm1 * norm2) : 0.0f;
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `square`

```
        __m512i diff_abs = abs_sub_epu8_avx512(v1, v2);
        // get square sum of diff_abs
        __m512i diff_abs_lo = _mm512_unpacklo_epi8(diff_...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `static_cast`

```
    for (size_t i = 0; i < dim; ++i) {
        const i32 t = static_cast<i32>(pv1[i]) - static_cast<i32>(pv2[i]);
        res += t * t;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum`

```
    __m512i v1, v2, msb, low7;
    __m512i sum = _mm512_set1_epi32(0);
    const __m512i highest_bit = _mm512_set1_epi8(0x80);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum128`

```

    __m128 sum128 = _mm_set1_ps(0);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum16`

```
        __m512i ones_16 = _mm512_set1_epi16(1);
        __m512i sum16 = _mm512_maddubs_epi16(mask, ones_8);
        acc = _mm512_add_epi32(acc, _mm512...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum256`

```

    __m256 sum256 = _mm256_set1_ps(0);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum512`

```

    __m512 sum512 = _mm512_set1_ps(0);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_hi`

```
        __m512i sum_lo = _mm512_madd_epi16(diff_abs_lo, diff_abs_lo);
        __m512i sum_hi = _mm512_madd_epi16(diff_abs_hi, diff_abs_hi);
        su...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_ip`

```
    const int8_t *pend2 = pv1 + dim;
    __m512i sum_ip = _mm512_setzero_si512();
    __m512i sum_norm1 = _mm512_setzero_si512();
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_ip_res`

```
    // Reduce add
    int sum_ip_res = _mm512_reduce_add_epi32(sum_ip);
    int sum_norm1_res = _mm512_reduce_add_epi32(sum_norm1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_lo`

```
        __m512i diff_abs_hi = _mm512_unpackhi_epi8(diff_abs, _mm512_setzero_si512());
        __m512i sum_lo = _mm512_madd_epi16(diff_abs_lo, diff_abs...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_norm1`

```
    __m512i sum_ip = _mm512_setzero_si512();
    __m512i sum_norm1 = _mm512_setzero_si512();
    __m512i sum_norm2 = _mm512_setzero_si512();
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_norm1_res`

```
    int sum_ip_res = _mm512_reduce_add_epi32(sum_ip);
    int sum_norm1_res = _mm512_reduce_add_epi32(sum_norm1);
    int sum_norm2_res = _mm512_reduc...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_norm2`

```
    __m512i sum_norm1 = _mm512_setzero_si512();
    __m512i sum_norm2 = _mm512_setzero_si512();
    while (pv1 < pend1) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `sum_norm2_res`

```
    int sum_norm1_res = _mm512_reduce_add_epi32(sum_norm1);
    int sum_norm2_res = _mm512_reduce_add_epi32(sum_norm2);
    // residual
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `support`

```
#if 0
// Clang 20.1.8 doesn't support _mm512_cmpeq_epi8
//#if defined(__AVX512BW__)
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## T

### `TmpRes`

```
export float F32CosAVX(const float *pv1, const float *pv2, size_t dim) {
    alignas(64) float MulTmpRes[8];
    alignas(64) float V1TmpRes[8];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `tail`

```

    size_t tail = dim & 15;
    const float *pBegin1 = pv1 + (dim & ~15);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `template`

```
// for debug
template <typename T>
void log_m256(const __m256i &value) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `turn`

```
    }
    return dot_product ? dot_product / sqrt(norm1 * norm2) : 0.0f;
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `typename`

```
// for debug
template <typename T>
void log_m256(const __m256i &value) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## U

### `U8BinIPAVX2`

```

export i32 U8BinIPAVX2(const u8 *pv, const u8 *pv_b, size_t dim) {
    const u8 *pEnd1 = pv + (dim & ~(31u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8BinIPAVX2Residual`

```

export i32 U8BinIPAVX2Residual(const u8 *pv, const u8 *pv_b, size_t dim) {
    return U8BinIPAVX2(pv, pv_b, dim) + U8BinIPBF(pv + (dim & ~31), pv_b +...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8BinIPAVX512BW`

```
//#if defined(__AVX512BW__)
export i32 U8BinIPAVX512BW(const u8 *pv, const u8 *pv_b, size_t dim) {
    const u8 *pEnd1 = pv + (dim & ~(31u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8BinIPAVX512BWResidual`

```

export i32 U8BinIPAVX512BWResidual(const u8 *pv, const u8 *pv_b, size_t dim) {
    return U8BinIPAVX512BW(pv, pv_b, dim) + U8BinIPBF(pv + (dim & ~31)...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8BinIPBF`

```

export i32 U8BinIPBF(const u8 *pv, const u8 *pv_b, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8BinIPSSE2`

```

export i32 U8BinIPSSE2(const u8 *pv, const u8 *pv_b, size_t dim) {
    const u8 *pEnd1 = pv + (dim & ~(15u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8BinIPSSE2Residual`

```

export i32 U8BinIPSSE2Residual(const u8 *pv1, const u8 *pv2, size_t dim) {
    return U8BinIPSSE2(pv1, pv2, dim) + U8BinIPBF(pv1 + (dim & ~15), pv2 +...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8CosAVX2`

```
#if defined(__AVX2__)
export float U8CosAVX2(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pend1 = pv1 + (dim & ~(31u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8CosAVX512BW`

```
#if defined(__AVX512BW__)
export float U8CosAVX512BW(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pend1 = pv1 + (dim & ~(63u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8CosBF`

```

export float U8CosBF(const u8 *pv1, const u8 *pv2, size_t dim) {
    int dot_product = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8CosSSE2`

```
#if defined(__SSE2__)
export float U8CosSSE2(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pend1 = pv1 + (dim & ~(15u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8IPAVX2`

```
#if defined(__AVX2__)
export i32 U8IPAVX2(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pEnd1 = pv1 + (dim & ~(31u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8IPAVX2Residual`

```

export i32 U8IPAVX2Residual(const u8 *pv1, const u8 *pv2, size_t dim) {
    return U8IPAVX2(pv1, pv2, dim) + U8IPBF(pv1 + (dim & ~31), pv2 + (dim & ~...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8IPAVX512BW`

```
#if defined(__AVX512BW__)
export i32 U8IPAVX512BW(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pEnd1 = pv1 + (dim & ~(63u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8IPAVX512BWResidual`

```

export i32 U8IPAVX512BWResidual(const u8 *pv1, const u8 *pv2, size_t dim) {
    return U8IPAVX512BW(pv1, pv2, dim) + U8IPBF(pv1 + (dim & ~63), pv2 + ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8IPBF`

```

export i32 U8IPBF(const u8 *pv1, const u8 *pv2, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8IPSSE2`

```
#if defined(__SSE2__)
export i32 U8IPSSE2(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pEnd1 = pv1 + (dim & ~(15u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8IPSSE2Residual`

```

export i32 U8IPSSE2Residual(const u8 *pv1, const u8 *pv2, size_t dim) {
    return U8IPSSE2(pv1, pv2, dim) + U8IPBF(pv1 + (dim & ~15), pv2 + (dim & ~...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8L2AVX2`

```
#if defined(__AVX2__)
export i32 U8L2AVX2(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pEnd1 = pv1 + (dim & ~(31u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8L2AVX2Residual`

```

export i32 U8L2AVX2Residual(const u8 *pv1, const u8 *pv2, size_t dim) {
    return U8L2AVX2(pv1, pv2, dim) + U8L2BF(pv1 + (dim & ~31), pv2 + (dim & ~...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8L2AVX512BW`

```
#if defined(__AVX512BW__)
export i32 U8L2AVX512BW(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pEnd1 = pv1 + (dim & ~(63u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8L2AVX512BWResidual`

```

export i32 U8L2AVX512BWResidual(const u8 *pv1, const u8 *pv2, size_t dim) {
    return U8L2AVX512BW(pv1, pv2, dim) + U8L2BF(pv1 + (dim & ~63), pv2 + ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8L2BF`

```

export i32 U8L2BF(const u8 *pv1, const u8 *pv2, size_t dim) {
    i32 res = 0;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8L2SSE2`

```
#if defined(__SSE2__)
export i32 U8L2SSE2(const u8 *pv1, const u8 *pv2, size_t dim) {
    const u8 *pEnd1 = pv1 + (dim & ~(15u));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `U8L2SSE2Residual`

```

export i32 U8L2SSE2Residual(const u8 *pv1, const u8 *pv2, size_t dim) {
    return U8L2SSE2(pv1, pv2, dim) + U8L2BF(pv1 + (dim & ~15), pv2 + (dim & ~...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `u8`

```
    const int8_t *pEnd1 = pv1 + (dim & ~(63u));
    const __m512i fix_high_bit = _mm512_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## V

### `V1TmpRes`

```
    alignas(64) float MulTmpRes[8];
    alignas(64) float V1TmpRes[8];
    alignas(64) float V2TmpRes[8];
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `V2TmpRes`

```
    alignas(64) float V1TmpRes[8];
    alignas(64) float V2TmpRes[8];
    size_t dim16 = dim >> 4;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v1_hi`

```
        __m128i v2_lo = _mm_unpacklo_epi8(v2, mask2);
        __m128i v1_hi = _mm_unpackhi_epi8(v1, mask1);
        __m128i v2_hi = _mm_unpackhi_epi8(...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v1_lo`

```
        __m128i mask2 = _mm_cmplt_epi8(v2, _mm_setzero_si128());
        __m128i v1_lo = _mm_unpacklo_epi8(v1, mask1);
        __m128i v2_lo = _mm_unp...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v1_mid`

```
    while (pv1 < pend1) {
        __m256i v1_mid = _mm256_loadu_si256((__m256i *)pv1);
        __m256i v2_mid = _mm256_loadu_si256((__m256i *)pv2);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v1_res`

```
    float mul_res = _mm512_reduce_add_ps(mul);
    float v1_res = _mm512_reduce_add_ps(norm_v1);
    float v2_res = _mm512_reduce_add_ps(norm_v2);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v2_hi`

```
        __m128i v1_hi = _mm_unpackhi_epi8(v1, mask1);
        __m128i v2_hi = _mm_unpackhi_epi8(v2, mask2);
        // get sum of inner product
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v2_lo`

```
        __m128i v1_lo = _mm_unpacklo_epi8(v1, mask1);
        __m128i v2_lo = _mm_unpacklo_epi8(v2, mask2);
        __m128i v1_hi = _mm_unpackhi_epi8(...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v2_mid`

```
        __m256i v1_mid = _mm256_loadu_si256((__m256i *)pv1);
        __m256i v2_mid = _mm256_loadu_si256((__m256i *)pv2);
        __m512i v1 = _mm512_...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `v2_res`

```
    float v1_res = _mm512_reduce_add_ps(norm_v1);
    float v2_res = _mm512_reduce_add_ps(norm_v2);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `value`

```
template <typename T>
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `void`

```
template <typename T>
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `while`

```

    while (pv1 < pEnd1) {
        v1 = _mm512_loadu_ps(pv1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## X

### `xor`

```
    const int8_t *pEnd1 = pv1 + (dim & ~(63u));
    const __m512i fix_high_bit = _mm512_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


## _

### `__m128`

```

    __m128 mul = _mm_set1_ps(0);
    __m128 norm_v1 = _mm_set1_ps(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `__m128i`

```

    __m128i v1, v2, msb, low7;
    __m128i sum = _mm_set1_ps(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `__m256`

```
template <typename T>
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `__m256i`

```
template <typename T>
void log_m256(const __m256i &value) {
    const size_t n = sizeof(__m256i) / sizeof(T);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `__m512i`

```

    __m512i v1, v2, msb, low7;
    __m512i sum = _mm512_set1_epi32(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_add_epi32`

```

        sum = _mm256_add_epi32(sum, _mm256_sub_epi32(low7, msb));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_add_ps`

```
        pv2 += 8;
        mul = _mm256_add_ps(mul, _mm256_mul_ps(v1, v2));
        norm_v1 = _mm256_add_ps(norm_v1, _mm256_mul_ps(v1, v1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_and_si256`

```

        msb = _mm256_maddubs_epi16(_mm256_and_si256(v1, highest_bit), v2);
        low7 = _mm256_maddubs_epi16(_mm256_andnot_si256(highest_bit, v1), ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_andnot_si256`

```
        msb = _mm256_maddubs_epi16(_mm256_and_si256(v1, highest_bit), v2);
        low7 = _mm256_maddubs_epi16(_mm256_andnot_si256(highest_bit, v1), v...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_cmpeq_epi8`

```
        v2 = _mm256_and_si256(v2, load_8x32_mask_avx2());
        v2 = _mm256_cmpeq_epi8(v2, _mm256_setzero_si256());
        v2 = _mm256_andnot_si256...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_cvtepi8_epi16`

```
        __m128i v2_mid = _mm_loadu_si128((__m128i *)pv2);
        __m256i v1 = _mm256_cvtepi8_epi16(v1_mid);
        __m256i v2 = _mm256_cvtepi8_epi16...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_extract_epi32`

```
    // Extract the result
    return _mm256_extract_epi32(sum, 0) + _mm256_extract_epi32(sum, 4);
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_hadd_epi32`

```
    // Horizontal add
    sum = _mm256_hadd_epi32(sum, sum);
    sum = _mm256_hadd_epi32(sum, sum);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_loadu_ps`

```
    while (pv1 < pEnd1) {
        v1 = _mm256_loadu_ps(pv1);
        pv1 += 8;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_loadu_si256`

```
    while (pv1 < pend1) {
        v1 = _mm256_loadu_si256((__m256i *)pv1);
        pv1 += 32;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_madd_epi16`

```

        low7 = _mm256_madd_epi16(low7, _mm256_set1_epi16(1));
        msb = _mm256_madd_epi16(msb, _mm256_set1_epi16(1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_maddubs_epi16`

```

        msb = _mm256_maddubs_epi16(_mm256_and_si256(v1, highest_bit), v2);
        low7 = _mm256_maddubs_epi16(_mm256_andnot_si256(highest_bit, v1), ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_mul_ps`

```
        pv2 += 8;
        mul = _mm256_add_ps(mul, _mm256_mul_ps(v1, v2));
        norm_v1 = _mm256_add_ps(norm_v1, _mm256_mul_ps(v1, v1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_set1_epi16`

```

        low7 = _mm256_madd_epi16(low7, _mm256_set1_epi16(1));
        msb = _mm256_madd_epi16(msb, _mm256_set1_epi16(1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_set1_epi8`

```
    __m256i sum = _mm256_set1_ps(0);
    const __m256 highest_bit = _mm256_set1_epi8(0x80);
    while (pv1 < pend1) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_set1_ps`

```

    __m256 mul = _mm256_set1_ps(0);
    __m256 norm_v1 = _mm256_set1_ps(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_setr_epi8`

```
inline __m256i load_4u8_avx2(const u8 *pv) {
    return _mm256_setr_epi8(pv[0],
                            pv[0],
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_setzero_si256`

```
    const __m256i fix_high_bit = _mm256_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to xor with -128)
    __m256i sum = _mm256_setzero...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_store_ps`

```

    _mm256_store_ps(MulTmpRes, mul);
    _mm256_store_ps(V1TmpRes, norm_v1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_storeu_si256`

```
    T buffer[n];
    _mm256_storeu_si256((__m256i *)buffer, value);
    std::cout << "[";
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_sub_epi32`

```

        sum = _mm256_add_epi32(sum, _mm256_sub_epi32(low7, msb));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_sub_ps`

```
        pv2 += 8;
        diff = _mm256_sub_ps(v1, v2);
        sum = _mm256_add_ps(sum, _mm256_mul_ps(diff, diff));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_unpackhi_epi8`

```
        __m256i diff_abs_lo = _mm256_unpacklo_epi8(diff_abs, _mm256_setzero_si256());
        __m256i diff_abs_hi = _mm256_unpackhi_epi8(diff_abs, _mm...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_unpacklo_epi8`

```
        // get square sum of diff_abs
        __m256i diff_abs_lo = _mm256_unpacklo_epi8(diff_abs, _mm256_setzero_si256());
        __m256i diff_abs_h...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm256_xor_si256`

```
    while (pv1 < pEnd1) {
        __m256i v1 = _mm256_xor_si256(_mm256_loadu_si256((__m256i *)pv1), fix_high_bit);
        __m256i v2 = _mm256_xor_si2...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_add_epi32`

```

        sum = _mm512_add_epi32(sum, _mm512_sub_epi32(low7, msb));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_add_ps`

```
        // sum = _mm512_fmadd_ps(diff, diff, sum);
        sum = _mm512_add_ps(sum, _mm512_mul_ps(diff, diff));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_and_si512`

```

        msb = _mm512_maddubs_epi16(_mm512_and_si512(v1, highest_bit), v2);
        low7 = _mm512_maddubs_epi16(_mm512_andnot_si512(highest_bit, v1), ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_andnot_si512`

```
        msb = _mm512_maddubs_epi16(_mm512_and_si512(v1, highest_bit), v2);
        low7 = _mm512_maddubs_epi16(_mm512_andnot_si512(highest_bit, v1), v...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_cmpeq_epi8`

```
#if 0
// Clang 20.1.8 doesn't support _mm512_cmpeq_epi8
//#if defined(__AVX512BW__)
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_cvtepi8_epi16`

```
        __m256i v2_mid = _mm256_loadu_si256((__m256i *)pv2);
        __m512i v1 = _mm512_cvtepi8_epi16(v1_mid);
        __m512i v2 = _mm512_cvtepi8_ep...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_fmadd_ps`

```

        mul = _mm512_fmadd_ps(v1, v2, mul);
        norm_v1 = _mm512_fmadd_ps(v1, v1, norm_v1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_loadu_ps`

```
    while (pv1 < pEnd1) {
        v1 = _mm512_loadu_ps(pv1);
        pv1 += 16;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_loadu_si512`

```
    while (pv1 < pend1) {
        v1 = _mm512_loadu_si512((__m512i_u *)pv1);
        pv1 += 64;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_madd_epi16`

```

        low7 = _mm512_madd_epi16(low7, _mm512_set1_epi16(1));
        msb = _mm512_madd_epi16(msb, _mm512_set1_epi16(1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_maddubs_epi16`

```

        msb = _mm512_maddubs_epi16(_mm512_and_si512(v1, highest_bit), v2);
        low7 = _mm512_maddubs_epi16(_mm512_andnot_si512(highest_bit, v1), ...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_mul_ps`

```
        // sum = _mm512_fmadd_ps(diff, diff, sum);
        sum = _mm512_add_ps(sum, _mm512_mul_ps(diff, diff));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_reduce_add_epi32`

```
    // Reduce add
    return _mm512_reduce_add_epi32(sum);
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_reduce_add_ps`

```

    float mul_res = _mm512_reduce_add_ps(mul);
    float v1_res = _mm512_reduce_add_ps(norm_v1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_set1_epi16`

```

        low7 = _mm512_madd_epi16(low7, _mm512_set1_epi16(1));
        msb = _mm512_madd_epi16(msb, _mm512_set1_epi16(1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_set1_epi32`

```
    __m512i v1, v2, msb, low7;
    __m512i sum = _mm512_set1_epi32(0);
    const __m512i highest_bit = _mm512_set1_epi8(0x80);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_set1_epi8`

```
    __m512i sum = _mm512_set1_epi32(0);
    const __m512i highest_bit = _mm512_set1_epi8(0x80);
    while (pv1 < pend1) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_set1_ps`

```

    __m512 mul = _mm512_set1_ps(0);
    __m512 norm_v1 = _mm512_set1_ps(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_set_epi8`

```
inline __m512i load_8u8_avx512(const u8 *pv) {
    return _mm512_set_epi8(pv[7],
                           pv[7],
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_setzero_si512`

```
    const __m512i fix_high_bit = _mm512_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to xor with -128)
    __m512i sum = _mm512_setzero...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_store_ps`

```

    _mm512_store_ps(TmpRes, sum);
    float res = TmpRes[0] + TmpRes[1] + TmpRes[2] + TmpRes[3] + TmpRes[4] + TmpRes[5] + TmpRes[6] + TmpRes[7] + Tmp...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_sub_epi32`

```

        sum = _mm512_add_epi32(sum, _mm512_sub_epi32(low7, msb));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_sub_ps`

```
        pv2 += 16;
        diff = _mm512_sub_ps(v1, v2);
        // sum = _mm512_fmadd_ps(diff, diff, sum);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_unpackhi_epi8`

```
        __m512i diff_abs_lo = _mm512_unpacklo_epi8(diff_abs, _mm512_setzero_si512());
        __m512i diff_abs_hi = _mm512_unpackhi_epi8(diff_abs, _mm...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_unpacklo_epi8`

```
        // get square sum of diff_abs
        __m512i diff_abs_lo = _mm512_unpacklo_epi8(diff_abs, _mm512_setzero_si512());
        __m512i diff_abs_h...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm512_xor_si512`

```
    while (pv1 < pEnd1) {
        __m512i v1 = _mm512_xor_si512(_mm512_loadu_si512((__m512i *)pv1), fix_high_bit);
        __m512i v2 = _mm512_xor_si5...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_add_epi32`

```

        sum = _mm_add_epi32(sum, _mm_sub_epi32(low7, msb));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_add_ps`

```
        pv2 += 4;
        mul = _mm_add_ps(mul, _mm_mul_ps(v1, v2));
        norm_v1 = _mm_add_ps(norm_v1, _mm_mul_ps(v1, v1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_and_si128`

```

        msb = _mm_maddubs_epi16(_mm_and_si128(v1, highest_bit), v2);
        low7 = _mm_maddubs_epi16(_mm_andnot_si128(highest_bit, v1), v2);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_andnot_si128`

```
        msb = _mm_maddubs_epi16(_mm_and_si128(v1, highest_bit), v2);
        low7 = _mm_maddubs_epi16(_mm_andnot_si128(highest_bit, v1), v2);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_cmpeq_epi8`

```
        v2 = _mm_and_si128(v2, load_8x16_mask_sse2());
        v2 = _mm_cmpeq_epi8(v2, _mm_setzero_si128());
        v2 = _mm_andnot_si128(v2, _mm_set...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_cmplt_epi8`

```
        __m128i v2 = _mm_loadu_si128((__m128i *)pv2);
        __m128i mask1 = _mm_cmplt_epi8(v1, _mm_setzero_si128());
        __m128i mask2 = _mm_cmp...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_extract_epi32`

```
    // Extract the result
    return _mm_extract_epi32(sum, 0);
}
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_hadd_epi32`

```
    // Horizontal add
    sum = _mm_hadd_epi32(sum, sum);
    sum = _mm_hadd_epi32(sum, sum);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_loadu_ps`

```
    while (pv1 < pEnd1) {
        v1 = _mm_loadu_ps(pv1);
        pv1 += 4;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_loadu_si128`

```
    while (pv1 < pend1) {
        v1 = _mm_loadu_si128((__m128i *)pv1);
        pv1 += 16;
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_madd_epi16`

```

        low7 = _mm_madd_epi16(low7, _mm_set1_epi16(1));
        msb = _mm_madd_epi16(msb, _mm_set1_epi16(1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_maddubs_epi16`

```

        msb = _mm_maddubs_epi16(_mm_and_si128(v1, highest_bit), v2);
        low7 = _mm_maddubs_epi16(_mm_andnot_si128(highest_bit, v1), v2);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_mul_ps`

```
        pv2 += 4;
        mul = _mm_add_ps(mul, _mm_mul_ps(v1, v2));
        norm_v1 = _mm_add_ps(norm_v1, _mm_mul_ps(v1, v1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_prefetch`

```
    while (pVect1 < pEnd1) {
        //_mm_prefetch((char*)(pVect2 + 16), _MM_HINT_T0);

```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_set1_epi16`

```

        low7 = _mm_madd_epi16(low7, _mm_set1_epi16(1));
        msb = _mm_madd_epi16(msb, _mm_set1_epi16(1));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_set1_epi8`

```
    __m128i sum = _mm_set1_ps(0);
    const __m128 highest_bit = _mm_set1_epi8(0x80);
    while (pv1 < pend1) {
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_set1_ps`

```

    __m128 mul = _mm_set1_ps(0);
    __m128 norm_v1 = _mm_set1_ps(0);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_setr_epi8`

```
inline __m128i load_2u8_sse2(const u8 *pv) {
    return _mm_setr_epi8(pv[0], pv[0], pv[0], pv[0], pv[0], pv[0], pv[0], pv[0], pv[1], pv[1], pv[1], pv[...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_setzero_si128`

```
    const __m128i fix_high_bit = _mm_set1_epi8(-128); // turn i8 to u8 by adding 128 (equivalent to xor with -128)
    __m128i sum = _mm_setzero_si128...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_store_ps`

```

    _mm_store_ps(MulTmpRes, mul);
    _mm_store_ps(V1TmpRes, norm_v1);
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_sub_epi32`

```

        sum = _mm_add_epi32(sum, _mm_sub_epi32(low7, msb));
    }
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_sub_ps`

```
        pv2 += 4;
        diff = _mm_sub_ps(v1, v2);
        sum = _mm_add_ps(sum, _mm_mul_ps(diff, diff));
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_unpackhi_epi8`

```
        __m128i diff_abs_lo = _mm_unpacklo_epi8(diff_abs, _mm_setzero_si128());
        __m128i diff_abs_hi = _mm_unpackhi_epi8(diff_abs, _mm_setzero_...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_unpacklo_epi8`

```
        // get square sum of diff_abs
        __m128i diff_abs_lo = _mm_unpacklo_epi8(diff_abs, _mm_setzero_si128());
        __m128i diff_abs_hi = _m...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)

### `_mm_xor_si128`

```
    while (pv1 < pEnd1) {
        __m128i v1 = _mm_xor_si128(_mm_loadu_si128((__m128i *)pv1), fix_high_bit);
        __m128i v2 = _mm_xor_si128(_mm_lo...
```

[↑ Back to docs](hnsw_simd_func_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
