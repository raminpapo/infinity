# Keywords Index: vec_store_type.cppm

**Source:** `src/storage/knn_index/knn_hnsw/data_store/vec_store_type.cppm`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `bool`

```

export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `CompressT`

```

export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `CompressType`

```
    using DataType = DataT;
    using CompressType = void;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `class`

```
export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `conditional_t`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainCosLSGDist<DataType>, PlainCosDist<DataType>>;...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `const`

```
    using Inner = PlainVecStoreInner<DataType, OwnMem>;
    using QueryVecType = const DataType *;
    using StoreType = typename Meta<true>::StoreTyp...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `constexpr`

```

    static constexpr bool HasOptimize = false;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## D

### `DataT`

```

export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `DataType`

```
class PlainCosVecStoreType {
    // friend infinity::DataType;
public:
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `Distance`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainCosLSGDist<DataType>, PlainCosDist<DataType>>;...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `dist_func_cos`

```
import :rabitq_vec_store;
import :dist_func_cos;
import :dist_func_l2;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `dist_func_ip`

```
import :dist_func_l2;
import :dist_func_ip;
import :dist_func_sparse_ip;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `dist_func_l2`

```
import :dist_func_cos;
import :dist_func_l2;
import :dist_func_ip;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `dist_func_lsg_wrapper`

```
import :sparse_util;
import :dist_func_lsg_wrapper;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `dist_func_sparse_ip`

```
import :dist_func_ip;
import :dist_func_sparse_ip;
import :sparse_util;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `export`

```

export module infinity_core:vec_store_type;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## F

### `false`

```

export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `friend`

```
class PlainCosVecStoreType {
    // friend infinity::DataType;
public:
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## H

### `HasOptimize`

```

    static constexpr bool HasOptimize = false;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `IndexT`

```

export template <typename DataT, typename IndexT>
class SparseIPVecStoreType {
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `Inner`

```
    template <bool OwnMem>
    using Inner = PlainVecStoreInner<DataType, OwnMem>;
    using QueryVecType = const DataType *;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `import`

```

import :plain_vec_store;
import :sparse_vec_store;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `infinity`

```

export module infinity_core:vec_store_type;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:vec_store_type;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LSG`

```

export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQCacheType`

```
    using CompressType = CompressT;
    using LVQCacheType = LVQCosCache<DataType, CompressType>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQCosCache`

```
    using CompressType = CompressT;
    using LVQCacheType = LVQCosCache<DataType, CompressType>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQCosDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, LVQCosLSGDist<DataType, CompressType, LVQCacheType>, ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQCosLSGDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, LVQCosLSGDist<DataType, CompressType, LVQCacheType>, ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQCosVecStoreType`

```
export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQIPCache`

```
    using CompressType = CompressT;
    using LVQCacheType = LVQIPCache<DataType, CompressType>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQIPDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, LVQIPLSGDist<DataType, CompressType, LVQCacheType>, L...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQIPLSGDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, LVQIPLSGDist<DataType, CompressType, LVQCacheType>, L...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQIPVecStoreType`

```
export template <typename DataT, typename CompressT, bool LSG = false>
class LVQIPVecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQL2Cache`

```
    using CompressType = CompressT;
    using LVQCacheType = LVQL2Cache<DataType, CompressType>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQL2Dist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, LVQL2LSGDist<DataType, CompressType, LVQCacheType>, L...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQL2LSGDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, LVQL2LSGDist<DataType, CompressType, LVQCacheType>, L...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQL2VecStoreType`

```
export template <typename DataT, typename CompressT, bool LSG = false>
class LVQL2VecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQVecStoreInner`

```
    template <bool OwnMem>
    using Inner = LVQVecStoreInner<DataType, CompressType, LVQCacheType, OwnMem>;
    using QueryVecType = const DataType *...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQVecStoreMeta`

```
    template <bool OwnMem>
    using Meta = LVQVecStoreMeta<DataType, CompressType, LVQCacheType, OwnMem>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `LVQVecStoreMetaType`

```
    using QueryVecType = const DataType *;
    using MetaType = LVQVecStoreMetaType<DataType, CompressType, LVQCacheType>;
    using StoreType = typen...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `lvq_vec_store`

```
import :sparse_vec_store;
import :lvq_vec_store;
import :rabitq_vec_store;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## M

### `Meta`

```
    template <bool OwnMem>
    using Meta = PlainVecStoreMeta<DataType>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `MetaType`

```
    using QueryVecType = const DataType *;
    using MetaType = LVQVecStoreMetaType<DataType, CompressType, LVQCacheType>;
    using StoreType = typen...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `module`

```

export module infinity_core:vec_store_type;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## O

### `OwnMem`

```
    using CompressType = void;
    template <bool OwnMem>
    using Meta = PlainVecStoreMeta<DataType>;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## P

### `PlainCosDist`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainCosLSGDist<DataType>, PlainCosDist<DataType>>;...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainCosLSGDist`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainCosLSGDist<DataType>, PlainCosDist<DataType>>;...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainCosVecStoreType`

```
export template <typename DataT, bool LSG = false>
class PlainCosVecStoreType {
    // friend infinity::DataType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainIPDist`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainIPLSGDist<DataType>, PlainIPDist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainIPLSGDist`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainIPLSGDist<DataType>, PlainIPDist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainIPVecStoreType`

```
export template <typename DataT, bool LSG = false>
class PlainIPVecStoreType {
public:
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainL2Dist`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainL2LSGDist<DataType>, PlainL2Dist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainL2LSGDist`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainL2LSGDist<DataType>, PlainL2Dist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainL2VecStoreType`

```
export template <typename DataT, bool LSG = false>
class PlainL2VecStoreType {
public:
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainVecStoreInner`

```
    template <bool OwnMem>
    using Inner = PlainVecStoreInner<DataType, OwnMem>;
    using QueryVecType = const DataType *;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `PlainVecStoreMeta`

```
    template <bool OwnMem>
    using Meta = PlainVecStoreMeta<DataType>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `plain_vec_store`

```

import :plain_vec_store;
import :sparse_vec_store;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `public`

```
    // friend infinity::DataType;
public:
    using DataType = DataT;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## Q

### `QueryType`

```
    using StoreType = typename Meta<true>::StoreType;
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LS...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `QueryVecType`

```
    using Inner = PlainVecStoreInner<DataType, OwnMem>;
    using QueryVecType = const DataType *;
    using StoreType = typename Meta<true>::StoreTyp...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## R

### `RabitqCosDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, RabitqCosLSGDist<DataType>, RabitqCosDist<DataType>>;...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqCosLSGDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, RabitqCosLSGDist<DataType>, RabitqCosDist<DataType>>;...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqCosVecStoreType`

```
export template <typename DataT, bool LSG = false>
class RabitqCosVecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqIPDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, RabitqIPLSGDist<DataType>, RabitqIPDist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqIPLSGDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, RabitqIPLSGDist<DataType>, RabitqIPDist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqIPVecStoreType`

```
export template <typename DataT, bool LSG = false>
class RabitqIPVecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqL2Dist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, RabitqL2LSGDist<DataType>, RabitqL2Dist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqL2LSGDist`

```
    using QueryType = typename MetaType::QueryType;
    using Distance = std::conditional_t<LSG, RabitqL2LSGDist<DataType>, RabitqL2Dist<DataType>>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqL2VecStoreType`

```
export template <typename DataT, bool LSG = false>
class RabitqL2VecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqVecStoreInner`

```
    template <bool OwnMem>
    using Inner = RabitqVecStoreInner<DataType, OwnMem>;
    using QueryVecType = const DataType *;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqVecStoreMeta`

```
    template <bool OwnMem>
    using Meta = RabitqVecStoreMeta<DataType, OwnMem>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `RabitqVecStoreMetaType`

```
    using QueryVecType = const DataType *;
    using MetaType = RabitqVecStoreMetaType<DataType>;
    using StoreType = typename MetaType::StoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `rabitq_vec_store`

```
import :lvq_vec_store;
import :rabitq_vec_store;
import :dist_func_cos;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `return`

```
    static constexpr LVQCosVecStoreType<DataType, CompressType> ToLVQ() {
        return {};
    }
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `SparseIPDist`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = SparseIPDist<DataT, IndexT>;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `SparseIPVecStoreType`

```
export template <typename DataT, typename IndexT>
class SparseIPVecStoreType {
public:
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `SparseVecRef`

```
    using Inner = SparseVecStoreInner<DataT, IndexT>;
    using QueryVecType = SparseVecRef<DataT, IndexT>;
    using StoreType = typename Meta<true>:...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `SparseVecStoreInner`

```
    template <bool OwnMem>
    using Inner = SparseVecStoreInner<DataT, IndexT>;
    using QueryVecType = SparseVecRef<DataT, IndexT>;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `SparseVecStoreMeta`

```
    template <bool OwnMem>
    using Meta = SparseVecStoreMeta<DataT, IndexT>;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `StoreType`

```
export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `sparse_util`

```
import :dist_func_sparse_ip;
import :sparse_util;
import :dist_func_lsg_wrapper;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `sparse_vec_store`

```
import :plain_vec_store;
import :sparse_vec_store;
import :lvq_vec_store;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `static`

```

    static constexpr bool HasOptimize = false;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `std`

```
    using QueryType = typename Meta<true>::QueryType;
    using Distance = std::conditional_t<LSG, PlainCosLSGDist<DataType>, PlainCosDist<DataType>>;...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## T

### `This`

```
public:
    using This = SparseIPVecStoreType<DataT, IndexT>;
    using DataType = DataT;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `ToLVQ`

```
    template <typename CompressType>
    static constexpr LVQCosVecStoreType<DataType, CompressType> ToLVQ() {
        return {};
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `ToRabitq`

```

    static constexpr RabitqCosVecStoreType<DataType> ToRabitq() { return {}; }
};
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `template`

```

export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `true`

```
    using QueryVecType = const DataType *;
    using StoreType = typename Meta<true>::StoreType;
    using QueryType = typename Meta<true>::QueryType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `typename`

```

export template <typename DataT, typename CompressT, bool LSG = false>
class LVQCosVecStoreType;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `using`

```
public:
    using DataType = DataT;
    using CompressType = void;
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `vec_store_type`

```

export module infinity_core:vec_store_type;

```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `void`

```
    using DataType = DataT;
    using CompressType = void;
    template <bool OwnMem>
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vec_store_type_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vec_store_type_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
