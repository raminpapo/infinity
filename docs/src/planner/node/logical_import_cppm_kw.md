# Keywords Index: logical_import.cppm

**Source:** `src/planner/node/logical_import.cppm`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `bool`

```
                                  std::string file_path,
                                  bool header,
                                  char delimit...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `CopyFileType`

```
                                  char delimiter,
                                  CopyFileType type)
        : LogicalNode(node_id, LogicalNodeType:...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `char`

```
                                  bool header,
                                  char delimiter,
                                  CopyFileType type)
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `class`

```

export class LogicalImport : public LogicalNode {
public:
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `const`

```
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
                       ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_import_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `data_type`

```
import statement_common;
import data_type;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `delimiter`

```
                                  bool header,
                                  char delimiter,
                                  CopyFileType type)
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `delimiter_`

```
        : LogicalNode(node_id, LogicalNodeType::kImport), table_info_(table_info), file_type_(type), file_path_(std::move(file_path)),
          heade...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `explicit`

```
public:
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `export`

```

export module infinity_core:logical_import;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## F

### `FileType`

```
                                  char delimiter,
                                  CopyFileType type)
        : LogicalNode(node_id, LogicalNodeType:...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `false`

```
    std::string file_path_{};
    bool header_{false};
    char delimiter_{','};
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `file_path`

```
                                  const std::shared_ptr<TableInfo> &table_info,
                                  std::string file_path,
             ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `file_path_`

```
                                  CopyFileType type)
        : LogicalNode(node_id, LogicalNodeType::kImport), table_info_(table_info), file_type_(typ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `file_type_`

```
                                  CopyFileType type)
        : LogicalNode(node_id, LogicalNodeType::kImport), table_info_(table_info), file_type_(typ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## H

### `header`

```
                                  std::string file_path,
                                  bool header,
                                  char delimit...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `header_`

```
        : LogicalNode(node_id, LogicalNodeType::kImport), table_info_(table_info), file_type_(type), file_path_(std::move(file_path)),
          heade...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `import`

```

export module infinity_core:logical_import;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_import;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_import;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `inline`

```
public:
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `internal_types`

```

import internal_types;
import statement_common;
```

[↑ Back to docs](logical_import_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `LogicalImport`

```

export class LogicalImport : public LogicalNode {
public:
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `LogicalNode`

```

export class LogicalImport : public LogicalNode {
public:
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `LogicalNodeType`

```
                                  CopyFileType type)
        : LogicalNode(node_id, LogicalNodeType::kImport), table_info_(table_info), file_type_(typ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `logical_import`

```

export module infinity_core:logical_import;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_import_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `meta_info`

```
import :logical_node;
import :meta_info;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `module`

```

export module infinity_core:logical_import;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `move`

```
                                  CopyFileType type)
        : LogicalNode(node_id, LogicalNodeType::kImport), table_info_(table_info), file_type_(typ...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `node_id`

```
public:
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<TableInfo> table_info_{};
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `public`

```

export class LogicalImport : public LogicalNode {
public:
```

[↑ Back to docs](logical_import_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalImport"; }

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `shared_ptr`

```
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
                       ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import data_type;
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `std`

```
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
                       ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `string`

```
                                  const std::shared_ptr<TableInfo> &table_info,
                                  std::string file_path,
             ...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## T

### `TableInfo`

```
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
                       ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)

### `table_info`

```
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
                       ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `table_info_`

```
                                  CopyFileType type)
        : LogicalNode(node_id, LogicalNodeType::kImport), table_info_(table_info), file_type_(typ...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_import_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `u64`

```
public:
    explicit inline LogicalImport(u64 node_id,
                                  const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `vector`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_import_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_import_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
