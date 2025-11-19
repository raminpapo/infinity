# Keywords Index: column_remapper.cppm

**Source:** `src/planner/optimizer/column_remapper.cppm`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `ApplyToPlan`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remapper_.VisitNode(*logical_plan); }

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `BaseExpression`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `BindingRemapper`

```

class BindingRemapper : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `bindings_`

```

    std::vector<ColumnBinding> bindings_;
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_;
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `Column`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `ColumnBinding`

```

    std::vector<ColumnBinding> bindings_;
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_;
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `ColumnExpression`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `ColumnRemapper`

```

export class ColumnRemapper : public OptimizerRule {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `class`

```

class BindingRemapper : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `column_binding`

```
import :logical_node;
import :column_binding;
import :optimizer_rule;
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `column_cnt_`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_;
    u32 column_cnt_{};
};
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `column_remapper`

```

export module infinity_core:column_remapper;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `const`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## D

### `DataType`

```
    std::vector<ColumnBinding> bindings_;
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_;
    u32 column_cnt_{};
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `export`

```

export module infinity_core:column_remapper;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `expression`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `final`

```
public:
    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `import`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_remapper;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_remapper;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `inline`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remapper_.VisitNode(*logical_plan); }

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `LogicalNode`

```

class BindingRemapper : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `LogicalNodeVisitor`

```

class BindingRemapper : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `logical_node`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `logical_node_visitor`

```

import :logical_node_visitor;
import :logical_node;
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `logical_plan`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remapper_.VisitNode(*logical_plan); }

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `module`

```

export module infinity_core:column_remapper;

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string name() const final { return "Column Remapper"; }

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## O

### `OptimizerRule`

```

export class ColumnRemapper : public OptimizerRule {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `optimizer_rule`

```
import :column_binding;
import :optimizer_rule;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `output_types_`

```
    std::vector<ColumnBinding> bindings_;
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_;
    u32 column_cnt_{};
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `override`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `private`

```

private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `public`

```

class BindingRemapper : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remapper_.VisitNode(*logical_plan); }

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## R

### `Remapper`

```

class BindingRemapper : public LogicalNodeVisitor {
public:
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `remapper_`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remapper_.VisitNode(*logical_plan); }

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `return`

```
public:
    inline void ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) final { return remapper_.VisitNode(*logical_plan); }

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `shared_ptr`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `std`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `string`

```

    [[nodiscard]] inline std::string name() const final { return "Column Remapper"; }

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `u32`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_;
    u32 column_cnt_{};
};
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `VisitNode`

```
public:
    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `VisitReplace`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `vector`

```

    std::vector<ColumnBinding> bindings_;
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_;
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `virtual`

```
private:
    virtual std::shared_ptr<BaseExpression> VisitReplace(const std::shared_ptr<ColumnExpression> &expression) override;

```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `void`

```
public:
    void VisitNode(LogicalNode &op) final;

```

[↑ Back to docs](column_remapper_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_remapper_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
