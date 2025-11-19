# Keywords Index: query_context_impl.cpp

**Source:** `src/main/query_context_impl.cpp`
**Total Keywords:** 383

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AddQueryRecord`

```
                LOG_DEBUG(fmt::format("Record running query: {}", base_statement->ToString()));
                session_manager_->AddQueryRecord(sessi...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AdminExecutor`

```

QueryResult QueryContext::HandleAdminStatement(const AdminStatement *admin_statement) { return AdminExecutor::Execute(this, admin_statement); }

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AdminOnlySupportInMaintenanceMode`

```
            query_result.result_table_ = nullptr;
            query_result.status_ = Status::AdminOnlySupportInMaintenanceMode();
            return q...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AdminStatement`

```
        if (InfinityContext::instance().IsAdminRole()) {
            const AdminStatement *admin_statement = static_cast<const AdminStatement *>(base_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AdminStmtType`

```
            const AdminStatement *admin_statement = static_cast<const AdminStatement *>(base_statement);
            if (admin_statement->admin_type_ ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AlterStatement`

```
        case StatementType::kAlter: {
            const AlterStatement *alter_statement = static_cast<const AlterStatement *>(base_statement);
       ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AlterStatementType`

```
            switch (alter_statement->type_) {
                case AlterStatementType::kAddColumns: {
                    transaction_type = Transacti...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `AppendProfileRecord`

```
        NewCatalog *catalog = InfinityContext::instance().storage()->new_catalog();
        catalog->AppendProfileRecord(query_profiler_);
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Apply`

```
        //        LOG_WARN(fmt::format("Before optimizer cost: {}", profiler.ElapsedToString()));
        // Apply optimized rule to the logical plan
...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `add_record_flag`

```
        if (global_config_->RecordRunningQuery()) {
            bool add_record_flag = false;
            if (base_statement->type_ == StatementType::...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `admin`

```
import :new_txn_manager;
import :admin_executor;
import :utility;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `admin_executor`

```
import :new_txn_manager;
import :admin_executor;
import :utility;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `admin_statement`

```
import sql_parser;
import admin_statement;
import show_statement;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `admin_type_`

```
            const AdminStatement *admin_statement = static_cast<const AdminStatement *>(base_statement);
            if (admin_statement->admin_type_ ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `again`

```

        // If txn has been rollbacked, do not rollback again here.
        NewTxn *new_txn = this->GetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `alter`

```
        case StatementType::kAlter: {
            const AlterStatement *alter_statement = static_cast<const AlterStatement *>(base_statement);
       ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `alter_statement`

```
        case StatementType::kAlter: {
            const AlterStatement *alter_statement = static_cast<const AlterStatement *>(base_statement);
       ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `auto`

```
        std::shared_ptr<BindContext> bind_context;
        auto status = logical_planner_->Build(base_statement, bind_context);
        // FIXME
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BaseProfiler`

```
    //    ProfilerStart("Query");
    //    BaseProfiler profiler;
    //    profiler.Begin();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BaseSession`

```

QueryContext::QueryContext(BaseSession *session) : session_ptr_(session) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BaseStatement`

```

    BaseStatement *base_statement = parsed_result->statements_ptr_->at(0);

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Before`

```
        StopProfile(QueryPhase::kLogicalPlan);
        //        LOG_WARN(fmt::format("Before optimizer cost: {}", profiler.ElapsedToString()));
     ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Begin`

```
    //    BaseProfiler profiler;
    //    profiler.Begin();
    try {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BeginTS`

```
        //                        session_ptr_->GetTxn()->TxnID(),
        //                        session_ptr_->GetTxn()->BeginTS(),
        //    ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BeginTxn`

```

        this->BeginTxn(base_statement);
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BeginTxnShared`

```
    if (transaction_type == TransactionType::kNewCheckpoint) {
        new_txn = txn_manager->BeginTxnShared(std::make_unique<std::string>(base_statem...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BindContext`

```
        StartProfile(QueryPhase::kLogicalPlan);
        std::shared_ptr<BindContext> bind_context;
        auto status = logical_planner_->Build(base_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Build`

```
    physical_planner_ = std::make_unique<PhysicalPlanner>(this);
    fragment_builder_ = std::make_unique<FragmentBuilder>(this);
}
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BuildFragment`

```
            }
            plan_fragment = fragment_builder_->BuildFragment(physical_plan_ptrs);
        }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BuildPhysicalOperator`

```
        for (auto &logical_plan : logical_plans) {
            auto physical_plan = physical_planner_->BuildPhysicalOperator(logical_plan);
          ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `BuildTask`

```
        notifier = std::make_unique<Notifier>();
        FragmentContext::BuildTask(this, nullptr, plan_fragment.get(), notifier.get());
        StopP...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Builder`

```
    physical_planner_ = std::make_unique<PhysicalPlanner>(this);
    fragment_builder_ = std::make_unique<FragmentBuilder>(this);
}
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `back`

```
            auto physical_plan = physical_planner_->BuildPhysicalOperator(logical_plan);
            physical_plans.push_back(std::move(physical_plan)...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `base_statement`

```

import base_statement;
import parser_result;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `been`

```

        // If txn has been rollbacked, do not rollback again here.
        NewTxn *new_txn = this->GetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `begin_ts`

```
        this->BeginTxn(base_statement);
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
  ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `bind_context`

```
        StartProfile(QueryPhase::kLogicalPlan);
        std::shared_ptr<BindContext> bind_context;
        auto status = logical_planner_->Build(base_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `bool`

```
        if (global_config_->RecordRunningQuery()) {
            bool add_record_flag = false;
            if (base_statement->type_ == StatementType::...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `break`

```
                    }
                    break;
                }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Cannot`

```
    if (new_txn == nullptr) {
        UnrecoverableError("Cannot get new transaction.");
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `CommandStatement`

```
        case StatementType::kCommand: {
            const CommandStatement *command_statement = static_cast<const CommandStatement *>(base_statement);...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `CommandType`

```
            switch (command_statement->command_info_->type()) {
                case CommandType::kCleanup: {
                    transaction_type = T...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `CommitTxn`

```
        StartProfile(QueryPhase::kCommit);
        this->CommitTxn();
        StopProfile(QueryPhase::kCommit);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Config`

```

void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `CopyStatement`

```
        case StatementType::kCopy: {
            const CopyStatement *copy_statement = static_cast<const CopyStatement *>(base_statement);
           ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `CreateQueryProfiler`

```
QueryResult QueryContext::Query(const std::string &query) {
    CreateQueryProfiler();

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `CreateStatement`

```
        case StatementType::kCreate: {
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
   ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `case`

```
            switch (admin_statement->admin_type_) {
                case AdminStmtType::kShowVariable: {
                    std::string var_name = ad...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `catalog`

```
import :new_txn;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `catch`

```

    } catch (RecoverableException &e) {

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `checkpointing`

```
        if (new_txn == nullptr) {
            RecoverableError(Status::FailToStartTxn("System is checkpointing"));
        }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `code_`

```
        query_result = QueryStatementInternal(base_statement);
    } while (!query_result.status_.ok() && query_result.status_.code_ == ErrorCode::kTx...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `command`

```
        case StatementType::kCommand: {
            const CommandStatement *command_statement = static_cast<const CommandStatement *>(base_statement);...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `command_info_`

```
            const CommandStatement *command_statement = static_cast<const CommandStatement *>(base_statement);
            switch (command_statement->...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `command_statement`

```
        case StatementType::kCommand: {
            const CommandStatement *command_statement = static_cast<const CommandStatement *>(base_statement);...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `commit`

```
        StopProfile(QueryPhase::kExecution);
        //        LOG_WARN(fmt::format("Before commit cost: {}", profiler.ElapsedToString()));
        St...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `commit_ts`

```
TxnTimeStamp QueryContext::CommitTxn() {
    TxnTimeStamp commit_ts = 0;
    auto *new_txn = session_ptr_->GetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `const`

```

QueryResult QueryContext::Query(const std::string &query) {
    CreateQueryProfiler();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `container`

```
        if (remove_record_flag) {
            LOG_DEBUG(fmt::format("Remove the query string from running query container: {}", base_statement->ToStri...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `copy_from_`

```
            const CopyStatement *copy_statement = static_cast<const CopyStatement *>(base_statement);
            if (copy_statement->copy_from_) {
  ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `copy_statement`

```
        case StatementType::kCopy: {
            const CopyStatement *copy_statement = static_cast<const CopyStatement *>(base_statement);
           ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `cost`

```
        StopProfile(QueryPhase::kLogicalPlan);
        //        LOG_WARN(fmt::format("Before optimizer cost: {}", profiler.ElapsedToString()));
     ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `cpu_number_limit_`

```
    initialized_ = true;
    cpu_number_limit_ = resource_manager_ptr->GetCpuResource();
    memory_size_limit_ = resource_manager_ptr->GetMemoryResou...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `create_statement`

```
        case StatementType::kCreate: {
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
   ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `created`

```
        this->BeginTxn(base_statement);
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
  ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `csignal`

```

#include <csignal>

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `current_max_node_id_`

```

        current_max_node_id_ = bind_context->GetNewLogicalNodeId();
        logical_plans = logical_planner_->LogicalPlans();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## D

### `DDL`

```
            switch (create_statement->ddl_type()) {
                case DDLType::kCollection:
                case DDLType::kTable: {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `DDLType`

```
            switch (create_statement->ddl_type()) {
                case DDLType::kCollection:
                case DDLType::kTable: {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("QueryContext");
#endif
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `DropStatement`

```
        case StatementType::kDrop: {
            const DropStatement *drop_statement = static_cast<const DropStatement *>(base_statement);
           ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ddl_type`

```
            const CreateStatement *create_statement = static_cast<const CreateStatement *>(base_statement);
            switch (create_statement->ddl_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    break;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `drop_statement`

```
        case StatementType::kDrop: {
            const DropStatement *drop_statement = static_cast<const DropStatement *>(base_statement);
           ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## E

### `ElapsedToString`

```
        StopProfile(QueryPhase::kLogicalPlan);
        //        LOG_WARN(fmt::format("Before optimizer cost: {}", profiler.ElapsedToString()));
     ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `End`

```
    }
    //    profiler.End();
    //    LOG_WARN(fmt::format("Query cost: {}", profiler.ElapsedToString()));
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ErrorCode`

```
        query_result = QueryStatementInternal(base_statement);
    } while (!query_result.status_.ok() && query_result.status_.code_ == ErrorCode::kTx...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Execute`

```

QueryResult QueryContext::HandleAdminStatement(const AdminStatement *admin_statement) { return AdminExecutor::Execute(this, admin_statement); }

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Export`

```
            } else {
                // Export
                transaction_type = TransactionType::kRead;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `each`

```

        // Build unoptimized logical plan for each SQL base_statement.
        StartProfile(QueryPhase::kLogicalPlan);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `else`

```
            return HandleAdminStatement(admin_statement);
        } else {
            const AdminStatement *admin_statement = static_cast<const Admin...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("QueryContext");
#endif
}
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `error_message_`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->error_message_);
        return que...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `error_msg`

```
                case AlterStatementType::kInvalid: {
                    std::string error_msg = "Invalid alter statement type";
                    L...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `execution`

```
        StopProfile(QueryPhase::kTaskBuild);
        //        LOG_WARN(fmt::format("Before execution cost: {}", profiler.ElapsedToString()));
       ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `explain_analyze_`

```

    if (query_profiler_flag or explain_analyze_) {
        if (query_profiler_ == nullptr) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## F

### `FIXME`

```
        auto status = logical_planner_->Build(base_statement, bind_context);
        // FIXME
        if (!status.ok()) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `FailToStartTxn`

```
        if (new_txn == nullptr) {
            RecoverableError(Status::FailToStartTxn("System is checkpointing"));
        }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Fragment`

```
    physical_planner_ = std::make_unique<PhysicalPlanner>(this);
    fragment_builder_ = std::make_unique<FragmentBuilder>(this);
}
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `FragmentBuilder`

```
    physical_planner_ = std::make_unique<PhysicalPlanner>(this);
    fragment_builder_ = std::make_unique<FragmentBuilder>(this);
}
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `FragmentContext`

```
        notifier = std::make_unique<Notifier>();
        FragmentContext::BuildTask(this, nullptr, plan_fragment.get(), notifier.get());
        StopP...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `false`

```
        if (global_config_->RecordRunningQuery()) {
            bool add_record_flag = false;
            if (base_statement->type_ == StatementType::...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `fmt`

```
            if (add_record_flag) {
                LOG_DEBUG(fmt::format("Record running query: {}", base_statement->ToString()));
                ses...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `format`

```
            if (add_record_flag) {
                LOG_DEBUG(fmt::format("Record running query: {}", base_statement->ToString()));
                ses...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `fragment_builder`

```
import :physical_planner;
import :fragment_builder;
import :resource_manager;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `fragment_builder_`

```
    physical_planner_ = std::make_unique<PhysicalPlanner>(this);
    fragment_builder_ = std::make_unique<FragmentBuilder>(this);
}
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `from`

```
        if (remove_record_flag) {
            LOG_DEBUG(fmt::format("Remove the query string from running query container: {}", base_statement->ToStri...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## G

### `GetCpuResource`

```
    initialized_ = true;
    cpu_number_limit_ = resource_manager_ptr->GetCpuResource();
    memory_size_limit_ = resource_manager_ptr->GetMemoryResou...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GetMemoryResource`

```
    cpu_number_limit_ = resource_manager_ptr->GetCpuResource();
    memory_size_limit_ = resource_manager_ptr->GetMemoryResource();

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GetNewLogicalNodeId`

```

        current_max_node_id_ = bind_context->GetNewLogicalNodeId();
        logical_plans = logical_planner_->LogicalPlans();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GetNewTxn`

```
        // If txn has been rollbacked, do not rollback again here.
        NewTxn *new_txn = this->GetNewTxn();
        if (new_txn != nullptr) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GetProfile`

```
    }
    query_profiler_flag = catalog->GetProfile();

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GetResult`

```
        scheduler_->Schedule(plan_fragment.get(), base_statement);
        query_result.result_table_ = plan_fragment->GetResult();
        query_resu...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GetTxn`

```
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
        //                        session_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GetTxnState`

```
            StartProfile(QueryPhase::kRollback);
            TxnState txn_state = new_txn->GetTxnState();
            if (txn_state == TxnState::kRoll...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("QueryContext");
#endif
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `get`

```
    std::unique_ptr<ParserResult> parsed_result = std::make_unique<ParserResult>();
    parser_->Parse(query, parsed_result.get());

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `global_config_`

```

void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `global_config_ptr`

```

void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `global_resource_usage`

```
import parser_assert;
import global_resource_usage;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## H

### `HandleAdminStatement`

```
            const AdminStatement *admin_statement = static_cast<const AdminStatement *>(base_statement);
            return HandleAdminStatement(admin...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `has`

```

    StartProfile(QueryPhase::kParser);
    std::unique_ptr<ParserResult> parsed_result = std::make_unique<ParserResult>();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `here`

```

        // If txn has been rollbacked, do not rollback again here.
        NewTxn *new_txn = this->GetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
QueryContext::QueryContext(BaseSession *session) : session_ptr_(session) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("QueryContex...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Import`

```
            if (copy_statement->copy_from_) {
                // Import
                transaction_type = TransactionType::kImport;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("QueryContext");
#endif
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `IncreaseCommittedTxnCount`

```
    }
    session_ptr_->IncreaseCommittedTxnCount();
    session_ptr_->ResetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `IncreaseQueryCount`

```
    //    ProfilerStop();
    session_ptr_->IncreaseQueryCount();
    session_manager_->IncreaseQueryCount();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `IncreaseRollbackedTxnCount`

```
    }
    session_ptr_->IncreaseRollbackedTxnCount();
    session_ptr_->ResetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `InfinityContext`

```
    if (base_statement->Type() == StatementType::kAdmin) {
        if (InfinityContext::instance().IsAdminRole()) {
            const AdminStatement *...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `InfinityContextStarted`

```

            if (!InfinityContext::instance().InfinityContextStarted()) {
                query_result.result_table_ = nullptr;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `InfinityIsStarting`

```
                query_result.result_table_ = nullptr;
                query_result.status_ = Status::InfinityIsStarting();
                return quer...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Init`

```
QueryContext::~QueryContext() {
    UnInit();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Invalid`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->error_message_);
        return que...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `InvalidCommand`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->error_message_);
        return que...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `IsAdminRole`

```
    if (base_statement->Type() == StatementType::kAdmin) {
        if (InfinityContext::instance().IsAdminRole()) {
            const AdminStatement *...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `IsError`

```

    if (parsed_result->IsError()) {
        StopProfile(QueryPhase::kParser);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ifdef`

```
QueryContext::QueryContext(BaseSession *session) : session_ptr_(session) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("QueryContex...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `import`

```

import :query_context;
import :logical_planner;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `include`

```

#include <csignal>

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:query_context.impl;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `infinity_context`

```
import :resource_manager;
import :infinity_context;
import :session_manager;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:query_context.impl;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `initialized_`

```

    initialized_ = true;
    cpu_number_limit_ = resource_manager_ptr->GetCpuResource();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `instance`

```
    if (base_statement->Type() == StatementType::kAdmin) {
        if (InfinityContext::instance().IsAdminRole()) {
            const AdminStatement *...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `LOG_CRITICAL`

```
        printf("UnrecoverableException %s\n", e.what());
        LOG_CRITICAL(e.what());
        raise(SIGUSR1);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `LOG_DEBUG`

```
            if (add_record_flag) {
                LOG_DEBUG(fmt::format("Record running query: {}", base_statement->ToString()));
                ses...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `LOG_INFO`

```
        this->BeginTxn(base_statement);
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
  ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `LOG_WARN`

```
        StopProfile(QueryPhase::kLogicalPlan);
        //        LOG_WARN(fmt::format("Before optimizer cost: {}", profiler.ElapsedToString()));
     ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `LogicalNode`

```

    std::vector<std::shared_ptr<LogicalNode>> logical_plans{};
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `LogicalPlanner`

```
    parser_ = std::make_unique<SQLParser>();
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
    optimizer_ = std::make_unique<Optimize...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `LogicalPlans`

```
        current_max_node_id_ = bind_context->GetNewLogicalNodeId();
        logical_plans = logical_planner_->LogicalPlans();
        StopProfile(Quer...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `logical`

```
import :query_context;
import :logical_planner;
import :optimizer;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `logical_plan`

```
import :query_context;
import :logical_planner;
import :optimizer;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `logical_planner`

```
import :query_context;
import :logical_planner;
import :optimizer;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `logical_planner_`

```
    parser_ = std::make_unique<SQLParser>();
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
    optimizer_ = std::make_unique<Optimize...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `logical_plans`

```

    std::vector<std::shared_ptr<LogicalNode>> logical_plans{};
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## M

### `make_shared`

```
        if (query_profiler_ == nullptr) {
            query_profiler_ = std::make_shared<QueryProfiler>(query_profiler_flag);
        }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `make_unique`

```

    parser_ = std::make_unique<SQLParser>();
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `memory_size_limit_`

```
    cpu_number_limit_ = resource_manager_ptr->GetCpuResource();
    memory_size_limit_ = resource_manager_ptr->GetMemoryResource();

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `move`

```
                case AdminStmtType::kListNodes:
                case AdminStmtType::kRemoveNode:
                case AdminStmtType::kSetRole: {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## N

### `NewCatalog`

```
    bool query_profiler_flag = false;
    NewCatalog *catalog = InfinityContext::instance().storage()->new_catalog();
    if (catalog == nullptr) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `NewTxn`

```
        // If txn has been rollbacked, do not rollback again here.
        NewTxn *new_txn = this->GetNewTxn();
        if (new_txn != nullptr) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Not`

```
    std::shared_ptr<PlanFragment> plan_fragment{};
    std::unique_ptr<Notifier> notifier{};

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Notifier`

```
    std::shared_ptr<PlanFragment> plan_fragment{};
    std::unique_ptr<Notifier> notifier{};

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `new`

```
import :txn_state;
import :new_txn;
import :new_catalog;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `new_catalog`

```
import :new_txn;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn;
import :new_catalog;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :admin_executor;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `notifier`

```
    std::shared_ptr<PlanFragment> plan_fragment{};
    std::unique_ptr<Notifier> notifier{};

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `now`

```
        StartProfile(QueryPhase::kPipelineBuild);
        // Fragment Builder, only for test now.
        {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `nullptr`

```
        QueryResult query_result;
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->e...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## O

### `Only`

```
    if (parsed_result->statements_ptr_->size() != 1) {
        UnrecoverableError("Only support single statement.");
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Optimizer`

```
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
    optimizer_ = std::make_unique<Optimizer>(this);
    physical_planner_ = std::make_u...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `only`

```
        StartProfile(QueryPhase::kPipelineBuild);
        // Fragment Builder, only for test now.
        {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `operation`

```
                    SnapshotScope snapshot_scope = snapshot_cmd->scope();
                    switch (snapshot_cmd->operation()) {
                   ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `operator_type`

```
        query_result.result_table_ = plan_fragment->GetResult();
        query_result.root_operator_type_ = logical_plans.back()->operator_type();
   ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `optimize`

```
import :logical_planner;
import :optimizer;
import :physical_planner;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `optimized`

```

        // Build unoptimized logical plan for each SQL base_statement.
        StartProfile(QueryPhase::kLogicalPlan);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `optimizer`

```
import :logical_planner;
import :optimizer;
import :physical_planner;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `optimizer_`

```
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
    optimizer_ = std::make_unique<Optimizer>(this);
    physical_planner_ = std::make_u...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## P

### `Parse`

```

    parser_ = std::make_unique<SQLParser>();
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ParserException`

```

    } catch (ParserException &e) {

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ParserResult`

```
    StartProfile(QueryPhase::kParser);
    std::unique_ptr<ParserResult> parsed_result = std::make_unique<ParserResult>();
    parser_->Parse(query, p...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `PersistenceManager`

```
                        SessionManager *session_manager,
                        PersistenceManager *persistence_manager) {
    global_config_ = globa...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `PhysicalOperator`

```
    std::vector<std::shared_ptr<LogicalNode>> logical_plans{};
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
    std::shared_pt...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `PhysicalPlanner`

```
    optimizer_ = std::make_unique<Optimizer>(this);
    physical_planner_ = std::make_unique<PhysicalPlanner>(this);
    fragment_builder_ = std::make...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `PlanFragment`

```
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
    std::shared_ptr<PlanFragment> plan_fragment{};
    std::unique_ptr<Notifier> ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ProfilerStart`

```
    query_id_ = session_ptr_->query_count();
    //    ProfilerStart("Query");
    //    BaseProfiler profiler;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ProfilerStop`

```

    //    ProfilerStop();
    session_ptr_->IncreaseQueryCount();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `parsed_result`

```
    StartProfile(QueryPhase::kParser);
    std::unique_ptr<ParserResult> parsed_result = std::make_unique<ParserResult>();
    parser_->Parse(query, p...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `parser_`

```
import base_statement;
import parser_result;
import sql_parser;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `parser_assert`

```
import show_statement;
import parser_assert;
import global_resource_usage;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `parser_result`

```
import base_statement;
import parser_result;
import sql_parser;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `persistence_manager`

```
                        SessionManager *session_manager,
                        PersistenceManager *persistence_manager) {
    global_config_ = globa...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `persistence_manager_`

```
    session_manager_ = session_manager;
    persistence_manager_ = persistence_manager;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `phase`

```

void QueryContext::StartProfile(QueryPhase phase) {
    if (query_profiler_) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `physical`

```
import :optimizer;
import :physical_planner;
import :fragment_builder;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `physical_plan`

```
import :optimizer;
import :physical_planner;
import :fragment_builder;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `physical_plan_ptrs`

```
        {
            std::vector<PhysicalOperator *> physical_plan_ptrs;
            for (auto &physical_plan : physical_plans) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `physical_planner`

```
import :optimizer;
import :physical_planner;
import :fragment_builder;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `physical_planner_`

```
    optimizer_ = std::make_unique<Optimizer>(this);
    physical_planner_ = std::make_unique<PhysicalPlanner>(this);
    fragment_builder_ = std::make...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `physical_plans`

```
    std::vector<std::shared_ptr<LogicalNode>> logical_plans{};
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
    std::shared_pt...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `pipeline`

```
        StopProfile(QueryPhase::kPhysicalPlan);
        //        LOG_WARN(fmt::format("Before pipeline cost: {}", profiler.ElapsedToString()));
     ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `plan`

```
import :query_context;
import :logical_planner;
import :optimizer;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `plan_fragment`

```
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
    std::shared_ptr<PlanFragment> plan_fragment{};
    std::unique_ptr<Notifier> ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `printf`

```
    } catch (UnrecoverableException &e) {
        printf("UnrecoverableException %s\n", e.what());
        LOG_CRITICAL(e.what());
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `profiler`

```
    //    ProfilerStart("Query");
    //    BaseProfiler profiler;
    //    profiler.Begin();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `push_back`

```
            auto physical_plan = physical_planner_->BuildPhysicalOperator(logical_plan);
            physical_plans.push_back(std::move(physical_plan)...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## Q

### `Query`

```

QueryContext::QueryContext(BaseSession *session) : session_ptr_(session) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `QueryContext`

```

QueryContext::QueryContext(BaseSession *session) : session_ptr_(session) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `QueryPhase`

```

    StartProfile(QueryPhase::kParser);
    std::unique_ptr<ParserResult> parsed_result = std::make_unique<ParserResult>();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `QueryProfiler`

```
QueryResult QueryContext::Query(const std::string &query) {
    CreateQueryProfiler();

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `QueryResult`

```

QueryResult QueryContext::Query(const std::string &query) {
    CreateQueryProfiler();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `QueryStatement`

```

    QueryResult query_result = QueryStatement(base_statement);

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `QueryStatementInternal`

```
    do {
        query_result = QueryStatementInternal(base_statement);
    } while (!query_result.status_.ok() && query_result.status_.code_ == Error...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `query`

```

module infinity_core:query_context.impl;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `query_context`

```

module infinity_core:query_context.impl;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `query_count`

```

    query_id_ = session_ptr_->query_count();
    //    ProfilerStart("Query");
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `query_id_`

```

    query_id_ = session_ptr_->query_count();
    //    ProfilerStart("Query");
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `query_profiler_`

```
void QueryContext::CreateQueryProfiler() {
    bool query_profiler_flag = false;
    NewCatalog *catalog = InfinityContext::instance().storage()->new_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `query_profiler_flag`

```
void QueryContext::CreateQueryProfiler() {
    bool query_profiler_flag = false;
    NewCatalog *catalog = InfinityContext::instance().storage()->new_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `query_result`

```
        StopProfile(QueryPhase::kParser);
        QueryResult query_result;
        query_result.result_table_ = nullptr;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## R

### `Record`

```

        if (global_config_->RecordRunningQuery()) {
            bool add_record_flag = false;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `RecordQueryProfiler`

```
        //                        base_statement->ToString()));
        RecordQueryProfiler(base_statement->type_);

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `RecordRunningQuery`

```

        if (global_config_->RecordRunningQuery()) {
            bool add_record_flag = false;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `RecoverableError`

```
        if (!status.ok()) {
            RecoverableError(status);
        }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `RecoverableException`

```

    } catch (RecoverableException &e) {

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Remove`

```
                case AdminStmtType::kListNodes:
                case AdminStmtType::kRemoveNode:
                case AdminStmtType::kSetRole: {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `RemoveQueryRecord`

```
            LOG_DEBUG(fmt::format("Remove the query string from running query container: {}", base_statement->ToString()));
            session_manage...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ResetNewTxn`

```
    if (auto status = storage_->new_txn_manager()->CommitTxn(new_txn, &commit_ts); !status.ok()) {
        session_ptr_->ResetNewTxn();
        Recove...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ResourceManager`

```
                        Storage *storage_ptr,
                        ResourceManager *resource_manager_ptr,
                        SessionManager *s...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `RollBackTxn`

```
    auto *new_txn = session_ptr_->GetNewTxn();
    if (auto status = storage_->new_txn_manager()->RollBackTxn(new_txn); !status.ok()) {
        sessio...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `RollbackTxn`

```
            if (txn_state == TxnState::kRollbacking or txn_state == TxnState::kStarted) {
                this->RollbackTxn();
            }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `raise`

```
        LOG_CRITICAL(e.what());
        raise(SIGUSR1);
        //        throw e;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `remove_record_flag`

```
    if (global_config_->RecordRunningQuery()) {
        bool remove_record_flag = false;
        if (base_statement->type_ == StatementType::kShow) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `resource_manager`

```
import :fragment_builder;
import :resource_manager;
import :infinity_context;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `resource_manager_`

```
                        Storage *storage_ptr,
                        ResourceManager *resource_manager_ptr,
                        SessionManager *s...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `resource_manager_ptr`

```
                        Storage *storage_ptr,
                        ResourceManager *resource_manager_ptr,
                        SessionManager *s...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `result_table_`

```
        QueryResult query_result;
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->e...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `return`

```
        query_result.status_ = Status::InvalidCommand(parsed_result->error_message_);
        return query_result;
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `rollback`

```

        // If txn has been rollbacked, do not rollback again here.
        NewTxn *new_txn = this->GetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `rollbacked`

```

        // If txn has been rollbacked, do not rollback again here.
        NewTxn *new_txn = this->GetNewTxn();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `root_operator_type_`

```
        query_result.result_table_ = plan_fragment->GetResult();
        query_result.root_operator_type_ = logical_plans.back()->operator_type();
   ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `rule`

```
        //        LOG_WARN(fmt::format("Before optimizer cost: {}", profiler.ElapsedToString()));
        // Apply optimized rule to the logical plan
...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `running`

```
            if (add_record_flag) {
                LOG_DEBUG(fmt::format("Record running query: {}", base_statement->ToString()));
                ses...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## S

### `SIGUSR1`

```
        LOG_CRITICAL(e.what());
        raise(SIGUSR1);
        //        throw e;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `SQL`

```

    parser_ = std::make_unique<SQLParser>();
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `SQLParser`

```

    parser_ = std::make_unique<SQLParser>();
    logical_planner_ = std::make_unique<LogicalPlanner>(this);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Schedule`

```
void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `SessionManager`

```
                        ResourceManager *resource_manager_ptr,
                        SessionManager *session_manager,
                        Persis...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `SetNewTxn`

```

    session_ptr_->SetNewTxn(new_txn);
}
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ShowStatement`

```
            if (base_statement->type_ == StatementType::kShow) {
                const ShowStatement *show_statement = static_cast<const ShowStatement...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ShowStmtType`

```
                const ShowStatement *show_statement = static_cast<const ShowStatement *>(base_statement);
                ShowStmtType show_type = sho...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `SnapshotCmd`

```
                case CommandType::kSnapshot: {
                    SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_statement->command_i...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `SnapshotOp`

```
                    switch (snapshot_cmd->operation()) {
                        case SnapshotOp::kDrop:
                        case SnapshotOp::kCre...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `SnapshotScope`

```
                    SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_statement->command_info_.get());
                    SnapshotScope ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `StartPhase`

```
    if (query_profiler_) {
        query_profiler_->StartPhase(phase);
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `StartProfile`

```

    StartProfile(QueryPhase::kParser);
    std::unique_ptr<ParserResult> parsed_result = std::make_unique<ParserResult>();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `StatementType`

```

    if (base_statement->Type() == StatementType::kAdmin) {
        if (InfinityContext::instance().IsAdminRole()) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `StatementType2Str`

```
                                                 query_id_,
                                                 StatementType2Str(base_statement->type_),...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Status`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->error_message_);
        return que...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Stop`

```
    if (parsed_result->IsError()) {
        StopProfile(QueryPhase::kParser);
        QueryResult query_result;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `StopPhase`

```
    if (query_profiler_) {
        query_profiler_->StopPhase(phase);
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `StopProfile`

```
    if (parsed_result->IsError()) {
        StopProfile(QueryPhase::kParser);
        QueryResult query_result;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Storage`

```
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
                        ResourceManager *resource_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `System`

```
        if (new_txn == nullptr) {
            RecoverableError(Status::FailToStartTxn("System is checkpointing"));
        }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `scheduler_`

```
void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `scheduler_ptr`

```
void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `scope`

```
                    SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_statement->command_info_.get());
                    SnapshotScope ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `server_role`

```
                    ToLower(var_name);
                    if (var_name == "server_role") {
                        return HandleAdminStatement(admin_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `session`

```
import :infinity_context;
import :session_manager;
import :txn_state;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `session_id`

```
                LOG_DEBUG(fmt::format("Record running query: {}", base_statement->ToString()));
                session_manager_->AddQueryRecord(sessi...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `session_manager`

```
import :infinity_context;
import :session_manager;
import :txn_state;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `session_manager_`

```
    resource_manager_ = resource_manager_ptr;
    session_manager_ = session_manager;
    persistence_manager_ = persistence_manager;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `session_ptr_`

```

QueryContext::QueryContext(BaseSession *session) : session_ptr_(session) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `shared_ptr`

```

    std::vector<std::shared_ptr<LogicalNode>> logical_plans{};
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `show_statement`

```
import admin_statement;
import show_statement;
import parser_assert;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `show_type`

```
                const ShowStatement *show_statement = static_cast<const ShowStatement *>(base_statement);
                ShowStmtType show_type = sho...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `show_type_`

```
                const ShowStatement *show_statement = static_cast<const ShowStatement *>(base_statement);
                ShowStmtType show_type = sho...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `single`

```
    if (parsed_result->statements_ptr_->size() != 1) {
        UnrecoverableError("Only support single statement.");
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `size`

```
    cpu_number_limit_ = resource_manager_ptr->GetCpuResource();
    memory_size_limit_ = resource_manager_ptr->GetMemoryResource();

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `snapshot`

```
                case CommandType::kSnapshot: {
                    SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_statement->command_i...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `snapshot_cmd`

```
                case CommandType::kSnapshot: {
                    SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_statement->command_i...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `snapshot_scope`

```
                    SnapshotCmd *snapshot_cmd = static_cast<SnapshotCmd *>(command_statement->command_info_.get());
                    SnapshotScope ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `sql_parser`

```
import parser_result;
import sql_parser;
import admin_statement;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `statement`

```

import base_statement;
import parser_result;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `statements_ptr_`

```

    if (parsed_result->statements_ptr_->size() != 1) {
        UnrecoverableError("Only support single statement.");
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `static_cast`

```
        if (InfinityContext::instance().IsAdminRole()) {
            const AdminStatement *admin_statement = static_cast<const AdminStatement *>(base_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `status`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->error_message_);
        return que...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `status_`

```
        query_result.result_table_ = nullptr;
        query_result.status_ = Status::InvalidCommand(parsed_result->error_message_);
        return que...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `storage`

```
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
                        ResourceManager *resource_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `storage_`

```
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
                        ResourceManager *resource_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `storage_ptr`

```
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
                        ResourceManager *resource_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `string`

```

QueryResult QueryContext::Query(const std::string &query) {
    CreateQueryProfiler();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `support`

```
    if (parsed_result->statements_ptr_->size() != 1) {
        UnrecoverableError("Only support single statement.");
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `switch`

```

            switch (admin_statement->admin_type_) {
                case AdminStmtType::kShowVariable: {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## T

### `TaskScheduler`

```
void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
                        Storage *storage_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ToLower`

```
                    std::string var_name = admin_statement->variable_name_.value();
                    ToLower(var_name);
                    if (var...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `ToString`

```
            if (add_record_flag) {
                LOG_DEBUG(fmt::format("Record running query: {}", base_statement->ToString()));
                ses...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `TransactionType`

```
    std::shared_ptr<NewTxn> new_txn{};
    TransactionType transaction_type = TransactionType::kInvalid;
    switch (base_statement->type_) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `TxnID`

```
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
        //                        session_...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `TxnState`

```
            StartProfile(QueryPhase::kRollback);
            TxnState txn_state = new_txn->GetTxnState();
            if (txn_state == TxnState::kRoll...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `TxnTimeStamp`

```

TxnTimeStamp QueryContext::CommitTxn() {
    TxnTimeStamp commit_ts = 0;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Type`

```

    if (base_statement->Type() == StatementType::kAdmin) {
        if (InfinityContext::instance().IsAdminRole()) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `test`

```
        StartProfile(QueryPhase::kPipelineBuild);
        // Fragment Builder, only for test now.
        {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `throw`

```
        raise(SIGUSR1);
        //        throw e;
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `transaction`

```
        this->BeginTxn(base_statement);
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
  ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `transaction_type`

```
    std::shared_ptr<NewTxn> new_txn{};
    TransactionType transaction_type = TransactionType::kInvalid;
    switch (base_statement->type_) {
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `true`

```

    initialized_ = true;
    cpu_number_limit_ = resource_manager_ptr->GetCpuResource();
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `try`

```
    //    profiler.Begin();
    try {

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `txn`

```
import :session_manager;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `txn_id`

```
        this->BeginTxn(base_statement);
        //        LOG_INFO(fmt::format("created transaction, txn_id: {}, begin_ts: {}, base_statement: {}",
  ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :admin_executor;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `txn_state`

```
import :session_manager;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `txn_text`

```
    auto *txn_manager = storage_->new_txn_manager();
    auto txn_text = std::make_unique<std::string>(base_statement ? base_statement->ToString() : "...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `type`

```
            const AdminStatement *admin_statement = static_cast<const AdminStatement *>(base_statement);
            if (admin_statement->admin_type_ ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `type_`

```
            const AdminStatement *admin_statement = static_cast<const AdminStatement *>(base_statement);
            if (admin_statement->admin_type_ ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## U

### `UnInit`

```
QueryContext::~QueryContext() {
    UnInit();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Unknown`

```
                default: {
                    UnrecoverableError("Unknown DDL type");
                }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (parsed_result->statements_ptr_->size() != 1) {
        UnrecoverableError("Only support single statement.");
    }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `UnrecoverableException`

```

    } catch (UnrecoverableException &e) {
        printf("UnrecoverableException %s\n", e.what());
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `Unsupported`

```
        case StatementType::kExecute: {
            UnrecoverableError("Unsupported statement type");
        }
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `unique_ptr`

```
    StartProfile(QueryPhase::kParser);
    std::unique_ptr<ParserResult> parsed_result = std::make_unique<ParserResult>();
    parser_->Parse(query, p...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `unoptimized`

```

        // Build unoptimized logical plan for each SQL base_statement.
        StartProfile(QueryPhase::kLogicalPlan);
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `utility`

```
import :admin_executor;
import :utility;

```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `value`

```
                case AdminStmtType::kShowVariable: {
                    std::string var_name = admin_statement->variable_name_.value();
             ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `var_name`

```
                case AdminStmtType::kShowVariable: {
                    std::string var_name = admin_statement->variable_name_.value();
             ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `variable_name_`

```
                case AdminStmtType::kShowVariable: {
                    std::string var_name = admin_statement->variable_name_.value();
             ...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `vector`

```

    std::vector<std::shared_ptr<LogicalNode>> logical_plans{};
    std::vector<std::unique_ptr<PhysicalOperator>> physical_plans{};
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `void`

```

void QueryContext::Init(Config *global_config_ptr,
                        TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `what`

```
        query_result.result_table_ = nullptr;
        query_result.status_.Init(e.ErrorCode(), e.what());

```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `while`

```
        query_result = QueryStatementInternal(base_statement);
    } while (!query_result.status_.ok() && query_result.status_.code_ == ErrorCode::kTx...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_context_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
