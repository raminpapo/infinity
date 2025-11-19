# Keywords Index: merge_knn_impl.cpp

**Source:** `src/storage/knn_index/merge_knn_impl.cpp`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `auto`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `Begin`

```
                                                                                           knn_threshold);
            ret->Begin();
            retur...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `CompareMax`

```
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ret = std::make_unique<MergeKnn<QueryDataT...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `CompareMin`

```
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ret = std::make_unique<MergeKnn<QueryDataT...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `case`

```
    switch (knn_scan_shared_data->knn_distance_type_) {
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid Knn distance...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `const`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## D

### `DistDataType`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `default`

```
            return InitMergeKnn<u8, f32>(knn_scan_shared_data);
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Query ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `distance`

```
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    switch (knn_scan_shared_data->knn_distance_type_) {
        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    switch (knn_scan_shared_data->query_elem_type_) {
        case EmbeddingDataType::kElemFloat:
            return InitMergeKnn<f32, f32>(knn_scan_s...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                                           ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `EmbeddingType`

```
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                                           ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `embedding_type`

```
import third_party;
import embedding_type;
import statement_common;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## F

### `f32`

```
        case EmbeddingDataType::kElemFloat:
            return InitMergeKnn<f32, f32>(knn_scan_shared_data);
        case EmbeddingDataType::kElemUInt...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `fmt`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `format`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## G

### `GetKnnThreshold`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `InitMergeKnn`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    swi...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `InitParameter`

```

std::optional<f32> GetKnnThreshold(const std::vector<InitParameter> &opt_params) {
    std::optional<f32> knn_threshold;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `Invalid`

```
    switch (knn_scan_shared_data->knn_distance_type_) {
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid Knn distance...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `import`

```

import :merge_knn;
import :knn_scan_data;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:merge_knn.impl;

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:merge_knn.impl;

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `Knn`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    swi...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `KnnDistanceType`

```
    switch (knn_scan_shared_data->knn_distance_type_) {
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid Knn distance...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `KnnScanSharedData`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    swi...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `knn_distance_type_`

```
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    switch (knn_scan_shared_data->knn_distance_type_) {
        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `knn_expr`

```

import knn_expr;
import third_party;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `knn_scan_data`

```
import :merge_knn;
import :knn_scan_data;
import :status;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `knn_scan_shared_data`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    swi...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `knn_threshold`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## M

### `Make`

```

std::unique_ptr<MergeKnnBase> MergeKnnBase::Make(KnnScanSharedData *knn_scan_shared_data) {
    switch (knn_scan_shared_data->query_elem_type_) {
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `MergeKnn`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    swi...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `MergeKnnBase`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    swi...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `make_unique`

```
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ret = std::make_unique<MergeKnn<QueryDataT...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `merge_knn`

```

module infinity_core:merge_knn.impl;

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `module`

```

module infinity_core:merge_knn.impl;

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## N

### `NotSupport`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `nullptr`

```
            UnrecoverableError("Invalid Knn distance type");
            return nullptr;
        }
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `opt_param`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `opt_params`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `opt_params_`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `optional`

```

std::optional<f32> GetKnnThreshold(const std::vector<InitParameter> &opt_params) {
    std::optional<f32> knn_threshold;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## P

### `param_name_`

```
    for (const auto &opt_param : opt_params) {
        if (opt_param.param_name_ == "threshold") {
            knn_threshold = std::stof(opt_param.par...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `param_value_`

```
        if (opt_param.param_name_ == "threshold") {
            knn_threshold = std::stof(opt_param.param_value_);
        }
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## Q

### `Query`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `QueryDataType`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `query_count_`

```
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ret = std::make_unique<MergeKnn<QueryDataT...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `query_elem_type_`

```
std::unique_ptr<MergeKnnBase> MergeKnnBase::Make(KnnScanSharedData *knn_scan_shared_data) {
    switch (knn_scan_shared_data->query_elem_type_) {
    ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `ret`

```
            UnrecoverableError("Invalid Knn distance type");
            return nullptr;
        }
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `return`

```
            UnrecoverableError("Invalid Knn distance type");
            return nullptr;
        }
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `Status`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `statement_common`

```
import embedding_type;
import statement_common;

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `status`

```
import :knn_scan_data;
import :status;

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `stof`

```
        if (opt_param.param_name_ == "threshold") {
            knn_threshold = std::stof(opt_param.param_value_);
        }
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `support`

```
        default: {
            RecoverableError(Status::NotSupport(fmt::format("Query EmbeddingDataType: {} is not support.",
                        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `switch`

```
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    switch (knn_scan_shared_data->knn_distance_type_) {
        ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## T

### `template`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `third_party`

```
import knn_expr;
import third_party;
import embedding_type;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `threshold`

```
        case KnnDistanceType::kHamming: {
            const auto knn_threshold = GetKnnThreshold(knn_scan_shared_data->opt_params_);
            auto ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `topk_`

```
            auto ret = std::make_unique<MergeKnn<QueryDataType, CompareMax, DistDataType>>(knn_scan_shared_data->query_count_,
                       ...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `type`

```
import third_party;
import embedding_type;
import statement_common;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `typename`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid Knn distance type");
            return nullptr;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `unique_ptr`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<MergeKnnBase> InitMergeKnn(KnnScanSharedData *knn_scan_shared_data) {
    swi...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `vector`

```

std::optional<f32> GetKnnThreshold(const std::vector<InitParameter> &opt_params) {
    std::optional<f32> knn_threshold;
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](merge_knn_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
