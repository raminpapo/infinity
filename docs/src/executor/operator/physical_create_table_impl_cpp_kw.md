# Keywords Index: physical_create_table_impl.cpp

**Source:** `src/executor/operator/physical_create_table_impl.cpp`
**Total Keywords:** 132

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `bool`

```

bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::insta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `ConflictType`

```
                                         std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                       ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `CreateTable`

```

PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef>...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `conflict_type`

```
                                         std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                       ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `conflict_type_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateTable, nullptr, nullptr, id, load_metas), table_def_ptr_(std::move(table_def_ptr)),
      schema_n...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## D

### `DataType`

```
                                         std::shared_ptr<std::vector<std::string>> output_names,
                                         std::shared_...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import extra_ddl_info;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::insta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## G

### `GetNewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->CreateTable(*schema_name_, table_def_ptr_, conflict_type_);
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `Init`

```

void PhysicalCreateTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `import`

```

import :physical_create_table;
import :query_context;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_create_table.impl;

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_create_table.impl;

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `input`

```
PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::unique_ptr<PhysicalOp...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `instance`

```
bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `LoadMeta`

```
                                         u64 id,
                                         std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : Phy...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `load_meta`

```
import :status;
import :load_meta;
import :wal_manager;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `load_metas`

```
                                         u64 id,
                                         std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : Phy...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `mode`

```
bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_create_table.impl;

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `move`

```
                                         std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCreateTable,...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## N

### `NewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->CreateTable(*schema_name_, table_def_ptr_, conflict_type_);
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_context;
import :new_txn;

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `nullptr`

```
                                         std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCreateTable,...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::insta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :status;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `output_names`

```
                                         std::shared_ptr<TableDef> table_def_ptr,
                                         std::shared_ptr<std::vector...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `output_names_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateTable, nullptr, nullptr, id, load_metas), table_def_ptr_(std::move(table_def_ptr)),
      schema_n...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `output_types`

```
                                         std::shared_ptr<std::vector<std::string>> output_names,
                                         std::shared_...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `output_types_`

```
      schema_name_(std::move(schema_name)), table_index_(table_index), conflict_type_(conflict_type), output_names_(std::move(output_names)),
      ou...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## P

### `PhysicalCreateTable`

```

PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef>...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `PhysicalOperator`

```
                                         std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCreateTable,...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                         std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCreateTable,...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `physical_create_table`

```

module infinity_core:physical_create_table.impl;

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalCreateTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `query_context`

```
import :physical_create_table;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `schema_name`

```

PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef>...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `schema_name_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateTable, nullptr, nullptr, id, load_metas), table_def_ptr_(std::move(table_def_ptr)),
      schema_n...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `shared_ptr`

```

PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef>...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `status`

```
import :operator_state;
import :status;
import :load_meta;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `std`

```

PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef>...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `storage`

```
bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalCreateTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `string`

```

PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef>...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## T

### `TableDef`

```
PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef> ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `table_def_ptr`

```
PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::shared_ptr<TableDef> ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `table_def_ptr_`

```
                                         std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCreateTable,...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `table_index`

```
                                         ConflictType conflict_type,
                                         u64 table_index,
                       ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `table_index_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateTable, nullptr, nullptr, id, load_metas), table_def_ptr_(std::move(table_def_ptr)),
      schema_n...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `u64`

```
                                         ConflictType conflict_type,
                                         u64 table_index,
                       ...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `unique_ptr`

```
PhysicalCreateTable::PhysicalCreateTable(std::shared_ptr<std::string> schema_name,
                                         std::unique_ptr<PhysicalOp...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `vector`

```
                                         std::shared_ptr<TableDef> table_def_ptr,
                                         std::shared_ptr<std::vector...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `void`

```

void PhysicalCreateTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `wal_manager`

```
import :load_meta;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_table_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
