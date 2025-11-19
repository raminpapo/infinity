# Keywords Index: data_table.cppm

**Source:** `src/storage/data_table.cppm`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_cppm_docs.md)

### `Append`

```

    void Append(const std::shared_ptr<DataBlock> &data_block);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `Attempt`

```
        if (idx >= data_blocks_.size()) {
            UnrecoverableError(fmt::format("Attempt to access invalid index: {}/{}", idx, DataBlockCount()))...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `access`

```
        if (idx >= data_blocks_.size()) {
            UnrecoverableError(fmt::format("Attempt to access invalid index: {}/{}", idx, DataBlockCount()))...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `aggregate`

```

    // Currently this method is used in aggregate operator.
    void UnionWith(const std::shared_ptr<DataTable> &other);
```

[↑ Back to docs](data_table_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `BaseTable`

```

export class DataTable : public BaseTable {

```

[↑ Back to docs](data_table_cppm_docs.md)

### `base_table`

```
import :table_def;
import :base_table;
import :data_block;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `block_capacity`

```

    void ShrinkBlocks(size_t block_capacity = DEFAULT_VECTOR_SIZE);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `bool`

```
    std::shared_ptr<std::string> result_msg_{};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](data_table_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `ColumnCount`

```
public:
    [[nodiscard]] size_t ColumnCount() const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `ColumnDef`

```

    static std::shared_ptr<DataTable> MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `Currently`

```

    // Currently this method is used in aggregate operator.
    void UnionWith(const std::shared_ptr<DataTable> &other);
```

[↑ Back to docs](data_table_cppm_docs.md)

### `class`

```

export enum class TableType {
    kInvalid,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import data_type;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `column_defs`

```

    static std::shared_ptr<DataTable> MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `column_name`

```

    size_t GetColumnIdByName(const std::string &column_name) const { return definition_ptr_->GetColIdByName(column_name); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `const`

```

    static std::shared_ptr<DataTable> MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `counter`

```

    static std::shared_ptr<DataTable> MakeSummaryResultTable(u64 counter, u64 sum);

```

[↑ Back to docs](data_table_cppm_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    void ShrinkBlocks(size_t block_capacity = DEFAULT_VECTOR_SIZE);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `DataBlock`

```

    [[nodiscard]] size_t DataBlockCount() const { return data_blocks_.size(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `DataBlockCount`

```

    [[nodiscard]] size_t DataBlockCount() const { return data_blocks_.size(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `DataTable`

```
    kInvalid,
    kDataTable,
    kIntermediate,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `DataType`

```

    [[nodiscard]] std::shared_ptr<DataType> GetColumnTypeById(size_t idx) const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `data_block`

```
import :base_table;
import :data_block;
import :infinity_exception;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `data_blocks_`

```

    [[nodiscard]] size_t DataBlockCount() const { return data_blocks_.size(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `data_table`

```

export module infinity_core:data_table;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `default_values`

```
import :logger;
import :default_values;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `definition_ptr_`

```

    [[nodiscard]] std::shared_ptr<std::string> TableName() const { return definition_ptr_->table_name(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_table_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `enum`

```

export enum class TableType {
    kInvalid,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `explicit`

```
public:
    explicit DataTable(std::shared_ptr<TableDef> table_def_ptr, TableType type);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `export`

```

export module infinity_core:data_table;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)


## F

### `false`

```
    std::shared_ptr<std::string> result_msg_{};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](data_table_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `fmt`

```
        if (idx >= data_blocks_.size()) {
            UnrecoverableError(fmt::format("Attempt to access invalid index: {}/{}", idx, DataBlockCount()))...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `format`

```
        if (idx >= data_blocks_.size()) {
            UnrecoverableError(fmt::format("Attempt to access invalid index: {}/{}", idx, DataBlockCount()))...
```

[↑ Back to docs](data_table_cppm_docs.md)


## G

### `GetColIdByName`

```

    size_t GetColumnIdByName(const std::string &column_name) const { return definition_ptr_->GetColIdByName(column_name); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `GetColumnIdByName`

```

    size_t GetColumnIdByName(const std::string &column_name) const { return definition_ptr_->GetColIdByName(column_name); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `GetColumnNameById`

```

    [[nodiscard]] const std::string &GetColumnNameById(size_t idx) const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `GetColumnTypeById`

```

    [[nodiscard]] std::shared_ptr<DataType> GetColumnTypeById(size_t idx) const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `GetDataBlockById`

```

    [[nodiscard]] std::shared_ptr<DataBlock> &GetDataBlockById(size_t idx) {
        if (idx >= data_blocks_.size()) {
```

[↑ Back to docs](data_table_cppm_docs.md)

### `GetRowIDVector`

```

    [[nodiscard]] std::shared_ptr<std::vector<RowID>> GetRowIDVector() const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline std::string *result_msg() const { return result_msg_.get(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `idx`

```

    [[nodiscard]] std::shared_ptr<DataBlock> &GetDataBlockById(size_t idx) {
        if (idx >= data_blocks_.size()) {
```

[↑ Back to docs](data_table_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `import`

```

import :table_def;
import :base_table;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `index`

```
        if (idx >= data_blocks_.size()) {
            UnrecoverableError(fmt::format("Attempt to access invalid index: {}/{}", idx, DataBlockCount()))...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `infinity`

```

export module infinity_core:data_table;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:data_table;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `infinity_exception`

```
import :data_block;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `inline`

```

    inline void UpdateRowCount(size_t row_count) { row_count_ += row_count; }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `internal_types`

```

import internal_types;
import column_def;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `invalid`

```
        if (idx >= data_blocks_.size()) {
            UnrecoverableError(fmt::format("Attempt to access invalid index: {}/{}", idx, DataBlockCount()))...
```

[↑ Back to docs](data_table_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_table_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :default_values;
```

[↑ Back to docs](data_table_cppm_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<DataTable> Make(std::shared_ptr<TableDef> table_def_ptr, TableType type);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `MakeEmptyResultTable`

```

    static std::shared_ptr<DataTable> MakeEmptyResultTable();

```

[↑ Back to docs](data_table_cppm_docs.md)

### `MakeResultTable`

```

    static std::shared_ptr<DataTable> MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `MakeSummaryResultTable`

```

    static std::shared_ptr<DataTable> MakeSummaryResultTable(u64 counter, u64 sum);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `method`

```

    // Currently this method is used in aggregate operator.
    void UnionWith(const std::shared_ptr<DataTable> &other);
```

[↑ Back to docs](data_table_cppm_docs.md)

### `module`

```

export module infinity_core:data_table;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `move`

```

    inline void SetResultMsg(std::unique_ptr<std::string> result_msg) { result_msg_ = std::move(result_msg); }

```

[↑ Back to docs](data_table_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_table_cppm_docs.md)

### `nodiscard`

```
public:
    [[nodiscard]] size_t ColumnCount() const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `operator`

```

    // Currently this method is used in aggregate operator.
    void UnionWith(const std::shared_ptr<DataTable> &other);
```

[↑ Back to docs](data_table_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `other`

```
    // Currently this method is used in aggregate operator.
    void UnionWith(const std::shared_ptr<DataTable> &other);

```

[↑ Back to docs](data_table_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `public`

```

export class DataTable : public BaseTable {

```

[↑ Back to docs](data_table_cppm_docs.md)


## R

### `RowID`

```

    [[nodiscard]] std::shared_ptr<std::vector<RowID>> GetRowIDVector() const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `result_msg`

```

    inline void SetResultMsg(std::unique_ptr<std::string> result_msg) { result_msg_ = std::move(result_msg); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `result_msg_`

```

    inline void SetResultMsg(std::unique_ptr<std::string> result_msg) { result_msg_ = std::move(result_msg); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `return`

```

    [[nodiscard]] std::shared_ptr<std::string> TableName() const { return definition_ptr_->table_name(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `row_count`

```

    [[nodiscard]] size_t row_count() const { return row_count_; }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `row_count_`

```

    [[nodiscard]] size_t row_count() const { return row_count_; }

```

[↑ Back to docs](data_table_cppm_docs.md)


## S

### `SchemaName`

```

    [[nodiscard]] const std::shared_ptr<std::string> &SchemaName() const { return definition_ptr_->schema_name(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `SetResultMsg`

```

    inline void SetResultMsg(std::unique_ptr<std::string> result_msg) { result_msg_ = std::move(result_msg); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `ShrinkBlocks`

```

    void ShrinkBlocks(size_t block_capacity = DEFAULT_VECTOR_SIZE);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `schema_name`

```

    [[nodiscard]] const std::shared_ptr<std::string> &SchemaName() const { return definition_ptr_->schema_name(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<DataTable> Make(std::shared_ptr<TableDef> table_def_ptr, TableType type);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `size`

```
public:
    [[nodiscard]] size_t ColumnCount() const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `size_t`

```
public:
    [[nodiscard]] size_t ColumnCount() const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `static`

```
public:
    static std::shared_ptr<DataTable> Make(std::shared_ptr<TableDef> table_def_ptr, TableType type);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `std`

```
public:
    static std::shared_ptr<DataTable> Make(std::shared_ptr<TableDef> table_def_ptr, TableType type);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::string> TableName() const { return definition_ptr_->table_name(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `sum`

```

    static std::shared_ptr<DataTable> MakeSummaryResultTable(u64 counter, u64 sum);

```

[↑ Back to docs](data_table_cppm_docs.md)


## T

### `TableDef`

```
public:
    static std::shared_ptr<DataTable> Make(std::shared_ptr<TableDef> table_def_ptr, TableType type);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `TableName`

```

    [[nodiscard]] std::shared_ptr<std::string> TableName() const { return definition_ptr_->table_name(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `TableType`

```

export enum class TableType {
    kInvalid,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `ToString`

```
public:
    // [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `table_def`

```

import :table_def;
import :base_table;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `table_def_ptr`

```
public:
    static std::shared_ptr<DataTable> Make(std::shared_ptr<TableDef> table_def_ptr, TableType type);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `table_name`

```

    [[nodiscard]] std::shared_ptr<std::string> TableName() const { return definition_ptr_->table_name(); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](data_table_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `total_hits_count_`

```
    std::shared_ptr<std::string> result_msg_{};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](data_table_cppm_docs.md)

### `total_hits_count_flag_`

```
    std::shared_ptr<std::string> result_msg_{};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](data_table_cppm_docs.md)

### `type`

```

import internal_types;
import column_def;
```

[↑ Back to docs](data_table_cppm_docs.md)

### `type_`

```

    [[nodiscard]] TableType type() const { return type_; }

```

[↑ Back to docs](data_table_cppm_docs.md)


## U

### `UnionWith`

```
    // Currently this method is used in aggregate operator.
    void UnionWith(const std::shared_ptr<DataTable> &other);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `UnrecoverableError`

```
        if (idx >= data_blocks_.size()) {
            UnrecoverableError(fmt::format("Attempt to access invalid index: {}/{}", idx, DataBlockCount()))...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `UpdateRowCount`

```

    inline void UpdateRowCount(size_t row_count) { row_count_ += row_count; }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `u64`

```

    static std::shared_ptr<DataTable> MakeSummaryResultTable(u64 counter, u64 sum);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_cppm_docs.md)

### `unique_ptr`

```

    inline void SetResultMsg(std::unique_ptr<std::string> result_msg) { result_msg_ = std::move(result_msg); }

```

[↑ Back to docs](data_table_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `used`

```

    // Currently this method is used in aggregate operator.
    void UnionWith(const std::shared_ptr<DataTable> &other);
```

[↑ Back to docs](data_table_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_table_cppm_docs.md)

### `vector`

```

    static std::shared_ptr<DataTable> MakeResultTable(const std::vector<std::shared_ptr<ColumnDef>> &column_defs);

```

[↑ Back to docs](data_table_cppm_docs.md)

### `void`

```

    void Append(const std::shared_ptr<DataBlock> &data_block);

```

[↑ Back to docs](data_table_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_table_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_table_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_table_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_table_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
