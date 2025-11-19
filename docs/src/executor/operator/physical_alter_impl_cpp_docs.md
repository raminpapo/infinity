# Documentation: physical_alter_impl.cpp

## File Metadata

- **Path:** `src/executor/operator/physical_alter_impl.cpp`
- **Size:** 4,736 bytes
- **Lines:** 140
- **Type:** text
- **Encoding:** utf-8
- **MIME Type:** text/x-c++src

## Source Code

```cpp
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

module;

module infinity_core:physical_alter.impl;

import :physical_alter;
import :query_context;
import :operator_state;
import :status;
import :infinity_exception;
import :value;
import :defer_op;
import :wal_manager;
import :infinity_context;
import :new_txn;

import std;
import third_party;

namespace infinity {

void PhysicalRenameTable::Init(QueryContext *query_context) {}

bool PhysicalRenameTable::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }

    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        return true;
    }

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->RenameTable(*table_info_->db_name_, *table_info_->table_name_, new_table_name_);

    if (!status.ok()) {
        RecoverableError(status);
    }
    operator_state->SetComplete();
    return true;
}

void PhysicalAddColumns::Init(QueryContext *query_context) {}

bool PhysicalAddColumns::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }

    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        return true;
    }

    NewTxn *new_txn = query_context->GetNewTxn();
    for (auto &column_def : column_defs_) {
        if (column_def->id() != -1) {
            column_def->id_ = -1;
        }
    }
    Status status = new_txn->AddColumns(*table_info_->db_name_, *table_info_->table_name_, column_defs_);

    if (!status.ok()) {
        RecoverableError(status);
    }
    operator_state->SetComplete();
    return true;
}

void PhysicalDropColumns::Init(QueryContext *query_context) {}

bool PhysicalDropColumns::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }

    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        return true;
    }

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->DropColumns(*table_info_->db_name_, *table_info_->table_name_, column_names_);

    if (!status.ok()) {
        RecoverableError(status);
    }

    operator_state->SetComplete();
    return true;
}

void PhysicalAlterIndex::Init(QueryContext *query_context) {}

bool PhysicalAlterIndex::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }

    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        return true;
    }

    LOG_INFO(fmt::format("AlterIndex {}.{}::{} begin", *table_info_->db_name_, *table_info_->table_name_, index_name_));

    NewTxn *new_txn = query_context->GetNewTxn();
    Status status = new_txn->AlterIndexByParams(*table_info_->db_name_, *table_info_->table_name_, index_name_, std::move(opt_params_));
    if (!status.ok()) {
        operator_state->status_ = status;
        RecoverableError(status);
    }

    operator_state->SetComplete();
    return true;
}

} // namespace infinity
```



## Overview

C/C++ source file with header comments. See source code for implementation details.

## Detailed Analysis

- Contains 13 import/include statement(s)

## Keywords Extracted

Total keywords: 127

See `physical_alter_impl_cpp_kw.md` for detailed keyword index.

## Related Files

No explicit file references detected.

## Testing & Usage

Refer to project documentation for usage instructions.

---
*Generated by Repo Book Generator v1.0.0*
