# Keywords Index: logical_alter.cppm

**Source:** `src/planner/node/logical_alter.cppm`
**Total Keywords:** 118

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `AlterStatementType`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `alter_statement`

```
import data_type;
import alter_statement;
import column_def;
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `ColumnBinding`

```

    std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `ColumnDef`

```
public:
    LogicalAddColumns(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::vector<std::shared_ptr<ColumnDef>> column_defs)
        ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `class`

```

export class LogicalAlter : public LogicalNode {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `column_def`

```
import alter_statement;
import column_def;
import statement_common;
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `column_defs`

```
public:
    LogicalAddColumns(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::vector<std::shared_ptr<ColumnDef>> column_defs)
        ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `column_defs_`

```
    LogicalAddColumns(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::vector<std::shared_ptr<ColumnDef>> column_defs)
        : Logica...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `column_name`

```
public:
    LogicalDropColumns(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::vector<std::string> column_name)
        : LogicalAlter...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `column_names_`

```
    LogicalDropColumns(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::vector<std::string> column_name)
        : LogicalAlter(node_id...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `const`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## D

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import alter_statement;
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `export`

```

export module infinity_core:logical_alter;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `final`

```

    std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## G

### `GetColumnBindings`

```

    std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `InitParameter`

```
                      std::string index_name,
                      std::vector<std::unique_ptr<InitParameter>> opt_params)
        : LogicalAlter(nod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `index_name`

```
                      const std::shared_ptr<TableInfo> &table_info,
                      std::string index_name,
                      std::vector<st...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `index_name_`

```
                      std::vector<std::unique_ptr<InitParameter>> opt_params)
        : LogicalAlter(node_id, table_info, AlterStatementType::kAlterIn...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_alter;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_alter;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `LogicalAddColumns`

```

export class LogicalAddColumns : public LogicalAlter {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `LogicalAlter`

```

export class LogicalAlter : public LogicalNode {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `LogicalAlterIndex`

```

export class LogicalAlterIndex : public LogicalAlter {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `LogicalDropColumns`

```

export class LogicalDropColumns : public LogicalAlter {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `LogicalNode`

```

export class LogicalAlter : public LogicalNode {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `LogicalNodeType`

```
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNodeType::k...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `LogicalRenameTable`

```

export class LogicalRenameTable : public LogicalAlter {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `logical_alter`

```

export module infinity_core:logical_alter;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `meta_info`

```
import :logical_node;
import :meta_info;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `module`

```

export module infinity_core:logical_alter;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `move`

```
    LogicalRenameTable(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::string new_table_name)
        : LogicalAlter(node_id, table_in...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## N

### `name`

```
import statement_common;
namespace infinity {

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `namespace`

```
import statement_common;
namespace infinity {

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `new_table_name`

```
public:
    LogicalRenameTable(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::string new_table_name)
        : LogicalAlter(node_id, ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `new_table_name_`

```
    LogicalRenameTable(u64 node_id, const std::shared_ptr<TableInfo> &table_info, std::string new_table_name)
        : LogicalAlter(node_id, table_in...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `node_id`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `opt_params`

```
                      std::string index_name,
                      std::vector<std::unique_ptr<InitParameter>> opt_params)
        : LogicalAlter(nod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `opt_params_`

```
                      std::vector<std::unique_ptr<InitParameter>> opt_params)
        : LogicalAlter(node_id, table_info, AlterStatementType::kAlterIn...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `public`

```

export class LogicalAlter : public LogicalNode {
public:
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `return`

```

    std::string name() final { return "LogicalRenameTable"; }

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `shared_ptr`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `space`

```
import statement_common;
namespace infinity {

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
namespace infinity {
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `std`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)


## T

### `TableInfo`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `table_info`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `table_info_`

```
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNodeType::k...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `type_`

```
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNodeType::k...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `u64`

```
public:
    LogicalAlter(u64 node_id, const std::shared_ptr<TableInfo> &table_info, AlterStatementType type)
        : LogicalNode(node_id, LogicalNod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `unique_ptr`

```
                      std::string index_name,
                      std::vector<std::unique_ptr<InitParameter>> opt_params)
        : LogicalAlter(nod...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `vector`

```

    std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_alter_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_alter_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_alter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
