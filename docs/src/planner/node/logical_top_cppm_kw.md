# Keywords Index: logical_top.cppm

**Source:** `src/planner/node/logical_top.cppm`
**Total Keywords:** 112

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_top_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `BaseExpression`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::shared_ptr<BaseExpression> limit_expr...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `BaseTableRef`

```
    inline explicit LogicalTop(u64 node_id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                             ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `base_expression`

```
import :logical_node;
import :base_expression;
import :base_table_ref;
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `base_table_ref`

```
import :base_expression;
import :base_table_ref;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `base_table_ref_`

```
                               bool total_hits_count_flag)
        : LogicalNode(node_id, LogicalNodeType::kTop), base_table_ref_(std::move(base_table...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `bool`

```
                               std::vector<OrderType> order_by_types,
                               bool total_hits_count_flag)
        : LogicalNode...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `class`

```

export class LogicalTop : public LogicalNode {
public:
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_top_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `data_type`

```
import select_statement;
import data_type;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `explicit`

```
public:
    inline explicit LogicalTop(u64 node_id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `export`

```

export module infinity_core:logical_top;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_top_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_top;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_top;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `inline`

```
public:
    inline explicit LogicalTop(u64 node_id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `internal_types`

```

import internal_types;
import select_statement;
```

[↑ Back to docs](logical_top_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `LogicalNode`

```

export class LogicalTop : public LogicalNode {
public:
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `LogicalNodeType`

```
                               bool total_hits_count_flag)
        : LogicalNode(node_id, LogicalNodeType::kTop), base_table_ref_(std::move(base_table...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `LogicalTop`

```

export class LogicalTop : public LogicalNode {
public:
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `limit_expression`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::shared_ptr<BaseExpression> limit_expr...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `limit_expression_`

```
                               bool total_hits_count_flag)
        : LogicalNode(node_id, LogicalNodeType::kTop), base_table_ref_(std::move(base_table...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `logical_top`

```

export module infinity_core:logical_top;

```

[↑ Back to docs](logical_top_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `module`

```

export module infinity_core:logical_top;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `move`

```
                               bool total_hits_count_flag)
        : LogicalNode(node_id, LogicalNodeType::kTop), base_table_ref_(std::move(base_table...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `node_id`

```
public:
    inline explicit LogicalTop(u64 node_id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## O

### `OrderType`

```
                               std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                               std::vector<OrderType> or...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `offset_expression`

```
                               std::shared_ptr<BaseExpression> limit_expression,
                               std::shared_ptr<BaseExpression> offset...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `offset_expression_`

```
        : LogicalNode(node_id, LogicalNodeType::kTop), base_table_ref_(std::move(base_table_ref)), limit_expression_(std::move(limit_expression)),
   ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `order_by_types`

```
                               std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                               std::vector<OrderType> or...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `order_by_types_`

```
          offset_expression_(std::move(offset_expression)), sort_expressions_(std::move(sort_expressions)),
          order_by_types_(std::move(order_...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_top_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `public`

```

export class LogicalTop : public LogicalNode {
public:
```

[↑ Back to docs](logical_top_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalTop"; }

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_top_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `select_statement`

```
import internal_types;
import select_statement;
import data_type;
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `shared_ptr`

```
    inline explicit LogicalTop(u64 node_id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                             ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `sort_expressions`

```
                               std::shared_ptr<BaseExpression> offset_expression,
                               std::vector<std::shared_ptr<BaseExpre...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `sort_expressions_`

```
        : LogicalNode(node_id, LogicalNodeType::kTop), base_table_ref_(std::move(base_table_ref)), limit_expression_(std::move(limit_expression)),
   ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `std`

```
    inline explicit LogicalTop(u64 node_id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                             ...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_top_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `total_hits_count_flag`

```
                               std::vector<OrderType> order_by_types,
                               bool total_hits_count_flag)
        : LogicalNode...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `total_hits_count_flag_`

```
          offset_expression_(std::move(offset_expression)), sort_expressions_(std::move(sort_expressions)),
          order_by_types_(std::move(order_...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `u64`

```
public:
    inline explicit LogicalTop(u64 node_id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `vector`

```
                               std::shared_ptr<BaseExpression> offset_expression,
                               std::vector<std::shared_ptr<BaseExpre...
```

[↑ Back to docs](logical_top_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_top_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_top_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_top_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
