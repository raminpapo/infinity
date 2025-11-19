# Keywords Index: physical_alter.cppm

**Source:** `src/executor/operator/physical_alter.cppm`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `AlterStatementType`

```
    explicit PhysicalAlter(const std::shared_ptr<TableInfo> &table_info,
                           AlterStatementType type,
                         ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `alter_statement`

```
import data_type;
import alter_statement;
import column_def;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_alter_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `ColumnDef`

```
    PhysicalAddColumns(const std::shared_ptr<TableInfo> &table_info,
                       const std::vector<std::shared_ptr<ColumnDef>> &column_defs...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `class`

```

export class PhysicalAlter : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `column_def`

```
import alter_statement;
import column_def;
import constant_expr;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `column_defs`

```
    PhysicalAddColumns(const std::shared_ptr<TableInfo> &table_info,
                       const std::vector<std::shared_ptr<ColumnDef>> &column_defs...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `column_defs_`

```
        : PhysicalAlter(table_info, AlterStatementType::kAddColumns, std::move(output_names), std::move(output_types), id, load_metas),
          colu...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `column_names`

```
    PhysicalDropColumns(const std::shared_ptr<TableInfo> &table_info,
                        const std::vector<std::string> &column_names,
          ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `column_names_`

```
        : PhysicalAlter(table_info, AlterStatementType::kDropColumns, std::move(output_names), std::move(output_types), id, load_metas),
          col...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `const`

```
import column_def;
import constant_expr;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `constant_expr`

```
import column_def;
import constant_expr;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## D

### `DataType`

```
                           std::shared_ptr<std::vector<std::string>> output_names,
                           std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import alter_statement;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `default`

```

    ~PhysicalAlter() override = default;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalAlter(const std::shared_ptr<TableInfo> &table_info,
                           AlterStatementType type,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `export`

```

export module infinity_core:physical_alter;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `final`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `InitParameter`

```
                       std::string index_name,
                       std::vector<std::unique_ptr<InitParameter>> opt_params,
                       s...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `index_name`

```
    PhysicalAlterIndex(const std::shared_ptr<TableInfo> &table_info,
                       std::string index_name,
                       std::vector...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `index_name_`

```
        : PhysicalAlter(table_info, AlterStatementType::kAlterIndex, std::move(output_names), std::move(output_types), id, load_metas),
          inde...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_alter;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_alter;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `LoadMeta`

```
                           u64 id,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOp...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `load_meta`

```
import :physical_operator_type;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `load_metas`

```
                           u64 id,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOp...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :meta_info;
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `meta_info`

```
import :logger;
import :meta_info;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `module`

```

export module infinity_core:physical_alter;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `move`

```
        : PhysicalOperator(PhysicalOperatorType::kAlter, nullptr, nullptr, id, load_metas), table_info_(table_info),
          output_names_(std::move...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `new_table_name`

```
    PhysicalRenameTable(const std::shared_ptr<TableInfo> &table_info,
                        std::string &&new_table_name,
                        st...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `new_table_name_`

```
        : PhysicalAlter(table_info, AlterStatementType::kRenameTable, std::move(output_names), std::move(output_types), id, load_metas),
          new...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `nullptr`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kAlter, nullptr, nullpt...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `opt_params`

```
                       std::string index_name,
                       std::vector<std::unique_ptr<InitParameter>> opt_params,
                       s...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `opt_params_`

```
        : PhysicalAlter(table_info, AlterStatementType::kAlterIndex, std::move(output_names), std::move(output_types), id, load_metas),
          inde...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `output_names`

```
                           AlterStatementType type,
                           std::shared_ptr<std::vector<std::string>> output_names,
               ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `output_names_`

```
        : PhysicalOperator(PhysicalOperatorType::kAlter, nullptr, nullptr, id, load_metas), table_info_(table_info),
          output_names_(std::move...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `output_types`

```
                           std::shared_ptr<std::vector<std::string>> output_names,
                           std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `output_types_`

```
        : PhysicalOperator(PhysicalOperatorType::kAlter, nullptr, nullptr, id, load_metas), table_info_(table_info),
          output_names_(std::move...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `override`

```

    ~PhysicalAlter() override = default;

```

[↑ Back to docs](physical_alter_cppm_docs.md)


## P

### `PhysicalAddColumns`

```

export class PhysicalAddColumns final : public PhysicalAlter {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `PhysicalAlter`

```

export class PhysicalAlter : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `PhysicalAlterIndex`

```

export class PhysicalAlterIndex final : public PhysicalAlter {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `PhysicalDropColumns`

```

export class PhysicalDropColumns final : public PhysicalAlter {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalAlter : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `PhysicalOperatorType`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kAlter, nullptr, nullpt...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `PhysicalRenameTable`

```

export class PhysicalRenameTable final : public PhysicalAlter {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `physical_alter`

```

export module infinity_core:physical_alter;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :load_meta;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `private`

```

private:
    std::string new_table_name_;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `protected`

```

protected:
    AlterStatementType type_;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `public`

```

export class PhysicalAlter : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit PhysicalAlter(const std::shared_ptr<TableInfo> &table_info,
                           AlterStatementType type,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `std`

```
public:
    explicit PhysicalAlter(const std::shared_ptr<TableInfo> &table_info,
                           AlterStatementType type,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `string`

```
                           AlterStatementType type,
                           std::shared_ptr<std::vector<std::string>> output_names,
               ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## T

### `TableInfo`

```
public:
    explicit PhysicalAlter(const std::shared_ptr<TableInfo> &table_info,
                           AlterStatementType type,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `table_info`

```
public:
    explicit PhysicalAlter(const std::shared_ptr<TableInfo> &table_info,
                           AlterStatementType type,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `table_info_`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kAlter, nullptr, nullpt...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :load_meta;
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `type_`

```
protected:
    AlterStatementType type_;
    std::shared_ptr<TableInfo> table_info_{};
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `u64`

```
                           std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                           u64 id,
                  ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `unique_ptr`

```
                       std::string index_name,
                       std::vector<std::unique_ptr<InitParameter>> opt_params,
                       s...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `vector`

```
                           AlterStatementType type,
                           std::shared_ptr<std::vector<std::string>> output_names,
               ...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_alter_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_alter_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
