# Keywords Index: infinity.cppm

**Source:** `src/main/infinity.cppm`
**Total Keywords:** 289

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `API`

```
    static void Hello();
    // Infinity API
public:
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AddColumns`

```

    QueryResult AddColumns(const std::string &db_name, const std::string &table_name, std::vector<std::shared_ptr<ColumnDef>> column_defs);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `Admin`

```

    // Admin interface
    QueryResult AdminShowLogs();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminRemoveNode`

```
    QueryResult AdminSetLearner(std::string node_name, const std::string &leader_address);
    QueryResult AdminRemoveNode(std::string var_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminSetAdmin`

```
    QueryResult AdminShowCurrentNode();
    QueryResult AdminSetAdmin();
    QueryResult AdminSetStandalone();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminSetFollower`

```
    QueryResult AdminSetLeader(std::string node_name);
    QueryResult AdminSetFollower(std::string node_name, const std::string &leader_address);
   ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminSetLeader`

```
    QueryResult AdminSetStandalone();
    QueryResult AdminSetLeader(std::string node_name);
    QueryResult AdminSetFollower(std::string node_name, c...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminSetLearner`

```
    QueryResult AdminSetFollower(std::string node_name, const std::string &leader_address);
    QueryResult AdminSetLearner(std::string node_name, con...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminSetStandalone`

```
    QueryResult AdminSetAdmin();
    QueryResult AdminSetStandalone();
    QueryResult AdminSetLeader(std::string node_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowConfigs`

```
    QueryResult AdminShowLog(i64 index);
    QueryResult AdminShowConfigs();
    QueryResult AdminShowVariables();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowCurrentNode`

```
    QueryResult AdminShowNode(std::string var_name);
    QueryResult AdminShowCurrentNode();
    QueryResult AdminSetAdmin();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowLog`

```
    // Admin interface
    QueryResult AdminShowLogs();
    QueryResult AdminShowLog(i64 index);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowLogs`

```
    // Admin interface
    QueryResult AdminShowLogs();
    QueryResult AdminShowLog(i64 index);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowNode`

```
    QueryResult AdminShowVariable(std::string var_name);
    QueryResult AdminShowNodes();
    QueryResult AdminShowNode(std::string var_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowNodes`

```
    QueryResult AdminShowVariable(std::string var_name);
    QueryResult AdminShowNodes();
    QueryResult AdminShowNode(std::string var_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowVariable`

```
    QueryResult AdminShowConfigs();
    QueryResult AdminShowVariables();
    QueryResult AdminShowVariable(std::string var_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AdminShowVariables`

```
    QueryResult AdminShowConfigs();
    QueryResult AdminShowVariables();
    QueryResult AdminShowVariable(std::string var_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `AlterIndex`

```

    QueryResult AlterIndex(const std::string &db_name, const std::string &table_name, AlterIndexOptions alter_index_option);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `AlterIndexOptions`

```

    QueryResult AlterIndex(const std::string &db_name, const std::string &table_name, AlterIndexOptions alter_index_option);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_cppm_docs.md)

### `add`

```

    // TODO: ask whether need to add snapshot related functions
    // QueryResult CreateTableSnapshot(const std::string &db_name, const std::string ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `alter_index_option`

```

    QueryResult AlterIndex(const std::string &db_name, const std::string &table_name, AlterIndexOptions alter_index_option);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ask`

```

    // TODO: ask whether need to add snapshot related functions
    // QueryResult CreateTableSnapshot(const std::string &db_name, const std::string ...
```

[↑ Back to docs](infinity_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `BaseSession`

```
namespace infinity {
class BaseSession;
class QueryContext;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `BlockID`

```

    QueryResult ShowBlock(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id, const BlockID &block_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `block_id`

```

    QueryResult ShowBlock(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id, const BlockID &block_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `bool`

```

    QueryResult SetVariableOrConfig(const std::string &name, bool value, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ChunkID`

```
    QueryResult
    ShowIndexChunk(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id, Chu...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Cleanup`

```

    QueryResult Cleanup();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ColumnDef`

```
                            const std::string &table_name,
                            std::vector<ColumnDef *> column_defs,
                         ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Compact`

```

    QueryResult Compact(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `CompactTable`

```
    QueryResult ForceCheckpoint();
    QueryResult CompactTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateDatabase`

```

    QueryResult CreateDatabase(const std::string &db_name, const CreateDatabaseOptions &options, const std::string &db_comment);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateDatabaseOptions`

```

    QueryResult CreateDatabase(const std::string &db_name, const CreateDatabaseOptions &options, const std::string &db_comment);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateDatabaseSnapshot`

```

    QueryResult CreateDatabaseSnapshot(const std::string &db_name, const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateIndex`

```
    // Table related functions
    QueryResult CreateIndex(const std::string &db_name,
                            const std::string &table_name,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateIndexOptions`

```
                            IndexInfo *index_info_ptr,
                            const CreateIndexOptions &create_index_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateSystemSnapshot`

```

    QueryResult CreateSystemSnapshot(const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateTable`

```
    // Database related functions
    QueryResult CreateTable(const std::string &db_name,
                            const std::string &table_name,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateTableOptions`

```
                            std::vector<TableConstraint *> constraints,
                            CreateTableOptions create_table_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `CreateTableSnapshot`

```

    QueryResult CreateTableSnapshot(const std::string &db_name, const std::string &table_name, const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `chunk_id`

```
    QueryResult
    ShowIndexChunk(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id, Chu...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `class`

```
namespace infinity {
class BaseSession;
class QueryContext;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `column_def`

```
import command_statement;
import column_def;
import create_index_info;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `column_defs`

```
                            const std::string &table_name,
                            std::vector<ColumnDef *> column_defs,
                         ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `column_id`

```
                                const BlockID &block_id,
                                const std::size_t &column_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `column_names`

```

    QueryResult DropColumns(const std::string &db_name, const std::string &table_name, std::vector<std::string> column_names);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `columns`

```
                       const std::string &table_name,
                       std::vector<ParsedExpr *> *columns,
                       const std::str...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `command_content`

```

    QueryResult TestCommand(const std::string &command_content);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `command_statement`

```

import command_statement;
import column_def;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `config_name`

```

    QueryResult ShowConfig(const std::string &config_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `config_path`

```

    static void LocalInit(const std::string &path, const std::string &config_path = "");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `const`

```

    static void LocalInit(const std::string &path, const std::string &config_path = "");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `constraints`

```
                            std::vector<ColumnDef *> column_defs,
                            std::vector<TableConstraint *> constraints,
            ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `create_index_info`

```
import column_def;
import create_index_info;
import insert_row_expr;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `create_index_options`

```
                            IndexInfo *index_info_ptr,
                            const CreateIndexOptions &create_index_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `create_table_options`

```
                            std::vector<TableConstraint *> constraints,
                            CreateTableOptions create_table_options);

```

[↑ Back to docs](infinity_cppm_docs.md)


## D

### `Database`

```

    QueryResult CreateDatabase(const std::string &db_name, const CreateDatabaseOptions &options, const std::string &db_comment);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `Delete`

```

    QueryResult Delete(const std::string &db_name, const std::string &table_name, ParsedExpr *filter);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropColumns`

```

    QueryResult DropColumns(const std::string &db_name, const std::string &table_name, std::vector<std::string> column_names);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropDatabase`

```

    QueryResult DropDatabase(const std::string &db_name, const DropDatabaseOptions &options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropDatabaseOptions`

```

    QueryResult DropDatabase(const std::string &db_name, const DropDatabaseOptions &options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropIndex`

```
    QueryResult
    DropIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name, const DropIndexOptions &drop_i...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropIndexOptions`

```
    QueryResult
    DropIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name, const DropIndexOptions &drop_i...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropSnapshot`

```

    QueryResult DropSnapshot(const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropTable`

```

    QueryResult DropTable(const std::string &db_name, const std::string &table_name, const DropTableOptions &drop_table_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `DropTableOptions`

```

    QueryResult DropTable(const std::string &db_name, const std::string &table_name, const DropTableOptions &drop_table_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `DumpIndex`

```

    QueryResult DumpIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `data`

```

    QueryResult Flush(const std::string &flush_type = "data");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `db_comment`

```

    QueryResult CreateDatabase(const std::string &db_name, const CreateDatabaseOptions &options, const std::string &db_comment);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `db_name`

```

    QueryResult CreateDatabase(const std::string &db_name, const CreateDatabaseOptions &options, const std::string &db_comment);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `default`

```
public:
    Infinity() = default;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `double`

```

    QueryResult SetVariableOrConfig(const std::string &name, double value, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `drop_index_option`

```
    QueryResult
    DropIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name, const DropIndexOptions &drop_i...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `drop_table_options`

```

    QueryResult DropTable(const std::string &db_name, const std::string &table_name, const DropTableOptions &drop_table_options);

```

[↑ Back to docs](infinity_cppm_docs.md)


## E

### `Explain`

```

    QueryResult Explain(const std::string &db_name,
                        const std::string &table_name,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ExplainType`

```
                        const std::string &table_name,
                        ExplainType explain_type,
                        SearchExpr *&search_e...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Export`

```

    QueryResult Export(const std::string &db_name,
                       const std::string &table_name,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ExportOptions`

```
                       const std::string &path,
                       ExportOptions export_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `embedded`

```

    // For embedded sqllogictest
    QueryResult Query(const std::string &query_text);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `explain_statement`

```
import update_statement;
import explain_statement;
import search_expr;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `explain_type`

```
                        const std::string &table_name,
                        ExplainType explain_type,
                        SearchExpr *&search_e...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `export`

```

export module infinity_core:infinity;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `export_options`

```
                       const std::string &path,
                       ExportOptions export_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)


## F

### `Flush`

```

    QueryResult Flush(const std::string &flush_type = "data");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `For`

```

    // For embedded sqllogictest
    QueryResult Query(const std::string &query_text);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ForceCheckpoint`

```

    QueryResult ForceCheckpoint();
    QueryResult CompactTable(const std::string &db_name, const std::string &table_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `false`

```
private:
    std::variant<std::unique_ptr<QueryContext>, QueryResult> GetQueryContext(bool is_admin_stmt = false, bool is_admin_show_node = false) con...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `filter`

```

    QueryResult Delete(const std::string &db_name, const std::string &table_name, ParsedExpr *filter);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `flush_type`

```

    QueryResult Flush(const std::string &flush_type = "data");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `function_name`

```
    QueryResult ShowMemoryAllocations();
    QueryResult ShowFunction(const std::string &function_name);
    QueryResult ListCaches();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `functions`

```

    // Database related functions
    QueryResult CreateTable(const std::string &db_name,
```

[↑ Back to docs](infinity_cppm_docs.md)


## G

### `GetDatabase`

```

    QueryResult GetDatabase(const std::string &db_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `GetQueryContext`

```
private:
    std::variant<std::unique_ptr<QueryContext>, QueryResult> GetQueryContext(bool is_admin_stmt = false, bool is_admin_show_node = false) con...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `GetSessionId`

```

    uint64_t GetSessionId();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `GetTable`

```

    QueryResult GetTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `group_by_list`

```
                        std::vector<OrderByExpr *> *order_by_list,
                        std::vector<ParsedExpr *> *group_by_list,
                 ...
```

[↑ Back to docs](infinity_cppm_docs.md)


## H

### `Hello`

```

    static void Hello();
    // Infinity API
```

[↑ Back to docs](infinity_cppm_docs.md)

### `having`

```
                        std::vector<ParsedExpr *> *group_by_list,
                        ParsedExpr *having);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `highlight_columns`

```
                        std::vector<ParsedExpr *> *output_columns,
                        std::vector<ParsedExpr *> *highlight_columns,
             ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_cppm_docs.md)


## I

### `Import`

```

    QueryResult Import(const std::string &db_name, const std::string &table_name, const std::string &path, ImportOptions import_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ImportOptions`

```

    QueryResult Import(const std::string &db_name, const std::string &table_name, const std::string &path, ImportOptions import_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `IndexInfo`

```
                            const std::string &index_comment,
                            IndexInfo *index_info_ptr,
                            const...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Infinity`

```

export class Infinity {
public:
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Insert`

```

    QueryResult Insert(const std::string &db_name, const std::string &table_name, std::vector<InsertRowExpr *> *&insert_rows);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `InsertRowExpr`

```

    QueryResult Insert(const std::string &db_name, const std::string &table_name, std::vector<InsertRowExpr *> *&insert_rows);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `i64`

```

    QueryResult SetVariableOrConfig(const std::string &name, i64 value, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `import`

```

import :query_options;
import :infinity_type;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `import_options`

```

    QueryResult Import(const std::string &db_name, const std::string &table_name, const std::string &path, ImportOptions import_options);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `index`

```
import column_def;
import create_index_info;
import insert_row_expr;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `index_comment`

```
                            const std::string &index_name,
                            const std::string &index_comment,
                            I...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `index_info_ptr`

```
                            const std::string &index_comment,
                            IndexInfo *index_info_ptr,
                            const...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `index_name`

```
                            const std::string &table_name,
                            const std::string &index_name,
                            cons...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `infinity`

```

export module infinity_core:infinity;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:infinity;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `infinity_type`

```
import :query_options;
import :infinity_type;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `insert_row_expr`

```
import create_index_info;
import insert_row_expr;
import parsed_expr;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `insert_rows`

```

    QueryResult Insert(const std::string &db_name, const std::string &table_name, std::vector<InsertRowExpr *> *&insert_rows);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `interface`

```

    // Admin interface
    QueryResult AdminShowLogs();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `is_admin_show_node`

```
private:
    std::variant<std::unique_ptr<QueryContext>, QueryResult> GetQueryContext(bool is_admin_stmt = false, bool is_admin_show_node = false) con...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `is_admin_stmt`

```
private:
    std::variant<std::unique_ptr<QueryContext>, QueryResult> GetQueryContext(bool is_admin_stmt = false, bool is_admin_show_node = false) con...
```

[↑ Back to docs](infinity_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ListCaches`

```
    QueryResult ShowFunction(const std::string &function_name);
    QueryResult ListCaches();
    QueryResult ShowCache();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ListDatabases`

```

    QueryResult ListDatabases();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ListSnapshots`

```

    QueryResult ListSnapshots();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ListTableIndexes`

```

    QueryResult ListTableIndexes(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `LocalConnect`

```

    static std::shared_ptr<Infinity> LocalConnect();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `LocalDisconnect`

```

    void LocalDisconnect();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `LocalInit`

```

    static void LocalInit(const std::string &path, const std::string &config_path = "");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `LocalUnInit`

```

    static void LocalUnInit();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `leader_address`

```
    QueryResult AdminSetLeader(std::string node_name);
    QueryResult AdminSetFollower(std::string node_name, const std::string &leader_address);
   ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_cppm_docs.md)


## M

### `Metrics`

```

    // Metrics
    QueryResult ShowBuffer();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](infinity_cppm_docs.md)


## N

### `name`

```

namespace infinity {
class BaseSession;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `namespace`

```

namespace infinity {
class BaseSession;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `need`

```

    // TODO: ask whether need to add snapshot related functions
    // QueryResult CreateTableSnapshot(const std::string &db_name, const std::string ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `new_table_name`

```

    QueryResult RenameTable(const std::string &db_name, const std::string &table_name, const std::string &new_table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `node_name`

```
    QueryResult AdminSetStandalone();
    QueryResult AdminSetLeader(std::string node_name);
    QueryResult AdminSetFollower(std::string node_name, c...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)


## O

### `Optimize`

```

    QueryResult Optimize(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `OrderByExpr`

```
                        std::vector<ParsedExpr *> *highlight_columns,
                        std::vector<OrderByExpr *> *order_by_list,
             ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `object_name`

```
    QueryResult ShowObjects();
    QueryResult ShowObject(const std::string &object_name);
    QueryResult ShowFilesInObject();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `offset`

```
                        ParsedExpr *limit,
                        ParsedExpr *offset,
                        std::vector<ParsedExpr *> *output_colum...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `options`

```

import :query_options;
import :infinity_type;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `order_by_list`

```
                        std::vector<ParsedExpr *> *highlight_columns,
                        std::vector<OrderByExpr *> *order_by_list,
             ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `output_columns`

```
                        ParsedExpr *offset,
                        std::vector<ParsedExpr *> *output_columns,
                        std::vector<Par...
```

[↑ Back to docs](infinity_cppm_docs.md)


## P

### `ParsedExpr`

```
                       const std::string &table_name,
                       std::vector<ParsedExpr *> *columns,
                       const std::str...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `parsed_expr`

```
import insert_row_expr;
import parsed_expr;
import update_statement;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `path`

```

    static void LocalInit(const std::string &path, const std::string &config_path = "");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `private`

```

private:
    std::variant<std::unique_ptr<QueryContext>, QueryResult> GetQueryContext(bool is_admin_stmt = false, bool is_admin_show_node = false) co...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `public`

```
export class Infinity {
public:
    Infinity() = default;
```

[↑ Back to docs](infinity_cppm_docs.md)


## Q

### `Query`

```
class BaseSession;
class QueryContext;
class QueryResult;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `QueryContext`

```
class BaseSession;
class QueryContext;
class QueryResult;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `QueryResult`

```
class QueryContext;
class QueryResult;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `query_index`

```
    QueryResult ShowQueries();
    QueryResult ShowQuery(uint64_t query_index);
    QueryResult ShowTransactions();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `query_options`

```

import :query_options;
import :infinity_type;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `query_text`

```
    // For embedded sqllogictest
    QueryResult Query(const std::string &query_text);

```

[↑ Back to docs](infinity_cppm_docs.md)


## R

### `RemoteConnect`

```
public:
    static std::shared_ptr<Infinity> RemoteConnect();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `RemoteDisconnect`

```

    void RemoteDisconnect();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `RenameTable`

```

    QueryResult RenameTable(const std::string &db_name, const std::string &table_name, const std::string &new_table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `RestoreDatabaseSnapshot`

```

    QueryResult RestoreDatabaseSnapshot(const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `RestoreSystemSnapshot`

```

    QueryResult RestoreSystemSnapshot(const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `RestoreTableSnapshot`

```

    QueryResult RestoreTableSnapshot(const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `related`

```

    // Database related functions
    QueryResult CreateTable(const std::string &db_name,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_cppm_docs.md)


## S

### `Search`

```
                        ExplainType explain_type,
                        SearchExpr *&search_expr,
                        ParsedExpr *filter,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `SearchExpr`

```
                        ExplainType explain_type,
                        SearchExpr *&search_expr,
                        ParsedExpr *filter,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `SegmentID`

```

    QueryResult ShowIndexSegment(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `SetScope`

```

    QueryResult SetVariableOrConfig(const std::string &name, bool value, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `SetVariableOrConfig`

```

    QueryResult SetVariableOrConfig(const std::string &name, bool value, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowBlock`

```

    QueryResult ShowBlock(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id, const BlockID &block_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowBlockColumn`

```

    QueryResult ShowBlockColumn(const std::string &db_name,
                                const std::string &table_name,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowBlocks`

```

    QueryResult ShowBlocks(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowBuffer`

```
    // Metrics
    QueryResult ShowBuffer();
    QueryResult ShowProfiles();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowCache`

```
    QueryResult ListCaches();
    QueryResult ShowCache();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowColumns`

```

    QueryResult ShowColumns(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowConfig`

```

    QueryResult ShowConfig(const std::string &config_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowConfigs`

```

    QueryResult ShowConfigs();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowDatabase`

```

    QueryResult ShowDatabase(const std::string &db_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowFilesInObject`

```
    QueryResult ShowObject(const std::string &object_name);
    QueryResult ShowFilesInObject();
    QueryResult ShowMemory();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowFunction`

```
    QueryResult ShowMemoryAllocations();
    QueryResult ShowFunction(const std::string &function_name);
    QueryResult ListCaches();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowIndex`

```

    QueryResult ShowIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowIndexChunk`

```

    QueryResult ShowIndexChunks(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowIndexChunks`

```

    QueryResult ShowIndexChunks(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowIndexSegment`

```

    QueryResult ShowIndexSegment(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowLogs`

```
    QueryResult ShowTransactions();
    QueryResult ShowLogs();
    QueryResult ShowObjects();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowMemindex`

```
    QueryResult ShowProfiles();
    QueryResult ShowMemindex();
    QueryResult ShowQueries();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowMemory`

```
    QueryResult ShowFilesInObject();
    QueryResult ShowMemory();
    QueryResult ShowMemoryObjects();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowMemoryAllocations`

```
    QueryResult ShowMemoryObjects();
    QueryResult ShowMemoryAllocations();
    QueryResult ShowFunction(const std::string &function_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowMemoryObjects`

```
    QueryResult ShowMemory();
    QueryResult ShowMemoryObjects();
    QueryResult ShowMemoryAllocations();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowObject`

```
    QueryResult ShowLogs();
    QueryResult ShowObjects();
    QueryResult ShowObject(const std::string &object_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowObjects`

```
    QueryResult ShowLogs();
    QueryResult ShowObjects();
    QueryResult ShowObject(const std::string &object_name);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowProfiles`

```
    QueryResult ShowBuffer();
    QueryResult ShowProfiles();
    QueryResult ShowMemindex();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowQueries`

```
    QueryResult ShowMemindex();
    QueryResult ShowQueries();
    QueryResult ShowQuery(uint64_t query_index);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowQuery`

```
    QueryResult ShowQueries();
    QueryResult ShowQuery(uint64_t query_index);
    QueryResult ShowTransactions();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowSegment`

```

    QueryResult ShowSegment(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowSegments`

```

    QueryResult ShowSegments(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowSnapshot`

```

    QueryResult ShowSnapshot(const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowSnapshots`

```

    // QueryResult ShowSnapshots();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowTable`

```

    QueryResult ShowTable(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowTables`

```

    QueryResult ShowTables(const std::string &db_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowTransactions`

```
    QueryResult ShowQuery(uint64_t query_index);
    QueryResult ShowTransactions();
    QueryResult ShowLogs();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowVariable`

```

    QueryResult ShowVariable(const std::string &variable_name, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `ShowVariables`

```

    QueryResult ShowVariables(SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `scope`

```

    QueryResult SetVariableOrConfig(const std::string &name, bool value, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `search_expr`

```
import explain_statement;
import search_expr;
import select_statement;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `segment_id`

```

    QueryResult ShowIndexSegment(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `select_statement`

```
import search_expr;
import select_statement;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `session_`

```

    std::shared_ptr<BaseSession> session_{};
};
```

[↑ Back to docs](infinity_cppm_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<Infinity> RemoteConnect();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `size_t`

```
                                const BlockID &block_id,
                                const std::size_t &column_id);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `snapshot`

```

    QueryResult CreateDatabaseSnapshot(const std::string &db_name, const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `snapshot_name`

```

    QueryResult CreateDatabaseSnapshot(const std::string &db_name, const std::string &snapshot_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `sqllogictest`

```

    // For embedded sqllogictest
    QueryResult Query(const std::string &query_text);
```

[↑ Back to docs](infinity_cppm_docs.md)

### `static`

```

    static void LocalInit(const std::string &path, const std::string &config_path = "");

```

[↑ Back to docs](infinity_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](infinity_cppm_docs.md)

### `string`

```

    static void LocalInit(const std::string &path, const std::string &config_path = "");

```

[↑ Back to docs](infinity_cppm_docs.md)


## T

### `TODO`

```

    // TODO: ask whether need to add snapshot related functions
    // QueryResult CreateTableSnapshot(const std::string &db_name, const std::string ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Table`

```
    // Database related functions
    QueryResult CreateTable(const std::string &db_name,
                            const std::string &table_name,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `TableConstraint`

```
                            std::vector<ColumnDef *> column_defs,
                            std::vector<TableConstraint *> constraints,
            ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `TestCommand`

```

    QueryResult TestCommand(const std::string &command_content);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `table_name`

```

    QueryResult Compact(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `total_hits_count_flag`

```
                       ParsedExpr *having,
                       bool total_hits_count_flag);

```

[↑ Back to docs](infinity_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `Update`

```

    QueryResult Update(const std::string &db_name, const std::string &table_name, ParsedExpr *filter, std::vector<UpdateExpr *> *update_list);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `UpdateExpr`

```

    QueryResult Update(const std::string &db_name, const std::string &table_name, ParsedExpr *filter, std::vector<UpdateExpr *> *update_list);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `uint64_t`

```

    uint64_t GetSessionId();

```

[↑ Back to docs](infinity_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_cppm_docs.md)

### `unique_ptr`

```
private:
    std::variant<std::unique_ptr<QueryContext>, QueryResult> GetQueryContext(bool is_admin_stmt = false, bool is_admin_show_node = false) con...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `update_list`

```

    QueryResult Update(const std::string &db_name, const std::string &table_name, ParsedExpr *filter, std::vector<UpdateExpr *> *update_list);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `update_statement`

```
import parsed_expr;
import update_statement;
import explain_statement;
```

[↑ Back to docs](infinity_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_cppm_docs.md)

### `value`

```

    QueryResult SetVariableOrConfig(const std::string &name, bool value, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `var_name`

```
    QueryResult AdminShowVariables();
    QueryResult AdminShowVariable(std::string var_name);
    QueryResult AdminShowNodes();
```

[↑ Back to docs](infinity_cppm_docs.md)

### `variable_name`

```

    QueryResult ShowVariable(const std::string &variable_name, SetScope scope);

```

[↑ Back to docs](infinity_cppm_docs.md)

### `variant`

```
private:
    std::variant<std::unique_ptr<QueryContext>, QueryResult> GetQueryContext(bool is_admin_stmt = false, bool is_admin_show_node = false) con...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `vector`

```
                            const std::string &table_name,
                            std::vector<ColumnDef *> column_defs,
                         ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `void`

```

    static void LocalInit(const std::string &path, const std::string &config_path = "");

```

[↑ Back to docs](infinity_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `whether`

```

    // TODO: ask whether need to add snapshot related functions
    // QueryResult CreateTableSnapshot(const std::string &db_name, const std::string ...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
