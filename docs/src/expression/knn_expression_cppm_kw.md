# Keywords Index: knn_expression.cppm

**Source:** `src/expression/knn_expression.cppm`
**Total Keywords:** 121

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `arguments`

```
                  EmbeddingT query_embedding,
                  std::vector<std::shared_ptr<BaseExpression>> arguments,
                  i64 topn,
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `BaseExpression`

```

export class KnnExpression : public BaseExpression {
public:
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `base_expression`

```

import :base_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `bool`

```
                  std::string using_index,
                  bool ignore_index);

```

[↑ Back to docs](knn_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `case`

```
        switch (distance_type_) {
            case KnnDistanceType::kL2:
            case KnnDistanceType::kHamming: {
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `class`

```

export class KnnExpression : public BaseExpression {
public:
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `const`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## D

### `DataType`

```
public:
    KnnExpression(EmbeddingDataType embedding_data_type,
                  i64 dimension,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `default`

```
            case KnnDistanceType::kInnerProduct:
            default: {
                return true;
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `dimension`

```
    KnnExpression(EmbeddingDataType embedding_data_type,
                  i64 dimension,
                  KnnDistanceType knn_distance_type,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `dimension_`

```
public:
    const i64 dimension_{0};
    const EmbeddingDataType embedding_data_type_{EmbeddingDataType::kElemInvalid};
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `distance_type_`

```
    bool IsKnnMinHeap() const {
        switch (distance_type_) {
            case KnnDistanceType::kL2:
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## E

### `EmbeddingDataType`

```
public:
    KnnExpression(EmbeddingDataType embedding_data_type,
                  i64 dimension,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `EmbeddingT`

```
                  KnnDistanceType knn_distance_type,
                  EmbeddingT query_embedding,
                  std::vector<std::shared_ptr<BaseE...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `embedding_data_type`

```
public:
    KnnExpression(EmbeddingDataType embedding_data_type,
                  i64 dimension,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `embedding_data_type_`

```
    const i64 dimension_{0};
    const EmbeddingDataType embedding_data_type_{EmbeddingDataType::kElemInvalid};
    const KnnDistanceType distance_typ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `export`

```

export module infinity_core:knn_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## F

### `false`

```
            case KnnDistanceType::kHamming: {
                return false;
            }
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## H

### `Hash`

```

    u64 Hash() const override;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `InitParameter`

```
                  i64 topn,
                  std::vector<InitParameter *> *opt_params,
                  std::shared_ptr<BaseExpression> optional_fil...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `IsKnnMinHeap`

```

    bool IsKnnMinHeap() const {
        switch (distance_type_) {
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `i64`

```
    KnnExpression(EmbeddingDataType embedding_data_type,
                  i64 dimension,
                  KnnDistanceType knn_distance_type,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `ignore_index`

```
                  std::string using_index,
                  bool ignore_index);

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `ignore_index_`

```
    const std::string using_index_;
    bool ignore_index_;
    std::shared_ptr<BaseExpression> optional_filter_;
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `import`

```

import :base_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:knn_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:knn_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `inline`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import knn_expr;
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `KnnDistanceType`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType type);

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `KnnDistanceType2Str`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType type);

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `KnnExpression`

```

export class KnnExpression : public BaseExpression {
public:
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `knn_distance_type`

```
                  i64 dimension,
                  KnnDistanceType knn_distance_type,
                  EmbeddingT query_embedding,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `knn_expr`

```

export module infinity_core:knn_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `knn_expression`

```

export module infinity_core:knn_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `LogicalType`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `module`

```

export module infinity_core:knn_expression;

```

[↑ Back to docs](knn_expression_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `opt_params`

```
                  i64 topn,
                  std::vector<InitParameter *> *opt_params,
                  std::shared_ptr<BaseExpression> optional_fil...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `opt_params_`

```
    const i64 topn_;
    std::vector<InitParameter> opt_params_;
    const std::string using_index_;
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `optional_filter`

```
                  std::vector<InitParameter *> *opt_params,
                  std::shared_ptr<BaseExpression> optional_filter,
                  std::...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `optional_filter_`

```
    bool ignore_index_;
    std::shared_ptr<BaseExpression> optional_filter_;
};
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `other`

```

    bool Eq(const BaseExpression &other) const override;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `override`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](knn_expression_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `public`

```

export class KnnExpression : public BaseExpression {
public:
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## Q

### `query_embedding`

```
                  KnnDistanceType knn_distance_type,
                  EmbeddingT query_embedding,
                  std::vector<std::shared_ptr<BaseE...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `query_embedding_`

```
    const KnnDistanceType distance_type_{KnnDistanceType::kInvalid};
    EmbeddingT query_embedding_;
    const i64 topn_;
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `return`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `shared_ptr`

```
                  EmbeddingT query_embedding,
                  std::vector<std::shared_ptr<BaseExpression>> arguments,
                  i64 topn,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `statement_common`

```
import knn_expr;
import statement_common;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `static`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType type);

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `std`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType type);

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `string`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType type);

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `switch`

```
    bool IsKnnMinHeap() const {
        switch (distance_type_) {
            case KnnDistanceType::kL2:
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString() const override;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `Type`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType type);

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `topn`

```
                  std::vector<std::shared_ptr<BaseExpression>> arguments,
                  i64 topn,
                  std::vector<InitParameter *> *...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `topn_`

```
    EmbeddingT query_embedding_;
    const i64 topn_;
    std::vector<InitParameter> opt_params_;
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `true`

```
            default: {
                return true;
            }
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `u64`

```

    u64 Hash() const override;

```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `using_index`

```
                  std::shared_ptr<BaseExpression> optional_filter,
                  std::string using_index,
                  bool ignore_index);
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `using_index_`

```
    std::vector<InitParameter> opt_params_;
    const std::string using_index_;
    bool ignore_index_;
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `vector`

```
                  EmbeddingT query_embedding,
                  std::vector<std::shared_ptr<BaseExpression>> arguments,
                  i64 topn,
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
