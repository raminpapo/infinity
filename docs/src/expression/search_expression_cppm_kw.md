# Keywords Index: search_expression.cppm

**Source:** `src/expression/search_expression.cppm`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `BaseExpression`

```

export class SearchExpression final : public BaseExpression {
public:
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `base_expression`

```

import :base_expression;
import :fusion_expression;
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `bool`

```
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs_{};
    bool have_filter_in_subsearch_{false};
};
```

[↑ Back to docs](search_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `class`

```

export class SearchExpression final : public BaseExpression {
public:
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `const`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_expression_cppm_docs.md)


## D

### `DataType`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## E

### `Eash`

```
public:
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::share...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `export`

```

export module infinity_core:search_expression;

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## F

### `FusionExpression`

```
public:
    SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs, std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs);...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `false`

```
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs_{};
    bool have_filter_in_subsearch_{false};
};
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `final`

```

export class SearchExpression final : public BaseExpression {
public:
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `fusion_expression`

```
import :base_expression;
import :fusion_expression;
import :match_expression;
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `fusion_exprs`

```
public:
    SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs, std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs);...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `fusion_exprs_`

```
    std::vector<std::shared_ptr<BaseExpression>> match_exprs_{};
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs_{};
    bool have_fil...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## H

### `have_filter_in_subsearch_`

```
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs_{};
    bool have_filter_in_subsearch_{false};
};
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `import`

```

import :base_expression;
import :fusion_expression;
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:search_expression;

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:search_expression;

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `inline`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](search_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `KnnExpression`

```
public:
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::share...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `knn_expression`

```
import :match_expression;
import :knn_expression;
import :match_tensor_expression;
```

[↑ Back to docs](search_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `LogicalType`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](search_expression_cppm_docs.md)


## M

### `MatchExpression`

```
public:
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::share...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `MatchSparseExpression`

```
public:
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::share...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `MatchTensorExpression`

```
public:
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::share...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `match_expr`

```
import :fusion_expression;
import :match_expression;
import :knn_expression;
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `match_expression`

```
import :fusion_expression;
import :match_expression;
import :knn_expression;
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `match_exprs`

```
public:
    SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs, std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs);...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `match_exprs_`

```
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::shared_ptr<Ba...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `match_sparse_expression`

```
import :match_tensor_expression;
import :match_sparse_expression;

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `match_tensor_expression`

```
import :knn_expression;
import :match_tensor_expression;
import :match_sparse_expression;
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `module`

```

export module infinity_core:search_expression;

```

[↑ Back to docs](search_expression_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `one`

```
public:
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::share...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `override`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](search_expression_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `public`

```

export class SearchExpression final : public BaseExpression {
public:
```

[↑ Back to docs](search_expression_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `return`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_cppm_docs.md)


## S

### `SearchExpression`

```

export class SearchExpression final : public BaseExpression {
public:
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `search_expression`

```

export module infinity_core:search_expression;

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `shall`

```
public:
    // Eash match_expr shall be one of MatchExpression, KnnExpression, MatchTensorExpression, MatchSparseExpression
    std::vector<std::share...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `shared_ptr`

```
public:
    SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs, std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs);...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `std`

```
public:
    SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs, std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs);...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `string`

```

    std::string ToString() const override;

```

[↑ Back to docs](search_expression_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString() const override;

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `Type`

```

    inline DataType Type() const override { return DataType(LogicalType::kFloat); }

```

[↑ Back to docs](search_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `vector`

```
public:
    SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs, std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs);...
```

[↑ Back to docs](search_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
