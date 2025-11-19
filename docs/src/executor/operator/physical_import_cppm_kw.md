# Keywords Index: physical_import.cppm

**Source:** `src/executor/operator/physical_import.cppm`
**Total Keywords:** 160

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `Array`

```

    void ParquetValueHandler(const std::shared_ptr<arrow::Array> &array, ColumnVector &column_vector, u64 value_idx);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `array`

```

    void ParquetValueHandler(const std::shared_ptr<arrow::Array> &array, ColumnVector &column_vector, u64 value_idx);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `arrow`

```

    void ParquetValueHandler(const std::shared_ptr<arrow::Array> &array, ColumnVector &column_vector, u64 value_idx);

```

[↑ Back to docs](physical_import_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `BuildConstantExprFromJson`

```

export std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_object);
export std::shared_ptr<ConstantExpr> BuildConstantSpars...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `BuildConstantSparseExprFromJson`

```
export std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_object);
export std::shared_ptr<ConstantExpr> BuildConstantSparse...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `bool`

```
                            std::string file_path,
                            bool header,
                            char delimiter,
```

[↑ Back to docs](physical_import_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `ColumnVector`

```

    void JSONLRowHandler(std::string_view line_json, std::vector<std::shared_ptr<ColumnVector>> &column_vectors);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `ConstantExpr`

```

export std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_object);
export std::shared_ptr<ConstantExpr> BuildConstantSpars...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `CopyFileType`

```
                            char delimiter,
                            CopyFileType type,
                            std::shared_ptr<std::vector<Loa...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `char`

```
                            bool header,
                            char delimiter,
                            CopyFileType type,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `class`

```
struct DataBlock;
class NewImportCtx;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :logger;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `column_vectors`

```

    void JSONLRowHandler(std::string_view line_json, std::vector<std::shared_ptr<ColumnVector>> &column_vectors);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `const`

```

import constant_expr;
import sparse_info;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `constant_expr`

```

import constant_expr;
import sparse_info;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_import_cppm_docs.md)


## D

### `DataBlock`

```

struct DataBlock;
class NewImportCtx;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `data_type`

```
import statement_common;
import data_type;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `default`

```

    ~PhysicalImport() override = default;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `delimiter`

```
                            bool header,
                            char delimiter,
                            CopyFileType type,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `delimiter_`

```
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
          file...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## E

### `EmbeddingDataType`

```

    void NewImportTypeVecs(QueryContext *query_context, ImportOperatorState *import_op_state, EmbeddingDataType embedding_data_type);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `embedding_data_type`

```

    void NewImportTypeVecs(QueryContext *query_context, ImportOperatorState *import_op_state, EmbeddingDataType embedding_data_type);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalImport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `export`

```

export module infinity_core:physical_import;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## F

### `FileType`

```
                            char delimiter,
                            CopyFileType type,
                            std::shared_ptr<std::vector<Loa...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `false`

```
    std::string file_path_{};
    bool header_{false};
    char delimiter_{','};
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `file_path`

```
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string file_path,
                         ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `file_path_`

```
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
          file...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `file_type_`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, null...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `final`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `get`

```

    inline const TableInfo *table_info() const { return table_info_.get(); }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## H

### `header`

```
                            std::string file_path,
                            bool header,
                            char delimiter,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `header_`

```
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
          file...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_cppm_docs.md)


## I

### `ImportOperatorState`

```

    void NewImportFVECS(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `import`

```

export module infinity_core:physical_import;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `import_op_state`

```

    void NewImportFVECS(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_import;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_import;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](physical_import_cppm_docs.md)


## J

### `JSONLRowHandler`

```

    void JSONLRowHandler(std::string_view line_json, std::vector<std::shared_ptr<ColumnVector>> &column_vectors);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `json_object`

```

export std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_object);
export std::shared_ptr<ConstantExpr> BuildConstantSpars...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `LoadMeta`

```
                            CopyFileType type,
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperat...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `line_json`

```

    void JSONLRowHandler(std::string_view line_json, std::vector<std::shared_ptr<ColumnVector>> &column_vectors);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `load_meta`

```
import :zsv;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `load_metas`

```
                            CopyFileType type,
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperat...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `logger`

```
import :column_vector;
import :logger;
import :meta_info;
```

[↑ Back to docs](physical_import_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `meta_info`

```
import :logger;
import :meta_info;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `module`

```

export module infinity_core:physical_import;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `move`

```
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, nullptr, id, load_metas), table_info_(table_info), file_type_(type),
          file...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## N

### `NewCSVHeaderHandler`

```
private:
    static void NewCSVHeaderHandler(void *);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewCSVRowHandler`

```

    static void NewCSVRowHandler(void *);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportBVECS`

```

    void NewImportBVECS(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportCSR`

```

    void NewImportCSR(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportCSV`

```

    void NewImportCSV(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportCtx`

```
struct DataBlock;
class NewImportCtx;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportFVECS`

```

    void NewImportFVECS(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportJSON`

```

    void NewImportJSON(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportJSONL`

```

    void NewImportJSONL(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportPARQUET`

```

    void NewImportPARQUET(QueryContext *query_context, ImportOperatorState *import_op_state);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `NewImportTypeVecs`

```

    void NewImportTypeVecs(QueryContext *query_context, ImportOperatorState *import_op_state, EmbeddingDataType embedding_data_type);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `nullptr`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, null...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `override`

```

    ~PhysicalImport() override = default;

```

[↑ Back to docs](physical_import_cppm_docs.md)


## P

### `ParquetValueHandler`

```

    void ParquetValueHandler(const std::shared_ptr<arrow::Array> &array, ColumnVector &column_vector, u64 value_idx);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `PhysicalImport`

```

export class PhysicalImport : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalImport : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `PhysicalOperatorType`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, null...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `physical_import`

```

export module infinity_core:physical_import;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :zsv;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `private`

```

private:
    static void NewCSVHeaderHandler(void *);
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `public`

```

export class PhysicalImport : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_import_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_import_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_import_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `SparseInfo`

```
export std::shared_ptr<ConstantExpr> BuildConstantExprFromJson(std::string_view json_object);
export std::shared_ptr<ConstantExpr> BuildConstantSparse...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalImport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `sparse_info`

```
import constant_expr;
import sparse_info;
import internal_types;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import data_type;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `static`

```
private:
    static void NewCSVHeaderHandler(void *);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `std`

```
    explicit PhysicalImport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `string`

```
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string file_path,
                         ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `string_view`

```

    void JSONLRowHandler(std::string_view line_json, std::vector<std::shared_ptr<ColumnVector>> &column_vectors);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `struct`

```

struct DataBlock;
class NewImportCtx;
```

[↑ Back to docs](physical_import_cppm_docs.md)


## T

### `TableInfo`

```
    explicit PhysicalImport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `table_info`

```
    explicit PhysicalImport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
                            std::string ...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `table_info_`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kImport, nullptr, null...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :zsv;
```

[↑ Back to docs](physical_import_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalImport(u64 id,
                            const std::shared_ptr<TableInfo> &table_info,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `value_idx`

```

    void ParquetValueHandler(const std::shared_ptr<arrow::Array> &array, ColumnVector &column_vector, u64 value_idx);

```

[↑ Back to docs](physical_import_cppm_docs.md)

### `vector`

```
import :infinity_exception;
import :column_vector;
import :logger;
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_import_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_import_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_import_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_import_cppm_docs.md)


## Z

### `zsv`

```
import :physical_operator_type;
import :zsv;
import :load_meta;
```

[↑ Back to docs](physical_import_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
