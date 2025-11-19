# Keywords Index: bound_insert_statement.cppm

**Source:** `src/planner/bound_insert_statement.cppm`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `alternative`

```

    // Value lists for direct value insertion (alternative to select_plan_)
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `BaseExpression`

```
    // Value lists for direct value insertion (alternative to select_plan_)
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_{...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `BindContext`

```
public:
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `BoundInsertStatement`

```

export struct BoundInsertStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `BoundStatement`

```

export struct BoundInsertStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `BuildBaseTable`

```
    std::shared_ptr<LogicalNode>
    BuildBaseTable(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindConte...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `BuildFrom`

```
    std::shared_ptr<LogicalNode>
    BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `BuildPlan`

```

    std::shared_ptr<LogicalNode> BuildPlan(QueryContext *query_context) final;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `base_expression`

```
import :table_ref;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :logical_node;
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `bind_context_`

```
public:
    inline explicit BoundInsertStatement(std::shared_ptr<BindContext> bind_context) : bind_context_(std::move(bind_context)) {}

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `bound_insert_statement`

```

export module infinity_core:bound_insert_statement;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `bound_statement`

```

import :bound_statement;
import :table_ref;
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `Column`

```

    // Column names for insertion (if specified)
    std::vector<std::string> columns_for_select_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `columns_for_select_`

```
    // Column names for insertion (if specified)
    std::vector<std::string> columns_for_select_{};

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `const`

```
    std::shared_ptr<LogicalNode>
    BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## D

### `data`

```

    // SELECT statement to get data from
    std::shared_ptr<LogicalNode> select_plan_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `direct`

```

    // Value lists for direct value insertion (alternative to select_plan_)
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `explicit`

```
public:
    inline explicit BoundInsertStatement(std::shared_ptr<BindContext> bind_context) : bind_context_(std::move(bind_context)) {}

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `export`

```

export module infinity_core:bound_insert_statement;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `final`

```

export struct BoundInsertStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `from`

```

    // SELECT statement to get data from
    std::shared_ptr<LogicalNode> select_plan_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## G

### `get`

```

    // Target table for insertion
    std::shared_ptr<TableRef> table_ref_ptr_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `import`

```

import :bound_statement;
import :table_ref;
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `infinity`

```

export module infinity_core:bound_insert_statement;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bound_insert_statement;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `inline`

```
public:
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `insertion`

```

    // Target table for insertion
    std::shared_ptr<TableRef> table_ref_ptr_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `LogicalNode`

```

    std::shared_ptr<LogicalNode> BuildPlan(QueryContext *query_context) final;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `lists`

```

    // Value lists for direct value insertion (alternative to select_plan_)
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `logical_node`

```
import :bind_context;
import :logical_node;
import :query_context;
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## M

### `Make`

```
public:
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `make_unique`

```
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<BoundInsertS...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `module`

```

export module infinity_core:bound_insert_statement;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `move`

```
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<BoundInsertS...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## N

### `names`

```

namespace infinity {

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `public`

```

export struct BoundInsertStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## Q

### `QueryContext`

```

    std::shared_ptr<LogicalNode> BuildPlan(QueryContext *query_context) final;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `query_context`

```
import :logical_node;
import :query_context;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `return`

```
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<BoundInsertS...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## S

### `SELECT`

```

    // SELECT statement to get data from
    std::shared_ptr<LogicalNode> select_plan_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `select_plan_`

```
    // SELECT statement to get data from
    std::shared_ptr<LogicalNode> select_plan_{};

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `shared_ptr`

```
public:
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `specified`

```

    // Column names for insertion (if specified)
    std::vector<std::string> columns_for_select_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `statement`

```

export module infinity_core:bound_insert_statement;

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `static`

```
public:
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `std`

```
public:
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `string`

```
    // Column names for insertion (if specified)
    std::vector<std::string> columns_for_select_{};

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `struct`

```

export struct BoundInsertStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## T

### `TableRef`

```
    std::shared_ptr<LogicalNode>
    BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `Target`

```

    // Target table for insertion
    std::shared_ptr<TableRef> table_ref_ptr_{};
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `table`

```
import :bound_statement;
import :table_ref;
import :base_expression;
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `table_ref`

```
import :bound_statement;
import :table_ref;
import :base_expression;
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `table_ref_ptr_`

```
    // Target table for insertion
    std::shared_ptr<TableRef> table_ref_ptr_{};

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `unique_ptr`

```
public:
    static inline std::unique_ptr<BoundInsertStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## V

### `Value`

```

    // Value lists for direct value insertion (alternative to select_plan_)
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `value`

```

    // Value lists for direct value insertion (alternative to select_plan_)
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `value_list_`

```
    // Value lists for direct value insertion (alternative to select_plan_)
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_{...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `vector`

```
    // Column names for insertion (if specified)
    std::vector<std::string> columns_for_select_{};

```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
