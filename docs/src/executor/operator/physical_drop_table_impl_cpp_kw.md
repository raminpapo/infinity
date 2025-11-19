# Keywords Index: physical_drop_table_impl.cpp

**Source:** `src/executor/operator/physical_drop_table_impl.cpp`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `auto`

```

    auto result_table_def_ptr =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr,...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `bool`

```

bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instanc...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `ColumnDef`

```
    // Generate the result
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `ConstraintType`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `cache_mgr`

```

    if (ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager(); cache_mgr != nullptr) {
        cache_mgr->DropTable(*schem...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import data_type;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `column_defs`

```
    // Generate the result
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `conflict_type_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->DropTable(*schema_name_, *table_name_, conflict_type_);
    if (!status...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## D

### `DataTable`

```
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, column_defs);
    output_ = std:...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `DataType`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `DropTable`

```

void PhysicalDropTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :result_cache_manager;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `default_db`

```
    auto result_table_def_ptr =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instanc...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## G

### `Generate`

```

    // Generate the result
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `GetNewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->DropTable(*schema_name_, *table_name_, conflict_type_);
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Init`

```

void PhysicalDropTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `import`

```

import :physical_drop_table;
import :query_context;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_drop_table.impl;

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_drop_table.impl;

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :wal_manager;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `instance`

```
bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `LogicalType`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## M

### `Make`

```
    auto result_table_def_ptr =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `make_shared`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `mode`

```
bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_drop_table.impl;

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## N

### `NewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->DropTable(*schema_name_, *table_name_, conflict_type_);
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_context;
import :new_txn;

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `nullptr`

```

    if (ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager(); cache_mgr != nullptr) {
        cache_mgr->DropTable(*schem...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instanc...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :status;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `output_`

```
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, column_defs);
    output_ = std:...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## P

### `PhysicalDropTable`

```

void PhysicalDropTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `physical_drop_table`

```

module infinity_core:physical_drop_table.impl;

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `physical_operator_type`

```
import :result_cache_manager;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalDropTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `query_context`

```
import :physical_drop_table;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## R

### `ResultCacheManager`

```

    if (ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager(); cache_mgr != nullptr) {
        cache_mgr->DropTable(*schem...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `result`

```
import :data_table;
import :result_cache_manager;
import :physical_operator_type;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `result_cache_manager`

```
import :data_table;
import :result_cache_manager;
import :physical_operator_type;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `result_table_def_ptr`

```

    auto result_table_def_ptr =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr,...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `schema_name_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->DropTable(*schema_name_, *table_name_, conflict_type_);
    if (!status...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `set`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `shared_ptr`

```
    // Generate the result
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `status`

```
import :operator_state;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `std`

```
    // Generate the result
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `storage`

```
bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalDropTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `string`

```
    auto result_table_def_ptr =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## T

### `TableDef`

```
    auto result_table_def_ptr =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `TableType`

```
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, column_defs);
    output_ = std:...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Tables`

```
    auto result_table_def_ptr =
        TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("Tables"), nullptr, ...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `table_name_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->DropTable(*schema_name_, *table_name_, conflict_type_);
    if (!status...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `vector`

```
    // Generate the result
    std::vector<std::shared_ptr<ColumnDef>> column_defs = {
        std::make_shared<ColumnDef>(0, std::make_shared<DataTyp...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `void`

```

void PhysicalDropTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `wal_manager`

```
import :infinity_exception;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_drop_table_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
