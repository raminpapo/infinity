# Keywords Index: database_snapshot_impl.cpp

**Source:** `src/executor/operator/snapshot/database_snapshot_impl.cpp`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `ApplyTableSnapshot`

```
    //    }
    //    txn_ptr->ApplyTableSnapshot(table_snapshot);
    return Status::OK();
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `auto`

```
Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_ptr...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Commit`

```
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    status = database_snapshot->Serialize(snapshot_dir, txn_mgr->GetRead...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `CreateDatabaseSnapshot`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `check`

```

    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `config`

```
import :status;
import :config;
import :infinity_exception;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `const`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## D

### `DatabaseSnapshotInfo`

```

    std::shared_ptr<DatabaseSnapshotInfo> database_snapshot;
    Status status;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Deserialize`

```
    Status status;
    std::tie(database_snapshot, status) = DatabaseSnapshotInfo::Deserialize(snapshot_dir, snapshot_name);
    if (!status.ok()) {
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `database_snapshot`

```

module infinity_core:database_snapshot.impl;

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `db_meta`

```
import :snapshot_info;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `db_name`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `fmt`

```
    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
    // if (txn_ptr->GetTxnType() != Trans...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `format`

```
    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
    // if (txn_ptr->GetTxnType() != Trans...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## G

### `GetDatabaseSnapshotInfo`

```
    Status status;
    std::tie(database_snapshot, status) = txn_ptr->GetDatabaseSnapshotInfo(db_name);
    if (!status.ok()) {
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `GetNewTxn`

```
Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_ptr...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `GetReadCommitTS`

```
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    status = database_snapshot->Serialize(snapshot_dir, txn_mgr->GetRead...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `GetTxnState`

```
    // print txn state
    // LOG_INFO(fmt::format("txn state: {}", TxnState2Str(txn_ptr->GetTxnState())));
    // txn_ptr->Commit();
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `GetTxnType`

```
    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
    // if (txn_ptr->GetTxnType() != Trans...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `global_config`

```
    database_snapshot->snapshot_name_ = snapshot_name;
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    status = data...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `InvalidArgument`

```
    // if (txn_ptr->GetTxnType() != TransactionType::kRestoreTable) {
    //     return Status::InvalidArgument("Txn type is not RestoreTable");
    /...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `import`

```

import :snapshot;
import :new_txn;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:database_snapshot.impl;

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:database_snapshot.impl;

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `infinity_exception`

```
import :config;
import :infinity_exception;
import :snapshot_info;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `LOG_INFO`

```
    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
    // if (txn_ptr->GetTxnType() != Trans...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `logger`

```
import :txn_state;
import :logger;

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `module`

```

module infinity_core:database_snapshot.impl;

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `new_txn`

```
import :snapshot;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :query_context;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `print`

```

    // print txn state
    // LOG_INFO(fmt::format("txn state: {}", TxnState2Str(txn_ptr->GetTxnState())));
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## Q

### `QueryContext`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `query_context`

```
import :new_txn_manager;
import :query_context;
import :status;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `RestoreDatabaseSnapshot`

```

Status Snapshot::RestoreDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name) {
    auto *txn_ptr = query_context->GetNewTx...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `RestoreTable`

```
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
    // if (txn_ptr->GetTxnType() != TransactionType::kRestoreTa...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `return`

```
    if (!status.ok()) {
        return status;
    }
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Serialize`

```
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    status = database_snapshot->Serialize(snapshot_dir, txn_mgr->GetRead...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Snapshot`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `SnapshotDir`

```
    database_snapshot->snapshot_name_ = snapshot_name;
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    status = data...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Status`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DatabaseSnapshotInfo> database_snapshot;
    Status status;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `snapshot`

```

module infinity_core:database_snapshot.impl;

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `snapshot_dir`

```
    database_snapshot->snapshot_name_ = snapshot_name;
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    status = data...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `snapshot_info`

```
import :infinity_exception;
import :snapshot_info;
import :db_meta;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `snapshot_name`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `snapshot_name_`

```
    }
    database_snapshot->snapshot_name_ = snapshot_name;
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `state`

```
import :table_meta;
import :txn_state;
import :logger;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `status`

```
import :query_context;
import :status;
import :config;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `std`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `string`

```

Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_pt...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## T

### `TransactionType`

```
    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
    // if (txn_ptr->GetTxnType() != Trans...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `TransactionType2Str`

```
    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
    // if (txn_ptr->GetTxnType() != Trans...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `Txn`

```
Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_ptr...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `TxnState2Str`

```
    // print txn state
    // LOG_INFO(fmt::format("txn state: {}", TxnState2Str(txn_ptr->GetTxnState())));
    // txn_ptr->Commit();
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :txn_state;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `table_snapshot`

```
    //    }
    //    txn_ptr->ApplyTableSnapshot(table_snapshot);
    return Status::OK();
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `tie`

```
    Status status;
    std::tie(database_snapshot, status) = txn_ptr->GetDatabaseSnapshotInfo(db_name);
    if (!status.ok()) {
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `txn`

```
import :snapshot;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `txn_mgr`

```
    auto *txn_ptr = query_context->GetNewTxn();
    auto *txn_mgr = txn_ptr->txn_mgr();

```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `txn_ptr`

```
Status Snapshot::CreateDatabaseSnapshot(QueryContext *query_context, const std::string &snapshot_name, const std::string &db_name) {
    auto *txn_ptr...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `txn_state`

```
import :table_meta;
import :txn_state;
import :logger;
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `txn_type`

```

    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `type`

```

    // check txn_type
    LOG_INFO(fmt::format("txn type: {}", TransactionType2Str(txn_ptr->GetTxnType())));
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_snapshot_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
