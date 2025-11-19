# Keywords Index: logical_show.cppm

**Source:** `src/planner/node/logical_show.cppm`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_show_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `BlockID`

```
                         std::optional<SegmentID> segment_id = std::nullopt,
                         std::optional<BlockID> block_id = std::nullopt,
...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `block_id`

```
                         std::optional<SegmentID> segment_id = std::nullopt,
                         std::optional<BlockID> block_id = std::nullopt,
...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `block_id_`

```
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(schema_name)), object_name_(std::move(object_name)),
...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `bool`

```
                         std::optional<std::string> function_name = std::nullopt,
                         bool show_nullable = true)
        : Logica...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `ChunkID`

```
                         std::optional<BlockID> block_id = std::nullopt,
                         std::optional<ChunkID> chunk_id = std::nullopt,
    ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `ColumnID`

```
                         std::optional<ChunkID> chunk_id = std::nullopt,
                         std::optional<ColumnID> column_id = std::nullopt,
  ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `chunk_id`

```
                         std::optional<BlockID> block_id = std::nullopt,
                         std::optional<ChunkID> chunk_id = std::nullopt,
    ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `chunk_id_`

```
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(schema_name)), object_name_(std::move(object_name)),
...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `class`

```

export class LogicalShow : public LogicalNode {
public:
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `collection`

```
    std::string schema_name_;
    std::optional<std::string> object_name_; // It could be table/collection/view name
    u64 table_index_{};
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `column_id`

```
                         std::optional<ChunkID> chunk_id = std::nullopt,
                         std::optional<ColumnID> column_id = std::nullopt,
  ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `column_id_`

```
          table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id), block_id_(block_id), chunk_id_(chunk_id),
          co...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `could`

```
    std::string schema_name_;
    std::optional<std::string> object_name_; // It could be table/collection/view name
    u64 table_index_{};
```

[↑ Back to docs](logical_show_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `explicit`

```
public:
    explicit LogicalShow(u64 node_id,
                         ShowStmtType type,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `export`

```

export module infinity_core:logical_show;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `file_path`

```
                         u64 table_index,
                         std::optional<std::string> file_path = std::nullopt,
                         std::...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `file_path_`

```
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(schema_name)), object_name_(std::move(object_name)),
...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `function_name`

```
                         std::optional<u64> txn_id = std::nullopt,
                         std::optional<std::string> function_name = std::nullopt,
 ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `function_name_`

```
          table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id), block_id_(block_id), chunk_id_(chunk_id),
          co...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_show_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `index_name`

```
                         std::optional<ColumnID> column_id = std::nullopt,
                         std::optional<std::string> index_name = std::nullo...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `index_name_`

```
          table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id), block_id_(block_id), chunk_id_(chunk_id),
          co...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_show;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_show;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `inline`

```

    inline std::string name() final { return "LogicalShow"; }

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import show_statement;
```

[↑ Back to docs](logical_show_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `LogicalNode`

```

export class LogicalShow : public LogicalNode {
public:
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `LogicalNodeType`

```
                         bool show_nullable = true)
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(s...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `LogicalShow`

```

export class LogicalShow : public LogicalNode {
public:
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `logical_show`

```

export module infinity_core:logical_show;

```

[↑ Back to docs](logical_show_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `module`

```

export module infinity_core:logical_show;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `move`

```
                         bool show_nullable = true)
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(s...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `node_id`

```
public:
    explicit LogicalShow(u64 node_id,
                         ShowStmtType type,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `nullopt`

```
                         u64 table_index,
                         std::optional<std::string> file_path = std::nullopt,
                         std::...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## O

### `object_name`

```
                         std::string schema_name,
                         std::optional<std::string> object_name,
                         u64 table_...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `object_name_`

```
                         bool show_nullable = true)
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(s...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `optional`

```
                         std::string schema_name,
                         std::optional<std::string> object_name,
                         u64 table_...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_show_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `private`

```

private:
    ShowStmtType show_type_{ShowStmtType::kInvalid};
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `public`

```

export class LogicalShow : public LogicalNode {
public:
```

[↑ Back to docs](logical_show_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalShow"; }

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_show_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `SegmentID`

```
                         std::optional<std::string> file_path = std::nullopt,
                         std::optional<SegmentID> segment_id = std::null...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `ShowStmtType`

```

export std::string ToString(ShowStmtType type);

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `schema_name`

```
                         ShowStmtType type,
                         std::string schema_name,
                         std::optional<std::string> obje...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `schema_name_`

```
                         bool show_nullable = true)
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(s...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `segment_id`

```
                         std::optional<std::string> file_path = std::nullopt,
                         std::optional<SegmentID> segment_id = std::null...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `segment_id_`

```
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(schema_name)), object_name_(std::move(object_name)),
...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `session_id`

```
                         std::optional<std::string> index_name = std::nullopt,
                         std::optional<TransactionID> session_id = std:...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `session_id_`

```
          table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id), block_id_(block_id), chunk_id_(chunk_id),
          co...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `shared_ptr`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `show_nullable`

```
                         std::optional<std::string> function_name = std::nullopt,
                         bool show_nullable = true)
        : Logica...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `show_nullable_`

```
          column_id_(column_id), index_name_(index_name), session_id_(session_id), txn_id_(txn_id), function_name_(function_name),
          show_null...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `show_statement`

```
import internal_types;
import show_statement;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `show_type`

```
                         bool show_nullable = true)
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(s...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `show_type_`

```
                         bool show_nullable = true)
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(s...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `std`

```

export std::string ToString(ShowStmtType type);

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `string`

```

export std::string ToString(ShowStmtType type);

```

[↑ Back to docs](logical_show_cppm_docs.md)


## T

### `ToString`

```

export std::string ToString(ShowStmtType type);

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `TransactionID`

```
                         std::optional<std::string> index_name = std::nullopt,
                         std::optional<TransactionID> session_id = std:...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `table`

```
                         std::optional<std::string> object_name,
                         u64 table_index,
                         std::optional<std:...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `table_index`

```
                         std::optional<std::string> object_name,
                         u64 table_index,
                         std::optional<std:...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `table_index_`

```
        : LogicalNode(node_id, LogicalNodeType::kShow), show_type_(type), schema_name_(std::move(schema_name)), object_name_(std::move(object_name)),
...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `transaction_id`

```

    [[nodiscard]] inline const std::optional<TransactionID> transaction_id() const { return txn_id_; }

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `true`

```
                         std::optional<std::string> function_name = std::nullopt,
                         bool show_nullable = true)
        : Logica...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `txn_id`

```
                         std::optional<TransactionID> session_id = std::nullopt,
                         std::optional<u64> txn_id = std::nullopt,
  ...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `txn_id_`

```
          table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id), block_id_(block_id), chunk_id_(chunk_id),
          co...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_show_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `u64`

```
public:
    explicit LogicalShow(u64 node_id,
                         ShowStmtType type,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `vector`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_show_cppm_docs.md)

### `view`

```
    std::string schema_name_;
    std::optional<std::string> object_name_; // It could be table/collection/view name
    u64 table_index_{};
```

[↑ Back to docs](logical_show_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_show_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_show_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_show_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
