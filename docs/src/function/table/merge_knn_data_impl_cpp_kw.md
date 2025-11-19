# Keywords Index: merge_knn_data_impl.cpp

**Source:** `src/function/table/merge_knn_data_impl.cpp`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `auto`

```
        case KnnDistanceType::kHamming: {
            auto merge_knn_max = std::make_shared<MergeKnn<DatType, CompareMax, DistType>>(query_count_, top...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `BaseTableRef`

```
                                           KnnDistanceType knn_distance_type,
                                           std::shared_ptr<BaseTableRef>...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `Begin`

```
            auto merge_knn_max = std::make_shared<MergeKnn<DatType, CompareMax, DistType>>(query_count_, topk_, std::optional<f32>());
            mer...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `base_table_ref`

```
import :merge_knn_data;
import :base_table_ref;
import :infinity_exception;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `break`

```
            MergeKnnFunctionData::InitMergeKnn<f32, f32>(knn_distance_type);
            break;
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `CompareMax`

```
        case KnnDistanceType::kHamming: {
            auto merge_knn_max = std::make_shared<MergeKnn<DatType, CompareMax, DistType>>(query_count_, top...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `CompareMin`

```
        case KnnDistanceType::kInnerProduct: {
            auto merge_knn_min = std::make_shared<MergeKnn<DatType, CompareMin, DistType>>(query_count_...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `case`

```
    switch (elem_type) {
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid element type");
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## D

### `DatType`

```

template <typename DatType, typename DistType>
void MergeKnnFunctionData::InitMergeKnn(KnnDistanceType knn_distance_type) {
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `DistType`

```

template <typename DatType, typename DistType>
void MergeKnnFunctionData::InitMergeKnn(KnnDistanceType knn_distance_type) {
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            RecoverableError(Status::NotSupport("Not implemented"));
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `distance`

```
                                           EmbeddingDataType elem_type,
                                           KnnDistanceType knn_distance_type,
...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
                                           i64 topk,
                                           EmbeddingDataType elem_type,
                         ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `elem_type`

```
                                           i64 topk,
                                           EmbeddingDataType elem_type,
                         ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `elem_type_`

```
                                           std::shared_ptr<BaseTableRef> table_ref)
    : query_count_(query_count), topk_(topk), elem_type_(elem_type...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `element`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid element type");
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## F

### `f32`

```
        case EmbeddingDataType::kElemFloat: {
            MergeKnnFunctionData::InitMergeKnn<f32, f32>(knn_distance_type);
            break;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## H

### `heap_type_`

```
            merge_knn_base_ = std::move(merge_knn_max);
            heap_type_ = MergeKnnHeapType::kMaxHeap;
            break;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `InitMergeKnn`

```
        case EmbeddingDataType::kElemFloat: {
            MergeKnnFunctionData::InitMergeKnn<f32, f32>(knn_distance_type);
            break;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `Invalid`

```
    switch (elem_type) {
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid element type");
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `i64`

```

MergeKnnFunctionData::MergeKnnFunctionData(i64 query_count,
                                           i64 topk,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `implemented`

```
        default: {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `import`

```

import :merge_knn_data;
import :base_table_ref;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:merge_knn_data.impl;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:merge_knn_data.impl;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `infinity_exception`

```
import :base_table_ref;
import :infinity_exception;
import :merge_knn;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import knn_expr;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `KnnDistanceType`

```
                                           EmbeddingDataType elem_type,
                                           KnnDistanceType knn_distance_type,
...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `knn`

```

module infinity_core:merge_knn_data.impl;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `knn_distance_type`

```
                                           EmbeddingDataType elem_type,
                                           KnnDistanceType knn_distance_type,
...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `knn_expr`

```
import internal_types;
import knn_expr;
import statement_common;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `knn_result_handler`

```
import :merge_knn;
import :knn_result_handler;
import :status;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## M

### `MergeKnn`

```

MergeKnnFunctionData::MergeKnnFunctionData(i64 query_count,
                                           i64 topk,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `MergeKnnFunctionData`

```

MergeKnnFunctionData::MergeKnnFunctionData(i64 query_count,
                                           i64 topk,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `MergeKnnHeapType`

```
            merge_knn_base_ = std::move(merge_knn_max);
            heap_type_ = MergeKnnHeapType::kMaxHeap;
            break;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `make_shared`

```
        case KnnDistanceType::kHamming: {
            auto merge_knn_max = std::make_shared<MergeKnn<DatType, CompareMax, DistType>>(query_count_, top...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `merge_knn`

```

module infinity_core:merge_knn_data.impl;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `merge_knn_base_`

```
            merge_knn_max->Begin();
            merge_knn_base_ = std::move(merge_knn_max);
            heap_type_ = MergeKnnHeapType::kMaxHeap;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `merge_knn_data`

```

module infinity_core:merge_knn_data.impl;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `merge_knn_max`

```
        case KnnDistanceType::kHamming: {
            auto merge_knn_max = std::make_shared<MergeKnn<DatType, CompareMax, DistType>>(query_count_, top...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `merge_knn_min`

```
        case KnnDistanceType::kInnerProduct: {
            auto merge_knn_min = std::make_shared<MergeKnn<DatType, CompareMin, DistType>>(query_count_...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `module`

```

module infinity_core:merge_knn_data.impl;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `move`

```
            merge_knn_max->Begin();
            merge_knn_base_ = std::move(merge_knn_max);
            heap_type_ = MergeKnnHeapType::kMaxHeap;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `optional`

```
        case KnnDistanceType::kHamming: {
            auto merge_knn_max = std::make_shared<MergeKnn<DatType, CompareMax, DistType>>(query_count_, top...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## Q

### `query_count`

```

MergeKnnFunctionData::MergeKnnFunctionData(i64 query_count,
                                           i64 topk,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `query_count_`

```
                                           std::shared_ptr<BaseTableRef> table_ref)
    : query_count_(query_count), topk_(topk), elem_type_(elem_type...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        default: {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `Status`

```
        default: {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `shared_ptr`

```
                                           KnnDistanceType knn_distance_type,
                                           std::shared_ptr<BaseTableRef>...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `statement_common`

```
import knn_expr;
import statement_common;

```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `status`

```
import :knn_result_handler;
import :status;
import :logger;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `std`

```
                                           KnnDistanceType knn_distance_type,
                                           std::shared_ptr<BaseTableRef>...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `switch`

```
    : query_count_(query_count), topk_(topk), elem_type_(elem_type), table_ref_(table_ref) {
    switch (elem_type) {
        case EmbeddingDataType::...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## T

### `table_ref`

```
import :merge_knn_data;
import :base_table_ref;
import :infinity_exception;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `table_ref_`

```
                                           std::shared_ptr<BaseTableRef> table_ref)
    : query_count_(query_count), topk_(topk), elem_type_(elem_type...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `template`

```

template <typename DatType, typename DistType>
void MergeKnnFunctionData::InitMergeKnn(KnnDistanceType knn_distance_type) {
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `topk`

```
MergeKnnFunctionData::MergeKnnFunctionData(i64 query_count,
                                           i64 topk,
                                     ...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `topk_`

```
                                           std::shared_ptr<BaseTableRef> table_ref)
    : query_count_(query_count), topk_(topk), elem_type_(elem_type...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `type`

```

import internal_types;
import knn_expr;
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `typename`

```

template <typename DatType, typename DistType>
void MergeKnnFunctionData::InitMergeKnn(KnnDistanceType knn_distance_type) {
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid element type");
        }
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `void`

```
template <typename DatType, typename DistType>
void MergeKnnFunctionData::InitMergeKnn(KnnDistanceType knn_distance_type) {
    switch (knn_distance_t...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_data_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
