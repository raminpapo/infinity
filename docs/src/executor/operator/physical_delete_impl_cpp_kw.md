# Keywords Index: physical_delete_impl.cpp

**Source:** `src/executor/operator/physical_delete_impl.cpp`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `block_idx`

```
    size_t data_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < data_block_count; ++block_idx) {
   ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `bool`

```

bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `break`

```
                std::memcpy(row_ids.data(), column_vector->data(), column_vector->Size() * sizeof(RowID));
                break;
            }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `ColumnVector`

```
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            std::shared_ptr<ColumnVector> column_vector = input_data_block...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Complete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `clear`

```
    }
    prev_op_state->data_block_array_.clear();
    if (prev_op_state->Complete()) {
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `column_count`

```
        DataBlock *input_data_block_ptr = prev_op_state->data_block_array_[block_idx].get();
        for (size_t i = 0; i < input_data_block_ptr->colu...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :new_txn;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `column_vectors`

```
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            std::shared_ptr<ColumnVector> column_vector = input_data_block...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `count_`

```
        DeleteOperatorState *delete_operator_state = static_cast<DeleteOperatorState *>(operator_state);
        ++delete_operator_state->count_;
    ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## D

### `DELETE`

```
    } else {
        LOG_TRACE("DELETE: No row_id, skip");
    }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `DataBlock`

```
    for (size_t block_idx = 0; block_idx < data_block_count; ++block_idx) {
        DataBlock *input_data_block_ptr = prev_op_state->data_block_array_...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Delete`

```

void PhysicalDelete::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `DeleteOperatorState`

```

        DeleteOperatorState *delete_operator_state = static_cast<DeleteOperatorState *>(operator_state);
        ++delete_operator_state->count_;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `data`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `data_block_array_`

```
    std::vector<RowID> row_ids;
    size_t data_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < data...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `data_block_count`

```
    std::vector<RowID> row_ids;
    size_t data_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < data...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `data_type`

```
            std::shared_ptr<ColumnVector> column_vector = input_data_block_ptr->column_vectors[i];
            if (column_vector->data_type()->type() ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `db_name_`

```
        NewTxn *new_txn = query_context->GetNewTxn();
        Status status = new_txn->Delete(*table_info_->db_name_, *table_info_->table_name_, row_i...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `delete`

```

module infinity_core:physical_delete.impl;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `delete_operator_state`

```

        DeleteOperatorState *delete_operator_state = static_cast<DeleteOperatorState *>(operator_state);
        ++delete_operator_state->count_;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `else`

```
        delete_operator_state->sum_ += row_ids.size();
    } else {
        LOG_TRACE("DELETE: No row_id, skip");
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `empty`

```
    }
    if (!row_ids.empty()) {
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## F

### `Found`

```
    if (!row_ids.empty()) {
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
        NewTxn *new_txn = query_context->...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `false`

```
            RecoverableError(status);
            return false;
        }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `fmt`

```
    if (!row_ids.empty()) {
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
        NewTxn *new_txn = query_context->...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `format`

```
    if (!row_ids.empty()) {
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
        NewTxn *new_txn = query_context->...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## G

### `GetNewTxn`

```
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
        NewTxn *new_txn = query_context->GetNewTxn();
        Status ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `get`

```
    for (size_t block_idx = 0; block_idx < data_block_count; ++block_idx) {
        DataBlock *input_data_block_ptr = prev_op_state->data_block_array_...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Init`

```

void PhysicalDelete::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `import`

```

import :physical_delete;
import :query_context;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_delete.impl;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :status;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_delete.impl;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `input_data_block_ptr`

```
    for (size_t block_idx = 0; block_idx < data_block_count; ++block_idx) {
        DataBlock *input_data_block_ptr = prev_op_state->data_block_array_...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `instance`

```
bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (!row_ids.empty()) {
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
        NewTxn *new_txn = query_context->...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `LogicalType`

```
            std::shared_ptr<ColumnVector> column_vector = input_data_block_ptr->column_vectors[i];
            if (column_vector->data_type()->type() ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `memcpy`

```
                row_ids.resize(column_vector->Size());
                std::memcpy(row_ids.data(), column_vector->data(), column_vector->Size() * size...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `mode`

```
bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_delete.impl;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## N

### `NewTxn`

```
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
        NewTxn *new_txn = query_context->GetNewTxn();
        Status ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `new_txn`

```
import :column_vector;
import :new_txn;
import :wal_manager;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## P

### `PhysicalDelete`

```

void PhysicalDelete::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `physical_delete`

```

module infinity_core:physical_delete.impl;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `prev_op_state`

```

    OperatorState *prev_op_state = operator_state->prev_op_state_;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `prev_op_state_`

```

    OperatorState *prev_op_state = operator_state->prev_op_state_;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalDelete::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `query_context`

```
import :physical_delete;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            operator_state->status_ = status;
            RecoverableError(status);
            return false;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `RowID`

```

    std::vector<RowID> row_ids;
    size_t data_block_count = prev_op_state->data_block_array_.size();
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `resize`

```
            if (column_vector->data_type()->type() == LogicalType::kRowID) {
                row_ids.resize(column_vector->Size());
                st...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `row_count`

```
    if (!row_ids.empty()) {
        LOG_TRACE(fmt::format("Found to delete: row_count {}", row_ids.size()));
        NewTxn *new_txn = query_context->...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `row_id`

```

    std::vector<RowID> row_ids;
    size_t data_block_count = prev_op_state->data_block_array_.size();
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `row_ids`

```

    std::vector<RowID> row_ids;
    size_t data_block_count = prev_op_state->data_block_array_.size();
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Size`

```
            if (column_vector->data_type()->type() == LogicalType::kRowID) {
                row_ids.resize(column_vector->Size());
                st...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `shared_ptr`

```
        for (size_t i = 0; i < input_data_block_ptr->column_count(); i++) {
            std::shared_ptr<ColumnVector> column_vector = input_data_block...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `size`

```
    std::vector<RowID> row_ids;
    size_t data_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < data...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `size_t`

```
    std::vector<RowID> row_ids;
    size_t data_block_count = prev_op_state->data_block_array_.size();
    for (size_t block_idx = 0; block_idx < data...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `sizeof`

```
                row_ids.resize(column_vector->Size());
                std::memcpy(row_ids.data(), column_vector->data(), column_vector->Size() * size...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `skip`

```
    } else {
        LOG_TRACE("DELETE: No row_id, skip");
    }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `static_cast`

```

        DeleteOperatorState *delete_operator_state = static_cast<DeleteOperatorState *>(operator_state);
        ++delete_operator_state->count_;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `storage`

```
bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalDelete::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance()....
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `sum_`

```
        ++delete_operator_state->count_;
        delete_operator_state->sum_ += row_ids.size();
    } else {
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## T

### `table_info_`

```
        NewTxn *new_txn = query_context->GetNewTxn();
        Status status = new_txn->Delete(*table_info_->db_name_, *table_info_->table_name_, row_i...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `table_name_`

```
        NewTxn *new_txn = query_context->GetNewTxn();
        Status status = new_txn->Delete(*table_info_->db_name_, *table_info_->table_name_, row_i...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :new_txn;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `void`

```

void PhysicalDelete::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `wal_manager`

```
import :new_txn;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_delete_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
