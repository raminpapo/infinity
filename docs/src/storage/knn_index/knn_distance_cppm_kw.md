# Keywords Index: knn_distance.cppm

**Source:** `src/storage/knn_index/knn_distance.cppm`
**Total Keywords:** 117

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `algo_type`

```
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_count_(q...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `algo_type_`

```
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_count_(q...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `Begin`

```

    virtual void Begin() = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `Bitmask`

```

    virtual void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id, Bitmask &bitmask) = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `base`

```

    [[nodiscard]] inline u64 TotalBaseCount() const { return total_base_count_; }

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `base_count`

```

    [[nodiscard]] inline u64 TotalBaseCount() const { return total_base_count_; }

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `bitmask`

```

    virtual void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id, Bitmask &bitmask) = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `block_id`

```

    virtual void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `class`

```

export enum class KnnDistanceAlgoType {
    kInvalid,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `const`

```

    [[nodiscard]] inline KnnDistanceAlgoType algo_type() const { return algo_type_; };

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## D

### `DistType`

```

export template <typename DistType>
class KnnDistance : public KnnDistanceBase {
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `default`

```

    virtual ~KnnDistanceBase() = default;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `deprecated_knn_distance`

```

export module infinity_core:deprecated_knn_distance;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `dimension`

```
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `dimension_`

```
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_count_(q...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## E

### `EmbeddingDataType`

```
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `End`

```

    virtual void End() = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `elem_type`

```
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `elem_type_`

```
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_count_(q...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `enum`

```

export enum class KnnDistanceAlgoType {
    kInvalid,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `explicit`

```
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `export`

```

export module infinity_core:deprecated_knn_distance;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## G

### `GetDistanceByIdx`

```

    virtual DistType *GetDistanceByIdx(u64 idx) const = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `GetDistances`

```

    virtual DistType *GetDistances() const = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `GetIDByIdx`

```

    virtual RowID *GetIDByIdx(u64 idx) const = 0;
};
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `GetIDs`

```

    virtual RowID *GetIDs() const = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `idx`

```

    virtual DistType *GetDistanceByIdx(u64 idx) const = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `import`

```

import :roaring_bitmap;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `infinity`

```

export module infinity_core:deprecated_knn_distance;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:deprecated_knn_distance;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline KnnDistanceAlgoType algo_type() const { return algo_type_; };

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](knn_distance_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `KnnDistance`

```

export enum class KnnDistanceAlgoType {
    kInvalid,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `KnnDistanceAlgoType`

```

export enum class KnnDistanceAlgoType {
    kInvalid,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `KnnDistanceBase`

```

export class KnnDistanceBase {
public:
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `knn_expr`

```

import knn_expr;
import internal_types;
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_distance_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `module`

```

export module infinity_core:deprecated_knn_distance;

```

[↑ Back to docs](knn_distance_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline KnnDistanceAlgoType algo_type() const { return algo_type_; };

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `protected`

```

protected:
    u64 query_count_{};
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `public`

```
export class KnnDistanceBase {
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimens...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## Q

### `QueryCount`

```

    [[nodiscard]] inline u64 QueryCount() const { return query_count_; }

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `query_count`

```
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `query_count_`

```
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_count_(q...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## R

### `RowID`

```

    virtual RowID *GetIDs() const = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline KnnDistanceAlgoType algo_type() const { return algo_type_; };

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `roaring_bitmap`

```

import :roaring_bitmap;

```

[↑ Back to docs](knn_distance_cppm_docs.md)


## S

### `Search`

```

    virtual void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `segment_id`

```

    virtual void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## T

### `TopK`

```

    [[nodiscard]] inline u64 TopK() const { return top_k_; }

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `TotalBaseCount`

```

    [[nodiscard]] inline u64 TotalBaseCount() const { return total_base_count_; }

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `template`

```

export template <typename DistType>
class KnnDistance : public KnnDistanceBase {
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `top_k_`

```
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_count_(q...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `topk`

```
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `total_base_count_`

```

    [[nodiscard]] inline u64 TotalBaseCount() const { return total_base_count_; }

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `type`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `typename`

```

export template <typename DistType>
class KnnDistance : public KnnDistanceBase {
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `u16`

```

    virtual void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `u32`

```

    virtual void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `u64`

```
public:
    explicit KnnDistanceBase(KnnDistanceAlgoType type, EmbeddingDataType elem_type, u64 query_count, u64 dimension, u64 topk)
        : query_...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `virtual`

```

    virtual ~KnnDistanceBase() = default;

```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `void`

```

    virtual void Begin() = 0;

```

[↑ Back to docs](knn_distance_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_distance_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_distance_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
