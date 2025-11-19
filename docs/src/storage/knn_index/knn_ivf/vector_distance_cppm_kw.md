# Keywords Index: vector_distance.cppm

**Source:** `src/storage/knn_index/knn_ivf/vector_distance.cppm`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `auto`

```
        for (u32 i = 0; i < dimension; ++i) {
            auto diff = static_cast<DiffType>(vector1[i] - vector2[i]);
            distance += diff * d...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `CntType`

```

export template <typename DiffType, typename ElemType, typename DimType = u32, typename CntType = u32>
void L2NormsSquares(DiffType *__restrict outpu...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `CosineDistance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType CosineDistance(const ElemType1 *vector1, ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `CosineDistance_func_ptr_`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().CosineDistance_func_ptr_(vect...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `const`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const ElemType1 *vector1, cons...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `constexpr`

```
DiffType L2Distance(const ElemType1 *vector1, const ElemType2 *vector2, const DimType dimension) {
    if constexpr (std::is_same_v<ElemType1, f32> &&...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `count`

```
export template <typename DiffType, typename ElemType, typename DimType = u32, typename CntType = u32>
void L2NormsSquares(DiffType *__restrict output...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## D

### `DiffType`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `DimType`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `diff`

```
        for (u32 i = 0; i < dimension; ++i) {
            auto diff = static_cast<DiffType>(vector1[i] - vector2[i]);
            distance += diff * d...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `dimension`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const ElemType1 *vector1, cons...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `distance`

```

export module infinity_core:vector_distance;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `dot_product`

```
    } else {
        DiffType dot_product{};
        DiffType norm1{};
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## E

### `ElemType`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `ElemType1`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `ElemType2`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `else`

```
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1, vector2, static_cast<size_t>(dimension));
    } else {
        DiffType distance{};
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `export`

```

export module infinity_core:vector_distance;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## F

### `f32`

```
DiffType L2Distance(const ElemType1 *vector1, const ElemType2 *vector2, const DimType dimension) {
    if constexpr (std::is_same_v<ElemType1, f32> &&...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## G

### `GetSIMD_FUNCTIONS`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## I

### `IPDistance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType IPDistance(const ElemType1 *vector1, cons...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `IPDistance_func_ptr_`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().IPDistance_func_ptr_(vector1,...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `import`

```

import :simd_functions;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `infinity`

```

export module infinity_core:vector_distance;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:vector_distance;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `is_same_v`

```
DiffType L2Distance(const ElemType1 *vector1, const ElemType2 *vector2, const DimType dimension) {
    if constexpr (std::is_same_v<ElemType1, f32> &&...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## L

### `L2Distance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const ElemType1 *vector1, cons...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `L2Distance_func_ptr_`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `L2NormSquare`

```
export template <typename DiffType, typename ElemType, typename DimType = u32>
DiffType L2NormSquare(const ElemType *vector, const DimType dimension) ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `L2NormsSquares`

```
export template <typename DiffType, typename ElemType, typename DimType = u32, typename CntType = u32>
void L2NormsSquares(DiffType *__restrict output...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](vector_distance_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `module`

```

export module infinity_core:vector_distance;

```

[↑ Back to docs](vector_distance_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `norm1`

```
        DiffType dot_product{};
        DiffType norm1{};
        DiffType norm2{};
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `norm2`

```
        DiffType norm1{};
        DiffType norm2{};
        for (u32 i = 0; i < dimension; ++i) {
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `output`

```
export template <typename DiffType, typename ElemType, typename DimType = u32, typename CntType = u32>
void L2NormsSquares(DiffType *__restrict output...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `return`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `simd_functions`

```

import :simd_functions;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `size_t`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `sqrt`

```
        }
        return dot_product != 0 ? dot_product / sqrt(norm1 * norm2) : 0;
    }
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `static_cast`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](vector_distance_cppm_docs.md)


## T

### `template`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `typename`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `u32`

```
namespace infinity {
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const Ele...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `vector`

```

export module infinity_core:vector_distance;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `vector1`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const ElemType1 *vector1, cons...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `vector2`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType L2Distance(const ElemType1 *vector1, cons...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `vector_distance`

```

export module infinity_core:vector_distance;

```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `vectors`

```
export template <typename DiffType, typename ElemType, typename DimType = u32, typename CntType = u32>
void L2NormsSquares(DiffType *__restrict output...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `void`

```
export template <typename DiffType, typename ElemType, typename DimType = u32, typename CntType = u32>
void L2NormsSquares(DiffType *__restrict output...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_distance_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_distance_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
