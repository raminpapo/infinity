# Keywords Index: query_context.cppm

**Source:** `src/main/query_context.cppm`
**Total Keywords:** 190

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `AdminStatement`

```
private:
    QueryResult HandleAdminStatement(const AdminStatement *admin_statement);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_cppm_docs.md)

### `admin_statement`

```
import base_statement;
import admin_statement;
import sql_parser;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `BaseSession`

```
public:
    explicit QueryContext(BaseSession *session);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `BaseStatement`

```

    QueryResult QueryStatement(const BaseStatement *statement);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `BeginTxn`

```

    void BeginTxn(const BaseStatement *statement);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `base_statement`

```

import base_statement;
import admin_statement;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `bool`

```
    inline void set_explain_analyze() { explain_analyze_ = true; }
    [[nodiscard]] inline bool explain_analyze() const { return explain_analyze_; }

```

[↑ Back to docs](query_context_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `CommitTxn`

```

    TxnTimeStamp CommitTxn();

```

[↑ Back to docs](query_context_cppm_docs.md)

### `Config`

```

    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `CreateQueryProfiler`

```

    void CreateQueryProfiler();

```

[↑ Back to docs](query_context_cppm_docs.md)

### `catalog_version_`

```

    u64 catalog_version_{};

```

[↑ Back to docs](query_context_cppm_docs.md)

### `class`

```
namespace infinity {
enum class QueryPhase : i8;
class TaskProfiler;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `config`

```
import :session;
import :config;
import :storage;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `const`

```

    QueryResult Query(const std::string &query);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `cpu_number_limit`

```

    [[nodiscard]] inline u64 cpu_number_limit() const { return cpu_number_limit_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `cpu_number_limit_`

```

    [[nodiscard]] inline u64 cpu_number_limit() const { return cpu_number_limit_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `current_database`

```

    [[nodiscard]] inline const std::string &schema_name() const { return session_ptr_->current_database(); }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `current_max_node_id_`

```

    [[nodiscard]] inline u64 max_node_id() const { return current_max_node_id_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `current_schema`

```

    inline void set_current_schema(const std::string &current_schema) { session_ptr_->set_current_schema(current_schema); }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `current_session`

```

    [[nodiscard]] BaseSession *current_session() const { return session_ptr_; }

```

[↑ Back to docs](query_context_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_context_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `enum`

```
namespace infinity {
enum class QueryPhase : i8;
class TaskProfiler;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `explain_analyze`

```

    inline void set_explain_analyze() { explain_analyze_ = true; }
    [[nodiscard]] inline bool explain_analyze() const { return explain_analyze_; }
```

[↑ Back to docs](query_context_cppm_docs.md)

### `explain_analyze_`

```

    inline void set_explain_analyze() { explain_analyze_ = true; }
    [[nodiscard]] inline bool explain_analyze() const { return explain_analyze_; }
```

[↑ Back to docs](query_context_cppm_docs.md)

### `explicit`

```
public:
    explicit QueryContext(BaseSession *session);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `export`

```

export module infinity_core:query_context;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)


## F

### `Flush`

```

    void FlushProfiler(TaskProfiler &&profiler) {
        if (query_profiler_) {
```

[↑ Back to docs](query_context_cppm_docs.md)

### `FlushProfiler`

```

    void FlushProfiler(TaskProfiler &&profiler) {
        if (query_profiler_) {
```

[↑ Back to docs](query_context_cppm_docs.md)

### `FragmentBuilder`

```
class PhysicalPlanner;
export class FragmentBuilder;
class TaskScheduler;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `false`

```
    inline void UnInit() {
        initialized_ = false;
        session_ptr_ = nullptr;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `fragment_builder`

```
    [[nodiscard]] inline PhysicalPlanner *physical_planner() const { return physical_planner_.get(); }
    [[nodiscard]] inline FragmentBuilder *fragm...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `fragment_builder_`

```
    [[nodiscard]] inline PhysicalPlanner *physical_planner() const { return physical_planner_.get(); }
    [[nodiscard]] inline FragmentBuilder *fragm...
```

[↑ Back to docs](query_context_cppm_docs.md)


## G

### `GetNewTxn`

```

    [[nodiscard]] NewTxn *GetNewTxn() const;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `GetNextNodeID`

```

    inline u64 GetNextNodeID() { return ++current_max_node_id_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline SQLParser *parser() const { return parser_.get(); }
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { retur...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `global_config`

```

    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `global_config_`

```

    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `global_config_ptr`

```

    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_cppm_docs.md)


## H

### `HandleAdminStatement`

```
private:
    QueryResult HandleAdminStatement(const AdminStatement *admin_statement);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `Init`

```

    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `import`

```

import :session;
import :config;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `infinity`

```

export module infinity_core:query_context;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:query_context;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `information`

```

    // User / Tenant information
    std::string tenant_name_;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `initialized_`

```
    inline void UnInit() {
        initialized_ = false;
        session_ptr_ = nullptr;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `inline`

```

    inline void UnInit() {
        initialized_ = false;
```

[↑ Back to docs](query_context_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_cppm_docs.md)

### `LogicalPlanner`

```

class LogicalPlanner;
class PhysicalPlanner;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_context_cppm_docs.md)

### `logical_planner`

```
    [[nodiscard]] inline SQLParser *parser() const { return parser_.get(); }
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { return...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `logical_planner_`

```
    [[nodiscard]] inline SQLParser *parser() const { return parser_.get(); }
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { return...
```

[↑ Back to docs](query_context_cppm_docs.md)


## M

### `max_node_id`

```

    [[nodiscard]] inline u64 max_node_id() const { return current_max_node_id_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `memory_size_limit`

```

    [[nodiscard]] inline u64 memory_size_limit() const { return memory_size_limit_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `memory_size_limit_`

```

    [[nodiscard]] inline u64 memory_size_limit() const { return memory_size_limit_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `move`

```
        if (query_profiler_) {
            query_profiler_->Flush(std::move(profiler));
        }
```

[↑ Back to docs](query_context_cppm_docs.md)


## N

### `NewTxn`

```

class NewTxn;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `namespace`

```

namespace infinity {
enum class QueryPhase : i8;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `node_id`

```

    [[nodiscard]] inline u64 max_node_id() const { return current_max_node_id_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline const std::string &schema_name() const { return session_ptr_->current_database(); }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `nullptr`

```
        initialized_ = false;
        session_ptr_ = nullptr;
        global_config_ = nullptr;
```

[↑ Back to docs](query_context_cppm_docs.md)


## O

### `Optimizer`

```
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { return logical_planner_.get(); }
    [[nodiscard]] inline Optimizer *optimizer() co...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `optimizer`

```
import :profiler;
import :optimizer;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `optimizer_`

```
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { return logical_planner_.get(); }
    [[nodiscard]] inline Optimizer *optimizer() co...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_cppm_docs.md)


## P

### `Parser`

```

    [[nodiscard]] inline SQLParser *parser() const { return parser_.get(); }
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { retur...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `PersistenceManager`

```
              SessionManager *session_manager,
              PersistenceManager *persistence_manager);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `PhysicalPlanner`

```
class LogicalPlanner;
class PhysicalPlanner;
export class FragmentBuilder;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `parser`

```
import admin_statement;
import sql_parser;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `parser_`

```

    [[nodiscard]] inline SQLParser *parser() const { return parser_.get(); }
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { retur...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `persistence_manager`

```
              SessionManager *session_manager,
              PersistenceManager *persistence_manager);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `persistence_manager_`

```
        resource_manager_ = nullptr;
        persistence_manager_ = nullptr;
    }
```

[↑ Back to docs](query_context_cppm_docs.md)

### `phase`

```
    void RecordQueryProfiler(const StatementType &type);
    void StartProfile(QueryPhase phase);
    void StopProfile(QueryPhase phase);
```

[↑ Back to docs](query_context_cppm_docs.md)

### `physical_planner`

```
    [[nodiscard]] inline Optimizer *optimizer() const { return optimizer_.get(); }
    [[nodiscard]] inline PhysicalPlanner *physical_planner() const ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `physical_planner_`

```
    [[nodiscard]] inline Optimizer *optimizer() const { return optimizer_.get(); }
    [[nodiscard]] inline PhysicalPlanner *physical_planner() const ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `private`

```

private:
    QueryResult HandleAdminStatement(const AdminStatement *admin_statement);
```

[↑ Back to docs](query_context_cppm_docs.md)

### `profiler`

```
import :query_result;
import :profiler;
import :optimizer;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `public`

```

public:
    explicit QueryContext(BaseSession *session);
```

[↑ Back to docs](query_context_cppm_docs.md)


## Q

### `Query`

```
namespace infinity {
enum class QueryPhase : i8;
class TaskProfiler;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `QueryContext`

```

export class QueryContext {

```

[↑ Back to docs](query_context_cppm_docs.md)

### `QueryPhase`

```
namespace infinity {
enum class QueryPhase : i8;
class TaskProfiler;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `QueryProfiler`

```
    [[nodiscard]] inline FragmentBuilder *fragment_builder() const { return fragment_builder_.get(); }
    [[nodiscard]] inline QueryProfiler *query_p...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `QueryResult`

```

    QueryResult Query(const std::string &query);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `QueryStatement`

```

    QueryResult QueryStatement(const BaseStatement *statement);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `QueryStatementInternal`

```

    QueryResult QueryStatementInternal(const BaseStatement *statement);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `query`

```

export module infinity_core:query_context;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `query_context`

```

export module infinity_core:query_context;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `query_id`

```

    [[nodiscard]] inline u64 query_id() const { return query_id_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `query_id_`

```

    [[nodiscard]] inline u64 query_id() const { return query_id_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `query_profiler`

```
    [[nodiscard]] inline FragmentBuilder *fragment_builder() const { return fragment_builder_.get(); }
    [[nodiscard]] inline QueryProfiler *query_p...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `query_profiler_`

```
    [[nodiscard]] inline FragmentBuilder *fragment_builder() const { return fragment_builder_.get(); }
    [[nodiscard]] inline QueryProfiler *query_p...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `query_result`

```
import :storage;
import :query_result;
import :profiler;
```

[↑ Back to docs](query_context_cppm_docs.md)


## R

### `RecordQueryProfiler`

```
private:
    void RecordQueryProfiler(const StatementType &type);
    void StartProfile(QueryPhase phase);
```

[↑ Back to docs](query_context_cppm_docs.md)

### `ResourceManager`

```
class SessionManager;
class ResourceManager;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `RollbackTxn`

```

    void RollbackTxn();

```

[↑ Back to docs](query_context_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `resource_manager`

```
              Storage *storage_ptr,
              ResourceManager *resource_manager_ptr,
              SessionManager *session_manager,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `resource_manager_`

```
              Storage *storage_ptr,
              ResourceManager *resource_manager_ptr,
              SessionManager *session_manager,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `resource_manager_ptr`

```
              Storage *storage_ptr,
              ResourceManager *resource_manager_ptr,
              SessionManager *session_manager,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline const std::string &schema_name() const { return session_ptr_->current_database(); }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_context_cppm_docs.md)


## S

### `SQLParser`

```

    [[nodiscard]] inline SQLParser *parser() const { return parser_.get(); }
    [[nodiscard]] inline LogicalPlanner *logical_planner() const { retur...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `SessionManager`

```
class TaskProfiler;
class SessionManager;
class ResourceManager;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `StartProfile`

```
    void RecordQueryProfiler(const StatementType &type);
    void StartProfile(QueryPhase phase);
    void StopProfile(QueryPhase phase);
```

[↑ Back to docs](query_context_cppm_docs.md)

### `StatementType`

```
private:
    void RecordQueryProfiler(const StatementType &type);
    void StartProfile(QueryPhase phase);
```

[↑ Back to docs](query_context_cppm_docs.md)

### `StopProfile`

```
    void StartProfile(QueryPhase phase);
    void StopProfile(QueryPhase phase);
    void StopProfile();
```

[↑ Back to docs](query_context_cppm_docs.md)

### `Storage`

```
              TaskScheduler *scheduler_ptr,
              Storage *storage_ptr,
              ResourceManager *resource_manager_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `scheduler`

```
    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
              Storage *storage_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `scheduler_`

```
    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
              Storage *storage_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `scheduler_ptr`

```
    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
              Storage *storage_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `schema_name`

```

    [[nodiscard]] inline const std::string &schema_name() const { return session_ptr_->current_database(); }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `session`

```

import :session;
import :config;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `session_manager`

```
              ResourceManager *resource_manager_ptr,
              SessionManager *session_manager,
              PersistenceManager *persistence_mana...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `session_manager_`

```

    [[nodiscard]] inline SessionManager *session_manager() { return session_manager_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `session_ptr_`

```
        initialized_ = false;
        session_ptr_ = nullptr;
        global_config_ = nullptr;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `set_current_schema`

```

    inline void set_current_schema(const std::string &current_schema) { session_ptr_->set_current_schema(current_schema); }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `set_explain_analyze`

```

    inline void set_explain_analyze() { explain_analyze_ = true; }
    [[nodiscard]] inline bool explain_analyze() const { return explain_analyze_; }
```

[↑ Back to docs](query_context_cppm_docs.md)

### `set_max_node_id`

```

    inline void set_max_node_id(u64 node_id) { current_max_node_id_ = node_id; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<QueryProfiler> query_profiler_{};
    bool explain_analyze_{};
```

[↑ Back to docs](query_context_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `sql_parser`

```
import admin_statement;
import sql_parser;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `statement`

```

import base_statement;
import admin_statement;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `std`

```

    QueryResult Query(const std::string &query);

```

[↑ Back to docs](query_context_cppm_docs.md)

### `storage`

```
import :config;
import :storage;
import :query_result;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `storage_`

```
              TaskScheduler *scheduler_ptr,
              Storage *storage_ptr,
              ResourceManager *resource_manager_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `storage_ptr`

```
              TaskScheduler *scheduler_ptr,
              Storage *storage_ptr,
              ResourceManager *resource_manager_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `string`

```

    QueryResult Query(const std::string &query);

```

[↑ Back to docs](query_context_cppm_docs.md)


## T

### `TaskProfiler`

```
enum class QueryPhase : i8;
class TaskProfiler;
class SessionManager;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `TaskScheduler`

```
export class FragmentBuilder;
class TaskScheduler;

```

[↑ Back to docs](query_context_cppm_docs.md)

### `Tenant`

```

    // User / Tenant information
    std::string tenant_name_;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp CommitTxn();

```

[↑ Back to docs](query_context_cppm_docs.md)

### `tenant_id_`

```
    u64 query_id_{0};
    u64 tenant_id_{0};
    u64 user_id_{0};
```

[↑ Back to docs](query_context_cppm_docs.md)

### `tenant_name_`

```
    // User / Tenant information
    std::string tenant_name_;
    std::string user_name_;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `true`

```

    inline void set_explain_analyze() { explain_analyze_ = true; }
    [[nodiscard]] inline bool explain_analyze() const { return explain_analyze_; }
```

[↑ Back to docs](query_context_cppm_docs.md)

### `type`

```
private:
    void RecordQueryProfiler(const StatementType &type);
    void StartProfile(QueryPhase phase);
```

[↑ Back to docs](query_context_cppm_docs.md)


## U

### `UnInit`

```

    inline void UnInit() {
        initialized_ = false;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `User`

```

    // User / Tenant information
    std::string tenant_name_;
```

[↑ Back to docs](query_context_cppm_docs.md)

### `u64`

```

    [[nodiscard]] inline u64 cpu_number_limit() const { return cpu_number_limit_; }

```

[↑ Back to docs](query_context_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_cppm_docs.md)

### `unique_ptr`

```
    // Parser
    std::unique_ptr<SQLParser> parser_{};
    std::unique_ptr<LogicalPlanner> logical_planner_{};
```

[↑ Back to docs](query_context_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `user_id_`

```
    u64 tenant_id_{0};
    u64 user_id_{0};
    u64 current_max_node_id_{0};
```

[↑ Back to docs](query_context_cppm_docs.md)

### `user_name_`

```
    std::string tenant_name_;
    std::string user_name_;

```

[↑ Back to docs](query_context_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_context_cppm_docs.md)

### `void`

```

    void Init(Config *global_config_ptr,
              TaskScheduler *scheduler_ptr,
```

[↑ Back to docs](query_context_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_context_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_context_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_context_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_context_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
