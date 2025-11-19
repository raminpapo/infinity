# Keywords Index: lazy_load.cppm

**Source:** `src/planner/optimizer/lazy_load.cppm`
**Total Keywords:** 132

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `ApplyToPlan`

```
public:
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `auto`

```
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = logical_...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `BaseExpression`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `BaseTableRef`

```

export std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op);

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `base_expression`

```
import :logical_node_type;
import :base_expression;
import :column_binding;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `base_table_ref`

```
import :load_meta;
import :base_table_ref;

```

[↑ Back to docs](lazy_load_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `CleanScan`

```

class CleanScan : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `ColumnBinding`

```

    std::unordered_map<size_t, std::vector<ColumnBinding>> scan_bindings_{};
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `ColumnExpression`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `case`

```
        switch (logic_op_type) {
            case LogicalNodeType::kInsert:
            case LogicalNodeType::kImport:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `class`

```

class RefencecColumnCollection : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `cleaner_`

```
                collector.VisitNode(*logical_plan);
                cleaner_.VisitNode(*logical_plan);
        }
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `collector`

```
            default:
                collector.VisitNode(*logical_plan);
                cleaner_.VisitNode(*logical_plan);
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `column_binding`

```
import :base_expression;
import :column_binding;
import :query_context;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `column_expression`

```
import :query_context;
import :column_expression;
import :optimizer_rule;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `column_names_`

```
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_ptr<DataType>>>> column_types_{};
    std::unordered_map<size_t, std::shared_pt...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `column_types_`

```
    std::unordered_map<size_t, std::vector<ColumnBinding>> scan_bindings_{};
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `const`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## D

### `DataType`

```
    std::unordered_map<size_t, std::vector<ColumnBinding>> scan_bindings_{};
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `default`

```
                return;
            default:
                collector.VisitNode(*logical_plan);
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `export`

```

export module infinity_core:lazy_load;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `expression`

```
import :logical_node_type;
import :base_expression;
import :column_binding;
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `final`

```
public:
    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## G

### `GetScanTableRef`

```

export std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op);

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `import`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `infinity`

```

export module infinity_core:lazy_load;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:lazy_load;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `inline`

```
public:
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `Lazy`

```

export class LazyLoad : public OptimizerRule {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `LazyLoad`

```

export class LazyLoad : public OptimizerRule {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `Load`

```
    std::unordered_set<ColumnBinding> unloaded_bindings_;
    std::vector<LoadMeta> load_metas_;
};
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `LoadMeta`

```
    std::unordered_set<ColumnBinding> unloaded_bindings_;
    std::vector<LoadMeta> load_metas_;
};
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `LogicalNode`

```

class RefencecColumnCollection : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `LogicalNodeType`

```
        switch (logic_op_type) {
            case LogicalNodeType::kInsert:
            case LogicalNodeType::kImport:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `LogicalNodeVisitor`

```

class RefencecColumnCollection : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `last_op_load_metas_`

```

    std::shared_ptr<std::vector<LoadMeta>> last_op_load_metas_{};
    u64 last_op_node_id_{};
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `last_op_node_id_`

```
    std::shared_ptr<std::vector<LoadMeta>> last_op_load_metas_{};
    u64 last_op_node_id_{};
    std::vector<size_t> scan_table_indexes_{};
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `lazy_load`

```

export module infinity_core:lazy_load;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `load_meta`

```
import :optimizer_rule;
import :load_meta;
import :base_table_ref;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `load_metas_`

```
    std::unordered_set<ColumnBinding> unloaded_bindings_;
    std::vector<LoadMeta> load_metas_;
};
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `logic_op_type`

```
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = logical_...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `logical_node`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :base_expression;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `logical_node_visitor`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `logical_plan`

```
public:
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `module`

```

export module infinity_core:lazy_load;

```

[↑ Back to docs](lazy_load_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string name() const final { return "Lazy Load"; }

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## O

### `OptimizerRule`

```

export class LazyLoad : public OptimizerRule {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `operator_type`

```
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = logical_...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `optimizer_rule`

```
import :column_expression;
import :optimizer_rule;
import :load_meta;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `optional`

```

export std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op);

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `public`

```

class RefencecColumnCollection : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `query_context`

```
import :column_binding;
import :query_context;
import :column_expression;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `query_context_ptr`

```
public:
    inline void ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) final {
        auto logic_op_type = ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## R

### `RefencecColumnCollection`

```

class RefencecColumnCollection : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `return`

```
            case LogicalNodeType::kPrepare:
                return;
            default:
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `scan_bindings_`

```

    std::unordered_map<size_t, std::vector<ColumnBinding>> scan_bindings_{};
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `scan_table_indexes_`

```
    u64 last_op_node_id_{};
    std::vector<size_t> scan_table_indexes_{};
};
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `shared_ptr`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `size_t`

```

    std::unordered_map<size_t, std::vector<ColumnBinding>> scan_bindings_{};
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `std`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `string`

```
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_ptr<DataType>>>> column_types_{};
    std::unordered_map<size_t, std::shared_pt...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `switch`

```
        auto logic_op_type = logical_plan->operator_type();
        switch (logic_op_type) {
            case LogicalNodeType::kInsert:
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `u64`

```
    std::shared_ptr<std::vector<LoadMeta>> last_op_load_metas_{};
    u64 last_op_node_id_{};
    std::vector<size_t> scan_table_indexes_{};
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `unloaded_bindings_`

```

    std::unordered_set<ColumnBinding> unloaded_bindings_;
    std::vector<LoadMeta> load_metas_;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `unordered_map`

```

    std::unordered_map<size_t, std::vector<ColumnBinding>> scan_bindings_{};
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `unordered_set`

```

    std::unordered_set<ColumnBinding> unloaded_bindings_;
    std::vector<LoadMeta> load_metas_;
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `VisitNode`

```
public:
    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `VisitReplace`

```
private:
    std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `vector`

```

    std::unordered_map<size_t, std::vector<ColumnBinding>> scan_bindings_{};
    std::unordered_map<size_t, std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `void`

```
public:
    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](lazy_load_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lazy_load_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
