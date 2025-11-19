# Keywords Index: merge_knn_data.cppm

**Source:** `src/function/table/merge_knn_data.cppm`
**Total Keywords:** 99

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `BaseTableRef`

```
                                  KnnDistanceType knn_distance_type,
                                  std::shared_ptr<BaseTableRef> table_ref);

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `base_table_ref`

```
import :table_function_data;
import :base_table_ref;
import :merge_knn;
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `class`

```

export enum class MergeKnnHeapType {
    kMaxHeap,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## D

### `DatType`

```
private:
    template <typename DatType, typename DistType>
    void InitMergeKnn(KnnDistanceType knn_distance_type);
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `DistType`

```
private:
    template <typename DatType, typename DistType>
    void InitMergeKnn(KnnDistanceType knn_distance_type);
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## E

### `EmbeddingDataType`

```
                                  i64 topk,
                                  EmbeddingDataType elem_type,
                                  KnnDistan...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `elem_type`

```
                                  i64 topk,
                                  EmbeddingDataType elem_type,
                                  KnnDistan...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `elem_type_`

```
    i64 topk_{};
    EmbeddingDataType elem_type_{EmbeddingDataType::kElemInvalid};
    MergeKnnHeapType heap_type_{MergeKnnHeapType::kInvalid};
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `enum`

```

export enum class MergeKnnHeapType {
    kMaxHeap,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `explicit`

```
public:
    explicit MergeKnnFunctionData(i64 query_count,
                                  i64 topk,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `export`

```

export module infinity_core:merge_knn_data;

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## H

### `heap_type_`

```
    EmbeddingDataType elem_type_{EmbeddingDataType::kElemInvalid};
    MergeKnnHeapType heap_type_{MergeKnnHeapType::kInvalid};
    std::shared_ptr<Ba...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `InitMergeKnn`

```
    template <typename DatType, typename DistType>
    void InitMergeKnn(KnnDistanceType knn_distance_type);

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `i64`

```
public:
    explicit MergeKnnFunctionData(i64 query_count,
                                  i64 topk,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `import`

```

import :table_function_data;
import :base_table_ref;
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:merge_knn_data;

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:merge_knn_data;

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `KnnDistanceType`

```
                                  EmbeddingDataType elem_type,
                                  KnnDistanceType knn_distance_type,
                  ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `knn_distance_type`

```
                                  EmbeddingDataType elem_type,
                                  KnnDistanceType knn_distance_type,
                  ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `knn_expr`

```

import knn_expr;
import internal_types;
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## M

### `MergeKnnBase`

```

    std::shared_ptr<MergeKnnBase> merge_knn_base_{};
};
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `MergeKnnFunctionData`

```

export class MergeKnnFunctionData : public TableFunctionData {

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `MergeKnnHeapType`

```

export enum class MergeKnnHeapType {
    kMaxHeap,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `merge_knn`

```

export module infinity_core:merge_knn_data;

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `merge_knn_base_`

```

    std::shared_ptr<MergeKnnBase> merge_knn_base_{};
};
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `merge_knn_data`

```

export module infinity_core:merge_knn_data;

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `module`

```

export module infinity_core:merge_knn_data;

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `private`

```

private:
    template <typename DatType, typename DistType>
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `public`

```

export class MergeKnnFunctionData : public TableFunctionData {

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## Q

### `query_count`

```
public:
    explicit MergeKnnFunctionData(i64 query_count,
                                  i64 topk,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `query_count_`

```
public:
    i64 query_count_{};
    i64 topk_{};
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `shared_ptr`

```
                                  KnnDistanceType knn_distance_type,
                                  std::shared_ptr<BaseTableRef> table_ref);

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `std`

```
                                  KnnDistanceType knn_distance_type,
                                  std::shared_ptr<BaseTableRef> table_ref);

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## T

### `TableFunctionData`

```

export class MergeKnnFunctionData : public TableFunctionData {

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `table_function_data`

```

import :table_function_data;
import :base_table_ref;
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `table_ref`

```
import :table_function_data;
import :base_table_ref;
import :merge_knn;
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `table_ref_`

```
    MergeKnnHeapType heap_type_{MergeKnnHeapType::kInvalid};
    std::shared_ptr<BaseTableRef> table_ref_{};

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `template`

```
private:
    template <typename DatType, typename DistType>
    void InitMergeKnn(KnnDistanceType knn_distance_type);
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `topk`

```
    explicit MergeKnnFunctionData(i64 query_count,
                                  i64 topk,
                                  EmbeddingDataType ele...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `topk_`

```
    i64 query_count_{};
    i64 topk_{};
    EmbeddingDataType elem_type_{EmbeddingDataType::kElemInvalid};
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `typename`

```
private:
    template <typename DatType, typename DistType>
    void InitMergeKnn(KnnDistanceType knn_distance_type);
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `void`

```
    template <typename DatType, typename DistType>
    void InitMergeKnn(KnnDistanceType knn_distance_type);

```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
