# Keywords Index: logical_insert.cppm

**Source:** `src/planner/node/logical_insert.cppm`
**Total Keywords:** 133

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `BaseExpression`

```
                                  u64 table_index,
                                  std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `Bitmap`

```
                // Embedding
                // Bitmap
                // Decimal
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `base_expression`

```
import :logical_node;
import :base_expression;
import :meta_info;
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `bool`

```
    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return le...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `break`

```
                default:
                    break;
            }
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `Check`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `child`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `class`

```

export class LogicalInsert : public LogicalNode {
public:
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `Decimal`

```
                // Bitmap
                // Decimal
                default:
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `default`

```
                // Decimal
                default:
                    break;
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `direct`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## E

### `Embedding`

```
            switch (from.type()) {
                // Embedding
                // Bitmap
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `explicit`

```
public:
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `export`

```

export module infinity_core:logical_insert;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `from`

```
public:
    static bool NeedCastInInsert(const DataType &from, const DataType &to) {
        if (from.type() == to.type()) {
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `get`

```
    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return le...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## H

### `has`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `has_select_source`

```
    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return le...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_insert;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_insert;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `inline`

```
public:
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `insert`

```

export module infinity_core:logical_insert;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `LogicalInsert`

```

export class LogicalInsert : public LogicalNode {
public:
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `LogicalNode`

```

export class LogicalInsert : public LogicalNode {
public:
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `LogicalNodeType`

```
                                  std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list)
        : LogicalNode(node_id, LogicalNodeType...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `left_node_`

```
    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return le...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `logical_insert`

```

export module infinity_core:logical_insert;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `meta_info`

```
import :base_expression;
import :meta_info;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `module`

```

export module infinity_core:logical_insert;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `move`

```
                                  std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list)
        : LogicalNode(node_id, LogicalNodeType...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## N

### `NeedCastInInsert`

```
public:
    static bool NeedCastInInsert(const DataType &from, const DataType &to) {
        if (from.type() == to.type()) {
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `node_id`

```
public:
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `nullptr`

```
    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return le...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<TableInfo> table_info_{};
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `public`

```

export class LogicalInsert : public LogicalNode {
public:
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalInsert"; }

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## S

### `SELECT`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `set_value_list`

```

    inline void set_value_list(const std::vector<std::vector<std::shared_ptr<BaseExpression>>> &value_list) { value_list_ = value_list; }

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `shared_ptr`

```
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
                              ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `source`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `static`

```
public:
    static bool NeedCastInInsert(const DataType &from, const DataType &to) {
        if (from.type() == to.type()) {
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `std`

```
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
                              ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `switch`

```
        if (from.type() == to.type()) {
            switch (from.type()) {
                // Embedding
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## T

### `TableInfo`

```
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
                              ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `table_index`

```
                                  std::shared_ptr<TableInfo> table_info,
                                  u64 table_index,
                          ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `table_index_`

```
        : LogicalNode(node_id, LogicalNodeType::kInsert), table_info_(std::move(table_info)), value_list_(std::move(value_list)),
          table_inde...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `table_info`

```
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
                              ...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `table_info_`

```
                                  std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list)
        : LogicalNode(node_id, LogicalNodeType...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `u64`

```
public:
    explicit inline LogicalInsert(u64 node_id,
                                  std::shared_ptr<TableInfo> table_info,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `uses`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `value_list`

```
                                  u64 table_index,
                                  std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `value_list_`

```
                                  std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list)
        : LogicalNode(node_id, LogicalNodeType...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `values`

```

    // Check if this insert uses a SELECT source (has child node) or direct values
    [[nodiscard]] inline bool has_select_source() const { return l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `vector`

```
                                  u64 table_index,
                                  std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_l...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `void`

```

    inline void set_value_list(const std::vector<std::vector<std::shared_ptr<BaseExpression>>> &value_list) { value_list_ = value_list; }

```

[↑ Back to docs](logical_insert_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_insert_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_insert_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
