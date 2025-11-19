# Keywords Index: test_simd_ut.cpp

**Source:** `src/unit_test/storage/knnindex/emvb_search/test_simd_ut.cpp`
**Total Keywords:** 189

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `abs`

```
        const f32 expect_sum = std::reduce(random_f32.begin(), random_f32.end());
        const f32 abs_sum = std::accumulate(random_f32.begin(), rand...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `abs_sum`

```
        const f32 expect_sum = std::reduce(random_f32.begin(), random_f32.end());
        const f32 abs_sum = std::accumulate(random_f32.begin(), rand...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `acc`

```
        const f32 expect_sum = std::reduce(random_f32.begin(), random_f32.end());
        const f32 abs_sum = std::accumulate(random_f32.begin(), rand...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `accumulate`

```
        const f32 expect_sum = std::reduce(random_f32.begin(), random_f32.end());
        const f32 abs_sum = std::accumulate(random_f32.begin(), rand...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `aligned_alloc`

```
TEST_F(SIMDTest, testloadstore) {
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
    EXPECT_NE(ptr, nullptr);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `array`

```

    std::array<f32, 8> random_f32 = {};
    std::random_device rd;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `auto`

```
TEST_F(SIMDTest, testloadstore) {
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
    EXPECT_NE(ptr, nullptr);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `BaseTest`

```

class SIMDTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :emvb_simd_funcs;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `begin`

```
        const f32 sum_f32 = hsum256_ps_avx(load_v);
        const f32 expect_sum = std::reduce(random_f32.begin(), random_f32.end());
        const f3...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `broad_th`

```
    f32 threshold = 0.5f;
    __m256 broad_th = _mm256_set1_ps(threshold);
    __m256 current_values = _mm256_loadu_ps(f_array);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `cerr`

```
        const f32 diff_percent = std::abs(sum_f32 - expect_sum) / abs_sum;
        //        std::cerr << "sum_f32: " << sum_f32 << " expect_sum: " <<...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `class`

```

class SIMDTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `cmp_v`

```
    __m256 value2 = _mm256_loadu_ps(f_array_2);
    auto cmp_v = _mm256_cmp_ps(value1, value2, _CMP_GT_OS);
    auto max_v = _mm256_blendv_ps(value2, ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `common`

```

#include "common/simd/simd_common_intrin_include.h"
#include "unit_test/gtest_expand.h"
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `compress256i`

```
        const u32 mask = _mm256_movemask_ps(_mm256_cmp_ps(current_values, broad_th, _CMP_GT_OS));
        _mm256_storeu_si256((__m256i *)(out_ptr), co...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `const`

```
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `constexpr`

```
TEST_F(SIMDTest, testsum256) {
    constexpr u32 test_sum256_loop = 20;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `current_values`

```
    __m256 broad_th = _mm256_set1_ps(threshold);
    __m256 current_values = _mm256_loadu_ps(f_array);
    const u32 mask = _mm256_movemask_ps(_mm256_...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## D

### `data`

```
        }
        __m256 load_v = _mm256_loadu_ps(random_f32.data());
        const f32 sum_f32 = hsum256_ps_avx(load_v);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `decltype`

```
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); })> test_output(static_cast<u32 *>(ptr));
    auto misalig...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `defined`

```

#if defined(__aarch64__)
inline float hsum256_ps_avx(__m256 v) {
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `diff_percent`

```
        const f32 abs_sum = std::accumulate(random_f32.begin(), random_f32.end(), 0.0f, [](f32 acc, f32 v) { return acc + std::abs(v); });
        con...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    for (u32 i = 0; i < 8; ++i) {
        EXPECT_EQ(misaligned_addr[i], i);
    }
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
        if (i == 1 || i == 5 || i == 7) {
            EXPECT_FLOAT_EQ(f_array_3[i], 0.0f);
        } else {
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `EXPECT_LE`

```
        //                  << std::endl;
        EXPECT_LE(diff_percent, 1e-6);
    }
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `EXPECT_NE`

```
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); }...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `else`

```
            EXPECT_FLOAT_EQ(f_array_3[i], 0.0f);
        } else {
            EXPECT_FLOAT_EQ(f_array_3[i], 1.0f);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `emvb_search_test_simd`

```

module infinity_core:ut.emvb_search_test_simd;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `emvb_simd_funcs`

```
import :ut.base_test;
import :emvb_simd_funcs;
import :simd_common_tools;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `end`

```
}
#endif

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `endl`

```
        //        std::cerr << "sum_f32: " << sum_f32 << " expect_sum: " << expect_sum << " abs_sum: " << abs_sum << " diff_percent: " << diff_percent...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `expect_out_id`

```
    // test
    u32 expect_out_id = 0;
    u32 i = 0;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `expect_out_ids`

```
    std::iota(ids.begin(), ids.end(), 0);
    std::vector<u32> expect_out_ids;
    std::random_device rd;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `expect_sum`

```
        const f32 sum_f32 = hsum256_ps_avx(load_v);
        const f32 expect_sum = std::reduce(random_f32.begin(), random_f32.end());
        const f3...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## F

### `f32`

```
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    return _mm_cvtss_f32(x32);
}
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `f_array`

```
TEST_F(SIMDTest, testmask) {
    f32 f_array[8] = {};
    // set 1.0f at index 0, 3, 4
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `f_array_1`

```
TEST_F(SIMDTest, testmax) {
    f32 f_array_1[8] = {};
    f_array_1[0] = 1.0f;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `f_array_2`

```
    f_array_1[4] = 1.0f;
    f32 f_array_2[8] = {};
    f_array_2[2] = 1.0f;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `f_array_3`

```
    auto max_v = _mm256_blendv_ps(value2, value1, cmp_v);
    f32 f_array_3[8] = {};
    _mm256_storeu_ps(f_array_3, max_v);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `filter_scores_output_ids_avx2`

```
    auto out_ptr_compare = std::make_unique_for_overwrite<u32[]>(1008);
    auto out_ptr_end = filter_scores_output_ids_avx2(out_ptr.get(), 1.0f, test...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `filter_scores_output_ids_common`

```
    auto out_ptr_end = filter_scores_output_ids_avx2(out_ptr.get(), 1.0f, test_input.get(), 1000);
    auto out_ptr_compare_end = filter_scores_output...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `float`

```
#if defined(__aarch64__)
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps12...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `free`

```
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); })> test_output(static_cast<u32 *>(ptr));
    auto misalig...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## G

### `gen`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `get`

```
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); })> test_output(static_cast<u32 *>(ptr));
    auto misaligned_addr = test_output.get() ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `gtest_expand`

```
#include "common/simd/simd_common_intrin_include.h"
#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## H

### `hsum256_ps_avx`

```
#if defined(__aarch64__)
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps12...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `ids`

```
    auto misaligned_addr = test_output.get() + 1;
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    _mm256_storeu_si256((__m256i *)misa...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :emvb_simd_funcs;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `include`

```

#include "common/simd/simd_common_intrin_include.h"
#include "unit_test/gtest_expand.h"
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `index`

```
    f32 f_array[8] = {};
    // set 1.0f at index 0, 3, 4
    f_array[0] = 1.0f;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.emvb_search_test_simd;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.emvb_search_test_simd;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `inline`

```
#if defined(__aarch64__)
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps12...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `iota`

```
    std::vector<u32> ids(1000);
    std::iota(ids.begin(), ids.end(), 0);
    std::vector<u32> expect_out_ids;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `load_v`

```
        }
        __m256 load_v = _mm256_loadu_ps(random_f32.data());
        const f32 sum_f32 = hsum256_ps_avx(load_v);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## M

### `make_unique_for_overwrite`

```
    }
    auto out_ptr = std::make_unique_for_overwrite<u32[]>(1008);
    auto out_ptr_compare = std::make_unique_for_overwrite<u32[]>(1008);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `mask`

```

TEST_F(SIMDTest, testmask) {
    f32 f_array[8] = {};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `max_v`

```
    auto cmp_v = _mm256_cmp_ps(value1, value2, _CMP_GT_OS);
    auto max_v = _mm256_blendv_ps(value2, value1, cmp_v);
    f32 f_array_3[8] = {};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `misaligned_addr`

```
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); })> test_output(static_cast<u32 *>(ptr));
    auto misaligned_addr = test_output.get() ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `mt19937`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `nullptr`

```
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); }...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `out_ptr`

```
    auto misaligned_addr = test_output.get() + 1;
    auto out_ptr = misaligned_addr;
    f32 f_array[8] = {};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `out_ptr_compare`

```
    auto out_ptr = std::make_unique_for_overwrite<u32[]>(1008);
    auto out_ptr_compare = std::make_unique_for_overwrite<u32[]>(1008);
    auto out_p...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `out_ptr_compare_end`

```
    auto out_ptr_end = filter_scores_output_ids_avx2(out_ptr.get(), 1.0f, test_input.get(), 1000);
    auto out_ptr_compare_end = filter_scores_output...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `out_ptr_end`

```
    auto out_ptr_compare = std::make_unique_for_overwrite<u32[]>(1008);
    auto out_ptr_end = filter_scores_output_ids_avx2(out_ptr.get(), 1.0f, test...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `ptr`

```
TEST_F(SIMDTest, testloadstore) {
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
    EXPECT_NE(ptr, nullptr);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `public`

```

class SIMDTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `push_back`

```
        if (value > 1.0f) {
            expect_out_ids.push_back(i);
        }
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## R

### `random_device`

```
    std::array<f32, 8> random_f32 = {};
    std::random_device rd;
    std::mt19937 gen(rd());
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `random_f32`

```

    std::array<f32, 8> random_f32 = {};
    std::random_device rd;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `reduce`

```
        const f32 sum_f32 = hsum256_ps_avx(load_v);
        const f32 expect_sum = std::reduce(random_f32.begin(), random_f32.end());
        const f3...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `return`

```
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    return _mm_cvtss_f32(x32);
}
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## S

### `SHIFT`

```
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    const __m256i SHIFT = _mm256_set1_epi32(8);
    const __m256 broad_th = _mm256_set1_p...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `SIMDTest`

```

class SIMDTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `set`

```
    auto misaligned_addr = test_output.get() + 1;
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    _mm256_storeu_si256((__m256i *)misa...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `simd`

```

#include "common/simd/simd_common_intrin_include.h"
#include "unit_test/gtest_expand.h"
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `simd_common_intrin_include`

```

#include "common/simd/simd_common_intrin_include.h"
#include "unit_test/gtest_expand.h"
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `simd_common_tools`

```
import :emvb_simd_funcs;
import :simd_common_tools;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `size`

```
TEST_F(SIMDTest, testloadstore) {
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
    EXPECT_NE(ptr, nullptr);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `sizeof`

```
TEST_F(SIMDTest, testloadstore) {
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
    EXPECT_NE(ptr, nullptr);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `static_cast`

```
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); })> test_output(static_cast<u32 *>(ptr));
    auto misalig...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `std`

```

    std::array<f32, 8> random_f32 = {};
    std::random_device rd;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `sum_f32`

```
        __m256 load_v = _mm256_loadu_ps(random_f32.data());
        const f32 sum_f32 = hsum256_ps_avx(load_v);
        const f32 expect_sum = std::re...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SIMDTest, testsum256) {
    constexpr u32 test_sum256_loop = 20;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `test`

```
#include "common/simd/simd_common_intrin_include.h"
#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `test_input`

```
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })> test_input(static_cast<f32 *>(ptr));
    std::vector<u...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `test_output`

```
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); })> test_output(static_cast<u32 *>(ptr));
    auto misalig...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `test_sum256_loop`

```
TEST_F(SIMDTest, testsum256) {
    constexpr u32 test_sum256_loop = 20;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `testleftpack`

```

TEST_F(SIMDTest, testleftpack) {
#if defined(__AVX2__)
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `testleftpackf`

```

TEST_F(SIMDTest, testleftpackf) {
#if defined(__AVX2__)
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `testloadstore`

```

TEST_F(SIMDTest, testloadstore) {
    auto ptr = std::aligned_alloc(32, 32 * sizeof(u32));
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `testmask`

```

TEST_F(SIMDTest, testmask) {
    f32 f_array[8] = {};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `testmax`

```

TEST_F(SIMDTest, testmax) {
    f32 f_array_1[8] = {};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `testsum256`

```

TEST_F(SIMDTest, testsum256) {
    constexpr u32 test_sum256_loop = 20;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `threshold`

```
    f_array[4] = 1.0f;
    f32 threshold = 0.5f;
    __m256 broad_th = _mm256_set1_ps(threshold);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `u32`

```
TEST_F(SIMDTest, testsum256) {
    constexpr u32 test_sum256_loop = 20;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `uniform_real_distribution`

```
    std::mt19937 gen(rd());
    std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
    for (u32 i = 0; i < test_sum256_loop; ++i) {
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `unique_ptr`

```
    EXPECT_NE(ptr, nullptr);
    std::unique_ptr<u32[], decltype([](u32 *p) { std::free(p); })> test_output(static_cast<u32 *>(ptr));
    auto misalig...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `unit_test`

```
#include "common/simd/simd_common_intrin_include.h"
#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `value`

```
    __m256 broad_th = _mm256_set1_ps(threshold);
    __m256 current_values = _mm256_loadu_ps(f_array);
    const u32 mask = _mm256_movemask_ps(_mm256_...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `value1`

```
    f_array_2[6] = 1.0f;
    __m256 value1 = _mm256_loadu_ps(f_array_1);
    __m256 value2 = _mm256_loadu_ps(f_array_2);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `value2`

```
    __m256 value1 = _mm256_loadu_ps(f_array_1);
    __m256 value2 = _mm256_loadu_ps(f_array_2);
    auto cmp_v = _mm256_cmp_ps(value1, value2, _CMP_GT...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `vector`

```
    std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })> test_input(static_cast<f32 *>(ptr));
    std::vector<u32> ids(1000);
    std::iota(...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## X

### `x128`

```
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `x32`

```
    const __m128 x64 = _mm_add_ps(x128, _mm_movehl_ps(x128, x128));
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    return...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `x64`

```
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x64 = _mm_add_ps(x128, _mm_movehl_ps(x128...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## _

### `__m128`

```
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `__m256`

```
#if defined(__aarch64__)
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps12...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `__m256i`

```
    auto misaligned_addr = test_output.get() + 1;
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    _mm256_storeu_si256((__m256i *)misa...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_add_epi32`

```
        out_ptr += _mm_popcnt_u32(mask);
        ids = _mm256_add_epi32(ids, SHIFT);
    }
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_blendv_ps`

```
    auto cmp_v = _mm256_cmp_ps(value1, value2, _CMP_GT_OS);
    auto max_v = _mm256_blendv_ps(value2, value1, cmp_v);
    f32 f_array_3[8] = {};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_castps256_ps128`

```
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_cmp_ps`

```
    __m256 current_values = _mm256_loadu_ps(f_array);
    const u32 mask = _mm256_movemask_ps(_mm256_cmp_ps(current_values, broad_th, _CMP_GT_OS));
  ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_extractf128_ps`

```
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_loadu_ps`

```
        }
        __m256 load_v = _mm256_loadu_ps(random_f32.data());
        const f32 sum_f32 = hsum256_ps_avx(load_v);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_movemask_ps`

```
    __m256 current_values = _mm256_loadu_ps(f_array);
    const u32 mask = _mm256_movemask_ps(_mm256_cmp_ps(current_values, broad_th, _CMP_GT_OS));
  ...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_set1_epi32`

```
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    const __m256i SHIFT = _mm256_set1_epi32(8);
    const __m256 broad_th = _mm256_set1_p...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_set1_ps`

```
    f32 threshold = 0.5f;
    __m256 broad_th = _mm256_set1_ps(threshold);
    __m256 current_values = _mm256_loadu_ps(f_array);
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_setr_epi32`

```
    auto misaligned_addr = test_output.get() + 1;
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    _mm256_storeu_si256((__m256i *)misa...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_storeu_ps`

```
    f32 f_array_3[8] = {};
    _mm256_storeu_ps(f_array_3, max_v);
    for (u32 i = 0; i < 8; ++i) {
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm256_storeu_si256`

```
    __m256i ids = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
    _mm256_storeu_si256((__m256i *)misaligned_addr, ids);
    for (u32 i = 0; i < 8; ++i)...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm_add_ps`

```
inline float hsum256_ps_avx(__m256 v) {
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm_add_ss`

```
    const __m128 x64 = _mm_add_ps(x128, _mm_movehl_ps(x128, x128));
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    return...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm_cvtss_f32`

```
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    return _mm_cvtss_f32(x32);
}
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm_movehl_ps`

```
    const __m128 x128 = _mm_add_ps(_mm256_extractf128_ps(v, 1), _mm256_castps256_ps128(v));
    const __m128 x64 = _mm_add_ps(x128, _mm_movehl_ps(x128...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm_popcnt_u32`

```
        _mm256_storeu_si256((__m256i *)(out_ptr), compress256i(ids, mask));
        out_ptr += _mm_popcnt_u32(mask);
        ids = _mm256_add_epi32(id...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `_mm_shuffle_ps`

```
    const __m128 x64 = _mm_add_ps(x128, _mm_movehl_ps(x128, x128));
    const __m128 x32 = _mm_add_ss(x64, _mm_shuffle_ps(x64, x64, 0x55));
    return...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
