# Keywords Index: physical_alter_impl.cpp

**Source:** `src/executor/operator/physical_alter_impl.cpp`
**Total Keywords:** 127

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `AddColumns`

```

void PhysicalAddColumns::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `AlterIndex`

```

void PhysicalAlterIndex::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `AlterIndexByParams`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->AlterIndexByParams(*table_info_->db_name_, *table_info_->table_name_, i...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `auto`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    for (auto &column_def : column_defs_) {
        if (column_def->id() != -1) {
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `begin`

```

    LOG_INFO(fmt::format("AlterIndex {}.{}::{} begin", *table_info_->db_name_, *table_info_->table_name_, index_name_));

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `bool`

```

bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::insta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `column_def`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    for (auto &column_def : column_defs_) {
        if (column_def->id() != -1) {
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `column_defs_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    for (auto &column_def : column_defs_) {
        if (column_def->id() != -1) {
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `column_names_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->DropColumns(*table_info_->db_name_, *table_info_->table_name_, column_n...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## D

### `DropColumns`

```

void PhysicalDropColumns::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `db_name_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->RenameTable(*table_info_->db_name_, *table_info_->table_name_, new_tabl...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `defer_op`

```
import :value;
import :defer_op;
import :wal_manager;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::insta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `fmt`

```

    LOG_INFO(fmt::format("AlterIndex {}.{}::{} begin", *table_info_->db_name_, *table_info_->table_name_, index_name_));

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `format`

```

    LOG_INFO(fmt::format("AlterIndex {}.{}::{} begin", *table_info_->db_name_, *table_info_->table_name_, index_name_));

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## G

### `GetNewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->RenameTable(*table_info_->db_name_, *table_info_->table_name_, new_tab...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `Init`

```

void PhysicalRenameTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `id_`

```
        if (column_def->id() != -1) {
            column_def->id_ = -1;
        }
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `import`

```

import :physical_alter;
import :query_context;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `index_name_`

```

    LOG_INFO(fmt::format("AlterIndex {}.{}::{} begin", *table_info_->db_name_, *table_info_->table_name_, index_name_));

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_alter.impl;

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_alter.impl;

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :value;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `instance`

```
bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `LOG_INFO`

```

    LOG_INFO(fmt::format("AlterIndex {}.{}::{} begin", *table_info_->db_name_, *table_info_->table_name_, index_name_));

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `mode`

```
bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `move`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->AlterIndexByParams(*table_info_->db_name_, *table_info_->table_name_, i...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## N

### `NewTxn`

```

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->RenameTable(*table_info_->db_name_, *table_info_->table_name_, new_tab...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `new_table_name_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->RenameTable(*table_info_->db_name_, *table_info_->table_name_, new_tabl...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_context;
import :new_txn;

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::insta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :status;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `opt_params_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->AlterIndexByParams(*table_info_->db_name_, *table_info_->table_name_, i...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## P

### `PhysicalAddColumns`

```

void PhysicalAddColumns::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `PhysicalAlterIndex`

```

void PhysicalAlterIndex::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `PhysicalDropColumns`

```

void PhysicalDropColumns::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `PhysicalRenameTable`

```

void PhysicalRenameTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `physical_alter`

```

module infinity_core:physical_alter.impl;

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalRenameTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `query_context`

```
import :physical_alter;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `RenameTable`

```

void PhysicalRenameTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `status`

```
import :operator_state;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `storage`

```
bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instan...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## T

### `table_info_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->RenameTable(*table_info_->db_name_, *table_info_->table_name_, new_tabl...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `table_name_`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->RenameTable(*table_info_->db_name_, *table_info_->table_name_, new_tabl...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :value;
import :defer_op;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `void`

```

void PhysicalRenameTable::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `wal_manager`

```
import :defer_op;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_alter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
