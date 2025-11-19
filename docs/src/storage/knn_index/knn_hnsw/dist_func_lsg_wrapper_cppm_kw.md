# Keywords Index: dist_func_lsg_wrapper.cppm

**Source:** `src/storage/knn_index/knn_hnsw/dist_func_lsg_wrapper.cppm`
**Total Keywords:** 153

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `after`

```

    // Discard LSG Wrapper after compression
    LVQDist ToLVQDistance(size_t dim) && {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `alpha`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `alpha_`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `avg`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `avg_`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `CompressType`

```

export template <typename DataType, typename CompressType, typename LVQCache>
using LVQL2LSGDist = LSGDistWrapper<LVQL2Dist<DataType, CompressType>, ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `class`

```
export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
public:
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `compression`

```

    // Discard LSG Wrapper after compression
    LVQDist ToLVQDistance(size_t dim) && {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `concept`

```
export template <typename Distance>
concept IsLSGDistance = requires { typename Distance::LSG; };

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `const`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `constexpr`

```
    LVQDist ToLVQDistance(size_t dim) && {
        if constexpr (std::is_same_v<typename Dist::This, typename Dist::LVQDist>) {
            return std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## D

### `DataStore`

```

    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kI...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `DataType`

```

export template <typename DataType>
using PlainL2LSGDist = LSGDistWrapper<PlainL2Dist<DataType>, PlainVecStoreMeta<DataType>>;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Discard`

```

    // Discard LSG Wrapper after compression
    LVQDist ToLVQDistance(size_t dim) && {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Dist`

```

export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Distance`

```
    using QueryType = typename VecStoreMeta::QueryType;
    using DistanceType = typename VecStoreMeta::DistanceType;
    using LSG = void;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `DistanceType`

```
    using QueryType = typename VecStoreMeta::QueryType;
    using DistanceType = typename VecStoreMeta::DistanceType;
    using LSG = void;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `data_store`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `default`

```

    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(st...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `dim`

```

    LSGDistWrapper(size_t dim) : dist_(dim) {}

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `dist_`

```

export module infinity_core:dist_func_lsg_wrapper;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `dist_func_cos`

```
import :dist_func_ip;
import :dist_func_cos;
import :hnsw_common;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `dist_func_ip`

```
import :dist_func_l2;
import :dist_func_ip;
import :dist_func_cos;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `dist_func_l2`

```
import :plain_vec_store;
import :dist_func_l2;
import :dist_func_ip;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `dist_func_lsg_wrapper`

```

export module infinity_core:dist_func_lsg_wrapper;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `else`

```
            return std::move(dist_);
        } else {
            return std::move(dist_).ToLVQDistance(dim);
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `exchange`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `export`

```

export module infinity_core:dist_func_lsg_wrapper;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## F

### `f32`

```

static_assert(IsLSGDistance<PlainL2LSGDist<f32>>);

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `float`

```

    void SetLSGParam(float alpha, float *avg) {
        alpha_ = alpha;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `gt1`

```
private:
    DistanceType Inner(DistanceType d, float gt1, float gt2) const {
        float k = std::pow(std::sqrt(gt1 * gt2), alpha_);
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `gt2`

```
private:
    DistanceType Inner(DistanceType d, float gt1, float gt2) const {
        float k = std::pow(std::sqrt(gt1 * gt2), alpha_);
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## H

### `hnsw_common`

```
import :dist_func_cos;
import :hnsw_common;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Inner`

```
        }
        return Inner(d, avg_[v1_i], avg_[v2_i]);
    }
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `IsLSGDistance`

```
export template <typename Distance>
concept IsLSGDistance = requires { typename Distance::LSG; };

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `import`

```

import :plain_vec_store;
import :dist_func_l2;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `infinity`

```

export module infinity_core:dist_func_lsg_wrapper;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:dist_func_lsg_wrapper;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `is_same_v`

```
    LVQDist ToLVQDistance(size_t dim) && {
        if constexpr (std::is_same_v<typename Dist::This, typename Dist::LVQDist>) {
            return std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LSG`

```
export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
public:
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LSGDistWrapper`

```
export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
public:
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQCache`

```

export template <typename DataType, typename CompressType, typename LVQCache>
using LVQL2LSGDist = LSGDistWrapper<LVQL2Dist<DataType, CompressType>, ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQCosDist`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQCosLSGDist = LSGDistWrapper<LVQCosDist<DataType, CompressType>,...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQCosLSGDist`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQCosLSGDist = LSGDistWrapper<LVQCosDist<DataType, CompressType>,...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQDist`

```
    using LSG = void;
    using LVQDist = typename Dist::LVQDist;
    using RabitqDist = typename Dist::RabitqDist;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQIPDist`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQIPLSGDist = LSGDistWrapper<LVQIPDist<DataType, CompressType>, L...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQIPLSGDist`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQIPLSGDist = LSGDistWrapper<LVQIPDist<DataType, CompressType>, L...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQL2Dist`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQL2LSGDist = LSGDistWrapper<LVQL2Dist<DataType, CompressType>, L...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQL2LSGDist`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQL2LSGDist = LSGDistWrapper<LVQL2Dist<DataType, CompressType>, L...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `LVQVecStoreMeta`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQL2LSGDist = LSGDistWrapper<LVQL2Dist<DataType, CompressType>, L...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## M

### `max`

```
        if (k == 0.0) {
            return std::numeric_limits<DistanceType>::max();
        }
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `module`

```

export module infinity_core:dist_func_lsg_wrapper;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `move`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `nullptr`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `numeric_limits`

```
        if (k == 0.0) {
            return std::numeric_limits<DistanceType>::max();
        }
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `operator`

```
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std::move(other.dist_)) {}
    LSGD...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `other`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## P

### `PlainCosDist`

```
export template <typename DataType>
using PlainCosLSGDist = LSGDistWrapper<PlainCosDist<DataType>, PlainVecStoreMeta<DataType>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `PlainCosLSGDist`

```
export template <typename DataType>
using PlainCosLSGDist = LSGDistWrapper<PlainCosDist<DataType>, PlainVecStoreMeta<DataType>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `PlainIPDist`

```
export template <typename DataType>
using PlainIPLSGDist = LSGDistWrapper<PlainIPDist<DataType>, PlainVecStoreMeta<DataType>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `PlainIPLSGDist`

```
export template <typename DataType>
using PlainIPLSGDist = LSGDistWrapper<PlainIPDist<DataType>, PlainVecStoreMeta<DataType>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `PlainL2Dist`

```
export template <typename DataType>
using PlainL2LSGDist = LSGDistWrapper<PlainL2Dist<DataType>, PlainVecStoreMeta<DataType>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `PlainL2LSGDist`

```
export template <typename DataType>
using PlainL2LSGDist = LSGDistWrapper<PlainL2Dist<DataType>, PlainVecStoreMeta<DataType>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `PlainVecStoreMeta`

```
export template <typename DataType>
using PlainL2LSGDist = LSGDistWrapper<PlainL2Dist<DataType>, PlainVecStoreMeta<DataType>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `plain_vec_store`

```

import :plain_vec_store;
import :dist_func_l2;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `pow`

```
    DistanceType Inner(DistanceType d, float gt1, float gt2) const {
        float k = std::pow(std::sqrt(gt1 * gt2), alpha_);
        if (k == 0.0) {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `private`

```

private:
    DistanceType Inner(DistanceType d, float gt1, float gt2) const {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `public`

```
class LSGDistWrapper {
public:
    using QueryType = typename VecStoreMeta::QueryType;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## Q

### `QueryType`

```
public:
    using QueryType = typename VecStoreMeta::QueryType;
    using DistanceType = typename VecStoreMeta::DistanceType;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## R

### `RabitqCosDist`

```
export template <typename DataType>
using RabitqCosLSGDist = LSGDistWrapper<RabitqCosDist<DataType>, RabitqVecStoreMeta<DataType, true>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `RabitqCosLSGDist`

```
export template <typename DataType>
using RabitqCosLSGDist = LSGDistWrapper<RabitqCosDist<DataType>, RabitqVecStoreMeta<DataType, true>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `RabitqDist`

```
    using LVQDist = typename Dist::LVQDist;
    using RabitqDist = typename Dist::RabitqDist;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `RabitqIPDist`

```
export template <typename DataType>
using RabitqIPLSGDist = LSGDistWrapper<RabitqIPDist<DataType>, RabitqVecStoreMeta<DataType, true>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `RabitqIPLSGDist`

```
export template <typename DataType>
using RabitqIPLSGDist = LSGDistWrapper<RabitqIPDist<DataType>, RabitqVecStoreMeta<DataType, true>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `RabitqL2Dist`

```
export template <typename DataType>
using RabitqL2LSGDist = LSGDistWrapper<RabitqL2Dist<DataType>, RabitqVecStoreMeta<DataType, true>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `RabitqL2LSGDist`

```
export template <typename DataType>
using RabitqL2LSGDist = LSGDistWrapper<RabitqL2Dist<DataType>, RabitqVecStoreMeta<DataType, true>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `RabitqVecStoreMeta`

```
export template <typename DataType>
using RabitqL2LSGDist = LSGDistWrapper<RabitqL2Dist<DataType>, RabitqVecStoreMeta<DataType, true>>;

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `requires`

```
export template <typename Distance>
concept IsLSGDistance = requires { typename Distance::LSG; };

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `SetLSGParam`

```

    void SetLSGParam(float alpha, float *avg) {
        alpha_ = alpha;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `size_t`

```

    LSGDistWrapper(size_t dim) : dist_(dim) {}

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `sqrt`

```
    DistanceType Inner(DistanceType d, float gt1, float gt2) const {
        float k = std::pow(std::sqrt(gt1 * gt2), alpha_);
        if (k == 0.0) {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `static_assert`

```

static_assert(IsLSGDistance<PlainL2LSGDist<f32>>);

```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `std`

```
    LSGDistWrapper() = default;
    LSGDistWrapper(LSGDistWrapper &&other) : avg_(std::exchange(other.avg_, nullptr)), alpha_(other.alpha_), dist_(std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## T

### `This`

```
    LVQDist ToLVQDistance(size_t dim) && {
        if constexpr (std::is_same_v<typename Dist::This, typename Dist::LVQDist>) {
            return std...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `ToLVQDistance`

```
    // Discard LSG Wrapper after compression
    LVQDist ToLVQDistance(size_t dim) && {
        if constexpr (std::is_same_v<typename Dist::This, type...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `ToRabitqDistance`

```

    RabitqDist ToRabitqDistance(size_t dim) && {
        if constexpr (std::is_same_v<typename Dist::This, typename Dist::RabitqDist>) {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `template`

```

export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `true`

```
export template <typename DataType, typename CompressType, typename LVQCache>
using LVQL2LSGDist = LSGDistWrapper<LVQL2Dist<DataType, CompressType>, L...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `typename`

```

export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `using`

```
public:
    using QueryType = typename VecStoreMeta::QueryType;
    using DistanceType = typename VecStoreMeta::DistanceType;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## V

### `VecStoreMeta`

```

export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `VertexType`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `v1_i`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `v2_i`

```
    template <typename DataStore>
    DistanceType operator()(const QueryType &v1, VertexType v2_i, const DataStore &data_store, VertexType v1_i = kIn...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `void`

```
    using DistanceType = typename VecStoreMeta::DistanceType;
    using LSG = void;
    using LVQDist = typename Dist::LVQDist;
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `Wrapper`

```
export template <typename Dist, typename VecStoreMeta>
class LSGDistWrapper {
public:
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_lsg_wrapper_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
