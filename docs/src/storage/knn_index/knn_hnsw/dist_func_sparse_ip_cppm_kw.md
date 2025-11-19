# Keywords Index: dist_func_sparse_ip.cppm

**Source:** `src/storage/knn_index/knn_hnsw/dist_func_sparse_ip.cppm`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `class`

```
export template <typename DataType, typename IdxType>
class SparseIPDist {
public:
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `const`

```
    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return In...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## D

### `DataStore`

```

    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `DataType`

```

export template <typename DataType, typename IdxType>
class SparseIPDist {
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `DistanceType`

```
    using VecStoreMeta = SparseVecStoreMeta<DataType, IdxType>;
    using DistanceType = typename VecStoreMeta::DistanceType;
    using StoreType = ty...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `data_`

```
    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return In...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `data_store`

```
    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return In...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `default`

```
public:
    SparseIPDist() = default;
    SparseIPDist(size_t dim) {}
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `dim`

```
    SparseIPDist() = default;
    SparseIPDist(size_t dim) {}

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `dist_func_sparse_ip`

```

export module infinity_core:dist_func_sparse_ip;

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `export`

```

export module infinity_core:dist_func_sparse_ip;

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## G

### `GetVec`

```
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return Inner(data_store.GetVec(v1_i), data_...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## H

### `hnsw_common`

```
import :sparse_util;
import :hnsw_common;

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## I

### `IdxType`

```

export template <typename DataType, typename IdxType>
class SparseIPDist {
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `Inner`

```
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return Inner(data_store.GetVec(v1_i), data_...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `import`

```

import :sparse_vec_store;
import :sparse_vector_distance;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `indices_`

```
    DistanceType Inner(const StoreType &v1, const StoreType &v2) const {
        return -SparseIPDistance(v1.data_, v1.indices_, v1.nnz_, v2.data_, v2...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `infinity`

```

export module infinity_core:dist_func_sparse_ip;

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:dist_func_sparse_ip;

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `module`

```

export module infinity_core:dist_func_sparse_ip;

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `nnz_`

```
    DistanceType Inner(const StoreType &v1, const StoreType &v2) const {
        return -SparseIPDistance(v1.data_, v1.indices_, v1.nnz_, v2.data_, v2...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `operator`

```
    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return In...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `private`

```

private:
    DistanceType Inner(const StoreType &v1, const StoreType &v2) const {
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `public`

```
class SparseIPDist {
public:
    using VecStoreMeta = SparseVecStoreMeta<DataType, IdxType>;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `return`

```
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return Inner(data_store.GetVec(v1_i), data_...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `SparseIPDist`

```
export template <typename DataType, typename IdxType>
class SparseIPDist {
public:
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `SparseIPDistance`

```
    DistanceType Inner(const StoreType &v1, const StoreType &v2) const {
        return -SparseIPDistance(v1.data_, v1.indices_, v1.nnz_, v2.data_, v2...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `SparseVecStoreMeta`

```
public:
    using VecStoreMeta = SparseVecStoreMeta<DataType, IdxType>;
    using DistanceType = typename VecStoreMeta::DistanceType;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `StoreType`

```
    using DistanceType = typename VecStoreMeta::DistanceType;
    using StoreType = typename VecStoreMeta::StoreType;

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `size_t`

```
    SparseIPDist() = default;
    SparseIPDist(size_t dim) {}

```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `sparse_util`

```
import :sparse_vector_distance;
import :sparse_util;
import :hnsw_common;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `sparse_vec_store`

```

import :sparse_vec_store;
import :sparse_vector_distance;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `sparse_vector_distance`

```
import :sparse_vec_store;
import :sparse_vector_distance;
import :sparse_util;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## T

### `template`

```

export template <typename DataType, typename IdxType>
class SparseIPDist {
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `typename`

```

export template <typename DataType, typename IdxType>
class SparseIPDist {
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `using`

```
public:
    using VecStoreMeta = SparseVecStoreMeta<DataType, IdxType>;
    using DistanceType = typename VecStoreMeta::DistanceType;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## V

### `VecStoreMeta`

```
public:
    using VecStoreMeta = SparseVecStoreMeta<DataType, IdxType>;
    using DistanceType = typename VecStoreMeta::DistanceType;
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `VertexType`

```
    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return In...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `v1_i`

```
    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return In...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `v2_i`

```
    template <typename DataStore>
    DistanceType operator()(VertexType v1_i, VertexType v2_i, const DataStore &data_store) const {
        return In...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dist_func_sparse_ip_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
