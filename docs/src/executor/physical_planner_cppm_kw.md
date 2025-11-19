# Keywords Index: physical_planner.cppm

**Source:** `src/executor/physical_planner.cppm`
**Total Keywords:** 159

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Alter`

```

    // Alter operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildAlter(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildAggregate`

```
    // Select operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildAggregate(const std::shared_ptr<LogicalNode> &logical_operator) const;...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildAlter`

```
    // Alter operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildAlter(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCheck`

```
    // Check
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCheck(const std::shared_ptr<LogicalNode> &logical_operator) const;
};
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCommand`

```
    // Command
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCommand(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCompact`

```
    // Compact
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCompact(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCompactFinish`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCompactFinish(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCompactIndex`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCompactIndex(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCreateCollection`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCreateCollection(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCreateDatabase`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCreateDatabase(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCreateIndex`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCreateIndex(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCreateTable`

```
    // Create operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCreateTable(const std::shared_ptr<LogicalNode> &logical_operator) cons...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCreateView`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCreateView(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildCrossProduct`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCrossProduct(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildDelete`

```
    // Delete operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDelete(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildDropCollection`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDropCollection(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildDropIndex`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDropIndex(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildDropSchema`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDropSchema(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildDropTable`

```
    // Drop operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDropTable(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildDropView`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDropView(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildDummyScan`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDummyScan(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildExcept`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildExcept(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildExplain`

```
    // Explain
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildExplain(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildExport`

```
    // Export operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildExport(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildFilter`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildFilter(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildFlush`

```
    // Flush
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildFlush(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildFusion`

```
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildMatch(const std::shared_ptr<LogicalNode> &logical_operator) const;
    [[nodiscard]] std::uni...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildImport`

```
    // Import operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildImport(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildIndexScan`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildIndexScan(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildInsert`

```
    // Insert operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildInsert(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildIntersect`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildIntersect(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildJoin`

```
    // Operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildJoin(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildKnn`

```
    // Knn
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildKnn(const std::shared_ptr<LogicalNode> &logical_operator) const;
    [[nodiscard]]...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildLimit`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildLimit(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildMatch`

```
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildKnn(const std::shared_ptr<LogicalNode> &logical_operator) const;
    [[nodiscard]] std::uniqu...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildMatchSparseScan`

```
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildMatchTensorScan(const std::shared_ptr<LogicalNode> &logical_operator) const;
    [[nodiscard]...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildMatchTensorScan`

```
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildKnn(const std::shared_ptr<LogicalNode> &logical_operator) const;
    [[nodiscard]] std::uniqu...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildOptimize`

```
    // Optimize
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildOptimize(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildPhysicalOperator`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildPreparedPlan`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPreparedPlan(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildProjection`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildProjection(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildReadCache`

```
    // Read cache
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildReadCache(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildShow`

```
    // Scan
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildShow(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildSort`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildSort(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildTableScan`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildTableScan(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildTop`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildTop(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildUnion`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildUnion(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildUnnest`

```
    // Unnest
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildUnnest(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildUnnestAggregate`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildUnnestAggregate(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildUpdate`

```
    // Update operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildUpdate(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `BuildViewScan`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildViewScan(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Check`

```

    // Check
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCheck(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Command`

```

    // Command
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCommand(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Compact`

```

    // Compact
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCompact(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Create`

```

    // Create operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildCreateTable(const std::shared_ptr<LogicalNode> &logical_operator) con...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `cache`

```

    // Read cache
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildReadCache(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `class`

```

export class PhysicalPlanner {
public:
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("PhysicalPlanner");
#endif
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Delete`

```

    // Delete operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDelete(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Drop`

```

    // Drop operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildDropTable(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## E

### `Explain`

```

    // Explain
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildExplain(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Export`

```

    // Export operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildExport(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("PhysicalPlanner");
#endif
    }
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `export`

```

export module infinity_core:physical_planner;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## F

### `Flush`

```

    // Flush
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildFlush(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PhysicalPlanner");
#endif
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit PhysicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
        GlobalResourceUs...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Import`

```

    // Import operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildImport(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PhysicalPlanner");
#endif
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Insert`

```

    // Insert operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildInsert(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `ifdef`

```
    explicit PhysicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
        GlobalResourceUs...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `import`

```

import :physical_operator;
import :logical_node;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_planner;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_planner;

```

[↑ Back to docs](physical_planner_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Knn`

```

    // Knn
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildKnn(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `LogicalNode`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `logical_node`

```
import :physical_operator;
import :logical_node;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `logical_operator`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `module`

```

export module infinity_core:physical_planner;

```

[↑ Back to docs](physical_planner_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## O

### `Operator`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Optimize`

```

    // Optimize
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildOptimize(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `operator`

```

import :physical_operator;
import :logical_node;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## P

### `PhysicalOperator`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `PhysicalPlanner`

```

export class PhysicalPlanner {
public:
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `physical_operator`

```

import :physical_operator;
import :logical_node;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `physical_planner`

```

export module infinity_core:physical_planner;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `private`

```

private:
    QueryContext *query_context_ptr_;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `public`

```
export class PhysicalPlanner {
public:
    explicit PhysicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    explicit PhysicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `query_context_ptr`

```
public:
    explicit PhysicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `query_context_ptr_`

```
public:
    explicit PhysicalPlanner(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## R

### `Read`

```

    // Read cache
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildReadCache(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## S

### `Scan`

```

    // Scan
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildShow(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Select`

```

    // Select operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildAggregate(const std::shared_ptr<LogicalNode> &logical_operator) const...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `shared_ptr`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `std`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Unnest`

```

    // Unnest
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildUnnest(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `Update`

```

    // Update operator
    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildUpdate(const std::shared_ptr<LogicalNode> &logical_operator) const;
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `unique_ptr`

```

    [[nodiscard]] std::unique_ptr<PhysicalOperator> BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const;

```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_planner_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
