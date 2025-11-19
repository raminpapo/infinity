# Keywords Index: logical_export.cppm

**Source:** `src/planner/node/logical_export.cppm`
**Total Keywords:** 130

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `block_index`

```
                           std::vector<u64> column_idx_array,
                           std::shared_ptr<BlockIndex> block_index);

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `block_index_`

```

    [[nodiscard]] std::shared_ptr<BlockIndex> block_index() const { return block_index_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `bool`

```
                           std::string file_path,
                           bool header,
                           char delimiter,
```

[↑ Back to docs](logical_export_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `CopyFileType`

```
                           char delimiter,
                           CopyFileType type,
                           size_t offset,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `char`

```
                           bool header,
                           char delimiter,
                           CopyFileType type,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `class`

```

export class LogicalExport : public LogicalNode {
public:
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `column_idx_array`

```
                           size_t row_limit,
                           std::vector<u64> column_idx_array,
                           std::shared_ptr<...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `column_idx_array_`

```

    [[nodiscard]] const std::vector<u64> &column_idx_array() const { return column_idx_array_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `const`

```
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
                           std::strin...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_export_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `default_db`

```

    std::string schema_name_{"default_db"};
    std::string table_name_{};
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `delimiter`

```
                           bool header,
                           char delimiter,
                           CopyFileType type,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `delimiter_`

```

    [[nodiscard]] char delimiter() const { return delimiter_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `explicit`

```
public:
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `export`

```

export module infinity_core:logical_export;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## F

### `FileType`

```
                           char delimiter,
                           CopyFileType type,
                           size_t offset,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `false`

```
    std::string file_path_{};
    bool header_{false};
    char delimiter_{','};
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `file_path`

```
                           std::string table_name,
                           std::string file_path,
                           bool header,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `file_path_`

```

    [[nodiscard]] inline const std::string &file_path() const { return file_path_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `file_type_`

```

    [[nodiscard]] CopyFileType FileType() const { return file_type_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## H

### `header`

```
                           std::string file_path,
                           bool header,
                           char delimiter,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `header_`

```

    [[nodiscard]] bool header() const { return header_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_export;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_export;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `inline`

```

    inline std::string name() final { return "LogicalExport"; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;
import statement_common;
```

[↑ Back to docs](logical_export_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `LogicalExport`

```

export class LogicalExport : public LogicalNode {
public:
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `LogicalNode`

```

export class LogicalExport : public LogicalNode {
public:
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `limit_`

```

    [[nodiscard]] size_t limit() const { return limit_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `logical_export`

```

export module infinity_core:logical_export;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_export_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `meta_info`

```
import :logical_node;
import :meta_info;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `module`

```

export module infinity_core:logical_export;

```

[↑ Back to docs](logical_export_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `node_id`

```
public:
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `offset`

```
                           CopyFileType type,
                           size_t offset,
                           size_t limit,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `offset_`

```

    [[nodiscard]] size_t offset() const { return offset_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `override`

```

    ~LogicalExport() override;

```

[↑ Back to docs](logical_export_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<TableInfo> table_info_{};
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `public`

```

export class LogicalExport : public LogicalNode {
public:
```

[↑ Back to docs](logical_export_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalExport"; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `row_limit`

```
                           size_t limit,
                           size_t row_limit,
                           std::vector<u64> column_idx_array,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `row_limit_`

```

    [[nodiscard]] size_t row_limit() const { return row_limit_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `schema_name`

```
                           const std::shared_ptr<TableInfo> &table_info,
                           std::string schema_name,
                         ...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `schema_name_`

```

    [[nodiscard]] inline const std::string &schema_name() const { return schema_name_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `shared_ptr`

```
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
                           std::strin...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `size_t`

```
                           CopyFileType type,
                           size_t offset,
                           size_t limit,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `std`

```
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
                           std::strin...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `string`

```
                           const std::shared_ptr<TableInfo> &table_info,
                           std::string schema_name,
                         ...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `struct`

```

struct BlockIndex;

```

[↑ Back to docs](logical_export_cppm_docs.md)


## T

### `TableInfo`

```
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
                           std::strin...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `table_info`

```
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
                           std::strin...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `table_info_`

```

    const std::shared_ptr<TableInfo> &table_info() const { return table_info_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `table_name`

```
                           std::string schema_name,
                           std::string table_name,
                           std::string file_pat...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `table_name_`

```

    [[nodiscard]] inline const std::string &table_name() const { return table_name_; }

```

[↑ Back to docs](logical_export_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_export_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `u64`

```
public:
    explicit LogicalExport(u64 node_id,
                           const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `vector`

```
                           size_t row_limit,
                           std::vector<u64> column_idx_array,
                           std::shared_ptr<...
```

[↑ Back to docs](logical_export_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_export_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
