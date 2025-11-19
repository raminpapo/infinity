# Keywords Index: emvb_simd_funcs.cppm

**Source:** `src/common/simd/emvb_simd_funcs.cppm`
**Total Keywords:** 178

---


## A

### `AAAAAAAABBBBBBBBCCCCCCCC`

```
    expanded_mask *= 0xFF;                                   // mask |= mask<<1 | mask<<2 | ... | mask<<7;
    // ABC... -> AAAAAAAABBBBBBBBCCCCCCCC.....
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `ABC`

```
    expanded_mask *= 0xFF;                                   // mask |= mask<<1 | mask<<2 | ... | mask<<7;
    // ABC... -> AAAAAAAABBBBBBBBCCCCCCCC.....
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `aligned`

```
// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *outpu...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `auto`

```
        __m256 current3 = _mm256_load_ps(centroid_distances + 24);
        auto cmp0 = _mm256_cmp_ps(current0, max0, _CMP_GT_OS);
        auto cmp1 = ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `avx2`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `avx_cycle_lenth`

```
    const __m256 broad_threshold = _mm256_set1_ps(threshold);
    // const u32 avx_cycle_lenth = (doclen / 8) * 8;
    const u32 avx_cycle_lenth = sco...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `BEGIN_OFFSET`

```

export template <u32 FIXED_QUERY_TOKEN_NUM, u32 BEGIN_OFFSET>
inline f32 GetMaxSim32Width(const f32 *centroid_distances, const u32 doclen) {
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `based`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `bit`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `broad_threshold`

```
    const __m256i SHIFT = _mm256_set1_epi32(8);
    const __m256 broad_threshold = _mm256_set1_ps(threshold);
    // const u32 avx_cycle_lenth = (docl...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `byte`

```
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expanded_mask = _pdep_u64(mask, 0x0101010101010101); // unpack...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `bytes`

```

// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `bytevec`

```

    __m128i bytevec = _mm_cvtsi64_si128(wanted_indices);
    __m256i shufmask = _mm256_cvtepu8_epi32(bytevec);
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `centroid_distances`

```
export template <u32 FIXED_QUERY_TOKEN_NUM, u32 BEGIN_OFFSET>
inline f32 GetMaxSim32Width(const f32 *centroid_distances, const u32 doclen) {
    stati...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `cmp0`

```
        __m256 current3 = _mm256_load_ps(centroid_distances + 24);
        auto cmp0 = _mm256_cmp_ps(current0, max0, _CMP_GT_OS);
        auto cmp1 = ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `cmp1`

```
        auto cmp0 = _mm256_cmp_ps(current0, max0, _CMP_GT_OS);
        auto cmp1 = _mm256_cmp_ps(current1, max1, _CMP_GT_OS);
        auto cmp2 = _mm2...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `cmp2`

```
        auto cmp1 = _mm256_cmp_ps(current1, max1, _CMP_GT_OS);
        auto cmp2 = _mm256_cmp_ps(current2, max2, _CMP_GT_OS);
        auto cmp3 = _mm2...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `cmp3`

```
        auto cmp2 = _mm256_cmp_ps(current2, max2, _CMP_GT_OS);
        auto cmp3 = _mm256_cmp_ps(current3, max3, _CMP_GT_OS);
        max0 = _mm256_bl...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `compress256i`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `const`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `current0`

```
        centroid_distances += FIXED_QUERY_TOKEN_NUM;
        __m256 current0 = _mm256_load_ps(centroid_distances);
        __m256 current1 = _mm256_lo...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `current1`

```
        __m256 current0 = _mm256_load_ps(centroid_distances);
        __m256 current1 = _mm256_load_ps(centroid_distances + 8);
        __m256 current...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `current2`

```
        __m256 current1 = _mm256_load_ps(centroid_distances + 8);
        __m256 current2 = _mm256_load_ps(centroid_distances + 16);
        __m256 cu...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `current3`

```
        __m256 current2 = _mm256_load_ps(centroid_distances + 16);
        __m256 current3 = _mm256_load_ps(centroid_distances + 24);
        auto cmp...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `current_values`

```
    for (; j < avx_cycle_lenth; j += 8) {
        __m256 current_values = _mm256_load_ps(input_scores + j);
        const u32 mask = _mm256_movemask_p...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## D

### `defined`

```

#if defined(__AVX2__)

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `doclen`

```
    const __m256 broad_threshold = _mm256_set1_ps(threshold);
    // const u32 avx_cycle_lenth = (doclen / 8) * 8;
    const u32 avx_cycle_lenth = sco...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## E

### `each`

```
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expanded_mask = _pdep_u64(mask, 0x0101010101010101); // unpack...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `efficient`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `emvb_simd_funcs`

```

export module infinity_core:emvb_simd_funcs;

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `expanded_mask`

```
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expanded_mask = _pdep_u64(mask, 0x0101010101010101); // unpack...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `export`

```

export module infinity_core:emvb_simd_funcs;

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `extra`

```

// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## F

### `FIXED_QUERY_TOKEN_NUM`

```

export template <u32 FIXED_QUERY_TOKEN_NUM, u32 BEGIN_OFFSET>
inline f32 GetMaxSim32Width(const f32 *centroid_distances, const u32 doclen) {
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `f32`

```
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *output_id_ptr, const f32 threshold, const f32 *input_scores...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `fill`

```
    expanded_mask *= 0xFF;                                   // mask |= mask<<1 | mask<<2 | ... | mask<<7;
    // ABC... -> AAAAAAAABBBBBBBBCCCCCCCC.....
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `filter_scores_output_ids_avx2`

```
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *output_id_ptr, const f32 threshold, const f32 *input_scores...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `filter_scores_output_ids_common`

```
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_common(u32 *output_id_ptr, const f32 threshold, const f32 *input_scor...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `from`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## G

### `GetMaxSim32Width`

```
export template <u32 FIXED_QUERY_TOKEN_NUM, u32 BEGIN_OFFSET>
inline f32 GetMaxSim32Width(const f32 *centroid_distances, const u32 doclen) {
    stati...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## H

### `half_sum`

```
    }
    __m256 half_sum_1 = _mm256_add_ps(max0, max1);
    __m256 half_sum_2 = _mm256_add_ps(max2, max3);
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `half_sum_1`

```
    }
    __m256 half_sum_1 = _mm256_add_ps(max0, max1);
    __m256 half_sum_2 = _mm256_add_ps(max2, max3);
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `half_sum_2`

```
    __m256 half_sum_1 = _mm256_add_ps(max0, max1);
    __m256 half_sum_2 = _mm256_add_ps(max2, max3);
    __m256 half_sum = _mm256_add_ps(half_sum_1, ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `have`

```

// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `hsum256_ps_avx`

```
    __m256 half_sum = _mm256_add_ps(half_sum_1, half_sum_2);
    return hsum256_ps_avx(half_sum);
}
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `identity`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `identity_indices`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `ids`

```
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *output_id_ptr, const f32 threshold, const f32 *input_scores...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `import`

```

import :simd_common_tools;

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `index`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `infinity`

```

export module infinity_core:emvb_simd_funcs;

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:emvb_simd_funcs;

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `inline`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `input_scores`

```
// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *outpu...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `int`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `its`

```
    expanded_mask *= 0xFF;                                   // mask |= mask<<1 | mask<<2 | ... | mask<<7;
    // ABC... -> AAAAAAAABBBBBBBBCCCCCCCC.....
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `left`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## M

### `mask`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `max0`

```
    centroid_distances += BEGIN_OFFSET;
    __m256 max0 = _mm256_load_ps(centroid_distances);
    __m256 max1 = _mm256_load_ps(centroid_distances + 8)...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `max1`

```
    __m256 max0 = _mm256_load_ps(centroid_distances);
    __m256 max1 = _mm256_load_ps(centroid_distances + 8);
    __m256 max2 = _mm256_load_ps(centr...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `max2`

```
    __m256 max1 = _mm256_load_ps(centroid_distances + 8);
    __m256 max2 = _mm256_load_ps(centroid_distances + 16);
    __m256 max3 = _mm256_load_ps(...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `max3`

```
    __m256 max2 = _mm256_load_ps(centroid_distances + 16);
    __m256 max3 = _mm256_load_ps(centroid_distances + 24);
    for (u32 i = 1; i < doclen; ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `most`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `movmskps`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `must`

```
// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *outpu...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `one`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `output_id_ptr`

```

// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## P

### `pack`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `packed`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `pdep`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `pext`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## Q

### `questions`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## R

### `replicate`

```
    expanded_mask *= 0xFF;                                   // mask |= mask<<1 | mask<<2 | ... | mask<<7;
    // ABC... -> AAAAAAAABBBBBBBBCCCCCCCC.....
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `return`

```

    return _mm256_permutevar8x32_epi32(src, shufmask);
}
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## S

### `SHIFT`

```
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    const __m256i SHIFT = _mm256_set1_epi32(8);
    const __m256 broad_threshold = _mm256...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `save`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `scores_len`

```
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *output_id_ptr, const f32 threshold, const f32 *input_scores...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `should`

```

// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `shuffle`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `shufmask`

```
    __m128i bytevec = _mm_cvtsi64_si128(wanted_indices);
    __m256i shufmask = _mm256_cvtepu8_epi32(bytevec);

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `simd_common_tools`

```

import :simd_common_tools;

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `src`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `stackoverflow`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `static_assert`

```
inline f32 GetMaxSim32Width(const f32 *centroid_distances, const u32 doclen) {
    static_assert(BEGIN_OFFSET % 32 == 0);
    static_assert(FIXED_QUER...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `static_cast`

```
        *output_id_ptr = j;
        output_id_ptr += static_cast<int>(input_scores[j] > threshold);
    }
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `step`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `storeu`

```

// output_id_ptr should have extra 8 bytes for storeu
// input_scores must be aligned to 32 bytes
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## T

### `template`

```

export template <u32 FIXED_QUERY_TOKEN_NUM, u32 BEGIN_OFFSET>
inline f32 GetMaxSim32Width(const f32 *centroid_distances, const u32 doclen) {
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `threshold`

```
// input_scores must be aligned to 32 bytes
export u32 *filter_scores_output_ids_avx2(u32 *output_id_ptr, const f32 threshold, const f32 *input_scores...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `Uses`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `u32`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `u64`

```
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expanded_mask = _pdep_u64(mask, 0x0101010101010101); // unpack...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `unpack`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `unpacking`

```
// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `vpermps`

```

    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `wanted_indices`

```
    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext_...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `way`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `what`

```

// https://stackoverflow.com/questions/36932240/avx2-what-is-the-most-efficient-way-to-pack-left-based-on-a-mask/36951611#36951611
// Uses 64bit pdep...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


## _

### `__m256`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `__m256i`

```
// Uses 64bit pdep / pext to save a step in unpacking.
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expande...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_add_epi32`

```
        output_id_ptr += _mm_popcnt_u32(mask);
        ids = _mm256_add_epi32(ids, SHIFT);
    }
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_add_ps`

```
    }
    __m256 half_sum_1 = _mm256_add_ps(max0, max1);
    __m256 half_sum_2 = _mm256_add_ps(max2, max3);
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_blendv_ps`

```
        auto cmp3 = _mm256_cmp_ps(current3, max3, _CMP_GT_OS);
        max0 = _mm256_blendv_ps(max0, current0, cmp0);
        max1 = _mm256_blendv_ps(...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_cmp_ps`

```
        __m256 current_values = _mm256_load_ps(input_scores + j);
        const u32 mask = _mm256_movemask_ps(_mm256_cmp_ps(current_values, broad_thre...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_cvtepu8_epi32`

```
    __m128i bytevec = _mm_cvtsi64_si128(wanted_indices);
    __m256i shufmask = _mm256_cvtepu8_epi32(bytevec);

```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_load_ps`

```
    for (; j < avx_cycle_lenth; j += 8) {
        __m256 current_values = _mm256_load_ps(input_scores + j);
        const u32 mask = _mm256_movemask_p...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_movemask_ps`

```
        __m256 current_values = _mm256_load_ps(input_scores + j);
        const u32 mask = _mm256_movemask_ps(_mm256_cmp_ps(current_values, broad_thre...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_permutevar8x32_epi32`

```

    return _mm256_permutevar8x32_epi32(src, shufmask);
}
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_set1_epi32`

```
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    const __m256i SHIFT = _mm256_set1_epi32(8);
    const __m256 broad_threshold = _mm256...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_set1_ps`

```
    const __m256i SHIFT = _mm256_set1_epi32(8);
    const __m256 broad_threshold = _mm256_set1_ps(threshold);
    // const u32 avx_cycle_lenth = (docl...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_setr_epi32`

```
export u32 *filter_scores_output_ids_avx2(u32 *output_id_ptr, const f32 threshold, const f32 *input_scores, const u32 scores_len) {
    __m256i ids = ...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm256_storeu_si256`

```
        const u32 mask = _mm256_movemask_ps(_mm256_cmp_ps(current_values, broad_threshold, _CMP_GT_OS));
        _mm256_storeu_si256((__m256i *)(outpu...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm_cvtsi64_si128`

```

    __m128i bytevec = _mm_cvtsi64_si128(wanted_indices);
    __m256i shufmask = _mm256_cvtepu8_epi32(bytevec);
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_mm_popcnt_u32`

```
        _mm256_storeu_si256((__m256i *)(output_id_ptr), compress256i(ids, mask));
        output_id_ptr += _mm_popcnt_u32(mask);
        ids = _mm256_...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_pdep_u64`

```
export inline __m256i compress256i(__m256i src, u32 mask /* from movmskps */) {
    u64 expanded_mask = _pdep_u64(mask, 0x0101010101010101); // unpack...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)

### `_pext_u64`

```
    const u64 identity_indices = 0x0706050403020100; // the identity shuffle for vpermps, packed to one index per byte
    u64 wanted_indices = _pext_...
```

[↑ Back to docs](emvb_simd_funcs_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
