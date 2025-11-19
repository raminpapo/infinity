# Keywords Index: fragment_context_impl.cpp

**Source:** `src/scheduler/fragment_context_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `AggregateExpression`

```
    for (auto &expr : physical_aggregate->aggregates_) {
        auto agg_expr = std::static_pointer_cast<AggregateExpression>(expr);
        states.p...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `AggregateOperatorState`

```
    }
    return std::make_unique<AggregateOperatorState>(std::move(states));
}
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `AggregateSourceState`

```
            for (i64 task_id = 0; task_id < parallel_count; ++task_id) {
                tasks_[task_id]->source_state_ = std::make_unique<AggregateSo...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Allocate`

```

// Allocate tasks for the fragment and determine the sink and source
void FragmentContext::CreateTasks(i64 cpu_count, i64 operator_count, FragmentCon...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Allow`

```
                if (is_insert_select) {
                    // Allow Project operator in INSERT SELECT case
                    tasks_[0]->source_stat...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `AlterOperatorState`

```
        case PhysicalOperatorType::kAlter: {
            return MakeTaskStateTemplate<AlterOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Append`

```
        for (auto &result_data_block : materialize_sink_state->data_block_array_) {
            result_table->Append(std::move(result_data_block));
  ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `actual`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_context);
            // Use actual query em...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `actual_dimension`

```
            // Use actual query embedding dimension if available (for FDE functions), otherwise use KnnExpression dimension
            i64 actual_dim...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `after`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `agg_expr`

```
    for (auto &expr : physical_aggregate->aggregates_) {
        auto agg_expr = std::static_pointer_cast<AggregateExpression>(expr);
        states.p...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `aggregate_expression`

```
import :plan_fragment;
import :aggregate_expression;
import :expression_state;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `aggregate_function_`

```
        auto agg_expr = std::static_pointer_cast<AggregateExpression>(expr);
        states.push_back(agg_expr->aggregate_function_.InitState());
    ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `aggregate_operator`

```
            // Partition the hash range to each source state
            auto *aggregate_operator = static_cast<PhysicalAggregate *>(first_operator);
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `aggregates_`

```
    std::vector<std::unique_ptr<char[]>> states;
    for (auto &expr : physical_aggregate->aggregates_) {
        auto agg_expr = std::static_pointer_...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `alignment`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `auto`

```

    auto *table_scan_source_state = static_cast<TableScanSourceState *>(source_state);

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `available`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_context);
            // Use actual query em...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `BlockScanTaskCount`

```
    auto *knn_scan_op_state_ptr = static_cast<KnnScanOperatorState *>(operator_state.get());
    const bool execute_block_scan_job = task->TaskID() < ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `BuildTask`

```

void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `back`

```
        auto agg_expr = std::static_pointer_cast<AggregateExpression>(expr);
        states.push_back(agg_expr->aggregate_function_.InitState());
    ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `base_table_ref_`

```
                                                                                              knn_expr->distance_type_,
                              ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `because`

```
                auto *scheduler = query_context_->scheduler();
                LOG_TRACE(fmt::format("Schedule fragment: {} because fragment {} has fi...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `before`

```
                auto *scheduler = query_context_->scheduler();
                LOG_TRACE(fmt::format("Schedule fragment: {} before fragment {} has fin...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `begin`

```
    }
    for (auto iter = plan_fragment_ptr_->GetOperators().begin(); iter != plan_fragment_ptr_->GetOperators().end(); ++iter) {
        LOG_TRACE(f...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `blank`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `block_index`

```
import :expression_state;
import :block_index;
import :table_index_meta;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `block_meta`

```
import :segment_index_meta;
import :block_meta;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `block_metas_`

```
                std::make_unique<KnnScanSharedData>(knn_scan_operator->base_table_ref_,
                                                    std::move(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `blocks_group`

```
            auto *table_scan_operator = (PhysicalTableScan *)first_operator;
            std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> bloc...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `bool`

```
    auto *knn_scan_op_state_ptr = static_cast<KnnScanOperatorState *>(operator_state.get());
    const bool execute_block_scan_job = task->TaskID() < ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `break`

```
                                                      execute_block_scan_job);
            break;
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `build`

```

            // build the input and output state of each operator
            std::unique_ptr<OperatorState> operator_state = MakeTaskState(operator_i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Can`

```
        case SinkStateType::kQueue: {
            UnrecoverableError("Can't get result from Queue sink type.");
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Check`

```
        }
        case PhysicalOperatorType::kCheck: {
            return MakeTaskStateTemplate<CheckOperatorState>(physical_ops[operator_id]);
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CheckOperatorState`

```
        case PhysicalOperatorType::kCheck: {
            return MakeTaskStateTemplate<CheckOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Children`

```
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Children()) {
            CollectTasks(result, ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CollectTasks`

```

void CollectTasks(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr) {
    if (plan_fragment_ptr->GetContext() == nu...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ColumnDef`

```

            std::vector<std::shared_ptr<ColumnDef>> column_defs;
            size_t column_count = materialize_sink_state->column_names_->size();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ColumnIDs`

```
                                                                                                 table_scan_source_state->global_ids_,
               ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CommandOperatorState`

```
        case PhysicalOperatorType::kCommand: {
            return MakeTaskStateTemplate<CommandOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Compact`

```

std::unique_ptr<OperatorState> MakeCompactState(PhysicalCompact *physical_compact, FragmentTask *task, FragmentContext *fragment_ctx) {
    SourceSta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CompactOperatorState`

```
    auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *>(fragment_ctx);
    auto compact_operator_state = std::mak...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CompactSourceState`

```
            for (i64 task_id = 0; task_id < parallel_count; ++task_id) {
                tasks_[task_id]->source_state_ = std::make_unique<CompactSour...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CompactStateData`

```
        auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *>(fragment_context);
        parallel_materialize_fragm...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Connect`

```

            // Connect the input, output state. Connect fragment to its parent if needed
            if (operator_id == operator_count - 1) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ConnectToPrevOutputOpState`

```
                OperatorState *prev_operator_output = task->operator_states_[operator_id + 1].get();
                operator_state->ConnectToPrevOutp...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ConstraintType`

```
                                                                     materialize_sink_state->column_names_->at(col_idx),
                             ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ContextType`

```
    const bool execute_block_scan_job = task->TaskID() < static_cast<i64>(physical_knn_scan->BlockScanTaskCount());
    switch (fragment_ctx->ContextT...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CreateCollectionOperatorState`

```
        case PhysicalOperatorType::kCreateCollection: {
            return MakeTaskStateTemplate<CreateCollectionOperatorState>(physical_ops[operator_...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CreateDatabaseOperatorState`

```
        case PhysicalOperatorType::kCreateDatabase: {
            return MakeTaskStateTemplate<CreateDatabaseOperatorState>(physical_ops[operator_id])...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CreateIndexPrepareOperatorState`

```
        case PhysicalOperatorType::kCreateIndexPrepare: {
            return MakeTaskStateTemplate<CreateIndexPrepareOperatorState>(physical_ops[opera...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CreateState`

```
    for (auto &expr : sort_expressions) {
        expr_states.emplace_back(ExpressionState::CreateState(expr));
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CreateTableOperatorState`

```
        case PhysicalOperatorType::kCreateTable: {
            return MakeTaskStateTemplate<CreateTableOperatorState>(physical_ops[operator_id]);
    ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CreateTasks`

```

    fragment_context->CreateTasks(parallel_size, operator_count, parent_context);

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `CreateViewOperatorState`

```
        case PhysicalOperatorType::kCreateView: {
            return MakeTaskStateTemplate<CreateViewOperatorState>(physical_ops[operator_id]);
      ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `case`

```
    switch (fragment_ctx->ContextType()) {
        case FragmentType::kSerialMaterialize: {
            auto *serial_materialize_fragment_ctx = static...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `char`

```
std::unique_ptr<OperatorState> MakeAggregateState(PhysicalAggregate *physical_aggregate, FragmentTask *task) {
    std::vector<std::unique_ptr<char[]>...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `child`

```
    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Childr...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `child_fragment`

```
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Children()) {
            CollectTasks(result, ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `children`

```
    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Childr...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `clear`

```
            }
            materialize_sink_state->data_block_array_.clear();
            //            result_table->data_blocks_ = std::move(material...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `col_idx`

```
            column_defs.reserve(column_count);
            for (size_t col_idx = 0; col_idx < column_count; ++col_idx) {
                column_defs.e...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `column_count`

```
            std::vector<std::shared_ptr<ColumnDef>> column_defs;
            size_t column_count = materialize_sink_state->column_names_->size();
    ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import explain_statement;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `column_defs`

```

            std::vector<std::shared_ptr<ColumnDef>> column_defs;
            size_t column_count = materialize_sink_state->column_names_->size();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `column_embedding_dimension_`

```
                knn_scan_operator->real_query_embedding_dimension_ > 0 ? knn_scan_operator->real_query_embedding_dimension_ : knn_expr->dimension_;
  ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `column_expression`

```
import :value_expression;
import :column_expression;
import :query_context;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `column_names_`

```
                sink_state->column_types_ = last_operator->GetOutputTypes();
                sink_state->column_names_ = last_operator->GetOutputNames...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `column_types_`

```
                auto sink_state = std::make_unique<MaterializeSinkState>(plan_fragment_ptr_->FragmentID(), task_id);
                sink_state->colum...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `common`

```
        if (task->sink_state_->state_type() != SinkStateType::kMaterialize) {
            UnrecoverableError("Parallel materialized fragment will only...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `compact`

```
import :physical_match_sparse_scan;
import :physical_compact;
import :global_block_id;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `compact_operator`

```
    auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *>(fragment_ctx);
    auto compact_operator_state = std::mak...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `compact_operator_state`

```
    auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *>(fragment_ctx);
    auto compact_operator_state = std::mak...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `compact_state_data`

```
import :create_index_data;
import :compact_state_data;
import :logger;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `compact_state_data_`

```
    auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *>(fragment_ctx);
    auto compact_operator_state = std::mak...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `completed`

```
    if (!TryFinishFragmentInner()) {
        LOG_TRACE(fmt::format("{} tasks in fragment {} are not completed", unfinished_task_n_.load(), fragment_id...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `const`

```

std::unique_ptr<OperatorState> MakeMatchTensorScanState(const PhysicalMatchTensorScan *physical_match_tensor_scan, FragmentTask *task) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `correct`

```
            if ((i64)tasks_.size() != parallel_count) {
                UnrecoverableError(fmt::format("{} task count isn't correct.", PhysicalOperato...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `count`

```
    std::vector<PhysicalOperator *> &fragment_operators = plan_fragment_ptr->GetOperators();
    i64 operator_count = fragment_operators.size();
    i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `count_`

```
            std::shared_ptr<DataTable> result_table = DataTable::MakeResultTable(column_defs);
            result_table->total_hits_count_flag_ = mate...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `counter`

```
        case SinkStateType::kSummary: {
            u64 counter = 0, sum = 0;
            for (size_t i = 0; i < tasks_.size(); ++i) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `cpu_count`

```
// Allocate tasks for the fragment and determine the sink and source
void FragmentContext::CreateTasks(i64 cpu_count, i64 operator_count, FragmentCont...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `cpu_number_limit`

```
    // Set parallel size
    i64 parallel_size = static_cast<i64>(query_context->cpu_number_limit());
    // i64 parallel_size = 1;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `create_index_data`

```
import :merge_knn_data;
import :create_index_data;
import :compact_state_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `current`

```
    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Childr...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## D

### `DataTable`

```

std::shared_ptr<DataTable> SerialMaterializedFragmentCtx::GetResultInternal() {
    // Only one sink state
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("FragmentContext");
#endif
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DeleteOperatorState`

```
        case PhysicalOperatorType::kDelete: {
            return MakeTaskStateTemplate<DeleteOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Determine`

```

    // Determine which type of source state.
    MakeSourceState(parallel_count);
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DropCollectionOperatorState`

```
        case PhysicalOperatorType::kDropCollection: {
            return MakeTaskStateTemplate<DropCollectionOperatorState>(physical_ops[operator_id])...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DropDatabaseOperatorState`

```
        case PhysicalOperatorType::kDropDatabase: {
            return MakeTaskStateTemplate<DropDatabaseOperatorState>(physical_ops[operator_id]);
  ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DropIndexOperatorState`

```
        case PhysicalOperatorType::kDropIndex: {
            return MakeTaskStateTemplate<DropIndexOperatorState>(physical_ops[operator_id]);
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DropTableOperatorState`

```
        case PhysicalOperatorType::kDropTable: {
            return MakeTaskStateTemplate<DropTableOperatorState>(physical_ops[operator_id]);
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DropViewOperatorState`

```
        case PhysicalOperatorType::kDropView: {
            return MakeTaskStateTemplate<DropViewOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `DumpFragmentCtx`

```

void FragmentContext::DumpFragmentCtx() {
    for (auto &task : tasks_) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `data`

```
import :physical_operator_type;
import :table_scan_function_data;
import :match_tensor_scan_function_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `data_block`

```
import :data_table;
import :data_block;
import :physical_merge_knn;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `data_block_array_`

```
            result_table->total_hits_count_ = materialize_sink_state->total_hits_count_;
            for (auto &data_block : materialize_sink_state->d...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `data_blocks_`

```
                result_table->UpdateRowCount(data_block->row_count());
                result_table->data_blocks_.emplace_back(std::move(data_block));...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `data_table`

```
import :physical_sink;
import :data_table;
import :data_block;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Invalid fragment type.");
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `determine`

```

// Allocate tasks for the fragment and determine the sink and source
void FragmentContext::CreateTasks(i64 cpu_count, i64 operator_count, FragmentCon...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `dimension`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_context);
            // Use actual query em...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `dimension_`

```
            i64 actual_dimension =
                knn_scan_operator->real_query_embedding_dimension_ > 0 ? knn_scan_operator->real_query_embedding_di...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `distance_type_`

```
                                                                                              knn_expr->embedding_data_type_,
                        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `dynamic_cast`

```
            for (size_t i = 0; i < tasks_.size(); ++i) {
                auto summaryState = dynamic_cast<SummarySinkState *>(tasks_[i]->sink_state_.g...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## E

### `EmptySourceState`

```
                // Only one operator and it's project
                tasks_[0]->source_state_ = std::make_unique<EmptySourceState>();
            } e...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Error`

```
    if (source_state->state_type_ != SourceStateType::kTableScan) {
        UnrecoverableError("Expect table scan source state");
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Expect`

```
    if (source_state->state_type_ != SourceStateType::kTableScan) {
        UnrecoverableError("Expect table scan source state");
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ExplainOperatorState`

```
        case PhysicalOperatorType::kExplain: {
            return MakeTaskStateTemplate<ExplainOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ExplainType`

```

            if (explain_op->explain_type() == ExplainType::kPipeline or explain_op->explain_type() == ExplainType::kAnalyze) {
                Collec...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ExportOperatorState`

```
        case PhysicalOperatorType::kExport: {
            return MakeTaskStateTemplate<ExportOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ExpressionState`

```
    for (auto &expr : sort_expressions) {
        expr_states.emplace_back(ExpressionState::CreateState(expr));
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `each`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `elements`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `else`

```
                source_state->SetNextOpState(operator_state.get());
            } else {
                // not the first operator, set current input ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `embedding`

```
                                                                                              knn_expr->topn_,
                                       ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `embedding_data_type_`

```
                                                                                              knn_expr->topn_,
                                       ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `emplace_back`

```
    for (auto &expr : sort_expressions) {
        expr_states.emplace_back(ExpressionState::CreateState(expr));
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("FragmentContext");
#endif
}
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `end_`

```
            for (i64 task_id = 0; task_id < parallel_count; ++task_id) {
                tasks_[task_id]->source_state_ = std::make_unique<AggregateSo...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("FragmentContext");
#endif
}
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `error`

```
        std::shared_ptr<DataTable> result_table = DataTable::MakeEmptyResultTable();
        result_table->SetResultMsg(std::make_unique<std::string>(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `execute_block_scan_job`

```
    auto *knn_scan_op_state_ptr = static_cast<KnnScanOperatorState *>(operator_state.get());
    const bool execute_block_scan_job = task->TaskID() < ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `explain_op`

```
            std::vector<std::shared_ptr<std::string>> result;
            auto *explain_op = static_cast<PhysicalExplain *>(fragment_operators[0]);

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `explain_statement`

```
import column_def;
import explain_statement;
import global_resource_usage;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `explain_type`

```

            if (explain_op->explain_type() == ExplainType::kPipeline or explain_op->explain_type() == ExplainType::kAnalyze) {
                Collec...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `expr_states`

```
    auto operator_state = std::make_unique<SortOperatorState>();
    auto &expr_states = operator_state->expr_states_;
    auto &sort_expressions = (s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `expr_states_`

```
    auto operator_state = std::make_unique<SortOperatorState>();
    auto &expr_states = operator_state->expr_states_;
    auto &sort_expressions = (s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `expression_state`

```
import :aggregate_expression;
import :expression_state;
import :block_index;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## F

### `FDE`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_context);
            // Use actual query em...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FilterOperatorState`

```
        case PhysicalOperatorType::kFilter: {
            return MakeTaskStateTemplate<FilterOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FlushOperatorState`

```
        case PhysicalOperatorType::kFlush: {
            return MakeTaskStateTemplate<FlushOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Fragment`

```

std::unique_ptr<OperatorState> MakeTableScanState(PhysicalTableScan *physical_table_scan, FragmentTask *task) {
    SourceState *source_state = task-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FragmentContext`

```

std::unique_ptr<OperatorState> MakeKnnScanState(PhysicalKnnScan *physical_knn_scan, FragmentTask *task, FragmentContext *fragment_ctx) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FragmentID`

```

        fragment_header += std::to_string(plan_fragment_ptr->FragmentID());
        fragment_header += " * ";
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FragmentTask`

```

std::unique_ptr<OperatorState> MakeTableScanState(PhysicalTableScan *physical_table_scan, FragmentTask *task) {
    SourceState *source_state = task-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FragmentTaskStatus2String`

```
    for (auto &task : tasks_) {
        LOG_TRACE(fmt::format("Task id: {}, status: {}", task->TaskID(), FragmentTaskStatus2String(task->status())));
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FragmentType`

```
    switch (fragment_ctx->ContextType()) {
        case FragmentType::kSerialMaterialize: {
            auto *serial_materialize_fragment_ctx = static...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `FusionOperatorState`

```
        case PhysicalOperatorType::kFusion: {
            return MakeTaskStateTemplate<FusionOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fake`

```
    auto *merge_knn_op_state_ptr = static_cast<MergeKnnOperatorState *>(operator_state.get());
    // Set fake parallel number here. It will be set in...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `false`

```
        if (fragment_type_ == FragmentType::kParallelStream) {
            bool sent_data = false;
            for (auto &task : tasks_) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `finished`

```
    : notifier_(notifier), plan_fragment_ptr_(plan_fragment_ptr), query_context_(query_context), fragment_type_(plan_fragment_ptr->GetFragmentType()),...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `first`

```
            if (operator_id != physical_ops.size() - 1) {
                UnrecoverableError("Table scan operator must be the first operator of the fr...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `first_materialize_sink_state`

```

    auto *first_materialize_sink_state = static_cast<MaterializeSinkState *>(tasks_[0]->sink_state_.get());
    std::vector<std::shared_ptr<ColumnDef...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `first_operator`

```
void FragmentContext::MakeSourceState(i64 parallel_count) {
    PhysicalOperator *first_operator = this->GetOperators().back();
    switch (first_oper...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Not support {} now", PhysicalOperatorToString(physical_ops[operator_id]->operator_type(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Not support {} now", PhysicalOperatorToString(physical_ops[operator_id]->operator_type(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment`

```

module infinity_core:fragment_context.impl;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_context`

```

module infinity_core:fragment_context.impl;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_ctx`

```

std::unique_ptr<OperatorState> MakeKnnScanState(PhysicalKnnScan *physical_knn_scan, FragmentTask *task, FragmentContext *fragment_ctx) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_data_queues_`

```
                                next_fragment_source_state->SetTaskNum(fragment_context->plan_fragment_ptr_->FragmentID(), real_parallel_size);
      ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_header`

```
    {
        std::string fragment_header = "Fragment #";

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_id`

```
bool FragmentContext::TryFinishFragment() {
    auto fragment_id = plan_fragment_ptr_->FragmentID();
    auto parent_plan_fragments = plan_fragment_pt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_operators`

```
void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
 ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_task`

```
import :fragment_context;
import :fragment_task;
import :infinity_exception;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `fragment_type_`

```
FragmentContext::FragmentContext(PlanFragment *plan_fragment_ptr, QueryContext *query_context, Notifier *notifier)
    : notifier_(notifier), plan_fra...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `from`

```
        case SinkStateType::kQueue: {
            UnrecoverableError("Can't get result from Queue sink type.");
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `front`

```
    PhysicalOperator *first_operator = this->GetOperators().back();
    PhysicalOperator *last_operator = this->GetOperators().front();
    switch (la...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `functions`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_context);
            // Use actual query em...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## G

### `GetBlockIndex`

```
    auto *table_scan_op_state_ptr = static_cast<TableScanOperatorState *>(operator_state.get());
    table_scan_op_state_ptr->table_scan_function_data...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetContext`

```
void CollectTasks(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr) {
    if (plan_fragment_ptr->GetContext() == nul...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetFragmentType`

```
    std::unique_ptr<FragmentContext> fragment_context = nullptr;
    switch (plan_fragment_ptr->GetFragmentType()) {
        case FragmentType::kInval...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetHashRanges`

```
            auto *aggregate_operator = static_cast<PhysicalAggregate *>(first_operator);
            std::vector<HashRange> hash_range = aggregate_ope...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetKnnThreshold`

```
    operator_state->match_tensor_scan_function_data_ =
        std::make_unique<MatchTensorScanFunctionData>(physical_match_tensor_scan->GetTopN(), ph...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetOperators`

```
void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
 ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetOutputNames`

```
                sink_state->column_types_ = last_operator->GetOutputTypes();
                sink_state->column_names_ = last_operator->GetOutputNames...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetOutputTypes`

```
                auto sink_state = std::make_unique<MaterializeSinkState>(plan_fragment_ptr_->FragmentID(), task_id);
                sink_state->colum...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetParents`

```
    auto fragment_id = plan_fragment_ptr_->FragmentID();
    auto parent_plan_fragments = plan_fragment_ptr_->GetParents();

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetResultInternal`

```

std::shared_ptr<DataTable> SerialMaterializedFragmentCtx::GetResultInternal() {
    // Only one sink state
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetSinkNode`

```

PhysicalSink *FragmentContext::GetSinkOperator() const { return plan_fragment_ptr_->GetSinkNode(); }

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetSinkOperator`

```

PhysicalSink *FragmentContext::GetSinkOperator() const { return plan_fragment_ptr_->GetSinkNode(); }

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetSortExpressions`

```
    auto &expr_states = operator_state->expr_states_;
    auto &sort_expressions = (static_cast<PhysicalSort *>(physical_op))->GetSortExpressions();
 ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetSourceNode`

```

PhysicalSource *FragmentContext::GetSourceOperator() const { return plan_fragment_ptr_->GetSourceNode(); }

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetSourceOperator`

```

PhysicalSource *FragmentContext::GetSourceOperator() const { return plan_fragment_ptr_->GetSourceNode(); }

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GetTopN`

```
    operator_state->match_tensor_scan_function_data_ =
        std::make_unique<MatchTensorScanFunctionData>(physical_match_tensor_scan->GetTopN(), ph...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GlobalBlockID`

```
            auto *table_scan_operator = (PhysicalTableScan *)first_operator;
            std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> bloc...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FragmentContext");
#endif
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `get`

```
std::unique_ptr<OperatorState> MakeTableScanState(PhysicalTableScan *physical_table_scan, FragmentTask *task) {
    SourceState *source_state = task->...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `global_block_id`

```
import :physical_compact;
import :global_block_id;
import :knn_expression;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `global_ids_`

```
    table_scan_op_state_ptr->table_scan_function_data_ = std::make_unique<TableScanFunctionData>(physical_table_scan->GetBlockIndex(),
               ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `global_resource_usage`

```
import explain_statement;
import global_resource_usage;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## H

### `HasChild`

```

    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `HashOperatorState`

```
        case PhysicalOperatorType::kHash: {
            return MakeTaskStateTemplate<HashOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `HashRange`

```
            auto *aggregate_operator = static_cast<PhysicalAggregate *>(first_operator);
            std::vector<HashRange> hash_range = aggregate_ope...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `has`

```
                if (parent_context != nullptr) {
                    // this fragment has parent fragment, which means the sink node of current fragme...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `hash`

```

            // Partition the hash range to each source state
            auto *aggregate_operator = static_cast<PhysicalAggregate *>(first_operator);
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `hash_range`

```
            auto *aggregate_operator = static_cast<PhysicalAggregate *>(first_operator);
            std::vector<HashRange> hash_range = aggregate_ope...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `have`

```
    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Childr...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `here`

```
    auto *merge_knn_op_state_ptr = static_cast<MergeKnnOperatorState *>(operator_state.get());
    // Set fake parallel number here. It will be set in...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
      unfinished_child_n_(plan_fragment_ptr->Children().size()) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FragmentContext");
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `INSERT`

```
            } else {
                // Check if this is part of an INSERT SELECT operation
                bool is_insert_select = false;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Ignore`

```

    if (tasks_[0]->sink_state_->Ignore()) {
        std::shared_ptr<DataTable> result_table = DataTable::MakeEmptyResultTable();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ImportOperatorState`

```
        case PhysicalOperatorType::kImport: {
            return MakeTaskStateTemplate<ImportOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FragmentContext");
#endif
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `IncreaseTask`

```
            tasks_.emplace_back(std::make_unique<FragmentTask>(this, 0, operator_count));
            IncreaseTask();
            break;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `IndexScanOperatorState`

```
    auto *index_scan_source_state = static_cast<IndexScanSourceState *>(source_state);
    return std::make_unique<IndexScanOperatorState>(std::move(i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `IndexScanSourceState`

```
    }
    auto *index_scan_source_state = static_cast<IndexScanSourceState *>(source_state);
    return std::make_unique<IndexScanOperatorState>(std::...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `InitCompactFragmentContext`

```

size_t InitCompactFragmentContext(PhysicalCompact *compact_operator, FragmentContext *fragment_context, FragmentContext *parent_context) {
    if (pa...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `InitKnnScanFragmentContext`

```

size_t InitKnnScanFragmentContext(PhysicalKnnScan *knn_scan_operator, FragmentContext *fragment_context, QueryContext *query_context) {

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `InitState`

```
        auto agg_expr = std::static_pointer_cast<AggregateExpression>(expr);
        states.push_back(agg_expr->aggregate_function_.InitState());
    ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Insert`

```
        }
        case PhysicalOperatorType::kInsert: {
            return MakeTaskStateTemplate<InsertOperatorState>(physical_ops[operator_id]);
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `InsertOperatorState`

```
        case PhysicalOperatorType::kInsert: {
            return MakeTaskStateTemplate<InsertOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError("Invalid fragment type.");
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `i64`

```
    auto *knn_scan_op_state_ptr = static_cast<KnnScanOperatorState *>(operator_state.get());
    const bool execute_block_scan_job = task->TaskID() < ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ifdef`

```
      unfinished_child_n_(plan_fragment_ptr->Children().size()) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FragmentContext");
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `import`

```

import :fragment_context;
import :fragment_task;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `index`

```
import :physical_table_scan;
import :physical_index_scan;
import :physical_knn_scan;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `index_scan_operator`

```
            // Partition the hash range to each source state
            auto *index_scan_operator = (PhysicalIndexScan *)first_operator;
            ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `index_scan_source_state`

```
    }
    auto *index_scan_source_state = static_cast<IndexScanSourceState *>(source_state);
    return std::make_unique<IndexScanOperatorState>(std::...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:fragment_context.impl;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:fragment_context.impl;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `infinity_exception`

```
import :fragment_task;
import :infinity_exception;
import :operator_state;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `input`

```

            // build the input and output state of each operator
            std::unique_ptr<OperatorState> operator_state = MakeTaskState(operator_i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `is_insert_select`

```
                // Check if this is part of an INSERT SELECT operation
                bool is_insert_select = false;
                for (const auto ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `isn`

```
            if ((i64)tasks_.size() != parallel_count) {
                UnrecoverableError(fmt::format("{} task count isn't correct.", PhysicalOperato...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `iter`

```
    }
    for (auto iter = plan_fragment_ptr_->GetOperators().begin(); iter != plan_fragment_ptr_->GetOperators().end(); ++iter) {
        LOG_TRACE(f...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `its`

```

            // Connect the input, output state. Connect fragment to its parent if needed
            if (operator_id == operator_count - 1) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `KnnExpression`

```
std::unique_ptr<OperatorState> MakeMergeKnnState(PhysicalMergeKnn *physical_merge_knn, FragmentTask *task) {
    KnnExpression *knn_expr = physical_me...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `KnnScanFunctionData`

```
            knn_scan_op_state_ptr->knn_scan_function_data_ =
                std::make_unique<KnnScanFunctionData>(serial_materialize_fragment_ctx->kn...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `KnnScanOperatorState`

```

    std::unique_ptr<OperatorState> operator_state = std::make_unique<KnnScanOperatorState>();
    auto *knn_scan_op_state_ptr = static_cast<KnnScanOp...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `KnnScanSharedData`

```
            serial_materialize_fragment_ctx->knn_scan_shared_data_ =
                std::make_unique<KnnScanSharedData>(knn_scan_operator->base_table...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `KnnScanSourceState`

```
            for (size_t task_id = 0; static_cast<i64>(task_id) < parallel_count; ++task_id) {
                tasks_[task_id]->source_state_ = std::ma...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn`

```
import :match_sparse_scan_function_data;
import :knn_scan_data;
import :physical_table_scan;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_expr`

```
import :global_block_id;
import :knn_expression;
import :value_expression;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_expression`

```
import :global_block_id;
import :knn_expression;
import :value_expression;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_expression_`

```
std::unique_ptr<OperatorState> MakeMergeKnnState(PhysicalMergeKnn *physical_merge_knn, FragmentTask *task) {
    KnnExpression *knn_expr = physical_me...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_scan_data`

```
import :match_sparse_scan_function_data;
import :knn_scan_data;
import :physical_table_scan;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_scan_function_data_`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_ctx);
            knn_scan_op_state_ptr->knn...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_scan_op_state_ptr`

```
    std::unique_ptr<OperatorState> operator_state = std::make_unique<KnnScanOperatorState>();
    auto *knn_scan_op_state_ptr = static_cast<KnnScanOpe...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_scan_operator`

```

size_t InitKnnScanFragmentContext(PhysicalKnnScan *knn_scan_operator, FragmentContext *fragment_context, QueryContext *query_context) {

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `knn_scan_shared_data_`

```
            knn_scan_op_state_ptr->knn_scan_function_data_ =
                std::make_unique<KnnScanFunctionData>(serial_materialize_fragment_ctx->kn...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (!TryFinishFragmentInner()) {
        LOG_TRACE(fmt::format("{} tasks in fragment {} are not completed", unfinished_task_n_.load(), fragment_id...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `LimitOperatorState`

```
        case PhysicalOperatorType::kLimit: {
            return MakeTaskStateTemplate<LimitOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `last`

```
            if (operator_id == 0) {
                UnrecoverableError("Table scan shouldn't be the last operator of the fragment.");
            }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `last_operator`

```
    PhysicalOperator *first_operator = this->GetOperators().back();
    PhysicalOperator *last_operator = this->GetOperators().front();
    switch (la...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `load`

```
    if (!TryFinishFragmentInner()) {
        LOG_TRACE(fmt::format("{} tasks in fragment {} are not completed", unfinished_task_n_.load(), fragment_id...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `lock`

```
import :physical_compact;
import :global_block_id;
import :knn_expression;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `lock_guard`

```
                    {
                        std::lock_guard<std::mutex> lock(queue_sink_state->sent_data_mutex_);
                        if (queue_...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `logger`

```
import :compact_state_data;
import :logger;
import :task_scheduler;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## M

### `MakeAggregateState`

```

std::unique_ptr<OperatorState> MakeAggregateState(PhysicalAggregate *physical_aggregate, FragmentTask *task) {
    std::vector<std::unique_ptr<char[]...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeCompactState`

```

std::unique_ptr<OperatorState> MakeCompactState(PhysicalCompact *physical_compact, FragmentTask *task, FragmentContext *fragment_ctx) {
    SourceSta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeEmptyResultTable`

```
    if (tasks_[0]->sink_state_->Ignore()) {
        std::shared_ptr<DataTable> result_table = DataTable::MakeEmptyResultTable();
        result_table-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeIndexScanState`

```

std::unique_ptr<OperatorState> MakeIndexScanState(PhysicalIndexScan *physical_index_scan, FragmentTask *task) {
    SourceState *source_state = task-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeKnnScanState`

```

std::unique_ptr<OperatorState> MakeKnnScanState(PhysicalKnnScan *physical_knn_scan, FragmentTask *task, FragmentContext *fragment_ctx) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeMatchSparseScanState`

```

std::unique_ptr<OperatorState> MakeMatchSparseScanState(const PhysicalMatchSparseScan *physical_match_sparse_scan, FragmentTask *task) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeMatchTensorScanState`

```

std::unique_ptr<OperatorState> MakeMatchTensorScanState(const PhysicalMatchTensorScan *physical_match_tensor_scan, FragmentTask *task) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeMergeKnnState`

```

std::unique_ptr<OperatorState> MakeMergeKnnState(PhysicalMergeKnn *physical_merge_knn, FragmentTask *task) {
    KnnExpression *knn_expr = physical_m...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeMergeMatchSparseState`

```

std::unique_ptr<OperatorState> MakeMergeMatchSparseState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<MergeMatchSparse...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeMergeMatchTensorState`

```

std::unique_ptr<OperatorState> MakeMergeMatchTensorState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<MergeMatchTensor...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeMergeTopState`

```

std::unique_ptr<OperatorState> MakeMergeTopState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<MergeTopOperatorState>()...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeResultTable`

```

            std::shared_ptr<DataTable> result_table = DataTable::MakeResultTable(column_defs);
            result_table->total_hits_count_flag_ = mat...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeSinkState`

```

void FragmentContext::MakeSinkState(i64 parallel_count) {
    PhysicalOperator *first_operator = this->GetOperators().back();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeSortState`

```

std::unique_ptr<OperatorState> MakeSortState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<SortOperatorState>();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeSourceState`

```

void FragmentContext::MakeSourceState(i64 parallel_count) {
    PhysicalOperator *first_operator = this->GetOperators().back();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeSummaryResultTable`

```
            }
            std::shared_ptr<DataTable> result_table = DataTable::MakeSummaryResultTable(counter, sum);
            return result_table;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeTableScanState`

```

std::unique_ptr<OperatorState> MakeTableScanState(PhysicalTableScan *physical_table_scan, FragmentTask *task) {
    SourceState *source_state = task-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeTaskState`

```
template <typename OperatorStateType>
std::unique_ptr<OperatorState> MakeTaskStateTemplate(PhysicalOperator *physical_op) {

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeTaskStateTemplate`

```
template <typename OperatorStateType>
std::unique_ptr<OperatorState> MakeTaskStateTemplate(PhysicalOperator *physical_op) {

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MakeTopState`

```

std::unique_ptr<OperatorState> MakeTopState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<TopOperatorState>();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchOperatorState`

```
        case PhysicalOperatorType::kMatch: {
            return MakeTaskStateTemplate<MatchOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchSparseScanFunctionData`

```
    operator_state->match_sparse_scan_function_data_ =
        MatchSparseScanFunctionData(match_sparse_scan_source_state->global_ids_, match_sparse_s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchSparseScanOperatorState`

```
    SourceState *source_state = task->source_state_.get();
    auto operator_state = std::make_unique<MatchSparseScanOperatorState>();
    auto *match...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchSparseScanSourceState`

```
    auto operator_state = std::make_unique<MatchSparseScanOperatorState>();
    auto *match_sparse_scan_source_state = static_cast<MatchSparseScanSour...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchTensorScan`

```

std::unique_ptr<OperatorState> MakeMatchTensorScanState(const PhysicalMatchTensorScan *physical_match_tensor_scan, FragmentTask *task) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchTensorScanFunctionData`

```
    operator_state->match_tensor_scan_function_data_ =
        std::make_unique<MatchTensorScanFunctionData>(physical_match_tensor_scan->GetTopN(), ph...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchTensorScanOperatorState`

```
    }
    auto operator_state = std::make_unique<MatchTensorScanOperatorState>();
    operator_state->match_tensor_scan_function_data_ =
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MatchTensorScanSourceState`

```
            for (i64 task_id = 0; task_id < parallel_count; ++task_id) {
                tasks_[task_id]->source_state_ = std::make_unique<MatchTensor...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Materialize`

```
    switch (fragment_ctx->ContextType()) {
        case FragmentType::kSerialMaterialize: {
            auto *serial_materialize_fragment_ctx = static...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MaterializeSinkState`

```
            for (u64 task_id = 0; static_cast<i64>(task_id) < parallel_count; ++task_id) {
                auto sink_state = std::make_unique<Material...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeAggregateOperatorState`

```
        case PhysicalOperatorType::kMergeAggregate: {
            return MakeTaskStateTemplate<MergeAggregateOperatorState>(physical_ops[operator_id])...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeHashOperatorState`

```
        case PhysicalOperatorType::kMergeHash: {
            return MakeTaskStateTemplate<MergeHashOperatorState>(physical_ops[operator_id]);
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeKnnFunctionData`

```
    // Set fake parallel number here. It will be set in SetMergeKnnState
    merge_knn_op_state_ptr->merge_knn_function_data_ = std::make_shared<Merge...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeKnnOperatorState`

```
    KnnExpression *knn_expr = physical_merge_knn->knn_expression_.get();
    auto operator_state = std::make_unique<MergeKnnOperatorState>();
    auto...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeLimitOperatorState`

```
        case PhysicalOperatorType::kMergeLimit: {
            return MakeTaskStateTemplate<MergeLimitOperatorState>(physical_ops[operator_id]);
      ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeMatchSparseOperatorState`

```
std::unique_ptr<OperatorState> MakeMergeMatchSparseState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<MergeMatchSparseO...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeMatchTensorOperatorState`

```
std::unique_ptr<OperatorState> MakeMergeMatchTensorState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<MergeMatchTensorO...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeParallelAggregateOperatorState`

```
        case PhysicalOperatorType::kMergeParallelAggregate: {
            return MakeTaskStateTemplate<MergeParallelAggregateOperatorState>(physical_o...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeSortOperatorState`

```
        case PhysicalOperatorType::kMergeSort: {
            return MakeTaskStateTemplate<MergeSortOperatorState>(physical_ops[operator_id]);
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MergeTopOperatorState`

```
std::unique_ptr<OperatorState> MakeMergeTopState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<MergeTopOperatorState>();...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `MessageSinkState`

```

            tasks_[0]->sink_state_ = std::make_unique<MessageSinkState>();
            break;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `make_shared`

```
    // Set fake parallel number here. It will be set in SetMergeKnnState
    merge_knn_op_state_ptr->merge_knn_function_data_ = std::make_shared<Merge...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `make_unique`

```

    return std::make_unique<OperatorStateType>();
}
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `match_sparse_scan_function_data`

```
import :match_tensor_scan_function_data;
import :match_sparse_scan_function_data;
import :knn_scan_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `match_sparse_scan_function_data_`

```
    auto *match_sparse_scan_source_state = static_cast<MatchSparseScanSourceState *>(source_state);
    operator_state->match_sparse_scan_function_dat...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `match_sparse_scan_operator`

```
            }
            auto *match_sparse_scan_operator = static_cast<PhysicalMatchSparseScan *>(first_operator);
            std::vector<std::shar...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `match_sparse_scan_source_state`

```
    auto operator_state = std::make_unique<MatchSparseScanOperatorState>();
    auto *match_sparse_scan_source_state = static_cast<MatchSparseScanSour...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `match_tensor_scan_function_data`

```
import :table_scan_function_data;
import :match_tensor_scan_function_data;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `match_tensor_scan_function_data_`

```
    auto operator_state = std::make_unique<MatchTensorScanOperatorState>();
    operator_state->match_tensor_scan_function_data_ =
        std::make_u...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `materialize_sink_state`

```
        case SinkStateType::kMaterialize: {
            auto *materialize_sink_state = static_cast<MaterializeSinkState *>(tasks_[0]->sink_state_.get(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `materialized`

```
    if (fragment_ctx->ContextType() != FragmentType::kParallelMaterialize) {
        UnrecoverableError("Compact operator should be in parallel materi...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `means`

```
                if (parent_context != nullptr) {
                    // this fragment has parent fragment, which means the sink node of current fragme...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `merge_knn_data`

```
import :physical_merge_knn;
import :merge_knn_data;
import :create_index_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `merge_knn_function_data_`

```
    // Set fake parallel number here. It will be set in SetMergeKnnState
    merge_knn_op_state_ptr->merge_knn_function_data_ = std::make_shared<Merge...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `merge_knn_op_state_ptr`

```
    auto operator_state = std::make_unique<MergeKnnOperatorState>();
    auto *merge_knn_op_state_ptr = static_cast<MergeKnnOperatorState *>(operator_...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `message`

```
        case SinkStateType::kMessage: {
            auto *message_sink_state = static_cast<MessageSinkState *>(tasks_[0]->sink_state_.get());
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `message_`

```
        case SinkStateType::kMessage: {
            auto *message_sink_state = static_cast<MessageSinkState *>(tasks_[0]->sink_state_.get());
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `message_sink_state`

```
        case SinkStateType::kMessage: {
            auto *message_sink_state = static_cast<MessageSinkState *>(tasks_[0]->sink_state_.get());
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `min`

```

// Allocate tasks for the fragment and determine the sink and source
void FragmentContext::CreateTasks(i64 cpu_count, i64 operator_count, FragmentCon...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `module`

```

module infinity_core:fragment_context.impl;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `move`

```
    auto *index_scan_source_state = static_cast<IndexScanSourceState *>(source_state);
    return std::make_unique<IndexScanOperatorState>(std::move(i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `must`

```
            if (operator_id != physical_ops.size() - 1) {
                UnrecoverableError("Table scan operator must be the first operator of the fr...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `mutex`

```
                    {
                        std::lock_guard<std::mutex> lock(queue_sink_state->sent_data_mutex_);
                        if (queue_...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## N

### `NOTE`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Not`

```
        default: {
            UnrecoverableError(fmt::format("Not support {} now", PhysicalOperatorToString(physical_ops[operator_id]->operator_type(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Notifier`

```

void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `needed`

```

            // Connect the input, output state. Connect fragment to its parent if needed
            if (operator_id == operator_count - 1) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `next_fragment_source_state`

```
                            for (const auto &next_fragment_task : parent_context->Tasks()) {
                                auto *next_fragment_sourc...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `next_fragment_task`

```
                            auto *queue_sink_state = static_cast<QueueSinkState *>(sink_state);
                            for (const auto &next_frag...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `node`

```
                if (parent_context != nullptr) {
                    // this fragment has parent fragment, which means the sink node of current fragme...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `notifier`

```

void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `notifier_`

```
FragmentContext::FragmentContext(PlanFragment *plan_fragment_ptr, QueryContext *query_context, Notifier *notifier)
    : notifier_(notifier), plan_fra...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `now`

```
        default: {
            UnrecoverableError(fmt::format("Not support {} now", PhysicalOperatorToString(physical_ops[operator_id]->operator_type(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `nullptr`

```
    }
    return nullptr;
}
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `number`

```
    auto *merge_knn_op_state_ptr = static_cast<MergeKnnOperatorState *>(operator_state.get());
    // Set fake parallel number here. It will be set in...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## O

### `Only`

```
            if (this->GetOperators().size() == 1) {
                // Only one operator and it's project
                tasks_[0]->source_state_ = s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Operator`

```

template <typename OperatorStateType>
std::unique_ptr<OperatorState> MakeTaskStateTemplate(PhysicalOperator *physical_op) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `OperatorState`

```

template <typename OperatorStateType>
std::unique_ptr<OperatorState> MakeTaskStateTemplate(PhysicalOperator *physical_op) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `OperatorStateType`

```

template <typename OperatorStateType>
std::unique_ptr<OperatorState> MakeTaskStateTemplate(PhysicalOperator *physical_op) {
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `OptimizeOperatorState`

```
        case PhysicalOperatorType::kOptimize: {
            return MakeTaskStateTemplate<OptimizeOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `one`

```
            if (this->GetOperators().size() == 1) {
                // Only one operator and it's project
                tasks_[0]->source_state_ = s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `only`

```
                if (tasks_.size() != 1) {
                    UnrecoverableError("SerialMaterialize type fragment should only have 1 task.");
        ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operation`

```
            } else {
                // Check if this is part of an INSERT SELECT operation
                bool is_insert_select = false;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operator`

```
import :infinity_exception;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operator_count`

```
    std::vector<PhysicalOperator *> &fragment_operators = plan_fragment_ptr->GetOperators();
    i64 operator_count = fragment_operators.size();
    i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operator_id`

```
std::unique_ptr<OperatorState>
MakeTaskState(size_t operator_id, const std::vector<PhysicalOperator *> &physical_ops, FragmentTask *task, FragmentCont...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operator_state`

```
import :infinity_exception;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operator_states_`

```
                // not the first operator, set current input to previous output
                OperatorState *prev_operator_output = task->operator_s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :table_scan_function_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `operators`

```
void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
 ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `opt_params_`

```
                                                    std::move(knn_scan_operator->segment_index_metas_),
                                              ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `otherwise`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_context);
            // Use actual query em...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `output`

```

            // build the input and output state of each operator
            std::unique_ptr<OperatorState> operator_state = MakeTaskState(operator_i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## P

### `Parallel`

```
        }
        case FragmentType::kParallelMaterialize: {
            auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFra...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ParallelAggregateOperatorState`

```
        case PhysicalOperatorType::kParallelAggregate: {
            return MakeTaskStateTemplate<ParallelAggregateOperatorState>(physical_ops[operato...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ParallelMaterializedFragmentCtx`

```
        case FragmentType::kParallelMaterialize: {
            auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ParallelStreamFragmentCtx`

```
        case FragmentType::kParallelStream: {
            fragment_context = std::make_unique<ParallelStreamFragmentCtx>(plan_fragment_ptr, query_cont...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Partition`

```

            // Partition the hash range to each source state
            auto *aggregate_operator = static_cast<PhysicalAggregate *>(first_operator);
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalAggregate`

```

std::unique_ptr<OperatorState> MakeAggregateState(PhysicalAggregate *physical_aggregate, FragmentTask *task) {
    std::vector<std::unique_ptr<char[]...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalCompact`

```

std::unique_ptr<OperatorState> MakeCompactState(PhysicalCompact *physical_compact, FragmentTask *task, FragmentContext *fragment_ctx) {
    SourceSta...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalExplain`

```
            std::vector<std::shared_ptr<std::string>> result;
            auto *explain_op = static_cast<PhysicalExplain *>(fragment_operators[0]);

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalIndexScan`

```

std::unique_ptr<OperatorState> MakeIndexScanState(PhysicalIndexScan *physical_index_scan, FragmentTask *task) {
    SourceState *source_state = task-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalKnnScan`

```

std::unique_ptr<OperatorState> MakeKnnScanState(PhysicalKnnScan *physical_knn_scan, FragmentTask *task, FragmentContext *fragment_ctx) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalMatchSparseScan`

```

std::unique_ptr<OperatorState> MakeMatchSparseScanState(const PhysicalMatchSparseScan *physical_match_sparse_scan, FragmentTask *task) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalMatchTensorScan`

```

std::unique_ptr<OperatorState> MakeMatchTensorScanState(const PhysicalMatchTensorScan *physical_match_tensor_scan, FragmentTask *task) {
    SourceSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalMergeKnn`

```

std::unique_ptr<OperatorState> MakeMergeKnnState(PhysicalMergeKnn *physical_merge_knn, FragmentTask *task) {
    KnnExpression *knn_expr = physical_m...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalMergeTop`

```
    auto &expr_states = operator_state->expr_states_;
    auto &sort_expressions = (static_cast<PhysicalMergeTop *>(physical_op))->GetSortExpressions(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalOperator`

```
template <typename OperatorStateType>
std::unique_ptr<OperatorState> MakeTaskStateTemplate(PhysicalOperator *physical_op) {

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalOperatorToString`

```
        default: {
            UnrecoverableError(fmt::format("Not support {} now", PhysicalOperatorToString(physical_ops[operator_id]->operator_type(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
    switch (physical_ops[operator_id]->operator_type()) {
        case PhysicalOperatorType::kInvalid: {
            UnrecoverableError("Invalid physi...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalSink`

```

PhysicalSink *FragmentContext::GetSinkOperator() const { return plan_fragment_ptr_->GetSinkNode(); }

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalSort`

```
    auto &expr_states = operator_state->expr_states_;
    auto &sort_expressions = (static_cast<PhysicalSort *>(physical_op))->GetSortExpressions();
 ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalSource`

```

PhysicalSource *FragmentContext::GetSourceOperator() const { return plan_fragment_ptr_->GetSourceNode(); }

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalTableScan`

```

std::unique_ptr<OperatorState> MakeTableScanState(PhysicalTableScan *physical_table_scan, FragmentTask *task) {
    SourceState *source_state = task-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PhysicalTop`

```
    auto &expr_states = operator_state->expr_states_;
    auto &sort_expressions = (static_cast<PhysicalTop *>(physical_op))->GetSortExpressions();
  ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PlanBlockEntries`

```
            auto *table_scan_operator = (PhysicalTableScan *)first_operator;
            std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> bloc...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PlanFragment`

```

void CollectTasks(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr) {
    if (plan_fragment_ptr->GetContext() == nu...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PlanSegments`

```
            auto *index_scan_operator = (PhysicalIndexScan *)first_operator;
            std::vector<std::unique_ptr<std::vector<SegmentID>>> segment_...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `PlanWithIndex`

```
            std::vector<std::shared_ptr<std::vector<SegmentID>>> segment_group =
                match_sparse_scan_operator->PlanWithIndex(blocks_grou...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Project`

```
        }
        case PhysicalOperatorType::kProjection: {
            return MakeTaskStateTemplate<ProjectionOperatorState>(physical_ops[operator_id...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ProjectionOperatorState`

```
        case PhysicalOperatorType::kProjection: {
            return MakeTaskStateTemplate<ProjectionOperatorState>(physical_ops[operator_id]);
      ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parallel`

```
        case FragmentType::kParallelMaterialize: {
            auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parallel_count`

```

void FragmentContext::MakeSourceState(i64 parallel_count) {
    PhysicalOperator *first_operator = this->GetOperators().back();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parallel_materialize_fragment_ctx`

```
        case FragmentType::kParallelMaterialize: {
            auto *parallel_materialize_fragment_ctx = static_cast<ParallelMaterializedFragmentCtx *...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parallel_size`

```
    // Set parallel size
    i64 parallel_size = static_cast<i64>(query_context->cpu_number_limit());
    // i64 parallel_size = 1;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parent`

```

void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parent_context`

```

void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parent_fragment_ctx`

```
        for (auto *parent_plan_fragment : parent_plan_fragments) {
            auto *parent_fragment_ctx = parent_plan_fragment->GetContext();
       ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parent_plan_fragment`

```
    auto fragment_id = plan_fragment_ptr_->FragmentID();
    auto parent_plan_fragments = plan_fragment_ptr_->GetParents();

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parent_plan_fragments`

```
    auto fragment_id = plan_fragment_ptr_->FragmentID();
    auto parent_plan_fragments = plan_fragment_ptr_->GetParents();

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `parent_serial_materialize_fragment_ctx`

```
    }
    auto *parent_serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(parent_context);

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `part`

```
import std;
import third_party;

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_aggregate`

```
import :physical_knn_scan;
import :physical_aggregate;
import :physical_explain;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_compact`

```
import :physical_match_sparse_scan;
import :physical_compact;
import :global_block_id;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_create_index_prepare`

```
import :physical_explain;
import :physical_create_index_prepare;
import :physical_sort;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_explain`

```
import :physical_aggregate;
import :physical_explain;
import :physical_create_index_prepare;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_index_scan`

```
import :physical_table_scan;
import :physical_index_scan;
import :physical_knn_scan;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_knn_scan`

```
import :physical_index_scan;
import :physical_knn_scan;
import :physical_aggregate;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_match_sparse_scan`

```
import :physical_match_tensor_scan;
import :physical_match_sparse_scan;
import :physical_compact;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_match_tensor_scan`

```
import :physical_merge_top;
import :physical_match_tensor_scan;
import :physical_match_sparse_scan;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_merge_knn`

```
import :data_block;
import :physical_merge_knn;
import :merge_knn_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_merge_top`

```
import :physical_top;
import :physical_merge_top;
import :physical_match_tensor_scan;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_op`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :table_scan_function_data;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_ops`

```
std::unique_ptr<OperatorState>
MakeTaskState(size_t operator_id, const std::vector<PhysicalOperator *> &physical_ops, FragmentTask *task, FragmentCont...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_sink`

```
import :physical_source;
import :physical_sink;
import :data_table;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_sort`

```
import :physical_create_index_prepare;
import :physical_sort;
import :physical_top;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_source`

```
import :query_context;
import :physical_source;
import :physical_sink;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_table_scan`

```
import :knn_scan_data;
import :physical_table_scan;
import :physical_index_scan;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `physical_top`

```
import :physical_sort;
import :physical_top;
import :physical_merge_top;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `plan_fragment`

```
import :task_scheduler;
import :plan_fragment;
import :aggregate_expression;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `plan_fragment_ptr`

```

void CollectTasks(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr) {
    if (plan_fragment_ptr->GetContext() == nu...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `plan_fragment_ptr_`

```
                                auto *next_fragment_source_state = static_cast<QueueSourceState *>(next_fragment_task->source_state_.get());
         ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `prev_operator_output`

```
                // not the first operator, set current input to previous output
                OperatorState *prev_operator_output = task->operator_s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `previous`

```
            } else {
                // not the first operator, set current input to previous output
                OperatorState *prev_operator_outp...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `project`

```
            if (this->GetOperators().size() == 1) {
                // Only one operator and it's project
                tasks_[0]->source_state_ = s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `push_back`

```
        auto agg_expr = std::static_pointer_cast<AggregateExpression>(expr);
        states.push_back(agg_expr->aggregate_function_.InitState());
    ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void FragmentContext::BuildTask(QueryContext *query_context, FragmentContext *parent_context, PlanFragment *plan_fragment_ptr, Notifier *notifier) {
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Queue`

```
                    switch (sink_state->state_type_) {
                        case SinkStateType::kQueue: {
                            auto *queue_s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `QueueSinkState`

```
                        case SinkStateType::kQueue: {
                            auto *queue_sink_state = static_cast<QueueSinkState *>(sink_state);
...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `QueueSourceState`

```
                            for (const auto &next_fragment_task : parent_context->Tasks()) {
                                auto *next_fragment_sourc...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `query`

```
import :column_expression;
import :query_context;
import :physical_source;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `query_context`

```
import :column_expression;
import :query_context;
import :physical_source;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `query_context_`

```
FragmentContext::FragmentContext(PlanFragment *plan_fragment_ptr, QueryContext *query_context, Notifier *notifier)
    : notifier_(notifier), plan_fra...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## R

### `ReadCacheState`

```
        case PhysicalOperatorType::kReadCache: {
            return MakeTaskStateTemplate<ReadCacheState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `RecoverableError`

```
    if (tasks_[0]->sink_state_->Error()) {
        RecoverableError(tasks_[0]->sink_state_->status_);
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ResultSinkState`

```
        case PhysicalOperatorType::kCreateIndexPrepare: {
            tasks_[0]->sink_state_ = std::make_unique<ResultSinkState>();
            break;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## S

### `SELECT`

```
            } else {
                // Check if this is part of an INSERT SELECT operation
                bool is_insert_select = false;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Schedule`

```
                auto *scheduler = query_context_->scheduler();
                LOG_TRACE(fmt::format("Schedule fragment: {} before fragment {} has fin...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ScheduleFragment`

```
                LOG_TRACE(fmt::format("Schedule fragment: {} before fragment {} has finished.", parent_plan_fragment->FragmentID(), fragment_id));
   ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SegmentID`

```
            std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> blocks_group = match_sparse_scan_operator->PlanBlockEntries(parallel_count);
    ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Serial`

```
    switch (fragment_ctx->ContextType()) {
        case FragmentType::kSerialMaterialize: {
            auto *serial_materialize_fragment_ctx = static...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SerialMaterialize`

```
    switch (fragment_ctx->ContextType()) {
        case FragmentType::kSerialMaterialize: {
            auto *serial_materialize_fragment_ctx = static...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SerialMaterializedFragmentCtx`

```
        case FragmentType::kSerialMaterialize: {
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(frag...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Set`

```
    auto *merge_knn_op_state_ptr = static_cast<MergeKnnOperatorState *>(operator_state.get());
    // Set fake parallel number here. It will be set in...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetContext`

```

    plan_fragment_ptr->SetContext(std::move(fragment_context));
}
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetExplainTaskText`

```
                CollectTasks(result, plan_fragment_ptr->Children()[0].get());
                explain_op->SetExplainTaskText(std::make_shared<std::vec...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetMergeKnnState`

```
    auto *merge_knn_op_state_ptr = static_cast<MergeKnnOperatorState *>(operator_state.get());
    // Set fake parallel number here. It will be set in...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetNextOpState`

```
                SourceState *source_state = task->source_state_.get();
                source_state->SetNextOpState(operator_state.get());
           ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetPlanFragment`

```
                explain_op->SetExplainTaskText(std::make_shared<std::vector<std::shared_ptr<std::string>>>(result));
                explain_op->SetPl...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetPrevOpState`

```
                SinkState *sink_state = tasks[task_id]->sink_state_.get();
                sink_state->SetPrevOpState(operator_state.get());

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetResultMsg`

```
        std::shared_ptr<DataTable> result_table = DataTable::MakeEmptyResultTable();
        result_table->SetResultMsg(std::make_unique<std::string>(...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SetTaskNum`

```
                                auto *next_fragment_source_state = static_cast<QueueSourceState *>(next_fragment_task->source_state_.get());
         ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `ShowOperatorState`

```
        case PhysicalOperatorType::kShow: {
            return MakeTaskStateTemplate<ShowOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SinkState`

```
                // Set last operator output as the input of sink operator
                SinkState *sink_state = tasks[task_id]->sink_state_.get();
 ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SinkStateType`

```
                    switch (sink_state->state_type_) {
                        case SinkStateType::kQueue: {
                            auto *queue_s...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SortOperatorState`

```
std::unique_ptr<OperatorState> MakeSortState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<SortOperatorState>();
    aut...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SourceState`

```
std::unique_ptr<OperatorState> MakeTableScanState(PhysicalTableScan *physical_table_scan, FragmentTask *task) {
    SourceState *source_state = task->...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SourceStateType`

```

    if (source_state->state_type_ != SourceStateType::kTableScan) {
        UnrecoverableError("Expect table scan source state");
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `SummarySinkState`

```
            for (i64 task_id = 0; task_id < parallel_count; ++task_id) {
                tasks_[task_id]->sink_state_ = std::make_unique<SummarySinkSt...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## T

### `Table`

```

std::unique_ptr<OperatorState> MakeTableScanState(PhysicalTableScan *physical_table_scan, FragmentTask *task) {
    SourceState *source_state = task-...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TableScanFunctionData`

```
    auto *table_scan_op_state_ptr = static_cast<TableScanOperatorState *>(operator_state.get());
    table_scan_op_state_ptr->table_scan_function_data...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TableScanOperatorState`

```

    std::unique_ptr<OperatorState> operator_state = std::make_unique<TableScanOperatorState>();
    auto *table_scan_op_state_ptr = static_cast<Table...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TableScanSourceState`

```

    auto *table_scan_source_state = static_cast<TableScanSourceState *>(source_state);

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Task`

```
template <typename OperatorStateType>
std::unique_ptr<OperatorState> MakeTaskStateTemplate(PhysicalOperator *physical_op) {

```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TaskID`

```
    auto *knn_scan_op_state_ptr = static_cast<KnnScanOperatorState *>(operator_state.get());
    const bool execute_block_scan_job = task->TaskID() < ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TaskletCount`

```

    size_t task_n = knn_scan_operator->TaskletCount();
    KnnExpression *knn_expr = knn_scan_operator->knn_expression_.get();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Tasks`

```

void CollectTasks(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr) {
    if (plan_fragment_ptr->GetContext() == nu...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `There`

```
    if (tasks_.size() != 1) {
        UnrecoverableError("There should be one sink state in serial materialized fragment");
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TopOperatorState`

```
std::unique_ptr<OperatorState> MakeTopState(PhysicalOperator *physical_op) {
    auto operator_state = std::make_unique<TopOperatorState>();
    auto ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TryFinishFragment`

```

bool FragmentContext::TryFinishFragment() {
    auto fragment_id = plan_fragment_ptr_->FragmentID();
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TryFinishFragmentInner`

```

    if (!TryFinishFragmentInner()) {
        LOG_TRACE(fmt::format("{} tasks in fragment {} are not completed", unfinished_task_n_.load(), fragment_i...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `TryStartFragment`

```
            auto *parent_fragment_ctx = parent_plan_fragment->GetContext();
            if (parent_fragment_ctx->TryStartFragment()) {
               ...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## U

### `Unexpected`

```
        case PhysicalOperatorType::kInvalid: {
            UnrecoverableError("Unexpected operator type");
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `UnnestAggregateOperatorState`

```
        case PhysicalOperatorType::kUnnestAggregate: {
            return MakeTaskStateTemplate<UnnestAggregateOperatorState>(physical_ops[operator_id...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `UnnestOperatorState`

```
        case PhysicalOperatorType::kUnnest: {
            return MakeTaskStateTemplate<UnnestOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Unreachable`

```
    }
    UnrecoverableError("Unreachable");
    return nullptr;
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (source_state->state_type_ != SourceStateType::kTableScan) {
        UnrecoverableError("Expect table scan source state");
    }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `UpdateOperatorState`

```
        case PhysicalOperatorType::kUpdate: {
            return MakeTaskStateTemplate<UpdateOperatorState>(physical_ops[operator_id]);
        }
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `UpdateRowCount`

```
            for (auto &data_block : materialize_sink_state->data_block_array_) {
                result_table->UpdateRowCount(data_block->row_count())...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `Use`

```
            auto *serial_materialize_fragment_ctx = static_cast<SerialMaterializedFragmentCtx *>(fragment_context);
            // Use actual query em...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_context_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
