# Keywords Index: physical_show.cppm

**Source:** `src/executor/operator/physical_show.cppm`
**Total Keywords:** 202

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `BlockID`

```
                          std::optional<SegmentID> segment_id,
                          std::optional<BlockID> block_id,
                          st...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :logical_show;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `block_id`

```
                          std::optional<SegmentID> segment_id,
                          std::optional<BlockID> block_id,
                          st...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `block_id_`

```
          object_name_(std::move(object_name)), table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id),
          block_...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `bool`

```
                          std::optional<std::string> function_name,
                          bool show_nullable,
                          std::share...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ChunkID`

```
                          std::optional<BlockID> block_id,
                          std::optional<ChunkID> chunk_id,
                          std::o...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ColumnID`

```
                          std::optional<ChunkID> chunk_id,
                          std::optional<ColumnID> column_id,
                          std:...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `chunk_id`

```
                          std::optional<BlockID> block_id,
                          std::optional<ChunkID> chunk_id,
                          std::o...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `chunk_id_`

```
          object_name_(std::move(object_name)), table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id),
          block_...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `class`

```

export class PhysicalShow : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import data_type;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `column_id`

```
                          std::optional<ChunkID> chunk_id,
                          std::optional<ColumnID> column_id,
                          std:...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `column_id_`

```
          object_name_(std::move(object_name)), table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id),
          block_...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_show_cppm_docs.md)


## D

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `data_block`

```
import :variables;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `db_name`

```
                          ShowStmtType type,
                          std::string db_name,
                          std::optional<std::string> objec...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `db_name_`

```
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr,...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `default`

```

    ~PhysicalShow() override = default;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListCaches`

```

    void ExecuteListCaches(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListCatalogKey`

```

    void ExecuteListCatalogKey(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListCheckpoint`

```

    void ExecuteListCheckpoint(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListClean`

```

    void ExecuteListClean(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListCompact`

```

    void ExecuteListCompact(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListImport`

```

    void ExecuteListImport(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListOptimize`

```

    void ExecuteListOptimize(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteListSnapshots`

```

    void ExecuteListSnapshots(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowBlockColumn`

```

    void ExecuteShowBlockColumn(QueryContext *query_context, ShowOperatorState *show_operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowBlockDetail`

```

    void ExecuteShowBlockDetail(QueryContext *query_context, ShowOperatorState *show_operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowBlocks`

```

    void ExecuteShowBlocks(QueryContext *query_context, ShowOperatorState *show_operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowBuffer`

```

    void ExecuteShowBuffer(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowCache`

```

    void ExecuteShowCache(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowCatalog`

```

    void ExecuteShowCatalog(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowCatalogToFile`

```

    void ExecuteShowCatalogToFile(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowCheckpoint`

```

    void ExecuteShowCheckpoint(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowClean`

```

    void ExecuteShowClean(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowColumns`

```

    void ExecuteShowColumns(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowConfig`

```

    void ExecuteShowConfigs(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowConfigs`

```

    void ExecuteShowConfigs(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowDatabase`

```
private:
    void ExecuteShowDatabase(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowDatabases`

```

    void ExecuteShowDatabases(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowFunction`

```

    void ExecuteShowFunction(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowGlobalVariable`

```

    void ExecuteShowGlobalVariable(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowGlobalVariables`

```

    void ExecuteShowGlobalVariables(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowIndex`

```

    void ExecuteShowIndex(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowIndexChunk`

```

    void ExecuteShowIndexChunks(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowIndexChunks`

```

    void ExecuteShowIndexChunks(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowIndexSegment`

```

    void ExecuteShowIndexSegment(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowIndexes`

```

    void ExecuteShowIndexes(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowLogs`

```

    void ExecuteShowLogs(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowMemIndex`

```

    void ExecuteShowMemIndex(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowMemory`

```

    void ExecuteShowMemory(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowMemoryAllocation`

```

    void ExecuteShowMemoryAllocation(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowMemoryObjects`

```

    void ExecuteShowMemoryObjects(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowPersistenceFiles`

```

    void ExecuteShowPersistenceFiles(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowPersistenceObject`

```

    void ExecuteShowPersistenceObjects(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowPersistenceObjects`

```

    void ExecuteShowPersistenceObjects(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowProfiles`

```

    void ExecuteShowProfiles(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowQueries`

```

    void ExecuteShowQueries(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowQuery`

```

    void ExecuteShowQuery(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowSegmentDetail`

```

    void ExecuteShowSegmentDetail(QueryContext *query_context, ShowOperatorState *show_operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowSegments`

```

    void ExecuteShowSegments(QueryContext *query_context, ShowOperatorState *show_operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowSessionVariable`

```

    void ExecuteShowSessionVariable(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowSessionVariables`

```

    void ExecuteShowSessionVariables(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowSnapshot`

```

    void ExecuteShowSnapshot(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowTable`

```

    void ExecuteShowTable(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowTables`

```

    void ExecuteShowTables(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowTasks`

```

    void ExecuteShowTasks(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowTransaction`

```

    void ExecuteShowTransactions(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowTransactionHistory`

```

    void ExecuteShowTransactionHistory(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ExecuteShowTransactions`

```

    void ExecuteShowTransactions(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalShow(u64 id,
                          ShowStmtType type,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `export`

```

export module infinity_core:physical_show;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `file_path`

```
                          u64 table_index,
                          std::optional<std::string> file_path,
                          std::optional<Seg...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `file_path_`

```
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr, id, load_metas), show_type_(type), db_name_(std::move(db_name)),
          o...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `final`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `function_name`

```
                          std::optional<TransactionID> txn_id,
                          std::optional<std::string> function_name,
                   ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `function_name_`

```
          block_id_(block_id), chunk_id_(chunk_id), column_id_(column_id), index_name_(index_name), session_id_(session_id), txn_id_(txn_id),
        ...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `index_name`

```
                          std::optional<ColumnID> column_id,
                          std::optional<std::string> index_name,
                        ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `index_name_`

```
          object_name_(std::move(object_name)), table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id),
          block_...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_show;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_show;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :variables;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `internal_types`

```
import show_statement;
import internal_types;
import column_def;
```

[↑ Back to docs](physical_show_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `LoadMeta`

```
                          bool show_nullable,
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `load_meta`

```
import :logical_show;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `load_metas`

```
                          bool show_nullable,
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `logger`

```
import :data_block;
import :logger;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `logical_show`

```
import :base_expression;
import :logical_show;
import :load_meta;
```

[↑ Back to docs](physical_show_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `module`

```

export module infinity_core:physical_show;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `move`

```
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr,...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `nullptr`

```
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr,...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `object_name`

```
                          std::string db_name,
                          std::optional<std::string> object_name,
                          u64 table_i...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `object_name_`

```
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr, id, load_metas), show_type_(type), db_name_(std::move(db_name)),
          o...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `optional`

```
                          std::string db_name,
                          std::optional<std::string> object_name,
                          u64 table_i...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `output_state`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `override`

```

    ~PhysicalShow() override = default;

```

[↑ Back to docs](physical_show_cppm_docs.md)


## P

### `PhysicalOperator`

```

export class PhysicalShow : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `PhysicalOperatorType`

```
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr,...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `PhysicalShow`

```

export class PhysicalShow : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `physical_show`

```

export module infinity_core:physical_show;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `private`

```

private:
    void ExecuteShowDatabase(QueryContext *query_context, ShowOperatorState *operator_state);
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `public`

```

export class PhysicalShow : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_show_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_show_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `SegmentID`

```
                          std::optional<std::string> file_path,
                          std::optional<SegmentID> segment_id,
                       ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ShowOperatorState`

```
private:
    void ExecuteShowDatabase(QueryContext *query_context, ShowOperatorState *operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `ShowStmtType`

```
    explicit PhysicalShow(u64 id,
                          ShowStmtType type,
                          std::string db_name,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `segment_id`

```
                          std::optional<std::string> file_path,
                          std::optional<SegmentID> segment_id,
                       ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `segment_id_`

```
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr, id, load_metas), show_type_(type), db_name_(std::move(db_name)),
          o...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `session_id`

```
                          std::optional<std::string> index_name,
                          std::optional<u64> session_id,
                          st...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `session_id_`

```
          object_name_(std::move(object_name)), table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id),
          block_...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `shared_ptr`

```
                          bool show_nullable,
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `show_nullable`

```
                          std::optional<std::string> function_name,
                          bool show_nullable,
                          std::share...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `show_nullable_`

```
          block_id_(block_id), chunk_id_(chunk_id), column_id_(column_id), index_name_(index_name), session_id_(session_id), txn_id_(txn_id),
        ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `show_operator_state`

```

    void ExecuteShowSegments(QueryContext *query_context, ShowOperatorState *show_operator_state);

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `show_statement`

```

import show_statement;
import internal_types;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `show_type`

```
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr,...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `show_type_`

```
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr,...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `std`

```
                          ShowStmtType type,
                          std::string db_name,
                          std::optional<std::string> objec...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `string`

```
                          ShowStmtType type,
                          std::string db_name,
                          std::optional<std::string> objec...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## T

### `TransactionID`

```
                          std::optional<u64> session_id,
                          std::optional<TransactionID> txn_id,
                          std:...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `table_index`

```
                          std::optional<std::string> object_name,
                          u64 table_index,
                          std::optional<s...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `table_index_`

```
        : PhysicalOperator(PhysicalOperatorType::kShow, nullptr, nullptr, id, load_metas), show_type_(type), db_name_(std::move(db_name)),
          o...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `true`

```
    std::optional<std::string> function_name_{};
    bool show_nullable_{true};

```

[↑ Back to docs](physical_show_cppm_docs.md)

### `txn_id`

```
                          std::optional<u64> session_id,
                          std::optional<TransactionID> txn_id,
                          std:...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `txn_id_`

```
          object_name_(std::move(object_name)), table_index_(table_index), file_path_(std::move(file_path)), segment_id_(segment_id),
          block_...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_show_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalShow(u64 id,
                          ShowStmtType type,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `variables`

```
import :infinity_exception;
import :variables;
import :data_block;
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `vector`

```
                          bool show_nullable,
                          std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_show_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_show_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_show_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
