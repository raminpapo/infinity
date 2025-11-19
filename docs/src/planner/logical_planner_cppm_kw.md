# Keywords Index: logical_planner.cppm

**Source:** `src/planner/logical_planner.cppm`
**Total Keywords:** 197

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Alter`

```

    // Alter operator
    Status BuildAlter(AlterStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `AlterStatement`

```
    // Alter operator
    Status BuildAlter(AlterStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `alter_statement`

```
import execute_statement;
import alter_statement;
import explain_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BaseStatement`

```

    Status Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BindContext`

```

    Status Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BindSchemaName`

```
private:
    void BindSchemaName(std::string &schema_name) const;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Build`

```

    Status Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildAlter`

```
    // Alter operator
    Status BuildAlter(AlterStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCheck`

```
    // Check
    Status BuildCheck(const CheckStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCommand`

```

    Status BuildCommand(const CommandStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCompact`

```

    Status BuildCompact(const CompactStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCopy`

```

    Status BuildCopy(CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCreate`

```
    // Create operator
    Status BuildCreate(CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCreateCollection`

```

    Status BuildCreateCollection(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCreateDatabase`

```

    Status BuildCreateDatabase(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCreateIndex`

```

    Status BuildCreateIndex(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCreateTable`

```

    Status BuildCreateTable(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildCreateView`

```

    Status BuildCreateView(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildDelete`

```
    // Delete operator
    Status BuildDelete(const DeleteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildDrop`

```
    // Drop operator
    Status BuildDrop(DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildDropCollection`

```

    Status BuildDropCollection(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildDropIndex`

```

    Status BuildDropIndex(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildDropSchema`

```

    Status BuildDropSchema(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildDropTable`

```

    Status BuildDropTable(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildDropView`

```

    Status BuildDropView(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildExecute`

```
    // Execute operator
    Status BuildExecute(const ExecuteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildExplain`

```
    // Explain
    Status BuildExplain(const ExplainStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildExport`

```
    // Export operator
    Status BuildExport(const CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildFlush`

```
    // Flush
    Status BuildFlush(const FlushStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildFlushBuffer`

```

    Status BuildFlushBuffer(const FlushStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildFlushCatalog`

```

    Status BuildFlushCatalog(const FlushStatement *, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildFlushData`

```

    Status BuildFlushData(const FlushStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildFlushLog`

```

    Status BuildFlushLog(const FlushStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildImport`

```
    // Import operator
    Status BuildImport(const CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildInsert`

```

    Status BuildInsert(InsertStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildInsertSelect`

```

    Status BuildInsertSelect(const InsertStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildInsertValue`

```

    Status BuildInsertValue(const InsertStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildOptimize`

```
    // Optimize
    Status BuildOptimize(OptimizeStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildPrepare`

```
    // Prepare operator
    Status BuildPrepare(const PrepareStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildSelect`

```

    Status BuildSelect(const SelectStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildShow`

```
    // Show operator
    Status BuildShow(ShowStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `BuildUpdate`

```
    // Update operator
    Status BuildUpdate(const UpdateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `base_statement`

```
import internal_types;
import base_statement;
import select_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `bind_context`

```

import :bind_context;
import :load_meta;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `bind_context_ptr`

```

    Status Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Check`

```

    // Check
    Status BuildCheck(const CheckStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `CheckStatement`

```
    // Check
    Status BuildCheck(const CheckStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `CommandStatement`

```

    Status BuildCommand(const CommandStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `CompactStatement`

```

    Status BuildCompact(const CompactStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `CopyStatement`

```

    Status BuildCopy(CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Create`

```

    // Create operator
    Status BuildCreate(CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `CreateStatement`

```
    // Create operator
    Status BuildCreate(CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `check_statement`

```
import show_statement;
import check_statement;
import flush_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `class`

```

export class LogicalPlanner {
public:
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `command_statement`

```
import explain_statement;
import command_statement;
import compact_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `compact_statement`

```
import command_statement;
import compact_statement;
import data_type;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `const`

```

    Status Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `copy_statement`

```
import select_statement;
import copy_statement;
import insert_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `create_statement`

```
import insert_statement;
import create_statement;
import drop_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## D

### `DataType`

```
        names_ptr_ = std::make_shared<std::vector<std::string>>();
        types_ptr_ = std::make_shared<std::vector<DataType>>();
#ifdef INFINITY_DEB...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("LogicalPlanner");
#endif
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Delete`

```

    // Delete operator
    Status BuildDelete(const DeleteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `DeleteStatement`

```
    // Delete operator
    Status BuildDelete(const DeleteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Drop`

```

    // Drop operator
    Status BuildDrop(DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `DropStatement`

```
    // Drop operator
    Status BuildDrop(DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `data_type`

```
import compact_statement;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `delete_statement`

```
import update_statement;
import delete_statement;
import prepare_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `drop_statement`

```
import create_statement;
import drop_statement;
import show_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## E

### `Execute`

```

    // Execute operator
    Status BuildExecute(const ExecuteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `ExecuteStatement`

```
    // Execute operator
    Status BuildExecute(const ExecuteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Explain`

```

    // Explain
    Status BuildExplain(const ExplainStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `ExplainStatement`

```
    // Explain
    Status BuildExplain(const ExplainStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Export`

```

    // Export operator
    Status BuildExport(const CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `empty`

```
    [[nodiscard]] std::vector<std::shared_ptr<LogicalNode>> LogicalPlans() const {
        if (logical_plans_.empty()) {
            return {logical_p...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("LogicalPlanner");
#endif
    }
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `execute_statement`

```
import prepare_statement;
import execute_statement;
import alter_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `explain_statement`

```
import alter_statement;
import explain_statement;
import command_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `explicit`

```
public:
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<s...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `export`

```

export module infinity_core:logical_planner;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;
import global_resource_usage;
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## F

### `Flush`

```

    // Flush
    Status BuildFlush(const FlushStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `FlushStatement`

```
    // Flush
    Status BuildFlush(const FlushStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `flush_statement`

```
import check_statement;
import flush_statement;
import optimize_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LogicalPlanner");
#endif
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `global_resource_usage`

```
import extra_ddl_info;
import global_resource_usage;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        types_ptr_ = std::make_shared<std::vector<DataType>>();
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LogicalPlanner");
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Import`

```

    // Import operator
    Status BuildImport(const CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LogicalPlanner");
#endif
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `InsertStatement`

```

    Status BuildInsert(InsertStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `identifier`

```
private:
    static Status ValidIdentifier(const std::string &identifier);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `ifdef`

```
        types_ptr_ = std::make_shared<std::vector<DataType>>();
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LogicalPlanner");
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `import`

```

import :bind_context;
import :load_meta;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_planner;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_planner;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `insert_statement`

```
import copy_statement;
import insert_statement;
import create_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `internal_types`

```

import internal_types;
import base_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `LogicalNode`

```

    [[nodiscard]] std::vector<std::shared_ptr<LogicalNode>> LogicalPlans() const {
        if (logical_plans_.empty()) {
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `LogicalPlanner`

```

export class LogicalPlanner {
public:
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `LogicalPlans`

```

    [[nodiscard]] std::vector<std::shared_ptr<LogicalNode>> LogicalPlans() const {
        if (logical_plans_.empty()) {
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `load_meta`

```
import :bind_context;
import :load_meta;
import :logical_node;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `logical_node`

```
import :load_meta;
import :logical_node;
import :status;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `logical_plan_`

```
        if (logical_plans_.empty()) {
            return {logical_plan_};
        }
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `logical_planner`

```

export module infinity_core:logical_planner;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `logical_plans_`

```
    [[nodiscard]] std::vector<std::shared_ptr<LogicalNode>> LogicalPlans() const {
        if (logical_plans_.empty()) {
            return {logical_p...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## M

### `make_shared`

```
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<std::vect...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `module`

```

export module infinity_core:logical_planner;

```

[↑ Back to docs](logical_planner_cppm_docs.md)


## N

### `names_ptr_`

```
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<std::vect...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<std::shared_ptr<LogicalNode>> LogicalPlans() const {
        if (logical_plans_.empty()) {
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## O

### `Optimize`

```

    // Optimize
    Status BuildOptimize(OptimizeStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `OptimizeStatement`

```
    // Optimize
    Status BuildOptimize(OptimizeStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `operator`

```

    // Update operator
    Status BuildUpdate(const UpdateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `optimize_statement`

```
import flush_statement;
import optimize_statement;
import update_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## P

### `Prepare`

```

    // Prepare operator
    Status BuildPrepare(const PrepareStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `PrepareStatement`

```
    // Prepare operator
    Status BuildPrepare(const PrepareStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `prepare_statement`

```
import delete_statement;
import prepare_statement;
import execute_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `private`

```

private:
    void BindSchemaName(std::string &schema_name) const;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `public`

```
export class LogicalPlanner {
public:
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<s...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `query_context_ptr`

```
public:
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<s...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `query_context_ptr_`

```
public:
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<s...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `return`

```
        if (logical_plans_.empty()) {
            return {logical_plan_};
        }
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `SelectStatement`

```

    Status BuildSelect(const SelectStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Show`

```

    // Show operator
    Status BuildShow(ShowStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `ShowStatement`

```
    // Show operator
    Status BuildShow(ShowStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Status`

```

    Status Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `schema_name`

```
private:
    void BindSchemaName(std::string &schema_name) const;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `select_statement`

```
import base_statement;
import select_statement;
import copy_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `shared_ptr`

```

    Status Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `show_statement`

```
import drop_statement;
import show_statement;
import check_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `statement`

```
import internal_types;
import base_statement;
import select_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `static`

```
private:
    static Status ValidIdentifier(const std::string &identifier);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `status`

```
import :logical_node;
import :status;

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `std`

```
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<std::vect...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `string`

```
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<std::vect...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `types_ptr_`

```
        names_ptr_ = std::make_shared<std::vector<std::string>>();
        types_ptr_ = std::make_shared<std::vector<DataType>>();
#ifdef INFINITY_DEB...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Update`

```

    // Update operator
    Status BuildUpdate(const UpdateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `UpdateStatement`

```
    // Update operator
    Status BuildUpdate(const UpdateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `update_statement`

```
import optimize_statement;
import update_statement;
import delete_statement;
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## V

### `ValidIdentifier`

```
private:
    static Status ValidIdentifier(const std::string &identifier);

```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `vector`

```
    explicit LogicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
        names_ptr_ = std::make_shared<std::vect...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `void`

```
private:
    void BindSchemaName(std::string &schema_name) const;

```

[↑ Back to docs](logical_planner_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
