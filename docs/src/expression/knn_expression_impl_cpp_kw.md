# Keywords Index: knn_expression_impl.cpp

**Source:** `src/expression/knn_expression_impl.cpp`
**Total Keywords:** 149

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `alias_`

```
std::string KnnExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `arguments`

```
                             EmbeddingT query_embedding,
                             std::vector<std::shared_ptr<BaseExpression>> arguments,
        ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `arguments_`

```
    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       arguments_.at(0)->Name(),
       ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `auto`

```
    if (opt_params) {
        for (auto &param : *opt_params) {
            opt_params_.emplace_back(*param);
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `BaseExpression`

```
                             EmbeddingT query_embedding,
                             std::vector<std::shared_ptr<BaseExpression>> arguments,
        ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `bool`

```
                             std::string using_index,
                             bool ignore_index)
    : BaseExpression(ExpressionType::kKnn, std::...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Cosine`

```
        }
        case KnnDistanceType::kCosine: {
            return "Cosine";
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `call`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `case`

```
    switch (type) {
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid KNN distance type");
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `const`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `constructor`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## D

### `dimension`

```
KnnExpression::KnnExpression(EmbeddingDataType embedding_data_type,
                             i64 dimension,
                             KnnDistan...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `dimension_`

```
                             bool ignore_index)
    : BaseExpression(ExpressionType::kKnn, std::move(arguments)), dimension_(dimension), embedding_dat...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `distance`

```
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid KNN distance type");
        }
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `distance_type_`

```
    : BaseExpression(ExpressionType::kKnn, std::move(arguments)), dimension_(dimension), embedding_data_type_(embedding_data_type),
      distance_typ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## E

### `Embedding2String`

```
                                       arguments_.at(0)->Name(),
                                       EmbeddingT::Embedding2String(query_embedding_,...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `EmbeddingDataType`

```

KnnExpression::KnnExpression(EmbeddingDataType embedding_data_type,
                             i64 dimension,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
                                       EmbeddingT::Embedding2String(query_embedding_, embedding_data_type_, dimension_),
                             ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `EmbeddingT`

```
                             KnnDistanceType knn_distance_type,
                             EmbeddingT query_embedding,
                             ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `ExpressionType`

```
                             bool ignore_index)
    : BaseExpression(ExpressionType::kKnn, std::move(arguments)), dimension_(dimension), embedding_dat...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `embedding_data_type`

```

KnnExpression::KnnExpression(EmbeddingDataType embedding_data_type,
                             i64 dimension,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `embedding_data_type_`

```
                             bool ignore_index)
    : BaseExpression(ExpressionType::kKnn, std::move(arguments)), dimension_(dimension), embedding_dat...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `emplace_back`

```
        for (auto &param : *opt_params) {
            opt_params_.emplace_back(*param);
        }
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `empty`

```
std::string KnnExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `expr_str`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       arguments_.at(0)->Name(),
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;
import :scalar_function;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## F

### `false`

```
    if (other_base.type() != ExpressionType::kKnn) {
        return false;
    }
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `fmt`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       arguments_.at(0)->Name(),
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `format`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       arguments_.at(0)->Name(),
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## H

### `Hamming`

```
        }
        case KnnDistanceType::kHamming: {
            return "Hamming";
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Hash`

```

u64 KnnExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `hash`

```
    u64 h = 0;
    h = std::hash<i64>()(dimension_);
    h ^= std::hash<EmbeddingDataType>()(embedding_data_type_);
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `InitParameter`

```
                             i64 topn,
                             std::vector<InitParameter *> *opt_params,
                             std::shared...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `InnerProduct`

```
        }
        case KnnDistanceType::kInnerProduct: {
            return "InnerProduct";
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Invalid`

```
    switch (type) {
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid KNN distance type");
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `i32`

```
    h ^= std::hash<KnnDistanceType>()(distance_type_);
    h ^= std::hash<i32>()(topn_);
    h ^= std::hash<std::string>()(using_index_);
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `i64`

```
KnnExpression::KnnExpression(EmbeddingDataType embedding_data_type,
                             i64 dimension,
                             KnnDistan...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `ignore_index`

```
                             std::string using_index,
                             bool ignore_index)
    : BaseExpression(ExpressionType::kKnn, std::...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `ignore_index_`

```
      topn_(topn), // Should call move constructor, otherwise there will be memory leak.
      using_index_(std::move(using_index)), ignore_index_(ign...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `import`

```

import :knn_expression;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:knn_expression.impl;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:knn_expression.impl;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `KNN`

```
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid KNN distance type");
        }
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `KnnDistanceType`

```

std::string KnnExpression::KnnDistanceType2Str(KnnDistanceType type) {
    switch (type) {
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `KnnDistanceType2Str`

```

std::string KnnExpression::KnnDistanceType2Str(KnnDistanceType type) {
    switch (type) {
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `KnnExpression`

```

std::string KnnExpression::KnnDistanceType2Str(KnnDistanceType type) {
    switch (type) {
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `knn_distance_type`

```
                             i64 dimension,
                             KnnDistanceType knn_distance_type,
                             EmbeddingT qu...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `knn_expr`

```

module infinity_core:knn_expression.impl;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `knn_expression`

```

module infinity_core:knn_expression.impl;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `leak`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `logger`

```
import :scalar_function;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## M

### `MATCH`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       arguments_.at(0)->Name(),
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `memory`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `move`

```
                             bool ignore_index)
    : BaseExpression(ExpressionType::kKnn, std::move(arguments)), dimension_(dimension), embedding_dat...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## N

### `Name`

```
    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       arguments_.at(0)->Name(),
       ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `opt_params`

```
                             i64 topn,
                             std::vector<InitParameter *> *opt_params,
                             std::shared...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `opt_params_`

```
        for (auto &param : *opt_params) {
            opt_params_.emplace_back(*param);
        }
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `optional_filter`

```
                             std::vector<InitParameter *> *opt_params,
                             std::shared_ptr<BaseExpression> optional_filter,
 ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `optional_filter_`

```
      topn_(topn), // Should call move constructor, otherwise there will be memory leak.
      using_index_(std::move(using_index)), ignore_index_(ign...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `other`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `other_base`

```

bool KnnExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kKnn) {
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `otherwise`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## P

### `param`

```
                             i64 topn,
                             std::vector<InitParameter *> *opt_params,
                             std::shared...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## Q

### `query_embedding`

```
                             KnnDistanceType knn_distance_type,
                             EmbeddingT query_embedding,
                             ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `query_embedding_`

```
    : BaseExpression(ExpressionType::kKnn, std::move(arguments)), dimension_(dimension), embedding_data_type_(embedding_data_type),
      distance_typ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `return`

```
        case KnnDistanceType::kL2: {
            return "L2";
        }
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Should`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `scalar_function`

```
import :expression_type;
import :scalar_function;
import :logger;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `shared_ptr`

```
                             EmbeddingT query_embedding,
                             std::vector<std::shared_ptr<BaseExpression>> arguments,
        ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `statement_common`

```

import statement_common;
import knn_expr;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const KnnExpression &>(other_base);
    bool eq = dimension_ == other.dimension_ && embedding_data_type_ == ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `string`

```

std::string KnnExpression::KnnDistanceType2Str(KnnDistanceType type) {
    switch (type) {
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `switch`

```
std::string KnnExpression::KnnDistanceType2Str(KnnDistanceType type) {
    switch (type) {
        case KnnDistanceType::kInvalid: {
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string KnnExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `there`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `topn`

```
                             std::vector<std::shared_ptr<BaseExpression>> arguments,
                             i64 topn,
                          ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `topn_`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `type`

```

import :expression_type;
import :scalar_function;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case KnnDistanceType::kInvalid: {
            UnrecoverableError("Invalid KNN distance type");
        }
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `u64`

```

u64 KnnExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `using_index`

```
                             std::shared_ptr<BaseExpression> optional_filter,
                             std::string using_index,
                  ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `using_index_`

```
      topn_(topn), // Should call move constructor, otherwise there will be memory leak.
      using_index_(std::move(using_index)), ignore_index_(ign...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## V

### `VECTOR`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       arguments_.at(0)->Name(),
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `vector`

```
                             EmbeddingT query_embedding,
                             std::vector<std::shared_ptr<BaseExpression>> arguments,
        ...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `WHERE`

```
                                       topn_,
                                       optional_filter_ ? fmt::format(", WHERE {}", optional_filter_->To...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `will`

```
      distance_type_(knn_distance_type), query_embedding_(std::move(query_embedding)),
      topn_(topn), // Should call move constructor, otherwise t...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
