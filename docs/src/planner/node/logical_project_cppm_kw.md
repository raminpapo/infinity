# Keywords Index: logical_project.cppm

**Source:** `src/planner/node/logical_project.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_project_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `BaseExpression`

```
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
                          u...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `base_expression`

```
import :logical_node;
import :base_expression;
import :highlighter;
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `bool`

```

    bool total_hits_count_flag_{false};
};
```

[↑ Back to docs](logical_project_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `class`

```

export class LogicalProject : public LogicalNode {
public:
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_project_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `data_type`

```

import data_type;
import third_party;
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `export`

```

export module infinity_core:logical_project;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `expressions`

```
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
                          u...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `expressions_`

```
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        : LogicalNode(node_id, LogicalNodeType::kProject...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## F

### `false`

```

    bool total_hits_count_flag_{false};
};
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `fmt`

```

    inline std::string name() final { return fmt::format("logical_project_{}", std::to_string(table_index_)); }

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `format`

```

    inline std::string name() final { return fmt::format("logical_project_{}", std::to_string(table_index_)); }

```

[↑ Back to docs](logical_project_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## H

### `HighlightInfo`

```
                          u64 projection_index,
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `highlight_columns`

```
                          u64 projection_index,
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `highlight_columns_`

```
        : LogicalNode(node_id, LogicalNodeType::kProjection), expressions_(std::move(expressions)), table_index_(projection_index),
          highligh...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `highlighter`

```
import :base_expression;
import :highlighter;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_project_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_project;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_project;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `inline`

```
public:
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `internal_types`

```
import third_party;
import internal_types;

```

[↑ Back to docs](logical_project_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `LogicalNode`

```

export class LogicalProject : public LogicalNode {
public:
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `LogicalNodeType`

```
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        : LogicalNode(node_id, LogicalNodeType::kProject...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `LogicalProject`

```

export class LogicalProject : public LogicalNode {
public:
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `logical_project`

```

export module infinity_core:logical_project;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `logical_project_`

```

    inline std::string name() final { return fmt::format("logical_project_{}", std::to_string(table_index_)); }

```

[↑ Back to docs](logical_project_cppm_docs.md)


## M

### `map`

```
                          u64 projection_index,
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `module`

```

export module infinity_core:logical_project;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `move`

```
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        : LogicalNode(node_id, LogicalNodeType::kProject...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `node_id`

```
public:
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_project_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `projection_index`

```
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
                          u64 projection_index,
                  ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `public`

```

export class LogicalProject : public LogicalNode {
public:
```

[↑ Back to docs](logical_project_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `return`

```

    inline std::string name() final { return fmt::format("logical_project_{}", std::to_string(table_index_)); }

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_project_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `shared_ptr`

```
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
                          u...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `size_t`

```
                          u64 projection_index,
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `std`

```
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
                          u...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `table_index_`

```
                          std::map<size_t, std::shared_ptr<HighlightInfo>> highlight_columns)
        : LogicalNode(node_id, LogicalNodeType::kProject...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `third_party`

```
import data_type;
import third_party;
import internal_types;
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `to_string`

```

    inline std::string name() final { return fmt::format("logical_project_{}", std::to_string(table_index_)); }

```

[↑ Back to docs](logical_project_cppm_docs.md)

### `total_hits_count_flag_`

```

    bool total_hits_count_flag_{false};
};
```

[↑ Back to docs](logical_project_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `u64`

```
public:
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `vector`

```
    inline LogicalProject(u64 node_id,
                          std::vector<std::shared_ptr<BaseExpression>> expressions,
                          u...
```

[↑ Back to docs](logical_project_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_project_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_project_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_project_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
