# Keywords Index: decompress_sse4.cpp

**Source:** `third_party/newpfor/decompress_sse4.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `Alibaba`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `apache`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `avx512`

```
#elif defined(__GNUC__) && defined(__aarch64__)
#include <simde/x86/avx512.h>
#define __SSE__
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `Copyright`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10`

```

// c10
const __m128i SSE4_c10_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_align_rslt1_m128i`

```
    __m128i c10_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c10_align_rslt1_m128i = _mm_alignr_epi8(c10_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_align_rslt2_m128i`

```
    __m128i c10_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c10_align_rslt2_m128i = _mm_alignr_epi8(c10_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_align_rslt3_m128i`

```
    __m128i c10_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c10_align_rslt3_m128i = _mm_alignr_epi8(c10_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_align_rslt4_m128i`

```
    __m128i c10_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c10_align_rslt4_m128i = _mm_alignr_epi8(c10_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_and_rslt_m128i`

```
    __m128i c10_shfl_rslt_m128i = _mm_shuffle_epi8(c10_load_vec_m128i, SSE4_c10_shfl_msk_m128i);
    __m128i c10_and_rslt_m128i = _mm_and_si128(c10_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_load_rslt1_m128i`

```

    __m128i c10_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_load_rslt2_m128i`

```

    __m128i c10_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c10_align_rslt1_m128i = _mm_alignr_epi8(c10_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_load_rslt3_m128i`

```

    __m128i c10_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c10_align_rslt2_m128i = _mm_alignr_epi8(c10_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_load_rslt4_m128i`

```

    __m128i c10_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c10_align_rslt3_m128i = _mm_alignr_epi8(c10_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_load_rslt5_m128i`

```

    __m128i c10_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c10_align_rslt4_m128i = _mm_alignr_epi8(c10_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c10_m2(__m128i c10_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_mul_rslt_m128i`

```
    __m128i c10_and_rslt_m128i = _mm_and_si128(c10_shfl_rslt_m128i, SSE4_c10_and_msk1_m128i);
    __m128i c10_mul_rslt_m128i = _mm_mullo_epi32(c10_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_rslt_m128i`

```
    __m128i c10_mul_rslt_m128i = _mm_mullo_epi32(c10_and_rslt_m128i, SSE4_c10_mul_msk1_m128i);
    __m128i c10_rslt_m128i = _mm_srli_epi32(c10_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c10_shfl_rslt_m128i`

```

    __m128i c10_shfl_rslt_m128i = _mm_shuffle_epi8(c10_load_vec_m128i, SSE4_c10_shfl_msk_m128i);
    __m128i c10_and_rslt_m128i = _mm_and_si128(c10_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11`

```

// c11
const __m128i SSE4_c11_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt10_m128i`

```
    __m128i c11_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c11_align_rslt10_m128i = _mm_alignr_epi8(c11_load_rslt11_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt1_m128i`

```
    __m128i c11_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c11_align_rslt1_m128i = _mm_alignr_epi8(c11_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt2_m128i`

```
    __m128i c11_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c11_align_rslt2_m128i = _mm_alignr_epi8(c11_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt3_m128i`

```
    __m128i c11_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c11_align_rslt3_m128i = _mm_alignr_epi8(c11_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt4_m128i`

```
    __m128i c11_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c11_align_rslt4_m128i = _mm_alignr_epi8(c11_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt5_m128i`

```
    __m128i c11_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c11_align_rslt5_m128i = _mm_alignr_epi8(c11_load_rslt6_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt6_m128i`

```
    __m128i c11_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c11_align_rslt6_m128i = _mm_alignr_epi8(c11_load_rslt7_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt7_m128i`

```
    __m128i c11_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c11_align_rslt7_m128i = _mm_alignr_epi8(c11_load_rslt8_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt8_m128i`

```
    __m128i c11_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c11_align_rslt8_m128i = _mm_alignr_epi8(c11_load_rslt9_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_align_rslt9_m128i`

```
    __m128i c11_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c11_align_rslt9_m128i = _mm_alignr_epi8(c11_load_rslt10_m128i, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_and_rslt_m128i`

```
    __m128i c11_shfl_rslt_m128i = _mm_shuffle_epi8(c11_load_vec_m128i, SSE4_c11_shfl_msk_m128i);
    __m128i c11_and_rslt_m128i = _mm_and_si128(c11_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt10_m128i`

```

    __m128i c11_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c11_align_rslt9_m128i = _mm_alignr_epi8(c11_load_rslt10_m128i,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt11_m128i`

```

    __m128i c11_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c11_align_rslt10_m128i = _mm_alignr_epi8(c11_load_rslt11_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt1_m128i`

```

    __m128i c11_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c11_m2<0>(c11_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt2_m128i`

```

    __m128i c11_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c11_align_rslt1_m128i = _mm_alignr_epi8(c11_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt3_m128i`

```

    __m128i c11_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c11_align_rslt2_m128i = _mm_alignr_epi8(c11_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt4_m128i`

```

    __m128i c11_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c11_align_rslt3_m128i = _mm_alignr_epi8(c11_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt5_m128i`

```

    __m128i c11_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c11_align_rslt4_m128i = _mm_alignr_epi8(c11_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt6_m128i`

```

    __m128i c11_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c11_align_rslt5_m128i = _mm_alignr_epi8(c11_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt7_m128i`

```

    __m128i c11_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c11_align_rslt6_m128i = _mm_alignr_epi8(c11_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt8_m128i`

```

    __m128i c11_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c11_align_rslt7_m128i = _mm_alignr_epi8(c11_load_rslt8_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_rslt9_m128i`

```

    __m128i c11_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c11_align_rslt8_m128i = _mm_alignr_epi8(c11_load_rslt9_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c11_m2(__m128i c11_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_mul_rslt_m128i`

```
    __m128i c11_and_rslt_m128i = _mm_and_si128(c11_shfl_rslt_m128i, SSE4_c11_and_msk1_m128i);
    __m128i c11_mul_rslt_m128i = _mm_mullo_epi32(c11_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_rslt_m128i`

```
    __m128i c11_mul_rslt_m128i = _mm_mullo_epi32(c11_and_rslt_m128i, SSE4_c11_mul_msk1_m128i);
    __m128i c11_rslt_m128i = _mm_srli_epi32(c11_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c11_shfl_rslt_m128i`

```

    __m128i c11_shfl_rslt_m128i = _mm_shuffle_epi8(c11_load_vec_m128i, SSE4_c11_shfl_msk_m128i);
    __m128i c11_and_rslt_m128i = _mm_and_si128(c11_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12`

```

// c12
const __m128i SSE4_c12_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_align_rslt1_m128i`

```
    __m128i c12_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c12_align_rslt1_m128i = _mm_alignr_epi8(c12_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_align_rslt2_m128i`

```
    __m128i c12_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c12_align_rslt2_m128i = _mm_alignr_epi8(c12_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_and_rslt_m128i`

```
    __m128i c12_shfl_rslt_m128i = _mm_shuffle_epi8(c12_load_vec_m128i, SSE4_c12_shfl_msk_m128i);
    __m128i c12_and_rslt_m128i = _mm_and_si128(c12_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_load_rslt1_m128i`

```

    __m128i c12_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c12_m2<0>(c12_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_load_rslt2_m128i`

```

    __m128i c12_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c12_align_rslt1_m128i = _mm_alignr_epi8(c12_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_load_rslt3_m128i`

```

    __m128i c12_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c12_align_rslt2_m128i = _mm_alignr_epi8(c12_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c12_m2(__m128i c12_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_mul_rslt_m128i`

```
    __m128i c12_and_rslt_m128i = _mm_and_si128(c12_shfl_rslt_m128i, SSE4_c12_and_msk1_m128i);
    __m128i c12_mul_rslt_m128i = _mm_mullo_epi32(c12_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_rslt_m128i`

```
    __m128i c12_mul_rslt_m128i = _mm_mullo_epi32(c12_and_rslt_m128i, SSE4_c12_mul_msk1_m128i);
    __m128i c12_rslt_m128i = _mm_srli_epi32(c12_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c12_shfl_rslt_m128i`

```

    __m128i c12_shfl_rslt_m128i = _mm_shuffle_epi8(c12_load_vec_m128i, SSE4_c12_shfl_msk_m128i);
    __m128i c12_and_rslt_m128i = _mm_and_si128(c12_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13`

```

// c13
const __m128i SSE4_c13_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt10_m128i`

```
    __m128i c13_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c13_align_rslt10_m128i = _mm_alignr_epi8(c13_load_rslt11_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt11_m128i`

```
    __m128i c13_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c13_align_rslt11_m128i = _mm_alignr_epi8(c13_load_rslt12_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt12_m128i`

```
    __m128i c13_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c13_align_rslt12_m128i = _mm_alignr_epi8(c13_load_rslt13_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt1_m128i`

```
    __m128i c13_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c13_align_rslt1_m128i = _mm_alignr_epi8(c13_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt2_m128i`

```
    __m128i c13_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c13_align_rslt2_m128i = _mm_alignr_epi8(c13_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt3_m128i`

```
    __m128i c13_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c13_align_rslt3_m128i = _mm_alignr_epi8(c13_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt4_m128i`

```
    __m128i c13_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c13_align_rslt4_m128i = _mm_alignr_epi8(c13_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt5_m128i`

```
    __m128i c13_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c13_align_rslt5_m128i = _mm_alignr_epi8(c13_load_rslt6_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt6_m128i`

```
    __m128i c13_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c13_align_rslt6_m128i = _mm_alignr_epi8(c13_load_rslt7_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt7_m128i`

```
    __m128i c13_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c13_align_rslt7_m128i = _mm_alignr_epi8(c13_load_rslt8_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt8_m128i`

```
    __m128i c13_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c13_align_rslt8_m128i = _mm_alignr_epi8(c13_load_rslt9_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_align_rslt9_m128i`

```
    __m128i c13_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c13_align_rslt9_m128i = _mm_alignr_epi8(c13_load_rslt10_m128i, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_and_rslt_m128i`

```
    __m128i c13_shfl_rslt_m128i = _mm_shuffle_epi8(c13_load_vec_m128i, SSE4_c13_shfl_msk_m128i);
    __m128i c13_and_rslt_m128i = _mm_and_si128(c13_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt10_m128i`

```

    __m128i c13_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c13_align_rslt9_m128i = _mm_alignr_epi8(c13_load_rslt10_m128i,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt11_m128i`

```

    __m128i c13_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c13_align_rslt10_m128i = _mm_alignr_epi8(c13_load_rslt11_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt12_m128i`

```

    __m128i c13_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c13_align_rslt11_m128i = _mm_alignr_epi8(c13_load_rslt12_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt13_m128i`

```

    __m128i c13_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c13_align_rslt12_m128i = _mm_alignr_epi8(c13_load_rslt13_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt1_m128i`

```

    __m128i c13_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c13_m2<0>(c13_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt2_m128i`

```

    __m128i c13_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c13_align_rslt1_m128i = _mm_alignr_epi8(c13_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt3_m128i`

```

    __m128i c13_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c13_align_rslt2_m128i = _mm_alignr_epi8(c13_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt4_m128i`

```

    __m128i c13_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c13_align_rslt3_m128i = _mm_alignr_epi8(c13_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt5_m128i`

```

    __m128i c13_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c13_align_rslt4_m128i = _mm_alignr_epi8(c13_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt6_m128i`

```

    __m128i c13_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c13_align_rslt5_m128i = _mm_alignr_epi8(c13_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt7_m128i`

```

    __m128i c13_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c13_align_rslt6_m128i = _mm_alignr_epi8(c13_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt8_m128i`

```

    __m128i c13_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c13_align_rslt7_m128i = _mm_alignr_epi8(c13_load_rslt8_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_rslt9_m128i`

```

    __m128i c13_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c13_align_rslt8_m128i = _mm_alignr_epi8(c13_load_rslt9_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c13_m2(__m128i c13_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_mul_rslt_m128i`

```
    __m128i c13_and_rslt_m128i = _mm_and_si128(c13_shfl_rslt_m128i, SSE4_c13_and_msk1_m128i);
    __m128i c13_mul_rslt_m128i = _mm_mullo_epi32(c13_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_rslt_m128i`

```
    __m128i c13_mul_rslt_m128i = _mm_mullo_epi32(c13_and_rslt_m128i, SSE4_c13_mul_msk1_m128i);
    __m128i c13_rslt_m128i = _mm_srli_epi32(c13_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c13_shfl_rslt_m128i`

```

    __m128i c13_shfl_rslt_m128i = _mm_shuffle_epi8(c13_load_vec_m128i, SSE4_c13_shfl_msk_m128i);
    __m128i c13_and_rslt_m128i = _mm_and_si128(c13_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14`

```

// c14
const __m128i SSE4_c14_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_align_rslt1_m128i`

```
    __m128i c14_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c14_align_rslt1_m128i = _mm_alignr_epi8(c14_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_align_rslt2_m128i`

```
    __m128i c14_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c14_align_rslt2_m128i = _mm_alignr_epi8(c14_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_align_rslt3_m128i`

```
    __m128i c14_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c14_align_rslt3_m128i = _mm_alignr_epi8(c14_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_align_rslt4_m128i`

```
    __m128i c14_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c14_align_rslt4_m128i = _mm_alignr_epi8(c14_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_align_rslt5_m128i`

```
    __m128i c14_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c14_align_rslt5_m128i = _mm_alignr_epi8(c14_load_rslt6_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_align_rslt6_m128i`

```
    __m128i c14_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c14_align_rslt6_m128i = _mm_alignr_epi8(c14_load_rslt7_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_and_rslt_m128i`

```
    __m128i c14_shfl_rslt_m128i = _mm_shuffle_epi8(c14_load_vec_m128i, SSE4_c14_shfl_msk_m128i);
    __m128i c14_and_rslt_m128i = _mm_and_si128(c14_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_rslt1_m128i`

```

    __m128i c14_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c14_m2<0>(c14_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_rslt2_m128i`

```

    __m128i c14_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c14_align_rslt1_m128i = _mm_alignr_epi8(c14_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_rslt3_m128i`

```

    __m128i c14_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c14_align_rslt2_m128i = _mm_alignr_epi8(c14_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_rslt4_m128i`

```

    __m128i c14_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c14_align_rslt3_m128i = _mm_alignr_epi8(c14_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_rslt5_m128i`

```

    __m128i c14_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c14_align_rslt4_m128i = _mm_alignr_epi8(c14_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_rslt6_m128i`

```

    __m128i c14_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c14_align_rslt5_m128i = _mm_alignr_epi8(c14_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_rslt7_m128i`

```

    __m128i c14_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c14_align_rslt6_m128i = _mm_alignr_epi8(c14_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c14_m2(__m128i c14_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_mul_rslt_m128i`

```
    __m128i c14_and_rslt_m128i = _mm_and_si128(c14_shfl_rslt_m128i, SSE4_c14_and_msk1_m128i);
    __m128i c14_mul_rslt_m128i = _mm_mullo_epi32(c14_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_rslt_m128i`

```
    __m128i c14_mul_rslt_m128i = _mm_mullo_epi32(c14_and_rslt_m128i, SSE4_c14_mul_msk1_m128i);
    __m128i c14_rslt_m128i = _mm_srli_epi32(c14_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c14_shfl_rslt_m128i`

```

    __m128i c14_shfl_rslt_m128i = _mm_shuffle_epi8(c14_load_vec_m128i, SSE4_c14_shfl_msk_m128i);
    __m128i c14_and_rslt_m128i = _mm_and_si128(c14_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15`

```

// c15
const __m128i SSE4_c15_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt10_m128i`

```
    __m128i c15_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c15_align_rslt10_m128i = _mm_alignr_epi8(c15_load_rslt11_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt11_m128i`

```
    __m128i c15_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c15_align_rslt11_m128i = _mm_alignr_epi8(c15_load_rslt12_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt12_m128i`

```
    __m128i c15_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c15_align_rslt12_m128i = _mm_alignr_epi8(c15_load_rslt13_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt13_m128i`

```
    __m128i c15_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c15_align_rslt13_m128i = _mm_alignr_epi8(c15_load_rslt14_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt14_m128i`

```
    __m128i c15_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c15_align_rslt14_m128i = _mm_alignr_epi8(c15_load_rslt15_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt1_m128i`

```
    __m128i c15_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c15_align_rslt1_m128i = _mm_alignr_epi8(c15_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt2_m128i`

```
    __m128i c15_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c15_align_rslt2_m128i = _mm_alignr_epi8(c15_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt3_m128i`

```
    __m128i c15_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c15_align_rslt3_m128i = _mm_alignr_epi8(c15_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt4_m128i`

```
    __m128i c15_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c15_align_rslt4_m128i = _mm_alignr_epi8(c15_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt5_m128i`

```
    __m128i c15_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c15_align_rslt5_m128i = _mm_alignr_epi8(c15_load_rslt6_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt6_m128i`

```
    __m128i c15_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c15_align_rslt6_m128i = _mm_alignr_epi8(c15_load_rslt7_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt7_m128i`

```
    __m128i c15_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c15_align_rslt7_m128i = _mm_alignr_epi8(c15_load_rslt8_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt8_m128i`

```
    __m128i c15_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c15_align_rslt8_m128i = _mm_alignr_epi8(c15_load_rslt9_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_align_rslt9_m128i`

```
    __m128i c15_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c15_align_rslt9_m128i = _mm_alignr_epi8(c15_load_rslt10_m128i, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_and_rslt_m128i`

```
    __m128i c15_shfl_rslt_m128i = _mm_shuffle_epi8(c15_load_vec_m128i, SSE4_c15_shfl_msk_m128i);
    __m128i c15_and_rslt_m128i = _mm_and_si128(c15_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt10_m128i`

```

    __m128i c15_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c15_align_rslt9_m128i = _mm_alignr_epi8(c15_load_rslt10_m128i,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt11_m128i`

```

    __m128i c15_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c15_align_rslt10_m128i = _mm_alignr_epi8(c15_load_rslt11_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt12_m128i`

```

    __m128i c15_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c15_align_rslt11_m128i = _mm_alignr_epi8(c15_load_rslt12_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt13_m128i`

```

    __m128i c15_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c15_align_rslt12_m128i = _mm_alignr_epi8(c15_load_rslt13_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt14_m128i`

```

    __m128i c15_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c15_align_rslt13_m128i = _mm_alignr_epi8(c15_load_rslt14_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt15_m128i`

```

    __m128i c15_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c15_align_rslt14_m128i = _mm_alignr_epi8(c15_load_rslt15_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt1_m128i`

```

    __m128i c15_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c15_m2<0>(c15_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt2_m128i`

```

    __m128i c15_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c15_align_rslt1_m128i = _mm_alignr_epi8(c15_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt3_m128i`

```

    __m128i c15_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c15_align_rslt2_m128i = _mm_alignr_epi8(c15_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt4_m128i`

```

    __m128i c15_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c15_align_rslt3_m128i = _mm_alignr_epi8(c15_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt5_m128i`

```

    __m128i c15_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c15_align_rslt4_m128i = _mm_alignr_epi8(c15_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt6_m128i`

```

    __m128i c15_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c15_align_rslt5_m128i = _mm_alignr_epi8(c15_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt7_m128i`

```

    __m128i c15_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c15_align_rslt6_m128i = _mm_alignr_epi8(c15_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt8_m128i`

```

    __m128i c15_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c15_align_rslt7_m128i = _mm_alignr_epi8(c15_load_rslt8_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_rslt9_m128i`

```

    __m128i c15_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c15_align_rslt8_m128i = _mm_alignr_epi8(c15_load_rslt9_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c15_m2(__m128i c15_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_mul_rslt_m128i`

```
    __m128i c15_and_rslt_m128i = _mm_and_si128(c15_shfl_rslt_m128i, SSE4_c15_and_msk1_m128i);
    __m128i c15_mul_rslt_m128i = _mm_mullo_epi32(c15_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_rslt_m128i`

```
    __m128i c15_mul_rslt_m128i = _mm_mullo_epi32(c15_and_rslt_m128i, SSE4_c15_mul_msk1_m128i);
    __m128i c15_rslt_m128i = _mm_srli_epi32(c15_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c15_shfl_rslt_m128i`

```

    __m128i c15_shfl_rslt_m128i = _mm_shuffle_epi8(c15_load_vec_m128i, SSE4_c15_shfl_msk_m128i);
    __m128i c15_and_rslt_m128i = _mm_and_si128(c15_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c16`

```

// c16
template <int segment>
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c16_load_rslt_m128i`

```

    __m128i c16_load_rslt_m128i = _mm_loadu_si128(its_vector_m128i);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c16_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c16_m2(__m128i c16_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c16_rslt_m128i`

```

    __m128i c16_rslt_m128i = _mm_shuffle_epi8(c16_load_vec_m128i, SSE4_c16_shfl_msk_m128i);
    _mm_storeu_si128((__m128i*)presult, c16_rslt_m128i);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17`

```

// c17
const __m128i SSE4_c17_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt10_m128i`

```
    __m128i c17_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c17_align_rslt10_m128i = _mm_alignr_epi8(c17_load_rslt11_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt11_m128i`

```
    __m128i c17_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c17_align_rslt11_m128i = _mm_alignr_epi8(c17_load_rslt12_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt12_m128i`

```
    __m128i c17_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c17_align_rslt12_m128i = _mm_alignr_epi8(c17_load_rslt13_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt13_m128i`

```
    __m128i c17_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c17_align_rslt13_m128i = _mm_alignr_epi8(c17_load_rslt14_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt14_m128i`

```
    __m128i c17_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c17_align_rslt14_m128i = _mm_alignr_epi8(c17_load_rslt15_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt15_m128i`

```
    __m128i c17_load_rslt16_m128i = _mm_loadu_si128(its_vector_m128i + 15);
    __m128i c17_align_rslt15_m128i = _mm_alignr_epi8(c17_load_rslt16_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt16_m128i`

```
    __m128i c17_load_rslt17_m128i = _mm_loadu_si128(its_vector_m128i + 16);
    __m128i c17_align_rslt16_m128i = _mm_alignr_epi8(c17_load_rslt17_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt1_m128i`

```
    __m128i c17_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c17_align_rslt1_m128i = _mm_alignr_epi8(c17_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt2_m128i`

```
    __m128i c17_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c17_align_rslt2_m128i = _mm_alignr_epi8(c17_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt3_m128i`

```
    __m128i c17_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c17_align_rslt3_m128i = _mm_alignr_epi8(c17_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt4_m128i`

```
    __m128i c17_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c17_align_rslt4_m128i = _mm_alignr_epi8(c17_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt5_m128i`

```
    __m128i c17_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c17_align_rslt5_m128i = _mm_alignr_epi8(c17_load_rslt6_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt6_m128i`

```
    __m128i c17_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c17_align_rslt6_m128i = _mm_alignr_epi8(c17_load_rslt7_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt7_m128i`

```
    __m128i c17_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c17_align_rslt7_m128i = _mm_alignr_epi8(c17_load_rslt8_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt8_m128i`

```
    __m128i c17_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c17_align_rslt8_m128i = _mm_alignr_epi8(c17_load_rslt9_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_align_rslt9_m128i`

```
    __m128i c17_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c17_align_rslt9_m128i = _mm_alignr_epi8(c17_load_rslt10_m128i, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_and_rslt_m128i`

```
    __m128i c17_shfl_rslt_m128i = _mm_shuffle_epi8(c17_load_vec_m128i, SSE4_c17_shfl_msk_m128i);
    __m128i c17_and_rslt_m128i = _mm_and_si128(c17_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_equal_rslt_m128i`

```

    //__m128i c17_equal_rslt_m128i = _mm_cmpeq_epi32(c17_rslt_m128i, SSE4_zero_m128i);
    // int c17_tstz_rslt_int = _mm_testz_si128(c17_equal_rslt_...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt10_m128i`

```

    __m128i c17_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c17_align_rslt9_m128i = _mm_alignr_epi8(c17_load_rslt10_m128i,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt11_m128i`

```

    __m128i c17_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c17_align_rslt10_m128i = _mm_alignr_epi8(c17_load_rslt11_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt12_m128i`

```

    __m128i c17_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c17_align_rslt11_m128i = _mm_alignr_epi8(c17_load_rslt12_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt13_m128i`

```

    __m128i c17_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c17_align_rslt12_m128i = _mm_alignr_epi8(c17_load_rslt13_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt14_m128i`

```

    __m128i c17_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c17_align_rslt13_m128i = _mm_alignr_epi8(c17_load_rslt14_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt15_m128i`

```

    __m128i c17_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c17_align_rslt14_m128i = _mm_alignr_epi8(c17_load_rslt15_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt16_m128i`

```

    __m128i c17_load_rslt16_m128i = _mm_loadu_si128(its_vector_m128i + 15);
    __m128i c17_align_rslt15_m128i = _mm_alignr_epi8(c17_load_rslt16_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt17_m128i`

```

    __m128i c17_load_rslt17_m128i = _mm_loadu_si128(its_vector_m128i + 16);
    __m128i c17_align_rslt16_m128i = _mm_alignr_epi8(c17_load_rslt17_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt1_m128i`

```

    __m128i c17_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c17_m2_s1<0>(c17_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt2_m128i`

```

    __m128i c17_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c17_align_rslt1_m128i = _mm_alignr_epi8(c17_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt3_m128i`

```

    __m128i c17_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c17_align_rslt2_m128i = _mm_alignr_epi8(c17_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt4_m128i`

```

    __m128i c17_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c17_align_rslt3_m128i = _mm_alignr_epi8(c17_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt5_m128i`

```

    __m128i c17_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c17_align_rslt4_m128i = _mm_alignr_epi8(c17_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt6_m128i`

```

    __m128i c17_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c17_align_rslt5_m128i = _mm_alignr_epi8(c17_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt7_m128i`

```

    __m128i c17_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c17_align_rslt6_m128i = _mm_alignr_epi8(c17_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt8_m128i`

```

    __m128i c17_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c17_align_rslt7_m128i = _mm_alignr_epi8(c17_load_rslt8_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_rslt9_m128i`

```

    __m128i c17_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c17_align_rslt8_m128i = _mm_alignr_epi8(c17_load_rslt9_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c17_m2_s1(__m128i c17_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_mul_rslt_m128i`

```
    __m128i c17_and_rslt_m128i = _mm_and_si128(c17_shfl_rslt_m128i, SSE4_c17_and_msk1_m128i);
    __m128i c17_mul_rslt_m128i = _mm_mullo_epi32(c17_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_rslt_m128i`

```
    __m128i c17_mul_rslt_m128i = _mm_mullo_epi32(c17_and_rslt_m128i, SSE4_c17_mul_msk1_m128i);
    __m128i c17_rslt_m128i = _mm_srli_epi32(c17_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_shfl_rslt_m128i`

```

    __m128i c17_shfl_rslt_m128i = _mm_shuffle_epi8(c17_load_vec_m128i, SSE4_c17_shfl_msk_m128i);
    __m128i c17_and_rslt_m128i = _mm_and_si128(c17_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c17_tstz_rslt_int`

```
    //__m128i c17_equal_rslt_m128i = _mm_cmpeq_epi32(c17_rslt_m128i, SSE4_zero_m128i);
    // int c17_tstz_rslt_int = _mm_testz_si128(c17_equal_rslt_m...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18`

```

// c18
const __m128i SSE4_c18_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt1_m128i`

```
    __m128i c18_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c18_align_rslt1_m128i = _mm_alignr_epi8(c18_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt2_m128i`

```
    __m128i c18_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c18_align_rslt2_m128i = _mm_alignr_epi8(c18_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt3_m128i`

```
    __m128i c18_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c18_align_rslt3_m128i = _mm_alignr_epi8(c18_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt4_m128i`

```
    __m128i c18_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c18_align_rslt4_m128i = _mm_alignr_epi8(c18_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt5_m128i`

```
    __m128i c18_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c18_align_rslt5_m128i = _mm_alignr_epi8(c18_load_rslt6_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt6_m128i`

```
    __m128i c18_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c18_align_rslt6_m128i = _mm_alignr_epi8(c18_load_rslt7_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt7_m128i`

```
    __m128i c18_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c18_align_rslt7_m128i = _mm_alignr_epi8(c18_load_rslt8_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_align_rslt8_m128i`

```
    __m128i c18_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c18_align_rslt8_m128i = _mm_alignr_epi8(c18_load_rslt9_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_and_rslt_m128i`

```
    __m128i c18_shfl_rslt_m128i = _mm_shuffle_epi8(c18_load_vec_m128i, SSE4_c18_shfl_msk_m128i);
    __m128i c18_and_rslt_m128i = _mm_and_si128(c18_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt1_m128i`

```

    __m128i c18_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c18_m2<0>(c18_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt2_m128i`

```

    __m128i c18_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c18_align_rslt1_m128i = _mm_alignr_epi8(c18_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt3_m128i`

```

    __m128i c18_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c18_align_rslt2_m128i = _mm_alignr_epi8(c18_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt4_m128i`

```

    __m128i c18_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c18_align_rslt3_m128i = _mm_alignr_epi8(c18_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt5_m128i`

```

    __m128i c18_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c18_align_rslt4_m128i = _mm_alignr_epi8(c18_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt6_m128i`

```

    __m128i c18_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c18_align_rslt5_m128i = _mm_alignr_epi8(c18_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt7_m128i`

```

    __m128i c18_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c18_align_rslt6_m128i = _mm_alignr_epi8(c18_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt8_m128i`

```

    __m128i c18_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c18_align_rslt7_m128i = _mm_alignr_epi8(c18_load_rslt8_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_rslt9_m128i`

```

    __m128i c18_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c18_align_rslt8_m128i = _mm_alignr_epi8(c18_load_rslt9_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c18_m2(__m128i c18_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_mul_rslt_m128i`

```
    __m128i c18_and_rslt_m128i = _mm_and_si128(c18_shfl_rslt_m128i, SSE4_c18_and_msk1_m128i);
    __m128i c18_mul_rslt_m128i = _mm_mullo_epi32(c18_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_rslt_m128i`

```
    __m128i c18_mul_rslt_m128i = _mm_mullo_epi32(c18_and_rslt_m128i, SSE4_c18_mul_msk1_m128i);
    __m128i c18_rslt_m128i = _mm_srli_epi32(c18_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c18_shfl_rslt_m128i`

```

    __m128i c18_shfl_rslt_m128i = _mm_shuffle_epi8(c18_load_vec_m128i, SSE4_c18_shfl_msk_m128i);
    __m128i c18_and_rslt_m128i = _mm_and_si128(c18_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19`

```

// c19
const __m128i SSE4_c19_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt10_m128i`

```
    __m128i c19_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c19_align_rslt10_m128i = _mm_alignr_epi8(c19_load_rslt11_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt11_m128i`

```
    __m128i c19_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c19_align_rslt11_m128i = _mm_alignr_epi8(c19_load_rslt12_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt12_m128i`

```
    __m128i c19_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c19_align_rslt12_m128i = _mm_alignr_epi8(c19_load_rslt13_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt13_m128i`

```
    __m128i c19_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c19_align_rslt13_m128i = _mm_alignr_epi8(c19_load_rslt14_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt14_m128i`

```
    __m128i c19_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c19_align_rslt14_m128i = _mm_alignr_epi8(c19_load_rslt15_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt15_m128i`

```
    __m128i c19_load_rslt16_m128i = _mm_loadu_si128(its_vector_m128i + 15);
    __m128i c19_align_rslt15_m128i = _mm_alignr_epi8(c19_load_rslt16_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt16_m128i`

```
    __m128i c19_load_rslt17_m128i = _mm_loadu_si128(its_vector_m128i + 16);
    __m128i c19_align_rslt16_m128i = _mm_alignr_epi8(c19_load_rslt17_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt17_m128i`

```
    __m128i c19_load_rslt18_m128i = _mm_loadu_si128(its_vector_m128i + 17);
    __m128i c19_align_rslt17_m128i = _mm_alignr_epi8(c19_load_rslt18_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt18_m128i`

```
    __m128i c19_load_rslt19_m128i = _mm_loadu_si128(its_vector_m128i + 18);
    __m128i c19_align_rslt18_m128i = _mm_alignr_epi8(c19_load_rslt19_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt1_m128i`

```
    __m128i c19_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c19_align_rslt1_m128i = _mm_alignr_epi8(c19_load_rslt2_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt2_m128i`

```
    __m128i c19_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c19_align_rslt2_m128i = _mm_alignr_epi8(c19_load_rslt3_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt3_m128i`

```
    __m128i c19_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c19_align_rslt3_m128i = _mm_alignr_epi8(c19_load_rslt4_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt4_m128i`

```
    __m128i c19_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c19_align_rslt4_m128i = _mm_alignr_epi8(c19_load_rslt5_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt5_m128i`

```
    __m128i c19_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c19_align_rslt5_m128i = _mm_alignr_epi8(c19_load_rslt6_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt6_m128i`

```
    __m128i c19_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c19_align_rslt6_m128i = _mm_alignr_epi8(c19_load_rslt7_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt7_m128i`

```
    __m128i c19_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c19_align_rslt7_m128i = _mm_alignr_epi8(c19_load_rslt8_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt8_m128i`

```
    __m128i c19_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c19_align_rslt8_m128i = _mm_alignr_epi8(c19_load_rslt9_m128i, c1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_align_rslt9_m128i`

```
    __m128i c19_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c19_align_rslt9_m128i = _mm_alignr_epi8(c19_load_rslt10_m128i, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_and_rslt_m128i`

```
    __m128i c19_shfl_rslt_m128i = _mm_shuffle_epi8(c19_load_vec_m128i, SSE4_c19_shfl_msk_m128i);
    __m128i c19_and_rslt_m128i = _mm_and_si128(c19_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt10_m128i`

```

    __m128i c19_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c19_align_rslt9_m128i = _mm_alignr_epi8(c19_load_rslt10_m128i,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt11_m128i`

```

    __m128i c19_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c19_align_rslt10_m128i = _mm_alignr_epi8(c19_load_rslt11_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt12_m128i`

```

    __m128i c19_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c19_align_rslt11_m128i = _mm_alignr_epi8(c19_load_rslt12_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt13_m128i`

```

    __m128i c19_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c19_align_rslt12_m128i = _mm_alignr_epi8(c19_load_rslt13_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt14_m128i`

```

    __m128i c19_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c19_align_rslt13_m128i = _mm_alignr_epi8(c19_load_rslt14_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt15_m128i`

```

    __m128i c19_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c19_align_rslt14_m128i = _mm_alignr_epi8(c19_load_rslt15_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt16_m128i`

```

    __m128i c19_load_rslt16_m128i = _mm_loadu_si128(its_vector_m128i + 15);
    __m128i c19_align_rslt15_m128i = _mm_alignr_epi8(c19_load_rslt16_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt17_m128i`

```

    __m128i c19_load_rslt17_m128i = _mm_loadu_si128(its_vector_m128i + 16);
    __m128i c19_align_rslt16_m128i = _mm_alignr_epi8(c19_load_rslt17_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt18_m128i`

```

    __m128i c19_load_rslt18_m128i = _mm_loadu_si128(its_vector_m128i + 17);
    __m128i c19_align_rslt17_m128i = _mm_alignr_epi8(c19_load_rslt18_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt19_m128i`

```

    __m128i c19_load_rslt19_m128i = _mm_loadu_si128(its_vector_m128i + 18);
    __m128i c19_align_rslt18_m128i = _mm_alignr_epi8(c19_load_rslt19_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt1_m128i`

```

    __m128i c19_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c19_m2_s1<0>(c19_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt2_m128i`

```

    __m128i c19_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c19_align_rslt1_m128i = _mm_alignr_epi8(c19_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt3_m128i`

```

    __m128i c19_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c19_align_rslt2_m128i = _mm_alignr_epi8(c19_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt4_m128i`

```

    __m128i c19_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c19_align_rslt3_m128i = _mm_alignr_epi8(c19_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt5_m128i`

```

    __m128i c19_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c19_align_rslt4_m128i = _mm_alignr_epi8(c19_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt6_m128i`

```

    __m128i c19_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c19_align_rslt5_m128i = _mm_alignr_epi8(c19_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt7_m128i`

```

    __m128i c19_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c19_align_rslt6_m128i = _mm_alignr_epi8(c19_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt8_m128i`

```

    __m128i c19_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c19_align_rslt7_m128i = _mm_alignr_epi8(c19_load_rslt8_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_rslt9_m128i`

```

    __m128i c19_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c19_align_rslt8_m128i = _mm_alignr_epi8(c19_load_rslt9_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c19_m2_s1(__m128i c19_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_mul_rslt_m128i`

```
    __m128i c19_and_rslt_m128i = _mm_and_si128(c19_shfl_rslt_m128i, SSE4_c19_and_msk1_m128i);
    __m128i c19_mul_rslt_m128i = _mm_mullo_epi32(c19_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_rslt_m128i`

```
    __m128i c19_mul_rslt_m128i = _mm_mullo_epi32(c19_and_rslt_m128i, SSE4_c19_mul_msk1_m128i);
    __m128i c19_rslt_m128i = _mm_srli_epi32(c19_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c19_shfl_rslt_m128i`

```

    __m128i c19_shfl_rslt_m128i = _mm_shuffle_epi8(c19_load_vec_m128i, SSE4_c19_shfl_msk_m128i);
    __m128i c19_and_rslt_m128i = _mm_and_si128(c19_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c1_and_rslt_m128i`

```
    __m128i c1_shfl_rslt_m128i = _mm_shuffle_epi8(c1_load_vec_m128i, SSE4_c1_shfl_msk_m128i);
    __m128i c1_and_rslt_m128i = _mm_and_si128(c1_shfl_rs...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c1_load_rslt_m128i`

```

    __m128i c1_load_rslt_m128i = _mm_loadu_si128(its_vector_m128i);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c1_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c1_m2(__m128i c1_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c1_mul_rslt_m128i`

```
    __m128i c1_and_rslt_m128i = _mm_and_si128(c1_shfl_rslt_m128i, SSE4_c1_and_msk1_m128i);
    __m128i c1_mul_rslt_m128i = _mm_mullo_epi32(c1_and_rslt...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c1_rslt_m128i`

```
    __m128i c1_mul_rslt_m128i = _mm_mullo_epi32(c1_and_rslt_m128i, SSE4_c1_mul_msk1_m128i);
    __m128i c1_rslt_m128i = _mm_srli_epi32(c1_mul_rslt_m12...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c1_shfl_rslt_m128i`

```

    __m128i c1_shfl_rslt_m128i = _mm_shuffle_epi8(c1_load_vec_m128i, SSE4_c1_shfl_msk_m128i);
    __m128i c1_and_rslt_m128i = _mm_and_si128(c1_shfl_r...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20`

```

// c20
const __m128i SSE4_c20_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_align_rslt1_m128i`

```
    __m128i c20_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c20_align_rslt1_m128i = _mm_alignr_epi8(c20_load_rslt2_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_align_rslt2_m128i`

```
    __m128i c20_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c20_align_rslt2_m128i = _mm_alignr_epi8(c20_load_rslt3_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_align_rslt3_m128i`

```
    __m128i c20_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c20_align_rslt3_m128i = _mm_alignr_epi8(c20_load_rslt4_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_align_rslt4_m128i`

```
    __m128i c20_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c20_align_rslt4_m128i = _mm_alignr_epi8(c20_load_rslt5_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_and_rslt_m128i`

```
    __m128i c20_shfl_rslt_m128i = _mm_shuffle_epi8(c20_load_vec_m128i, SSE4_c20_shfl_msk_m128i);
    __m128i c20_and_rslt_m128i = _mm_and_si128(c20_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_load_rslt1_m128i`

```

    __m128i c20_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c20_m2<0>(c20_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_load_rslt2_m128i`

```

    __m128i c20_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c20_align_rslt1_m128i = _mm_alignr_epi8(c20_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_load_rslt3_m128i`

```

    __m128i c20_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c20_align_rslt2_m128i = _mm_alignr_epi8(c20_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_load_rslt4_m128i`

```

    __m128i c20_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c20_align_rslt3_m128i = _mm_alignr_epi8(c20_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_load_rslt5_m128i`

```

    __m128i c20_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c20_align_rslt4_m128i = _mm_alignr_epi8(c20_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c20_m2(__m128i c20_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_mul_rslt_m128i`

```
    __m128i c20_and_rslt_m128i = _mm_and_si128(c20_shfl_rslt_m128i, SSE4_c20_and_msk1_m128i);
    __m128i c20_mul_rslt_m128i = _mm_mullo_epi32(c20_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_rslt_m128i`

```
    __m128i c20_mul_rslt_m128i = _mm_mullo_epi32(c20_and_rslt_m128i, SSE4_c20_mul_msk1_m128i);
    __m128i c20_rslt_m128i = _mm_srli_epi32(c20_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c20_shfl_rslt_m128i`

```

    __m128i c20_shfl_rslt_m128i = _mm_shuffle_epi8(c20_load_vec_m128i, SSE4_c20_shfl_msk_m128i);
    __m128i c20_and_rslt_m128i = _mm_and_si128(c20_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21`

```

// c21
const __m128i SSE4_c21_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt10_m128i`

```
    __m128i c21_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c21_align_rslt10_m128i = _mm_alignr_epi8(c21_load_rslt11_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt11_m128i`

```
    __m128i c21_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c21_align_rslt11_m128i = _mm_alignr_epi8(c21_load_rslt12_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt12_m128i`

```
    __m128i c21_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c21_align_rslt12_m128i = _mm_alignr_epi8(c21_load_rslt13_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt13_m128i`

```
    __m128i c21_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c21_align_rslt13_m128i = _mm_alignr_epi8(c21_load_rslt14_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt14_m128i`

```
    __m128i c21_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c21_align_rslt14_m128i = _mm_alignr_epi8(c21_load_rslt15_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt15_m128i`

```
    __m128i c21_load_rslt16_m128i = _mm_loadu_si128(its_vector_m128i + 15);
    __m128i c21_align_rslt15_m128i = _mm_alignr_epi8(c21_load_rslt16_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt16_m128i`

```
    __m128i c21_load_rslt17_m128i = _mm_loadu_si128(its_vector_m128i + 16);
    __m128i c21_align_rslt16_m128i = _mm_alignr_epi8(c21_load_rslt17_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt17_m128i`

```
    __m128i c21_load_rslt18_m128i = _mm_loadu_si128(its_vector_m128i + 17);
    __m128i c21_align_rslt17_m128i = _mm_alignr_epi8(c21_load_rslt18_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt18_m128i`

```
    __m128i c21_load_rslt19_m128i = _mm_loadu_si128(its_vector_m128i + 18);
    __m128i c21_align_rslt18_m128i = _mm_alignr_epi8(c21_load_rslt19_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt19_m128i`

```
    __m128i c21_load_rslt20_m128i = _mm_loadu_si128(its_vector_m128i + 19);
    __m128i c21_align_rslt19_m128i = _mm_alignr_epi8(c21_load_rslt20_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt1_m128i`

```
    __m128i c21_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c21_align_rslt1_m128i = _mm_alignr_epi8(c21_load_rslt2_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt20_m128i`

```
    __m128i c21_load_rslt21_m128i = _mm_loadu_si128(its_vector_m128i + 20);
    __m128i c21_align_rslt20_m128i = _mm_alignr_epi8(c21_load_rslt21_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt2_m128i`

```
    __m128i c21_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c21_align_rslt2_m128i = _mm_alignr_epi8(c21_load_rslt3_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt3_m128i`

```
    __m128i c21_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c21_align_rslt3_m128i = _mm_alignr_epi8(c21_load_rslt4_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt4_m128i`

```
    __m128i c21_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c21_align_rslt4_m128i = _mm_alignr_epi8(c21_load_rslt5_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt5_m128i`

```
    __m128i c21_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c21_align_rslt5_m128i = _mm_alignr_epi8(c21_load_rslt6_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt6_m128i`

```
    __m128i c21_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c21_align_rslt6_m128i = _mm_alignr_epi8(c21_load_rslt7_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt7_m128i`

```
    __m128i c21_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c21_align_rslt7_m128i = _mm_alignr_epi8(c21_load_rslt8_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt8_m128i`

```
    __m128i c21_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c21_align_rslt8_m128i = _mm_alignr_epi8(c21_load_rslt9_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_align_rslt9_m128i`

```
    __m128i c21_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c21_align_rslt9_m128i = _mm_alignr_epi8(c21_load_rslt10_m128i, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_and_rslt_m128i`

```
    __m128i c21_shfl_rslt_m128i = _mm_shuffle_epi8(c21_load_vec_m128i, SSE4_c21_shfl_msk_m128i);
    __m128i c21_and_rslt_m128i = _mm_and_si128(c21_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt10_m128i`

```

    __m128i c21_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c21_align_rslt9_m128i = _mm_alignr_epi8(c21_load_rslt10_m128i,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt11_m128i`

```

    __m128i c21_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c21_align_rslt10_m128i = _mm_alignr_epi8(c21_load_rslt11_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt12_m128i`

```

    __m128i c21_load_rslt12_m128i = _mm_loadu_si128(its_vector_m128i + 11);
    __m128i c21_align_rslt11_m128i = _mm_alignr_epi8(c21_load_rslt12_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt13_m128i`

```

    __m128i c21_load_rslt13_m128i = _mm_loadu_si128(its_vector_m128i + 12);
    __m128i c21_align_rslt12_m128i = _mm_alignr_epi8(c21_load_rslt13_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt14_m128i`

```

    __m128i c21_load_rslt14_m128i = _mm_loadu_si128(its_vector_m128i + 13);
    __m128i c21_align_rslt13_m128i = _mm_alignr_epi8(c21_load_rslt14_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt15_m128i`

```

    __m128i c21_load_rslt15_m128i = _mm_loadu_si128(its_vector_m128i + 14);
    __m128i c21_align_rslt14_m128i = _mm_alignr_epi8(c21_load_rslt15_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt16_m128i`

```

    __m128i c21_load_rslt16_m128i = _mm_loadu_si128(its_vector_m128i + 15);
    __m128i c21_align_rslt15_m128i = _mm_alignr_epi8(c21_load_rslt16_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt17_m128i`

```

    __m128i c21_load_rslt17_m128i = _mm_loadu_si128(its_vector_m128i + 16);
    __m128i c21_align_rslt16_m128i = _mm_alignr_epi8(c21_load_rslt17_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt18_m128i`

```

    __m128i c21_load_rslt18_m128i = _mm_loadu_si128(its_vector_m128i + 17);
    __m128i c21_align_rslt17_m128i = _mm_alignr_epi8(c21_load_rslt18_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt19_m128i`

```

    __m128i c21_load_rslt19_m128i = _mm_loadu_si128(its_vector_m128i + 18);
    __m128i c21_align_rslt18_m128i = _mm_alignr_epi8(c21_load_rslt19_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt1_m128i`

```

    __m128i c21_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c21_m2_s1<0>(c21_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt20_m128i`

```

    __m128i c21_load_rslt20_m128i = _mm_loadu_si128(its_vector_m128i + 19);
    __m128i c21_align_rslt19_m128i = _mm_alignr_epi8(c21_load_rslt20_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt21_m128i`

```

    __m128i c21_load_rslt21_m128i = _mm_loadu_si128(its_vector_m128i + 20);
    __m128i c21_align_rslt20_m128i = _mm_alignr_epi8(c21_load_rslt21_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt2_m128i`

```

    __m128i c21_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c21_align_rslt1_m128i = _mm_alignr_epi8(c21_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt3_m128i`

```

    __m128i c21_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c21_align_rslt2_m128i = _mm_alignr_epi8(c21_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt4_m128i`

```

    __m128i c21_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c21_align_rslt3_m128i = _mm_alignr_epi8(c21_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt5_m128i`

```

    __m128i c21_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c21_align_rslt4_m128i = _mm_alignr_epi8(c21_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt6_m128i`

```

    __m128i c21_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c21_align_rslt5_m128i = _mm_alignr_epi8(c21_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt7_m128i`

```

    __m128i c21_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c21_align_rslt6_m128i = _mm_alignr_epi8(c21_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt8_m128i`

```

    __m128i c21_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c21_align_rslt7_m128i = _mm_alignr_epi8(c21_load_rslt8_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_rslt9_m128i`

```

    __m128i c21_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c21_align_rslt8_m128i = _mm_alignr_epi8(c21_load_rslt9_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_load_vec_m128i`

```
template <int segment>
inline void decompress_sse4_c21_m2_s1(__m128i c21_load_vec_m128i, unsigned int*& presult)
{
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_mul_rslt_m128i`

```
    __m128i c21_and_rslt_m128i = _mm_and_si128(c21_shfl_rslt_m128i, SSE4_c21_and_msk1_m128i);
    __m128i c21_mul_rslt_m128i = _mm_mullo_epi32(c21_and...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_rslt_m128i`

```
    __m128i c21_mul_rslt_m128i = _mm_mullo_epi32(c21_and_rslt_m128i, SSE4_c21_mul_msk1_m128i);
    __m128i c21_rslt_m128i = _mm_srli_epi32(c21_mul_rsl...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c21_shfl_rslt_m128i`

```

    __m128i c21_shfl_rslt_m128i = _mm_shuffle_epi8(c21_load_vec_m128i, SSE4_c21_shfl_msk_m128i);
    __m128i c21_and_rslt_m128i = _mm_and_si128(c21_s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22`

```

// c22
const __m128i SSE4_c22_and_msk1_m128i =
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt10_m128i`

```
    __m128i c22_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c22_align_rslt10_m128i = _mm_alignr_epi8(c22_load_rslt11_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt1_m128i`

```
    __m128i c22_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c22_align_rslt1_m128i = _mm_alignr_epi8(c22_load_rslt2_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt2_m128i`

```
    __m128i c22_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c22_align_rslt2_m128i = _mm_alignr_epi8(c22_load_rslt3_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt3_m128i`

```
    __m128i c22_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c22_align_rslt3_m128i = _mm_alignr_epi8(c22_load_rslt4_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt4_m128i`

```
    __m128i c22_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c22_align_rslt4_m128i = _mm_alignr_epi8(c22_load_rslt5_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt5_m128i`

```
    __m128i c22_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c22_align_rslt5_m128i = _mm_alignr_epi8(c22_load_rslt6_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt6_m128i`

```
    __m128i c22_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c22_align_rslt6_m128i = _mm_alignr_epi8(c22_load_rslt7_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt7_m128i`

```
    __m128i c22_load_rslt8_m128i = _mm_loadu_si128(its_vector_m128i + 7);
    __m128i c22_align_rslt7_m128i = _mm_alignr_epi8(c22_load_rslt8_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt8_m128i`

```
    __m128i c22_load_rslt9_m128i = _mm_loadu_si128(its_vector_m128i + 8);
    __m128i c22_align_rslt8_m128i = _mm_alignr_epi8(c22_load_rslt9_m128i, c2...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_align_rslt9_m128i`

```
    __m128i c22_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c22_align_rslt9_m128i = _mm_alignr_epi8(c22_load_rslt10_m128i, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_and_rslt_m128i`

```
    __m128i c22_shfl_rslt_m128i = _mm_shuffle_epi8(c22_load_vec_m128i, SSE4_c22_shfl_msk_m128i);
    __m128i c22_and_rslt_m128i = _mm_and_si128(c22_sh...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt10_m128i`

```

    __m128i c22_load_rslt10_m128i = _mm_loadu_si128(its_vector_m128i + 9);
    __m128i c22_align_rslt9_m128i = _mm_alignr_epi8(c22_load_rslt10_m128i,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt11_m128i`

```

    __m128i c22_load_rslt11_m128i = _mm_loadu_si128(its_vector_m128i + 10);
    __m128i c22_align_rslt10_m128i = _mm_alignr_epi8(c22_load_rslt11_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt1_m128i`

```

    __m128i c22_load_rslt1_m128i = _mm_loadu_si128(its_vector_m128i);
    decompress_sse4_c22_m2<0>(c22_load_rslt1_m128i, presult);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt2_m128i`

```

    __m128i c22_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c22_align_rslt1_m128i = _mm_alignr_epi8(c22_load_rslt2_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt3_m128i`

```

    __m128i c22_load_rslt3_m128i = _mm_loadu_si128(its_vector_m128i + 2);
    __m128i c22_align_rslt2_m128i = _mm_alignr_epi8(c22_load_rslt3_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt4_m128i`

```

    __m128i c22_load_rslt4_m128i = _mm_loadu_si128(its_vector_m128i + 3);
    __m128i c22_align_rslt3_m128i = _mm_alignr_epi8(c22_load_rslt4_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt5_m128i`

```

    __m128i c22_load_rslt5_m128i = _mm_loadu_si128(its_vector_m128i + 4);
    __m128i c22_align_rslt4_m128i = _mm_alignr_epi8(c22_load_rslt5_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt6_m128i`

```

    __m128i c22_load_rslt6_m128i = _mm_loadu_si128(its_vector_m128i + 5);
    __m128i c22_align_rslt5_m128i = _mm_alignr_epi8(c22_load_rslt6_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `c22_load_rslt7_m128i`

```

    __m128i c22_load_rslt7_m128i = _mm_loadu_si128(its_vector_m128i + 6);
    __m128i c22_align_rslt6_m128i = _mm_alignr_epi8(c22_load_rslt7_m128i, c...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## F

### `FUNCTIONS`

```
////////////////////////////////////////////////
// FUNCTIONS
////////////////////////////////////////////////
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## I

### `Inc`

```
/*
 * Copyright 2014-present Alibaba Inc.
 *
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## L

### `LICENSE`

```
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## M

### `MAVX2`

```

#ifdef MAVX2
  const __m128i SSE4_c15_srlv_off1 = _mm_set_epi32(5, 6, 7, 0);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## S

### `SSE4_c10_and_msk1_m128i`

```
// c10
const __m128i SSE4_c10_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0xFF, 0xC0, 0x00, 0x00, 0x3F, 0xF0, 0x00, 0x00, 0x0F, 0xFC, 0x00, 0x00, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c10_mul_msk1_m128i`

```

const __m128i SSE4_c10_mul_msk1_m128i = _mm_set_epi32(0x01, 0x04, 0x10, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c10_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c10_shfl_msk_m128i =
        _mm_set_epi8(0xFF, 0xFF, segment + 4, segment + 3, 0xFF, 0xFF, segment ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c11_and_msk1_m128i`

```
// c11
const __m128i SSE4_c11_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x0F, 0xFE, 0x00, 0x01, 0xFF, 0xC0, 0x00, 0x00, 0x3F, 0xF8, 0x00, 0x00, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c11_and_msk2_m128i`

```

const __m128i SSE4_c11_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0xFF, 0xE0, 0x00, 0x00, 0x1F, 0xFC, 0x00, 0x03, 0xFF, 0x80, 0x00, 0x00, 0x7F, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c11_mul_msk1_m128i`

```

const __m128i SSE4_c11_mul_msk1_m128i = _mm_set_epi32(0x20, 0x01, 0x08, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c11_mul_msk2_m128i`

```

const __m128i SSE4_c11_mul_msk2_m128i = _mm_set_epi32(0x04, 0x20, 0x01, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c11_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c11_shfl_msk_m128i =
        _mm_set_epi8(0xFF, 0xFF, segment + 5, segment + 4, 0xFF, segment + 4, s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c12_and_msk1_m128i`

```
// c12
const __m128i SSE4_c12_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0xFF, 0xF0, 0x00, 0x00, 0x0F, 0xFF, 0x00, 0x00, 0xFF, 0xF0, 0x00, 0x00, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c12_mul_msk1_m128i`

```

const __m128i SSE4_c12_mul_msk1_m128i = _mm_set_epi32(0x01, 0x10, 0x01, 0x10);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c12_shfl_msk_m128i`

```
{
    __m128i SSE4_c12_shfl_msk_m128i =
        _mm_set_epi8(0xFF, 0xFF, segment + 5, segment + 4, 0xFF, 0xFF, segment + 4, segment + 3, 0xFF, 0xFF,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c13_and_msk1_m128i`

```
// c13
const __m128i SSE4_c13_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x0F, 0xFF, 0x80, 0x00, 0x00, 0x7F, 0xFC, 0x00, 0x03, 0xFF, 0xE0, 0x00, 0x00, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c13_and_msk2_m128i`

```

const __m128i SSE4_c13_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0xFF, 0xF8, 0x00, 0x07, 0xFF, 0xC0, 0x00, 0x00, 0x3F, 0xFE, 0x00, 0x01, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c13_mul_msk1_m128i`

```

const __m128i SSE4_c13_mul_msk1_m128i = _mm_set_epi32(0x01, 0x20, 0x04, 0x80);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c13_mul_msk2_m128i`

```

const __m128i SSE4_c13_mul_msk2_m128i = _mm_set_epi32(0x08, 0x01, 0x20, 0x04);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c13_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c13_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 6, segment + 5, segment + 4, 0xFF, 0xFF, s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c14_and_msk1_m128i`

```
// c14
const __m128i SSE4_c14_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0xFF, 0xFC, 0x00, 0x03, 0xFF, 0xF0, 0x00, 0x0F, 0xFF, 0xC0, 0x00, 0x00, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c14_mul_msk1_m128i`

```

const __m128i SSE4_c14_mul_msk1_m128i = _mm_set_epi32(0x10, 0x04, 0x01, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c14_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c14_shfl_msk_m128i =
        _mm_set_epi8(0xFF, 0xFF, segment + 6, segment + 5, 0xFF, segment + 5, s...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_and_msk1_m128i`

```
// c15
const __m128i SSE4_c15_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x0F, 0xFF, 0xE0, 0x00, 0x1F, 0xFF, 0xC0, 0x00, 0x3F, 0xFF, 0x80, 0x00, 0x00, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_and_msk2_m128i`

```

const __m128i SSE4_c15_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0xFF, 0xFE, 0x00, 0x01, 0xFF, 0xFC, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x07, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_mul_msk1_m128i`

```

const __m128i SSE4_c15_mul_msk1_m128i = _mm_set_epi32(0x04, 0x02, 0x01, 0x80);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_mul_msk2_m128i`

```

const __m128i SSE4_c15_mul_msk2_m128i = _mm_set_epi32(0x08, 0x04, 0x02, 0x01);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c15_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 7, segment + 6, segment + 5, 0xFF, segment...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_shfl_msk_m2_1`

```

const      __m128i SSE4_c15_shfl_msk_m2_1 = _mm_set_epi8(0xFF, 7, 6, 5,
                            0xFF, 5, 4, 3,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_shfl_msk_m2_2`

```

const      __m128i SSE4_c15_shfl_msk_m2_2 = _mm_set_epi8(0xFF, 0xFF, 14, 13,
                        0xFF, 13, 12, 11,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_shfl_msk_m2_last_1`

```

const     __m128i SSE4_c15_shfl_msk_m2_last_1 = _mm_set_epi8(0xFF, 8, 7, 6,
                            0xFF, 6, 5, 4,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_shfl_msk_m2_last_2`

```

const     __m128i SSE4_c15_shfl_msk_m2_last_2 = _mm_set_epi8(0xFF, 0xFF, 15, 14,
                        0xFF, 14, 13, 12,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_srlv_off1`

```
#ifdef MAVX2
  const __m128i SSE4_c15_srlv_off1 = _mm_set_epi32(5, 6, 7, 0);
  const __m128i SSE4_c15_srlv_off2 = _mm_set_epi32(1, 2, 3, 4);
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c15_srlv_off2`

```
  const __m128i SSE4_c15_srlv_off1 = _mm_set_epi32(5, 6, 7, 0);
  const __m128i SSE4_c15_srlv_off2 = _mm_set_epi32(1, 2, 3, 4);
#else
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c16_shfl_msk_m128i`

```
{
    __m128i SSE4_c16_shfl_msk_m128i =
        _mm_set_epi8(0xFF, 0xFF, segment + 7, segment + 6, 0xFF, 0xFF, segment + 5, segment + 4, 0xFF, 0xFF,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c17_and_msk1_m128i`

```
// c17
const __m128i SSE4_c17_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x0F, 0xFF, 0xF8, 0x00, 0x07, 0xFF, 0xFC, 0x00, 0x03, 0xFF, 0xFE, 0x00, 0x01, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c17_and_msk2_m128i`

```

const __m128i SSE4_c17_and_msk2_m128i =
    _mm_set_epi8(0x00, 0xFF, 0xFF, 0x80, 0x00, 0x7F, 0xFF, 0xC0, 0x00, 0x3F, 0xFF, 0xE0, 0x00, 0x1F, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c17_mul_msk1_m128i`

```

const __m128i SSE4_c17_mul_msk1_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c17_mul_msk2_m128i`

```

const __m128i SSE4_c17_mul_msk2_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c17_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c17_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 8, segment + 7, segment + 6, 0xFF, segment...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c18_and_msk1_m128i`

```
// c18
const __m128i SSE4_c18_and_msk1_m128i =
    _mm_set_epi8(0x00, 0xFF, 0xFF, 0xC0, 0x00, 0x3F, 0xFF, 0xF0, 0x00, 0x0F, 0xFF, 0xFC, 0x00, 0x03, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c18_mul_msk1_m128i`

```

const __m128i SSE4_c18_mul_msk1_m128i = _mm_set_epi32(0x01, 0x04, 0x10, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c18_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c18_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 8, segment + 7, segment + 6, 0xFF, segment...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c19_and_msk1_m128i`

```
// c19
const __m128i SSE4_c19_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x0F, 0xFF, 0xFE, 0x01, 0xFF, 0xFF, 0xC0, 0x00, 0x3F, 0xFF, 0xF8, 0x00, 0x07, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c19_and_msk2_m128i`

```

const __m128i SSE4_c19_and_msk2_m128i =
    _mm_set_epi8(0x00, 0xFF, 0xFF, 0xE0, 0x00, 0x1F, 0xFF, 0xFC, 0x03, 0xFF, 0xFF, 0x80, 0x00, 0x7F, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c19_mul_msk1_m128i`

```

const __m128i SSE4_c19_mul_msk1_m128i = _mm_set_epi32(0x20, 0x01, 0x08, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c19_mul_msk2_m128i`

```

const __m128i SSE4_c19_mul_msk2_m128i = _mm_set_epi32(0x04, 0x20, 0x01, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c19_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c19_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 9, segment + 8, segment + 7, segment + 7, ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c1_and_msk1_m128i`

```
// c1
const __m128i SSE4_c1_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0x08, 0x00, 0x00, 0x00, 0x04, 0x00, 0x00, 0x00, 0x02, 0x00, 0x00, 0x00...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c1_and_msk2_m128i`

```

const __m128i SSE4_c1_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0x80, 0x00, 0x00, 0x00, 0x40, 0x00, 0x00, 0x00, 0x20, 0x00, 0x00, 0x00, 0x1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c1_mul_msk1_m128i`

```

const __m128i SSE4_c1_mul_msk1_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c1_mul_msk2_m128i`

```

const __m128i SSE4_c1_mul_msk2_m128i = _mm_set_epi32(0x01, 0x02, 0x4, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c1_shfl_msk_m128i`

```
{
    __m128i SSE4_c1_shfl_msk_m128i = _mm_set_epi8(0xFF, 0xFF, 0xFF, segment, 0xFF, 0xFF, 0xFF, segment, 0xFF, 0xFF,
                                ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c20_and_msk1_m128i`

```
// c20
const __m128i SSE4_c20_and_msk1_m128i =
    _mm_set_epi8(0x00, 0xFF, 0xFF, 0xF0, 0x00, 0x0F, 0xFF, 0xFF, 0x00, 0xFF, 0xFF, 0xF0, 0x00, 0x0F, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c20_mul_msk1_m128i`

```

const __m128i SSE4_c20_mul_msk1_m128i = _mm_set_epi32(0x01, 0x10, 0x01, 0x10);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c20_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c20_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 9, segment + 8, segment + 7, 0xFF, segment...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c21_and_msk1_m128i`

```
// c21
const __m128i SSE4_c21_and_msk1_m128i =
    _mm_set_epi8(0x0F, 0xFF, 0xFF, 0x80, 0x00, 0x7F, 0xFF, 0xFC, 0x03, 0xFF, 0xFF, 0xE0, 0x00, 0x1F, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c21_and_msk2_m128i`

```

const __m128i SSE4_c21_and_msk2_m128i =
    _mm_set_epi8(0x00, 0xFF, 0xFF, 0xF8, 0x07, 0xFF, 0xFF, 0xC0, 0x00, 0x3F, 0xFF, 0xFE, 0x01, 0xFF, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c21_mul_msk1_m128i`

```

const __m128i SSE4_c21_mul_msk1_m128i = _mm_set_epi32(0x01, 0x20, 0x04, 0x80);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c21_mul_msk2_m128i`

```

const __m128i SSE4_c21_mul_msk2_m128i = _mm_set_epi32(0x08, 0x01, 0x20, 0x04);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c21_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c21_shfl_msk_m128i =
        _mm_set_epi8(segment + 10, segment + 9, segment + 8, segment + 7, 0xFF,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c22_and_msk1_m128i`

```
// c22
const __m128i SSE4_c22_and_msk1_m128i =
    _mm_set_epi8(0x00, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0xFF, 0xF0, 0x0F, 0xFF, 0xFF, 0xC0, 0x00, 0x3F, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c22_mul_msk1_m128i`

```

const __m128i SSE4_c22_mul_msk1_m128i = _mm_set_epi32(0x10, 0x04, 0x01, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c22_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c22_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 10, segment + 9, segment + 8, segment + 8,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c23_and_msk1_m128i`

```
// c23
const __m128i SSE4_c23_and_msk1_m128i =
    _mm_set_epi8(0x0F, 0xFF, 0xFF, 0xE0, 0x1F, 0xFF, 0xFF, 0xC0, 0x3F, 0xFF, 0xFF, 0x80, 0x00, 0x7F, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c23_and_msk2_m128i`

```

const __m128i SSE4_c23_and_msk2_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0xFE, 0x01, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0xFF, 0xF8, 0x07, 0xFF, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c23_mul_msk1_m128i`

```

const __m128i SSE4_c23_mul_msk1_m128i = _mm_set_epi32(0x04, 0x02, 0x01, 0x80);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c23_mul_msk2_m128i`

```

const __m128i SSE4_c23_mul_msk2_m128i = _mm_set_epi32(0x08, 0x04, 0x02, 0x01);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c23_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c23_shfl_msk_m128i = _mm_set_epi8(segment + 11, segment + 10, segment + 9, segment + 8, segment + 8,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c24_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c24_shfl_msk_m128i =
        _mm_set_epi8(0xFF, segment + 11, segment + 10, segment + 9, 0xFF, segme...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c25_and_msk1_m128i`

```
// c25
const __m128i SSE4_c25_and_msk1_m128i =
    _mm_set_epi8(0x0F, 0xFF, 0xFF, 0xF8, 0x07, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0xFF, 0xFE, 0x01, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c25_and_msk2_m128i`

```

const __m128i SSE4_c25_and_msk2_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0x80, 0x7F, 0xFF, 0xFF, 0xC0, 0x3F, 0xFF, 0xFF, 0xE0, 0x1F, 0xFF, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c25_mul_msk1_m128i`

```

const __m128i SSE4_c25_mul_msk1_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c25_mul_msk2_m128i`

```

const __m128i SSE4_c25_mul_msk2_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c25_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c25_shfl_msk_m128i = _mm_set_epi8(
        segment + 12, segment + 11, segment + 10, segment + 9, se...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c26_and_msk1_m128i`

```
// c26
const __m128i SSE4_c26_and_msk1_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0xC0, 0x3F, 0xFF, 0xFF, 0xF0, 0x0F, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c26_mul_msk1_m128i`

```

const __m128i SSE4_c26_mul_msk1_m128i = _mm_set_epi32(0x01, 0x04, 0x10, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c26_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c26_shfl_msk_m128i = _mm_set_epi8(
        segment + 12, segment + 11, segment + 10, segment + 9, se...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c27_and_msk1_m128i`

```
// c27
const __m128i SSE4_c27_and_msk1_m128i =
    _mm_set_epi8(0x0F, 0xFF, 0xFF, 0xFE, 0x07, 0xFF, 0xFF, 0xFF, 0x3F, 0xFF, 0xFF, 0xF8, 0x07, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c27_and_msk2_m128i`

```

const __m128i SSE4_c27_and_msk2_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0xE0, 0x1F, 0xFF, 0xFF, 0xFC, 0x07, 0xFF, 0xFF, 0xFF, 0x7F, 0xFF, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c27_mul_msk1_m128i`

```

const __m128i SSE4_c27_mul_msk1_m128i = _mm_set_epi32(0x04, 0x08, 0x01, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c27_mul_msk2_m128i`

```

const __m128i SSE4_c27_mul_msk2_m128i = _mm_set_epi32(0x01, 0x08, 0x20, 0x02);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c27_shfl_msk_m128i`

```
{
    __m128i SSE4_c27_shfl_msk_m128i = _mm_set_epi8(
        segment + 13, segment + 12, segment + 11, segment + 10, segment + 9, segment + 8, segmen...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c28_and_msk1_m128i`

```
// c28
const __m128i SSE4_c28_and_msk1_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0xF0, 0x0F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xF0, 0x0F, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c28_mul_msk1_m128i`

```

const __m128i SSE4_c28_mul_msk1_m128i = _mm_set_epi32(0x01, 0x10, 0x01, 0x10);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c28_shfl_msk_m128i`

```
{
    __m128i SSE4_c28_shfl_msk_m128i = _mm_set_epi8(
        segment + 13, segment + 12, segment + 11, segment + 10, segment + 10, segment + 9, segme...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c29_and_msk1_m128i`

```
// c29
const __m128i SSE4_c29_and_msk1_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0xF8, 0x7F, 0xFF, 0xFF, 0xFC, 0x3F, 0xFF, 0xFF, 0xFF, 0x1F, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c29_and_msk2_m128i`

```

const __m128i SSE4_c29_and_msk2_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0xF8, 0x7F, 0xFF, 0xFF, 0xFC, 0x3F, 0xFF, 0xFF, 0xFE, 0x1F, 0xFF, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c29_mul_msk1_m128i`

```

const __m128i SSE4_c29_mul_msk1_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c29_mul_msk2_m128i`

```

const __m128i SSE4_c29_mul_msk2_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c29_shfl_msk_m128i`

```
{
    __m128i SSE4_c29_shfl_msk_m128i = _mm_set_epi8(
        segment + 14, segment + 13, segment + 12, segment + 11, segment + 10, segment + 9, segme...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c2_and_msk_m128i`

```
// c2
const __m128i SSE4_c2_and_msk_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0xC0, 0x00, 0x00, 0x00, 0x30, 0x00, 0x00, 0x00, 0x0C, 0x00, 0x00, 0x00,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c2_mul_msk_m128i`

```

const __m128i SSE4_c2_mul_msk_m128i = _mm_set_epi32(0x01, 0x04, 0x10, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c2_shfl_msk_m128i`

```
{
    __m128i SSE4_c2_shfl_msk_m128i = _mm_set_epi8(0xFF, 0xFF, 0xFF, segment, 0xFF, 0xFF, 0xFF, segment, 0xFF, 0xFF,
                                ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c30_and_msk1_m128i`

```
// c30
const __m128i SSE4_c30_and_msk1_m128i =
    _mm_set_epi8(0xFF, 0xFF, 0xFF, 0xFC, 0x3F, 0xFF, 0xFF, 0xFF, 0x3F, 0xFF, 0xFF, 0xFF, 0x3F, 0xFF, 0x...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c30_mul_msk1_m128i`

```

const __m128i SSE4_c30_mul_msk1_m128i = _mm_set_epi32(0x01, 0x04, 0x04, 0x04);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c30_shfl_msk_m128i`

```
{
    __m128i SSE4_c30_shfl_msk_m128i = _mm_set_epi8(
        segment + 14, segment + 13, segment + 12, segment + 11, segment + 10, segment + 9, segme...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c3_and_msk1_m128i`

```
// c3
const __m128i SSE4_c3_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0x0E, 0x00, 0x00, 0x01, 0xC0, 0x00, 0x00, 0x00, 0x38, 0x00, 0x00, 0x00...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c3_and_msk2_m128i`

```

const __m128i SSE4_c3_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0xE0, 0x00, 0x00, 0x00, 0x1C, 0x00, 0x00, 0x03, 0x80, 0x00, 0x00, 0x00, 0x7...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c3_mul_msk1_m128i`

```

const __m128i SSE4_c3_mul_msk1_m128i = _mm_set_epi32(0x20, 0x01, 0x08, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c3_mul_msk2_m128i`

```

const __m128i SSE4_c3_mul_msk2_m128i = _mm_set_epi32(0x04, 0x20, 0x01, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c3_shfl_msk_m128i`

```
{
    __m128i SSE4_c3_shfl_msk_m128i = _mm_set_epi8(0xFF, 0xFF, 0xFF, segment + 1, 0xFF, 0xFF, segment + 1, segment, 0xFF,
                           ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c4_and_msk_m128i`

```
// c4
const __m128i SSE4_c4_and_msk_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0xF0, 0x00, 0x00, 0x00, 0x0F, 0x00, 0x00, 0x00, 0xF0, 0x00, 0x00, 0x00,...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c4_mul_msk_m128i`

```

const __m128i SSE4_c4_mul_msk_m128i = _mm_set_epi32(0x01, 0x10, 0x01, 0x10);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c4_shfl_msk_m128i`

```
{
    __m128i SSE4_c4_shfl_msk_m128i = _mm_set_epi8(0xFF, 0xFF, 0xFF, segment + 1, 0xFF, 0xFF, 0xFF, segment + 1, 0xFF,
                              ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c5_and_msk1_m128i`

```
// c5
const __m128i SSE4_c5_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x0F, 0x80, 0x00, 0x00, 0x00, 0x7C, 0x00, 0x00, 0x03, 0xE0, 0x00, 0x00, 0x00...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c5_and_msk2_m128i`

```

const __m128i SSE4_c5_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0xF8, 0x00, 0x00, 0x07, 0xC0, 0x00, 0x00, 0x00, 0x3E, 0x00, 0x00, 0x01, 0xF...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c5_mul_msk1_m128i`

```

const __m128i SSE4_c5_mul_msk1_m128i = _mm_set_epi32(0x01, 0x20, 0x04, 0x80);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c5_mul_msk2_m128i`

```

const __m128i SSE4_c5_mul_msk2_m128i = _mm_set_epi32(0x08, 0x01, 0x20, 0x04);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c5_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c5_shfl_msk_m128i = _mm_set_epi8(0xFF, 0xFF, segment + 2, segment + 1, 0xFF, 0xFF, 0xFF, segment + 1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c6_and_msk1_m128i`

```
// c6
const __m128i SSE4_c6_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0xFC, 0x00, 0x00, 0x03, 0xF0, 0x00, 0x00, 0x0F, 0xC0, 0x00, 0x00, 0x00...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c6_mul_msk1_m128i`

```

const __m128i SSE4_c6_mul_msk1_m128i = _mm_set_epi32(0x10, 0x04, 0x01, 0x40);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c6_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c6_shfl_msk_m128i = _mm_set_epi8(0xFF, 0xFF, 0xFF, segment + 2, 0xFF, 0xFF, segment + 2, segment + 1...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c7_and_msk1_m128i`

```
// c7
const __m128i SSE4_c7_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x0F, 0xE0, 0x00, 0x00, 0x1F, 0xC0, 0x00, 0x00, 0x3F, 0x80, 0x00, 0x00, 0x00...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c7_and_msk2_m128i`

```

const __m128i SSE4_c7_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0xFE, 0x00, 0x00, 0x01, 0xFC, 0x00, 0x00, 0x03, 0xF8, 0x00, 0x00, 0x07, 0xF...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c7_mul_msk1_m128i`

```

const __m128i SSE4_c7_mul_msk1_m128i = _mm_set_epi32(0x04, 0x02, 0x01, 0x80);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c7_mul_msk2_m128i`

```

const __m128i SSE4_c7_mul_msk2_m128i = _mm_set_epi32(0x08, 0x04, 0x02, 0x01);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c7_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c7_shfl_msk_m128i =
        _mm_set_epi8(0xFF, 0xFF, segment + 3, segment + 2, 0xFF, 0xFF, segment +...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c8_shfl_msk_m128i`

```
{
    __m128i SSE4_c8_shfl_msk_m128i = _mm_set_epi8(0xFF, 0xFF, 0xFF, segment + 3, 0xFF, 0xFF, 0xFF, segment + 2, 0xFF,
                              ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c9_and_msk1_m128i`

```
// c9
const __m128i SSE4_c9_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x0F, 0xF8, 0x00, 0x00, 0x07, 0xFC, 0x00, 0x00, 0x03, 0xFE, 0x00, 0x00, 0x01...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c9_and_msk2_m128i`

```

const __m128i SSE4_c9_and_msk2_m128i =
    _mm_set_epi8(0x00, 0x00, 0xFF, 0x80, 0x00, 0x00, 0x7F, 0xC0, 0x00, 0x00, 0x3F, 0xE0, 0x00, 0x00, 0x1F, 0xF...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c9_mul_msk1_m128i`

```

const __m128i SSE4_c9_mul_msk1_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c9_mul_msk2_m128i`

```

const __m128i SSE4_c9_mul_msk2_m128i = _mm_set_epi32(0x01, 0x02, 0x04, 0x08);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_c9_shfl_msk_m128i`

```
    // decompress first 4 values
    __m128i SSE4_c9_shfl_msk_m128i =
        _mm_set_epi8(0xFF, 0xFF, segment + 4, segment + 3, 0xFF, 0xFF, segment +...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_set_m128i`

```
const __m128i SSE4_zero_m128i __attribute__((unused)) = _mm_set_epi32(0x0, 0x0, 0x0, 0x0);
const __m128i SSE4_set_m128i __attribute__((unused)) = _mm_...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `SSE4_zero_m128i`

```

const __m128i SSE4_zero_m128i __attribute__((unused)) = _mm_set_epi32(0x0, 0x0, 0x0, 0x0);
const __m128i SSE4_set_m128i __attribute__((unused)) = _mm...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


## _

### `__m128i`

```

const __m128i SSE4_zero_m128i __attribute__((unused)) = _mm_set_epi32(0x0, 0x0, 0x0, 0x0);
const __m128i SSE4_set_m128i __attribute__((unused)) = _mm...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_alignr_epi8`

```
    __m128i c3_load_rslt2_m128i = _mm_loadu_si128(its_vector_m128i + 1);
    __m128i c3_align_rslt1_m128i = _mm_alignr_epi8(c3_load_rslt2_m128i, c3_lo...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_and_si128`

```
    __m128i c1_shfl_rslt_m128i = _mm_shuffle_epi8(c1_load_vec_m128i, SSE4_c1_shfl_msk_m128i);
    __m128i c1_and_rslt_m128i = _mm_and_si128(c1_shfl_rs...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_blend_epi16`

```

    __m128i c27_blend_rslt_m128i = _mm_blend_epi16(c27_shfl_rslt_m128i, c27_shift_rslt_m128i, 0x30);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_cmpeq_epi32`

```

    //__m128i c8_equal_rslt_m128i = _mm_cmpeq_epi32(c8_rslt_m128i, SSE4_zero_m128i);
    // int c8_tstz_rslt_int = _mm_testz_si128(c8_equal_rslt_m128...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_loadu_si128`

```

    __m128i c1_load_rslt_m128i = _mm_loadu_si128(its_vector_m128i);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_mullo_epi32`

```
    __m128i c1_and_rslt_m128i = _mm_and_si128(c1_shfl_rslt_m128i, SSE4_c1_and_msk1_m128i);
    __m128i c1_mul_rslt_m128i = _mm_mullo_epi32(c1_and_rslt...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_set_epi32`

```

const __m128i SSE4_zero_m128i __attribute__((unused)) = _mm_set_epi32(0x0, 0x0, 0x0, 0x0);
const __m128i SSE4_set_m128i __attribute__((unused)) = _mm...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_set_epi8`

```
const __m128i SSE4_c1_and_msk1_m128i =
    _mm_set_epi8(0x00, 0x00, 0x00, 0x08, 0x00, 0x00, 0x00, 0x04, 0x00, 0x00, 0x00, 0x02, 0x00, 0x00, 0x00, 0x01...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_shuffle_epi8`

```

    __m128i c1_shfl_rslt_m128i = _mm_shuffle_epi8(c1_load_vec_m128i, SSE4_c1_shfl_msk_m128i);
    __m128i c1_and_rslt_m128i = _mm_and_si128(c1_shfl_r...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_slli_epi64`

```
    __m128i c27_shfl_rslt_m128i = _mm_shuffle_epi8(c27_load_vec_m128i, SSE4_c27_shfl_msk_m128i);
    __m128i c27_shift_rslt_m128i = _mm_slli_epi64(c27...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_srli_epi32`

```
    __m128i c1_mul_rslt_m128i = _mm_mullo_epi32(c1_and_rslt_m128i, SSE4_c1_mul_msk1_m128i);
    __m128i c1_rslt_m128i = _mm_srli_epi32(c1_mul_rslt_m12...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_srli_epi64`

```
    __m128i c27_shfl_rslt_m128i = _mm_shuffle_epi8(c27_load_vec_m128i, SSE4_c27_shfl_msk_m128i);
    __m128i c27_shift_rslt_m128i = _mm_srli_epi64(c27...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_srlv_epi32`

```
#ifdef MAVX2
     __m128i c15_rslt_m128i = _mm_srlv_epi32(c15_and_rslt_m128i, SSE4_c15_srlv_off1);
#else
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_storeu_si128`

```
    __m128i c1_rslt_m128i = _mm_srli_epi32(c1_mul_rslt_m128i, 3);
    _mm_storeu_si128((__m128i*)presult, c1_rslt_m128i);

```

[↑ Back to docs](decompress_sse4_cpp_docs.md)

### `_mm_testz_si128`

```
    //__m128i c8_equal_rslt_m128i = _mm_cmpeq_epi32(c8_rslt_m128i, SSE4_zero_m128i);
    // int c8_tstz_rslt_int = _mm_testz_si128(c8_equal_rslt_m128i...
```

[↑ Back to docs](decompress_sse4_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
