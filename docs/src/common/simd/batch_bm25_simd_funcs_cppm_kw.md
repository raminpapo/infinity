# Keywords Index: batch_bm25_simd_funcs.cppm

**Source:** `src/common/simd/batch_bm25_simd_funcs.cppm`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `assert`

```
#include "simd_common_intrin_include.h"
#include <cassert>

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `auto`

```
        for (u32 j = 0; j < children_num; ++j) {
            const auto tf = tf_ptr[j * batch_len + i];
            if (tf == 0) {
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `BatchBM25AVX2`

```

export void BatchBM25AVX2(const u32 batch_len,
                          const u32 children_num,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `BatchBM25Simple`

```

export void BatchBM25Simple(const u32 batch_len,
                            const u32 children_num,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `batch_bm25_simd_funcs`

```

export module infinity_core:batch_bm25_simd_funcs;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `batch_len`

```

export void BatchBM25AVX2(const u32 batch_len,
                          const u32 children_num,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `batch_start`

```
    assert(children_num > 0);
    for (u32 batch_start = 0; batch_start < batch_len; batch_start += 8) {
        // init match_cnt and bm25_score_sum
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `bm25_common_score`

```
                          const f32 *f2_ptr,
                          const f32 *bm25_common_score_ptr,
                          const u32 *tf_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `bm25_common_score_ptr`

```
                          const f32 *f2_ptr,
                          const f32 *bm25_common_score_ptr,
                          const u32 *tf_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `bm25_score`

```
                          u32 *match_cnt_ptr,
                          f32 *bm25_score_sum_ptr) {
    assert(batch_len > 0 && batch_len % 8 == 0);
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `bm25_score_sum`

```
                          u32 *match_cnt_ptr,
                          f32 *bm25_score_sum_ptr) {
    assert(batch_len > 0 && batch_len % 8 == 0);
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `bm25_score_sum_ptr`

```
                          u32 *match_cnt_ptr,
                          f32 *bm25_score_sum_ptr) {
    assert(batch_len > 0 && batch_len % 8 == 0);
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `cassert`

```
#include "simd_common_intrin_include.h"
#include <cassert>

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `check`

```
            __m256i tf = _mm256_load_si256((__m256i *)(tf_ptr + child_id * batch_len + batch_start));
            // check if tf is positive, return -...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `child_id`

```
        __m256 bm25_score_sum = _mm256_setzero_ps();
        for (u32 child_id = 0; child_id < children_num; ++child_id) {
            // load tf
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `children_num`

```
export void BatchBM25AVX2(const u32 batch_len,
                          const u32 children_num,
                          const f32 *f1_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `const`

```

export void BatchBM25AVX2(const u32 batch_len,
                          const u32 children_num,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `continue`

```
            if (tf == 0) {
                continue;
            }
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## D

### `defined`

```

#if defined(__AVX2__)

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `doc_len`

```
                          const u32 *tf_ptr,
                          const u32 *doc_len_ptr,
                          u32 *match_cnt_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `doc_len_ptr`

```
                          const u32 *tf_ptr,
                          const u32 *doc_len_ptr,
                          u32 *match_cnt_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `export`

```

export module infinity_core:batch_bm25_simd_funcs;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## F

### `f1_ptr`

```
                          const u32 children_num,
                          const f32 *f1_ptr,
                          const f32 *f2_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `f2_ptr`

```
                          const f32 *f1_ptr,
                          const f32 *f2_ptr,
                          const f32 *bm25_common_score_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `f32`

```
                          const u32 children_num,
                          const f32 *f1_ptr,
                          const f32 *f2_ptr,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `import`

```

import :simd_common_tools;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `include`

```

#include "simd_common_intrin_include.h"
#include <cassert>
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `infinity`

```

export module infinity_core:batch_bm25_simd_funcs;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:batch_bm25_simd_funcs;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `init`

```

export module infinity_core:batch_bm25_simd_funcs;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `load`

```
        for (u32 child_id = 0; child_id < children_num; ++child_id) {
            // load tf
            __m256i tf = _mm256_load_si256((__m256i *)(tf...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## M

### `match_cnt`

```
                          const u32 *doc_len_ptr,
                          u32 *match_cnt_ptr,
                          f32 *bm25_score_sum_ptr) {
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `match_cnt_ptr`

```
                          const u32 *doc_len_ptr,
                          u32 *match_cnt_ptr,
                          f32 *bm25_score_sum_ptr) {
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `otherwise`

```
            __m256i tf = _mm256_load_si256((__m256i *)(tf_ptr + child_id * batch_len + batch_start));
            // check if tf is positive, return -...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `positive`

```
            __m256i tf = _mm256_load_si256((__m256i *)(tf_ptr + child_id * batch_len + batch_start));
            // check if tf is positive, return -...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `return`

```
            __m256i tf = _mm256_load_si256((__m256i *)(tf_ptr + child_id * batch_len + batch_start));
            // check if tf is positive, return -...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "simd_common_intrin_include.h"
#include <cassert>
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `simd_common_tools`

```

import :simd_common_tools;

```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `store`

```
        }
        // store match_cnt and bm25_score_sum to match_cnt_ptr and bm25_score_sum_ptr
        _mm256_storeu_si256((__m256i *)(match_cnt_ptr ...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## T

### `tf_f`

```
            // bm25_score = bm25_common_score * tf / (tf + p)
            __m256 tf_f = _mm256_cvtepi32_ps(tf);
            __m256 bm25_score = _mm256...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `tf_positive_mask`

```
            // check if tf is positive, return -1 if tf is positive, 0 otherwise
            __m256i tf_positive_mask = _mm256_cmpgt_epi32(tf, _mm256_...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `tf_ptr`

```
                          const f32 *bm25_common_score_ptr,
                          const u32 *tf_ptr,
                          const u32 *doc_len_...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `u32`

```

export void BatchBM25AVX2(const u32 batch_len,
                          const u32 children_num,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `update`

```
            __m256i tf_positive_mask = _mm256_cmpgt_epi32(tf, _mm256_setzero_si256());
            // update match_cnt
            match_cnt = _mm256_...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `void`

```

export void BatchBM25AVX2(const u32 batch_len,
                          const u32 children_num,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


## _

### `_mm256_add_ps`

```
            // p = f1 + f2 * doc_len
            __m256 p = _mm256_add_ps(f1, _mm256_mul_ps(f2, _mm256_cvtepi32_ps(doc_len)));
            // bm25_sco...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_cmpgt_epi32`

```
            // check if tf is positive, return -1 if tf is positive, 0 otherwise
            __m256i tf_positive_mask = _mm256_cmpgt_epi32(tf, _mm256_...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_cvtepi32_ps`

```
            // p = f1 + f2 * doc_len
            __m256 p = _mm256_add_ps(f1, _mm256_mul_ps(f2, _mm256_cvtepi32_ps(doc_len)));
            // bm25_sco...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_div_ps`

```
            __m256 tf_f = _mm256_cvtepi32_ps(tf);
            __m256 bm25_score = _mm256_div_ps(_mm256_mul_ps(bm25_common_score, tf_f), _mm256_add_ps(...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_load_si256`

```
            // load tf
            __m256i tf = _mm256_load_si256((__m256i *)(tf_ptr + child_id * batch_len + batch_start));
            // check if t...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_mul_ps`

```
            // p = f1 + f2 * doc_len
            __m256 p = _mm256_add_ps(f1, _mm256_mul_ps(f2, _mm256_cvtepi32_ps(doc_len)));
            // bm25_sco...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_set1_ps`

```
            // load f1, f2, bm25_common_score
            __m256 f1 = _mm256_set1_ps(f1_ptr[child_id]);
            __m256 f2 = _mm256_set1_ps(f2_ptr[...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_setzero_ps`

```
        __m256i match_cnt = _mm256_setzero_si256();
        __m256 bm25_score_sum = _mm256_setzero_ps();
        for (u32 child_id = 0; child_id < chi...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_setzero_si256`

```
        // init match_cnt and bm25_score_sum
        __m256i match_cnt = _mm256_setzero_si256();
        __m256 bm25_score_sum = _mm256_setzero_ps();
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_storeu_ps`

```
        _mm256_storeu_si256((__m256i *)(match_cnt_ptr + batch_start), match_cnt);
        _mm256_storeu_ps(bm25_score_sum_ptr + batch_start, bm25_scor...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_storeu_si256`

```
        // store match_cnt and bm25_score_sum to match_cnt_ptr and bm25_score_sum_ptr
        _mm256_storeu_si256((__m256i *)(match_cnt_ptr + batch_st...
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)

### `_mm256_sub_epi32`

```
            // update match_cnt
            match_cnt = _mm256_sub_epi32(match_cnt, tf_positive_mask);
            // load doc_len
```

[↑ Back to docs](batch_bm25_simd_funcs_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
