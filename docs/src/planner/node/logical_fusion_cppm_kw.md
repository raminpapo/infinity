# Keywords Index: logical_fusion.cppm

**Source:** `src/planner/node/logical_fusion.cppm`
**Total Keywords:** 101

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `BaseTableRef`

```
public:
    explicit LogicalFusion(u64 node_id, std::shared_ptr<BaseTableRef> base_table_ref, std::shared_ptr<FusionExpression> fusion_expr);

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `base_table_ref`

```
import :match_expression;
import :base_table_ref;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `base_table_ref_`

```
    std::vector<std::shared_ptr<LogicalNode>> other_children_{};
    std::shared_ptr<BaseTableRef> base_table_ref_{};
    std::shared_ptr<FusionExpres...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `ColumnBinding`

```

    std::vector<ColumnBinding> GetColumnBindings() const final { return left_node_->GetColumnBindings(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `class`

```

export class LogicalFusion : public LogicalNode {
public:
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `const`

```

    std::vector<ColumnBinding> GetColumnBindings() const final { return left_node_->GetColumnBindings(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## D

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return left_node_->GetOutputTypes(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `explicit`

```
public:
    explicit LogicalFusion(u64 node_id, std::shared_ptr<BaseTableRef> base_table_ref, std::shared_ptr<FusionExpression> fusion_expr);

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `export`

```

export module infinity_core:logical_fusion;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## F

### `FusionExpression`

```
public:
    explicit LogicalFusion(u64 node_id, std::shared_ptr<BaseTableRef> base_table_ref, std::shared_ptr<FusionExpression> fusion_expr);

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `final`

```

    std::vector<ColumnBinding> GetColumnBindings() const final { return left_node_->GetColumnBindings(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `fusion_expr`

```
import :logical_node;
import :fusion_expression;
import :match_expression;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `fusion_expr_`

```
    std::shared_ptr<BaseTableRef> base_table_ref_{};
    std::shared_ptr<FusionExpression> fusion_expr_{};
};
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `fusion_expression`

```
import :logical_node;
import :fusion_expression;
import :match_expression;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## G

### `GetColumnBindings`

```

    std::vector<ColumnBinding> GetColumnBindings() const final { return left_node_->GetColumnBindings(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return left_node_->GetOutputNames(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return left_node_->GetOutputTypes(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_fusion;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_fusion;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `inline`

```

    inline std::string name() final { return "LogicalFusion"; }

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `LogicalFusion`

```

export class LogicalFusion : public LogicalNode {
public:
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `LogicalNode`

```

export class LogicalFusion : public LogicalNode {
public:
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `left_node_`

```

    std::vector<ColumnBinding> GetColumnBindings() const final { return left_node_->GetColumnBindings(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `logical_fusion`

```

export module infinity_core:logical_fusion;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## M

### `match_expression`

```
import :fusion_expression;
import :match_expression;
import :base_table_ref;
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `module`

```

export module infinity_core:logical_fusion;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `node_id`

```
public:
    explicit LogicalFusion(u64 node_id, std::shared_ptr<BaseTableRef> base_table_ref, std::shared_ptr<FusionExpression> fusion_expr);

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `other_children_`

```

    std::vector<std::shared_ptr<LogicalNode>> other_children_{};
    std::shared_ptr<BaseTableRef> base_table_ref_{};
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `public`

```

export class LogicalFusion : public LogicalNode {
public:
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `return`

```

    std::vector<ColumnBinding> GetColumnBindings() const final { return left_node_->GetColumnBindings(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit LogicalFusion(u64 node_id, std::shared_ptr<BaseTableRef> base_table_ref, std::shared_ptr<FusionExpression> fusion_expr);

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `std`

```
public:
    explicit LogicalFusion(u64 node_id, std::shared_ptr<BaseTableRef> base_table_ref, std::shared_ptr<FusionExpression> fusion_expr);

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return left_node_->GetOutputNames(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `u64`

```
public:
    explicit LogicalFusion(u64 node_id, std::shared_ptr<BaseTableRef> base_table_ref, std::shared_ptr<FusionExpression> fusion_expr);

```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `vector`

```

    std::vector<ColumnBinding> GetColumnBindings() const final { return left_node_->GetColumnBindings(); };

```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_fusion_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_fusion_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
