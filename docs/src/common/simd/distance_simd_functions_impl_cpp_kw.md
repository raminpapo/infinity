# Keywords Index: distance_simd_functions_impl.cpp

**Source:** `src/common/simd/distance_simd_functions_impl.cpp`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `CosineDistance_avx2`

```

f32 CosineDistance_avx2(const f32 *vector1, const f32 *vector2, size_t dimension) {
    if (dimension < 16) [[unlikely]] {
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `CosineDistance_common`

```

f32 CosineDistance_common(const f32 *x, const f32 *y, size_t d) {
    float dot = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `clang`

```
/*
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, of...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `const`

```
IMPRECISE_FUNCTION_BEGIN
float fvec_L2sqr(const float *x, const float *y, const size_t d) {
    float res = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## D

### `define`

```
/*
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, of...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `defined`

```
/*
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, of...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `diff_1`

```
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_ps(vector1), _mm256_lo...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `diff_2`

```
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_ps(vector1), _mm256_loadu_ps(vector2));
    __m256 diff_2 = _mm256_sub_ps(_mm256_loadu_ps(vector1 + 8),...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `diff_3`

```
    __m256 diff_2 = _mm256_sub_ps(_mm256_loadu_ps(vector1 + 8), _mm256_loadu_ps(vector2 + 8));
    __m256 diff_3 = _mm256_sub_ps(_mm256_loadu_ps(vecto...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `diff_4`

```
    __m256 diff_3 = _mm256_sub_ps(_mm256_loadu_ps(vector1 + 16), _mm256_loadu_ps(vector2 + 16));
    __m256 diff_4 = _mm256_sub_ps(_mm256_loadu_ps(vec...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `dimension`

```

inline f32 L2Distance_avx2_16_multi(const f32 *vector1, const f32 *vector2, const size_t dimension) {
    if (dimension < 16) [[unlikely]] {
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `distance`

```

module infinity_core:distance_simd_functions.impl;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `distance_simd_functions`

```

module infinity_core:distance_simd_functions.impl;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `dot`

```
f32 CosineDistance_common(const f32 *x, const f32 *y, size_t d) {
    float dot = 0.0f;
    float sqr_x = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `dot_sum_1`

```
    __m256 v2_2 = _mm256_loadu_ps(vector2 + 8);
    __m256 dot_sum_1 = _mm256_mul_ps(v1_1, v2_1);
    __m256 dot_sum_2 = _mm256_mul_ps(v1_2, v2_2);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `dot_sum_2`

```
    __m256 dot_sum_1 = _mm256_mul_ps(v1_1, v2_1);
    __m256 dot_sum_2 = _mm256_mul_ps(v1_2, v2_2);
    __m256 norm_v1_1 = _mm256_mul_ps(v1_1, v1_1);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `else`

```
#define IMPRECISE_LOOP _Pragma("clang loop vectorize(enable) interleave(enable)")
#else
#define IMPRECISE_FUNCTION_BEGIN
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `enable`

```
#define IMPRECISE_FUNCTION_END _Pragma("float_control(pop)")
#define IMPRECISE_LOOP _Pragma("clang loop vectorize(enable) interleave(enable)")
#else
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `endif`

```
#define IMPRECISE_LOOP
#endif
IMPRECISE_FUNCTION_BEGIN
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## F

### `f32`

```

f32 L2Distance_common(const f32 *x, const f32 *y, size_t d) {
    float res = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `float`

```
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `float_control`

```
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## H

### `HammingDistance_avx2`

```

f32 HammingDistance_avx2(const u8 *x, const u8 *y, size_t d) {
    f32 result = 0;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `HammingDistance_common`

```

f32 HammingDistance_common(const u8 *x, const u8 *y, size_t d) {
    f32 result = 0;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `HammingDistance_sse2`

```

f32 HammingDistance_sse2(const u8 *x, const u8 *y, size_t d) {
    f32 result = 0;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `hsum256_ps_avx`

```
    __m256 sum = _mm256_add_ps(sum_half_1, sum_half_2);
    return hsum256_ps_avx(sum);
}
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## I

### `IMPRECISE_FUNCTION_BEGIN`

```
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `IMPRECISE_FUNCTION_END`

```
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, push)")
#define IMPRECISE_FUNCTION_END _Pragma("float_control(pop)")
#define IMP...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `IMPRECISE_LOOP`

```
#define IMPRECISE_FUNCTION_END _Pragma("float_control(pop)")
#define IMPRECISE_LOOP _Pragma("clang loop vectorize(enable) interleave(enable)")
#else
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `IPDistance_avx2`

```

f32 IPDistance_avx2(const f32 *vector1, const f32 *vector2, size_t dimension) {
    if (dimension < 16) [[unlikely]] {
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `IPDistance_common`

```

f32 IPDistance_common(const f32 *x, const f32 *y, size_t d) {
    float res = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `import`

```

import :distance_simd_functions;
import :simd_common_tools;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:distance_simd_functions.impl;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:distance_simd_functions.impl;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `inline`

```
#if defined(__AVX2__)
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `interleave`

```
#define IMPRECISE_FUNCTION_END _Pragma("float_control(pop)")
#define IMPRECISE_LOOP _Pragma("clang loop vectorize(enable) interleave(enable)")
#else
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## L

### `L2Distance_avx2`

```
#if defined(__AVX2__)
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `L2Distance_avx2_128`

```
#if defined(__AVX2__)
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `L2Distance_avx2_16_multi`

```

inline f32 L2Distance_avx2_16_multi(const f32 *vector1, const f32 *vector2, const size_t dimension) {
    if (dimension < 16) [[unlikely]] {
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `L2Distance_common`

```

f32 L2Distance_common(const f32 *x, const f32 *y, size_t d) {
    float res = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `loop`

```
#define IMPRECISE_FUNCTION_END _Pragma("float_control(pop)")
#define IMPRECISE_LOOP _Pragma("clang loop vectorize(enable) interleave(enable)")
#else
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `norm_v1`

```
    __m256 dot_sum_2 = _mm256_mul_ps(v1_2, v2_2);
    __m256 norm_v1_1 = _mm256_mul_ps(v1_1, v1_1);
    __m256 norm_v1_2 = _mm256_mul_ps(v1_2, v1_2);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `norm_v1_1`

```
    __m256 dot_sum_2 = _mm256_mul_ps(v1_2, v2_2);
    __m256 norm_v1_1 = _mm256_mul_ps(v1_1, v1_1);
    __m256 norm_v1_2 = _mm256_mul_ps(v1_2, v1_2);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `norm_v1_2`

```
    __m256 norm_v1_1 = _mm256_mul_ps(v1_1, v1_1);
    __m256 norm_v1_2 = _mm256_mul_ps(v1_2, v1_2);
    __m256 norm_v2_1 = _mm256_mul_ps(v2_1, v2_1);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `norm_v2`

```
    __m256 norm_v1_2 = _mm256_mul_ps(v1_2, v1_2);
    __m256 norm_v2_1 = _mm256_mul_ps(v2_1, v2_1);
    __m256 norm_v2_2 = _mm256_mul_ps(v2_2, v2_2);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `norm_v2_1`

```
    __m256 norm_v1_2 = _mm256_mul_ps(v1_2, v1_2);
    __m256 norm_v2_1 = _mm256_mul_ps(v2_1, v2_1);
    __m256 norm_v2_2 = _mm256_mul_ps(v2_2, v2_2);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `norm_v2_2`

```
    __m256 norm_v2_1 = _mm256_mul_ps(v2_1, v2_1);
    __m256 norm_v2_2 = _mm256_mul_ps(v2_2, v2_2);
    size_t i = 16;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `off`

```
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `pop`

```
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, push)")
#define IMPRECISE_FUNCTION_END _Pragma("float_control(pop)")
#define IMP...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `popcount_avx2`

```
            _mm256_xor_si256(_mm256_loadu_si256(reinterpret_cast<const __m256i *>(x)), _mm256_loadu_si256(reinterpret_cast<const __m256i *>(y)));
    ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `popcount_sse2`

```
            _mm_xor_si128(_mm_loadu_si128(reinterpret_cast<const __m128i *>(x)), _mm_loadu_si128(reinterpret_cast<const __m128i *>(y)));
        resul...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `pos`

```
    f32 result = 0;
    size_t pos = 0;
    // 8 * 32 = 256
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `precise`

```
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `push`

```
#if defined(__x86_64__) && (defined(__clang_major__) && (__clang_major__ > 10))
#define IMPRECISE_FUNCTION_BEGIN _Pragma("float_control(precise, off, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## R

### `reinterpret_cast`

```
        __m256i xor_result =
            _mm256_xor_si256(_mm256_loadu_si256(reinterpret_cast<const __m256i *>(x)), _mm256_loadu_si256(reinterpret_cas...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `result`

```
f32 HammingDistance_common(const u8 *x, const u8 *y, size_t d) {
    f32 result = 0;
    for (size_t i = 0; i < d; ++i) {
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `return`

```
    }
    return res;
}
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `simd_common_intrin_include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `simd_common_tools`

```
import :distance_simd_functions;
import :simd_common_tools;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `size_t`

```
IMPRECISE_FUNCTION_BEGIN
float fvec_L2sqr(const float *x, const float *y, const size_t d) {
    float res = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sqr_x`

```
    float dot = 0.0f;
    float sqr_x = 0.0f;
    float sqr_y = 0.0f;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sqr_y`

```
    float sqr_x = 0.0f;
    float sqr_y = 0.0f;
    for (size_t i = 0; i < d; ++i) {
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sqrt`

```
    }
    return dot ? dot / sqrt(sqr_x * sqr_y) : 0.0f;
}
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sum`

```
    __m256 diff_4 = _mm256_sub_ps(_mm256_loadu_ps(vector1 + 24), _mm256_loadu_ps(vector2 + 24));
    __m256 sum_1 = _mm256_mul_ps(diff_1, diff_1);
   ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sum_1`

```
    __m256 diff_4 = _mm256_sub_ps(_mm256_loadu_ps(vector1 + 24), _mm256_loadu_ps(vector2 + 24));
    __m256 sum_1 = _mm256_mul_ps(diff_1, diff_1);
   ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sum_2`

```
    __m256 sum_1 = _mm256_mul_ps(diff_1, diff_1);
    __m256 sum_2 = _mm256_mul_ps(diff_2, diff_2);
    __m256 sum_3 = _mm256_mul_ps(diff_3, diff_3);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sum_3`

```
    __m256 sum_2 = _mm256_mul_ps(diff_2, diff_2);
    __m256 sum_3 = _mm256_mul_ps(diff_3, diff_3);
    __m256 sum_4 = _mm256_mul_ps(diff_4, diff_4);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sum_4`

```
    __m256 sum_3 = _mm256_mul_ps(diff_3, diff_3);
    __m256 sum_4 = _mm256_mul_ps(diff_4, diff_4);
    vector1 += 32;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sum_half_1`

```
    sum_4 = _mm256_fmadd_ps(diff_4, diff_4, sum_4);
    __m256 sum_half_1 = _mm256_add_ps(sum_1, sum_2);
    __m256 sum_half_2 = _mm256_add_ps(sum_3, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `sum_half_2`

```
    __m256 sum_half_1 = _mm256_add_ps(sum_1, sum_2);
    __m256 sum_half_2 = _mm256_add_ps(sum_3, sum_4);
    __m256 sum = _mm256_add_ps(sum_half_1, s...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `tmp`

```
    for (size_t i = 0; i < d; ++i) {
        const float tmp = x[i] - y[i];
        res += tmp * tmp;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `u8`

```

f32 HammingDistance_common(const u8 *x, const u8 *y, size_t d) {
    f32 result = 0;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `unlikely`

```
inline f32 L2Distance_avx2_16_multi(const f32 *vector1, const f32 *vector2, const size_t dimension) {
    if (dimension < 16) [[unlikely]] {
        r...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `v1_1`

```
    }
    __m256 v1_1 = _mm256_loadu_ps(vector1);
    __m256 v1_2 = _mm256_loadu_ps(vector1 + 8);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `v1_2`

```
    __m256 v1_1 = _mm256_loadu_ps(vector1);
    __m256 v1_2 = _mm256_loadu_ps(vector1 + 8);
    __m256 v2_1 = _mm256_loadu_ps(vector2);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `v2_1`

```
    __m256 v1_2 = _mm256_loadu_ps(vector1 + 8);
    __m256 v2_1 = _mm256_loadu_ps(vector2);
    __m256 v2_2 = _mm256_loadu_ps(vector2 + 8);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `v2_2`

```
    __m256 v2_1 = _mm256_loadu_ps(vector2);
    __m256 v2_2 = _mm256_loadu_ps(vector2 + 8);
    __m256 dot_sum_1 = _mm256_mul_ps(v1_1, v2_1);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `vector1`

```
#if defined(__AVX2__)
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `vector2`

```
#if defined(__AVX2__)
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `vectorize`

```
#define IMPRECISE_FUNCTION_END _Pragma("float_control(pop)")
#define IMPRECISE_LOOP _Pragma("clang loop vectorize(enable) interleave(enable)")
#else
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `while`

```
    size_t pos = 16;
    while (pos + 16 <= dimension) {
        vector1 += 16;
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## X

### `xor_result`

```
    for (size_t i = 0; i < d; ++i) {
        u8 xor_result = x[i] ^ y[i];
        result += __builtin_popcount(xor_result);
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


## _

### `__m128i`

```
    for (; pos + 16 < d; pos += 16) {
        __m128i xor_result =
            _mm_xor_si128(_mm_loadu_si128(reinterpret_cast<const __m128i *>(x)), _m...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `__m256i`

```
    for (; pos + 32 < d; pos += 32) {
        __m256i xor_result =
            _mm256_xor_si256(_mm256_loadu_si256(reinterpret_cast<const __m256i *>(x...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm256_add_ps`

```
    sum_4 = _mm256_fmadd_ps(diff_4, diff_4, sum_4);
    __m256 sum_half_1 = _mm256_add_ps(sum_1, sum_2);
    __m256 sum_half_2 = _mm256_add_ps(sum_3, ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm256_fmadd_ps`

```
    diff_4 = _mm256_sub_ps(_mm256_loadu_ps(vector1 + 24), _mm256_loadu_ps(vector2 + 24));
    sum_1 = _mm256_fmadd_ps(diff_1, diff_1, sum_1);
    sum_...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm256_loadu_ps`

```
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_ps(vector1), _mm256_lo...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm256_loadu_si256`

```
        __m256i xor_result =
            _mm256_xor_si256(_mm256_loadu_si256(reinterpret_cast<const __m256i *>(x)), _mm256_loadu_si256(reinterpret_cas...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm256_mul_ps`

```
    __m256 diff_4 = _mm256_sub_ps(_mm256_loadu_ps(vector1 + 24), _mm256_loadu_ps(vector2 + 24));
    __m256 sum_1 = _mm256_mul_ps(diff_1, diff_1);
   ...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm256_sub_ps`

```
inline f32 L2Distance_avx2_128(const f32 *vector1, const f32 *vector2, size_t) {
    __m256 diff_1 = _mm256_sub_ps(_mm256_loadu_ps(vector1), _mm256_lo...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm256_xor_si256`

```
        __m256i xor_result =
            _mm256_xor_si256(_mm256_loadu_si256(reinterpret_cast<const __m256i *>(x)), _mm256_loadu_si256(reinterpret_cas...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm_loadu_si128`

```
        __m128i xor_result =
            _mm_xor_si128(_mm_loadu_si128(reinterpret_cast<const __m128i *>(x)), _mm_loadu_si128(reinterpret_cast<const _...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)

### `_mm_xor_si128`

```
        __m128i xor_result =
            _mm_xor_si128(_mm_loadu_si128(reinterpret_cast<const __m128i *>(x)), _mm_loadu_si128(reinterpret_cast<const _...
```

[↑ Back to docs](distance_simd_functions_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
