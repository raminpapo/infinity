# Keywords Index: bound_insert_statement_impl.cpp

**Source:** `src/planner/bound_insert_statement_impl.cpp`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `auto`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `BaseExpression`

```
                                                              bind_context->GenerateTableIndex(),
                                                    ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `BaseTableRef`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `BindContext`

```
std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `BoundInsertStatement`

```

std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `BuildBaseTable`

```
    }
    return BuildBaseTable(table_ref, query_context, bind_context);
}
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `BuildFrom`

```
std::shared_ptr<LogicalNode>
BoundInsertStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `BuildPlan`

```

std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `base_table_ref`

```
import :logical_insert;
import :base_table_ref;
import :logical_node;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `bind_context`

```
import :query_context;
import :bind_context;
import :logical_table_scan;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `bind_context_`

```
std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `bound_insert_statement`

```

module infinity_core:bound_insert_statement.impl;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `case`

```
    if (select_plan_) {
        // INSERT SELECT case
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `const`

```
std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `else`

```
        return logical_insert;
    } else {
        // INSERT VALUES case
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## G

### `GenerateTableIndex`

```
                                                              base_table_ref->table_info_,
                                                           ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `GetNewLogicalNodeId`

```
        // INSERT SELECT case
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(),
                     ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `get`

```
BoundInsertStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## I

### `INSERT`

```
    if (select_plan_) {
        // INSERT SELECT case
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `import`

```

import :bound_insert_statement;
import :logical_insert;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bound_insert_statement.impl;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bound_insert_statement.impl;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `infinity_exception`

```
import :base_table_ref;
import :infinity_exception;
import :status;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `LogicalInsert`

```
        // INSERT SELECT case
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(),
                     ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `LogicalNode`

```

std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `LogicalTableScan`

```
    u64 table_index = bind_context->GenerateTableIndex();
    auto logical_table_scan = std::make_shared<LogicalTableScan>(bind_context->GetNewLogical...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `logical_insert`

```
import :bound_insert_statement;
import :logical_insert;
import :base_table_ref;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `logical_node`

```
import :base_table_ref;
import :logical_node;
import :query_context;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `logical_table_scan`

```
import :bind_context;
import :logical_table_scan;
import :table_ref;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## M

### `make_shared`

```
        // INSERT SELECT case
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(),
                     ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `module`

```

module infinity_core:bound_insert_statement.impl;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `move`

```
                                                              bind_context->GenerateTableIndex(),
                                                    ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `nullptr`

```
BoundInsertStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## Q

### `QueryContext`

```

std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `query_context`

```
import :logical_node;
import :query_context;
import :bind_context;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## R

### `reference`

```

import table_reference;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `return`

```
        logical_insert->set_left_node(select_plan_);
        return logical_insert;
    } else {
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## S

### `SELECT`

```
    if (select_plan_) {
        // INSERT SELECT case
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `select_plan_`

```

    if (select_plan_) {
        // INSERT SELECT case
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `set_left_node`

```
                                                              std::vector<std::vector<std::shared_ptr<BaseExpression>>>{});
        logical_insert->se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `statement`

```

module infinity_core:bound_insert_statement.impl;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `static_pointer_cast`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<LogicalNode> BoundInsertStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## T

### `TableRef`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `TableRefType`

```
BoundInsertStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `table`

```
import :logical_insert;
import :base_table_ref;
import :logical_node;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `table_index`

```
    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref);
    u64 table_index = bind_context->GenerateTableIndex();
    auto logica...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `table_info_`

```
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(),
                                                   ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `table_ref`

```
import :logical_insert;
import :base_table_ref;
import :logical_node;
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `table_ref_ptr_`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `table_reference`

```

import table_reference;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `type`

```
BoundInsertStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `type_`

```
BoundInsertStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (table_ref.get() == nullptr || table_ref->type_ != TableRefType::kTable) {
        UnrecoverableError("Unsupported table reference type in INSE...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `Unsupported`

```
    if (table_ref.get() == nullptr || table_ref->type_ != TableRefType::kTable) {
        UnrecoverableError("Unsupported table reference type in INSE...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `u64`

```
    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref);
    u64 table_index = bind_context->GenerateTableIndex();
    auto logica...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## V

### `VALUES`

```
    } else {
        // INSERT VALUES case
        auto logical_insert = std::make_shared<LogicalInsert>(bind_context->GetNewLogicalNodeId(),
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `value_list_`

```
                                                              bind_context->GenerateTableIndex(),
                                                    ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `vector`

```
                                                              bind_context->GenerateTableIndex(),
                                                    ...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_insert_statement_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
