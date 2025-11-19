# Keywords Index: physical_flush_impl.cpp

**Source:** `src/executor/operator/physical_flush_impl.cpp`
**Total Keywords:** 159

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `auto`

```
void PhysicalFlush::FlushData(QueryContext *query_context, OperatorState *operator_state) {
    auto *wal_manager = query_context->storage()->wal_mana...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `background_process`

```
import :infinity_context;
import :background_process;
import :new_txn;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `bg_processor`

```

    auto *bg_processor = InfinityContext::instance().storage()->bg_processor();
    bg_processor->Submit(checkpoint_task);
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `bg_task`

```
import :logger;
import :bg_task;
import :status;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `bool`

```

bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `break`

```
            FlushCatalog(query_context, operator_state);
            break;
        case FlushType::kData: {
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `buffer`

```
    // Generate the result
    Status status = Status::NotSupport("Flush buffer");
    RecoverableError(status);
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Checkpointing`

```
    auto *wal_manager = query_context->storage()->wal_manager();
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running check...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Construct`

```
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    LOG_TRACE(fmt::format("Construct checkpoint task with WAL size: {}, max_com...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `case`

```
    switch (flush_type_) {
        case FlushType::kCatalog:
            FlushCatalog(query_context, operator_state);
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `catalog`

```
    }
    LOG_TRACE("Flush catalog successfully");
    return;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `checkpoint`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running checkpoint task, skip this checkpoint triggered by command");
        ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `checkpoint_task`

```
    LOG_TRACE(fmt::format("Construct checkpoint task with WAL size: {}, max_commit_ts: {}", wal_size, max_commit_ts));
    auto checkpoint_task = std:...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `command`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running checkpoint task, skip this checkpoint triggered by command");
        ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## D

### `data_table`

```
import :table_def;
import :data_table;
import :wal_manager;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## F

### `Flush`

```

void PhysicalFlush::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `FlushBuffer`

```
        case FlushType::kBuffer: {
            FlushBuffer(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `FlushCatalog`

```
        case FlushType::kCatalog:
            FlushCatalog(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `FlushData`

```
        case FlushType::kData: {
            FlushData(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `FlushLog`

```
        case FlushType::kLog: {
            FlushLog(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `FlushType`

```
    switch (flush_type_) {
        case FlushType::kCatalog:
            FlushCatalog(query_context, operator_state);
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `flush_statement`

```

import flush_statement;

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `flush_type_`

```

    switch (flush_type_) {
        case FlushType::kCatalog:
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `fmt`

```
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    LOG_TRACE(fmt::format("Construct checkpoint task with WAL size: {}, max_com...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `format`

```
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    LOG_TRACE(fmt::format("Construct checkpoint task with WAL size: {}, max_com...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## G

### `Generate`

```
void PhysicalFlush::FlushLog(QueryContext *query_context, OperatorState *operator_state) {
    // Generate the result
    Status status = Status::NotS...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `GetCommitState`

```
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    LOG_TRACE(fmt::format("Construct checkpoint task with W...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `GetNewTxn`

```
void PhysicalFlush::FlushCatalog(QueryContext *query_context, OperatorState *operator_state) {
    NewTxn *new_txn = query_context->GetNewTxn();
    N...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().s...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().s...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Init`

```

void PhysicalFlush::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `IsCheckpointing`

```
    auto *wal_manager = query_context->storage()->wal_manager();
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running check...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `i64`

```
    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `import`

```

import :physical_flush;
import :new_txn;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_flush.impl;

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `infinity_context`

```
import :status;
import :infinity_context;
import :background_process;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_flush.impl;

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `instance`

```
bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().s...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `kv_store`

```
import :new_txn_manager;
import :kv_store;

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running checkpoint task, skip this checkpoint triggered by command");
        ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `LOG_TRACE`

```
    }
    LOG_TRACE("Flush catalog successfully");
    return;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `log`

```
import :operator_state;
import :logger;
import :bg_task;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `logger`

```
import :operator_state;
import :logger;
import :bg_task;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## M

### `make_shared`

```
    LOG_TRACE(fmt::format("Construct checkpoint task with WAL size: {}, max_commit_ts: {}", wal_size, max_commit_ts));
    auto checkpoint_task = std:...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `max_commit_ts`

```

    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `mode`

```
bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().s...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_flush.impl;

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## N

### `NewCheckpointTask`

```
    LOG_TRACE(fmt::format("Construct checkpoint task with WAL size: {}, max_commit_ts: {}", wal_size, max_commit_ts));
    auto checkpoint_task = std:...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `NewTxn`

```
void PhysicalFlush::FlushCatalog(QueryContext *query_context, OperatorState *operator_state) {
    NewTxn *new_txn = query_context->GetNewTxn();
    N...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `NewTxnManager`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    NewTxnManager *new_txn_mgr = new_txn->txn_mgr();
    Status status = new_txn_mgr->kv_store()->Fl...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `NotSupport`

```
    // Generate the result
    Status status = Status::NotSupport("Flush log");
    RecoverableError(status);
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `new_txn`

```
import :physical_flush;
import :new_txn;
import :query_context;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `new_txn_`

```
import :new_txn;
import :new_txn_manager;
import :kv_store;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :kv_store;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `new_txn_mgr`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    NewTxnManager *new_txn_mgr = new_txn->txn_mgr();
    Status status = new_txn_mgr->kv_store()->Fl...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :logger;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## P

### `PhysicalFlush`

```

void PhysicalFlush::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `physical_flush`

```

module infinity_core:physical_flush.impl;

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `physical_operator_type`

```
import :wal_manager;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalFlush::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `query_context`

```
import :new_txn;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `result`

```
void PhysicalFlush::FlushLog(QueryContext *query_context, OperatorState *operator_state) {
    // Generate the result
    Status status = Status::NotS...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `running`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running checkpoint task, skip this checkpoint triggered by command");
        ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().s...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Submit`

```
    auto *bg_processor = InfinityContext::instance().storage()->bg_processor();
    bg_processor->Submit(checkpoint_task);
    checkpoint_task->Wait()...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `size`

```
    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `skip`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running checkpoint task, skip this checkpoint triggered by command");
        ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `status`

```
import :bg_task;
import :status;
import :infinity_context;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `std`

```
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    LOG_TRACE(fmt::format("Construct checkpoint task with W...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `storage`

```
bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().s...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalFlush::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().s...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `successfully`

```
    }
    LOG_TRACE("Flush catalog successfully");
    return;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `switch`

```

    switch (flush_type_) {
        case FlushType::kCatalog:
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## T

### `There`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running checkpoint task, skip this checkpoint triggered by command");
        ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `task`

```
import :logger;
import :bg_task;
import :status;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `tie`

```
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    LOG_TRACE(fmt::format("Construct checkpoint task with W...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `triggered`

```
    if (wal_manager->IsCheckpointing()) {
        LOG_ERROR("There is a running checkpoint task, skip this checkpoint triggered by command");
        ...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `txn_mgr`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    NewTxnManager *new_txn_mgr = new_txn->txn_mgr();
    Status status = new_txn_mgr->kv_store()->Fl...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `void`

```

void PhysicalFlush::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## W

### `WAL`

```
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
    LOG_TRACE(fmt::format("Construct checkpoint task with WAL size: {}, max_com...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `Wait`

```
    bg_processor->Submit(checkpoint_task);
    checkpoint_task->Wait();
    return;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `wal_manager`

```
import :data_table;
import :wal_manager;
import :physical_operator_type;
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `wal_size`

```
    TxnTimeStamp max_commit_ts{};
    i64 wal_size{};
    std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
