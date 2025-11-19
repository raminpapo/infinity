# Keywords Index: logical_update.cppm

**Source:** `src/planner/node/logical_update.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `all_columns_in_table`

```
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &update_columns,
                  const std::vector<std::shar...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `all_columns_in_table_`

```
        : LogicalNode(node_id, LogicalNodeType::kUpdate), table_info_(std::move(table_info)), update_columns_(update_columns),
          all_columns_i...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `BaseExpression`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `base_expression`

```
import :meta_info;
import :base_expression;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `blocks`

```
    std::vector<std::shared_ptr<BaseExpression>> all_columns_in_table_{};            // columns in the table
    std::vector<std::shared_ptr<BaseExpre...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `Column`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `class`

```

export class LogicalUpdate final : public LogicalNode {

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :meta_info;
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `columns`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `const`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_update_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## E

### `Expression`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `export`

```

export module infinity_core:logical_update;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `final`

```

export class LogicalUpdate final : public LogicalNode {

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `final_result_columns`

```
                  const std::vector<std::shared_ptr<BaseExpression>> &all_columns_in_table,
                  const std::vector<std::shared_ptr<BaseEx...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `final_result_columns_`

```
        : LogicalNode(node_id, LogicalNodeType::kUpdate), table_info_(std::move(table_info)), update_columns_(update_columns),
          all_columns_i...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `import`

```

import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_update;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_update;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `inline`

```

    inline std::string name() final { return "LogicalUpdate"; }

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_update_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `LogicalNode`

```

export class LogicalUpdate final : public LogicalNode {

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `LogicalNodeType`

```
                  const std::vector<std::shared_ptr<BaseExpression>> &final_result_columns)
        : LogicalNode(node_id, LogicalNodeType::kUpdate), ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `LogicalUpdate`

```

export class LogicalUpdate final : public LogicalNode {

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `logical_node`

```

import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `logical_update`

```

export module infinity_core:logical_update;

```

[↑ Back to docs](logical_update_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `meta_info`

```
import :column_binding;
import :meta_info;
import :base_expression;
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `module`

```

export module infinity_core:logical_update;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `move`

```
                  const std::vector<std::shared_ptr<BaseExpression>> &final_result_columns)
        : LogicalNode(node_id, LogicalNodeType::kUpdate), ...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `new`

```
    std::vector<std::shared_ptr<BaseExpression>> all_columns_in_table_{};            // columns in the table
    std::vector<std::shared_ptr<BaseExpre...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `node_id`

```
public:
    LogicalUpdate(u64 node_id,
                  std::shared_ptr<TableInfo> table_info,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_cppm_docs.md)


## P

### `pair`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `public`

```

export class LogicalUpdate final : public LogicalNode {

```

[↑ Back to docs](logical_update_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalUpdate"; }

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `shared_ptr`

```
    LogicalUpdate(u64 node_id,
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::sha...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `size_t`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `std`

```
    LogicalUpdate(u64 node_id,
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::sha...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)


## T

### `TableInfo`

```
    LogicalUpdate(u64 node_id,
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::sha...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_update_cppm_docs.md)

### `table`

```
    LogicalUpdate(u64 node_id,
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::sha...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `table_info`

```
    LogicalUpdate(u64 node_id,
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::sha...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `table_info_`

```
                  const std::vector<std::shared_ptr<BaseExpression>> &final_result_columns)
        : LogicalNode(node_id, LogicalNodeType::kUpdate), ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `u64`

```
public:
    LogicalUpdate(u64 node_id,
                  std::shared_ptr<TableInfo> table_info,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `update_columns`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `update_columns_`

```
                  const std::vector<std::shared_ptr<BaseExpression>> &final_result_columns)
        : LogicalNode(node_id, LogicalNodeType::kUpdate), ...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `vector`

```
                  std::shared_ptr<TableInfo> table_info,
                  const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &upda...
```

[↑ Back to docs](logical_update_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_update_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
