# Keywords Index: infinity_impl.cpp

**Source:** `src/main/infinity_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AddColumns`

```

QueryResult Infinity::AddColumns(const std::string &db_name, const std::string &table_name, std::vector<std::shared_ptr<ColumnDef>> column_defs) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AddColumnsStatement`

```

    auto add_columns_statement = std::make_unique<AddColumnsStatement>(db_name.c_str(), table_name.c_str());
    add_columns_statement->column_defs_ ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminRemoveNode`

```

QueryResult Infinity::AdminRemoveNode(std::string node_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminSetAdmin`

```

QueryResult Infinity::AdminSetAdmin() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminSetFollower`

```

QueryResult Infinity::AdminSetFollower(std::string node_name, const std::string &leader_address) {
    std::unique_ptr<QueryContext> query_context_pt...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminSetLeader`

```

QueryResult Infinity::AdminSetLeader(std::string node_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminSetLearner`

```

QueryResult Infinity::AdminSetLearner(std::string node_name, const std::string &leader_address) {
    std::unique_ptr<QueryContext> query_context_ptr...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminSetStandalone`

```

QueryResult Infinity::AdminSetStandalone() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowConfigs`

```

QueryResult Infinity::AdminShowConfigs() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowCurrentNode`

```

QueryResult Infinity::AdminShowCurrentNode() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowLog`

```

QueryResult Infinity::AdminShowLogs() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowLogs`

```

QueryResult Infinity::AdminShowLogs() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowNode`

```

QueryResult Infinity::AdminShowNodes() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowNodes`

```

QueryResult Infinity::AdminShowNodes() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowVariable`

```

QueryResult Infinity::AdminShowVariables() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminShowVariables`

```

QueryResult Infinity::AdminShowVariables() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminStatement`

```

    auto admin_statement = std::make_unique<AdminStatement>();
    admin_statement->admin_type_ = AdminStmtType::kListLogFiles;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AdminStmtType`

```
    auto admin_statement = std::make_unique<AdminStatement>();
    admin_statement->admin_type_ = AdminStmtType::kListLogFiles;
    QueryResult result...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AlterIndex`

```

QueryResult Infinity::AlterIndex(const std::string &db_name, const std::string &table_name, AlterIndexOptions alter_index_option) {
    std::unique_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AlterIndexOptions`

```

QueryResult Infinity::AlterIndex(const std::string &db_name, const std::string &table_name, AlterIndexOptions alter_index_option) {
    std::unique_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `AlterIndexStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<AlterIndexStatement> alter_index_statement = std::make_unique<AlterIn...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `add_columns_statement`

```

    auto add_columns_statement = std::make_unique<AddColumnsStatement>(db_name.c_str(), table_name.c_str());
    add_columns_statement->column_defs_ ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `admin_statement`

```
import alter_statement;
import admin_statement;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `admin_type_`

```
    auto admin_statement = std::make_unique<AdminStatement>();
    admin_statement->admin_type_ = AdminStmtType::kListLogFiles;
    QueryResult result...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `alter_index_option`

```

QueryResult Infinity::AlterIndex(const std::string &db_name, const std::string &table_name, AlterIndexOptions alter_index_option) {
    std::unique_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `alter_index_statement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<AlterIndexStatement> alter_index_statement = std::make_unique<AlterIn...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `alter_statement`

```
import optimize_statement;
import alter_statement;
import admin_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `auto`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    auto compact_statement = std::make_unique<ManualCompactStatement>(db_name, table_name...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `BlockID`

```

QueryResult Infinity::ShowBlock(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id, const BlockID &block_id) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `block_id`

```

QueryResult Infinity::ShowBlock(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id, const BlockID &block_id) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `block_id_`

```
    show_statement->segment_id_ = segment_id;
    show_statement->block_id_ = block_id;
    show_statement->show_type_ = ShowStmtType::kBlock;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `bool`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `break`

```
            show_statement->show_type_ = ShowStmtType::kGlobalVariable;
            break;
        }
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CheckTable`

```

    command_statement->command_info_ = std::make_unique<CheckTable>(table_name_internal.c_str());
    QueryResult result = query_context_ptr->QuerySt...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ChunkID`

```
                                     SegmentID segment_id,
                                     ChunkID chunk_id) {
    std::unique_ptr<QueryContext> ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Cleanup`

```

QueryResult Infinity::Cleanup() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CleanupCmd`

```

    command_statement->command_info_ = std::make_unique<CleanupCmd>();

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ColumnDef`

```
                                  const std::string &table_name,
                                  std::vector<ColumnDef *> column_defs,
             ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CommandStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<CommandStatement> command_statement = std::make_unique<CommandStateme...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Compact`

```

QueryResult Infinity::Compact(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CompactTable`

```

QueryResult Infinity::CompactTable(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CopyStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<CopyStatement> import_statement = std::make_unique<CopyStatement>();

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateDatabase`

```

QueryResult Infinity::CreateDatabase(const std::string &schema_name, const CreateDatabaseOptions &create_db_options, const std::string &comment) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateDatabaseOptions`

```

QueryResult Infinity::CreateDatabase(const std::string &schema_name, const CreateDatabaseOptions &create_db_options, const std::string &comment) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateDatabaseSnapshot`

```

QueryResult Infinity::CreateDatabaseSnapshot(const std::string &db_name, const std::string &snapshot_name) {
    std::unique_ptr<QueryContext> query_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateIndex`

```

QueryResult Infinity::CreateIndex(const std::string &db_name,
                                  const std::string &table_name,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateIndexInfo`

```
    std::unique_ptr<CreateStatement> create_statement = std::make_unique<CreateStatement>();
    std::shared_ptr<CreateIndexInfo> create_index_info = ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateIndexOptions`

```
                                  IndexInfo *index_info_ptr,
                                  const CreateIndexOptions &create_index_options) {
    s...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateLocalSession`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    infinity_ptr->session_ = session_mgr->CreateLocalSession();
    r...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateQueryProfiler`

```
    query_context_ptr = std::move(std::get<std::unique_ptr<QueryContext>>(result));                                                                  \...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateRemoteSession`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    std::shared_ptr<RemoteSession> remote_session = session_mgr->Crea...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateSchemaInfo`

```
    std::unique_ptr<CreateStatement> create_statement = std::make_unique<CreateStatement>();
    std::shared_ptr<CreateSchemaInfo> create_schema_info ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<CreateStatement> create_statement = std::make_unique<CreateStatement>...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateSystemSnapshot`

```

QueryResult Infinity::CreateSystemSnapshot(const std::string &snapshot_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateTable`

```

QueryResult Infinity::CreateTable(const std::string &db_name,
                                  const std::string &table_name,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateTableInfo`

```
    std::unique_ptr<CreateStatement> create_statement = std::make_unique<CreateStatement>();
    std::shared_ptr<CreateTableInfo> create_table_info = ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateTableOptions`

```
                                  std::vector<TableConstraint *> constraints,
                                  CreateTableOptions create_table_option...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `CreateTableSnapshot`

```

QueryResult Infinity::CreateTableSnapshot(const std::string &db_name, const std::string &table_name, const std::string &snapshot_name) {
    std::uni...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `c_str`

```

    command_statement->command_info_ = std::make_unique<UseCmd>(db_name.c_str());
    QueryResult result = query_context_ptr->QueryStatement(command_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `cannot`

```
    } else {
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}", config_path));
        std::unique_ptr<DefaultConfig> default_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `case`

```
    switch (scope) {
        case SetScope::kGlobal: {
            show_statement->show_type_ = ShowStmtType::kGlobalVariable;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `catalog`

```
        default_config->default_data_dir_ = fmt::format("{}/data", path);
        default_config->default_catalog_dir_ = fmt::format("{}/catalog", pat...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `check_start`

```
    }
    bool check_start = !is_admin_stmt || (!context.IsAdminRole() && !is_admin_show_node); // refactor by old code
    bool error = check_start &...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `chunk_id`

```
                                     SegmentID segment_id,
                                     ChunkID chunk_id) {
    std::unique_ptr<QueryContext> ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `chunk_id_`

```
    show_statement->segment_id_ = segment_id;
    show_statement->chunk_id_ = chunk_id;
    show_statement->show_type_ = ShowStmtType::kIndexChunk;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `code`

```
    }
    bool check_start = !is_admin_stmt || (!context.IsAdminRole() && !is_admin_show_node); // refactor by old code
    bool error = check_start &...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_def`

```
import compact_statement;
import column_def;
import statement_common;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_def_ptr`

```
    create_table_info->column_defs_ = std::move(column_defs);
    for (ColumnDef *column_def_ptr : create_table_info->column_defs_) {
        ToLower(...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_defs`

```
                                  const std::string &table_name,
                                  std::vector<ColumnDef *> column_defs,
             ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_defs_`

```

    create_table_info->column_defs_ = std::move(column_defs);
    for (ColumnDef *column_def_ptr : create_table_info->column_defs_) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_expr`

```
                             ExportOptions export_options) {
    DeferFn free_column_expressions([&]() {
        if (columns != nullptr) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_id`

```
                                      const BlockID &block_id,
                                      const size_t &column_id) {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_id_`

```
    show_statement->block_id_ = block_id;
    show_statement->column_id_ = column_id;
    show_statement->show_type_ = ShowStmtType::kBlockColumn;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_name`

```

    ToLower(index_info_ptr->column_name_);
    for (InitParameter *init_param_ptr : *index_info_ptr->index_param_list_) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_name_`

```

    ToLower(index_info_ptr->column_name_);
    for (InitParameter *init_param_ptr : *index_info_ptr->index_param_list_) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_names`

```

QueryResult Infinity::DropColumns(const std::string &db_name, const std::string &table_name, std::vector<std::string> column_names) {
    std::unique...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `column_names_`

```
    auto drop_columns_statement = std::make_unique<DropColumnsStatement>(db_name.c_str(), table_name.c_str());
    drop_columns_statement->column_name...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `columns`

```
    for (auto &insert_row_expr_ptr : *insert_rows) {
        for (auto &column_name : insert_row_expr_ptr->columns_) {
            ToLower(column_name...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `columns_`

```
    for (auto &insert_row_expr_ptr : *insert_rows) {
        for (auto &column_name : insert_row_expr_ptr->columns_) {
            ToLower(column_name...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `command_content`

```

QueryResult Infinity::TestCommand(const std::string &command_content) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `command_info_`

```

    command_statement->command_info_ = std::make_unique<UseCmd>(db_name.c_str());
    QueryResult result = query_context_ptr->QueryStatement(command_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `command_statement`

```
import show_statement;
import command_statement;
import flush_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `comment`

```

QueryResult Infinity::CreateDatabase(const std::string &schema_name, const CreateDatabaseOptions &create_db_options, const std::string &comment) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `comment_`

```
    create_statement->create_info_->conflict_type_ = create_db_options.conflict_type_;
    create_statement->create_info_->comment_ = comment;
    Que...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `compact_statement`

```
import flush_statement;
import compact_statement;
import column_def;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `config`

```
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(InfinityContext::ins...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `config_name`

```

QueryResult Infinity::ShowConfig(const std::string &config_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `config_path`

```

void Infinity::LocalInit(const std::string &path, const std::string &config_path) {
    if (!config_path.empty() && VirtualStore::Exists(config_path)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `config_path_ptr`

```
    if (!config_path.empty() && VirtualStore::Exists(config_path)) {
        std::shared_ptr<std::string> config_path_ptr = std::make_shared<std::stri...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `conflict_type_`

```
    create_statement->create_info_ = create_schema_info;
    create_statement->create_info_->conflict_type_ = create_db_options.conflict_type_;
    cr...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `const`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `constraint`

```
                                  std::vector<ColumnDef *> column_defs,
                                  std::vector<TableConstraint *> constraints,
...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `constraints`

```
                                  std::vector<ColumnDef *> column_defs,
                                  std::vector<TableConstraint *> constraints,
...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `constraints_`

```
    }
    create_table_info->constraints_ = std::move(constraints);
    create_table_info->conflict_type_ = create_table_options.conflict_type_;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `context`

```
import :query_result;
import :infinity_context;
import :query_context;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `copy_file_type_`

```
    import_statement->header_ = import_options.header_;
    import_statement->copy_file_type_ = import_options.copy_file_type_;
    import_statement->...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `copy_from_`

```

    import_statement->copy_from_ = true;
    import_statement->file_path_ = path;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `copy_statement`

```
import insert_statement;
import copy_statement;
import parsed_expr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_db_options`

```

QueryResult Infinity::CreateDatabase(const std::string &schema_name, const CreateDatabaseOptions &create_db_options, const std::string &comment) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_index_info`

```
import statement_common;
import create_index_info;
import drop_index_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_index_options`

```
                                  IndexInfo *index_info_ptr,
                                  const CreateIndexOptions &create_index_options) {
    s...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_info_`

```
    ToLower(create_schema_info->schema_name_);
    create_statement->create_info_ = create_schema_info;
    create_statement->create_info_->conflict_t...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_schema_info`

```
import drop_statement;
import create_schema_info;
import drop_schema_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_statement`

```

import create_statement;
import drop_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_table_info`

```
import drop_schema_info;
import create_table_info;
import drop_table_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `create_table_options`

```
                                  std::vector<TableConstraint *> constraints,
                                  CreateTableOptions create_table_option...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## D

### `DefaultConfig`

```
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}", config_path));
        std::unique_ptr<DefaultConfig> default_config = std:...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DeferFn`

```
                                  CreateTableOptions create_table_options) {
    DeferFn free_create_table([&]() {
        for (auto &column_def : col...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Delete`

```

QueryResult Infinity::Delete(const std::string &db_name, const std::string &table_name, ParsedExpr *filter) {
    std::unique_ptr<QueryContext> query...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DeleteStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<DeleteStatement> delete_statement = std::make_unique<DeleteStatement>...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropColumns`

```

QueryResult Infinity::DropColumns(const std::string &db_name, const std::string &table_name, std::vector<std::string> column_names) {
    std::unique...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropColumnsStatement`

```

    auto drop_columns_statement = std::make_unique<DropColumnsStatement>(db_name.c_str(), table_name.c_str());
    drop_columns_statement->column_nam...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropDatabase`

```

QueryResult Infinity::DropDatabase(const std::string &schema_name, const DropDatabaseOptions &drop_database_options) {
    std::unique_ptr<QueryConte...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropDatabaseOptions`

```

QueryResult Infinity::DropDatabase(const std::string &schema_name, const DropDatabaseOptions &drop_database_options) {
    std::unique_ptr<QueryConte...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropIndex`

```

QueryResult Infinity::DropIndex(const std::string &db_name,
                                const std::string &table_name,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropIndexInfo`

```
    std::unique_ptr<DropStatement> drop_statement = std::make_unique<DropStatement>();
    std::shared_ptr<DropIndexInfo> drop_index_info = std::make_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropIndexOptions`

```
                                const std::string &index_name,
                                const DropIndexOptions &drop_index_options) {
    std::...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropSchemaInfo`

```
    std::unique_ptr<DropStatement> drop_statement = std::make_unique<DropStatement>();
    std::shared_ptr<DropSchemaInfo> drop_schema_info = std::mak...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropSnapshot`

```

QueryResult Infinity::DropSnapshot(const std::string &snapshot_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<DropStatement> drop_statement = std::make_unique<DropStatement>();
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropTable`

```

QueryResult Infinity::DropTable(const std::string &db_name, const std::string &table_name, const DropTableOptions &options) {
    std::unique_ptr<Que...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropTableInfo`

```
    std::unique_ptr<DropStatement> drop_statement = std::make_unique<DropStatement>();
    std::shared_ptr<DropTableInfo> drop_table_info = std::make_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DropTableOptions`

```

QueryResult Infinity::DropTable(const std::string &db_name, const std::string &table_name, const DropTableOptions &options) {
    std::unique_ptr<Que...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DumpIndex`

```

QueryResult Infinity::DumpIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    std::unique_ptr<Query...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `DumpIndexCmd`

```

    command_statement->command_info_ = std::make_unique<DumpIndexCmd>(db_name.c_str(), table_name.c_str(), index_name.c_str());

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `data`

```
        default_config->default_log_dir_ = fmt::format("{}/log", path);
        default_config->default_data_dir_ = fmt::format("{}/data", path);
    ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `db_name`

```

    std::string db_name = schema_name;
    ToLower(db_name);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `db_name_`

```

    ToLower(compact_statement->db_name_);
    ToLower(compact_statement->table_name_);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default`

```
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}", config_path));
        std::unique_ptr<DefaultConfig> default_config = std:...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_catalog_dir_`

```
        default_config->default_data_dir_ = fmt::format("{}/data", path);
        default_config->default_catalog_dir_ = fmt::format("{}/catalog", pat...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_config`

```
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}", config_path));
        std::unique_ptr<DefaultConfig> default_config = std:...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_data_dir_`

```
        default_config->default_log_dir_ = fmt::format("{}/log", path);
        default_config->default_data_dir_ = fmt::format("{}/data", path);
    ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_log_dir_`

```
        std::unique_ptr<DefaultConfig> default_config = std::make_unique<DefaultConfig>();
        default_config->default_log_dir_ = fmt::format("{}/...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_log_level_`

```

        default_config->default_log_level_ = LogLevel::kInfo;
        default_config->default_log_to_stdout_ = false;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_log_to_stdout_`

```
        default_config->default_log_level_ = LogLevel::kInfo;
        default_config->default_log_to_stdout_ = false;
        InfinityContext::instanc...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_persistence_dir_`

```
        default_config->default_resource_dir_ = fmt::format("{}/resource", path);
        default_config->default_persistence_dir_ = fmt::format("{}/p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_resource_dir_`

```
        default_config->default_temp_dir_ = fmt::format("{}/tmp", path);
        default_config->default_resource_dir_ = fmt::format("{}/resource", pa...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_temp_dir_`

```
        default_config->default_wal_dir_ = fmt::format("{}/wal", path);
        default_config->default_temp_dir_ = fmt::format("{}/tmp", path);
     ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `default_wal_dir_`

```
        default_config->default_catalog_dir_ = fmt::format("{}/catalog", path);
        default_config->default_wal_dir_ = fmt::format("{}/wal", path)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `define`

```

#define GET_QUERY_CONTEXT(result, query_context_ptr)                                                                                                 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `delete`

```
import parsed_expr;
import delete_statement;
import update_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `delete_statement`

```
import parsed_expr;
import delete_statement;
import update_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `delimiter_`

```
    import_statement->copy_file_type_ = import_options.copy_file_type_;
    import_statement->delimiter_ = import_options.delimiter_;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `double`

```

QueryResult Infinity::SetVariableOrConfig(const std::string &name, double value, SetScope scope) {
    std::unique_ptr<QueryContext> query_context_pt...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_columns_statement`

```

    auto drop_columns_statement = std::make_unique<DropColumnsStatement>(db_name.c_str(), table_name.c_str());
    drop_columns_statement->column_nam...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_database_options`

```

QueryResult Infinity::DropDatabase(const std::string &schema_name, const DropDatabaseOptions &drop_database_options) {
    std::unique_ptr<QueryConte...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_index_info`

```
import create_index_info;
import drop_index_info;
import insert_row_expr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_index_options`

```
                                const std::string &index_name,
                                const DropIndexOptions &drop_index_options) {
    std::...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_info_`

```

    drop_statement->drop_info_ = drop_schema_info;
    drop_statement->drop_info_->conflict_type_ = drop_database_options.conflict_type_;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_schema_info`

```
import create_schema_info;
import drop_schema_info;
import create_table_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_statement`

```
import create_statement;
import drop_statement;
import create_schema_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `drop_table_info`

```
import create_table_info;
import drop_table_info;
import show_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## E

### `Exists`

```
void Infinity::LocalInit(const std::string &path, const std::string &config_path) {
    if (!config_path.empty() && VirtualStore::Exists(config_path))...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Explain`

```

QueryResult Infinity::Explain(const std::string &db_name,
                              const std::string &table_name,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ExplainStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<ExplainStatement> explain_statement = std::make_unique<ExplainStateme...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ExplainType`

```
                              const std::string &table_name,
                              ExplainType explain_type,
                              Sea...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Export`

```

QueryResult Infinity::Export(const std::string &db_name,
                             const std::string &table_name,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ExportOptions`

```
                             const std::string &path,
                             ExportOptions export_options) {
    DeferFn free_column_expressions...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `else`

```
        InfinityContext::instance().InitPhase1(config_path_ptr);
    } else {
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `emplace_back`

```
        }
        insert_statement->insert_rows_.emplace_back(insert_row_expr_ptr);
        insert_row_expr_ptr = nullptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `empty`

```
void Infinity::LocalInit(const std::string &path, const std::string &config_path) {
    if (!config_path.empty() && VirtualStore::Exists(config_path))...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `error`

```
    bool check_start = !is_admin_stmt || (!context.IsAdminRole() && !is_admin_show_node); // refactor by old code
    bool error = check_start && !con...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `explain_statement`

```
import update_statement;
import explain_statement;
import search_expr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `explain_type`

```
                              const std::string &table_name,
                              ExplainType explain_type,
                              Sea...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `export_options`

```
                             const std::string &path,
                             ExportOptions export_options) {
    DeferFn free_column_expressions...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `export_statement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<CopyStatement> export_statement = std::make_unique<CopyStatement>();

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `expr_array_`

```

    export_statement->expr_array_ = columns;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `expression`

```
                             ExportOptions export_options) {
    DeferFn free_column_expressions([&]() {
        if (columns != nullptr) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## F

### `Flush`

```

QueryResult Infinity::Flush(const std::string &flush_type) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `FlushStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<FlushStatement> flush_statement = std::make_unique<FlushStatement>();...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `FlushType`

```
    if (flush_type == "data") {
        flush_statement->type_ = FlushType::kData;
    } else if (flush_type == "catalog") {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ForceCheckpoint`

```

QueryResult Infinity::ForceCheckpoint() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `false`

```
        default_config->default_log_level_ = LogLevel::kInfo;
        default_config->default_log_to_stdout_ = false;
        InfinityContext::instanc...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `file_name_`

```
    show_statement->show_type_ = ShowStmtType::kPersistenceObject;
    show_statement->file_name_ = filename;
    QueryResult result = query_context_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `file_path_`

```
    import_statement->copy_from_ = true;
    import_statement->file_path_ = path;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `filename`

```

QueryResult Infinity::ShowObject(const std::string &filename) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `filter`

```

QueryResult Infinity::Delete(const std::string &db_name, const std::string &table_name, ParsedExpr *filter) {
    std::unique_ptr<QueryContext> query...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `find`

```
    } else {
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}", config_path));
        std::unique_ptr<DefaultConfig> default_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `flush`

```
import command_statement;
import flush_statement;
import compact_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `flush_statement`

```
import command_statement;
import flush_statement;
import compact_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `flush_type`

```

QueryResult Infinity::Flush(const std::string &flush_type) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `fmt`

```

void Infinity::Hello() { fmt::print("hello infinity\n"); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `format`

```
    } else {
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}", config_path));
        std::unique_ptr<DefaultConfig> default_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_column_expressions`

```
                             ExportOptions export_options) {
    DeferFn free_column_expressions([&]() {
        if (columns != nullptr) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_create_table`

```
                                  CreateTableOptions create_table_options) {
    DeferFn free_create_table([&]() {
        for (auto &column_def : col...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_group_by_list`

```
    });
    DeferFn free_group_by_list([&]() {
        if (group_by_list != nullptr) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_highlight_columns`

```
    });
    DeferFn free_highlight_columns([&]() {
        if (highlight_columns != nullptr) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_insert_rows`

```
QueryResult Infinity::Insert(const std::string &db_name, const std::string &table_name, std::vector<InsertRowExpr *> *&insert_rows) {
    DeferFn free...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_order_by_list`

```
    });
    DeferFn free_order_by_list([&]() {
        if (order_by_list != nullptr) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_output_columns`

```
                              ParsedExpr *having) {
    DeferFn free_output_columns([&]() {
        if (output_columns != nullptr) {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `free_update_list`

```
QueryResult Infinity::Update(const std::string &db_name, const std::string &table_name, ParsedExpr *filter, std::vector<UpdateExpr *> *update_list) {
...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `function_name`

```

QueryResult Infinity::ShowFunction(const std::string &function_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `function_name_`

```
    show_statement->show_type_ = ShowStmtType::kFunction;
    show_statement->function_name_ = function_name;
    QueryResult result = query_context_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## G

### `GET_QUERY_CONTEXT`

```

#define GET_QUERY_CONTEXT(result, query_context_ptr)                                                                                                 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `GetDatabase`

```

QueryResult Infinity::GetDatabase(const std::string &schema_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `GetQueryContext`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `GetSessionId`

```

u64 Infinity::GetSessionId() { return session_->session_id(); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `GetTable`

```

QueryResult Infinity::GetTable(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr = std...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `get`

```
    }
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(InfinityContex...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `group_by`

```
                              std::vector<OrderByExpr *> *order_by_list,
                              std::vector<ParsedExpr *> *group_by_list,
     ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `group_by_list`

```
                              std::vector<OrderByExpr *> *order_by_list,
                              std::vector<ParsedExpr *> *group_by_list,
     ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `group_by_list_`

```
    select_statement->order_by_list_ = order_by_list;
    select_statement->group_by_list_ = group_by_list;
    select_statement->having_expr_ = havin...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## H

### `Hello`

```

void Infinity::Hello() { fmt::print("hello infinity\n"); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `having`

```
                              std::vector<ParsedExpr *> *group_by_list,
                              ParsedExpr *having) {
    DeferFn free_output_co...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `having_expr_`

```
    select_statement->group_by_list_ = group_by_list;
    select_statement->having_expr_ = having;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `header_`

```

    import_statement->header_ = import_options.header_;
    import_statement->copy_file_type_ = import_options.copy_file_type_;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `hello`

```

void Infinity::Hello() { fmt::print("hello infinity\n"); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `highlight_column`

```
                              std::vector<ParsedExpr *> *output_columns,
                              std::vector<ParsedExpr *> *highlight_columns,
 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `highlight_columns`

```
                              std::vector<ParsedExpr *> *output_columns,
                              std::vector<ParsedExpr *> *highlight_columns,
 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `highlight_list_`

```
    select_statement->select_list_ = output_columns;
    select_statement->highlight_list_ = highlight_columns;
    select_statement->where_expr_ = fi...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `holds_alternative`

```
#define GET_QUERY_CONTEXT(result, query_context_ptr)                                                                                                 \...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## I

### `Import`

```

QueryResult Infinity::Import(const std::string &db_name, const std::string &table_name, const std::string &path, ImportOptions import_options) {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ImportOptions`

```

QueryResult Infinity::Import(const std::string &db_name, const std::string &table_name, const std::string &path, ImportOptions import_options) {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `IndexInfo`

```
                                  const std::string &index_comment,
                                  IndexInfo *index_info_ptr,
                     ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Infinity`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InfinityContext`

```
std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityCo...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InfinityContextInited`

```
    InfinityContext &context = InfinityContext::instance();
    if (!context.InfinityContextInited()) {
        QueryResult query_result;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InfinityContextStarted`

```
    bool check_start = !is_admin_stmt || (!context.IsAdminRole() && !is_admin_show_node); // refactor by old code
    bool error = check_start && !con...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InfinityIsIniting`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InfinityIsIniting();
        return query_result;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InfinityIsStarting`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InfinityIsStarting();
        return query_result;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Init`

```
    InfinityContext &context = InfinityContext::instance();
    if (!context.InfinityContextInited()) {
        QueryResult query_result;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InitParameter`

```
    create_table_info->properties_ = std::move(create_table_options.properties_);
    for (InitParameter *parameter_ptr : create_table_info->propertie...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InitPhase1`

```
        std::shared_ptr<std::string> config_path_ptr = std::make_shared<std::string>(config_path);
        InfinityContext::instance().InitPhase1(conf...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InitPhase2`

```
    }
    InfinityContext::instance().InitPhase2();
}
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Insert`

```

QueryResult Infinity::Insert(const std::string &db_name, const std::string &table_name, std::vector<InsertRowExpr *> *&insert_rows) {
    DeferFn fre...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InsertRowExpr`

```

QueryResult Infinity::Insert(const std::string &db_name, const std::string &table_name, std::vector<InsertRowExpr *> *&insert_rows) {
    DeferFn fre...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InsertStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<InsertStatement> insert_statement = std::make_unique<InsertStatement>...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Invalid`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidQueryOption(fmt::format("Unknown flush type: '{}'", flush_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `InvalidQueryOption`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidQueryOption(fmt::format("Unknown flush type: '{}'", flush_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `IsAdminRole`

```
    }
    bool check_start = !is_admin_stmt || (!context.IsAdminRole() && !is_admin_show_node); // refactor by old code
    bool error = check_start &...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `i64`

```

QueryResult Infinity::SetVariableOrConfig(const std::string &name, i64 value, SetScope scope) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `identifier`

```

    // TODO: to lower expression identifier string
    delete_statement->where_expr_ = filter;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `import`

```

import :infinity;
import :query_result;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `import_options`

```

QueryResult Infinity::Import(const std::string &db_name, const std::string &table_name, const std::string &path, ImportOptions import_options) {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `import_statement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<CopyStatement> import_statement = std::make_unique<CopyStatement>();

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index`

```
import statement_common;
import create_index_info;
import drop_index_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index_comment`

```
                                  const std::string &index_name,
                                  const std::string &index_comment,
                 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index_info_`

```
                                  const std::string &index_comment,
                                  IndexInfo *index_info_ptr,
                     ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index_info_ptr`

```
                                  const std::string &index_comment,
                                  IndexInfo *index_info_ptr,
                     ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index_name`

```
                                  const std::string &table_name,
                                  const std::string &index_name,
                    ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index_name_`

```

    create_index_info->index_name_ = index_name;
    ToLower(create_index_info->index_name_);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index_name_internal`

```

    std::string index_name_internal = index_name;
    ToLower(index_name_internal);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `index_param_list_`

```
    ToLower(index_info_ptr->column_name_);
    for (InitParameter *init_param_ptr : *index_info_ptr->index_param_list_) {
        ToLower(init_param_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:infinity.impl;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `infinity_context`

```
import :query_result;
import :infinity_context;
import :query_context;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:infinity.impl;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `infinity_ptr`

```
std::shared_ptr<Infinity> Infinity::LocalConnect() {
    std::shared_ptr<Infinity> infinity_ptr = std::make_shared<Infinity>();

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `init_param_ptr`

```
    ToLower(index_info_ptr->column_name_);
    for (InitParameter *init_param_ptr : *index_info_ptr->index_param_list_) {
        ToLower(init_param_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `insert_row`

```
import drop_index_info;
import insert_row_expr;
import insert_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `insert_row_expr`

```
import drop_index_info;
import insert_row_expr;
import insert_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `insert_row_expr_ptr`

```
    insert_statement->insert_rows_.reserve(insert_rows->size());
    for (auto &insert_row_expr_ptr : *insert_rows) {
        for (auto &column_name :...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `insert_rows`

```

QueryResult Infinity::Insert(const std::string &db_name, const std::string &table_name, std::vector<InsertRowExpr *> *&insert_rows) {
    DeferFn fre...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `insert_rows_`

```
    ToLower(insert_statement->table_name_);
    insert_statement->insert_rows_.reserve(insert_rows->size());
    for (auto &insert_row_expr_ptr : *ins...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `insert_statement`

```
import insert_row_expr;
import insert_statement;
import copy_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `instance`

```
std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityCo...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `is_admin_show_node`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `is_admin_stmt`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `keyword`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidQueryOption("'total_hits_count' is only valid when...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `LOG_WARN`

```
    } else {
        LOG_WARN(fmt::format("Infinity::LocalInit cannot find config: {}", config_path));
        std::unique_ptr<DefaultConfig> default_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ListCaches`

```

QueryResult Infinity::ListCaches() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ListDatabases`

```

QueryResult Infinity::ListDatabases() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ListSnapshots`

```

QueryResult Infinity::ListSnapshots() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ListTableIndexes`

```

QueryResult Infinity::ListTableIndexes(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `LocalConnect`

```

std::shared_ptr<Infinity> Infinity::LocalConnect() {
    std::shared_ptr<Infinity> infinity_ptr = std::make_shared<Infinity>();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `LocalDisconnect`

```

void Infinity::LocalDisconnect() {
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `LocalInit`

```

void Infinity::LocalInit(const std::string &path, const std::string &config_path) {
    if (!config_path.empty() && VirtualStore::Exists(config_path)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `LocalUnInit`

```

void Infinity::LocalUnInit() { InfinityContext::instance().UnInit(); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `LogLevel`

```

        default_config->default_log_level_ = LogLevel::kInfo;
        default_config->default_log_to_stdout_ = false;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `leader_address`

```

QueryResult Infinity::AdminSetFollower(std::string node_name, const std::string &leader_address) {
    std::unique_ptr<QueryContext> query_context_pt...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `leader_address_`

```
    admin_statement->node_role_ = NodeRole::kFollower;
    admin_statement->leader_address_ = leader_address;
    ToLower(node_name);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `limit_`

```
    export_statement->offset_ = export_options.offset_;
    export_statement->limit_ = export_options.limit_;
    export_statement->row_limit_ = expor...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `limit_expr_`

```
    select_statement->search_expr_ = search_expr;
    select_statement->limit_expr_ = limit;
    select_statement->offset_expr_ = offset;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `log`

```
        std::unique_ptr<DefaultConfig> default_config = std::make_unique<DefaultConfig>();
        default_config->default_log_dir_ = fmt::format("{}/...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `log_file_index_`

```
    admin_statement->admin_type_ = AdminStmtType::kShowLogFile;
    admin_statement->log_file_index_ = index;
    QueryResult result = query_context_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `lower`

```

    // TODO: to lower expression identifier string
    delete_statement->where_expr_ = filter;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## M

### `ManualCompactStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    auto compact_statement = std::make_unique<ManualCompactStatement>(db_name, table_name...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `make_shared`

```
    if (!config_path.empty() && VirtualStore::Exists(config_path)) {
        std::shared_ptr<std::string> config_path_ptr = std::make_shared<std::stri...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `make_unique`

```
    }
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(InfinityContex...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `module`

```

module infinity_core:infinity.impl;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `move`

```
    }                                                                                                                                                \...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## N

### `NodeRole`

```
    admin_statement->admin_type_ = AdminStmtType::kSetRole;
    admin_statement->node_role_ = NodeRole::kAdmin;
    QueryResult result = query_context...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `name_`

```

    create_schema_info->schema_name_ = schema_name;
    ToLower(create_schema_info->schema_name_);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `new`

```

QueryResult Infinity::RenameTable(const std::string &db_name, const std::string &table_name, const std::string &new_table_name) {
    std::unique_ptr...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `new_table_name`

```

QueryResult Infinity::RenameTable(const std::string &db_name, const std::string &table_name, const std::string &new_table_name) {
    std::unique_ptr...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `new_table_name_`

```
    std::unique_ptr<RenameTableStatement> rename_statement = std::make_unique<RenameTableStatement>(db_name.c_str(), table_name.c_str());
    rename_s...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `node_name`

```

QueryResult Infinity::AdminShowNode(std::string node_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `node_name_`

```
    ToLower(node_name);
    admin_statement->node_name_ = node_name;
    QueryResult result = query_context_ptr->QueryStatement(admin_statement.get())...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `node_role_`

```
    admin_statement->admin_type_ = AdminStmtType::kSetRole;
    admin_statement->node_role_ = NodeRole::kAdmin;
    QueryResult result = query_context...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `nullptr`

```
        QueryResult query_result;
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InfinityIsIniting();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## O

### `Optimize`

```

QueryResult Infinity::Optimize(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `OptimizeStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<OptimizeStatement> optimize_statement = std::make_unique<OptimizeStat...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `OrderByExpr`

```
                              std::vector<ParsedExpr *> *highlight_columns,
                              std::vector<OrderByExpr *> *order_by_list,
 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `offset`

```
    export_statement->delimiter_ = export_options.delimiter_;
    export_statement->offset_ = export_options.offset_;
    export_statement->limit_ = e...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `offset_`

```
    export_statement->delimiter_ = export_options.delimiter_;
    export_statement->offset_ = export_options.offset_;
    export_statement->limit_ = e...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `offset_expr_`

```
    select_statement->limit_expr_ = limit;
    select_statement->offset_expr_ = offset;
    select_statement->order_by_list_ = order_by_list;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `old`

```
    }
    bool check_start = !is_admin_stmt || (!context.IsAdminRole() && !is_admin_show_node); // refactor by old code
    bool error = check_start &...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `only`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidQueryOption("'total_hits_count' is only valid when...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `opt_params_`

```

    for (auto *param_ptr : alter_index_option.opt_params_) {
        auto param = std::make_unique<InitParameter>(std::move(param_ptr->param_name_), ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `optimize_statement`

```
import table_reference;
import optimize_statement;
import alter_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `options`

```

QueryResult Infinity::CreateDatabase(const std::string &schema_name, const CreateDatabaseOptions &create_db_options, const std::string &comment) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `order_by`

```
                              std::vector<ParsedExpr *> *highlight_columns,
                              std::vector<OrderByExpr *> *order_by_list,
 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `order_by_list`

```
                              std::vector<ParsedExpr *> *highlight_columns,
                              std::vector<OrderByExpr *> *order_by_list,
 ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `order_by_list_`

```
    select_statement->offset_expr_ = offset;
    select_statement->order_by_list_ = order_by_list;
    select_statement->group_by_list_ = group_by_lis...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `output_column`

```
                              ParsedExpr *offset,
                              std::vector<ParsedExpr *> *output_columns,
                           ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `output_columns`

```
                              ParsedExpr *offset,
                              std::vector<ParsedExpr *> *output_columns,
                           ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
                             const std::string &table_name,
                             std::vector<ParsedExpr *> *columns,
                         ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `param`

```
    create_table_info->properties_ = std::move(create_table_options.properties_);
    for (InitParameter *parameter_ptr : create_table_info->propertie...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `param_name_`

```
    for (InitParameter *parameter_ptr : create_table_info->properties_) {
        ToLower(parameter_ptr->param_name_);
        ToLower(parameter_ptr->...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `param_ptr`

```
    ToLower(index_info_ptr->column_name_);
    for (InitParameter *init_param_ptr : *index_info_ptr->index_param_list_) {
        ToLower(init_param_p...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `param_value_`

```
        ToLower(parameter_ptr->param_name_);
        ToLower(parameter_ptr->param_value_);
    }
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `parameter_ptr`

```
    create_table_info->properties_ = std::move(create_table_options.properties_);
    for (InitParameter *parameter_ptr : create_table_info->propertie...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `parsed_expr`

```
import copy_statement;
import parsed_expr;
import delete_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `path`

```

void Infinity::LocalInit(const std::string &path, const std::string &config_path) {
    if (!config_path.empty() && VirtualStore::Exists(config_path)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `persistence`

```
                            InfinityContext::instance().session_manager(),
                            InfinityContext::instance().persistence_manager...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `persistence_manager`

```
                            InfinityContext::instance().session_manager(),
                            InfinityContext::instance().persistence_manager...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `print`

```

void Infinity::Hello() { fmt::print("hello infinity\n"); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `properties_`

```
    create_table_info->conflict_type_ = create_table_options.conflict_type_;
    create_table_info->properties_ = std::move(create_table_options.prope...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `push_back`

```
        auto param = std::make_unique<InitParameter>(std::move(param_ptr->param_name_), std::move(param_ptr->param_value_));
        alter_index_state...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## Q

### `Query`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `QueryContext`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `QueryResult`

```

std::variant<std::unique_ptr<QueryContext>, QueryResult> Infinity::GetQueryContext(bool is_admin_stmt, bool is_admin_show_node) const {
    InfinityC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `QueryStatement`

```
    create_statement->create_info_->comment_ = comment;
    QueryResult query_result = query_context_ptr->QueryStatement(create_statement.get());
    ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `query_context`

```
import :infinity_context;
import :query_context;
import :session_manager;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `query_context_ptr`

```
    }
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->Init(InfinityContex...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `query_index`

```

QueryResult Infinity::ShowQuery(u64 query_index) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `query_result`

```
import :infinity;
import :query_result;
import :infinity_context;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `query_text`

```

QueryResult Infinity::Query(const std::string &query_text) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `query_text_internal`

```

    std::string query_text_internal = query_text;
    ToLower(query_text_internal);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## R

### `RemoteConnect`

```

std::shared_ptr<Infinity> Infinity::RemoteConnect() {
    std::shared_ptr<Infinity> infinity_ptr = std::make_shared<Infinity>();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RemoteDisconnect`

```

void Infinity::RemoteDisconnect() {
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RemoteSession`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    std::shared_ptr<RemoteSession> remote_session = session_mgr->Crea...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RemoveSessionByID`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    session_mgr->RemoveSessionByID(session_->session_id());
    sessi...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RenameTable`

```

QueryResult Infinity::RenameTable(const std::string &db_name, const std::string &table_name, const std::string &new_table_name) {
    std::unique_ptr...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RenameTableStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<RenameTableStatement> rename_statement = std::make_unique<RenameTable...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RestoreDatabaseSnapshot`

```

QueryResult Infinity::RestoreDatabaseSnapshot(const std::string &snapshot_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RestoreSystemSnapshot`

```

QueryResult Infinity::RestoreSystemSnapshot(const std::string &snapshot_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `RestoreTableSnapshot`

```

QueryResult Infinity::RestoreTableSnapshot(const std::string &snapshot_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `refactor`

```
    }
    bool check_start = !is_admin_stmt || (!context.IsAdminRole() && !is_admin_show_node); // refactor by old code
    bool error = check_start &...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `remote_session`

```
    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    std::shared_ptr<RemoteSession> remote_session = session_mgr->Crea...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `rename_statement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<RenameTableStatement> rename_statement = std::make_unique<RenameTable...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `reset`

```
    session_mgr->RemoveSessionByID(session_->session_id());
    session_.reset();
}
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `resource`

```
                            InfinityContext::instance().storage(),
                            InfinityContext::instance().resource_manager(),
       ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `resource_manager`

```
                            InfinityContext::instance().storage(),
                            InfinityContext::instance().resource_manager(),
       ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `result`

```
import :infinity;
import :query_result;
import :infinity_context;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `result_table_`

```
        QueryResult query_result;
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InfinityIsIniting();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `return`

```
        query_result.status_ = Status::InfinityIsIniting();
        return query_result;
    }
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `row_limit_`

```
    export_statement->limit_ = export_options.limit_;
    export_statement->row_limit_ = export_options.row_limit_;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## S

### `Search`

```
                              ExplainType explain_type,
                              SearchExpr *&search_expr,
                              ParsedEx...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SearchExpr`

```
                              ExplainType explain_type,
                              SearchExpr *&search_expr,
                              ParsedEx...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SegmentID`

```
QueryResult
Infinity::ShowIndexSegment(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SelectStatement`

```

    SelectStatement *select_statement = new SelectStatement();

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SessionManager`

```

    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    infinity_ptr->session_ = session_mgr->CreateLocalSession();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SetCmd`

```
    std::unique_ptr<CommandStatement> command_statement = std::make_unique<CommandStatement>();
    command_statement->command_info_ = std::make_uniqu...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SetScope`

```

QueryResult Infinity::SetVariableOrConfig(const std::string &name, bool value, SetScope scope) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SetVarType`

```
    std::unique_ptr<CommandStatement> command_statement = std::make_unique<CommandStatement>();
    command_statement->command_info_ = std::make_uniqu...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SetVariableOrConfig`

```

QueryResult Infinity::SetVariableOrConfig(const std::string &name, bool value, SetScope scope) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowBlock`

```

QueryResult Infinity::ShowBlock(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id, const BlockID &block_id) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowBlockColumn`

```

QueryResult Infinity::ShowBlockColumn(const std::string &db_name,
                                      const std::string &table_name,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowBlocks`

```

QueryResult Infinity::ShowBlocks(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id) {
    std::unique_ptr<QueryC...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowBuffer`

```

QueryResult Infinity::ShowBuffer() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowCache`

```

QueryResult Infinity::ShowCache() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowColumns`

```

QueryResult Infinity::ShowColumns(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowConfig`

```

QueryResult Infinity::ShowConfig(const std::string &config_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowConfigs`

```

QueryResult Infinity::ShowConfigs() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowDatabase`

```

QueryResult Infinity::ShowDatabase(const std::string &schema_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowFilesInObject`

```

QueryResult Infinity::ShowFilesInObject() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowFunction`

```

QueryResult Infinity::ShowFunction(const std::string &function_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowIndex`

```

QueryResult Infinity::ShowIndex(const std::string &db_name, const std::string &table_name, const std::string &index_name) {
    std::unique_ptr<Query...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowIndexChunk`

```
QueryResult
Infinity::ShowIndexChunks(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id) ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowIndexChunks`

```
QueryResult
Infinity::ShowIndexChunks(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id) ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowIndexSegment`

```
QueryResult
Infinity::ShowIndexSegment(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowLogs`

```

QueryResult Infinity::ShowLogs() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowMemindex`

```

QueryResult Infinity::ShowMemindex() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowMemory`

```

QueryResult Infinity::ShowMemory() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowMemoryAllocations`

```

QueryResult Infinity::ShowMemoryAllocations() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowMemoryObjects`

```

QueryResult Infinity::ShowMemoryObjects() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowObject`

```

QueryResult Infinity::ShowObjects() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowObjects`

```

QueryResult Infinity::ShowObjects() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowProfiles`

```

QueryResult Infinity::ShowProfiles() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowQueries`

```

QueryResult Infinity::ShowQueries() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowQuery`

```

QueryResult Infinity::ShowQuery(u64 query_index) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowSegment`

```

QueryResult Infinity::ShowSegment(const std::string &db_name, const std::string &table_name, const SegmentID &segment_id) {
    std::unique_ptr<Query...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowSegments`

```

QueryResult Infinity::ShowSegments(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowSnapshot`

```

QueryResult Infinity::ShowSnapshot(const std::string &snapshot_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<ShowStatement> show_statement = std::make_unique<ShowStatement>();
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowStmtType`

```
    std::unique_ptr<ShowStatement> show_statement = std::make_unique<ShowStatement>();
    show_statement->show_type_ = ShowStmtType::kDatabases;
    ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowTable`

```

QueryResult Infinity::ShowTable(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowTables`

```

QueryResult Infinity::ShowTables(const std::string &db_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowTransactions`

```

QueryResult Infinity::ShowTransactions() {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowVariable`

```

QueryResult Infinity::ShowVariable(const std::string &variable_name, SetScope scope) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ShowVariables`

```

QueryResult Infinity::ShowVariables(SetScope scope) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SnapshotCmd`

```
    auto command_statement = std::make_unique<CommandStatement>();
    command_statement->command_info_ = std::make_unique<SnapshotCmd>(snapshot_name,...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SnapshotOp`

```
    auto command_statement = std::make_unique<CommandStatement>();
    command_statement->command_info_ = std::make_unique<SnapshotCmd>(snapshot_name,...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `SnapshotScope`

```
    auto command_statement = std::make_unique<CommandStatement>();
    command_statement->command_info_ = std::make_unique<SnapshotCmd>(snapshot_name,...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Status`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InfinityIsIniting();
        return query_result;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `schema_name`

```

QueryResult Infinity::CreateDatabase(const std::string &schema_name, const CreateDatabaseOptions &create_db_options, const std::string &comment) {
  ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `schema_name_`

```

    create_schema_info->schema_name_ = schema_name;
    ToLower(create_schema_info->schema_name_);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `scope`

```

QueryResult Infinity::SetVariableOrConfig(const std::string &name, bool value, SetScope scope) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `search_expr`

```
import explain_statement;
import search_expr;
import select_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `search_expr_`

```
    select_statement->where_expr_ = filter;
    select_statement->search_expr_ = search_expr;
    select_statement->limit_expr_ = limit;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `segment_id`

```
QueryResult
Infinity::ShowIndexSegment(const std::string &db_name, const std::string &table_name, const std::string &index_name, SegmentID segment_id)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `segment_id_`

```

    show_statement->segment_id_ = segment_id;
    show_statement->show_type_ = ShowStmtType::kIndexSegment;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `select_list_`

```
    // TODO: to lower expression identifier string
    select_statement->select_list_ = output_columns;
    select_statement->highlight_list_ = highli...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `select_statement`

```
import search_expr;
import select_statement;
import table_reference;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `session_`

```
import :query_context;
import :session_manager;
import :utility;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `session_id`

```

u64 Infinity::GetSessionId() { return session_->session_id(); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `session_id_`

```
    show_statement->show_type_ = ShowStmtType::kQueries;
    show_statement->session_id_ = query_index;
    QueryResult result = query_context_ptr->Qu...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `session_manager`

```
import :query_context;
import :session_manager;
import :utility;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `session_mgr`

```

    SessionManager *session_mgr = InfinityContext::instance().session_manager();
    infinity_ptr->session_ = session_mgr->CreateLocalSession();
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `set`

```
    session_mgr->RemoveSessionByID(session_->session_id());
    session_.reset();
}
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `set_current_schema`

```
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
    query_context_ptr->set_current_schema(db_nam...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `shared_ptr`

```
    if (!config_path.empty() && VirtualStore::Exists(config_path)) {
        std::shared_ptr<std::string> config_path_ptr = std::make_shared<std::stri...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `show_statement`

```
import drop_table_info;
import show_statement;
import command_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `show_type_`

```
    std::unique_ptr<ShowStatement> show_statement = std::make_unique<ShowStatement>();
    show_statement->show_type_ = ShowStmtType::kDatabases;
    ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `size`

```
                                      const BlockID &block_id,
                                      const size_t &column_id) {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `size_t`

```
                                      const BlockID &block_id,
                                      const size_t &column_id) {

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `snapshot_name`

```

QueryResult Infinity::CreateTableSnapshot(const std::string &db_name, const std::string &table_name, const std::string &snapshot_name) {
    std::uni...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `snapshot_name_`

```
    show_statement->show_type_ = ShowStmtType::kShowSnapshot;
    show_statement->snapshot_name_ = snapshot_name;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `statement_`

```
import column_def;
import statement_common;
import create_index_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
import create_index_info;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `status_`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InfinityIsIniting();
        return query_result;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `storage`

```
                            InfinityContext::instance().task_scheduler(),
                            InfinityContext::instance().storage(),
         ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `string`

```

void Infinity::LocalInit(const std::string &path, const std::string &config_path) {
    if (!config_path.empty() && VirtualStore::Exists(config_path)...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `switch`

```
    ToLower(*show_statement->var_name_);
    switch (scope) {
        case SetScope::kGlobal: {
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## T

### `TODO`

```

    // TODO: to lower expression identifier string
    delete_statement->where_expr_ = filter;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `TableConstraint`

```
                                  std::vector<ColumnDef *> column_defs,
                                  std::vector<TableConstraint *> constraints,
...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `TableReference`

```

    auto *table_ref = new TableReference();

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `TestCmd`

```
    auto command_statement = std::make_unique<CommandStatement>();
    command_statement->command_info_ = std::make_unique<TestCmd>(command_content);

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `TestCommand`

```

QueryResult Infinity::TestCommand(const std::string &command_content) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `ToLower`

```
    create_schema_info->schema_name_ = schema_name;
    ToLower(create_schema_info->schema_name_);
    create_statement->create_info_ = create_schema_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `table_name`

```

QueryResult Infinity::Compact(const std::string &db_name, const std::string &table_name) {
    std::unique_ptr<QueryContext> query_context_ptr;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `table_name_`

```
    ToLower(compact_statement->db_name_);
    ToLower(compact_statement->table_name_);

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `table_name_internal`

```

    std::string table_name_internal = table_name;
    ToLower(table_name_internal);
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `table_ref`

```
import select_statement;
import table_reference;
import optimize_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `table_ref_`

```

    select_statement->table_ref_ = table_ref;

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `table_reference`

```
import select_statement;
import table_reference;
import optimize_statement;
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `task_scheduler`

```
    query_context_ptr->Init(InfinityContext::instance().config(),
                            InfinityContext::instance().task_scheduler(),
          ...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## U

### `UnInit`

```

void Infinity::LocalUnInit() { InfinityContext::instance().UnInit(); }

```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Unknown`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidQueryOption(fmt::format("Unknown flush type: '{}'", flush_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Invalid set scope.");
        }
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `Update`

```

QueryResult Infinity::Update(const std::string &db_name, const std::string &table_name, ParsedExpr *filter, std::vector<UpdateExpr *> *update_list) {...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `UpdateExpr`

```

QueryResult Infinity::Update(const std::string &db_name, const std::string &table_name, ParsedExpr *filter, std::vector<UpdateExpr *> *update_list) {...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `UpdateStatement`

```
    GET_QUERY_CONTEXT(GetQueryContext(), query_context_ptr);
    std::unique_ptr<UpdateStatement> update_statement = std::make_unique<UpdateStatement>...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `UseCmd`

```

    command_statement->command_info_ = std::make_unique<UseCmd>(db_name.c_str());
    QueryResult result = query_context_ptr->QueryStatement(command_...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `VirtualStore`

```
void Infinity::LocalInit(const std::string &path, const std::string &config_path) {
    if (!config_path.empty() && VirtualStore::Exists(config_path))...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
