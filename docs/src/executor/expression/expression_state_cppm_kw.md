# Keywords Index: expression_state.cppm

**Source:** `src/executor/expression/expression_state.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `AddChild`

```
public:
    void AddChild(const std::shared_ptr<BaseExpression> &expression);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `AggregateExpression`

```
export class BaseExpression;
export class AggregateExpression;
export class CaseExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `AggregateFlag`

```

export enum class AggregateFlag : i8 {
    kUninitialized = 0,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `agg_expr`

```
    static std::shared_ptr<ExpressionState>
    CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFlag...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `agg_flag`

```
    static std::shared_ptr<ExpressionState>
    CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFlag...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `agg_flag_`

```

    AggregateFlag agg_flag_{AggregateFlag::kUninitialized};

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `agg_state`

```
    static std::shared_ptr<ExpressionState>
    CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFlag...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `agg_state_`

```

    char *agg_state_{};

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `BaseExpression`

```
namespace infinity {
export class BaseExpression;
export class AggregateExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `block`

```

    // output blocks and each block have one output column;
    std::shared_ptr<ColumnVector> column_vector_{nullptr};
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `blocks`

```

    // output blocks and each block have one output column;
    std::shared_ptr<ColumnVector> column_vector_{nullptr};
```

[↑ Back to docs](expression_state_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `CaseExpression`

```
export class AggregateExpression;
export class CaseExpression;
export class CastExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `CastExpression`

```
export class CaseExpression;
export class CastExpression;
export class ReferenceExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `Children`

```

    std::vector<std::shared_ptr<ExpressionState>> &Children() { return children_; }

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `ColumnVector`

```
export class FilterFulltextExpression;
export class ColumnVector;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `CreateState`

```
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nullptr);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `char`

```
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nullptr);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `children_`

```

    std::vector<std::shared_ptr<ExpressionState>> &Children() { return children_; }

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `class`

```
namespace infinity {
export class BaseExpression;
export class AggregateExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `column`

```

    std::shared_ptr<ColumnVector> &OutputColumnVector() { return column_vector_; }

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `column_vector_`

```

    std::shared_ptr<ColumnVector> &OutputColumnVector() { return column_vector_; }

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `const`

```
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nullptr);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_state_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_state_cppm_docs.md)


## E

### `ExpressionState`

```

export class ExpressionState {
public:
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `each`

```

    // output blocks and each block have one output column;
    std::shared_ptr<ColumnVector> column_vector_{nullptr};
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `enum`

```

export enum class AggregateFlag : i8 {
    kUninitialized = 0,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `export`

```

export module infinity_core:expression_state;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `expression`

```

export module infinity_core:expression_state;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `expression_state`

```

export module infinity_core:expression_state;

```

[↑ Back to docs](expression_state_cppm_docs.md)


## F

### `FilterFulltextExpression`

```
export class InExpression;
export class FilterFulltextExpression;
export class ColumnVector;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `FunctionExpression`

```
export class ReferenceExpression;
export class FunctionExpression;
export class ValueExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `filter_fulltext_expr`

```

    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<FilterFulltextExpression> &filter_fulltext_expr);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `functions`

```
public:
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nu...
```

[↑ Back to docs](expression_state_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_cppm_docs.md)


## H

### `have`

```

    // output blocks and each block have one output column;
    std::shared_ptr<ColumnVector> column_vector_{nullptr};
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_cppm_docs.md)


## I

### `InExpression`

```
export class ValueExpression;
export class InExpression;
export class FilterFulltextExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `in_expr`

```

    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<InExpression> &in_expr);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `infinity`

```

export module infinity_core:expression_state;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:expression_state;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](expression_state_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expression_state_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](expression_state_cppm_docs.md)


## N

### `name_`

```
    std::vector<std::shared_ptr<ExpressionState>> children_;
    std::string name_;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `namespace`

```

namespace infinity {
export class BaseExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `nullptr`

```
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nullptr);

```

[↑ Back to docs](expression_state_cppm_docs.md)


## O

### `OutputColumnVector`

```

    std::shared_ptr<ColumnVector> &OutputColumnVector() { return column_vector_; }

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `one`

```

    // output blocks and each block have one output column;
    std::shared_ptr<ColumnVector> column_vector_{nullptr};
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `output`

```

    // output blocks and each block have one output column;
    std::shared_ptr<ColumnVector> column_vector_{nullptr};
```

[↑ Back to docs](expression_state_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `private`

```

private:
    std::vector<std::shared_ptr<ExpressionState>> children_;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `public`

```
export class ExpressionState {
public:
    // Static functions
```

[↑ Back to docs](expression_state_cppm_docs.md)


## R

### `ReferenceExpression`

```
export class CastExpression;
export class ReferenceExpression;
export class FunctionExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `return`

```

    std::vector<std::shared_ptr<ExpressionState>> &Children() { return children_; }

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `Static`

```
public:
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nu...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `shared_ptr`

```
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nullptr);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `static`

```
    // Static functions
    static std::shared_ptr<ExpressionState> CreateState(const std::shared_ptr<BaseExpression> &expression, char * = nullptr);

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `string`

```
    std::vector<std::shared_ptr<ExpressionState>> children_;
    std::string name_;

```

[↑ Back to docs](expression_state_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)


## V

### `ValueExpression`

```
export class FunctionExpression;
export class ValueExpression;
export class InExpression;
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `vector`

```

    std::vector<std::shared_ptr<ExpressionState>> &Children() { return children_; }

```

[↑ Back to docs](expression_state_cppm_docs.md)

### `void`

```
public:
    void AddChild(const std::shared_ptr<BaseExpression> &expression);

```

[↑ Back to docs](expression_state_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_state_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
