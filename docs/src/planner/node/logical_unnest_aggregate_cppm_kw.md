# Keywords Index: logical_unnest_aggregate.cppm

**Source:** `src/planner/node/logical_unnest_aggregate.cppm`
**Total Keywords:** 109

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `aggregate_index`

```
                                    std::vector<std::shared_ptr<BaseExpression>> aggregates,
                                    u64 aggregate_index,
...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `aggregate_index_`

```
        : LogicalNode(node_id, LogicalNodeType::kUnnestAggregate), groups_(std::move(groups)), groupby_index_(groupby_index),
          aggregates_(st...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `aggregates`

```
                                    u64 groupby_index,
                                    std::vector<std::shared_ptr<BaseExpression>> aggregates,
  ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `aggregates_`

```
        : LogicalNode(node_id, LogicalNodeType::kUnnestAggregate), groups_(std::move(groups)), groupby_index_(groupby_index),
          aggregates_(st...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `BaseExpression`

```
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
            ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `base_expression`

```
import :logical_node;
import :base_expression;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `class`

```

export class LogicalUnnestAggregate : public LogicalNode {
public:
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `explicit`

```
public:
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `export`

```

export module infinity_core:logical_unnest_aggregate;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `final`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `group_by_index`

```
    std::vector<std::shared_ptr<BaseExpression>> &groups() { return groups_; }
    u64 group_by_index() { return groupby_index_; }
    std::vector<std...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `groupby_index`

```
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
                                    u64 groupby_index,
      ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `groupby_index_`

```
                                    std::vector<std::shared_ptr<BaseExpression>> unnest_expressions)
        : LogicalNode(node_id, LogicalNodeType::k...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `groups`

```
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
            ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `groups_`

```
                                    std::vector<std::shared_ptr<BaseExpression>> unnest_expressions)
        : LogicalNode(node_id, LogicalNodeType::k...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_unnest_aggregate;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_unnest_aggregate;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `inline`

```

    inline std::string name() final { return "LogicalUnnestAggregate"; }
    std::vector<std::shared_ptr<BaseExpression>> &groups() { return groups_;...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `LogicalNode`

```

export class LogicalUnnestAggregate : public LogicalNode {
public:
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `LogicalNodeType`

```
                                    std::vector<std::shared_ptr<BaseExpression>> unnest_expressions)
        : LogicalNode(node_id, LogicalNodeType::k...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `LogicalUnnestAggregate`

```

export class LogicalUnnestAggregate : public LogicalNode {
public:
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `logical_unnest_aggregate`

```

export module infinity_core:logical_unnest_aggregate;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `module`

```

export module infinity_core:logical_unnest_aggregate;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `move`

```
                                    std::vector<std::shared_ptr<BaseExpression>> unnest_expressions)
        : LogicalNode(node_id, LogicalNodeType::k...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `node_id`

```
public:
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `private`

```

private:
    std::vector<std::shared_ptr<BaseExpression>> unnest_expression_list_{};
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `public`

```

export class LogicalUnnestAggregate : public LogicalNode {
public:
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalUnnestAggregate"; }
    std::vector<std::shared_ptr<BaseExpression>> &groups() { return groups_;...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `shared_ptr`

```
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
            ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `std`

```
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
            ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `u64`

```
public:
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `unnest_expression_list`

```
        : LogicalNode(node_id, LogicalNodeType::kUnnestAggregate), groups_(std::move(groups)), groupby_index_(groupby_index),
          aggregates_(st...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `unnest_expression_list_`

```
        : LogicalNode(node_id, LogicalNodeType::kUnnestAggregate), groups_(std::move(groups)), groupby_index_(groupby_index),
          aggregates_(st...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `unnest_expressions`

```
                                    u64 aggregate_index,
                                    std::vector<std::shared_ptr<BaseExpression>> unnest_expre...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `vector`

```
    explicit LogicalUnnestAggregate(u64 node_id,
                                    std::vector<std::shared_ptr<BaseExpression>> groups,
            ...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
