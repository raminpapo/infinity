# Keywords Index: subquery_expression.cppm

**Source:** `src/expression/subquery_expression.cppm`
**Total Keywords:** 101

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `BaseExpression`

```

export class SubqueryExpression : public BaseExpression {
public:
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `BoundSelectStatement`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `base_expression`

```

import :base_expression;
import :bound_select_statement;
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `bound_select_statement`

```
import :base_expression;
import :bound_select_statement;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `bound_select_statement_ptr_`

```

    std::unique_ptr<BoundSelectStatement> bound_select_statement_ptr_{};
    SubqueryType subquery_type_;
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `ColumnExpression`

```
    // Correlated column expressions;
    std::vector<std::shared_ptr<ColumnExpression>> correlated_columns{};

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `Correlated`

```

    // Correlated column expressions;
    std::vector<std::shared_ptr<ColumnExpression>> correlated_columns{};
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `class`

```

export class SubqueryExpression : public BaseExpression {
public:
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `column`

```

import :column_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `column_expression`

```

import :column_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `const`

```

    std::string ToString() const override;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `correlated_columns`

```
    // Correlated column expressions;
    std::vector<std::shared_ptr<ColumnExpression>> correlated_columns{};

```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## D

### `DataType`

```

    DataType Type() const override;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `data_type`

```
import subquery_expr;
import data_type;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## E

### `EXISTS`

```

    // Used in IN subquery, EXISTS won't use it.
    std::shared_ptr<BaseExpression> left_{nullptr};
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `explicit`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `export`

```

export module infinity_core:subquery_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `expressions`

```

    // Correlated column expressions;
    std::vector<std::shared_ptr<ColumnExpression>> correlated_columns{};
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `import`

```

import :base_expression;
import :bound_select_statement;
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `infinity`

```

export module infinity_core:subquery_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:subquery_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `internal_types`

```

import internal_types;
import subquery_expr;
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `left_`

```
    // Used in IN subquery, EXISTS won't use it.
    std::shared_ptr<BaseExpression> left_{nullptr};

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `nullptr`

```
    // Used in IN subquery, EXISTS won't use it.
    std::shared_ptr<BaseExpression> left_{nullptr};

```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `override`

```

    std::string ToString() const override;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `private`

```

private:
};
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `public`

```

export class SubqueryExpression : public BaseExpression {
public:
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `SubqueryExpression`

```

export class SubqueryExpression : public BaseExpression {
public:
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `SubqueryType`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `select_node`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `shared_ptr`

```
    // Used in IN subquery, EXISTS won't use it.
    std::shared_ptr<BaseExpression> left_{nullptr};

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `std`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `string`

```

    std::string ToString() const override;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `subquery`

```

export module infinity_core:subquery_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `subquery_expr`

```

export module infinity_core:subquery_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `subquery_expression`

```

export module infinity_core:subquery_expression;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `subquery_type`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `subquery_type_`

```
    std::unique_ptr<BoundSelectStatement> bound_select_statement_ptr_{};
    SubqueryType subquery_type_;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString() const override;

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `Type`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `Used`

```

    // Used in IN subquery, EXISTS won't use it.
    std::shared_ptr<BaseExpression> left_{nullptr};
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `unique_ptr`

```
public:
    explicit SubqueryExpression(std::unique_ptr<BoundSelectStatement> select_node, SubqueryType subquery_type);

```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `vector`

```
    // Correlated column expressions;
    std::vector<std::shared_ptr<ColumnExpression>> correlated_columns{};

```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `won`

```

    // Used in IN subquery, EXISTS won't use it.
    std::shared_ptr<BaseExpression> left_{nullptr};
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subquery_expression_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_expression_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
