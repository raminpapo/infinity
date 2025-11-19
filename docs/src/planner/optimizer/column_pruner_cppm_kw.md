# Keywords Index: column_pruner.cppm

**Source:** `src/planner/optimizer/column_pruner.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `ApplyToPlan`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remove_visitor.VisitNode(*logical_plan)...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `all_referenced_`

```
public:
    explicit RemoveUnusedColumns(bool is_root = false) : all_referenced_(is_root) {}

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `BaseExpression`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `bool`

```
public:
    explicit RemoveUnusedColumns(bool is_root = false) : all_referenced_(is_root) {}

```

[↑ Back to docs](column_pruner_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `ClearUnusedBaseTableColumns`

```
    template <class T>
    std::vector<T> ClearUnusedBaseTableColumns(const std::vector<T> &col_list, idx_t table_idx);

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `ClearUnusedExpressions`

```
    template <class T>
    std::vector<T> ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx);

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `Column`

```

class RemoveUnusedColumns : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `ColumnBinding`

```
    bool all_referenced_;
    std::unordered_set<ColumnBinding> column_references_;
};
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `ColumnExpression`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `ColumnPruner`

```

export class ColumnPruner : public OptimizerRule {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `class`

```

class RemoveUnusedColumns : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `col_list`

```
    template <class T>
    std::vector<T> ClearUnusedBaseTableColumns(const std::vector<T> &col_list, idx_t table_idx);

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `column_binding`

```
import :logical_node;
import :column_binding;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `column_pruner`

```

export module infinity_core:column_pruner;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `column_references_`

```
    bool all_referenced_;
    std::unordered_set<ColumnBinding> column_references_;
};
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `const`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `explicit`

```
public:
    explicit RemoveUnusedColumns(bool is_root = false) : all_referenced_(is_root) {}

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `export`

```

export module infinity_core:column_pruner;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `expression`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)


## F

### `false`

```
public:
    explicit RemoveUnusedColumns(bool is_root = false) : all_referenced_(is_root) {}

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `final`

```

    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `idx_t`

```
    template <class T>
    std::vector<T> ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx);

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `import`

```

import :logical_node_visitor;
import :optimizer_rule;
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_pruner;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_pruner;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `inline`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remove_visitor.VisitNode(*logical_plan)...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `is_root`

```
public:
    explicit RemoveUnusedColumns(bool is_root = false) : all_referenced_(is_root) {}

```

[↑ Back to docs](column_pruner_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `LogicalNode`

```

class RemoveUnusedColumns : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `LogicalNodeVisitor`

```

class RemoveUnusedColumns : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `list`

```
    template <class T>
    std::vector<T> ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx);

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `logical_node`

```

import :logical_node_visitor;
import :optimizer_rule;
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `logical_node_visitor`

```

import :logical_node_visitor;
import :optimizer_rule;
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `logical_plan`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remove_visitor.VisitNode(*logical_plan)...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `module`

```

export module infinity_core:column_pruner;

```

[↑ Back to docs](column_pruner_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string name() const final { return "Column Pruner"; }

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## O

### `OptimizerRule`

```

export class ColumnPruner : public OptimizerRule {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `optimizer_rule`

```
import :logical_node_visitor;
import :optimizer_rule;
import :logical_node;
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## P

### `Pruner`

```

export class ColumnPruner : public OptimizerRule {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `public`

```

class RemoveUnusedColumns : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remove_visitor.VisitNode(*logical_plan)...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## R

### `RemoveUnusedColumns`

```

class RemoveUnusedColumns : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `remove_visitor`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remove_visitor.VisitNode(*logical_plan)...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `return`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remove_visitor.VisitNode(*logical_plan)...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `shared_ptr`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `std`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `string`

```

    [[nodiscard]] inline std::string name() const final { return "Column Pruner"; }

```

[↑ Back to docs](column_pruner_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `table_idx`

```
    template <class T>
    std::vector<T> ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx);

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `template`

```

    template <class T>
    std::vector<T> ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx);
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `true`

```
private:
    RemoveUnusedColumns remove_visitor{true};
};
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `unordered_set`

```
    bool all_referenced_;
    std::unordered_set<ColumnBinding> column_references_;
};
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `VisitNode`

```

    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `VisitReplace`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `vector`

```
    template <class T>
    std::vector<T> ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx);

```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `void`

```

    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](column_pruner_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_pruner_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
