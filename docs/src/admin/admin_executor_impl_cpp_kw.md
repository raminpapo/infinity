# Keywords Index: admin_executor_impl.cpp

**Source:** `src/admin/admin_executor_impl.cpp`
**Total Keywords:** 500

---


## A

### `ADMIN`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::NotSupport("'ADMIN SHOW NODES' only works in cluster ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `AdminExecutor`

```

QueryResult AdminExecutor::Execute(QueryContext *query_context, const AdminStatement *admin_statement) {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `AdminStatement`

```

QueryResult AdminExecutor::Execute(QueryContext *query_context, const AdminStatement *admin_statement) {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `AdminStmtType`

```

        case AdminStmtType::kListLogFiles: {
            return ListLogFiles(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Append`

```
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_block_ptr->column_vectors[0]);
    }
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `AppendToChunk`

```
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_block_ptr->column_vectors[0]);
    }
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `actual_row_count`

```
    //        std::make_shared<ColumnDef>(9, bigint_type, "column_count", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(10, b...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `address`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Infinity server listen ip address");
    //            Value...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `admin`

```

module infinity_core:admin_executor.impl;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `admin_executor`

```

module infinity_core:admin_executor.impl;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `admin_statement`

```
import column_def;
import admin_statement;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `admin_type_`

```

    switch (admin_statement->admin_type_) {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ahead`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Write ahead log data directory");
    //            ValueExp...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `already`

```
    //    if (current_node_role == target_node_role) {
    //        LOG_INFO(fmt::format("Infinity is already the role of {}", ToString(current_node_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `also`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("If log is also output to standard output");
    //          ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `auto`

```

    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `BUFFER_MANAGER_SIZE_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(BUFFER_MANAGER_SIZE_OPTION_NAME);
    //            ValueExpressio...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `BlockEntry`

```
    //    SegmentEntry *segment_entry = segment_it->second.get();
    //    std::vector<std::shared_ptr<BlockEntry>> &block_entries = segment_entry->b...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `BlockID`

```
    //
    //    BlockID block_id = admin_statement->block_index_.value();
    //    row_count = 0;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Buffer`

```
    //            // outline buffer count
    //            Value value = Value::MakeBigInt(block_column_entry->OutlineBufferCount());
    //         ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `BufferManagerSize`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->BufferManagerSize()));
    //  ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `bad`

```
        {
            Value value = Value::MakeVarchar(is_wal_good ? "good" : "bad");
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `begin_ts`

```
    //        std::make_shared<ColumnDef>(3, bigint_type, "transaction", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(4, big...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `begin_ts_`

```
    //            // begin_ts
    //            Value value = Value::MakeBigInt(db_entry->begin_ts_);
    //            ValueExpression value_expr(val...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `bigint_type`

```
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block`

```
import :data_table;
import :data_block;
import :value;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block_column_entry`

```
    //    row_count = 0;
    //    for (const auto &block_column_entry : current_block_entry->columns()) {
    //        if (output_block_ptr.get() ==...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block_count`

```
    //        std::make_shared<ColumnDef>(15, bigint_type, "deprecate_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(16, ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block_dir`

```
    //            // block dir
    //            std::string dir_str = block_entry->block_dir() == nullptr ? "" : *block_entry->block_dir();
    //   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block_entries`

```
    //            // block_count
    //            Value value = Value::MakeBigInt(segment_entry->block_entries().size());
    //            ValueExpr...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block_entry`

```
    //    row_count = 0;
    //    for (const auto &block_entry : block_entries) {
    //        if (output_block_ptr.get() == nullptr) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block_id`

```
    //    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
    //        std::make_shared<ColumnDef>(0, bigint_type, "block_id", std::set<Const...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `block_index_`

```
    //
    //    BlockID block_id = admin_statement->block_index_.value();
    //    row_count = 0;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `bool`

```
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_iterator->GetAllEntries();
    bool is_wal_good = wal_iterator->IsGood();
    {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `bool_type`

```
    //
    //    auto bool_type = std::make_shared<DataType>(LogicalType::kBoolean);
    //    auto varchar_type = std::make_shared<DataType>(LogicalT...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `break`

```
    //            LOG_INFO("Start in ADMIN mode");
    //            break;
    //        }
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `buffer`

```
import :wal_entry;
import :buffer_manager;
import :new_catalog;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `buffer_manager`

```
import :wal_entry;
import :buffer_manager;
import :new_catalog;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `building`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Real-time index building row capacity");
    //            V...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## C

### `CATALOG_DIR_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(CATALOG_DIR_OPTION_NAME);
    //            ValueExpression value_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CHECKPOINT_INTERVAL_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(CHECKPOINT_INTERVAL_OPTION_NAME);
    //            ValueExpressio...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CLEANUP_INTERVAL_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(CLEANUP_INTERVAL_OPTION_NAME);
    //            ValueExpression v...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CLIENT_PORT_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(CLIENT_PORT_OPTION_NAME);
    //            ValueExpression value_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `COMPACT_INTERVAL_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(COMPACT_INTERVAL_OPTION_NAME);
    //            ValueExpression v...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CONNECTION_POOL_SIZE_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(CONNECTION_POOL_SIZE_OPTION_NAME);
    //            ValueExpressi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CPU`

```
    //            // option name
    //            Value value = Value::MakeVarchar(CPU_LIMIT_OPTION_NAME);
    //            ValueExpression value_ex...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CPULimit`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->CPULimit()));
    //           ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CPU_LIMIT_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(CPU_LIMIT_OPTION_NAME);
    //            ValueExpression value_ex...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Catalog`

```
    //
    //    auto [catalog, status] = LoadCatalogFiles(query_context, admin_statement, checkpoint_entries);
    //    if (!status.ok()) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CatalogDir`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->CatalogDir());
    //            ValueExpressi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ChangeServerRole`

```
    //        case NodeRole::kAdmin: {
    //            status = InfinityContext::instance().ChangeServerRole(NodeRole::kAdmin);
    //            LO...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Checkpoint`

```
    //
    //    std::vector<std::shared_ptr<WalEntry>> checkpoint_entries = GetAllCheckpointEntries(query_context, admin_statement);
    //    if (ch...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CheckpointInterval`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->CheckpointInterval()));
    // ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ChunkIndexEntry`

```
    //            // chunk index count
    //            std::vector<std::shared_ptr<ChunkIndexEntry>> chunk_index_entries;
    //            std::sha...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Cleanup`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->CleanupInterval()));
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CleanupInterval`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->CleanupInterval()));
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ClientPort`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->ClientPort()));
    //         ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ColumnCount`

```
    //            // column count
    //            Value value = Value::MakeBigInt(table_entry->ColumnCount());
    //            ValueExpression val...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ColumnDef`

```

    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, bigint_type, "index", std::set<ConstraintType>()),
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Commands`

```
        {
            // Commands
            Value value = Value::MakeVarchar(wal_entry->CompactInfo());
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Compact`

```
            // Commands
            Value value = Value::MakeVarchar(wal_entry->CompactInfo());
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CompactInfo`

```
            // Commands
            Value value = Value::MakeVarchar(wal_entry->CompactInfo());
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CompactInterval`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->CompactInterval()));
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Config`

```
        }
        case AdminStmtType::kListConfigs: {
            return ListConfigs(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Connection`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->ConnectionPoolSize()));
    // ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ConnectionPoolSize`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->ConnectionPoolSize()));
    // ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ConstrainTypeToString`

```
    //            for (auto &constraint : column_def->constraints_) {
    //                ss << " " << ConstrainTypeToString(constraint);
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ConstraintType`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, bigint_type, "index", std::set<ConstraintType>()),
...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `CreateSnapshot`

```
        }
        case AdminStmtType::kCreateSnapshot: {
            return CreateSnapshot(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Current`

```
        }
        case AdminStmtType::kShowCurrentNode: {
            return ShowCurrentNode(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `capacity`

```
        ++row_count;
        if (row_count % output_block_ptr->capacity() == 0) {
            output_block_ptr->Finalize();
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `case`

```

        case AdminStmtType::kListLogFiles: {
            return ListLogFiles(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `catalog`

```
import :buffer_manager;
import :new_catalog;
import :memory_indexer;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `change`

```
    //            if (!status.ok()) {
    //                LOG_INFO("Fail to change to LEADER role");
    //                if (status.code() == Erro...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `check`

```
    //
    //    std::vector<std::shared_ptr<WalEntry>> checkpoint_entries = GetAllCheckpointEntries(query_context, admin_statement);
    //    if (ch...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `checkpoint_entries`

```
    //
    //    std::vector<std::shared_ptr<WalEntry>> checkpoint_entries = GetAllCheckpointEntries(query_context, admin_statement);
    //    if (ch...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `checkpoint_row_count`

```
    //        std::make_shared<ColumnDef>(10, bigint_type, "actual_row_count", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `checkpoint_ts`

```
    //        std::make_shared<ColumnDef>(11, bigint_type, "max_row_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(12, bi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `chrono`

```
    //            // last_update
    //            std::chrono::system_clock::duration time_duration = std::chrono::seconds(server_node->update_ts());...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `chunk`

```
    //        std::make_shared<ColumnDef>(5, varchar_type, "encode", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(6, bigint_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `chunk_count`

```
    //        std::make_shared<ColumnDef>(6, bigint_type, "next_chunk_id", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(7, b...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `chunk_index_entries`

```
    //            // chunk index count
    //            std::vector<std::shared_ptr<ChunkIndexEntry>> chunk_index_entries;
    //            std::sha...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `cluster`

```
import :options;
import :cluster_manager;
import :utility;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `cluster_manager`

```
import :options;
import :cluster_manager;
import :utility;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `cmds_`

```
            // commit_ts
            Value value = Value::MakeBigInt(wal_entry->cmds_.size());
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `code`

```
    //        std::make_shared<ColumnDef>(6, bool_type, "deleted", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(7, varchar_t...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column`

```
import logical_type;
import column_def;
import admin_statement;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column_count`

```
    //        std::make_shared<ColumnDef>(7, varchar_type, "encode", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(8, bigint_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import admin_statement;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column_defs`

```

    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, bigint_type, "index", std::set<ConstraintType>()),
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column_id`

```
    {
        size_t column_id = 0;
        {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column_type_`

```
    //            // type
    //            Value value = Value::MakeVarchar(column_def->column_type_->ToString());
    //            ValueExpression ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column_types`

```

    std::vector<std::shared_ptr<DataType>> column_types{
        bigint_type,
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `column_vectors`

```
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_block_ptr->column_vectors[0]);
    }
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `columns`

```
    //    row_count = 0;
    //    for (const auto &block_column_entry : current_block_entry->columns()) {
    //        if (output_block_ptr.get() ==...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `command`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidCommand(fmt::format("Invalid admin command"));
   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `command_count`

```
        std::make_shared<ColumnDef>(3, bigint_type, "commit_ts", std::set<ConstraintType>()),
        std::make_shared<ColumnDef>(4, bigint_type, "com...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `commands`

```
        std::make_shared<ColumnDef>(4, bigint_type, "command_count", std::set<ConstraintType>()),
        std::make_shared<ColumnDef>(5, varchar_type,...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `commit_ts`

```
        std::make_shared<ColumnDef>(2, bigint_type, "txn_id", std::set<ConstraintType>()),
        std::make_shared<ColumnDef>(3, bigint_type, "commit...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `commit_ts_`

```
            // commit_ts
            Value value = Value::MakeBigInt(wal_entry->commit_ts_);
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `compact`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Write ahead log compact triggering threshold");
    //      ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `config`

```
import :memory_indexer;
import :config;
import :default_values;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `config_name`

```
    //    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
    //        std::make_shared<ColumnDef>(0, varchar_type, "config_name", std::set<C...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `connection`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Peer server connection pool capacity.");
    //            V...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `const`

```

QueryResult AdminExecutor::Execute(QueryContext *query_context, const AdminStatement *admin_statement) {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `constraint`

```
    //        std::make_shared<ColumnDef>(2, varchar_type, "type", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(3, varchar_t...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `constraints`

```
    //        std::make_shared<ColumnDef>(2, varchar_type, "type", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(3, varchar_t...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `constraints_`

```
    //            std::stringstream ss;
    //            for (auto &constraint : column_def->constraints_) {
    //                ss << " " << Const...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `content`

```
        {
            // content
            Value value = Value::MakeVarchar(wal_cmd->CompactInfo());
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `count`

```
    output_block_ptr->Init(column_types);
    size_t row_count = 0;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `create`

```
    //
    //    // create data block for output state
    //    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ctime`

```
    //            //            ss << std::put_time(std::localtime(&t_c), "%F %T"));
    //            Value value = Value::MakeVarchar(std::ctime(&t_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `current`

```
    //    size_t row_count = 0;
    //    DBEntry *current_db_entry = nullptr;
    //    for (const std::shared_ptr<DBEntry> &db_entry : entry_list) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `current_block_entry`

```
    //    row_count = 0;
    //    BlockEntry *current_block_entry = nullptr;
    //    for (const auto &block_entry : block_entries) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `current_db_entry`

```
    //    size_t row_count = 0;
    //    DBEntry *current_db_entry = nullptr;
    //    for (const std::shared_ptr<DBEntry> &db_entry : entry_list) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `current_node_role`

```
    //    QueryResult query_result;
    //    NodeRole current_node_role = InfinityContext::instance().GetServerRole();
    //    if (current_node_rol...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `current_table_entry`

```
    //    row_count = 0;
    //    TableEntry *current_table_entry = nullptr;
    //    for (const std::shared_ptr<TableEntry> &table_entry : table_en...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## D

### `DATA_DIR_OPTION_NAME`

```
    //                // option name
    //                Value value = Value::MakeVarchar(DATA_DIR_OPTION_NAME);
    //                ValueExpressi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `DBEntry`

```
    //    DBMeta *db_meta = meta_ptrs[database_meta_index];
    //    List<std::shared_ptr<DBEntry>> entry_list = db_meta->GetAllEntries();
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `DBMeta`

```
    //    for (auto &meta_ptr : meta_ptrs) {
    //        DBMeta *db_meta = static_cast<DBMeta *>(meta_ptr);
    //        if (output_block_ptr.get()...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Data`

```
        }
        case AdminStmtType::kListDatabases: {
            return ListDatabases(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `DataBlock`

```

    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    output_block_ptr->Init(column_types);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `DataDir`

```
    //                // option name type
    //                Value value = Value::MakeVarchar(global_config->DataDir());
    //                Valu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `DataTable`

```
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("show_logs"), nullptr, column_defs);
    query_resul...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `DataType`

```

    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `DeleteSnapshot`

```
        }
        case AdminStmtType::kDeleteSnapshot: {
            return DeleteSnapshot(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `data`

```
import :table_def;
import :data_table;
import :data_block;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `data_block`

```
import :data_table;
import :data_block;
import :value;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :data_block;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `database`

```
    //        {
    //            // database name
    //            Value value = Value::MakeVarchar(*db_meta->db_name());
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `database_entry_index`

```
    //
    //    u64 database_entry_index = admin_statement->database_entry_index_.value();
    //    if (database_entry_index >= entry_list.size()) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `database_entry_index_`

```
    //
    //    u64 database_entry_index = admin_statement->database_entry_index_.value();
    //    if (database_entry_index >= entry_list.size()) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `database_meta_index`

```
    //
    //    u64 database_meta_index = admin_statement->database_meta_index_.value();
    //    if (database_meta_index >= meta_ptrs.size()) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `database_meta_index_`

```
    //
    //    u64 database_meta_index = admin_statement->database_meta_index_.value();
    //    if (database_meta_index >= meta_ptrs.size()) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_entry`

```
    //    List<std::shared_ptr<DBEntry>> entry_list = db_meta->GetAllEntries();
    //    for (const std::shared_ptr<DBEntry> &db_entry : entry_list) ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_entry_dir`

```
    //            // dir
    //            std::string dir_str = db_entry->db_entry_dir() == nullptr ? "" : *db_entry->db_entry_dir();
    //         ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_meta`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_meta_lock`

```
    //
    //    auto [_, db_meta_ptrs, db_meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_meta_map_`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_meta_ptrs`

```
    //
    //    auto [_, db_meta_ptrs, db_meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_name`

```
    //            // database name
    //            Value value = Value::MakeVarchar(*db_meta->db_name());
    //            ValueExpression value_ex...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `db_name_ptr`

```
    //            // database name
    //            Value value = Value::MakeVarchar(*db_entry->db_name_ptr());
    //            ValueExpression val...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `default`

```
import :config;
import :default_values;
import :infinity_context;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `default_db`

```
    std::shared_ptr<TableDef> table_def =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("show_logs...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `default_values`

```
import :config;
import :default_values;
import :infinity_context;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `delete`

```
    //        std::make_shared<ColumnDef>(5, bigint_type, "commit_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(6, bool_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `deleted`

```
    //        std::make_shared<ColumnDef>(5, bigint_type, "commit_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(6, bool_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `deleted_`

```
    //            // delete
    //            Value value = Value::MakeBool(db_entry->deleted_);
    //            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `deprecate_ts`

```
    //        std::make_shared<ColumnDef>(14, bigint_type, "first_delete_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(1...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `description`

```
    //        std::make_shared<ColumnDef>(1, varchar_type, "value", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(2, varchar_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `dir`

```

    std::string wal_dir = query_context->storage()->wal_manager()->wal_dir();
    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_di...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `dir_str`

```
    //            // dir
    //            std::string dir_str = db_entry->db_entry_dir() == nullptr ? "" : *db_entry->db_entry_dir();
    //         ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `directory`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Log directory");
    //            ValueExpression value_exp...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `don`

```
    //                if (status.code() == ErrorCode::kCantSwitchRole) {
    //                    // Just don't change the role
    //               ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `double_type`

```
    //    //    std::shared_ptr<DataType> integer_type = std::make_shared<DataType>(LogicalType::kBigInt);
    //    //    std::shared_ptr<DataType> d...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `duration`

```
    //            // last_update
    //            std::chrono::system_clock::duration time_duration = std::chrono::seconds(server_node->update_ts());...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## E

### `EmptyColumnName`

```
    //                case IdentifierValidationStatus::kEmpty: {
    //                    status = Status::EmptyColumnName();
    //                 ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `EntryCount`

```
    //            // index entry count
    //            Value value = Value::MakeBigInt(table_index_meta->EntryCount());
    //            ValueExpre...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ErrorCode`

```
    //                LOG_INFO("Fail to change to LEADER role");
    //                if (status.code() == ErrorCode::kCantSwitchRole) {
    //      ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ExceedColumnNameLength`

```
    //                case IdentifierValidationStatus::kExceedLimit: {
    //                    status = Status::ExceedColumnNameLength(node_name.len...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Execute`

```

QueryResult AdminExecutor::Execute(QueryContext *query_context, const AdminStatement *admin_statement) {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ExportSnapshot`

```
        }
        case AdminStmtType::kExportSnapshot: {
            return ExportSnapshot(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `else`

```
        file_path = temp_wal_info->path_;
    } else {
        file_path = wal_infos[file_index - 1].path_;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `empty`

```
    //    std::vector<std::shared_ptr<WalEntry>> checkpoint_entries = GetAllCheckpointEntries(query_context, admin_statement);
    //    if (checkpoin...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `encode`

```
    //        std::make_shared<ColumnDef>(6, bool_type, "deleted", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(7, varchar_t...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `end`

```
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_block_ptr->column_vectors[0]);
    }
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `entry`

```
import :virtual_store;
import :wal_entry;
import :buffer_manager;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `entry_count`

```
        {
            Value value = Value::MakeVarchar("entry_count");
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `entry_list`

```
    //    DBMeta *db_meta = meta_ptrs[database_meta_index];
    //    List<std::shared_ptr<DBEntry>> entry_list = db_meta->GetAllEntries();
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `executor`

```

module infinity_core:admin_executor.impl;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `export`

```
    query_result.result_table_ = nullptr;
    query_result.status_ = Status::NotSupport(fmt::format("Not support: export snapshot"));
    return query...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## F

### `FOLLOWER`

```
    //                if (status.code() != ErrorCode::kCantSwitchRole) {
    //                    LOG_INFO("Fail to change to FOLLOWER role");
    //...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Fail`

```
    //            if (!status.ok()) {
    //                LOG_INFO("Fail to change to LEADER role");
    //                if (status.code() == Erro...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Finalize`

```
        if (row_count % output_block_ptr->capacity() == 0) {
            output_block_ptr->Finalize();
            query_result.result_table_->Append(...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `FlushMethodAtCommit`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(FlushOptionTypeToString(global_config->FlushMethodAtCommit())...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `FlushOptionTypeToString`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(FlushOptionTypeToString(global_config->FlushMethodAtCommit())...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `fail`

```
    //                if (!restore_status.ok()) {
    //                    UnrecoverableError(fmt::format("Fail to change node role to LEADER, then f...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `false`

```
    size_t file_size = VirtualStore::GetFileSize(file_path);
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, fa...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `file_index`

```

    i64 file_index = admin_statement->log_file_index_.value();
    std::string file_path;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `file_name`

```
        std::make_shared<ColumnDef>(0, bigint_type, "index", std::set<ConstraintType>()),
        std::make_shared<ColumnDef>(1, varchar_type, "file_n...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `file_path`

```
    i64 file_index = admin_statement->log_file_index_.value();
    std::string file_path;
    if (file_index == 0) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `file_size`

```

    size_t file_size = VirtualStore::GetFileSize(file_path);
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, f...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `filename`

```
    //        {
    //            // filename
    //            Value value = Value::MakeVarchar(*block_column_entry->filename());
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `files`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Log files rotation limitation");
    //            ValueExpr...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `filesystem`

```
    //                // option name type
    //                Value value = Value::MakeVarchar("Virtual filesystem directory");
    //              ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `find`

```
    //    SegmentID segment_id = admin_statement->segment_index_.value();
    //    auto segment_it = segment_map.find(segment_id);
    //    if (segm...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `first`

```
    //        std::make_shared<ColumnDef>(13, bigint_type, "max_row_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(14, bi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `first_delete_ts`

```
    //        std::make_shared<ColumnDef>(13, bigint_type, "max_row_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(14, bi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `flush`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Write ahead log flush method");
    //            ValueExpre...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `fmt`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidCommand(fmt::format("Invalid admin command"));
   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `format`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidCommand(fmt::format("Invalid admin command"));
   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `from`

```
    query_result.result_table_ = nullptr;
    query_result.status_ = Status::NotSupport(fmt::format("Not support: recover from snapshot"));
    return...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## G

### `GetAllCheckpointEntries`

```
    //
    //    std::vector<std::shared_ptr<WalEntry>> checkpoint_entries = GetAllCheckpointEntries(query_context, admin_statement);
    //    if (ch...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetAllEntries`

```
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, false);
    std::vector<std::shared_ptr<WalEntry>> wal_entries ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetAllMetaGuard`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetAllTableMetas`

```
    //    row_count = 0;
    //    auto [table_names, table_meta_ptrs, table_meta_lock] = current_db_entry->GetAllTableMetas();
    //    for (auto &t...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetChunkIndexEntries`

```
    //            std::shared_ptr<MemoryIndexer> memory_indexer;
    //            segment_index_ptr->GetChunkIndexEntries(chunk_index_entries, memory...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetEntryByIndex`

```
    i64 log_index_in_file = admin_statement->log_index_in_file_.value();
    std::shared_ptr<WalEntry> wal_entry = wal_iterator->GetEntryByIndex(log_i...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetFileSize`

```

    size_t file_size = VirtualStore::GetFileSize(file_path);
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, f...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetFulltexSegmentUpdateTs`

```
    //            // segment update timestamp
    //            Value value = Value::MakeBigInt(table_index_entry->GetFulltexSegmentUpdateTs());
    /...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetLogLevel`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(LogLevel2Str(global_config->GetLogLevel()));
    //          ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetNodeInfoByName`

```
    //    std::string node_name = admin_statement->node_name_.value();
    //    auto [status, server_node] = InfinityContext::instance().cluster_mana...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetServerRole`

```
    //            // option value
    //            Value value = Value::MakeVarchar(ToString(InfinityContext::instance().GetServerRole()));
    //   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetTableName`

```
    //            // database name
    //            Value value = Value::MakeVarchar(*table_entry->GetTableName());
    //            ValueExpression...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetTxn`

```
    //            std::shared_ptr<MemoryIndexer> memory_indexer;
    //            segment_index_ptr->GetChunkIndexEntries(chunk_index_entries, memory...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `GetType`

```
            // type
            Value value = Value::MakeVarchar(WalCmd::WalCommandTypeToString(wal_cmd->GetType()));
            ValueExpression valu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `get`

```
    for (const auto &wal_info : wal_infos) {
        if (output_block_ptr.get() == nullptr) {
            output_block_ptr = DataBlock::MakeUniquePtr(...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `global_config`

```
    //
    //    Config *global_config = query_context->global_config();
    //    QueryResult query_result;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `good`

```
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_iterator->GetAllEntries();
    bool is_wal_good = wal_iterator->IsGood();
    {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## H

### `HTTP`

```
    //            // option name
    //            Value value = Value::MakeVarchar(HTTP_PORT_OPTION_NAME);
    //            ValueExpression value_ex...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `HTTPPort`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->HTTPPort()));
    //           ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `HTTP_PORT_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(HTTP_PORT_OPTION_NAME);
    //            ValueExpression value_ex...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `handle`

```
    query_result.result_table_ = nullptr;
    query_result.status_ = Status::NotSupport("Not support to handle admin statement");
    return query_res...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `heartbeat`

```
    //        std::make_shared<ColumnDef>(4, varchar_type, "last_update", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(5, bi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `heartbeat_count`

```
    //            // heartbeat
    //            Value value = Value::MakeBigInt(server_node->heartbeat_count());
    //            ValueExpression va...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## I

### `IdentifierValidation`

```
    //            std::string node_name = admin_statement->node_name_.value();
    //            switch (IdentifierValidation(node_name)) {
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `IdentifierValidationStatus`

```
    //            switch (IdentifierValidation(node_name)) {
    //                case IdentifierValidationStatus::kOk:
    //                    bre...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `IndexMetaMap`

```
    //
    //    auto [meta_map, locker] = current_table_entry->IndexMetaMap();
    //    row_count = 0;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Infinity`

```
    //            // option description
    //            Value value = Value::MakeVarchar("Infinity version.");
    //            ValueExpression val...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InfinityContext`

```
    //
    //    if (InfinityContext::instance().persistence_manager() != nullptr) {
    //        {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InfinityContextStarted`

```
            {
                bool infinity_started = InfinityContext::instance().InfinityContextStarted();
                std::string infinity_statu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Init`

```
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    output_block_ptr->Init(column_types);
    size_t row_count = 0;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Invalid`

```
        }
        case AdminStmtType::kInvalid: {
            QueryResult query_result;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InvalidColumnName`

```
    //                case IdentifierValidationStatus::kInvalidName: {
    //                    status = Status::InvalidColumnName(node_name);
    //...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InvalidCommand`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidCommand(fmt::format("Invalid admin command"));
   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InvalidDatabaseIndex`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::InvalidDatabaseIndex(database_meta_index, meta_ptrs.s...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InvalidServerAddress`

```
    //            if (!ParseIPPort(leader_address, leader_ip, leader_port)) {
    //                query_result.status_ = Status::InvalidServerAddres...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `InvalidTableIndex`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::InvalidTableIndex(table_meta_index, table_meta_ptrs.s...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `IsClusterRole`

```
    //    QueryResult query_result;
    //    if (!InfinityContext::instance().IsClusterRole()) {
    //        query_result.result_table_ = nullptr;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `IsGood`

```
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_iterator->GetAllEntries();
    bool is_wal_good = wal_iterator->IsGood();
    {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `i64`

```

    i64 file_index = admin_statement->log_file_index_.value();
    std::string file_path;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `id_`

```
            // transaction_id
            Value value = Value::MakeBigInt(wal_entry->txn_id_);
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `immutable`

```
            // type
            Value value = Value::MakeVarchar("immutable");
            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `import`

```

import :admin_executor;
import :query_context;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index`

```
import :new_catalog;
import :memory_indexer;
import :config;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_base`

```
    //            // index info
    //            Value value = Value::MakeVarchar(table_index_entry->index_base()->ToString());
    //            Val...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_by_segment`

```
    //            // segment count
    //            Value value = Value::MakeBigInt(table_index_entry->index_by_segment().size());
    //            ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_dir`

```
    //        std::make_shared<ColumnDef>(0, bigint_type, "index", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(1, varchar_t...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_entry_index_`

```
    //
    //    u64 table_index_entry_index = admin_statement->index_entry_index_.value();
    //    List<std::shared_ptr<TableIndexEntry>> table_ind...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_info`

```
    //        std::make_shared<ColumnDef>(7, bigint_type, "segment_update_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_meta_index_`

```
    //
    //    u64 table_index_meta_index = admin_statement->index_meta_index_.value();
    //    auto [index_meta_map, locker] = current_table_entr...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_meta_map`

```
    //    u64 table_index_meta_index = admin_statement->index_meta_index_.value();
    //    auto [index_meta_map, locker] = current_table_entry->Inde...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `index_name`

```
    //            // name
    //            Value value = Value::MakeVarchar(*table_index_meta->index_name());
    //            ValueExpression value...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:admin_executor.impl;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `infinity_context`

```
import :default_values;
import :infinity_context;
import :options;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:admin_executor.impl;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `infinity_exception`

```
import :peer_task;
import :infinity_exception;
import :node_info;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `infinity_started`

```
            {
                bool infinity_started = InfinityContext::instance().InfinityContextStarted();
                std::string infinity_statu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `infinity_status`

```
                bool infinity_started = InfinityContext::instance().InfinityContextStarted();
                std::string infinity_status("started");
...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `info`

```
import :infinity_exception;
import :node_info;
import :persistence_manager;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `information`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Time zone information.");
    //            ValueExpression ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `instance`

```
    //
    //    if (InfinityContext::instance().persistence_manager() != nullptr) {
    //        {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `integer_type`

```
    //    std::shared_ptr<DataType> varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    //    //    std::shared_ptr<DataType> intege...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `interval`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Cleanup period interval");
    //            ValueExpression...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `is_wal_good`

```
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_iterator->GetAllEntries();
    bool is_wal_good = wal_iterator->IsGood();
    {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## J

### `Just`

```
    //                if (status.code() == ErrorCode::kCantSwitchRole) {
    //                    // Just don't change the role
    //               ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## L

### `LEADER`

```
    //            if (!status.ok()) {
    //                LOG_INFO("Fail to change to LEADER role");
    //                if (status.code() == Erro...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LEARNER`

```
    //                if (status.code() != ErrorCode::kCantSwitchRole) {
    //                    LOG_INFO("Fail to change to LEARNER role");
    // ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LOG_DIR_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(LOG_DIR_OPTION_NAME);
    //            ValueExpression value_expr...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LOG_FILENAME_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(LOG_FILENAME_OPTION_NAME);
    //            ValueExpression value...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LOG_FILE_MAX_SIZE_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(LOG_FILE_MAX_SIZE_OPTION_NAME);
    //            ValueExpression ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LOG_FILE_ROTATE_COUNT_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(LOG_FILE_ROTATE_COUNT_OPTION_NAME);
    //            ValueExpress...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LOG_INFO`

```
    //    if (current_node_role == target_node_role) {
    //        LOG_INFO(fmt::format("Infinity is already the role of {}", ToString(current_node_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LOG_LEVEL_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(LOG_LEVEL_OPTION_NAME);
    //            ValueExpression value_ex...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LOG_TO_STDOUT_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(LOG_TO_STDOUT_OPTION_NAME);
    //            ValueExpression valu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `List`

```

        case AdminStmtType::kListLogFiles: {
            return ListLogFiles(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListBlocks`

```
        }
        case AdminStmtType::kListBlocks: {
            return ListBlocks(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListColumns`

```
        }
        case AdminStmtType::kListColumns: {
            return ListColumns(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListConfigs`

```
        }
        case AdminStmtType::kListConfigs: {
            return ListConfigs(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListDatabases`

```
        }
        case AdminStmtType::kListDatabases: {
            return ListDatabases(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListIndexSegments`

```
        }
        case AdminStmtType::kListIndexSegments: {
            return ListIndexSegments(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListIndexes`

```
        }
        case AdminStmtType::kListIndexes: {
            return ListIndexes(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListLogFiles`

```

        case AdminStmtType::kListLogFiles: {
            return ListLogFiles(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListLogIndexes`

```
        }
        case AdminStmtType::kListLogIndexes: {
            return ListLogIndexes(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListNodes`

```
        }
        case AdminStmtType::kListNodes: {
            return ListNodes(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListSegments`

```
        }
        case AdminStmtType::kListSegments: {
            return ListSegments(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListSnapshots`

```
        }
        case AdminStmtType::kListSnapshots: {
            return ListSnapshots(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListTables`

```
        }
        case AdminStmtType::kListTables: {
            return ListTables(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ListVariables`

```
        }
        case AdminStmtType::kListVariables: {
            return ListVariables(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LoadCatalogFiles`

```
    //
    //    auto [catalog, status] = LoadCatalogFiles(query_context, admin_statement, checkpoint_entries);
    //    if (!status.ok()) {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Log`

```

        case AdminStmtType::kListLogFiles: {
            return ListLogFiles(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LogDir`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->LogDir());
    //            ValueExpression v...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LogFileMaxSize`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->LogFileMaxSize()));
    //     ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LogFileName`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->LogFileName());
    //            ValueExpress...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LogFileRotateCount`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->LogFileRotateCount()));
    // ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LogLevel2Str`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(LogLevel2Str(global_config->GetLogLevel()));
    //          ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LogToStdout`

```
    //            // option name type
    //            Value value = global_config->LogToStdout() ? Value::MakeVarchar("true") : Value::MakeVarchar("...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `LogicalType`

```

    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `last_update`

```
    //        std::make_shared<ColumnDef>(3, varchar_type, "address", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(4, varcha...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `last_update_ts_`

```
    //        {
    //            //            const std::chrono::system_clock::duration time_since_epoch = std::chrono::seconds(server_node->last_up...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `leader_address`

```
    //
    //            std::string leader_address = admin_statement->leader_address_.value();
    //            std::string leader_ip;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `leader_address_`

```
    //
    //            std::string leader_address = admin_statement->leader_address_.value();
    //            std::string leader_ip;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `leader_ip`

```
    //            std::string leader_address = admin_statement->leader_address_.value();
    //            std::string leader_ip;
    //            i6...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `leader_port`

```
    //            std::string leader_ip;
    //            i64 leader_port;
    //            if (!ParseIPPort(leader_address, leader_ip, leader_port)...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `length`

```
    //                case IdentifierValidationStatus::kExceedLimit: {
    //                    status = Status::ExceedColumnNameLength(node_name.len...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `level`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Log level");
    //            ValueExpression value_expr(va...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `limitation`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `list`

```
    //    DBMeta *db_meta = meta_ptrs[database_meta_index];
    //    List<std::shared_ptr<DBEntry>> entry_list = db_meta->GetAllEntries();
    //    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `list_configs`

```
    //    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<std::string>("default_db"),
    //    std::make_shared<std::string>("l...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `list_nodes`

```
    //    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<std::string>("default_db"),
    //    std::make_shared<std::string>("l...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `list_tables`

```
    //    std::shared_ptr<TableDef> table_def = TableDef::Make(std::make_shared<std::string>("default_db"),
    //    std::make_shared<std::string>("l...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `listen`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Infinity server listen ip address");
    //            Value...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `localtime`

```
    //            //            std::stringstream ss;
    //            //            ss << std::put_time(std::localtime(&t_c), "%F %T"));
    //     ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `locker`

```
    //
    //    auto [meta_map, locker] = current_table_entry->IndexMetaMap();
    //    row_count = 0;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `log`

```
import :status;
import :log_file;
import :table_def;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `log_file`

```
import :status;
import :log_file;
import :table_def;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `log_file_index_`

```

    i64 file_index = admin_statement->log_file_index_.value();
    std::string file_path;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `log_index_in_file`

```
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, false);
    i64 log_index_in_file = admin_statement->log_index_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `log_index_in_file_`

```
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, false);
    i64 log_index_in_file = admin_statement->log_index_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `logical_node`

```
import :value_expression;
import :logical_node;
import :virtual_store;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import column_def;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## M

### `MEM_INDEX_CAPACITY_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(MEM_INDEX_CAPACITY_OPTION_NAME);
    //            ValueExpression...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Make`

```
    std::shared_ptr<TableDef> table_def =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("show_logs...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `MakeBigInt`

```
        // index
        Value value = Value::MakeBigInt(row_count);
        ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `MakeBool`

```
    //            // delete
    //            Value value = Value::MakeBool(db_entry->deleted_);
    //            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `MakeUniquePtr`

```

    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    output_block_ptr->Init(column_types);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `MakeVarchar`

```
        // file_name
        Value value = Value::MakeVarchar(temp_wal_info->path_);
        ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Max`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->LogFileMaxSize()));
    //     ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `MemIndexCapacity`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->MemIndexCapacity()));
    //   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `MemoryIndexer`

```
    //            std::vector<std::shared_ptr<ChunkIndexEntry>> chunk_index_entries;
    //            std::shared_ptr<MemoryIndexer> memory_indexer;
...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `make_shared`

```

    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `manager`

```
import :wal_entry;
import :buffer_manager;
import :new_catalog;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `map`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `max_row_ts`

```
    //        std::make_shared<ColumnDef>(12, bigint_type, "min_row_ts", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(13, bi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `memory`

```
import :new_catalog;
import :memory_indexer;
import :config;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `memory_indexer`

```
import :new_catalog;
import :memory_indexer;
import :config;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `meta_lock`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `meta_map`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `meta_ptr`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `meta_ptrs`

```
    //    size_t row_count = 0;
    //    auto [_, meta_ptrs, meta_lock] = catalog->db_meta_map_.GetAllMetaGuard();
    //    for (auto &meta_ptr : me...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `method`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Write ahead log flush method");
    //            ValueExpre...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `min_row_ts`

```
    //        std::make_shared<ColumnDef>(11, bigint_type, "checkpoint_row_count", std::set<ConstraintType>()),
    //        std::make_shared<ColumnD...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `mode`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::NotSupport("'ADMIN SHOW NODES' only works in cluster ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `move`

```
        }
        case AdminStmtType::kRemoveNode: {
            return RemoveNode(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `mutable`

```
        // type
        Value value = Value::MakeVarchar("mutable");
        ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## N

### `NODE`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::NotSupport("'ADMIN SHOW NODES' only works in cluster ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `NODES`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::NotSupport("'ADMIN SHOW NODES' only works in cluster ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `NoSysVar`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::NoSysVar(variable_name);
    //        return query_r...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `NoWALEntryFound`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::NoWALEntryFound(file_path, log_index_in_file);
        return que...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `NodeInfo`

```
    //
    //    std::vector<std::shared_ptr<NodeInfo>> server_nodes = InfinityContext::instance().cluster_manager()->ListNodes();
    //    for (cons...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `NodeRole`

```
    } else {
        NodeRole server_role = InfinityContext::instance().GetServerRole();
        {
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Not`

```
    query_result.result_table_ = nullptr;
    query_result.status_ = Status::NotSupport("Not support to handle admin statement");
    return query_res...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `NotSupport`

```
    query_result.result_table_ = nullptr;
    query_result.status_ = Status::NotSupport("Not support to handle admin statement");
    return query_res...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `name_`

```
    //            // database name
    //            Value value = Value::MakeVarchar(*db_entry->db_name_ptr());
    //            ValueExpression val...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `new_catalog`

```
import :buffer_manager;
import :new_catalog;
import :memory_indexer;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `next`

```
    //        std::make_shared<ColumnDef>(11, bigint_type, "unsealed_segment", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `next_chunk_id`

```
    //        std::make_shared<ColumnDef>(5, varchar_type, "encode", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(6, bigint_...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `next_segment`

```
    //        std::make_shared<ColumnDef>(11, bigint_type, "unsealed_segment", std::set<ConstraintType>()),
    //        std::make_shared<ColumnDef>(...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `next_segment_id`

```
    //            // next segment id
    //            Value value = Value::MakeBigInt(table_entry->next_segment_id());
    //            ValueExpress...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node`

```
import :value_expression;
import :logical_node;
import :virtual_store;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_info`

```
import :infinity_exception;
import :node_info;
import :persistence_manager;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_ip`

```
    //            // address
    //            Value value = Value::MakeVarchar(fmt::format("{}:{}", server_node->node_ip(), server_node->node_port())...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_name`

```
    //            // name
    //            Value value = Value::MakeVarchar(server_node->node_name());
    //            ValueExpression value_expr(v...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_name_`

```
    //
    //    std::string node_name = admin_statement->node_name_.value();
    //    auto [status, server_node] = InfinityContext::instance().clust...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_port`

```
    //            // address
    //            Value value = Value::MakeVarchar(fmt::format("{}:{}", server_node->node_ip(), server_node->node_port())...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_role`

```
    //            // role
    //            Value value = Value::MakeVarchar(ToString(server_node->node_role()));
    //            ValueExpression va...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_role_`

```
    //
    //    NodeRole target_node_role = admin_statement->node_role_.value();
    //    QueryResult query_result;
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `node_status`

```
    //            // status
    //            Value value = Value::MakeVarchar(ToString(server_node->node_status()));
    //            ValueExpressio...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `nullptr`

```
            QueryResult query_result;
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidCommand(fmt:...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `number`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("CPU number used by infinity executor.");
    //            V...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## O

### `OPTIMIZE_INTERVAL_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(OPTIMIZE_INTERVAL_OPTION_NAME);
    //            ValueExpression ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Optimize`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->OptimizeIndexInterval()));
    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `OptimizeIndexInterval`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->OptimizeIndexInterval()));
    ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `OutlineBufferCount`

```
    //            // outline buffer count
    //            Value value = Value::MakeBigInt(block_column_entry->OutlineBufferCount());
    //         ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `only`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::NotSupport("'ADMIN SHOW NODES' only works in cluster ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## P

### `PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME);
    //            V...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `PERSISTENCE_DIR_OPTION_NAME`

```
    //                // option name
    //                Value value = Value::MakeVarchar(PERSISTENCE_DIR_OPTION_NAME);
    //                ValueE...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NAME`

```
    //                // option name
    //                Value value = Value::MakeVarchar(PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NAME);
    //        ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `POSTGRES_PORT_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(POSTGRES_PORT_OPTION_NAME);
    //            ValueExpression valu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ParseIPPort`

```
    //            i64 leader_port;
    //            if (!ParseIPPort(leader_address, leader_ip, leader_port)) {
    //                query_result.st...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ParseWalFilenames`

```
    std::string wal_dir = query_context->storage()->wal_manager()->wal_dir();
    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Peer`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->PeerServerConnectionPoolSize())...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `PeerServerConnectionPoolSize`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->PeerServerConnectionPoolSize())...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `PersistenceDir`

```
    //                // option name type
    //                Value value = Value::MakeVarchar(global_config->PersistenceDir());
    //             ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `PersistenceObjectSizeLimit`

```
    //                // option name type
    //                Value value = Value::MakeVarchar(std::to_string(global_config->PersistenceObjectSizeLi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Postgres`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->PostgresPort()));
    //       ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `PostgresPort`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->PostgresPort()));
    //       ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## Q

### `QueryContext`

```

QueryResult AdminExecutor::Execute(QueryContext *query_context, const AdminStatement *admin_statement) {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `QueryResult`

```

QueryResult AdminExecutor::Execute(QueryContext *query_context, const AdminStatement *admin_statement) {

```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## R

### `RECORD_RUNNING_QUERY_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(RECORD_RUNNING_QUERY_OPTION_NAME);
    //            ValueExpressi...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `RESOURCE_DIR_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(RESOURCE_DIR_OPTION_NAME);
    //            ValueExpression value...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `RPC`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Thrift RPC port");
    //            ValueExpression value_e...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Real`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Real-time index building row capacity");
    //            V...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `RecordRunningQuery`

```
    //            // option name type
    //            Value value = global_config->RecordRunningQuery() ? Value::MakeVarchar("true") : Value::MakeVa...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `RecoverFromSnapshot`

```
        }
        case AdminStmtType::kRecoverFromSnapshot: {
            return RecoverFromSnapshot(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `RemoveNode`

```
        }
        case AdminStmtType::kRemoveNode: {
            return RemoveNode(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `RemoveNodeInfo`

```
    //
    //    Status status = InfinityContext::instance().cluster_manager()->RemoveNodeInfo(node_name);
    //
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ResourcePath`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->ResourcePath());
    //            ValueExpres...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## S

### `SERVER_ADDRESS_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(SERVER_ADDRESS_OPTION_NAME);
    //            ValueExpression val...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SHOW`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::NotSupport("'ADMIN SHOW NODES' only works in cluster ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SNAPSHOT_DIR_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(SNAPSHOT_DIR_OPTION_NAME);
    //            ValueExpression value...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `STANDALONE`

```
    //            status = InfinityContext::instance().ChangeServerRole(NodeRole::kStandalone);
    //            LOG_INFO("Start in STANDALONE mode")...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SegmentEntry`

```
    //    row_count = 0;
    //    std::map<SegmentID, std::shared_ptr<SegmentEntry>> &segment_map = current_table_entry->segment_map();
    //    for...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SegmentID`

```
    //    row_count = 0;
    //    std::map<SegmentID, std::shared_ptr<SegmentEntry>> &segment_map = current_table_entry->segment_map();
    //    for...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SegmentIndexEntry`

```
    //
    //    std::map<SegmentID, std::shared_ptr<SegmentIndexEntry>> &segment_indexes = table_index_entry->index_by_segment();
    //    for (auto...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SegmentNotExist`

```
    //        query_result.result_table_ = nullptr;
    //        query_result.status_ = Status::SegmentNotExist(segment_id);
    //        return que...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SegmentStatusToString`

```
    //            // status
    //            Value value = Value::MakeVarchar(SegmentEntry::SegmentStatusToString(segment_entry->status()));
    //  ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ServerAddress`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->ServerAddress());
    //            ValueExpre...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SetRole`

```
        }
        case AdminStmtType::kSetRole: {
            return SetRole(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowBlock`

```
        }
        case AdminStmtType::kShowBlock: {
            return ShowBlock(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowColumn`

```
        }
        case AdminStmtType::kShowColumn: {
            return ShowColumn(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowCurrentNode`

```
        }
        case AdminStmtType::kShowCurrentNode: {
            return ShowCurrentNode(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowDatabase`

```
        }
        case AdminStmtType::kShowDatabase: {
            return ShowDatabase(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowIndex`

```
        }
        case AdminStmtType::kShowIndex: {
            return ShowIndex(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowIndexSegment`

```
        }
        case AdminStmtType::kShowIndexSegment: {
            return ShowIndexSegment(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowLogFile`

```
        }
        case AdminStmtType::kShowLogFile: {
            return ShowLogFile(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowLogIndex`

```
        }
        case AdminStmtType::kShowLogIndex: {
            return ShowLogIndex(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowNode`

```
        }
        case AdminStmtType::kShowNode: {
            return ShowNode(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowSegment`

```
        }
        case AdminStmtType::kShowSegment: {
            return ShowSegment(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowSnapshot`

```
        }
        case AdminStmtType::kShowSnapshot: {
            return ShowSnapshot(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowTable`

```
        }
        case AdminStmtType::kShowTable: {
            return ShowTable(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ShowVariable`

```
        }
        case AdminStmtType::kShowVariable: {
            return ShowVariable(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Snapshot`

```
        }
        case AdminStmtType::kCreateSnapshot: {
            return CreateSnapshot(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `SnapshotDir`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->SnapshotDir());
    //            ValueExpress...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Snapshots`

```
        }
        case AdminStmtType::kListSnapshots: {
            return ListSnapshots(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Start`

```
            {
                bool infinity_started = InfinityContext::instance().InfinityContextStarted();
                std::string infinity_statu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Status`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::InvalidCommand(fmt::format("Invalid admin command"));
   ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## T

### `TEMP_DIR_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(TEMP_DIR_OPTION_NAME);
    //            ValueExpression value_exp...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TIME_ZONE_OPTION_NAME`

```
    //        { // option name
    //            Value value = Value::MakeVarchar(TIME_ZONE_OPTION_NAME);
    //            ValueExpression value_expr...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TODO`

```
QueryResult AdminExecutor::SetRole(QueryContext *query_context, const AdminStatement *admin_statement) {
    // TODO: check if current role is same as...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TableDef`

```

    std::shared_ptr<TableDef> table_def =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("show_log...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TableEntry`

```
    //    TableMeta *table_meta = table_meta_ptrs[table_meta_index];
    //    List<std::shared_ptr<TableEntry>> table_entry_list = table_meta->GetAll...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TableEntryDir`

```
    //            // dir
    //            std::string dir_str = table_entry->TableEntryDir() == nullptr ? "" : *table_entry->TableEntryDir();
    // ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TableIndexEntry`

```
    //    row_count = 0;
    //    List<std::shared_ptr<TableIndexEntry>> table_index_entry_list = table_index_meta->GetAllEntries();
    //    for (c...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TableIndexMeta`

```
    //    for (const auto &table_index_pair : meta_map) {
    //        TableIndexMeta *table_index_meta = table_index_pair.second.get();
    //
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TableMeta`

```
    //    row_count = 0;
    //    auto [table_names, table_meta_ptrs, table_meta_lock] = current_db_entry->GetAllTableMetas();
    //    for (auto &t...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TableType`

```
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("show_logs"), nullptr, column_defs);
    query_resul...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Tables`

```
        }
        case AdminStmtType::kListTables: {
            return ListTables(query_context, admin_statement);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TempDir`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->TempDir());
    //            ValueExpression ...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Temporary`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Temporary data directory");
    //            ValueExpressio...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ThisNode`

```
    if (InfinityContext::instance().IsClusterRole()) {
        std::shared_ptr<NodeInfo> server_node = InfinityContext::instance().cluster_manager()->...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Thrift`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Thrift RPC port");
    //            ValueExpression value_e...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Time`

```
    //            // option name type
    //            i64 time_zone_bias = global_config->TimeZoneBias();
    //            if (time_zone_bias >= 0)...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TimeZone`

```
    //            // option name type
    //            i64 time_zone_bias = global_config->TimeZoneBias();
    //            if (time_zone_bias >= 0)...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `TimeZoneBias`

```
    //            // option name type
    //            i64 time_zone_bias = global_config->TimeZoneBias();
    //            if (time_zone_bias >= 0)...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ToLower`

```
    //    std::string variable_name = admin_statement->variable_name_.value();
    //    ToLower(variable_name);
    //
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ToString`

```
            // type
            Value value = Value::MakeVarchar(WalCmd::WalCommandTypeToString(wal_cmd->GetType()));
            ValueExpression valu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `UnrecoverableError`

```
    //                if (!restore_status.ok()) {
    //                    UnrecoverableError(fmt::format("Fail to change node role to LEADER, then f...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Unsupported`

```
    //        default: {
    //            UnrecoverableError("Unsupported role");
    //        }
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## V

### `VERSION_OPTION_NAME`

```
    //        {
    //            Value value = Value::MakeVarchar(VERSION_OPTION_NAME);
    //            ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Value`

```
        // index
        Value value = Value::MakeBigInt(row_count);
        ValueExpression value_expr(value);
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `ValueExpression`

```
        Value value = Value::MakeBigInt(row_count);
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_block_ptr->colu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Virtual`

```

    size_t file_size = VirtualStore::GetFileSize(file_path);
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, f...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `VirtualStore`

```

    size_t file_size = VirtualStore::GetFileSize(file_path);
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, f...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## W

### `WALCompactThreshold`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(std::to_string(global_config->WALCompactThreshold()));
    //...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WALDir`

```
    //            // option name type
    //            Value value = Value::MakeVarchar(global_config->WALDir());
    //            ValueExpression v...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WAL_COMPACT_THRESHOLD_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(WAL_COMPACT_THRESHOLD_OPTION_NAME);
    //            ValueExpress...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WAL_DIR_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(WAL_DIR_OPTION_NAME);
    //            ValueExpression value_expr...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WAL_FLUSH_OPTION_NAME`

```
    //            // option name
    //            Value value = Value::MakeVarchar(WAL_FLUSH_OPTION_NAME);
    //            ValueExpression value_ex...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WalCmd`

```
            // type
            Value value = Value::MakeVarchar(WalCmd::WalCommandTypeToString(wal_cmd->GetType()));
            ValueExpression valu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WalCommandTypeToString`

```
            // type
            Value value = Value::MakeVarchar(WalCmd::WalCommandTypeToString(wal_cmd->GetType()));
            ValueExpression valu...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WalEntry`

```
    size_t file_size = VirtualStore::GetFileSize(file_path);
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, fa...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WalEntryIterator`

```
    size_t file_size = VirtualStore::GetFileSize(file_path);
    std::unique_ptr<WalEntryIterator> wal_iterator = WalEntryIterator::Make(file_path, fa...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `WalFile`

```
    std::string wal_dir = query_context->storage()->wal_manager()->wal_dir();
    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)

### `Write`

```
    //            // option name type
    //            Value value = Value::MakeVarchar("Write ahead log data directory");
    //            ValueExp...
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](admin_executor_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
