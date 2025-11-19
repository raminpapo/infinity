# Keywords Index: physical_export.cppm

**Source:** `src/executor/operator/physical_export.cppm`
**Total Keywords:** 149

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `block_index`

```
                            std::vector<u64> column_idx_array,
                            std::shared_ptr<BlockIndex> block_index,
                  ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `block_index_`

```
    std::vector<u64> column_idx_array_;
    std::shared_ptr<BlockIndex> block_index_{};
};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `bool`

```
                            std::string file_path,
                            bool header,
                            char delimiter,
```

[↑ Back to docs](physical_export_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `ColumnVector`

```
                             ExportOperatorState *export_op_state,
                             std::function<std::string(const std::vector<ColumnVect...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `CopyFileType`

```
                            char delimiter,
                            CopyFileType type,
                            size_t offset,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `char`

```
                            bool header,
                            char delimiter,
                            CopyFileType type,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `class`

```

export class PhysicalExport : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `column_def`

```
import data_type;
import column_def;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `column_idx_array`

```
                            size_t row_limit,
                            std::vector<u64> column_idx_array,
                            std::shared_p...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `column_idx_array_`

```
    size_t row_limit_{};
    std::vector<u64> column_idx_array_;
    std::shared_ptr<BlockIndex> block_index_{};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `column_vector`

```
import :logger;
import :column_vector;
import :knn_filter;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `const`

```
    explicit PhysicalExport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_export_cppm_docs.md)


## D

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import column_def;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `default_db`

```
    std::string table_name_{};
    std::string schema_name_{"default_db"};
    bool header_{false};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `delimiter`

```
                            bool header,
                            char delimiter,
                            CopyFileType type,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `delimiter_`

```

    inline char delimiter() const { return delimiter_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_export_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `ExportOperatorState`

```

    size_t ExportToCSV(QueryContext *query_context, ExportOperatorState *export_op_state);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `ExportToCSV`

```

    size_t ExportToCSV(QueryContext *query_context, ExportOperatorState *export_op_state);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `ExportToFVECS`

```

    size_t ExportToFVECS(QueryContext *query_context, ExportOperatorState *export_op_state);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `ExportToFileInner`

```

    size_t ExportToFileInner(QueryContext *query_context,
                             ExportOperatorState *export_op_state,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `ExportToJSONL`

```

    size_t ExportToJSONL(QueryContext *query_context, ExportOperatorState *export_op_state);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `ExportToPARQUET`

```

    size_t ExportToPARQUET(QueryContext *query_context, ExportOperatorState *export_op_state);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalExport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `export`

```

export module infinity_core:physical_export;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `export_op_state`

```

    size_t ExportToCSV(QueryContext *query_context, ExportOperatorState *export_op_state);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)


## F

### `FileType`

```
                            char delimiter,
                            CopyFileType type,
                            size_t offset,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `false`

```
    std::string schema_name_{"default_db"};
    bool header_{false};
    char delimiter_{','};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `file_path`

```
                            std::string table_name,
                            std::string file_path,
                            bool header,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `file_path_`

```

    inline const std::string &file_path() const { return file_path_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `file_type_`

```

    inline CopyFileType FileType() const { return file_type_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `final`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `function`

```
                             ExportOperatorState *export_op_state,
                             std::function<std::string(const std::vector<ColumnVect...
```

[↑ Back to docs](physical_export_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_cppm_docs.md)


## H

### `header`

```
                            std::string file_path,
                            bool header,
                            char delimiter,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `header_`

```

    inline bool header() const { return header_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `import`

```

import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_export;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_export;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :meta_info;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `internal_types`

```

import internal_types;
import statement_common;
```

[↑ Back to docs](physical_export_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `knn_filter`

```
import :column_vector;
import :knn_filter;

```

[↑ Back to docs](physical_export_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `LoadMeta`

```
                            std::shared_ptr<BlockIndex> block_index,
                            std::shared_ptr<std::vector<LoadMeta>> load_metas);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `limit_`

```
    size_t offset_{};
    size_t limit_{};
    size_t row_limit_{};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `line_to_string`

```
                             ExportOperatorState *export_op_state,
                             std::function<std::string(const std::vector<ColumnVect...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `load_meta`

```
import :physical_operator_type;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `load_metas`

```
                            std::shared_ptr<BlockIndex> block_index,
                            std::shared_ptr<std::vector<LoadMeta>> load_metas);

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `logger`

```
import :meta_info;
import :logger;
import :column_vector;
```

[↑ Back to docs](physical_export_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `meta_info`

```
import :infinity_exception;
import :meta_info;
import :logger;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `module`

```

export module infinity_core:physical_export;

```

[↑ Back to docs](physical_export_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `offset`

```
                            CopyFileType type,
                            size_t offset,
                            size_t limit,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `offset_`

```
    char delimiter_{','};
    size_t offset_{};
    size_t limit_{};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `operator_state`

```

import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `override`

```

    ~PhysicalExport() override;

```

[↑ Back to docs](physical_export_cppm_docs.md)


## P

### `PhysicalExport`

```

export class PhysicalExport : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalExport : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `physical_export`

```

export module infinity_core:physical_export;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :load_meta;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<std::vector<std::string>> output_names_{};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `public`

```

export class PhysicalExport : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_export_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `query_context`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_export_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `row_limit`

```
                            size_t limit,
                            size_t row_limit,
                            std::vector<u64> column_idx_array,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `row_limit_`

```
    size_t limit_{};
    size_t row_limit_{};
    std::vector<u64> column_idx_array_;
```

[↑ Back to docs](physical_export_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `schema_name`

```
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string schema_name,
                       ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `schema_name_`

```

    inline const std::string &schema_name() const { return schema_name_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalExport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `size_t`

```
                            CopyFileType type,
                            size_t offset,
                            size_t limit,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import data_type;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `std`

```
    explicit PhysicalExport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `string`

```
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string schema_name,
                       ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `struct`

```

struct BlockIndex;

```

[↑ Back to docs](physical_export_cppm_docs.md)


## T

### `TableInfo`

```
    explicit PhysicalExport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `table_info`

```
    explicit PhysicalExport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `table_info_`

```

    std::shared_ptr<TableInfo> table_info_{};
    CopyFileType file_type_{CopyFileType::kInvalid};
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `table_name`

```
                            std::string schema_name,
                            std::string table_name,
                            std::string file_...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `table_name_`

```

    inline const std::string &table_name() const { return table_name_; }

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](physical_export_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :load_meta;
```

[↑ Back to docs](physical_export_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalExport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `vector`

```
import :logger;
import :column_vector;
import :knn_filter;
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_export_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_export_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_export_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_export_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
