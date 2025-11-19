# Keywords Index: simd_common_tools.cppm

**Source:** `src/common/simd/simd_common_tools.cppm`
**Total Keywords:** 307

---


## A

### `ADVISED`

```
// NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `AND`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `ARE`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `ARISING`

```
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTW...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `AVX`

```

export U8MaskPtr GetU8MasksForAVX2();

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `AVX2`

```

export U8MaskPtr GetU8MasksForAVX2();

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `AVX512`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `AXV512VL`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `above`

```
//
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `abs`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `abs_sub_epu8_avx2`

```
#if defined(__AVX2__)
export inline __m256i abs_sub_epu8_avx2(const __m256i a, const __m256i b) {
    const __m256i ab = _mm256_subs_epu8(a, b);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `abs_sub_epu8_avx512`

```
#if defined(__AVX512BW__)
export inline __m512i abs_sub_epu8_avx512(const __m512i a, const __m512i b) {
    const __m512i ab = _mm512_subs_epu8(a, b);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `abs_sub_epu8_sse2`

```

export inline __m128i abs_sub_epu8_sse2(const __m128i a, const __m128i b) {
    const __m128i ab = _mm_subs_epu8(a, b);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `add`

```
    __m128 shuf = _mm_shuffle_ps(v, v, _MM_SHUFFLE(2, 3, 0, 1)); // [ C D | A B ]
    __m128 sums = _mm_add_ps(v, shuf);                           // ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `all`

```
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, which is optimal for AVX
    // (no wasted instructions, and all of th...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `avoid`

```
    __m128 sums = _mm_add_ps(v, shuf);                           // sums = [ D+C C+D | B+A A+B ]
    shuf = _mm_movehl_ps(shuf, sums);                ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `avx2`

```
// only needs AVX2
export int hsum_8x32_avx2(__m256i v) {
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `avx512`

```
#ifdef __AVX__
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/601096...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `BUSINESS`

```
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `BUT`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `binary`

```
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `bit`

```
#ifdef __AVX__
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/601096...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `blob`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `broadcast`

```
export inline float hsum_ps_sse3(__m128 v) {
    __m128 shuf = _mm_movehdup_ps(v); // broadcast elements 3,1 to 2,0
    __m128 sums = _mm_add_ps(v, sh...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `byte`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## C

### `CAUSED`

```
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `CONSEQUENTIAL`

```
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `CONTRACT`

```
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// N...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `CONTRIBUTORS`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `COPYRIGHT`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `calculate`

```
#ifdef __AVX__
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/601096...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `code`

```
//
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `compiler`

```
    __m128 sums = _mm_add_ps(v, shuf);                           // sums = [ D+C C+D | B+A A+B ]
    shuf = _mm_movehl_ps(shuf, sums);                ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `conditions`

```
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `const`

```

using U8MaskPtr = const u32 (*)[8];

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `copyright`

```
//
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `cpp`

```

// https://github.com/WojciechMula/sse-popcount/blob/master/popcnt-avx2-harley-seal.cpp
#if defined(__AVX2__)
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## D

### `DAMAGE`

```
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `DAMAGES`

```
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `DATA`

```
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `DIRECT`

```
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPE...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `DISCLAIMED`

```
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `defined`

```

#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `destructive`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `disclaimer`

```
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `distribution`

```
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `documentation`

```
//    notice, this list of conditions and the following disclaimer in the
//    documentation and/or other materials provided with the distribution.
/...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## E

### `EVEN`

```
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `EVENT`

```
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `EXEMPLARY`

```
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `EXPRESS`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `elements`

```
export inline float hsum_ps_sse3(__m128 v) {
    __m128 shuf = _mm_movehdup_ps(v); // broadcast elements 3,1 to 2,0
    __m128 sums = _mm_add_ps(v, sh...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `enabled`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `export`

```

export module infinity_core:simd_common_tools;

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## F

### `FITNESS`

```
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICU...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `FOR`

```
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICU...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `fastest`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `float`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export inline float hs...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `following`

```
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `form`

```
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `forms`

```
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## G

### `GCC`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `GOODS`

```
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `GetU8MasksForAVX2`

```

export U8MaskPtr GetU8MasksForAVX2();

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `github`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## H

### `HOLDER`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `HOLDERS`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `HOWEVER`

```
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `half`

```
    __m128 sums = _mm_add_ps(v, shuf);
    shuf = _mm_movehl_ps(shuf, sums); // high half -> low half
    sums = _mm_add_ss(sums, shuf);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `harley`

```

// https://github.com/WojciechMula/sse-popcount/blob/master/popcnt-avx2-harley-seal.cpp
#if defined(__AVX2__)
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hi32`

```
    __m128i sum64 = _mm_add_epi32(hi64, x);
    __m128i hi32 = _mm_shufflelo_epi16(sum64, _MM_SHUFFLE(1, 0, 3, 2)); // Swap the low two elements
    _...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hi64`

```
export int hsum_epi32_sse2(__m128i x) {
    __m128i hi64 = _mm_shuffle_epi32(x, _MM_SHUFFLE(1, 0, 3, 2));
    __m128i sum64 = _mm_add_epi32(hi64, x);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `high`

```
    __m128 sums = _mm_add_ps(v, shuf);
    shuf = _mm_movehl_ps(shuf, sums); // high half -> low half
    sums = _mm_add_ss(sums, shuf);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `horizontal`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hsum256_ps_avx`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export inline float hs...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hsum_8x32_avx2`

```
// only needs AVX2
export int hsum_8x32_avx2(__m256i v) {
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hsum_epi32_avx`

```
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/60109639#60109639
exp...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hsum_epi32_avx512`

```
#ifdef __AVX512F__
export int hsum_epi32_avx512(__m512i v) {
    __m256i lo = _mm512_castsi512_si256(v);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hsum_epi32_sse2`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export int hsum_epi32_...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hsum_ps_sse1`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export inline float hs...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `hsum_ps_sse3`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export inline float hs...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## I

### `IMPLIED`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `INCIDENTAL`

```
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPE...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `INCLUDING`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `INDIRECT`

```
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPE...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `INTERRUPTION`

```
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `ifdef`

```

#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `infinity`

```

export module infinity_core:simd_common_tools;

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:simd_common_tools;

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `inline`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export inline float hs...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `instruction`

```
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, which is optimal for AVX
    // (no wasted instructions, and all of th...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `instructions`

```
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, which is optimal for AVX
    // (no wasted instructions, and all of th...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `int`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `integers`

```
#ifdef __AVX__
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/601096...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## L

### `LIABILITY`

```
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// N...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `LIABLE`

```
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPE...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `LIMITED`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `LOSS`

```
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `let`

```
    __m128 sums = _mm_add_ps(v, shuf);                           // sums = [ D+C C+D | B+A A+B ]
    shuf = _mm_movehl_ps(shuf, sums);                ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `lets`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `list`

```
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `longer`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `low`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## M

### `MERCHANTABILITY`

```
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICU...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `master`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `materials`

```
//    notice, this list of conditions and the following disclaimer in the
//    documentation and/or other materials provided with the distribution.
/...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `met`

```
#ifdef __AVX__
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/601096...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `method`

```
#ifdef __AVX__
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/601096...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `minimum`

```
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, which is optimal for AVX
    // (no wasted instructions, and all of th...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `modification`

```
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `mov`

```
    __m128 sums = _mm_add_ps(v, shuf);                           // sums = [ D+C C+D | B+A A+B ]
    shuf = _mm_movehl_ps(shuf, sums);                ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `movd`

```
    __m128i sum32 = _mm_add_epi32(sum64, hi32);
    return _mm_cvtsi128_si32(sum32); // SSE2 movd
}
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `movdqa`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `must`

```
//
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## N

### `NEGLIGENCE`

```
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTW...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `NOT`

```
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `needing`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `needs`

```
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/60109639#60109639
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `non`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `notice`

```
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## O

### `OTHERWISE`

```
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTW...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `OUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `only`

```
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/60109639#60109639
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `operand`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `optimal`

```
    vlow = _mm_add_ps(vlow, vhigh);             // add the low 128
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, whi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `other`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## P

### `PARTICULAR`

```
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `POSSIBILITY`

```
// NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `PROCUREMENT`

```
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `PROFITS`

```
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `PROVIDED`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `PURPOSE`

```
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `packed`

```
#ifdef __AVX__
// https://stackoverflow.com/questions/60108658/fastest-method-to-calculate-sum-of-all-packed-32-bit-integers-using-avx512-or-av/601096...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `permitted`

```
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `popcnt`

```

// https://github.com/WojciechMula/sse-popcount/blob/master/popcnt-avx2-harley-seal.cpp
#if defined(__AVX2__)
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `popcount`

```

// https://github.com/WojciechMula/sse-popcount/blob/master/popcnt-avx2-harley-seal.cpp
#if defined(__AVX2__)
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `popcount_avx2`

```
#if defined(__AVX2__)
export inline int popcount_avx2(const __m256i v) {
    const __m256i m1 = _mm256_set1_epi8(0x55);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `popcount_sse2`

```
#if defined(__SSE2__)
export inline int popcount_sse2(const __m128i x) {
    const __m128i m1 = _mm_set1_epi8(0x55);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `provided`

```
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## Q

### `questions`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## R

### `Redistribution`

```
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Redistributions`

```
//
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `reduction`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `reproduce`

```
//
// 2. Redistributions in binary form must reproduce the above copyright
//    notice, this list of conditions and the following disclaimer in the
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `result`

```

    int result = _mm_extract_epi64(sad_low, 0) + _mm_extract_epi64(sad_low, 1);
    return result;
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `retain`

```
//
// 1. Redistributions of source code must retain the above copyright
//    notice, this list of conditions and the following disclaimer.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `return`

```
    sums = _mm_add_ss(sums, shuf);
    return _mm_cvtss_f32(sums);
}
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `reusing`

```
    __m128 sums = _mm_add_ps(v, shuf);                           // sums = [ D+C C+D | B+A A+B ]
    shuf = _mm_movehl_ps(shuf, sums);                ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## S

### `SERVICES`

```
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `SHALL`

```
// TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
// PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
// HOLDER OR ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `SOFTWARE`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `SPECIAL`

```
// HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `SSE2`

```

#ifdef __SSE2__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `STRICT`

```
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// N...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `SUBSTITUTE`

```
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `SUCH`

```
// NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Swap`

```
    __m128i sum64 = _mm_add_epi32(hi64, x);
    __m128i hi32 = _mm_shufflelo_epi16(sum64, _MM_SHUFFLE(1, 0, 3, 2)); // Swap the low two elements
    _...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sad`

```
    const __m256i t3 = _mm256_add_epi8(t2, _mm256_srli_epi16(t2, 4)) & m4;
    __m256i sad = _mm256_sad_epu8(t3, _mm256_setzero_si256());

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sad_high`

```
    __m128i sad_low = _mm256_extracti128_si256(sad, 0);
    __m128i sad_high = _mm256_extracti128_si256(sad, 1);

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sad_low`

```

    __m128i sad_low = _mm256_extracti128_si256(sad, 0);
    __m128i sad_high = _mm256_extracti128_si256(sad, 1);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `save`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `seal`

```

// https://github.com/WojciechMula/sse-popcount/blob/master/popcnt-avx2-harley-seal.cpp
#if defined(__AVX2__)
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `shuf`

```
export inline float hsum_ps_sse1(__m128 v) {                     // v = [ D C | B A ]
    __m128 shuf = _mm_shuffle_ps(v, v, _MM_SHUFFLE(2, 3, 0, 1));...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `silly`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `simd`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `simd_common_tools`

```

export module infinity_core:simd_common_tools;

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `source`

```
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sse`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sse3`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export inline float hs...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `stackoverflow`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sub`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sum`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sum128`

```
export int hsum_8x32_avx2(__m256i v) {
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extract...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sum32`

```
    __m128i hi32 = _mm_shufflelo_epi16(sum64, _MM_SHUFFLE(1, 0, 3, 2)); // Swap the low two elements
    __m128i sum32 = _mm_add_epi32(sum64, hi32);
 ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sum64`

```
    __m128i hi64 = _mm_shuffle_epi32(x, _MM_SHUFFLE(1, 0, 3, 2));
    __m128i sum64 = _mm_add_epi32(hi64, x);
    __m128i hi32 = _mm_shufflelo_epi16(s...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `sums`

```
    __m128 shuf = _mm_shuffle_ps(v, v, _MM_SHUFFLE(2, 3, 0, 1)); // [ C D | A B ]
    __m128 sums = _mm_add_ps(v, shuf);                           // ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## T

### `THE`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `THEORY`

```
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `THIS`

```
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
// IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `TORT`

```
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// N...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `that`

```
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are
// met...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `them`

```
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, which is optimal for AVX
    // (no wasted instructions, and all of th...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `toys`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `two`

```
    __m128i sum64 = _mm_add_epi32(hi64, x);
    __m128i hi32 = _mm_shufflelo_epi16(sum64, _MM_SHUFFLE(1, 0, 3, 2)); // Swap the low two elements
    _...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## U

### `U8MaskPtr`

```

using U8MaskPtr = const u32 (*)[8];

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `USE`

```
// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
// TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `u32`

```

using U8MaskPtr = const u32 (*)[8];

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `uint`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `uses`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `using`

```

using U8MaskPtr = const u32 (*)[8];

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `vector`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `version`

```
    vlow = _mm_add_ps(vlow, vhigh);             // add the low 128
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, whi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `vhigh`

```
    __m128 vlow = _mm256_castps256_ps128(v);
    __m128 vhigh = _mm256_extractf128_ps(v, 1); // high 128
    vlow = _mm_add_ps(vlow, vhigh);          ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `vlow`

```
export inline float hsum256_ps_avx(__m256 v) {
    __m128 vlow = _mm256_castps256_ps128(v);
    __m128 vhigh = _mm256_extractf128_ps(v, 1); // high 12...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `WAY`

```
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
// SOFTW...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `WHETHER`

```
// PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
// LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
// N...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `Wojciech`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `WojciechMula`

```
#if defined(__SSE2__)
// https://github.com/WojciechMula/toys/blob/master/sse/simd-abs-sub-uint.c

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `wasted`

```
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, which is optimal for AVX
    // (no wasted instructions, and all of th...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `way`

```
#ifdef __SSE__
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `which`

```
    vlow = _mm_add_ps(vlow, vhigh);             // add the low 128
    return hsum_ps_sse3(vlow);                  // and inline the sse3 version, whi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `without`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


## _

### `__m128i`

```
// https://stackoverflow.com/questions/6996764/fastest-way-to-do-horizontal-sse-vector-sum-or-other-reduction/35270026#35270026
export int hsum_epi32_...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `__m256i`

```
// only needs AVX2
export int hsum_8x32_avx2(__m256i v) {
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `__m512i`

```
#ifdef __AVX512F__
export int hsum_epi32_avx512(__m512i v) {
    __m256i lo = _mm512_castsi512_si256(v);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_add_epi32`

```
    __m256i hi = _mm512_extracti64x4_epi64(v, 1);
    __m256i sum = _mm256_add_epi32(lo, hi);
    return hsum_8x32_avx2(sum);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_add_epi8`

```
    const __m256i t1 = _mm256_sub_epi8(v, (_mm256_srli_epi16(v, 1) & m1));
    const __m256i t2 = _mm256_add_epi8(t1 & m2, (_mm256_srli_epi16(t1, 2) &...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_castps256_ps128`

```
export inline float hsum256_ps_avx(__m256 v) {
    __m128 vlow = _mm256_castps256_ps128(v);
    __m128 vhigh = _mm256_extractf128_ps(v, 1); // high 12...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_castsi256_si128`

```
export int hsum_8x32_avx2(__m256i v) {
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extract...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_extractf128_ps`

```
    __m128 vlow = _mm256_castps256_ps128(v);
    __m128 vhigh = _mm256_extractf128_ps(v, 1); // high 128
    vlow = _mm_add_ps(vlow, vhigh);          ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_extracti128_si256`

```
    __m128i sum128 = _mm_add_epi32(_mm256_castsi256_si128(v),
                                   _mm256_extracti128_si256(v, 1)); // silly GCC uses a ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_or_si256`

```
    const __m256i ba = _mm256_subs_epu8(b, a);
    return _mm256_or_si256(ab, ba);
}
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_sad_epu8`

```
    const __m256i t3 = _mm256_add_epi8(t2, _mm256_srli_epi16(t2, 4)) & m4;
    __m256i sad = _mm256_sad_epu8(t3, _mm256_setzero_si256());

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_set1_epi8`

```
export inline int popcount_avx2(const __m256i v) {
    const __m256i m1 = _mm256_set1_epi8(0x55);
    const __m256i m2 = _mm256_set1_epi8(0x33);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_setzero_si256`

```
    const __m256i t3 = _mm256_add_epi8(t2, _mm256_srli_epi16(t2, 4)) & m4;
    __m256i sad = _mm256_sad_epu8(t3, _mm256_setzero_si256());

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_srli_epi16`

```

    const __m256i t1 = _mm256_sub_epi8(v, (_mm256_srli_epi16(v, 1) & m1));
    const __m256i t2 = _mm256_add_epi8(t1 & m2, (_mm256_srli_epi16(t1, 2) ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_sub_epi8`

```

    const __m256i t1 = _mm256_sub_epi8(v, (_mm256_srli_epi16(v, 1) & m1));
    const __m256i t2 = _mm256_add_epi8(t1 & m2, (_mm256_srli_epi16(t1, 2) ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm256_subs_epu8`

```
export inline __m256i abs_sub_epu8_avx2(const __m256i a, const __m256i b) {
    const __m256i ab = _mm256_subs_epu8(a, b);
    const __m256i ba = _mm2...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm512_castsi512_si256`

```
export int hsum_epi32_avx512(__m512i v) {
    __m256i lo = _mm512_castsi512_si256(v);
    __m256i hi = _mm512_extracti64x4_epi64(v, 1);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm512_extracti64x4_epi64`

```
    __m256i lo = _mm512_castsi512_si256(v);
    __m256i hi = _mm512_extracti64x4_epi64(v, 1);
    __m256i sum = _mm256_add_epi32(lo, hi);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm512_or_si512`

```
    const __m512i ba = _mm512_subs_epu8(b, a);
    return _mm512_or_si512(ab, ba);
}
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm512_subs_epu8`

```
export inline __m512i abs_sub_epu8_avx512(const __m512i a, const __m512i b) {
    const __m512i ab = _mm512_subs_epu8(a, b);
    const __m512i ba = _m...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_add_epi32`

```
    __m128i hi64 = _mm_shuffle_epi32(x, _MM_SHUFFLE(1, 0, 3, 2));
    __m128i sum64 = _mm_add_epi32(hi64, x);
    __m128i hi32 = _mm_shufflelo_epi16(s...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_add_epi64`

```

    sad_low = _mm_add_epi64(sad_low, sad_high);

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_add_epi8`

```
    const __m128i t2 = _mm_sub_epi8(t1, _mm_srli_epi16(t1, 1) & m1);
    const __m128i t3 = _mm_add_epi8(t2 & m2, _mm_srli_epi16(t2, 2) & m2);
    con...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_add_ps`

```
    __m128 shuf = _mm_shuffle_ps(v, v, _MM_SHUFFLE(2, 3, 0, 1)); // [ C D | A B ]
    __m128 sums = _mm_add_ps(v, shuf);                           // ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_add_ss`

```
    shuf = _mm_movehl_ps(shuf, sums);                            //  [   C   D | D+C C+D ]  // let the compiler avoid a mov by reusing shuf
    sums =...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_cvtsi128_si32`

```
    __m128i sum32 = _mm_add_epi32(sum64, hi32);
    return _mm_cvtsi128_si32(sum32); // SSE2 movd
}
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_cvtss_f32`

```
    sums = _mm_add_ss(sums, shuf);
    return _mm_cvtss_f32(sums);
}
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_extract_epi64`

```

    int result = _mm_extract_epi64(sad_low, 0) + _mm_extract_epi64(sad_low, 1);
    return result;
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_movehdup_ps`

```
export inline float hsum_ps_sse3(__m128 v) {
    __m128 shuf = _mm_movehdup_ps(v); // broadcast elements 3,1 to 2,0
    __m128 sums = _mm_add_ps(v, sh...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_movehl_ps`

```
    __m128 sums = _mm_add_ps(v, shuf);                           // sums = [ D+C C+D | B+A A+B ]
    shuf = _mm_movehl_ps(shuf, sums);                ...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_or_si128`

```
    const __m128i ba = _mm_subs_epu8(b, a);
    return _mm_or_si128(ab, ba);
}
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_sad_epu8`

```

    __m128i sad = _mm_sad_epu8(t4, _mm_setzero_si128());

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_set1_epi8`

```
export inline int popcount_sse2(const __m128i x) {
    const __m128i m1 = _mm_set1_epi8(0x55);
    const __m128i m2 = _mm_set1_epi8(0x33);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_setzero_si128`

```

    __m128i sad = _mm_sad_epu8(t4, _mm_setzero_si128());

```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_shuffle_epi32`

```
export int hsum_epi32_sse2(__m128i x) {
    __m128i hi64 = _mm_shuffle_epi32(x, _MM_SHUFFLE(1, 0, 3, 2));
    __m128i sum64 = _mm_add_epi32(hi64, x);
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_shuffle_ps`

```
export inline float hsum_ps_sse1(__m128 v) {                     // v = [ D C | B A ]
    __m128 shuf = _mm_shuffle_ps(v, v, _MM_SHUFFLE(2, 3, 0, 1));...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_shufflelo_epi16`

```
    __m128i sum64 = _mm_add_epi32(hi64, x);
    __m128i hi32 = _mm_shufflelo_epi16(sum64, _MM_SHUFFLE(1, 0, 3, 2)); // Swap the low two elements
    _...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_srli_epi16`

```
    const __m128i t1 = x;
    const __m128i t2 = _mm_sub_epi8(t1, _mm_srli_epi16(t1, 1) & m1);
    const __m128i t3 = _mm_add_epi8(t2 & m2, _mm_srli_e...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_sub_epi8`

```
    const __m128i t1 = x;
    const __m128i t2 = _mm_sub_epi8(t1, _mm_srli_epi16(t1, 1) & m1);
    const __m128i t3 = _mm_add_epi8(t2 & m2, _mm_srli_e...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_subs_epu8`

```
export inline __m128i abs_sub_epu8_sse2(const __m128i a, const __m128i b) {
    const __m128i ab = _mm_subs_epu8(a, b);
    const __m128i ba = _mm_sub...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)

### `_mm_unpackhi_epi64`

```
export int hsum_epi32_avx(__m128i x) {
    __m128i hi64 = _mm_unpackhi_epi64(x, x); // 3-operand non-destructive AVX lets us save a byte without needi...
```

[↑ Back to docs](simd_common_tools_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
