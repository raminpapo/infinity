# Keywords Index: search_top_k_sgemm.cppm

**Source:** `src/common/simd/search_top_k_sgemm.cppm`
**Total Keywords:** 168

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `add`

```

                    __m256 distances_0 = _mm256_fmadd_ps(ip_0, mul_minus2, y_norm_0);
                    __m256 distances_1 = _mm256_fmadd_ps(ip_1, ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `auto`

```
    heap.initialize();
    auto square_x = std::make_unique_for_overwrite<f32[]>(nx);
    auto square_y = std::make_unique_for_overwrite<f32[]>(ny);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `block_size_x`

```
                                        bool sort_,
                                        u32 block_size_x = 4096,
                                 ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `block_size_y`

```
                                        u32 block_size_x = 4096,
                                        u32 block_size_y = 1024) {
    if (nx == 0 ||...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `bool`

```
                                        f32 *distances,
                                        bool sort_,
                                        u3...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `CompareMax`

```
    }
    heap_twin_multiple<CompareMax<f32, ID>> heap(nx, k, distances, labels);
    heap.initialize();
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `char`

```

                _mm_prefetch((const char *)ip_line, _MM_HINT_NTA);
                _mm_prefetch((const char *)(ip_line + 8), _MM_HINT_NTA);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `const`

```
                                        u32 nx,
                                        const f32 *x,
                                        u32 ny,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `current_indices_0`

```

                __m256i current_indices_0 = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
                __m256i current_indices_1 = _mm256_setr_epi32(...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `current_indices_1`

```
                __m256i current_indices_0 = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
                __m256i current_indices_1 = _mm256_setr_epi32(8...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## D

### `DistType`

```

export template <typename TypeX, typename TypeY, typename ID, typename DistType>
void search_top_k_simple_with_dis(u32 k, u32 dimension, u32 nx, cons...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `defined`

```

#if defined(__AVX2__)
template <typename ID>
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `dimension`

```
void inner_search_top_k_with_sgemm_avx2(u32 k,
                                        u32 dimension,
                                        u32 nx,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distance`

```
import :mlas_matrix_multiply;
import :vector_distance;
import :heap_twin_operation;
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distance_candidate_0`

```
                    for (u32 jv = 0; jv < 8; ++jv) {
                        f32 distance_candidate_0 = distances_scalar_0[jv];
                      ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distance_candidate_1`

```
                        u32 index_candidate_0 = indices_scalar_0[jv] + y_part_begin;
                        f32 distance_candidate_1 = distances_scal...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distances`

```
                                        ID *labels,
                                        f32 *distances,
                                        bo...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distances_0`

```

                    __m256 distances_0 = _mm256_fmadd_ps(ip_0, mul_minus2, y_norm_0);
                    __m256 distances_1 = _mm256_fmadd_ps(ip_1, ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distances_1`

```
                    __m256 distances_0 = _mm256_fmadd_ps(ip_0, mul_minus2, y_norm_0);
                    __m256 distances_1 = _mm256_fmadd_ps(ip_1, m...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distances_holder`

```
        return;
    std::unique_ptr<f32[]> distances_holder;
    if (distances == nullptr) {
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distances_scalar_0`

```

                    f32 distances_scalar_0[8];
                    f32 distances_scalar_1[8];
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distances_scalar_1`

```
                    f32 distances_scalar_0[8];
                    f32 distances_scalar_1[8];
                    u32 indices_scalar_0[8];
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `export`

```

export module infinity_core:search_top_k_sgemm;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## F

### `f32`

```
                                        u32 nx,
                                        const f32 *x,
                                        u32 ny,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `float`

```
                u32 x_id = i + x_part_begin;
                float *ip_line = x_y_inner_product_buffer.get() + i * y_part_size;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## G

### `get`

```
        distances_holder = std::make_unique_for_overwrite<f32[]>(nx * k);
        distances = distances_holder.get();
    }
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## H

### `heap`

```
import :vector_distance;
import :heap_twin_operation;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `heap_twin_multiple`

```
    }
    heap_twin_multiple<CompareMax<f32, ID>> heap(nx, k, distances, labels);
    heap.initialize();
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `heap_twin_operation`

```
import :vector_distance;
import :heap_twin_operation;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `import`

```

import :knn_result_handler;
import :mlas_matrix_multiply;
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `index_candidate_0`

```
                        f32 distance_candidate_0 = distances_scalar_0[jv];
                        u32 index_candidate_0 = indices_scalar_0[jv] + y_pa...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `index_candidate_1`

```
                        f32 distance_candidate_1 = distances_scalar_1[jv];
                        u32 index_candidate_1 = indices_scalar_1[jv] + y_pa...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `indices_delta`

```
                __m256i current_indices_1 = _mm256_setr_epi32(8, 9, 10, 11, 12, 13, 14, 15);
                const __m256i indices_delta = _mm256_set1...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `indices_scalar_0`

```
                    f32 distances_scalar_1[8];
                    u32 indices_scalar_0[8];
                    u32 indices_scalar_1[8];
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `indices_scalar_1`

```
                    u32 indices_scalar_0[8];
                    u32 indices_scalar_1[8];

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `infinity`

```

export module infinity_core:search_top_k_sgemm;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:search_top_k_sgemm;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `initialize`

```
    heap_twin_multiple<CompareMax<f32, ID>> heap(nx, k, distances, labels);
    heap.initialize();
    auto square_x = std::make_unique_for_overwrite<...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `inner_search_top_k_with_sgemm_avx2`

```
template <typename ID>
void inner_search_top_k_with_sgemm_avx2(u32 k,
                                        u32 dimension,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `inner_search_top_k_with_sgemm_sse2`

```
template <typename ID>
void inner_search_top_k_with_sgemm_sse2(u32 k,
                                        u32 dimension,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `ip_0`

```

                    const __m256 ip_0 = _mm256_loadu_ps(ip_line + 0);
                    const __m256 ip_1 = _mm256_loadu_ps(ip_line + 8);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `ip_1`

```
                    const __m256 ip_0 = _mm256_loadu_ps(ip_line + 0);
                    const __m256 ip_1 = _mm256_loadu_ps(ip_line + 8);

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `ip_line`

```
                u32 x_id = i + x_part_begin;
                float *ip_line = x_y_inner_product_buffer.get() + i * y_part_size;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## J

### `j_id`

```
                for (; j < (y_part_size / 16) * 16; j += 16, ip_line += 16) {
                    u32 j_id = j + y_part_begin;
                    _mm...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `knn_result_handler`

```

import :knn_result_handler;
import :mlas_matrix_multiply;
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## L

### `L2Distance`

```
            const DistType *y_j = y + j * dimension;
            DistType distance = L2Distance<DistType>(x_i, y_j, dimension);
            heap.add(i...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `L2NormsSquares`

```
    auto x_y_inner_product_buffer = std::make_unique_for_overwrite<f32[]>(block_size_x * block_size_y);
    L2NormsSquares(square_x.get(), x, dimensio...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `labels`

```
                                        const f32 *y,
                                        ID *labels,
                                        f32 ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## M

### `make_unique_for_overwrite`

```
    if (distances == nullptr) {
        distances_holder = std::make_unique_for_overwrite<f32[]>(nx * k);
        distances = distances_holder.get();
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `min`

```
    for (u32 x_part_begin = 0; x_part_begin < nx; x_part_begin += block_size_x) {
        u32 x_part_end = std::min(nx, x_part_begin + block_size_x);
...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `mlas_matrix_multiply`

```
import :knn_result_handler;
import :mlas_matrix_multiply;
import :vector_distance;
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `mul_minus2`

```
                const __m256 x_norm = _mm256_set1_ps(square_x[x_id]);
                const __m256 mul_minus2 = _mm256_set1_ps(-2);

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `nullptr`

```
    std::unique_ptr<f32[]> distances_holder;
    if (distances == nullptr) {
        distances_holder = std::make_unique_for_overwrite<f32[]>(nx * k);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `return`

```
    if (nx == 0 || ny == 0)
        return;
    std::unique_ptr<f32[]> distances_holder;
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `search_top_k_sgemm`

```

export module infinity_core:search_top_k_sgemm;

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `search_top_k_simple_with_dis`

```
export template <typename TypeX, typename TypeY, typename ID, typename DistType>
void search_top_k_simple_with_dis(u32 k, u32 dimension, u32 nx, const...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `search_top_k_with_sgemm_avx2`

```
template <typename ID>
void inner_search_top_k_with_sgemm_avx2(u32 k,
                                        u32 dimension,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `search_top_k_with_sgemm_sse2`

```
template <typename ID>
void inner_search_top_k_with_sgemm_sse2(u32 k,
                                        u32 dimension,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "simd_common_intrin_include.h"

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `sort`

```
                                        f32 *distances,
                                        bool sort_,
                                        u3...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `sort_`

```
                                        f32 *distances,
                                        bool sort_,
                                        u3...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `square_x`

```
    heap.initialize();
    auto square_x = std::make_unique_for_overwrite<f32[]>(nx);
    auto square_y = std::make_unique_for_overwrite<f32[]>(ny);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `square_y`

```
    auto square_x = std::make_unique_for_overwrite<f32[]>(nx);
    auto square_y = std::make_unique_for_overwrite<f32[]>(ny);
    auto x_y_inner_produ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `std`

```
        return;
    std::unique_ptr<f32[]> distances_holder;
    if (distances == nullptr) {
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## T

### `TypeX`

```

export template <typename TypeX, typename TypeY, typename ID, typename DistType>
void search_top_k_simple_with_dis(u32 k, u32 dimension, u32 nx, cons...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `TypeY`

```

export template <typename TypeX, typename TypeY, typename ID, typename DistType>
void search_top_k_simple_with_dis(u32 k, u32 dimension, u32 nx, cons...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `template`

```
#if defined(__AVX2__)
template <typename ID>
void inner_search_top_k_with_sgemm_avx2(u32 k,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `typename`

```
#if defined(__AVX2__)
template <typename ID>
void inner_search_top_k_with_sgemm_avx2(u32 k,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `u32`

```
template <typename ID>
void inner_search_top_k_with_sgemm_avx2(u32 k,
                                        u32 dimension,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `unique_ptr`

```
        return;
    std::unique_ptr<f32[]> distances_holder;
    if (distances == nullptr) {
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `vector_distance`

```
import :mlas_matrix_multiply;
import :vector_distance;
import :heap_twin_operation;
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `void`

```
template <typename ID>
void inner_search_top_k_with_sgemm_avx2(u32 k,
                                        u32 dimension,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## X

### `x_i`

```
            for (u32 i = 0; i < x_part_size; ++i) {
                u32 x_id = i + x_part_begin;
                float *ip_line = x_y_inner_product_bu...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `x_id`

```
            for (u32 i = 0; i < x_part_size; ++i) {
                u32 x_id = i + x_part_begin;
                float *ip_line = x_y_inner_product_bu...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `x_norm`

```

                const __m256 x_norm = _mm256_set1_ps(square_x[x_id]);
                const __m256 mul_minus2 = _mm256_set1_ps(-2);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `x_part_begin`

```
    L2NormsSquares(square_y.get(), y, dimension, ny);
    for (u32 x_part_begin = 0; x_part_begin < nx; x_part_begin += block_size_x) {
        u32 x_...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `x_part_end`

```
    for (u32 x_part_begin = 0; x_part_begin < nx; x_part_begin += block_size_x) {
        u32 x_part_end = std::min(nx, x_part_begin + block_size_x);
...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `x_part_size`

```
            u32 y_part_end = std::min(ny, y_part_begin + block_size_y);
            u32 x_part_size = x_part_end - x_part_begin;
            u32 y_par...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `x_y_inner_product_buffer`

```
    auto square_y = std::make_unique_for_overwrite<f32[]>(ny);
    auto x_y_inner_product_buffer = std::make_unique_for_overwrite<f32[]>(block_size_x ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `y_j`

```
        for (u32 j = 0; j < ny; j++) {
            const DistType *y_j = y + j * dimension;
            DistType distance = L2Distance<DistType>(x_i, ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `y_norm_0`

```

                    const __m256 y_norm_0 = _mm256_loadu_ps(square_y.get() + j_id + 0);
                    const __m256 y_norm_1 = _mm256_loadu_ps(s...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `y_norm_1`

```
                    const __m256 y_norm_0 = _mm256_loadu_ps(square_y.get() + j_id + 0);
                    const __m256 y_norm_1 = _mm256_loadu_ps(sq...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `y_part_begin`

```
        u32 x_part_end = std::min(nx, x_part_begin + block_size_x);
        for (u32 y_part_begin = 0; y_part_begin < ny; y_part_begin += block_size_y...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `y_part_end`

```
        for (u32 y_part_begin = 0; y_part_begin < ny; y_part_begin += block_size_y) {
            u32 y_part_end = std::min(ny, y_part_begin + block_s...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `y_part_size`

```
            u32 x_part_size = x_part_end - x_part_begin;
            u32 y_part_size = y_part_end - y_part_begin;
            matrixA_multiply_transpo...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


## _

### `__m128`

```

                const __m128 x_norm = _mm_set1_ps(square_x[x_id]);
                const __m128 mul_minus2 = _mm_set1_ps(-2);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `__m128i`

```

                __m128i current_indices_0 = _mm_setr_epi32(0, 1, 2, 3);
                __m128i current_indices_1 = _mm_setr_epi32(4, 5, 6, 7);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `__m256`

```

                const __m256 x_norm = _mm256_set1_ps(square_x[x_id]);
                const __m256 mul_minus2 = _mm256_set1_ps(-2);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `__m256i`

```

                __m256i current_indices_0 = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
                __m256i current_indices_1 = _mm256_setr_epi32(...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_add_epi32`

```
                    _mm256_storeu_si256((__m256i *)(indices_scalar_0), current_indices_0);
                    current_indices_0 = _mm256_add_epi32(cu...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_add_ps`

```

                    _mm256_storeu_ps(distances_scalar_0, _mm256_add_ps(distances_0, x_norm));
                    _mm256_storeu_si256((__m256i *)(ind...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_fmadd_ps`

```

                    __m256 distances_0 = _mm256_fmadd_ps(ip_0, mul_minus2, y_norm_0);
                    __m256 distances_1 = _mm256_fmadd_ps(ip_1, ...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_loadu_ps`

```

                    const __m256 y_norm_0 = _mm256_loadu_ps(square_y.get() + j_id + 0);
                    const __m256 y_norm_1 = _mm256_loadu_ps(s...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_set1_epi32`

```
                __m256i current_indices_1 = _mm256_setr_epi32(8, 9, 10, 11, 12, 13, 14, 15);
                const __m256i indices_delta = _mm256_set1...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_set1_ps`

```

                const __m256 x_norm = _mm256_set1_ps(square_x[x_id]);
                const __m256 mul_minus2 = _mm256_set1_ps(-2);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_setr_epi32`

```

                __m256i current_indices_0 = _mm256_setr_epi32(0, 1, 2, 3, 4, 5, 6, 7);
                __m256i current_indices_1 = _mm256_setr_epi32(...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_storeu_ps`

```

                    _mm256_storeu_ps(distances_scalar_0, _mm256_add_ps(distances_0, x_norm));
                    _mm256_storeu_si256((__m256i *)(ind...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm256_storeu_si256`

```
                    _mm256_storeu_ps(distances_scalar_0, _mm256_add_ps(distances_0, x_norm));
                    _mm256_storeu_si256((__m256i *)(indi...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_add_epi32`

```
                    _mm_storeu_si128((__m128i *)(indices_scalar_0), current_indices_0);
                    current_indices_0 = _mm_add_epi32(current_...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_add_ps`

```

                    _mm_storeu_ps(distances_scalar_0, _mm_add_ps(distances_0, x_norm));
                    _mm_storeu_si128((__m128i *)(indices_scal...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_fmadd_ps`

```

                    __m128 distances_0 = _mm_fmadd_ps(ip_0, mul_minus2, y_norm_0);
                    __m128 distances_1 = _mm_fmadd_ps(ip_1, mul_mi...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_loadu_ps`

```

                    const __m128 y_norm_0 = _mm_loadu_ps(square_y.get() + j_id + 0);
                    const __m128 y_norm_1 = _mm_loadu_ps(square_...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_prefetch`

```

                _mm_prefetch(ip_line, _MM_HINT_NTA);
                _mm_prefetch(ip_line + 16, _MM_HINT_NTA);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_set1_epi32`

```
                __m128i current_indices_1 = _mm_setr_epi32(4, 5, 6, 7);
                const __m128i indices_delta = _mm_set1_epi32(8);

```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_set1_ps`

```

                const __m128 x_norm = _mm_set1_ps(square_x[x_id]);
                const __m128 mul_minus2 = _mm_set1_ps(-2);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_setr_epi32`

```

                __m128i current_indices_0 = _mm_setr_epi32(0, 1, 2, 3);
                __m128i current_indices_1 = _mm_setr_epi32(4, 5, 6, 7);
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_storeu_ps`

```

                    _mm_storeu_ps(distances_scalar_0, _mm_add_ps(distances_0, x_norm));
                    _mm_storeu_si128((__m128i *)(indices_scal...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)

### `_mm_storeu_si128`

```
                    _mm_storeu_ps(distances_scalar_0, _mm_add_ps(distances_0, x_norm));
                    _mm_storeu_si128((__m128i *)(indices_scala...
```

[↑ Back to docs](search_top_k_sgemm_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
