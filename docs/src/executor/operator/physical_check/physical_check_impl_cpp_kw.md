# Keywords Index: physical_check_impl.cpp

**Source:** `src/executor/operator/physical_check/physical_check_impl.cpp`
**Total Keywords:** 190

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `AppendToChunk`

```
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_block_ptr->column_vectors[0]);
        row_count++;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `auto`

```
void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `block`

```
import :operator_state;
import :data_block;
import :infinity_exception;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `bool`

```

bool PhysicalCheck::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *check_operator_state = static_cast<CheckOperatorS...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `break`

```
            output_types_->emplace_back(varchar_type);
            break;
        }
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `CheckMetaDataMapping`

```

    auto data_mismatch_entries = meta_tree_ptr->CheckMetaDataMapping(CheckStmtType::kSystem, std::nullopt);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `CheckOperatorState`

```
bool PhysicalCheck::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *check_operator_state = static_cast<CheckOperatorSt...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `CheckStmtType`

```
    switch (check_type_) {
        case CheckStmtType::kSystem: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `capacity`

```
    for (const auto &data_mismatch_entry : data_mismatch_entries) {
        if (row_count == output_block_ptr->capacity()) {
            output_block_...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `case`

```
    switch (check_type_) {
        case CheckStmtType::kSystem: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `check`

```

module infinity_core:physical_check.impl;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `check_fail_message`

```
        output_types_->clear();
        output_names_->emplace_back("check_fail_message");
        output_types_->emplace_back(varchar_type);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `check_operator_state`

```
bool PhysicalCheck::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *check_operator_state = static_cast<CheckOperatorSt...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `check_statement`

```

import check_statement;
import data_type;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `check_type_`

```

    switch (check_type_) {
        case CheckStmtType::kSystem: {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `chunk`

```
        default: {
            UnrecoverableError("Invalid chunk scan type");
        }
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `clear`

```
        output_types_->reserve(1);
        output_names_->clear();
        output_types_->clear();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `code`

```
        std::string message;
        if (status.code() == ErrorCode::kDBNotExist) {
            message = fmt::format("Database: {} is not exists", sc...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `column_types`

```
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    std::vector<std::shared_ptr<DataType>> column_types{varchar_type};

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `column_vectors`

```
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_block_ptr->column_vectors[0]);
        row_count++;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `const`

```
    size_t row_count = 0;
    for (const auto &data_mismatch_entry : data_mismatch_entries) {
        if (row_count == output_block_ptr->capacity()) {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `create_table_ts`

```
    std::string table_key;
    TxnTimeStamp create_table_ts;
    status = db_meta->GetTableID(table_name, table_key, table_id_str, create_table_ts);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## D

### `DBMeta`

```

    std::shared_ptr<DBMeta> db_meta;
    TxnTimeStamp db_create_ts;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `DataBlock`

```
    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `DataType`

```
void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Database`

```
        if (status.code() == ErrorCode::kDBNotExist) {
            message = fmt::format("Database: {} is not exists", schema_name);
        } else {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `DeferFn`

```
    auto *check_operator_state = static_cast<CheckOperatorState *>(operator_state);
    DeferFn defer_fn([&]() { check_operator_state->SetComplete(); ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Define`

```
void PhysicalCheck::ExecuteCheckSystem(QueryContext *query_context, CheckOperatorState *check_operator_state) {
    // Define output database detailed...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `data`

```
import :operator_state;
import :data_block;
import :infinity_exception;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :infinity_exception;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `data_mismatch_entries`

```

    auto data_mismatch_entries = meta_tree_ptr->CheckMetaDataMapping(CheckStmtType::kSystem, std::nullopt);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `data_mismatch_entry`

```
    size_t row_count = 0;
    for (const auto &data_mismatch_entry : data_mismatch_entries) {
        if (row_count == output_block_ptr->capacity()) {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `data_type`

```
import check_statement;
import data_type;
import logical_type;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `database`

```
void PhysicalCheck::ExecuteCheckSystem(QueryContext *query_context, CheckOperatorState *check_operator_state) {
    // Define output database detailed...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `db_`

```
import :meta_tree;
import :db_meta;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `db_create_ts`

```
    std::shared_ptr<DBMeta> db_meta;
    TxnTimeStamp db_create_ts;
    Status status = new_txn->GetDBMeta(schema_name, db_meta, db_create_ts);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `db_id_str`

```

    auto db_id_str = db_meta->db_id_str();
    std::string table_id_str;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `db_meta`

```
import :meta_tree;
import :db_meta;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `db_table_str`

```

    auto db_table_str = fmt::format("db_{}/tbl_{}", db_id_str, table_id_str);
    auto data_mismatch_entries = meta_tree_ptr->CheckMetaDataMapping(Ch...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `default`

```

        default: {
            Status status = Status::NotSupport("Not implemented check type");
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `default_db`

```
    // if (!table_name.empty() && schema_name.empty()) {
    //     schema_name = "default_db";
    // }
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `defer_fn`

```
    auto *check_operator_state = static_cast<CheckOperatorState *>(operator_state);
    DeferFn defer_fn([&]() { check_operator_state->SetComplete(); ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `defer_op`

```
import :value_expression;
import :defer_op;
import :new_catalog;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `detailed`

```
void PhysicalCheck::ExecuteCheckSystem(QueryContext *query_context, CheckOperatorState *check_operator_state) {
    // Define output database detailed...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## E

### `ErrorCode`

```
        std::string message;
        if (status.code() == ErrorCode::kDBNotExist) {
            message = fmt::format("Database: {} is not exists", sc...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalCheck::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *check_operator_state = static_cast<CheckOperatorS...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `ExecuteCheckSystem`

```
        case CheckStmtType::kSystem: {
            ExecuteCheckSystem(query_context, check_operator_state);
            break;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `ExecuteCheckTable`

```
        case CheckStmtType::kTable: {
            ExecuteCheckTable(query_context, check_operator_state);
            break;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `else`

```
            message = fmt::format("Database: {} is not exists", schema_name);
        } else {
            message = fmt::format("{}", status.message(...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `emplace_back`

```
            output_types_->reserve(1);
            output_names_->emplace_back("mismatch_data");
            output_types_->emplace_back(varchar_type)...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `empty`

```
    auto table_name = table_name_.value();
    // if (!table_name.empty() && schema_name.empty()) {
    //     schema_name = "default_db";
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `exists`

```
        if (status.code() == ErrorCode::kDBNotExist) {
            message = fmt::format("Database: {} is not exists", schema_name);
        } else {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## F

### `Finalize`

```
        if (row_count == output_block_ptr->capacity()) {
            output_block_ptr->Finalize();
            check_operator_state->output_.emplace_b...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `fmt`

```
        if (status.code() == ErrorCode::kDBNotExist) {
            message = fmt::format("Database: {} is not exists", schema_name);
        } else {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `format`

```
        if (status.code() == ErrorCode::kDBNotExist) {
            message = fmt::format("Database: {} is not exists", schema_name);
        } else {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## G

### `GetDBMeta`

```
    TxnTimeStamp db_create_ts;
    Status status = new_txn->GetDBMeta(schema_name, db_meta, db_create_ts);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `GetNewTxn`

```

    auto *new_txn = query_context->GetNewTxn();
    auto schema_name = schema_name_.value();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `GetTableID`

```
    TxnTimeStamp create_table_ts;
    status = db_meta->GetTableID(table_name, table_key, table_id_str, create_table_ts);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Init`

```

void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError("Invalid chunk scan type");
        }
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `implemented`

```
        default: {
            Status status = Status::NotSupport("Not implemented check type");
            RecoverableError(status);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `import`

```

import :physical_check;
import :new_txn;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_check.impl;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_check.impl;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `infinity_exception`

```
import :data_block;
import :infinity_exception;
import :value_expression;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `info`

```
void PhysicalCheck::ExecuteCheckSystem(QueryContext *query_context, CheckOperatorState *check_operator_state) {
    // Define output database detailed...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `LogicalType`

```
void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## M

### `MakeMetaTree`

```
    auto *new_catalog = query_context->storage()->new_catalog();
    auto meta_tree_ptr = new_catalog->MakeMetaTree();

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `MakeUniquePtr`

```
    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `MakeVarchar`

```
        }
        Value value = Value::MakeVarchar(data_mismatch_entry);
        ValueExpression value_expr(value);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `make_shared`

```
void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `message`

```
        output_types_->clear();
        output_names_->emplace_back("check_fail_message");
        output_types_->emplace_back(varchar_type);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `meta_tree`

```
import :value;
import :meta_tree;
import :db_meta;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `meta_tree_ptr`

```
    auto *new_catalog = query_context->storage()->new_catalog();
    auto meta_tree_ptr = new_catalog->MakeMetaTree();

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `mismatch_data`

```
            output_types_->reserve(1);
            output_names_->emplace_back("mismatch_data");
            output_types_->emplace_back(varchar_type)...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_check.impl;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `move`

```
            output_block_ptr->Finalize();
            check_operator_state->output_.emplace_back(std::move(output_block_ptr));
            output_bloc...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            Status status = Status::NotSupport("Not implemented check type");
            RecoverableError(status);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport("Not implemented check type");
            RecoverableError(status);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `new_catalog`

```
import :defer_op;
import :new_catalog;
import :status;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `new_txn`

```
import :physical_check;
import :new_txn;
import :query_context;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `nullopt`

```

    auto data_mismatch_entries = meta_tree_ptr->CheckMetaDataMapping(CheckStmtType::kSystem, std::nullopt);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalCheck::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *check_operator_state = static_cast<CheckOperatorS...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `operator_state`

```
import :profiler;
import :operator_state;
import :data_block;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `output`

```

    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `output_`

```

    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `output_block_ptr`

```
    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `output_names_`

```

    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `output_types_`

```
    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## P

### `PhysicalCheck`

```

void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Prepare`

```

    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `physical_check`

```

module infinity_core:physical_check.impl;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `profiler`

```
import :query_context;
import :profiler;
import :operator_state;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `query_context`

```
import :new_txn;
import :query_context;
import :profiler;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::NotSupport("Not implemented check type");
            RecoverableError(status);
        }
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `return`

```
    operator_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `row_count`

```

    size_t row_count = 0;
    for (const auto &data_mismatch_entry : data_mismatch_entries) {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `SetComplete`

```
    auto *check_operator_state = static_cast<CheckOperatorState *>(operator_state);
    DeferFn defer_fn([&]() { check_operator_state->SetComplete(); ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Status`

```
        default: {
            Status status = Status::NotSupport("Not implemented check type");
            RecoverableError(status);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `scan`

```
        default: {
            UnrecoverableError("Invalid chunk scan type");
        }
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `schema_name`

```
    auto *new_txn = query_context->GetNewTxn();
    auto schema_name = schema_name_.value();
    auto table_name = table_name_.value();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `schema_name_`

```
    auto *new_txn = query_context->GetNewTxn();
    auto schema_name = schema_name_.value();
    auto table_name = table_name_.value();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `shared_ptr`

```
    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `size_t`

```

    size_t row_count = 0;
    for (const auto &data_mismatch_entry : data_mismatch_entries) {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalCheck::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *check_operator_state = static_cast<CheckOperatorSt...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :value;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `storage`

```

    auto *new_catalog = query_context->storage()->new_catalog();
    auto meta_tree_ptr = new_catalog->MakeMetaTree();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `string`

```

    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `switch`

```

    switch (check_type_) {
        case CheckStmtType::kSystem: {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## T

### `Table`

```
        }
        case CheckStmtType::kTable: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    std::shared_ptr<DBMeta> db_meta;
    TxnTimeStamp db_create_ts;
    Status status = new_txn->GetDBMeta(schema_name, db_meta, db_create_ts);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `table_id_str`

```
    auto db_id_str = db_meta->db_id_str();
    std::string table_id_str;
    std::string table_key;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `table_key`

```
    std::string table_id_str;
    std::string table_key;
    TxnTimeStamp create_table_ts;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `table_name`

```
    auto schema_name = schema_name_.value();
    auto table_name = table_name_.value();
    // if (!table_name.empty() && schema_name.empty()) {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `table_name_`

```
    auto schema_name = schema_name_.value();
    auto table_name = table_name_.value();
    // if (!table_name.empty() && schema_name.empty()) {
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `tbl_`

```

    auto db_table_str = fmt::format("db_{}/tbl_{}", db_id_str, table_id_str);
    auto data_mismatch_entries = meta_tree_ptr->CheckMetaDataMapping(Ch...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `true`

```
    operator_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `type`

```
import check_statement;
import data_type;
import logical_type;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Invalid chunk scan type");
        }
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `unique_ptr`

```
    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
    std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## V

### `Value`

```
        }
        Value value = Value::MakeVarchar(data_mismatch_entry);
        ValueExpression value_expr(value);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `ValueExpression`

```
        Value value = Value::MakeVarchar(data_mismatch_entry);
        ValueExpression value_expr(value);
        value_expr.AppendToChunk(output_bloc...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :value_expression;
import :defer_op;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `value_expr`

```
import :infinity_exception;
import :value_expression;
import :defer_op;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `value_expression`

```
import :infinity_exception;
import :value_expression;
import :defer_op;
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `varchar_type`

```
void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `vector`

```

    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `void`

```

void PhysicalCheck::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_check_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
