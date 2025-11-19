# Keywords Index: bound_update_statement.cppm

**Source:** `src/planner/bound_update_statement.cppm`
**Total Keywords:** 117

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `all_columns_in_table_`

```
    std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> update_columns_{};
    std::vector<std::shared_ptr<BaseExpression>> all_columns_in...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BaseExpression`

```
    std::shared_ptr<LogicalNode> BuildFilter(std::shared_ptr<LogicalNode> &root,
                                             std::vector<std::shared_...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BindContext`

```
public:
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BoundStatement`

```

export struct BoundUpdateStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BoundUpdateStatement`

```

export struct BoundUpdateStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BuildBaseTable`

```
    std::shared_ptr<LogicalNode>
    BuildBaseTable(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindConte...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BuildFilter`

```

    std::shared_ptr<LogicalNode> BuildFilter(std::shared_ptr<LogicalNode> &root,
                                             std::vector<std::shared...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BuildFrom`

```
    std::shared_ptr<LogicalNode>
    BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BuildPlan`

```

    std::shared_ptr<LogicalNode> BuildPlan(QueryContext *query_context) final;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `BuildSubquery`

```

    void BuildSubquery(std::shared_ptr<LogicalNode> &root,
                       std::shared_ptr<BaseExpression> &condition,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `base_expression`

```
import :table_ref;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :logical_node;
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `bind_context_`

```
public:
    inline explicit BoundUpdateStatement(std::shared_ptr<BindContext> bind_context) : bind_context_(std::move(bind_context)) {}

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `bool`

```
    // For build subquery
    bool building_subquery_{false};
};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `bound_statement`

```

import :bound_statement;
import :table_ref;
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `bound_update_statement`

```

export module infinity_core:bound_update_statement;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `build`

```

    // For build subquery
    bool building_subquery_{false};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `building_subquery_`

```
    // For build subquery
    bool building_subquery_{false};
};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `clause`

```

    // From clause
    std::shared_ptr<TableRef> table_ref_ptr_{};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `condition`

```
    std::shared_ptr<LogicalNode> BuildFilter(std::shared_ptr<LogicalNode> &root,
                                             std::vector<std::shared_...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `conditions`

```
    std::shared_ptr<LogicalNode> BuildFilter(std::shared_ptr<LogicalNode> &root,
                                             std::vector<std::shared_...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `const`

```
    std::shared_ptr<LogicalNode>
    BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `explicit`

```
public:
    inline explicit BoundUpdateStatement(std::shared_ptr<BindContext> bind_context) : bind_context_(std::move(bind_context)) {}

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `export`

```

export module infinity_core:bound_update_statement;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## F

### `For`

```

    // For build subquery
    bool building_subquery_{false};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `From`

```
    std::shared_ptr<LogicalNode>
    BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `false`

```
    // For build subquery
    bool building_subquery_{false};
};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `final`

```

export struct BoundUpdateStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `final_result_columns_`

```
    std::vector<std::shared_ptr<BaseExpression>> all_columns_in_table_{};
    std::vector<std::shared_ptr<BaseExpression>> final_result_columns_{};

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `import`

```

import :bound_statement;
import :table_ref;
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `infinity`

```

export module infinity_core:bound_update_statement;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bound_update_statement;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `inline`

```
public:
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `LogicalNode`

```

    std::shared_ptr<LogicalNode> BuildPlan(QueryContext *query_context) final;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `logical_node`

```
import :bind_context;
import :logical_node;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## M

### `Make`

```
public:
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `make_unique`

```
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<BoundUpdateS...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `module`

```

export module infinity_core:bound_update_statement;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `move`

```
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<BoundUpdateS...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## P

### `pair`

```

    std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> update_columns_{};
    std::vector<std::shared_ptr<BaseExpression>> all_columns_i...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `public`

```

export struct BoundUpdateStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## Q

### `QueryContext`

```

    std::shared_ptr<LogicalNode> BuildPlan(QueryContext *query_context) final;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `query_context`

```

    std::shared_ptr<LogicalNode> BuildPlan(QueryContext *query_context) final;

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `return`

```
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<BoundUpdateS...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `root`

```

    std::shared_ptr<LogicalNode> BuildFilter(std::shared_ptr<LogicalNode> &root,
                                             std::vector<std::shared...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `shared_ptr`

```
public:
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `size_t`

```

    std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> update_columns_{};
    std::vector<std::shared_ptr<BaseExpression>> all_columns_i...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `static`

```
public:
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `std`

```
public:
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `struct`

```

export struct BoundUpdateStatement final : public BoundStatement {
public:
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `subquery`

```

    // For build subquery
    bool building_subquery_{false};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## T

### `TableRef`

```
    std::shared_ptr<LogicalNode>
    BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `table_ref`

```
import :bound_statement;
import :table_ref;
import :base_expression;
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `table_ref_ptr_`

```
    // From clause
    std::shared_ptr<TableRef> table_ref_ptr_{};

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `UnnestSubquery`

```

    std::shared_ptr<BaseExpression> UnnestSubquery(std::shared_ptr<LogicalNode> &root,
                                                   std::shared...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `unique_ptr`

```
public:
    static inline std::unique_ptr<BoundUpdateStatement> Make(std::shared_ptr<BindContext> bind_context) {
        return std::make_unique<Boun...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `update_columns_`

```

    std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> update_columns_{};
    std::vector<std::shared_ptr<BaseExpression>> all_columns_i...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `vector`

```
    std::shared_ptr<LogicalNode> BuildFilter(std::shared_ptr<LogicalNode> &root,
                                             std::vector<std::shared_...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `void`

```

    void BuildSubquery(std::shared_ptr<LogicalNode> &root,
                       std::shared_ptr<BaseExpression> &condition,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `Where`

```

    // Where conditions
    std::vector<std::shared_ptr<BaseExpression>> where_conditions_{};
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `where_conditions_`

```
    // Where conditions
    std::vector<std::shared_ptr<BaseExpression>> where_conditions_{};

```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
