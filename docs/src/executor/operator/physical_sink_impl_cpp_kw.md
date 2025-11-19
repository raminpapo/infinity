# Keywords Index: physical_sink_impl.cpp

**Source:** `src/executor/operator/physical_sink_impl.cpp`
**Total Keywords:** 266

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Agg`

```
        }
        case PhysicalOperatorType::kAggregate: {
            AggregateOperatorState *agg_output_state = static_cast<AggregateOperatorState *...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `AggregateOperatorState`

```
        case PhysicalOperatorType::kAggregate: {
            AggregateOperatorState *agg_output_state = static_cast<AggregateOperatorState *>(task_op_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `AlterOperatorState`

```
        case PhysicalOperatorType::kAlter: {
            auto *output_state = static_cast<AlterOperatorState *>(task_operator_state);
            if (...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `again`

```
            // it means that the downstream has collected enough data,
            // preventing the Queue from Enqueue in data again to avoid redunda...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `agg`

```
        case PhysicalOperatorType::kAggregate: {
            AggregateOperatorState *agg_output_state = static_cast<AggregateOperatorState *>(task_op_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `agg_output_state`

```
        case PhysicalOperatorType::kAggregate: {
            AggregateOperatorState *agg_output_state = static_cast<AggregateOperatorState *>(task_op_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `auto`

```
            // Output general output
            auto *materialize_sink_state = static_cast<MaterializeSinkState *>(sink_state);
            FillSinkS...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `avoid`

```
            // it means that the downstream has collected enough data,
            // preventing the Queue from Enqueue in data again to avoid redunda...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `bool`

```

bool PhysicalSink::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `break`

```
            UnrecoverableError("Invalid sinker type");
            break;
        }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CheckOperatorState`

```
        case PhysicalOperatorType::kCheck: {
            CheckOperatorState *check_output_state = static_cast<CheckOperatorState *>(task_op_state);
  ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ColumnDef`

```
                result_sink_state->result_def_ = {
                    std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CommandOperatorState`

```
        case PhysicalOperatorType::kCommand: {
            auto *output_state = static_cast<CommandOperatorState *>(task_operator_state);
            ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CompactOperatorState`

```
        case PhysicalOperatorType::kCompact: {
            auto *compact_output_state = static_cast<CompactOperatorState *>(task_operator_state);
    ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Complete`

```

    if (!task_operator_state->Complete() && fragment_context->IsMaterialize()) {
        LOG_TRACE("Task not completed");
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ConstraintType`

```
                result_sink_state->result_def_ = {
                    std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CreateCollectionOperatorState`

```
        case PhysicalOperatorType::kCreateCollection: {
            auto *output_state = static_cast<CreateCollectionOperatorState *>(task_operator_st...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CreateDatabaseOperatorState`

```
        case PhysicalOperatorType::kCreateDatabase: {
            auto *output_state = static_cast<CreateDatabaseOperatorState *>(task_operator_state)...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CreateIndexPrepareOperatorState`

```
        case PhysicalOperatorType::kCreateIndexPrepare: {
            auto *output_state = static_cast<CreateIndexPrepareOperatorState *>(task_operato...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CreateTableOperatorState`

```
        case PhysicalOperatorType::kCreateTable: {
            auto *output_state = static_cast<CreateTableOperatorState *>(task_operator_state);
    ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `CreateViewOperatorState`

```
        case PhysicalOperatorType::kCreateView: {
            auto *output_state = static_cast<CreateViewOperatorState *>(task_operator_state);
      ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `cache`

```
        case PhysicalOperatorType::kReadCache: {
            auto *read_cache_state = static_cast<ReadCacheState *>(task_op_state);
            if (re...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `calculations`

```
            // it means that the downstream has collected enough data,
            // preventing the Queue from Enqueue in data again to avoid redunda...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `case`

```
    switch (sink_type) {
        case SinkType::kInvalid: {
            return "Invalid";
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `check_output_state`

```
        case PhysicalOperatorType::kCheck: {
            CheckOperatorState *check_output_state = static_cast<CheckOperatorState *>(task_op_state);
  ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `clear`

```
            }
            show_output_state->output_.clear();
            break;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `clone`

```
        LOG_TRACE(fmt::format("Error: {} is sent to notify next fragment", *queue_sink_state->status_.msg_));
        auto fragment_error = std::make_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `collected`

```
            // when the Enqueue returns false,
            // it means that the downstream has collected enough data,
            // preventing the Qu...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import data_type;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `compact_output_state`

```
        case PhysicalOperatorType::kCompact: {
            auto *compact_output_state = static_cast<CompactOperatorState *>(task_operator_state);
    ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `completed`

```
    if (!task_operator_state->Complete() && fragment_context->IsMaterialize()) {
        LOG_TRACE("Task not completed");
        return;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `const`

```
        auto fragment_error = std::make_shared<FragmentError>(queue_sink_state->fragment_id_, queue_sink_state->status_.clone());
        for (const a...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `count_`

```
            ProjectionOperatorState *projection_output_state = static_cast<ProjectionOperatorState *>(task_op_state);
            materialize_sink_sta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `create_index_prepare_output_state`

```
        case PhysicalOperatorType::kCreateIndexPrepare: {
            auto *create_index_prepare_output_state = static_cast<CreateIndexPrepareOperator...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## D

### `DataType`

```
                result_sink_state->result_def_ = {
                    std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `DeleteOperatorState`

```
        case PhysicalOperatorType::kDelete: {
            DeleteOperatorState *delete_operator_state = static_cast<DeleteOperatorState *>(task_operato...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `DropCollectionOperatorState`

```
        case PhysicalOperatorType::kDropCollection: {
            auto *output_state = static_cast<DropCollectionOperatorState *>(task_operator_state)...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `DropDatabaseOperatorState`

```
        case PhysicalOperatorType::kDropDatabase: {
            auto *output_state = static_cast<DropDatabaseOperatorState *>(task_operator_state);
  ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `DropIndexOperatorState`

```
        case PhysicalOperatorType::kDropIndex: {
            auto *output_state = static_cast<DropIndexOperatorState *>(task_operator_state);
        ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `DropTableOperatorState`

```
        case PhysicalOperatorType::kDropTable: {
            auto *output_state = static_cast<DropTableOperatorState *>(task_operator_state);
        ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `DropViewOperatorState`

```
        case PhysicalOperatorType::kDropView: {
            auto *output_state = static_cast<DropViewOperatorState *>(task_operator_state);
          ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `data`

```
import :fragment_context;
import :fragment_data;
import :data_block;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `data_block`

```
import :fragment_data;
import :data_block;
import :status;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `data_block_array_`

```
            for (auto &data_block : show_output_state->output_) {
                materialize_sink_state->data_block_array_.emplace_back(std::move(dat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `data_idx_`

```
        if (task_operator_state->Complete() && !fragment_context->IsMaterialize()) {
            fragment_data->data_idx_ = std::nullopt;
        }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_s...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `delete_operator_state`

```
        case PhysicalOperatorType::kDelete: {
            DeleteOperatorState *delete_operator_state = static_cast<DeleteOperatorState *>(task_operato...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `downstream`

```
            // when the Enqueue returns false,
            // it means that the downstream has collected enough data,
            // preventing the Qu...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## E

### `Empty`

```
            if (explain_output_state->data_block_array_.empty()) {
                UnrecoverableError("Empty explain output");
            }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Enqueue`

```
        for (const auto &next_fragment_queue : queue_sink_state->fragment_data_queues_) {
            next_fragment_queue->Enqueue(fragment_error);
  ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Error`

```
        case SinkStateType::kInvalid: {
            UnrecoverableError("Invalid sinker type");
            break;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalSink::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ExplainOperatorState`

```
        case PhysicalOperatorType::kExplain: {
            ExplainOperatorState *explain_output_state = static_cast<ExplainOperatorState *>(task_op_st...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ExportOperatorState`

```
        case PhysicalOperatorType::kExport: {
            auto *export_output_state = static_cast<ExportOperatorState *>(task_operator_state);
       ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `else`

```
                materialize_sink_state->empty_result_ = true;
            } else {
                for (auto &data_block : projection_output_state->da...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `emplace_back`

```
            for (auto &data_block : show_output_state->output_) {
                materialize_sink_state->data_block_array_.emplace_back(std::move(dat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `empty`

```
            ExplainOperatorState *explain_output_state = static_cast<ExplainOperatorState *>(task_op_state);
            if (explain_output_state->dat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `empty_result_`

```
            if (projection_output_state->data_block_array_.empty()) {
                materialize_sink_state->empty_result_ = true;
            } else...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `enough`

```
            // when the Enqueue returns false,
            // it means that the downstream has collected enough data,
            // preventing the Qu...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `explain`

```
        case PhysicalOperatorType::kExplain: {
            ExplainOperatorState *explain_output_state = static_cast<ExplainOperatorState *>(task_op_st...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `explain_output_state`

```
        case PhysicalOperatorType::kExplain: {
            ExplainOperatorState *explain_output_state = static_cast<ExplainOperatorState *>(task_op_st...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `export_output_state`

```
        case PhysicalOperatorType::kExport: {
            auto *export_output_state = static_cast<ExportOperatorState *>(task_operator_state);
       ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## F

### `FillSinkStateFromLastOperatorState`

```
            auto *materialize_sink_state = static_cast<MaterializeSinkState *>(sink_state);
            FillSinkStateFromLastOperatorState(materialize...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `FlushOperatorState`

```
        case PhysicalOperatorType::kFlush: {
            auto *output_state = static_cast<FlushOperatorState *>(task_operator_state);
            if (...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `FragmentContext`

```

bool PhysicalSink::Execute(QueryContext *, FragmentContext *fragment_context, SinkState *sink_state) {
    switch (sink_state->state_type_) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `FragmentData`

```
    if (output_data_block_count == 0) {
        auto fragment_data = std::make_shared<FragmentData>(queue_sink_state->fragment_id_,
                  ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `FragmentError`

```
        LOG_TRACE(fmt::format("Error: {} is sent to notify next fragment", *queue_sink_state->status_.msg_));
        auto fragment_error = std::make_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `false`

```
        for (const auto &next_fragment_queue : queue_sink_state->fragment_data_queues_) {
            // when the Enqueue returns false,
            /...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `fmt`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `format`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `fragment`

```
import :physical_operator_type;
import :fragment_context;
import :fragment_data;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `fragment_context`

```
import :physical_operator_type;
import :fragment_context;
import :fragment_data;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `fragment_data`

```
import :fragment_context;
import :fragment_data;
import :data_block;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `fragment_data_queues_`

```
        auto fragment_error = std::make_shared<FragmentError>(queue_sink_state->fragment_id_, queue_sink_state->status_.clone());
        for (const a...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `fragment_error`

```
        LOG_TRACE(fmt::format("Error: {} is sent to notify next fragment", *queue_sink_state->status_.msg_));
        auto fragment_error = std::make_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `fragment_id_`

```
    // if (task_operator_state->operator_type_ == PhysicalOperatorType::kAggregate) {
    //     LOG_WARN(fmt::format("Sink Agg task id {}, fragment i...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `from`

```
            // it means that the downstream has collected enough data,
            // preventing the Queue from Enqueue in data again to avoid redunda...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## G

### `general`

```
        case SinkStateType::kMaterialize: {
            // Output general output
            auto *materialize_sink_state = static_cast<MaterializeSin...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## H

### `has`

```
            // when the Enqueue returns false,
            // it means that the downstream has collected enough data,
            // preventing the Qu...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `here`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## I

### `ImportOperatorState`

```
        case PhysicalOperatorType::kImport: {
            auto *import_output_state = static_cast<ImportOperatorState *>(task_operator_state);
       ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Init`

```

void PhysicalSink::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `InsertOperatorState`

```
        case PhysicalOperatorType::kInsert: {
            auto *insert_output_state = static_cast<InsertOperatorState *>(task_operator_state);
       ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Invalid`

```
    switch (sink_type) {
        case SinkType::kInvalid: {
            return "Invalid";
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `IsMaterialize`

```

    if (!task_operator_state->Complete() && fragment_context->IsMaterialize()) {
        LOG_TRACE("Task not completed");
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `idx`

```
        if (task_operator_state->Complete() && !fragment_context->IsMaterialize()) {
            fragment_data->data_idx_ = std::nullopt;
        }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `import`

```

import :physical_sink;
import :query_context;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `import_output_state`

```
        case PhysicalOperatorType::kImport: {
            auto *import_output_state = static_cast<ImportOperatorState *>(task_operator_state);
       ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_sink.impl;

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_sink.impl;

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `insert_output_state`

```
        case PhysicalOperatorType::kInsert: {
            auto *insert_output_state = static_cast<InsertOperatorState *>(task_operator_state);
       ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `isn`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (queue_sink_state->Error()) {
        LOG_TRACE(fmt::format("Error: {} is sent to notify next fragment", *queue_sink_state->status_.msg_));
   ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `LOG_WARN`

```
    // if (task_operator_state->operator_type_ == PhysicalOperatorType::kAggregate) {
    //     LOG_WARN(fmt::format("Sink Agg task id {}, fragment i...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `LocalQueue`

```
        }
        case SinkType::kLocalQueue: {
            return "LocalQueue";
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `LogicalType`

```
                result_sink_state->result_def_ = {
                    std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `lock`

```
import :fragment_data;
import :data_block;
import :status;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `lock_guard`

```
    {
        std::lock_guard<std::mutex> lock(queue_sink_state->sent_data_mutex_);
        queue_sink_state->sent_data_ = true;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## M

### `MaterializeSinkState`

```
            // Output general output
            auto *materialize_sink_state = static_cast<MaterializeSinkState *>(sink_state);
            FillSinkS...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `MessageSinkState`

```
            // Output message
            auto *message_sink_state = static_cast<MessageSinkState *>(sink_state);
            FillSinkStateFromLastOpe...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `make_shared`

```
                result_sink_state->result_def_ = {
                    std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `materialize_sink_state`

```
            // Output general output
            auto *materialize_sink_state = static_cast<MaterializeSinkState *>(sink_state);
            FillSinkS...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `means`

```
            // when the Enqueue returns false,
            // it means that the downstream has collected enough data,
            // preventing the Qu...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `message`

```
        case SinkStateType::kMessage: {
            // Output message
            auto *message_sink_state = static_cast<MessageSinkState *>(sink_stat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `message_`

```
            // Output message
            auto *message_sink_state = static_cast<MessageSinkState *>(sink_state);
            FillSinkStateFromLastOpe...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `message_sink_state`

```
            // Output message
            auto *message_sink_state = static_cast<MessageSinkState *>(sink_state);
            FillSinkStateFromLastOpe...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_sink.impl;

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `move`

```
            for (auto &data_block : show_output_state->output_) {
                materialize_sink_state->data_block_array_.emplace_back(std::move(dat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `msg_`

```
            auto *import_output_state = static_cast<ImportOperatorState *>(task_operator_state);
            message_sink_state->message_ = std::move(...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `mutex`

```
    {
        std::lock_guard<std::mutex> lock(queue_sink_state->sent_data_mutex_);
        queue_sink_state->sent_data_ = true;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## N

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `next`

```
    if (queue_sink_state->Error()) {
        LOG_TRACE(fmt::format("Error: {} is sent to notify next fragment", *queue_sink_state->status_.msg_));
   ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `next_fragment_queue`

```
        auto fragment_error = std::make_shared<FragmentError>(queue_sink_state->fragment_id_, queue_sink_state->status_.clone());
        for (const a...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `notify`

```
    if (queue_sink_state->Error()) {
        LOG_TRACE(fmt::format("Error: {} is sent to notify next fragment", *queue_sink_state->status_.msg_));
   ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `nullopt`

```
        if (task_operator_state->Complete() && !fragment_context->IsMaterialize()) {
            fragment_data->data_idx_ = std::nullopt;
        }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `nullptr`

```
        auto fragment_data = std::make_shared<FragmentData>(queue_sink_state->fragment_id_,
                                                          ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalSink::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `OptimizeOperatorState`

```
        case PhysicalOperatorType::kOptimize: {
            auto *output_state = static_cast<OptimizeOperatorState *>(task_operator_state);
          ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Output`

```
        case SinkStateType::kMaterialize: {
            // Output general output
            auto *materialize_sink_state = static_cast<MaterializeSin...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `operator`

```
import :query_context;
import :operator_state;
import :physical_operator_type;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator_type;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `operator_type_`

```
void PhysicalSink::FillSinkStateFromLastOperatorState(MaterializeSinkState *materialize_sink_state, OperatorState *task_op_state) {
    switch (task_o...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `output`

```
        case SinkStateType::kMaterialize: {
            // Output general output
            auto *materialize_sink_state = static_cast<MaterializeSin...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `output_`

```
        case PhysicalOperatorType::kShow: {
            ShowOperatorState *show_output_state = static_cast<ShowOperatorState *>(task_op_state);
      ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `output_data_block_count`

```
    }
    size_t output_data_block_count = task_operator_state->data_block_array_.size();
    if (output_data_block_count == 0) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `output_state`

```
        case PhysicalOperatorType::kShow: {
            ShowOperatorState *show_output_state = static_cast<ShowOperatorState *>(task_op_state);
      ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## P

### `PhysicalOperatorToString`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
    switch (task_op_state->operator_type_) {
        case PhysicalOperatorType::kInvalid: {
            UnrecoverableError("Invalid operator");
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `PhysicalSink`

```

void PhysicalSink::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ProjectionOperatorState`

```
        case PhysicalOperatorType::kProjection: {
            ProjectionOperatorState *projection_output_state = static_cast<ProjectionOperatorState *...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `physical_operator_type`

```
import :operator_state;
import :physical_operator_type;
import :fragment_context;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `physical_sink`

```

module infinity_core:physical_sink.impl;

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `prev_op_state_`

```
            auto *materialize_sink_state = static_cast<MaterializeSinkState *>(sink_state);
            FillSinkStateFromLastOperatorState(materialize...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `preventing`

```
            // it means that the downstream has collected enough data,
            // preventing the Queue from Enqueue in data again to avoid redunda...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `projection_output_state`

```
        case PhysicalOperatorType::kProjection: {
            ProjectionOperatorState *projection_output_state = static_cast<ProjectionOperatorState *...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalSink::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Queue`

```
        }
        case SinkType::kLocalQueue: {
            return "LocalQueue";
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `QueueSinkState`

```
        case SinkStateType::kQueue: {
            QueueSinkState *queue_sink_state = static_cast<QueueSinkState *>(sink_state);
            FillSinkSt...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `query_context`

```
import :physical_sink;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `queue_sink_state`

```
        case SinkStateType::kQueue: {
            QueueSinkState *queue_sink_state = static_cast<QueueSinkState *>(sink_state);
            FillSinkSt...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## R

### `ReadCacheState`

```
        case PhysicalOperatorType::kReadCache: {
            auto *read_cache_state = static_cast<ReadCacheState *>(task_op_state);
            if (re...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `RecoverableError`

```
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->operator_type_)));
    ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Remote`

```
        }
        case SinkType::kRemote: {
            return "Remote";
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Result`

```
        }
        case SinkType::kResult: {
            return "Result";
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ResultSinkState`

```
            // Output result
            auto *result_sink_state = static_cast<ResultSinkState *>(sink_state);
            FillSinkStateFromLastOperat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `read`

```
        case PhysicalOperatorType::kReadCache: {
            auto *read_cache_state = static_cast<ReadCacheState *>(task_op_state);
            if (re...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `read_cache_state`

```
        case PhysicalOperatorType::kReadCache: {
            auto *read_cache_state = static_cast<ReadCacheState *>(task_op_state);
            if (re...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `redundant`

```
            // it means that the downstream has collected enough data,
            // preventing the Queue from Enqueue in data again to avoid redunda...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `result`

```
        case SinkStateType::kResult: {
            // Output result
            auto *result_sink_state = static_cast<ResultSinkState *>(sink_state);
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `result_def_`

```
            } else {
                result_sink_state->result_def_ = {
                    std::make_shared<ColumnDef>(0, std::make_shared<DataType>(...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `result_msg_`

```
            auto *import_output_state = static_cast<ImportOperatorState *>(task_operator_state);
            message_sink_state->message_ = std::move(...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `result_sink_state`

```
            // Output result
            auto *result_sink_state = static_cast<ResultSinkState *>(sink_state);
            FillSinkStateFromLastOperat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `return`

```
        case SinkType::kInvalid: {
            return "Invalid";
        }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `returns`

```
        for (const auto &next_fragment_queue : queue_sink_state->fragment_data_queues_) {
            // when the Enqueue returns false,
            /...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `SetComplete`

```
            if (!next_fragment_queue->Enqueue(fragment_data)) {
                task_operator_state->SetComplete();
            }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ShowOperatorState`

```
        case PhysicalOperatorType::kShow: {
            ShowOperatorState *show_output_state = static_cast<ShowOperatorState *>(task_op_state);
      ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Sink`

```

std::string ToString(SinkType sink_type) {
    switch (sink_type) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `SinkState`

```

bool PhysicalSink::Execute(QueryContext *, FragmentContext *fragment_context, SinkState *sink_state) {
    switch (sink_state->state_type_) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `SinkStateType`

```
    switch (sink_state->state_type_) {
        case SinkStateType::kInvalid: {
            UnrecoverableError("Invalid sinker type");
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `SinkType`

```

std::string ToString(SinkType sink_type) {
    switch (sink_type) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `SortOperatorState`

```
        case PhysicalOperatorType::kSort: {
            SortOperatorState *sort_output_state = static_cast<SortOperatorState *>(task_op_state);
      ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `Status`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `SummarySinkState`

```
            // Output summary
            auto *summary_sink_state = static_cast<SummarySinkState *>(sink_state);
            FillSinkStateFromLastOpe...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sent`

```
    if (queue_sink_state->Error()) {
        LOG_TRACE(fmt::format("Error: {} is sent to notify next fragment", *queue_sink_state->status_.msg_));
   ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sent_data_`

```
    {
        std::lock_guard<std::mutex> lock(queue_sink_state->sent_data_mutex_);
        queue_sink_state->sent_data_ = true;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sent_data_mutex_`

```
    {
        std::lock_guard<std::mutex> lock(queue_sink_state->sent_data_mutex_);
        queue_sink_state->sent_data_ = true;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `set`

```
                result_sink_state->result_def_ = {
                    std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `show_output_state`

```
        case PhysicalOperatorType::kShow: {
            ShowOperatorState *show_output_state = static_cast<ShowOperatorState *>(task_op_state);
      ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sink_state`

```

bool PhysicalSink::Execute(QueryContext *, FragmentContext *fragment_context, SinkState *sink_state) {
    switch (sink_state->state_type_) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sink_type`

```

std::string ToString(SinkType sink_type) {
    switch (sink_type) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sinker`

```
        case SinkStateType::kInvalid: {
            UnrecoverableError("Invalid sinker type");
            break;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `size`

```
    }
    size_t output_data_block_count = task_operator_state->data_block_array_.size();
    if (output_data_block_count == 0) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `size_t`

```
    }
    size_t output_data_block_count = task_operator_state->data_block_array_.size();
    if (output_data_block_count == 0) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sort`

```
                } else {
                    UnrecoverableError("Empty sort output");
                }
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sort_output_state`

```
        case PhysicalOperatorType::kSort: {
            SortOperatorState *sort_output_state = static_cast<SortOperatorState *>(task_op_state);
      ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `state_type_`

```
bool PhysicalSink::Execute(QueryContext *, FragmentContext *fragment_context, SinkState *sink_state) {
    switch (sink_state->state_type_) {
        ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `static_cast`

```
            // Output general output
            auto *materialize_sink_state = static_cast<MaterializeSinkState *>(sink_state);
            FillSinkS...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `status`

```
import :data_block;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `status_`

```
            if (!output_state->Ok()) {
                result_sink_state->status_ = std::move(output_state->status_);
            } else {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `string`

```

std::string ToString(SinkType sink_type) {
    switch (sink_type) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `sum_`

```
            summary_sink_state->count_ = delete_operator_state->count_;
            summary_sink_state->sum_ = delete_operator_state->sum_;
          ...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `summary`

```
        case SinkStateType::kSummary: {
            // Output summary
            auto *summary_sink_state = static_cast<SummarySinkState *>(sink_stat...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `summary_sink_state`

```
            // Output summary
            auto *summary_sink_state = static_cast<SummarySinkState *>(sink_state);
            FillSinkStateFromLastOpe...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `supported`

```
        default: {
            Status status = Status::NotSupport(fmt::format("{} isn't supported here.", PhysicalOperatorToString(task_op_state->oper...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `switch`

```
std::string ToString(SinkType sink_type) {
    switch (sink_type) {
        case SinkType::kInvalid: {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## T

### `Task`

```
    if (!task_operator_state->Complete() && fragment_context->IsMaterialize()) {
        LOG_TRACE("Task not completed");
        return;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `ToString`

```

std::string ToString(SinkType sink_type) {
    switch (sink_type) {
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `TopOperatorState`

```
        case PhysicalOperatorType::kTop: {
            auto top_output_state = static_cast<TopOperatorState *>(task_op_state);
            if (top_out...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `task`

```

void PhysicalSink::FillSinkStateFromLastOperatorState(MaterializeSinkState *materialize_sink_state, OperatorState *task_op_state) {
    switch (task_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `task_id_`

```
    // if (task_operator_state->operator_type_ == PhysicalOperatorType::kAggregate) {
    //     LOG_WARN(fmt::format("Sink Agg task id {}, fragment i...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `task_op_state`

```

void PhysicalSink::FillSinkStateFromLastOperatorState(MaterializeSinkState *materialize_sink_state, OperatorState *task_op_state) {
    switch (task_...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `task_operator_state`

```

void PhysicalSink::FillSinkStateFromLastOperatorState(SummarySinkState *summary_sink_state, OperatorState *task_operator_state) {
    switch (task_op...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `that`

```
            // when the Enqueue returns false,
            // it means that the downstream has collected enough data,
            // preventing the Qu...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `top_output_state`

```
        case PhysicalOperatorType::kTop: {
            auto top_output_state = static_cast<TopOperatorState *>(task_op_state);
            if (top_out...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `total_hits_count_`

```
            ProjectionOperatorState *projection_output_state = static_cast<ProjectionOperatorState *>(task_op_state);
            materialize_sink_sta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `total_hits_count_flag_`

```
            ProjectionOperatorState *projection_output_state = static_cast<ProjectionOperatorState *>(task_op_state);
            materialize_sink_sta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `true`

```

bool PhysicalSink::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `type`

```
import :operator_state;
import :physical_operator_type;
import :fragment_context;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case SinkStateType::kInvalid: {
            UnrecoverableError("Invalid sinker type");
            break;
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `UpdateOperatorState`

```
        case PhysicalOperatorType::kUpdate: {
            UpdateOperatorState *update_operator_state = static_cast<UpdateOperatorState *>(task_operato...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `update_operator_state`

```
        case PhysicalOperatorType::kUpdate: {
            UpdateOperatorState *update_operator_state = static_cast<UpdateOperatorState *>(task_operato...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `void`

```

void PhysicalSink::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `when`

```
        for (const auto &next_fragment_queue : queue_sink_state->fragment_data_queues_) {
            // when the Enqueue returns false,
            /...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sink_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
