# Keywords Index: physical_create_collection_impl.cpp

**Source:** `src/executor/operator/physical_create_collection_impl.cpp`
**Total Keywords:** 127

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `Attempt`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `bool`

```

bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().st...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `ConflictType`

```
                                                   std::shared_ptr<std::string> collection_name,
                                                   Co...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `collection_name`

```
PhysicalCreateCollection::PhysicalCreateCollection(std::shared_ptr<std::string> schema_name,
                                                   std::s...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `collection_name_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateCollection, nullptr, nullptr, id, load_metas), schema_name_(std::move(schema_name)),
      collect...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `conflict_type`

```
                                                   std::shared_ptr<std::string> collection_name,
                                                   Co...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `conflict_type_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateCollection, nullptr, nullptr, id, load_metas), schema_name_(std::move(schema_name)),
      collect...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## D

### `DataType`

```
                                                   std::shared_ptr<std::vector<std::string>> output_names,
                                           ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `data_type`

```
import extra_ddl_info;
import data_type;

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().st...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `extra_ddl_info`

```
import internal_types;
import extra_ddl_info;
import data_type;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## G

### `GetStorageMode`

```
bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().sto...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `InfinityContext`

```
bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().sto...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `Init`

```

void PhysicalCreateCollection::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `InvalidNodeRole`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `import`

```

import :physical_create_collection;
import :table_def;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_create_collection.impl;

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :status;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_create_collection.impl;

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `instance`

```
bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().sto...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import extra_ddl_info;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `LoadMeta`

```
                                                   u64 id,
                                                   std::shared_ptr<std::vector<LoadMeta>> l...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `load_meta`

```
import :operator_state;
import :load_meta;
import :wal_manager;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `load_metas`

```
                                                   u64 id,
                                                   std::shared_ptr<std::vector<LoadMeta>> l...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `mode`

```
bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().sto...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_create_collection.impl;

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `move`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCr...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `node`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `non`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `nullptr`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCr...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().st...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :load_meta;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `output_names`

```
                                                   ConflictType conflict_type,
                                                   std::shared_ptr<std:...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `output_names_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateCollection, nullptr, nullptr, id, load_metas), schema_name_(std::move(schema_name)),
      collect...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `output_types`

```
                                                   std::shared_ptr<std::vector<std::string>> output_names,
                                           ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `output_types_`

```
      collection_name_(std::move(collection_name)), conflict_type_(conflict_type), table_index_(table_index), output_names_(std::move(output_names)),
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## P

### `PhysicalCreateCollection`

```

PhysicalCreateCollection::PhysicalCreateCollection(std::shared_ptr<std::string> schema_name,
                                                   std::...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `PhysicalOperator`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCr...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCr...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `physical_create_collection`

```

module infinity_core:physical_create_collection.impl;

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalCreateCollection::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `query_context`

```

void PhysicalCreateCollection::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `SetComplete`

```
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
        operator_state->SetComplete();
        ret...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `Status`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `StorageMode`

```
bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().sto...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `schema_name`

```

PhysicalCreateCollection::PhysicalCreateCollection(std::shared_ptr<std::string> schema_name,
                                                   std::...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `schema_name_`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kCr...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `shared_ptr`

```

PhysicalCreateCollection::PhysicalCreateCollection(std::shared_ptr<std::string> schema_name,
                                                   std::...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `status_`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `std`

```

PhysicalCreateCollection::PhysicalCreateCollection(std::shared_ptr<std::string> schema_name,
                                                   std::...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `storage`

```
bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().sto...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `storage_mode`

```
bool PhysicalCreateCollection::Execute(QueryContext *, OperatorState *operator_state) {
    StorageMode storage_mode = InfinityContext::instance().sto...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `string`

```

PhysicalCreateCollection::PhysicalCreateCollection(std::shared_ptr<std::string> schema_name,
                                                   std::...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## T

### `table_def`

```
import :physical_create_collection;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `table_index`

```
                                                   std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                             ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `table_index_`

```
    : PhysicalOperator(PhysicalOperatorType::kCreateCollection, nullptr, nullptr, id, load_metas), schema_name_(std::move(schema_name)),
      collect...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## U

### `Uninitialized`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (storage_mode == StorageMode::kUnInitialized) {
        UnrecoverableError("Uninitialized storage mode");
    }
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `u64`

```
                                                   std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                             ...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `vector`

```
                                                   ConflictType conflict_type,
                                                   std::shared_ptr<std:...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `void`

```

void PhysicalCreateCollection::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `wal_manager`

```
import :load_meta;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `writable`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `write`

```
    if (storage_mode != StorageMode::kWritable) {
        operator_state->status_ = Status::InvalidNodeRole("Attempt to write on non-writable node");
...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_collection_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
