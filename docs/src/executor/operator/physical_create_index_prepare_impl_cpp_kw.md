# Keywords Index: physical_create_index_prepare_impl.cpp

**Source:** `src/executor/operator/physical_create_index_prepare_impl.cpp`
**Total Keywords:** 144

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `auto`

```

    auto *table_info = base_table_ref_->table_info_.get();
    NewTxn *new_txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `BaseTableRef`

```
PhysicalCreateIndexPrepare::PhysicalCreateIndexPrepare(u64 id,
                                                       std::shared_ptr<BaseTableRef> ba...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `base_table_ref`

```
import :default_values;
import :base_table_ref;
import :wal_manager;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `base_table_ref_`

```
                                                       bool prepare)
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullpt...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `block_index`

```
import :load_meta;
import :block_index;
import :status;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `bool`

```
                                                       std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                            ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `buffer_handle`

```
import :buffer_manager;
import :buffer_handle;
import :index_hnsw;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `buffer_manager`

```
import :index_file_worker;
import :buffer_manager;
import :buffer_handle;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `ConflictType`

```
                                                       std::shared_ptr<IndexBase> index_definition,
                                                  ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `CreateIndex`

```
namespace infinity {
PhysicalCreateIndexPrepare::PhysicalCreateIndexPrepare(u64 id,
                                                       std::shared...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `conflict_type`

```
                                                       std::shared_ptr<IndexBase> index_definition,
                                                  ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `conflict_type_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      index_def_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## D

### `DataType`

```
                                                       std::shared_ptr<std::vector<std::string>> output_names,
                                       ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import extra_ddl_info;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `db_name_`

```

    Status status = new_txn->CreateIndex(*table_info->db_name_, *table_info->table_name_, index_def_ptr_, conflict_type_);
    if (!status.ok()) {
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `default_values`

```
import :index_hnsw;
import :default_values;
import :base_table_ref;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## F

### `false`

```
        operator_state->status_ = status;
        return false;
    }
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## G

### `GetNewTxn`

```
    auto *table_info = base_table_ref_->table_info_.get();
    NewTxn *new_txn = query_context->GetNewTxn();

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `GetStorageMode`

```
bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext:...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `get`

```

    auto *table_info = base_table_ref_->table_info_.get();
    NewTxn *new_txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `IndexBase`

```
                                                       std::shared_ptr<BaseTableRef> base_table_ref,
                                                 ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext:...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `Init`

```

void PhysicalCreateIndexPrepare::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `import`

```

import :physical_create_index_prepare;
import :physical_operator_type;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :index_file_worker;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `index_def_ptr_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      index_def_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `index_definition`

```
                                                       std::shared_ptr<BaseTableRef> base_table_ref,
                                                 ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `index_file_worker`

```
import :index_base;
import :index_file_worker;
import :buffer_manager;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `index_hnsw`

```
import :buffer_handle;
import :index_hnsw;
import :default_values;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_create_index_prepare.impl;

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_create_index_prepare.impl;

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :index_base;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `instance`

```
bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext:...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `LoadMeta`

```
                                                       std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                         ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `load_meta`

```
import :operator_state;
import :load_meta;
import :block_index;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `load_metas`

```
                                                       std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                         ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `mode`

```
bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext:...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_create_index_prepare.impl;

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## N

### `NewTxn`

```
    auto *table_info = base_table_ref_->table_info_.get();
    NewTxn *new_txn = query_context->GetNewTxn();

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {
PhysicalCreateIndexPrepare::PhysicalCreateIndexPrepare(u64 id,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_context;
import :new_txn;

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `nullptr`

```
                                                       bool prepare)
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullpt...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :load_meta;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `output_names`

```
                                                       ConflictType conflict_type,
                                                       std::shared_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `output_names_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      index_def_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `output_types`

```
                                                       std::shared_ptr<std::vector<std::string>> output_names,
                                       ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `output_types_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      index_def_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## P

### `PhysicalCreateIndexPrepare`

```
namespace infinity {
PhysicalCreateIndexPrepare::PhysicalCreateIndexPrepare(u64 id,
                                                       std::shared...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `PhysicalOperator`

```
                                                       bool prepare)
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullpt...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                                       bool prepare)
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullpt...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `physical_create_index_prepare`

```

module infinity_core:physical_create_index_prepare.impl;

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `physical_operator`

```
import :physical_create_index_prepare;
import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_create_index_prepare;
import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `prepare`

```

module infinity_core:physical_create_index_prepare.impl;

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `prepare_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateIndexPrepare, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      index_def_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalCreateIndexPrepare::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `query_context`

```
import :physical_operator;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext:...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `shared_ptr`

```
PhysicalCreateIndexPrepare::PhysicalCreateIndexPrepare(u64 id,
                                                       std::shared_ptr<BaseTableRef> ba...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `status`

```
import :block_index;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `std`

```
PhysicalCreateIndexPrepare::PhysicalCreateIndexPrepare(u64 id,
                                                       std::shared_ptr<BaseTableRef> ba...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `storage`

```
bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext:...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalCreateIndexPrepare::Execute(QueryContext *query_context, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext:...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `string`

```
                                                       ConflictType conflict_type,
                                                       std::shared_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## T

### `table_info`

```

    auto *table_info = base_table_ref_->table_info_.get();
    NewTxn *new_txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `table_info_`

```

    auto *table_info = base_table_ref_->table_info_.get();
    NewTxn *new_txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `table_name_`

```

    Status status = new_txn->CreateIndex(*table_info->db_name_, *table_info->table_name_, index_def_ptr_, conflict_type_);
    if (!status.ok()) {
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `u64`

```
namespace infinity {
PhysicalCreateIndexPrepare::PhysicalCreateIndexPrepare(u64 id,
                                                       std::shared...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `vector`

```
                                                       ConflictType conflict_type,
                                                       std::shared_...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `void`

```

void PhysicalCreateIndexPrepare::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `wal_manager`

```
import :base_table_ref;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
