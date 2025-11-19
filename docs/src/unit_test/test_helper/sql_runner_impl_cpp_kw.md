# Keywords Index: sql_runner_impl.cpp

**Source:** `src/unit_test/test_helper/sql_runner_impl.cpp`
**Total Keywords:** 185

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Apply`

```

    // Apply optimized rule to the logical plan
    query_context_ptr->optimizer()->optimize(logical_plan, statement->Type());
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `auto`

```
    // Fragment Builder, only for test now. plan fragment is same as pipeline.
    auto plan_fragment = query_context_ptr->fragment_builder()->BuildFr...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `BaseStatement`

```
    //    FragmentBuilder fragment_builder(query_context_ptr.get());
    BaseStatement *statement = (*parsed_result->statements_ptr_)[0];

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `BeginTxn`

```

    query_context_ptr->BeginTxn(statement);

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `BindContext`

```

    std::shared_ptr<BindContext> bind_context;
    query_context_ptr->logical_planner()->Build(statement, bind_context);
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Build`

```
    //    PhysicalPlanner physical_planner(query_context_ptr.get());
    //    FragmentBuilder fragment_builder(query_context_ptr.get());
    BaseStat...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `BuildFragment`

```
    // Fragment Builder, only for test now. plan fragment is same as pipeline.
    auto plan_fragment = query_context_ptr->fragment_builder()->BuildFr...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `BuildPhysicalOperator`

```
    // Build physical plan
    std::shared_ptr<PhysicalOperator> physical_plan = query_context_ptr->physical_planner()->BuildPhysicalOperator(logical_...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `BuildTask`

```

    FragmentContext::BuildTask(query_context_ptr.get(), nullptr, plan_fragment.get(), notifier.get());

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Builder`

```
    //    PhysicalPlanner physical_planner(query_context_ptr.get());
    //    FragmentBuilder fragment_builder(query_context_ptr.get());
    BaseStat...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `base_statement`

```
import sql_parser;
import base_statement;
import parser_result;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `based`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `bind_context`

```
import :logical_node;
import :bind_context;
import :session_manager;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `bool`

```
 */
std::shared_ptr<DataTable> SQLRunner::Run(const std::string &sql_text, bool print) {
    //    if (print) {
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `brief`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `CommitTxn`

```
    parsed_result->Reset();
    query_context_ptr->CommitTxn();
    return query_result.result_table_;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Create`

```
    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infin...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `CreateRemoteSession`

```
    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infin...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `config`

```
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_ptr.get());
    query_context_ptr->Init(InfinityContext::...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `const`

```
 */
std::shared_ptr<DataTable> SQLRunner::Run(const std::string &sql_text, bool print) {
    //    if (print) {
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `current_database`

```
                            InfinityContext::instance().persistence_manager());
    query_context_ptr->set_current_schema(session_ptr->current_databas...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## D

### `DataTable`

```
 */
std::shared_ptr<DataTable> SQLRunner::Run(const std::string &sql_text, bool print) {
    //    if (print) {
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `data_table`

```
import :fragment_builder;
import :data_table;
import :infinity_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `engine`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `error_message_`

```
    if (parsed_result->IsError()) {
        UnrecoverableError(parsed_result->error_message_);
    }
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `execution`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## F

### `For`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Fragment`

```
    //    PhysicalPlanner physical_planner(query_context_ptr.get());
    //    FragmentBuilder fragment_builder(query_context_ptr.get());
    BaseStat...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `FragmentBuilder`

```
    //    PhysicalPlanner physical_planner(query_context_ptr.get());
    //    FragmentBuilder fragment_builder(query_context_ptr.get());
    BaseStat...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `FragmentContext`

```

    FragmentContext::BuildTask(query_context_ptr.get(), nullptr, plan_fragment.get(), notifier.get());

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `fmt`

```
    //    if (print) {
    //        LOG_TRACE(fmt::format("{}", sql_text));
    //    }
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `format`

```
    //    if (print) {
    //        LOG_TRACE(fmt::format("{}", sql_text));
    //    }
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `fragment`

```
import :ut.sql_runner;
import :fragment_builder;
import :data_table;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `fragment_builder`

```
import :ut.sql_runner;
import :fragment_builder;
import :data_table;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `fragment_context`

```
import :query_result;
import :fragment_context;
import :logical_planner;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## G

### `GetNewLogicalNodeId`

```
    query_context_ptr->logical_planner()->Build(statement, bind_context);
    query_context_ptr->set_max_node_id(bind_context->GetNewLogicalNodeId());...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `GetResult`

```
    QueryResult query_result;
    query_result.result_table_ = plan_fragment->GetResult();
    query_result.root_operator_type_ = logical_plan->operat...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `get`

```

    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_ptr.get());
    query_context_ptr->Init(InfinityContext:...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `InfinityContext`

```
    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infin...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Init`

```
    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_ptr.get());
    query_context_ptr->Init(InfinityContext::...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Initialize`

```

    // Initialize query result
    QueryResult query_result;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `IsError`

```

    if (parsed_result->IsError()) {
        UnrecoverableError(parsed_result->error_message_);
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `import`

```

import :ut.sql_runner;
import :fragment_builder;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.sql_runner.impl;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `infinity_context`

```
import :data_table;
import :infinity_context;
import :logical_node;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.sql_runner.impl;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `instance`

```
    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infin...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `LOG_TRACE`

```
    //    if (print) {
    //        LOG_TRACE(fmt::format("{}", sql_text));
    //    }
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `LogicalNode`

```
    query_context_ptr->logical_planner()->Build(statement, bind_context);
    query_context_ptr->set_max_node_id(bind_context->GetNewLogicalNodeId());...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `LogicalPlanner`

```

    //    LogicalPlanner logical_planner(query_context_ptr.get());
    //    Optimizer optimizer(query_context_ptr.get());
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `LogicalPlans`

```

    std::shared_ptr<LogicalNode> logical_plan = query_context_ptr->logical_planner()->LogicalPlans()[0];

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `logical`

```
import :infinity_context;
import :logical_node;
import :bind_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `logical_node`

```
import :infinity_context;
import :logical_node;
import :bind_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `logical_plan`

```
import :fragment_context;
import :logical_planner;
import :query_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `logical_planner`

```
import :fragment_context;
import :logical_planner;
import :query_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> parsed_result = std::make_shared<ParserResul...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `make_unique`

```

    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infi...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `module`

```

module infinity_core:ut.sql_runner.impl;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## N

### `Notifier`

```

    auto notifier = std::make_unique<Notifier>();

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `new`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `notifier`

```

    auto notifier = std::make_unique<Notifier>();

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `now`

```
    // Create execution pipeline
    // Fragment Builder, only for test now. plan fragment is same as pipeline.
    auto plan_fragment = query_context...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `nullptr`

```

    FragmentContext::BuildTask(query_context_ptr.get(), nullptr, plan_fragment.get(), notifier.get());

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## O

### `Optimizer`

```
    //    LogicalPlanner logical_planner(query_context_ptr.get());
    //    Optimizer optimizer(query_context_ptr.get());
    //    PhysicalPlanner p...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `only`

```
    // Create execution pipeline
    // Fragment Builder, only for test now. plan fragment is same as pipeline.
    auto plan_fragment = query_context...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `operator_type`

```
    query_result.result_table_ = plan_fragment->GetResult();
    query_result.root_operator_type_ = logical_plan->operator_type();

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `optimize`

```
    //    LogicalPlanner logical_planner(query_context_ptr.get());
    //    Optimizer optimizer(query_context_ptr.get());
    //    PhysicalPlanner p...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `optimized`

```

    // Apply optimized rule to the logical plan
    query_context_ptr->optimizer()->optimize(logical_plan, statement->Type());
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `optimizer`

```
    //    LogicalPlanner logical_planner(query_context_ptr.get());
    //    Optimizer optimizer(query_context_ptr.get());
    //    PhysicalPlanner p...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## P

### `Parse`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> parsed_result = std::make_shared<ParserResul...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `ParserResult`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> parsed_result = std::make_shared<ParserResult...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `PhysicalOperator`

```
    // Build physical plan
    std::shared_ptr<PhysicalOperator> physical_plan = query_context_ptr->physical_planner()->BuildPhysicalOperator(logical_...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `PhysicalPlanner`

```
    //    Optimizer optimizer(query_context_ptr.get());
    //    PhysicalPlanner physical_planner(query_context_ptr.get());
    //    FragmentBuilder...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `param`

```
 * @brief For testing the new push based execution engine
 * @param sql_text
 * @param print
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `parsed_result`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> parsed_result = std::make_shared<ParserResult...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `parser`

```
import std;
import sql_parser;
import base_statement;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `parser_result`

```
import base_statement;
import parser_result;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `persistence_manager`

```
                            InfinityContext::instance().session_manager(),
                            InfinityContext::instance().persistence_manager...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `physical`

```
import :query_context;
import :physical_planner;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `physical_plan`

```
import :query_context;
import :physical_planner;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `physical_planner`

```
import :query_context;
import :physical_planner;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `pipeline`

```

    // Create execution pipeline
    // Fragment Builder, only for test now. plan fragment is same as pipeline.
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `plan`

```
import :fragment_context;
import :logical_planner;
import :query_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `plan_fragment`

```
    // Fragment Builder, only for test now. plan fragment is same as pipeline.
    auto plan_fragment = query_context_ptr->fragment_builder()->BuildFr...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `print`

```
 * @param sql_text
 * @param print
 * @return Table
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `push`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## Q

### `QueryContext`

```

    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_ptr.get());
    query_context_ptr->Init(InfinityContext:...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `QueryResult`

```
    // Initialize query result
    QueryResult query_result;
    query_result.result_table_ = plan_fragment->GetResult();
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `query`

```
import :session_manager;
import :query_result;
import :fragment_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `query_context`

```
import :logical_planner;
import :query_context;
import :physical_planner;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `query_context_ptr`

```

    std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_ptr.get());
    query_context_ptr->Init(InfinityContext:...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `query_result`

```
import :session_manager;
import :query_result;
import :fragment_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## R

### `RemoteSession`

```
    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infin...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Reset`

```

    parsed_result->Reset();
    query_context_ptr->CommitTxn();
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Run`

```
 */
std::shared_ptr<DataTable> SQLRunner::Run(const std::string &sql_text, bool print) {
    //    if (print) {
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `resource_manager`

```
                            InfinityContext::instance().storage(),
                            InfinityContext::instance().resource_manager(),
       ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `result`

```
import :session_manager;
import :query_result;
import :fragment_context;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `result_table_`

```
    QueryResult query_result;
    query_result.result_table_ = plan_fragment->GetResult();
    query_result.root_operator_type_ = logical_plan->operat...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `return`

```
 * @param print
 * @return Table
 */
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `root_operator_type_`

```
    query_result.result_table_ = plan_fragment->GetResult();
    query_result.root_operator_type_ = logical_plan->operator_type();

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `rule`

```

    // Apply optimized rule to the logical plan
    query_context_ptr->optimizer()->optimize(logical_plan, statement->Type());
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## S

### `SQLParser`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> parsed_result = std::make_shared<ParserResul...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `SQLRunner`

```
 */
std::shared_ptr<DataTable> SQLRunner::Run(const std::string &sql_text, bool print) {
    //    if (print) {
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Schedule`

```

    // Schedule the query tasks
    query_context_ptr->scheduler()->Schedule(plan_fragment.get(), statement);
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `SessionManager`

```

    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infi...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `same`

```
    // Create execution pipeline
    // Fragment Builder, only for test now. plan fragment is same as pipeline.
    auto plan_fragment = query_context...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `scheduler`

```
    query_context_ptr->Init(InfinityContext::instance().config(),
                            InfinityContext::instance().task_scheduler(),
          ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `session_manager`

```
import :bind_context;
import :session_manager;
import :query_result;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `session_ptr`

```
    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infin...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `set_current_schema`

```
                            InfinityContext::instance().persistence_manager());
    query_context_ptr->set_current_schema(session_ptr->current_databas...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `set_max_node_id`

```
    query_context_ptr->logical_planner()->Build(statement, bind_context);
    query_context_ptr->set_max_node_id(bind_context->GetNewLogicalNodeId());...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `shared_ptr`

```
 */
std::shared_ptr<DataTable> SQLRunner::Run(const std::string &sql_text, bool print) {
    //    if (print) {
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `sql_parser`

```
import std;
import sql_parser;
import base_statement;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `sql_runner`

```

module infinity_core:ut.sql_runner.impl;

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `sql_text`

```
 * @brief For testing the new push based execution engine
 * @param sql_text
 * @param print
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `statement`

```
import sql_parser;
import base_statement;
import parser_result;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `statements_ptr_`

```
    //    FragmentBuilder fragment_builder(query_context_ptr.get());
    BaseStatement *statement = (*parsed_result->statements_ptr_)[0];

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `std`

```

import std;
import sql_parser;
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `storage`

```
                            InfinityContext::instance().task_scheduler(),
                            InfinityContext::instance().storage(),
         ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `string`

```
 */
std::shared_ptr<DataTable> SQLRunner::Run(const std::string &sql_text, bool print) {
    //    if (print) {
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## T

### `Table`

```
 * @param print
 * @return Table
 */
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `Type`

```
    // Apply optimized rule to the logical plan
    query_context_ptr->optimizer()->optimize(logical_plan, statement->Type());

```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `task_scheduler`

```
    query_context_ptr->Init(InfinityContext::instance().config(),
                            InfinityContext::instance().task_scheduler(),
          ...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `tasks`

```

    // Schedule the query tasks
    query_context_ptr->scheduler()->Schedule(plan_fragment.get(), statement);
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `test`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `testing`

```
/**
 * @brief For testing the new push based execution engine
 * @param sql_text
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (parsed_result->IsError()) {
        UnrecoverableError(parsed_result->error_message_);
    }
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `unique_ptr`

```

    //    std::unique_ptr<SessionManager> session_manager = std::make_unique<SessionManager>();
    std::shared_ptr<RemoteSession> session_ptr = Infi...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_runner_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
