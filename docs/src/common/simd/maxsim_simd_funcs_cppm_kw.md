# Keywords Index: maxsim_simd_funcs.cppm

**Source:** `src/common/simd/maxsim_simd_funcs.cppm`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `alignas`

```
    __m128i sum_2 = _mm_add_epi64(_mm256_castsi256_si128(sum_4), _mm256_extracti128_si256(sum_4, 1));
    alignas(16) i64 v[2];
    _mm_store_si128(re...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `alignof`

```
    }
    if (reinterpret_cast<uintptr_t>(v2) % alignof(u16) == 0) {
        // use u16 ptr
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `assert`

```
#include "simd_common_intrin_include.h"
#include <cassert>

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `assume`

```
        // use u16 ptr
        // assume endianness
        const size_t dim8 = dim / 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `auto`

```
    assert(dim % 8 == 0);
    const auto u8_mask_p = GetU8MasksForAVX2();
    const size_t dim8 = dim / 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `bit_cast`

```
        for (size_t j = 0; j < 8; ++j) {
            sum += std::bit_cast<f32>(std::bit_cast<u32>(v1_ptr[j]) & mask_ptr[j]);
        }
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `cassert`

```
#include "simd_common_intrin_include.h"
#include <cassert>

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `const`

```

export f32 maxsim_f32_bit_ip_plain(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## D

### `defined`

```

#if defined(__AVX2__)
export f32 maxsim_f32_bit_ip_avx2(const f32 *v1, const u8 *v2, size_t dim) {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `dim`

```

export f32 maxsim_f32_bit_ip_plain(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `dim8`

```
    const auto u8_mask_p = GetU8MasksForAVX2();
    const size_t dim8 = dim / 8;
    f32 sum = 0.0f;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `else`

```
        return _mm512_reduce_add_ps(sum);
    } else {
        const size_t dim8 = dim / 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `endianness`

```
        // use u16 ptr
        // assume endianness
        const size_t dim8 = dim / 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `export`

```

export module infinity_core:maxsim_simd_funcs;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## F

### `f32`

```

export f32 maxsim_f32_bit_ip_plain(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `float`

```
    const size_t dim8 = dim / 8;
    __m256 v2_mask = _mm256_load_ps(reinterpret_cast<float const *>(u8_mask_p[v2[0]]));
    __m256 v1_8 = _mm256_load...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## G

### `GetU8MasksForAVX2`

```
    assert(dim % 8 == 0);
    const auto u8_mask_p = GetU8MasksForAVX2();
    const size_t dim8 = dim / 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## H

### `hsum256_ps_avx`

```
    }
    return hsum256_ps_avx(sum_8);
}
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `hsum_8x32_avx2`

```
    }
    return hsum_8x32_avx2(sum_8);
}
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `i32`

```

export i32 maxsim_i32_bit_ip_plain(const i32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `i64`

```

export i64 maxsim_i64_bit_ip_plain(const i64 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `import`

```

import :simd_common_tools;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `include`

```

#include "simd_common_intrin_include.h"
#include <cassert>
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `infinity`

```

export module infinity_core:maxsim_simd_funcs;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:maxsim_simd_funcs;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `int`

```

#include "simd_common_intrin_include.h"
#include <cassert>
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## M

### `mask_16`

```
        const size_t dim8 = dim / 8;
        u16 mask_16 = v2[0] | (static_cast<u32>(v2[1]) << 8);
        __m512 sum = _mm512_maskz_loadu_ps(mask_16,...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `mask_ptr`

```
    for (size_t i = 0; i < dim8; ++i) {
        auto *mask_ptr = u8_mask_p[v2[i]];
        auto *v1_ptr = v1 + i * 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_f32_bit_ip_avx2`

```
#if defined(__AVX2__)
export f32 maxsim_f32_bit_ip_avx2(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_f32_bit_ip_avx512`

```
#if defined(__AVX512F__)
export f32 maxsim_f32_bit_ip_avx512(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_f32_bit_ip_plain`

```

export f32 maxsim_f32_bit_ip_plain(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_i32_bit_ip_avx2`

```
#if defined(__AVX2__)
export i32 maxsim_i32_bit_ip_avx2(const i32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_i32_bit_ip_avx512`

```
#if defined(__AVX512F__)
export i32 maxsim_i32_bit_ip_avx512(const i32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_i32_bit_ip_plain`

```

export i32 maxsim_i32_bit_ip_plain(const i32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_i64_bit_ip_avx2`

```
#if defined(__AVX2__)
export i64 maxsim_i64_bit_ip_avx2(const i64 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_i64_bit_ip_avx512`

```
#if defined(__AVX512F__)
export i64 maxsim_i64_bit_ip_avx512(const i64 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_i64_bit_ip_plain`

```

export i64 maxsim_i64_bit_ip_plain(const i64 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `maxsim_simd_funcs`

```

export module infinity_core:maxsim_simd_funcs;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `mid_v`

```
        v1_8 = _mm256_loadu_ps(v1 + i * 8);
        __m256 mid_v = _mm256_and_ps(v1_8, v2_mask);
        sum_8 = _mm256_add_ps(sum_8, mid_v);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `mid_v_0`

```
        v1_4_1 = _mm256_loadu_si256(reinterpret_cast<const __m256i *>(v1 + i * 8 + 4));
        __m256i mid_v_0 = _mm256_and_si256(v1_4_0, v2_mask_0);...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `mid_v_1`

```
        __m256i mid_v_0 = _mm256_and_si256(v1_4_0, v2_mask_0);
        __m256i mid_v_1 = _mm256_and_si256(v1_4_1, v2_mask_1);
        sum_4_0 = _mm256...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `ptr`

```
    for (size_t i = 0; i < dim8; ++i) {
        auto *mask_ptr = u8_mask_p[v2[i]];
        auto *v1_ptr = v1 + i * 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## R

### `reinterpret_cast`

```
    const size_t dim8 = dim / 8;
    __m256 v2_mask = _mm256_load_ps(reinterpret_cast<float const *>(u8_mask_p[v2[0]]));
    __m256 v1_8 = _mm256_load...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `return`

```
    }
    return sum;
}
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "simd_common_intrin_include.h"
#include <cassert>
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `simd_common_tools`

```

import :simd_common_tools;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `size_t`

```

export f32 maxsim_f32_bit_ip_plain(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `static_cast`

```
        const size_t dim8 = dim / 8;
        u16 mask_16 = v2[0] | (static_cast<u32>(v2[1]) << 8);
        __m512 sum = _mm512_maskz_loadu_ps(mask_16,...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `sum`

```
    const size_t dim8 = dim / 8;
    f32 sum = 0.0f;
    for (size_t i = 0; i < dim8; ++i) {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `sum_2`

```
    __m256i sum_4 = _mm256_add_epi64(sum_4_0, sum_4_1);
    __m128i sum_2 = _mm_add_epi64(_mm256_castsi256_si128(sum_4), _mm256_extracti128_si256(sum_...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `sum_4`

```
    __m256i v1_4_1 = _mm256_loadu_si256(reinterpret_cast<const __m256i *>(v1 + 4));
    __m256i sum_4_0 = _mm256_and_si256(v1_4_0, v2_mask_0);
    __m...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `sum_4_0`

```
    __m256i v1_4_1 = _mm256_loadu_si256(reinterpret_cast<const __m256i *>(v1 + 4));
    __m256i sum_4_0 = _mm256_and_si256(v1_4_0, v2_mask_0);
    __m...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `sum_4_1`

```
    __m256i sum_4_0 = _mm256_and_si256(v1_4_0, v2_mask_0);
    __m256i sum_4_1 = _mm256_and_si256(v1_4_1, v2_mask_1);
    for (size_t i = 1; i < dim8;...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `sum_8`

```
    __m256 v1_8 = _mm256_loadu_ps(v1);
    __m256 sum_8 = _mm256_and_ps(v1_8, v2_mask);
    for (size_t i = 1; i < dim8; ++i) {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `u16`

```
    }
    if (reinterpret_cast<uintptr_t>(v2) % alignof(u16) == 0) {
        // use u16 ptr
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `u32`

```
        for (size_t j = 0; j < 8; ++j) {
            sum += std::bit_cast<f32>(std::bit_cast<u32>(v1_ptr[j]) & mask_ptr[j]);
        }
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `u8`

```

export f32 maxsim_f32_bit_ip_plain(const f32 *v1, const u8 *v2, size_t dim) {
    assert(dim % 8 == 0);
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `u8_mask_p`

```
    assert(dim % 8 == 0);
    const auto u8_mask_p = GetU8MasksForAVX2();
    const size_t dim8 = dim / 8;
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `uintptr_t`

```
    }
    if (reinterpret_cast<uintptr_t>(v2) % alignof(u16) == 0) {
        // use u16 ptr
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v1_4_0`

```
    __m256i v2_mask_1 = _mm256_unpackhi_epi32(v2_mask, v2_mask);
    __m256i v1_4_0 = _mm256_loadu_si256(reinterpret_cast<const __m256i *>(v1));
    _...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v1_4_1`

```
    __m256i v1_4_0 = _mm256_loadu_si256(reinterpret_cast<const __m256i *>(v1));
    __m256i v1_4_1 = _mm256_loadu_si256(reinterpret_cast<const __m256i...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v1_8`

```
    __m256 v2_mask = _mm256_load_ps(reinterpret_cast<float const *>(u8_mask_p[v2[0]]));
    __m256 v1_8 = _mm256_loadu_ps(v1);
    __m256 sum_8 = _mm2...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v1_ptr`

```
        auto *mask_ptr = u8_mask_p[v2[i]];
        auto *v1_ptr = v1 + i * 8;
        for (size_t j = 0; j < 8; ++j) {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v2_16`

```
        const size_t dim8 = dim / 8;
        const auto *v2_16 = reinterpret_cast<const u16 *>(v2);
        __m512 sum = _mm512_maskz_loadu_ps(v2_16[0...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v2_mask`

```
    const size_t dim8 = dim / 8;
    __m256 v2_mask = _mm256_load_ps(reinterpret_cast<float const *>(u8_mask_p[v2[0]]));
    __m256 v1_8 = _mm256_load...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v2_mask_0`

```
    __m256i v2_mask = _mm256_load_si256(reinterpret_cast<const __m256i *>(u8_mask_p[v2[0]]));
    __m256i v2_mask_0 = _mm256_unpacklo_epi32(v2_mask, v...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `v2_mask_1`

```
    __m256i v2_mask_0 = _mm256_unpacklo_epi32(v2_mask, v2_mask);
    __m256i v2_mask_1 = _mm256_unpackhi_epi32(v2_mask, v2_mask);
    __m256i v1_4_0 =...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


## _

### `__m256i`

```
    const size_t dim8 = dim / 8;
    __m256i v2_mask = _mm256_load_si256(reinterpret_cast<const __m256i *>(u8_mask_p[v2[0]]));
    __m256i v1_8 = _mm2...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_add_epi32`

```
        __m256i mid_v = _mm256_and_si256(v1_8, v2_mask);
        sum_8 = _mm256_add_epi32(sum_8, mid_v);
    }
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_add_epi64`

```
        __m256i mid_v_1 = _mm256_and_si256(v1_4_1, v2_mask_1);
        sum_4_0 = _mm256_add_epi64(sum_4_0, mid_v_0);
        sum_4_1 = _mm256_add_epi6...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_add_ps`

```
        __m256 mid_v = _mm256_and_ps(v1_8, v2_mask);
        sum_8 = _mm256_add_ps(sum_8, mid_v);
    }
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_and_ps`

```
    __m256 v1_8 = _mm256_loadu_ps(v1);
    __m256 sum_8 = _mm256_and_ps(v1_8, v2_mask);
    for (size_t i = 1; i < dim8; ++i) {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_and_si256`

```
    __m256i v1_8 = _mm256_loadu_si256(reinterpret_cast<const __m256i *>(v1));
    __m256i sum_8 = _mm256_and_si256(v1_8, v2_mask);
    for (size_t i =...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_castsi256_si128`

```
    __m256i sum_4 = _mm256_add_epi64(sum_4_0, sum_4_1);
    __m128i sum_2 = _mm_add_epi64(_mm256_castsi256_si128(sum_4), _mm256_extracti128_si256(sum_...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_extracti128_si256`

```
    __m256i sum_4 = _mm256_add_epi64(sum_4_0, sum_4_1);
    __m128i sum_2 = _mm_add_epi64(_mm256_castsi256_si128(sum_4), _mm256_extracti128_si256(sum_...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_load_ps`

```
    const size_t dim8 = dim / 8;
    __m256 v2_mask = _mm256_load_ps(reinterpret_cast<float const *>(u8_mask_p[v2[0]]));
    __m256 v1_8 = _mm256_load...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_load_si256`

```
    const size_t dim8 = dim / 8;
    __m256i v2_mask = _mm256_load_si256(reinterpret_cast<const __m256i *>(u8_mask_p[v2[0]]));
    __m256i v1_8 = _mm2...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_loadu_ps`

```
    __m256 v2_mask = _mm256_load_ps(reinterpret_cast<float const *>(u8_mask_p[v2[0]]));
    __m256 v1_8 = _mm256_loadu_ps(v1);
    __m256 sum_8 = _mm2...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_loadu_si256`

```
    __m256i v2_mask = _mm256_load_si256(reinterpret_cast<const __m256i *>(u8_mask_p[v2[0]]));
    __m256i v1_8 = _mm256_loadu_si256(reinterpret_cast<c...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_unpackhi_epi32`

```
    __m256i v2_mask_0 = _mm256_unpacklo_epi32(v2_mask, v2_mask);
    __m256i v2_mask_1 = _mm256_unpackhi_epi32(v2_mask, v2_mask);
    __m256i v1_4_0 =...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm256_unpacklo_epi32`

```
    __m256i v2_mask = _mm256_load_si256(reinterpret_cast<const __m256i *>(u8_mask_p[v2[0]]));
    __m256i v2_mask_0 = _mm256_unpacklo_epi32(v2_mask, v...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_add_epi32`

```
            __m512i mid_v = _mm512_maskz_loadu_epi32(v2_16[i], v1 + i * 16);
            sum = _mm512_add_epi32(sum, mid_v);
        }
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_add_epi64`

```
        __m512i mid_v = _mm512_maskz_loadu_epi64(v2[i], v1 + i * 8);
        sum = _mm512_add_epi64(sum, mid_v);
    }
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_add_ps`

```
            __m512 mid_v = _mm512_maskz_loadu_ps(v2_16[i], v1 + i * 16);
            sum = _mm512_add_ps(sum, mid_v);
        }
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_maskz_loadu_epi32`

```
        const auto *v2_16 = reinterpret_cast<const u16 *>(v2);
        __m512i sum = _mm512_maskz_loadu_epi32(v2_16[0], v1);
        for (size_t i = 1...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_maskz_loadu_epi64`

```
    const size_t dim8 = dim / 8;
    __m512i sum = _mm512_maskz_loadu_epi64(v2[0], v1);
    for (size_t i = 1; i < dim8; ++i) {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_maskz_loadu_ps`

```
        const auto *v2_16 = reinterpret_cast<const u16 *>(v2);
        __m512 sum = _mm512_maskz_loadu_ps(v2_16[0], v1);
        for (size_t i = 1; 2 ...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_reduce_add_epi32`

```
        }
        return _mm512_reduce_add_epi32(sum);
    } else {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_reduce_add_epi64`

```
    }
    return _mm512_reduce_add_epi64(sum);
}
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm512_reduce_add_ps`

```
        }
        return _mm512_reduce_add_ps(sum);
    } else {
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm_add_epi64`

```
    __m256i sum_4 = _mm256_add_epi64(sum_4_0, sum_4_1);
    __m128i sum_2 = _mm_add_epi64(_mm256_castsi256_si128(sum_4), _mm256_extracti128_si256(sum_...
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)

### `_mm_store_si128`

```
    alignas(16) i64 v[2];
    _mm_store_si128(reinterpret_cast<__m128i *>(v), sum_2);
    return v[0] + v[1];
```

[↑ Back to docs](maxsim_simd_funcs_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
