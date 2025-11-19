# Keywords Index: logical_export_impl.cpp

**Source:** `src/planner/node/logical_export_impl.cpp`
**Total Keywords:** 135

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `BVECS`

```
        }
        case CopyFileType::kBVECS: {
            ss << "(BVECS) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `BlockIndex`

```
                             std::vector<u64> column_idx_array,
                             std::shared_ptr<BlockIndex> block_index)
    : LogicalNod...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `block_index`

```
import :column_binding;
import :block_index;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `block_index_`

```
      table_name_(std::move(table_name)), file_path_(std::move(file_path)), header_(header), delimiter_(delimiter), file_type_(type), offset_(offset),...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `bool`

```
                             std::string file_path,
                             bool header,
                             char delimiter,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `break`

```
            ss << "(CSV) ";
            break;
        }
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `CSR`

```
        }
        case CopyFileType::kCSR: {
            ss << "(CSR) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `CSV`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            ss << "(CSV) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalExport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `CopyFileType`

```
                             char delimiter,
                             CopyFileType type,
                             size_t offset,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `case`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            ss << "(CSV) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `char`

```
                             bool header,
                             char delimiter,
                             CopyFileType type,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `column_binding`

```
import :logical_export;
import :column_binding;
import :block_index;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `column_idx_array`

```
                             size_t row_limit,
                             std::vector<u64> column_idx_array,
                             std::share...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `column_idx_array_`

```
      table_name_(std::move(table_name)), file_path_(std::move(file_path)), header_(header), delimiter_(delimiter), file_type_(type), offset_(offset),...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `const`

```
LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
                             std:...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalExport::GetOutputTypes() const {
    return std::make_shared<std::vector<std::shared_p...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `default`

```

LogicalExport::~LogicalExport() = default;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `delimiter`

```
                             bool header,
                             char delimiter,
                             CopyFileType type,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `delimiter_`

```
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), schema_name_(std::move(schema_name)),
      table_name_(std::move(table...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## E

### `Export`

```

LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## F

### `FVECS`

```
        }
        case CopyFileType::kFVECS: {
            ss << "(FVECS) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `file_path`

```
                             std::string table_name,
                             std::string file_path,
                             bool header,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `file_path_`

```
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), schema_name_(std::move(schema_name)),
      table_name_(std::move(table...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `file_type_`

```
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), schema_name_(std::move(schema_name)),
      table_name_(std::move(table...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `from`

```
    ss << std::string(space, ' ') << "-> "
       << "Export from: " << file_path_;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalExport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalExport::GetOutputNames() const { return std::make_shared<std::vector<std::string>>(); }

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalExport::GetOutputTypes() const {
    return std::make_shared<std::vector<std::shared_p...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## H

### `header`

```
                             std::string file_path,
                             bool header,
                             char delimiter,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `header_`

```
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), schema_name_(std::move(schema_name)),
      table_name_(std::move(table...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `Invalid`

```
        }
        case CopyFileType::kInvalid: {
            ss << "(Invalid) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `i64`

```

std::string LogicalExport::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `import`

```

import :logical_export;
import :column_binding;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_export.impl;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_export.impl;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import statement_common;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## J

### `JSON`

```
        }
        case CopyFileType::kJSON: {
            ss << "(JSON) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `JSONL`

```
        }
        case CopyFileType::kJSONL: {
            ss << "(JSONL) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `LogicalExport`

```

LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `LogicalNode`

```
                             std::shared_ptr<BlockIndex> block_index)
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), s...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `LogicalNodeType`

```
                             std::shared_ptr<BlockIndex> block_index)
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), s...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `limit_`

```
      table_name_(std::move(table_name)), file_path_(std::move(file_path)), header_(header), delimiter_(delimiter), file_type_(type), offset_(offset),...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `logical_export`

```

module infinity_core:logical_export.impl;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## M

### `make_shared`

```

std::shared_ptr<std::vector<std::string>> LogicalExport::GetOutputNames() const { return std::make_shared<std::vector<std::string>>(); }

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_export.impl;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `move`

```
                             std::shared_ptr<BlockIndex> block_index)
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), s...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `node_id`

```

LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `offset`

```
                             CopyFileType type,
                             size_t offset,
                             size_t limit,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `offset_`

```
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), schema_name_(std::move(schema_name)),
      table_name_(std::move(table...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## P

### `PARQUET`

```
        }
        case CopyFileType::kPARQUET: {
            ss << "(PARQUET) ";
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `return`

```

std::vector<ColumnBinding> LogicalExport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `row_limit`

```
                             size_t limit,
                             size_t row_limit,
                             std::vector<u64> column_idx_arr...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `row_limit_`

```
      table_name_(std::move(table_name)), file_path_(std::move(file_path)), header_(header), delimiter_(delimiter), file_type_(type), offset_(offset),...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `schema_name`

```
                             const std::shared_ptr<TableInfo> &table_info,
                             std::string schema_name,
                     ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `schema_name_`

```
                             std::shared_ptr<BlockIndex> block_index)
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), s...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `shared_ptr`

```
LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
                             std:...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `size`

```
                             CopyFileType type,
                             size_t offset,
                             size_t limit,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `size_t`

```
                             CopyFileType type,
                             size_t offset,
                             size_t limit,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import data_type;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `string`

```
                             const std::shared_ptr<TableInfo> &table_info,
                             std::string schema_name,
                     ...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalExport::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `switch`

```

    switch (file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## T

### `TableInfo`

```
LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
                             std:...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `ToString`

```

std::string LogicalExport::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `table_info`

```
LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
                             std:...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `table_info_`

```
                             std::shared_ptr<BlockIndex> block_index)
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), s...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `table_name`

```
                             std::string schema_name,
                             std::string table_name,
                             std::string fi...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `table_name_`

```
    : LogicalNode(node_id, LogicalNodeType::kExport), table_info_(table_info), schema_name_(std::move(schema_name)),
      table_name_(std::move(table...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `type`

```

import internal_types;
import statement_common;
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `u64`

```

LogicalExport::LogicalExport(u64 node_id,
                             const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `vector`

```
                             size_t row_limit,
                             std::vector<u64> column_idx_array,
                             std::share...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_export_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
