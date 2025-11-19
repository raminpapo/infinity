# Keywords Index: physical_command_impl.cpp

**Source:** `src/executor/operator/physical_command_impl.cpp`
**Total Keywords:** 390

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `AddTestCommand`

```
                auto *compact_processor = query_context->storage()->compaction_processor();
                compact_processor->AddTestCommand(BGTaskTy...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Attempt`

```
                                Status status =
                                    Status::InvalidCommand(fmt::format("Attempt to set global variable...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `admp`

```
                            // http://jemalloc.net/jemalloc.3.html
                            malloc_stats_print(nullptr, nullptr, "admp");
         ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `all`

```
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
#endif
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `already`

```
                    // TODO: do we need a new checkpoint in case the last one just create the table
                    // Get WAL manager and check i...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `auto`

```

            auto profiler_record = InfinityContext::instance().storage()->new_catalog()->GetProfileRecord(export_command->file_no());
            if ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `BGTaskType`

```
                auto *compact_processor = query_context->storage()->compaction_processor();
                compact_processor->AddTestCommand(BGTaskTy...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Boolean`

```
                            if (set_command->value_type() != SetVarType::kBool) {
                                Status status = Status::DataTypeMism...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `begin_ts`

```
                    // // wait for checkpoint to complete
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `bg_task`

```
import :periodic_trigger;
import :bg_task;
import :wal_manager;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `bg_task_type`

```
import :new_txn;
import :bg_task_type;
import :new_catalog;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `bias`

```
                            std::string tz;
                            i32 tz_bias = 0;
                            Config::ParseTimeZoneStr(set_comm...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `bool`

```

bool PhysicalCommand::Execute(QueryContext *query_context, OperatorState *operator_state) {
    DeferFn defer_fn([&]() { operator_state->SetComplete(...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `break`

```
            query_context->set_current_schema(use_command->db_name());
            break;
        }
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Checkpointing`

```
                    // auto *wal_manager = query_context->storage()->wal_manager();
                    // if (wal_manager->IsCheckpointing()) {
     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Cleanup`

```
                        }
                        case GlobalOptionIndex::kCleanupInterval: {
                            if (set_command->value_type(...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ClearCache`

```
                            if (cmd == "off") {
                                cache_mgr->ClearCache();
                                config->SetCa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ClearQueryRecord`

```
                                // turn off the query recording and clean all query record.
                                query_context->session_man...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `CommandType`

```
    switch (command_info_->type()) {
        case CommandType::kUse: {
            UseCmd *use_command = (UseCmd *)(command_info_.get());
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Config`

```
                }
                case SetScope::kConfig: {
                    Config *config = query_context->global_config();
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Construct`

```
                    //     std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
                    //     LOG_TRACE(fmt::format("Constr...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Create`

```
            switch (snapshot_operation) {
                case SnapshotOp::kCreate: {
                    LOG_INFO(fmt::format("Execute snapshot creat...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `CreateDatabaseSnapshot`

```
                            const std::string &db_name = snapshot_cmd->object_name();
                            Status snapshot_status = Snapshot::C...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `CreateTableSnapshot`

```
                            const std::string &db_name = query_context->schema_name();
                            // Status snapshot_status = Snapsho...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `c_str`

```
            auto json = QueryProfiler::Serialize(profiler_record).dump();
            file_writer.Write(json.c_str(), json.size());
            file_w...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `cache`

```
import :wal_manager;
import :result_cache_manager;
import :snapshot;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `cache_mgr`

```
                            std::string cmd = set_command->value_str();
                            ResultCacheManager *cache_mgr = query_context->sto...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `cache_num`

```
                            }
                            i64 cache_num = set_command->value_int();
                            ResultCacheManager *ca...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `capacity`

```
                                Status status =
                                    Status::InvalidCommand(fmt::format("Try to set profile record capa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `case`

```
    switch (command_info_->type()) {
        case CommandType::kUse: {
            UseCmd *use_command = (UseCmd *)(command_info_.get());
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `check`

```
                            if (interval < 0) {
                                Status status = Status::InvalidCommand(fmt::format("Attempt to set che...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `checkpoint`

```
                            if (interval < 0) {
                                Status status = Status::InvalidCommand(fmt::format("Attempt to set che...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `checkpoint_task`

```
                    //     // Create and configure checkpoint task
                    //     auto checkpoint_task = std::make_shared<NewCheckpointTas...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `checkpoint_trigger_`

```
                            }
                            query_context->storage()->periodic_trigger_thread()->checkpoint_trigger_->UpdateInternal(int...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `chrono`

```
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
                    //     std::this_thread::sleep_for(std::chrono::mi...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `clean`

```
                            if (config->RecordRunningQuery() && !flag) {
                                // turn off the query recording and clean all...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `cleanup`

```
                            if (interval < 0) {
                                Status status = Status::InvalidCommand(fmt::format("Attempt to set cle...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `clear`

```
                            }
                            if (cmd == "clear") {
                                cache_mgr->ClearCache();
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `cluster_manager`

```
                            }
                            Status status = InfinityContext::instance().cluster_manager()->SetFollowerNumber(value_int);...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `cmd`

```
                            }
                            std::string cmd = set_command->value_str();
                            ResultCacheManager *...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `command`

```

module infinity_core:physical_command.impl;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `command_content`

```
            auto *test_command = static_cast<TestCmd *>(command_info_.get());
            LOG_INFO(fmt::format("Execute test command: {}", test_comman...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `command_info_`

```
    DeferFn defer_fn([&]() { operator_state->SetComplete(); });
    switch (command_info_->type()) {
        case CommandType::kUse: {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `command_statement`

```

import command_statement;
import compilation_config;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `commit`

```
                    // } else {
                    //     // Get current commit state
                    //     TxnTimeStamp max_commit_ts{};
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `compact`

```
                            if (interval < 0) {
                                Status status = Status::InvalidCommand(fmt::format("Attempt to set com...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `compact_processor`

```
            if (test_command->command_content() == "stuck dump by line bg_task for 3 second") {
                auto *compact_processor = query_contex...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `compact_trigger_`

```
                            }
                            query_context->storage()->periodic_trigger_thread()->compact_trigger_->UpdateInternal(interv...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `compaction_processor`

```
            if (test_command->command_content() == "stuck dump by line bg_task for 3 second") {
                auto *compact_processor = query_contex...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `compilation_config`

```
import command_statement;
import compilation_config;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `complete`

```

                    // // wait for checkpoint to complete
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `config`

```
import :defer_op;
import :config;
import :status;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `config_index`

```
                    Config *config = query_context->global_config();
                    GlobalOptionIndex config_index = config->GetOptionIndex(set_c...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `configure`

```

                    //     // Create and configure checkpoint task
                    //     auto checkpoint_task = std::make_shared<NewCheckpointTa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `const`

```
                            ResultCacheManager *cache_mgr = query_context->storage()->GetResultCacheManagerPtr();
                            const st...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `create`

```
                case SnapshotOp::kCreate: {
                    LOG_INFO(fmt::format("Execute snapshot create"));

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `critical`

```

                            if (set_command->value_str() == "critical") {
                                SetLogLevel(LogLevel::kCritical);
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `current`

```
            UseCmd *use_command = (UseCmd *)(command_info_.get());
            query_context->set_current_schema(use_command->db_name());
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## D

### `DataNotExist`

```
            if (profiler_record == nullptr) {
                Status status = Status::DataNotExist(fmt::format("The record does not exist: {}", export...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `DataTypeMismatch`

```
                            if (set_command->value_type() != SetVarType::kBool) {
                                Status status = Status::DataTypeMism...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `DeferFn`

```
bool PhysicalCommand::Execute(QueryContext *query_context, OperatorState *operator_state) {
    DeferFn defer_fn([&]() { operator_state->SetComplete()...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `DropSnapshot`

```
                    LOG_INFO(fmt::format("Execute snapshot drop"));
                    Status snapshot_status = Snapshot::DropSnapshot(query_context,...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `DumpIndexCmd`

```

            auto *dump_index_cmd = static_cast<DumpIndexCmd *>(command_info_.get());
            NewTxn *new_txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `DumpMemIndex`

```
            NewTxn *new_txn = query_context->GetNewTxn();
            Status status = new_txn->DumpMemIndex(dump_index_cmd->db_name(), dump_index_cmd-...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :options;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `database`

```
                        case SnapshotScope::kDatabase: {
                            LOG_INFO(fmt::format("Execute snapshot database"));
             ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `db_name`

```
            UseCmd *use_command = (UseCmd *)(command_info_.get());
            query_context->set_current_schema(use_command->db_name());
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `debug`

```

                            if (set_command->value_str() == "debug") {
                                SetLogLevel(LogLevel::kDebug);
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `default`

```
                        }
                        default: {
                            Status status = Status::InvalidCommand(fmt::format("Session v...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `defer_fn`

```
bool PhysicalCommand::Execute(QueryContext *query_context, OperatorState *operator_state) {
    DeferFn defer_fn([&]() { operator_state->SetComplete()...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `defer_op`

```
import :options;
import :defer_op;
import :config;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `defined`

```
                        case GlobalVariable::kJeProf: {
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
                            // http:/...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `does`

```
            if (profiler_record == nullptr) {
                Status status = Status::DataNotExist(fmt::format("The record does not exist: {}", export...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `drop`

```
                case SnapshotOp::kDrop: {
                    LOG_INFO(fmt::format("Execute snapshot drop"));
                    Status snapshot_stat...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `dump`

```
                            malloc_stats_print(nullptr, nullptr, "admp");
                            int ret = mallctl("prof.dump", nullptr, nullptr,...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `dump_index_cmd`

```

            auto *dump_index_cmd = static_cast<DumpIndexCmd *>(command_info_.get());
            NewTxn *new_txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## E

### `ENABLE_JEMALLOC_PROF`

```

#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalCommand::Execute(QueryContext *query_context, OperatorState *operator_state) {
    DeferFn defer_fn([&]() { operator_state->SetComplete(...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ExecuteWithNewTxn`

```
                    //     auto checkpoint_task = std::make_shared<NewCheckpointTask>(wal_size);
                    //     checkpoint_task->ExecuteWi...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ExportCmd`

```
        case CommandType::kExport: {
            ExportCmd *export_command = (ExportCmd *)(command_info_.get());

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `else`

```
                            return true;
#else
                            Status status = Status::InvalidCommand("jemalloc is not enabled");
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `enabled`

```
#else
                            Status status = Status::InvalidCommand("jemalloc is not enabled");
                            RecoverableError(stat...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `endif`

```
#include <jemalloc/jemalloc.h>
#endif

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `error`

```

                            if (set_command->value_str() == "error") {
                                SetLogLevel(LogLevel::kError);
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `exist`

```
            if (profiler_record == nullptr) {
                Status status = Status::DataNotExist(fmt::format("The record does not exist: {}", export...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `export_command`

```
        case CommandType::kExport: {
            ExportCmd *export_command = (ExportCmd *)(command_info_.get());

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## F

### `FileWriter`

```
            }
            FileWriter file_writer(export_command->file_name(), 128);

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Flush`

```
            file_writer.Write(json.c_str(), json.size());
            file_writer.Flush();
            break;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `failed`

```
                            if (ret != 0) {
                                Status status = Status::UnexpectedError(fmt::format("mallctl prof1.dump fa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `file_name`

```
            }
            FileWriter file_writer(export_command->file_name(), 128);

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `file_no`

```

            auto profiler_record = InfinityContext::instance().storage()->new_catalog()->GetProfileRecord(export_command->file_no());
            if ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `file_writer`

```
import :profiler;
import :file_writer;
import :table_def;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `flag`

```
                            }
                            bool flag = set_command->value_bool();
                            if (config->RecordRunning...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `fmt`

```
                        case SessionVariable::kInvalid: {
                            Status status = Status::InvalidCommand(fmt::format("Unknown sess...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `format`

```
                        case SessionVariable::kInvalid: {
                            Status status = Status::InvalidCommand(fmt::format("Unknown sess...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## G

### `GMT`

```
                            }
                            if (tz == "UTC" || tz == "GMT") {
                                config->SetTimeZone(set_co...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Get`

```
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetSessionVarByName(set_command->var_name());
  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetCommitState`

```
                    //     i64 wal_size{};
                    //     std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
             ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetGlobalVarByName`

```
                case SetScope::kGlobal: {
                    GlobalVariable global_var = VarUtil::GetGlobalVarByName(set_command->var_name());
      ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetNewTxn`

```

            NewTxn *new_txn = query_context->GetNewTxn();
            Status status = new_txn->Cleanup();
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetOptionIndex`

```
                    Config *config = query_context->global_config();
                    GlobalOptionIndex config_index = config->GetOptionIndex(set_c...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetProfileRecord`

```

            auto profiler_record = InfinityContext::instance().storage()->new_catalog()->GetProfileRecord(export_command->file_no());
            if ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetResultCacheManagerPtr`

```
                            std::string cmd = set_command->value_str();
                            ResultCacheManager *cache_mgr = query_context->sto...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetSessionVarByName`

```
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetSessionVarByName(set_command->var_name());
  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GetStorageMode`

```
        case CommandType::kCleanup: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if (...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Global`

```
                }
                case SetScope::kGlobal: {
                    GlobalVariable global_var = VarUtil::GetGlobalVarByName(set_command->v...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GlobalOptionIndex`

```
                    Config *config = query_context->global_config();
                    GlobalOptionIndex config_index = config->GetOptionIndex(set_c...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `GlobalVariable`

```
                case SetScope::kGlobal: {
                    GlobalVariable global_var = VarUtil::GetGlobalVarByName(set_command->var_name());
      ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `get`

```
        case CommandType::kUse: {
            UseCmd *use_command = (UseCmd *)(command_info_.get());
            query_context->set_current_schema(use...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `global`

```
                case SetScope::kGlobal: {
                    GlobalVariable global_var = VarUtil::GetGlobalVarByName(set_command->var_name());
      ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `global_config`

```
                case SetScope::kConfig: {
                    Config *config = query_context->global_config();
                    GlobalOptionIndex c...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `global_var`

```
                case SetScope::kGlobal: {
                    GlobalVariable global_var = VarUtil::GetGlobalVarByName(set_command->var_name());
      ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## H

### `html`

```
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
                            // http://jemalloc.net/jemalloc.3.html
                          ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `http`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `InfinityContext`

```
                            }
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Init`

```

void PhysicalCommand::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Integer`

```
                        case GlobalVariable::kProfileRecordCapacity: {
                            if (set_command->value_type() != SetVarType::kInteg...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Invalid`

```
                    switch (session_var) {
                        case SessionVariable::kInvalid: {
                            Status status = Statu...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `InvalidCommand`

```
                        case SessionVariable::kInvalid: {
                            Status status = Status::InvalidCommand(fmt::format("Unknown sess...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `InvalidNodeRole`

```
            if (storage_mode != StorageMode::kWritable) {
                operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-w...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `IsCheckpointing`

```
                    // auto *wal_manager = query_context->storage()->wal_manager();
                    // if (wal_manager->IsCheckpointing()) {
     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `i32`

```
                            }
                            i32 value_int = set_command->value_int();
                            if (value_int < 0) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `i64`

```
                        case GlobalVariable::kFollowerNum: {
                            i64 value_int = set_command->value_int();
                   ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ifdef`

```

#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ignore`

```
                        case SnapshotScope::kIgnore: {
                            LOG_INFO(fmt::format("Execute snapshot ignore"));
                 ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `import`

```

import :physical_command;
import :query_context;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `include`

```
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
#endif
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `index_name`

```
            NewTxn *new_txn = query_context->GetNewTxn();
            Status status = new_txn->DumpMemIndex(dump_index_cmd->db_name(), dump_index_cmd-...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_command.impl;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :periodic_trigger;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_command.impl;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :variables;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `info`

```
    DeferFn defer_fn([&]() { operator_state->SetComplete(); });
    switch (command_info_->type()) {
        case CommandType::kUse: {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `instance`

```
                            }
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `int`

```
                            }
                            i32 value_int = set_command->value_int();
                            if (value_int < 0) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `interval`

```
                            }
                            i64 interval = set_command->value_int();
                            if (interval < 0) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `invalid`

```
                                Status status =
                                    Status::InvalidCommand(fmt::format("Try to set profile record capa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## J

### `jemalloc`

```
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
#endif
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `json`

```

            auto json = QueryProfiler::Serialize(profiler_record).dump();
            file_writer.Write(json.c_str(), json.size());
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `just`

```

                    // TODO: do we need a new checkpoint in case the last one just create the table
                    // Get WAL manager and check ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `LOG_ERROR`

```
                    // if (wal_manager->IsCheckpointing()) {
                    //     LOG_ERROR("There is a running checkpoint task, skip this check...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `LOG_INFO`

```
            auto *test_command = static_cast<TestCmd *>(command_info_.get());
            LOG_INFO(fmt::format("Execute test command: {}", test_comman...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `LOG_TRACE`

```
                    //     std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
                    //     LOG_TRACE(fmt::format("Constr...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `LastCheckpointTS`

```
                    // // wait for checkpoint to complete
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `LogLevel`

```
                        }
                        case GlobalOptionIndex::kLogLevel: {
                            if (set_command->value_type() != Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `last`

```

                    // TODO: do we need a new checkpoint in case the last one just create the table
                    // Get WAL manager and check ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `level`

```

                            Status status = Status::SetInvalidVarValue("log level", "trace, debug, info, warning, error, critical");
                ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `line`

```
            LOG_INFO(fmt::format("Execute test command: {}", test_command->command_content()));
            if (test_command->command_content() == "st...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `log`

```
import :variables;
import :logger;
import :infinity_context;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `logger`

```
import :variables;
import :logger;
import :infinity_context;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## M

### `make_shared`

```
                    //     // Create and configure checkpoint task
                    //     auto checkpoint_task = std::make_shared<NewCheckpointTas...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `mallctl`

```
                            malloc_stats_print(nullptr, nullptr, "admp");
                            int ret = mallctl("prof.dump", nullptr, nullptr,...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `malloc_stats_print`

```
                            // http://jemalloc.net/jemalloc.3.html
                            malloc_stats_print(nullptr, nullptr, "admp");
         ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `manager`

```
import :bg_task;
import :wal_manager;
import :result_cache_manager;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `max_commit_ts`

```
                    //     // Get current commit state
                    //     TxnTimeStamp max_commit_ts{};
                    //     i64 wal_siz...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `milliseconds`

```
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
                    //     std::this_thread::sleep_for(std::chrono::mi...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `mode`

```
        case CommandType::kCleanup: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if (...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## N

### `NewCheckpointTask`

```
                    //     // Create and configure checkpoint task
                    //     auto checkpoint_task = std::make_shared<NewCheckpointTas...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `NewTxn`

```

            NewTxn *new_txn = query_context->GetNewTxn();
            Status status = new_txn->Cleanup();
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `need`

```

                    // TODO: do we need a new checkpoint in case the last one just create the table
                    // Get WAL manager and check ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `neither`

```
                default: {
                    Status status = Status::InvalidCommand("Invalid set command scope, neither session nor global");
      ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `net`

```
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
                            // http://jemalloc.net/jemalloc.3.html
                          ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `new`

```
import :periodic_trigger_thread;
import :new_txn;
import :bg_task_type;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `new_catalog`

```
import :bg_task_type;
import :new_catalog;
import :session_manager;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `new_cleanup_trigger_`

```
                            }
                            query_context->storage()->periodic_trigger_thread()->new_cleanup_trigger_->UpdateInternal(in...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `new_txn`

```
import :periodic_trigger_thread;
import :new_txn;
import :bg_task_type;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `new_txn_manager`

```

            // auto new_txn_mgr = InfinityContext::instance().storage()-> new_txn_manager();

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `new_txn_mgr`

```

            // auto new_txn_mgr = InfinityContext::instance().storage()-> new_txn_manager();

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `node`

```
            if (storage_mode != StorageMode::kWritable) {
                operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-w...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `non`

```
            if (storage_mode != StorageMode::kWritable) {
                operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-w...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `nor`

```
                default: {
                    Status status = Status::InvalidCommand("Invalid set command scope, neither session nor global");
      ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `nullptr`

```
                            // http://jemalloc.net/jemalloc.3.html
                            malloc_stats_print(nullptr, nullptr, "admp");
         ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `num`

```
                            }
                            i64 cache_num = set_command->value_int();
                            ResultCacheManager *ca...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalCommand::Execute(QueryContext *query_context, OperatorState *operator_state) {
    DeferFn defer_fn([&]() { operator_state->SetComplete(...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `object_name`

```
                            LOG_INFO(fmt::format("Execute snapshot database"));
                            const std::string &db_name = snapshot_cmd-...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `off`

```

                            if (result_cache_status == "off" && cmd != "on") {
                                return true;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `one`

```
                        }
                        case GlobalOptionIndex::kTimeZone: {
                            if (set_command->value_type() != Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `only`

```
                        default: {
                            Status status = Status::InvalidCommand(fmt::format("Session variable: {} is read-only",...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `operation`

```
            LOG_INFO(fmt::format("Execute snapshot command"));
            SnapshotOp snapshot_operation = snapshot_cmd->operation();
            Snap...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :profiler;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `optimize`

```
                            if (interval < 0) {
                                Status status = Status::InvalidCommand(fmt::format("Attempt to set opt...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `optimize_index_trigger_`

```
                            }
                            query_context->storage()->periodic_trigger_thread()->optimize_index_trigger_->UpdateInternal...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `options`

```
import :data_table;
import :options;
import :defer_op;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `other`

```
            } else {
                LOG_INFO(fmt::format("test command: other"));
            }
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## P

### `ParseTimeZoneStr`

```
                            i32 tz_bias = 0;
                            Config::ParseTimeZoneStr(set_command->value_str(), tz, tz_bias);
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `PhysicalCommand`

```

void PhysicalCommand::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `PrintAllKeyValue`

```

            // new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `periodic_trigger`

```
import :infinity_context;
import :periodic_trigger;
import :bg_task;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `periodic_trigger_thread`

```
import :snapshot;
import :periodic_trigger_thread;
import :new_txn;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `physical_command`

```

module infinity_core:physical_command.impl;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `prof`

```
import :operator_state;
import :profiler;
import :file_writer;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `prof1`

```
                            if (ret != 0) {
                                Status status = Status::UnexpectedError(fmt::format("mallctl prof1.dump fa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `profile`

```
import :operator_state;
import :profiler;
import :file_writer;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `profiler`

```
import :operator_state;
import :profiler;
import :file_writer;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `profiler_record`

```

            auto profiler_record = InfinityContext::instance().storage()->new_catalog()->GetProfileRecord(export_command->file_no());
            if ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `progress`

```
                    // TODO: do we need a new checkpoint in case the last one just create the table
                    // Get WAL manager and check i...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalCommand::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `QueryProfiler`

```

            auto json = QueryProfiler::Serialize(profiler_record).dump();
            file_writer.Write(json.c_str(), json.size());
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `query`

```
import :physical_command;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `query_context`

```
import :physical_command;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## R

### `RecordRunningQuery`

```
                        }
                        case GlobalOptionIndex::kRecordRunningQuery: {
                            if (set_command->value_ty...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `RecoverableError`

```
                            Status status = Status::InvalidCommand(fmt::format("Unknown session variable: {}", set_command->var_name()));
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ResetCacheNumCapacity`

```
                            }
                            cache_mgr->ResetCacheNumCapacity(cache_num);
                            break;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ResizeProfileHistory`

```
                            }
                            query_context->storage()->new_catalog()->ResizeProfileHistory(value_int);
                  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `RestoreDatabaseSnapshot`

```
                            LOG_INFO(fmt::format("Execute snapshot database restore"));
                            Status snapshot_status = Snapshot:...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `RestoreTableSnapshot`

```
                        case SnapshotScope::kTable: {
                            Status snapshot_status = Snapshot::RestoreTableSnapshot(query_contex...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Result`

```
                    switch (config_index) {
                        case GlobalOptionIndex::kResultCache: {
                            if (set_comman...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ResultCache`

```
                    switch (config_index) {
                        case GlobalOptionIndex::kResultCache: {
                            if (set_comman...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ResultCacheManager`

```
                            std::string cmd = set_command->value_str();
                            ResultCacheManager *cache_mgr = query_context->sto...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `read`

```
import :snapshot;
import :periodic_trigger_thread;
import :new_txn;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `record`

```
                                Status status =
                                    Status::InvalidCommand(fmt::format("Try to set profile record capa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `recording`

```
                            if (config->RecordRunningQuery() && !flag) {
                                // turn off the query recording and clean all...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `restore`

```
                case SnapshotOp::kRestore: {
                    LOG_INFO(fmt::format("Execute snapshot restore"));
                    switch (snapsh...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `result`

```
import :wal_manager;
import :result_cache_manager;
import :snapshot;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `result_cache_manager`

```
import :wal_manager;
import :result_cache_manager;
import :snapshot;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `result_cache_status`

```
                            ResultCacheManager *cache_mgr = query_context->storage()->GetResultCacheManagerPtr();
                            const st...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ret`

```
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());
                            r...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `return`

```
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());
                            r...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `running`

```
                    // if (wal_manager->IsCheckpointing()) {
                    //     LOG_ERROR("There is a running checkpoint task, skip this check...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Serialize`

```

            auto json = QueryProfiler::Serialize(profiler_record).dump();
            file_writer.Write(json.c_str(), json.size());
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Session`

```
            switch (set_command->scope()) {
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetS...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SessionVariable`

```
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetSessionVarByName(set_command->var_name());
  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetCacheResult`

```
                            if (cmd == "on") {
                                config->SetCacheResult("on");
                                return tr...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetCleanupInterval`

```
                            query_context->storage()->periodic_trigger_thread()->new_cleanup_trigger_->UpdateInternal(interval);
                     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetCmd`

```
        case CommandType::kSet: {
            SetCmd *set_command = (SetCmd *)(command_info_.get());
            switch (set_command->scope()) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetCompactInterval`

```
                            query_context->storage()->periodic_trigger_thread()->compact_trigger_->UpdateInternal(interval);
                         ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetComplete`

```
bool PhysicalCommand::Execute(QueryContext *query_context, OperatorState *operator_state) {
    DeferFn defer_fn([&]() { operator_state->SetComplete()...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetFollowerNumber`

```
                            }
                            Status status = InfinityContext::instance().cluster_manager()->SetFollowerNumber(value_int);...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetFullCheckpointInterval`

```
                            query_context->storage()->periodic_trigger_thread()->checkpoint_trigger_->UpdateInternal(interval);
                      ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetInvalidVarValue`

```
                            }
                            Status status = Status::SetInvalidVarValue("cache result", "on, off");
                     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetLogLevel`

```
                            if (set_command->value_str() == "trace") {
                                SetLogLevel(LogLevel::kTrace);
                ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetOptimizeInterval`

```
                            query_context->storage()->periodic_trigger_thread()->optimize_index_trigger_->UpdateInternal(interval);
                  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetProfile`

```
                            }
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetRecordRunningQuery`

```
                            }
                            config->SetRecordRunningQuery(flag);
                            break;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetScope`

```
            switch (set_command->scope()) {
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetS...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetTimeZone`

```
                            if (tz == "UTC" || tz == "GMT") {
                                config->SetTimeZone(set_command->value_str());
         ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetTimeZoneBias`

```
                                config->SetTimeZone(set_command->value_str());
                                config->SetTimeZoneBias(tz_bias);
     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SetVarType`

```
                        case GlobalVariable::kEnableProfile: {
                            if (set_command->value_type() != SetVarType::kBool) {
     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Snapshot`

```
        }
        case CommandType::kSnapshot: {
            SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_info_.get());
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SnapshotCmd`

```
        case CommandType::kSnapshot: {
            SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_info_.get());
            LOG_INFO(f...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SnapshotOp`

```
            LOG_INFO(fmt::format("Execute snapshot command"));
            SnapshotOp snapshot_operation = snapshot_cmd->operation();
            Snap...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `SnapshotScope`

```
            SnapshotOp snapshot_operation = snapshot_cmd->operation();
            SnapshotScope snapshot_scope = snapshot_cmd->scope();
            c...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Status`

```
                        case SessionVariable::kInvalid: {
                            Status status = Status::InvalidCommand(fmt::format("Unknown sess...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `StorageMode`

```
        case CommandType::kCleanup: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if (...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `schema_name`

```
                            const std::string &table_name = snapshot_cmd->object_name();
                            const std::string &db_name = quer...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `scope`

```
            SetCmd *set_command = (SetCmd *)(command_info_.get());
            switch (set_command->scope()) {
                case SetScope::kSession...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `second`

```
            LOG_INFO(fmt::format("Execute test command: {}", test_command->command_content()));
            if (test_command->command_content() == "st...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `seconds`

```
                auto *compact_processor = query_context->storage()->compaction_processor();
                compact_processor->AddTestCommand(BGTaskTy...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `segment`

```
                            if (interval < 0) {
                                Status status = Status::InvalidCommand(fmt::format("Attempt to set com...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `session`

```
import :new_catalog;
import :session_manager;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `session_manager`

```
import :new_catalog;
import :session_manager;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `session_var`

```
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetSessionVarByName(set_command->var_name());
  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `set`

```
            UseCmd *use_command = (UseCmd *)(command_info_.get());
            query_context->set_current_schema(use_command->db_name());
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `set_command`

```
        case CommandType::kSet: {
            SetCmd *set_command = (SetCmd *)(command_info_.get());
            switch (set_command->scope()) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `set_current_schema`

```
            UseCmd *use_command = (UseCmd *)(command_info_.get());
            query_context->set_current_schema(use_command->db_name());
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `should`

```
                                Status status =
                                    Status::InvalidCommand(fmt::format("Attempt to set global variable...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `size`

```
                            }
                            query_context->storage()->new_catalog()->ResizeProfileHistory(value_int);
                  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `skip`

```
                    // if (wal_manager->IsCheckpointing()) {
                    //     LOG_ERROR("There is a running checkpoint task, skip this check...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `sleep_for`

```
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
                    //     std::this_thread::sleep_for(std::chrono::mi...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `snapshot`

```
import :result_cache_manager;
import :snapshot;
import :periodic_trigger_thread;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `snapshot_cmd`

```
        case CommandType::kSnapshot: {
            SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_info_.get());
            LOG_INFO(f...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `snapshot_name`

```
            SnapshotScope snapshot_scope = snapshot_cmd->scope();
            const std::string &snapshot_name = snapshot_cmd->name();

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `snapshot_operation`

```
            LOG_INFO(fmt::format("Execute snapshot command"));
            SnapshotOp snapshot_operation = snapshot_cmd->operation();
            Snap...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `snapshot_scope`

```
            SnapshotOp snapshot_operation = snapshot_cmd->operation();
            SnapshotScope snapshot_scope = snapshot_cmd->scope();
            c...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `snapshot_status`

```
                            const std::string &db_name = snapshot_cmd->object_name();
                            Status snapshot_status = Snapshot::C...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `state`

```
import :query_context;
import :operator_state;
import :profiler;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `static_cast`

```

            auto *dump_index_cmd = static_cast<DumpIndexCmd *>(command_info_.get());
            NewTxn *new_txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `status`

```
import :config;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `status_`

```
            if (storage_mode != StorageMode::kWritable) {
                operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-w...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `storage`

```
                            }
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `storage_mode`

```
        case CommandType::kCleanup: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if (...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `string`

```
                            if (set_command->value_type() != SetVarType::kString) {
                                Status status = Status::DataTypeMi...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `stuck`

```
            LOG_INFO(fmt::format("Execute test command: {}", test_command->command_content()));
            if (test_command->command_content() == "st...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `suspend`

```
                            }
                            if (cmd == "suspend") {
                                config->SetCacheResult("suspend");
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `switch`

```
    DeferFn defer_fn([&]() { operator_state->SetComplete(); });
    switch (command_info_->type()) {
        case CommandType::kUse: {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `system`

```
                        case SnapshotScope::kSystem: {
                            LOG_INFO(fmt::format("Execute snapshot system"));
                 ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## T

### `TODO`

```

                    // TODO: do we need a new checkpoint in case the last one just create the table
                    // Get WAL manager and check ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `TestCmd`

```
        case CommandType::kTestCommand: {
            auto *test_command = static_cast<TestCmd *>(command_info_.get());
            LOG_INFO(fmt::form...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `The`

```
            if (profiler_record == nullptr) {
                Status status = Status::DataNotExist(fmt::format("The record does not exist: {}", export...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `There`

```
                    // if (wal_manager->IsCheckpointing()) {
                    //     LOG_ERROR("There is a running checkpoint task, skip this check...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `ToString`

```
        default: {
            UnrecoverableError(fmt::format("Invalid command type: {}", command_info_->ToString()));
        }
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Try`

```
                                Status status =
                                    Status::InvalidCommand(fmt::format("Try to set profile record capa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                    //     // Get current commit state
                    //     TxnTimeStamp max_commit_ts{};
                    //     i64 wal_siz...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `table`

```
import :file_writer;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `table_def`

```
import :file_writer;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `table_name`

```
            NewTxn *new_txn = query_context->GetNewTxn();
            Status status = new_txn->DumpMemIndex(dump_index_cmd->db_name(), dump_index_cmd-...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `task`

```
import :periodic_trigger;
import :bg_task;
import :wal_manager;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `test`

```
        case CommandType::kTestCommand: {
            auto *test_command = static_cast<TestCmd *>(command_info_.get());
            LOG_INFO(fmt::form...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `test_command`

```
        case CommandType::kTestCommand: {
            auto *test_command = static_cast<TestCmd *>(command_info_.get());
            LOG_INFO(fmt::form...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `this_thread`

```
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
                    //     std::this_thread::sleep_for(std::chrono::mi...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `tie`

```
                    //     i64 wal_size{};
                    //     std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
             ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `time`

```
                            if (tz_bias < -12 || tz_bias > 12) {
                                Status status = Status::InvalidCommand(fmt::format("A...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `trace`

```
                            }
                            if (set_command->value_str() == "trace") {
                                SetLogLevel(LogLe...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `triggered`

```
                    // if (wal_manager->IsCheckpointing()) {
                    //     LOG_ERROR("There is a running checkpoint task, skip this check...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `true`

```
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());
                            r...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `turn`

```
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());
                            r...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `type`

```
import :new_txn;
import :bg_task_type;
import :new_catalog;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `tz_bias`

```
                            std::string tz;
                            i32 tz_bias = 0;
                            Config::ParseTimeZoneStr(set_comm...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## U

### `UTC`

```
                            }
                            if (tz == "UTC" || tz == "GMT") {
                                config->SetTimeZone(set_co...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `UnexpectedError`

```
                            if (ret != 0) {
                                Status status = Status::UnexpectedError(fmt::format("mallctl prof1.dump fa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Uninitialized`

```
            if (storage_mode == StorageMode::kUnInitialized) {
                UnrecoverableError("Uninitialized storage mode");
            }
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Unknown`

```
                        case SessionVariable::kInvalid: {
                            Status status = Status::InvalidCommand(fmt::format("Unknown sess...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (storage_mode == StorageMode::kUnInitialized) {
                UnrecoverableError("Uninitialized storage mode");
            }
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `UpdateInternal`

```
                            }
                            query_context->storage()->periodic_trigger_thread()->new_cleanup_trigger_->UpdateInternal(in...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `UseCmd`

```
        case CommandType::kUse: {
            UseCmd *use_command = (UseCmd *)(command_info_.get());
            query_context->set_current_schema(use...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `unknown`

```
                        case GlobalVariable::kInvalid: {
                            Status status = Status::InvalidCommand(fmt::format("unknown globa...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `use_command`

```
        case CommandType::kUse: {
            UseCmd *use_command = (UseCmd *)(command_info_.get());
            query_context->set_current_schema(use...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## V

### `VarUtil`

```
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetSessionVarByName(set_command->var_name());
  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `value`

```
                        case GlobalVariable::kEnableProfile: {
                            if (set_command->value_type() != SetVarType::kBool) {
     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `value_bool`

```
                            }
                            InfinityContext::instance().storage()->new_catalog()->SetProfile(set_command->value_bool());...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `value_int`

```
                            }
                            i32 value_int = set_command->value_int();
                            if (value_int < 0) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `value_str`

```
                            }
                            std::string cmd = set_command->value_str();
                            ResultCacheManager *...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `value_type`

```
                        case GlobalVariable::kEnableProfile: {
                            if (set_command->value_type() != SetVarType::kBool) {
     ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `value_type_str`

```
                            if (set_command->value_type() != SetVarType::kBool) {
                                Status status = Status::DataTypeMism...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `var_name`

```
                case SetScope::kSession: {
                    SessionVariable session_var = VarUtil::GetSessionVarByName(set_command->var_name());
  ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `variable`

```
import :infinity_exception;
import :variables;
import :logger;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `variables`

```
import :infinity_exception;
import :variables;
import :logger;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `void`

```

void PhysicalCommand::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## W

### `WAL`

```
                    // TODO: do we need a new checkpoint in case the last one just create the table
                    // Get WAL manager and check i...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `Write`

```
            }
            FileWriter file_writer(export_command->file_name(), 128);

```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `wait`

```

                    // // wait for checkpoint to complete
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `wal_manager`

```
import :bg_task;
import :wal_manager;
import :result_cache_manager;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `wal_size`

```
                    //     TxnTimeStamp max_commit_ts{};
                    //     i64 wal_size{};
                    //     std::tie(max_commit_ts,...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `warning`

```

                            if (set_command->value_str() == "warning") {
                                SetLogLevel(LogLevel::kWarning);
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `which`

```
                                Status status =
                                    Status::InvalidCommand(fmt::format("Attempt to set global variable...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `while`

```
                    // // wait for checkpoint to complete
                    // while (wal_manager->LastCheckpointTS() + 2 < begin_ts) {
            ...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `writable`

```
            if (storage_mode != StorageMode::kWritable) {
                operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-w...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `write`

```
import :profiler;
import :file_writer;
import :table_def;
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


## Z

### `zone`

```
                            if (tz_bias < -12 || tz_bias > 12) {
                                Status status = Status::InvalidCommand(fmt::format("A...
```

[↑ Back to docs](physical_command_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
