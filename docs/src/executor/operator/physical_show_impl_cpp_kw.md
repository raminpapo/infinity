# Keywords Index: physical_show_impl.cpp

**Source:** `src/executor/operator/physical_show_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Accomplished`

```
                    // option description
                    Value value = Value::MakeVarchar("Accomplished query count in this session");
          ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Active`

```
        }
        case GlobalVariable::kActiveTxnCount: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ActiveTxnCount`

```
        }
        case GlobalVariable::kActiveTxnCount: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Append`

```
            ValueExpression value_expr(value);
            value_expr.AppendToChunk(output_block_ptr->column_vectors[column_id]);
        }
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `AppendToChunk`

```
            ValueExpression value_expr(value);
            value_expr.AppendToChunk(output_block_ptr->column_vectors[column_id]);
        }
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `absolute_db_path_`

```
            // Append database storage directory to the 1 column
            Value value = Value::MakeVarchar(database_info->absolute_db_path_ ? *data...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `accumulate`

```
            std::vector<size_t> size_list = buffer_manager->WaitingGCObjectCount();
            size_t total_size = std::accumulate(size_list.begin(),...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `active_txn_count`

```

            size_t active_txn_count = 0;
            NewTxnManager *new_txn_mgr = query_context->storage()->new_txn_manager();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `actual_row_count`

```
        {
            Value value = Value::MakeVarchar("actual_row_count");
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `actual_row_count_`

```
        {
            Value value = Value::MakeVarchar(std::to_string(segment_info->actual_row_count_));
            ValueExpression value_expr(value)...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `admin_statement`

```
import command_statement;
import admin_statement;
import global_resource_usage;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ahead`

```
            // option name type
            Value value = Value::MakeVarchar("Write ahead log data directory");
            ValueExpression value_expr...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `all`

```
                    // option description
                    Value value = Value::MakeVarchar("Use jemalloc to profile Infinity");
                  ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `all_key_values`

```
    KVInstance *kv_instance = txn->kv_instance();
    auto all_key_values = kv_instance->GetAllKeyValue();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `already`

```
    if (std::filesystem::exists(*file_path_)) {
        status_message = fmt::format("'{}' already exists", *file_path_);
    } else {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `also`

```
            // option name type
            Value value = Value::MakeVarchar("If log is also output to standard output");
            ValueExpression ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `append`

```
        {
            // Append column type to the 2nd column, if the column type is embedded type, append the embedded type
            std::string c...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `auto`

```
void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `auto_flush`

```
            // checkpoint type
            Value value = Value::MakeVarchar(txn_checkpoint_info->auto_flush_ ? "auto" : "manual");
            ValueEx...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `auto_flush_`

```
            // checkpoint type
            Value value = Value::MakeVarchar(txn_checkpoint_info->auto_flush_ ? "auto" : "manual");
            ValueEx...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BGMemIndexTracer`

```

    Status status = Status::NotSupport("Show memindex is not supported in new catalog since BGMemIndexTracer has not yet been ported.");
    Recovera...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BGTaskInfo`

```
    NewTxnManager *txn_mgr = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<BGTaskInfo>> bg_task_info_list = txn_mgr->Ge...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BGTaskProcessor`

```

            BGTaskProcessor *bg_processor = query_context->storage()->bg_processor();
            size_t running_task_count = bg_processor->RunningTa...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BUFFER_MANAGER_SIZE_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(BUFFER_MANAGER_SIZE_OPTION_NAME);
            ValueExpression value_expr(value...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Background`

```
        }
        case GlobalVariable::kBackgroundTaskCount: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BaseOptionDataType`

```
    switch (base_option->data_type_) {
        case BaseOptionDataType::kInteger: {
            std::vector<std::shared_ptr<DataType>> output_column_t...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BaseProfiler`

```
            std::chrono::nanoseconds duration(this_time);
            ValueExpression phase_cost_expr(Value::MakeVarchar(BaseProfiler::ElapsedToString...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BaseSession`

```
    SessionVariable session_var = VarUtil::GetSessionVarByName(*object_name_);
    BaseSession *session_ptr = query_context->current_session();
    sw...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BeginTime`

```
            // start_time
            Value value = Value::MakeVarchar(query_info.profiler_.BeginTime());
            ValueExpression value_expr(value...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BlockColumnInfo`

```
void PhysicalShow::ExecuteShowBlockColumn(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    std::shared_ptr<BlockColumnInfo> ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BlockInfo`

```
void PhysicalShow::ExecuteShowBlocks(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    std::vector<std::shared_ptr<BlockInfo>...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BooleanOption`

```

            BooleanOption *boolean_option = static_cast<BooleanOption *>(base_option);
            Value value = Value::MakeBool(boolean_option->valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Buffer`

```
        }
        case ShowStmtType::kBuffer: {
            output_names_->reserve(5);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BufferManager`

```
                BufferObj *buffer_obj = nullptr;
                BufferManager *buffer_manager = query_context->storage()->buffer_manager();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BufferManagerSize`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->BufferManagerSize()));
            ValueExp...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BufferObj`

```
                block_size = 0;
                BufferObj *buffer_obj = nullptr;
                BufferManager *buffer_manager = query_context->storag...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BufferObjectInfo`

```
    BufferManager *buffer_manager = query_context->storage()->buffer_manager();
    std::vector<BufferObjectInfo> buffer_object_info_array = buffer_ma...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BufferStatusToString`

```
            // status
            Value value = Value::MakeVarchar(BufferStatusToString(buffer_object_info.buffered_status_));
            ValueExpres...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BufferTypeToString`

```
            // buffered type
            Value value = Value::MakeVarchar(BufferTypeToString(buffer_object_info.buffered_type_));
            ValueExp...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Buffered`

```
        }
        case GlobalVariable::kBufferedObjectCount: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `BufferedObjectCount`

```
        }
        case GlobalVariable::kBufferedObjectCount: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `back`

```
import :memory_indexer;
import :background_process;
import :compaction_process;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `background`

```
import :memory_indexer;
import :background_process;
import :compaction_process;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `background_process`

```
import :memory_indexer;
import :background_process;
import :compaction_process;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `base_name`

```
        {
            Value value = Value::MakeVarchar("database_name");
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `base_name_`

```
        {
            Value value = Value::MakeVarchar(chunk_index_info.second->base_name_);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `base_option`

```
    Config *global_config = query_context->global_config();
    auto [base_option, status] = global_config->GetConfigByName(*object_name_);
    if (!s...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `base_row_id`

```
    std::string base_name;
    RowID base_row_id;
    size_t row_cnt = 0;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `base_row_id_`

```
    base_name = chunk_index_info->base_name_;
    base_row_id = chunk_index_info->base_row_id_;
    row_cnt = chunk_index_info->row_cnt_;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `base_txn_store`

```
import :txn_info;
import :base_txn_store;

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `been`

```

    Status status = Status::NotSupport("Show memindex is not supported in new catalog since BGMemIndexTracer has not yet been ported.");
    Recovera...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `begin`

```
            output_names_->emplace_back("text");
            output_names_->emplace_back("begin_ts");
            output_names_->emplace_back("commit_...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `begin_ts`

```
            output_names_->emplace_back("text");
            output_names_->emplace_back("begin_ts");
            output_names_->emplace_back("commit_...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `begin_ts_`

```
            // txn begin_ts
            Value value = Value::MakeBigInt(txn_context->begin_ts_);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bg_processor`

```

            BGTaskProcessor *bg_processor = query_context->storage()->bg_processor();
            size_t running_task_count = bg_processor->RunningTa...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bg_task`

```
import :optimization_process;
import :bg_task;
import :bg_task_type;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bg_task_info_list`

```
    NewTxnManager *txn_mgr = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<BGTaskInfo>> bg_task_info_list = txn_mgr->Ge...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bg_task_info_ptr`

```
    for (size_t i = 0; i < bg_task_info_list.size(); ++i) {
        BGTaskInfo *bg_task_info_ptr = bg_task_info_list[i].get();
        size_t task_cou...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bg_task_type`

```
import :bg_task;
import :bg_task_type;
import :buffer_obj;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bigint_type`

```
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
  ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block`

```
import :operator_state;
import :data_block;
import :infinity_exception;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_column_info`

```
void PhysicalShow::ExecuteShowBlockColumn(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    std::shared_ptr<BlockColumnInfo> ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_count`

```
            output_names_->emplace_back("segment_count");
            output_names_->emplace_back("block_count");
            output_names_->emplace_b...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_count_`

```
        {
            Value value = Value::MakeBigInt(static_cast<i64>(table_detail_ptr->block_count_));
            ValueExpression value_expr(value)...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_dir_`

```
            if (query_context->persistence_manager() == nullptr) {
                std::string full_block_dir = fmt::format("{}/{}", InfinityContext::...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_id`

```
        {
            Value value = Value::MakeBigInt(block_info->block_id_);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_id_`

```
        {
            Value value = Value::MakeBigInt(block_info->block_id_);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_info`

```
void PhysicalShow::ExecuteShowBlocks(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    std::vector<std::shared_ptr<BlockInfo>...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_info_array`

```
void PhysicalShow::ExecuteShowBlocks(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    std::vector<std::shared_ptr<BlockInfo>...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_size`

```
        {
            size_t block_size = 0;
            std::vector<std::string> &paths = block_info->files_;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_size_str`

```

            std::string block_size_str = Utility::FormatByteSize(block_size);
            Value value = Value::MakeVarchar(block_size_str);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_storage_size`

```
        {
            size_t block_storage_size = block_info->storage_size_;
            std::string block_storage_size_str = Utility::FormatByteSize(...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_storage_size_str`

```
            size_t block_storage_size = block_info->storage_size_;
            std::string block_storage_size_str = Utility::FormatByteSize(block_stor...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `block_version`

```
import :meta_cache;
import :block_version;
import :txn_info;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bool`

```
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
    auto bool_type = std::make_shared<DataType>(LogicalType::kBoolean);
    a...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `bool_type`

```
    auto bigint_type = std::make_shared<DataType>(LogicalType::kBigInt);
    auto bool_type = std::make_shared<DataType>(LogicalType::kBoolean);
    a...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `boolean_option`

```

            BooleanOption *boolean_option = static_cast<BooleanOption *>(base_option);
            Value value = Value::MakeBool(boolean_option->valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `branch`

```

        fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
                   version_major(),
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `break`

```
            output_types_->emplace_back(varchar_type);
            break;
        }
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `brief`

```
import :txn_state;
import :snapshot_brief;
import :chunk_index_meta;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffer`

```
import :utility;
import :buffer_manager;
import :session_manager;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffer_manager`

```
import :utility;
import :buffer_manager;
import :session_manager;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffer_obj`

```
import :bg_task_type;
import :buffer_obj;
import :file_worker_type;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffer_object_info`

```
    BufferManager *buffer_manager = query_context->storage()->buffer_manager();
    std::vector<BufferObjectInfo> buffer_object_info_array = buffer_ma...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffer_object_info_array`

```
    BufferManager *buffer_manager = query_context->storage()->buffer_manager();
    std::vector<BufferObjectInfo> buffer_object_info_array = buffer_ma...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffer_object_size`

```
            // size
            i64 buffer_object_size = static_cast<i64>(buffer_object_info.object_size_);
            Value value = Value::MakeBigIn...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffered`

```
            output_names_->emplace_back("size");
            output_names_->emplace_back("buffered_type");
            output_names_->emplace_back("ty...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffered_status_`

```
            // status
            Value value = Value::MakeVarchar(BufferStatusToString(buffer_object_info.buffered_status_));
            ValueExpres...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffered_type`

```
            output_names_->emplace_back("size");
            output_names_->emplace_back("buffered_type");
            output_names_->emplace_back("ty...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `buffered_type_`

```
            // buffered type
            Value value = Value::MakeVarchar(BufferTypeToString(buffer_object_info.buffered_type_));
            ValueExp...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `build`

```
            output_names_->emplace_back("command parsing");
            output_names_->emplace_back("logical plan building");
            output_names...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `build_type`

```
        std::string version_info =
            fmt::format("{}.{}.{} {} {} {}", version_major(), version_minor(), version_patch(), system_build_time()...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `building`

```
            output_names_->emplace_back("command parsing");
            output_names_->emplace_back("logical plan building");
            output_names...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## C

### `CATALOG_DIR_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(CATALOG_DIR_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CHECKPOINT_INTERVAL_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(CHECKPOINT_INTERVAL_OPTION_NAME);
            ValueExpression value_expr(value...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CLEANUP_INTERVAL_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(CLEANUP_INTERVAL_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CLIENT_PORT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(CLIENT_PORT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `COMPACT_INTERVAL_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(COMPACT_INTERVAL_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CONNECTION_POOL_SIZE_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(CONNECTION_POOL_SIZE_OPTION_NAME);
            ValueExpression value_expr(valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CPU`

```
            // option name
            Value value = Value::MakeVarchar(CPU_LIMIT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CPULimit`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->CPULimit()));
            ValueExpression v...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CPUUsage`

```
        }
        case GlobalVariable::kCPUUsage: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CPU_LIMIT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(CPU_LIMIT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CacheMissCount`

```
            u64 total_request_count = buffer_manager->TotalRequestCount();
            u64 cache_miss_count = buffer_manager->CacheMissCount();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CacheStatus`

```
        // db_cache
        CacheStatus db_cache_status = meta_cache->GetCacheStatus(MetaCacheType::kCreateDB);
        {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Catalog`

```
        }
        case ShowStmtType::kCatalog: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CatalogDir`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->CatalogDir());
            ValueExpression value_expr(valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Checkpoint`

```
        }
        case ShowStmtType::kListCheckpoint: {
            output_names_->reserve(7);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CheckpointInterval`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->CheckpointInterval()));
            ValueEx...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Cleanup`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->CleanupInterval()));
            ValueExpre...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CleanupInterval`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->CleanupInterval()));
            ValueExpre...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ClientPort`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->ClientPort()));
            ValueExpression...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CollectWalEntries`

```
    WalManager *wal_manager = query_context->storage()->wal_manager();
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_manager->CollectWa...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ColumnDef`

```

        const ColumnDef *column = table_info->GetColumnDefByIdx(input_column_id);

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Committed`

```
                    // option description
                    Value value = Value::MakeVarchar("Committed count in this session");
                   ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Compact`

```
        }
        case ShowStmtType::kListCompact: {
            output_names_->reserve(5);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CompactInterval`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->CompactInterval()));
            ValueExpre...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CompactionProcessor`

```

            CompactionProcessor *compaction_processor = query_context->storage()->compaction_processor();
            Value value = Value::MakeBigInt...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Config`

```
        }
        case ShowStmtType::kConfigs: {

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Connected`

```
        }
        case SessionVariable::kConnectedTime: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ConnectedTimeToStr`

```

            Value value = Value::MakeVarchar(session_ptr->ConnectedTimeToStr());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Connection`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->ConnectionPoolSize()));
            ValueEx...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ConnectionPoolSize`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->ConnectionPoolSize()));
            ValueEx...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ConstraintType`

```
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
                std::make_shared<ColumnDef>(0, integer_type, "value", std::...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Current`

```
        }
        case GlobalVariable::kCurrentTs: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `CurrentTS`

```
            NewTxnManager *new_txn_mgr = query_context->storage()->new_txn_manager();
            current_ts = new_txn_mgr->CurrentTS();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `cache`

```
import :obj_status;
import :result_cache_manager;
import :peer_task;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `cache_item`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::vector<std::shared_ptr<MetaBaseCache>> cache_items = meta_cache->GetAllCacheItems();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## D

### `DATA_DIR_OPTION_NAME`

```
                // option name
                Value value = Value::MakeVarchar(DATA_DIR_OPTION_NAME);
                ValueExpression value_expr(valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DENSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(DENSE_INDEX_BUILDING_WORKER_OPTION_NAME);
            ValueExpression value_ex...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Data`

```
void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DataBlock`

```
    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DataDir`

```
    //        {
    //            const std::string table_dir = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(),
    //          ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DataTable`

```
                TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("variables"), nullptr, output_column_defs);
...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DataType`

```
void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Database`

```
    switch (show_type_) {
        case ShowStmtType::kDatabase: {
            output_names_->reserve(2);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DatabaseDetail`

```
    // Get tables from catalog
    std::vector<DatabaseDetail> databases_detail;
    NewTxn *txn = query_context->GetNewTxn();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DatabaseInfo`

```
    // Get tables from catalog
    std::shared_ptr<DatabaseInfo> database_info;
    Status status;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DeferFn`

```
    ShowOperatorState *show_operator_state = (ShowOperatorState *)(operator_state);
    DeferFn defer_fn([&]() { show_operator_state->SetComplete(); }...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Define`

```
void PhysicalShow::ExecuteShowTables(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    // Define output table schema

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Dense`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->DenseIndexBuildingWorker()));
            V...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `DenseIndexBuildingWorker`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->DenseIndexBuildingWorker()));
            V...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Disk`

```
        }
        case GlobalVariable::kDiskCacheMiss: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Don`

```
        if (!show_nullable_ && txn_compact_info->deprecated_segment_ids_.empty()) {
            // Don't show null item
            continue;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## E

### `ENABLE_JEMALLOC_PROF`

```
            output_block_ptr->Init(output_column_types);
#ifdef ENABLE_JEMALLOC_PROF
            // option value
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ElapsedAt`

```
        for (size_t j = 0; j < column_count - 2; ++j) {
            i64 this_time = records[i]->ElapsedAt(j);
            total_cost += this_time;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ElapsedToString`

```
            std::chrono::nanoseconds duration(this_time);
            ValueExpression phase_cost_expr(Value::MakeVarchar(BaseProfiler::ElapsedToString...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Enable`

```
        }
        case GlobalVariable::kEnableProfile: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Entries`

```
    WalManager *wal_manager = query_context->storage()->wal_manager();
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_manager->CollectWa...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalShow::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ShowOperatorState *show_operator_state = (ShowOperatorSt...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListCaches`

```
        case ShowStmtType::kListCaches: {
            ExecuteListCaches(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListCatalogKey`

```
        case ShowStmtType::kListCatalogKey: {
            ExecuteListCatalogKey(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListCheckpoint`

```
        case ShowStmtType::kListCheckpoint: {
            ExecuteListCheckpoint(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListClean`

```
        case ShowStmtType::kListClean: {
            ExecuteListClean(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListCompact`

```
        case ShowStmtType::kListCompact: {
            ExecuteListCompact(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListImport`

```
        case ShowStmtType::kListImport: {
            ExecuteListImport(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListOptimize`

```
        case ShowStmtType::kListOptimize: {
            ExecuteListOptimize(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteListSnapshots`

```
        case ShowStmtType::kListSnapshots: {
            ExecuteListSnapshots(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowBlockColumn`

```
        case ShowStmtType::kBlockColumn: {
            ExecuteShowBlockColumn(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowBlockDetail`

```
        case ShowStmtType::kBlock: {
            ExecuteShowBlockDetail(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowBlocks`

```
        case ShowStmtType::kBlocks: {
            ExecuteShowBlocks(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowBuffer`

```
        case ShowStmtType::kBuffer: {
            ExecuteShowBuffer(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowCache`

```
        case ShowStmtType::kShowCache: {
            ExecuteShowCache(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowCatalog`

```
        case ShowStmtType::kCatalog: {
            ExecuteShowCatalog(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowCatalogToFile`

```
        case ShowStmtType::kCatalogToFile: {
            ExecuteShowCatalogToFile(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowCheckpoint`

```
        case ShowStmtType::kShowCheckpoint: {
            ExecuteShowCheckpoint(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowClean`

```
        case ShowStmtType::kShowClean: {
            ExecuteShowClean(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowColumns`

```
        case ShowStmtType::kColumns: {
            ExecuteShowColumns(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowConfig`

```
        case ShowStmtType::kConfigs: {
            ExecuteShowConfigs(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowConfigs`

```
        case ShowStmtType::kConfigs: {
            ExecuteShowConfigs(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowDatabase`

```
        case ShowStmtType::kDatabase: {
            ExecuteShowDatabase(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowDatabases`

```
        case ShowStmtType::kDatabases: {
            ExecuteShowDatabases(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowFunction`

```
        case ShowStmtType::kFunction: {
            ExecuteShowFunction(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowGlobalVariable`

```
        case ShowStmtType::kGlobalVariable: {
            ExecuteShowGlobalVariable(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowGlobalVariables`

```
        case ShowStmtType::kGlobalVariables: {
            ExecuteShowGlobalVariables(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowIndex`

```
        case ShowStmtType::kIndex: {
            ExecuteShowIndex(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowIndexChunk`

```
        case ShowStmtType::kIndexChunks: {
            ExecuteShowIndexChunks(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowIndexChunks`

```
        case ShowStmtType::kIndexChunks: {
            ExecuteShowIndexChunks(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowIndexSegment`

```
        case ShowStmtType::kIndexSegment: {
            ExecuteShowIndexSegment(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowIndexes`

```
        case ShowStmtType::kIndexes: {
            ExecuteShowIndexes(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowLogs`

```
        case ShowStmtType::kLogs: {
            ExecuteShowLogs(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowMemIndex`

```
        case ShowStmtType::kMemIndex: {
            ExecuteShowMemIndex(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowMemory`

```
        case ShowStmtType::kMemory: {
            ExecuteShowMemory(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowMemoryAllocation`

```
        case ShowStmtType::kMemoryAllocation: {
            ExecuteShowMemoryAllocation(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowMemoryObjects`

```
        case ShowStmtType::kMemoryObjects: {
            ExecuteShowMemoryObjects(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowPersistenceFiles`

```
        case ShowStmtType::kPersistenceFiles: {
            ExecuteShowPersistenceFiles(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowPersistenceObject`

```
        case ShowStmtType::kPersistenceObjects: {
            ExecuteShowPersistenceObjects(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowPersistenceObjects`

```
        case ShowStmtType::kPersistenceObjects: {
            ExecuteShowPersistenceObjects(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowProfiles`

```
        case ShowStmtType::kProfiles: {
            ExecuteShowProfiles(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowQueries`

```
        case ShowStmtType::kQueries: {
            ExecuteShowQueries(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowQuery`

```
        case ShowStmtType::kQuery: {
            ExecuteShowQuery(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowSegmentDetail`

```
        case ShowStmtType::kSegment: {
            ExecuteShowSegmentDetail(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowSegments`

```
        case ShowStmtType::kSegments: {
            ExecuteShowSegments(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowSessionVariable`

```
        case ShowStmtType::kSessionVariable: {
            ExecuteShowSessionVariable(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowSessionVariables`

```
        case ShowStmtType::kSessionVariables: {
            ExecuteShowSessionVariables(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowSnapshot`

```
        case ShowStmtType::kShowSnapshot: {
            ExecuteShowSnapshot(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowTable`

```
        case ShowStmtType::kTable: {
            ExecuteShowTable(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowTables`

```
        case ShowStmtType::kTables: {
            ExecuteShowTables(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowTasks`

```
        case ShowStmtType::kTasks: {
            ExecuteShowTasks(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowTransaction`

```
        case ShowStmtType::kTransactions: {
            ExecuteShowTransactions(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowTransactionHistory`

```
        case ShowStmtType::kTransactionHistory: {
            ExecuteShowTransactionHistory(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ExecuteShowTransactions`

```
        case ShowStmtType::kTransactions: {
            ExecuteShowTransactions(query_context, show_operator_state);
            break;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## F

### `FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(FULLTEXT_INDEX_BUILDING_WORKER_OPTION_NAME);
            ValueExpression value...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Failed`

```
        if (!file.is_open()) {
            status_message = fmt::format("Failed to open '{}' as file", *file_path_);
        } else {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `File`

```
        }
        case ShowStmtType::kCatalogToFile: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FileNotFound`

```
    if (iter == object_map.end()) {
        Status status = Status::FileNotFound(*object_name_);
        RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FileWorkerType2Str`

```
            // type
            Value value = Value::MakeVarchar(FileWorkerType2Str(buffer_object_info.file_type_));
            ValueExpression value...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Finalize`

```

    output_block_ptr->Finalize();
    show_operator_state->output_.emplace_back(std::move(output_block_ptr));
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FloatOption`

```

            FloatOption *float_option = static_cast<FloatOption *>(base_option);
            Value value = Value::MakeDouble(float_option->value_);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FlushDataEntry`

```
            ckp_info_json["auto_flush"] = txn_checkpoint_info->auto_flush_;
            for (const std::shared_ptr<FlushDataEntry> &data_entry : txn_c...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FlushMethodAtCommit`

```
            // option name type
            Value value = Value::MakeVarchar(FlushOptionTypeToString(global_config->FlushMethodAtCommit()));
         ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FlushOption`

```
            // option name type
            Value value = Value::MakeVarchar(FlushOptionTypeToString(global_config->FlushMethodAtCommit()));
         ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FlushOptionTypeToString`

```
            // option name type
            Value value = Value::MakeVarchar(FlushOptionTypeToString(global_config->FlushMethodAtCommit()));
         ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Follower`

```
        }
        case GlobalVariable::kFollowerNum: {
            std::shared_ptr<NodeInfo> this_node = InfinityContext::instance().cluster_manager()...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FormatByteSize`

```
    //            *table_index_info->index_entry_dir_); std::string index_size_str; if (query_context->persistence_manager() == nullptr) {
    //     ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Full`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->FulltextIndexBuildingWorker()));
          ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FulltextIndexBuildingWorker`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->FulltextIndexBuildingWorker()));
          ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `FunctionIsDisable`

```
    if (persistence_manager == nullptr) {
        Status status = Status::FunctionIsDisable("Persistence");
        RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## G

### `Get`

```
void PhysicalShow::ExecuteShowDatabase(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    // Get tables from catalog
    std::...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetAllCacheItems`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::vector<std::shared_ptr<MetaBaseCache>> cache_items = meta_cache->GetAllCacheItems();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetAllFiles`

```
    }
    std::unordered_map<std::string, ObjAddr> file_map = persistence_manager->GetAllFiles();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetAllKeyValue`

```
    KVInstance *kv_instance = txn->kv_instance();
    auto all_key_values = kv_instance->GetAllKeyValue();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetAllObjects`

```

    std::unordered_map<std::string, std::shared_ptr<ObjStat>> object_map = persistence_manager->GetAllObjects();
    for (const auto &object_pair : o...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetBlockColumnInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(block_column_info, status) = txn->GetBlockColumnInfo(db_name_, *object_name_, *segment_id_,...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetBlockInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(block_info, status) = txn->GetBlockInfo(db_name_, *object_name_, *segment_id_, *block_id_);...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetBlocksInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(block_info_array, status) = txn->GetBlocksInfo(db_name_, *object_name_, *segment_id_);
    ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetBufferObject`

```
                    std::string filepath = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(), path);
                    buffer_obj...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetBufferObjectsInfo`

```
    BufferManager *buffer_manager = query_context->storage()->buffer_manager();
    std::vector<BufferObjectInfo> buffer_object_info_array = buffer_ma...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetBufferSize`

```
                    if (buffer_obj != nullptr) {
                        auto file_size = buffer_obj->GetBufferSize();
                        block_s...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetCacheStatus`

```
        // db_cache
        CacheStatus db_cache_status = meta_cache->GetCacheStatus(MetaCacheType::kCreateDB);
        {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetCheckpointInfoList`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnCheckpointInfo>> txn_checkpoint_info_...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetChunkIndexInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    auto [chunk_index_info, status] = txn->GetChunkIndexInfo(db_name_, *object_name_, index_name_.value(...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetChunkIndexesInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    auto [chunk_index_infos, status] = txn->GetChunkIndexesInfo(db_name_, *object_name_, index_name_.val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetCleanInfoList`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnCleanInfo>> txn_clean_info_list = txn...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetColumnDefByIdx`

```

        const ColumnDef *column = table_info->GetColumnDefByIdx(input_column_id);

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetCompactInfoList`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnCompactInfo>> txn_compact_info_list =...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetConfigByName`

```
    Config *global_config = query_context->global_config();
    auto [base_option, status] = global_config->GetConfigByName(*object_name_);
    if (!s...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetDatabaseInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(database_info, status) = txn->GetDatabaseInfo(db_name_);

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetDirectorySize`

```
    //            *table_index_info->index_entry_dir_); std::string index_size_str; if (query_context->persistence_manager() == nullptr) {
    //     ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetFileSize`

```
    //                for (const std::string &path : paths) {
    //                    auto [file_size, status] = query_context->persistence_manager(...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetFollowerLimit`

```

                i64 follower_number = InfinityContext::instance().cluster_manager()->GetFollowerLimit();
                Value value = Value::MakeBig...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetGlobalVarByName`

```

    GlobalVariable global_var = VarUtil::GetGlobalVarByName(*object_name_);
    Config *config = query_context->global_config();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetImportInfoList`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnImportInfo>> txn_import_info_list = t...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetLogLevel`

```
            // option name type
            Value value = Value::MakeVarchar(LogLevel2Str(global_config->GetLogLevel()));
            ValueExpression ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetMemIndexTracerInfo`

```
    //    Txn *txn = query_context->GetTxn();
    //    std::vector<MemIndexTracerInfo> mem_index_tracer_info_array = mem_index_tracer->GetMemIndexTra...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetNewTxn`

```
    Status status;
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(database_info, status) = txn->GetDatabaseInfo(db_name_);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetObjectClones`

```

    std::unordered_map<std::string, i64> object_map = GlobalResourceUsage::GetObjectClones();
    size_t row_count = 0;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetObjectCountInfo`

```
        {
            Value value = Value::MakeVarchar(GlobalResourceUsage::GetObjectCountInfo());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetOptimizeInfoList`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnOptimizeInfo>> txn_optimize_info_list...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetProfile`

```

    auto records = catalog->GetProfileRecords();
    for (size_t i = 0; i < records.size(); ++i) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetProfileRecords`

```

    auto records = catalog->GetProfileRecords();
    for (size_t i = 0; i < records.size(); ++i) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetQueryRecord`

```

    QueryInfo *query_info_ptr = query_context->session_manager()->GetQueryRecord(*session_id_);
    if (query_info_ptr == nullptr) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetRawMemoryClone`

```

    std::unordered_map<std::string, i64> raw_memory_map = GlobalResourceUsage::GetRawMemoryClone();
    size_t row_count = 0;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetRawMemoryInfo`

```
        {
            Value value = Value::MakeVarchar(GlobalResourceUsage::GetRawMemoryInfo());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetResultCacheManagerPtr`

```
            }
            ResultCacheManager *cache_mgr = query_context->storage()->GetResultCacheManagerPtr();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetSegmentIndexInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(segment_index_info, status) = txn->GetSegmentIndexInfo(db_name_, *object_name_, index_name_...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetSegmentInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(segment_info, status) = txn->GetSegmentInfo(db_name_, *object_name_, *segment_id_);
    if ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetSegmentsInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(segment_info_list, status) = txn->GetSegmentsInfo(db_name_, *object_name_);
    if (!status...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetSessionCount`

```
            SessionManager *session_manager = query_context->session_manager();
            u64 session_count = session_manager->GetSessionCount();
  ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetSessionVarByName`

```

    SessionVariable session_var = VarUtil::GetSessionVarByName(*object_name_);
    BaseSession *session_ptr = query_context->current_session();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetSnapshots`

```
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    std::vector<SnapshotBrief> snapshot_list = SnapshotBrief::GetSnapsho...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetStorageMode`

```
                    std::string task_count = "N/A";
                    if (query_context->storage()->GetStorageMode() == StorageMode::kWritable) {
  ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTableIndexInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(table_index_info, status) = txn->GetTableIndexInfo(db_name_, *object_name_, index_name_.val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTableInfo`

```
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(table_info, status) = txn->GetTableInfo(db_name_, *object_name_);
    if (!status.ok()) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTables`

```
    NewTxn *txn = query_context->GetNewTxn();
    status = txn->GetTables(db_name_, tables_detail);
    if (!status.ok()) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTaskInfoList`

```
    NewTxnManager *txn_mgr = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<BGTaskInfo>> bg_task_info_list = txn_mgr->Ge...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTxn`

```
    //    BGMemIndexTracer *mem_index_tracer = query_context->storage()->memindex_tracer();
    //    Txn *txn = query_context->GetTxn();
    //    st...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTxnContextHistories`

```
    NewTxnManager *new_txn_manager = query_context->storage()->new_txn_manager();
    txn_context_histories = new_txn_manager->GetTxnContextHistories(...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTxnInfoArray`

```
    NewTxnManager *new_txn_manager = query_context->storage()->new_txn_manager();
    txn_info_array = new_txn_manager->GetTxnInfoArray();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetTxnInfoByID`

```
    NewTxnManager *new_txn_manager = query_context->storage()->new_txn_manager();
    txn_info = new_txn_manager->GetTxnInfoByID(*txn_id_);

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetType`

```
                // command_type
                std::string command_type = WalCmd::WalCommandTypeToString(cmd_ref->GetType());
                Value v...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GetWalFilename`

```
            WalManager *wal_manager = query_context->storage()->wal_manager();
            Value value = Value::MakeVarchar(wal_manager->GetWalFilenam...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Global`

```
        }
        case ShowStmtType::kGlobalVariable: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
        {
            Value value = Value::MakeVarchar(GlobalResourceUsage::GetObjectCountInfo());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `GlobalVariable`

```
        }
        case ShowStmtType::kGlobalVariable: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## H

### `HTTP`

```
            // option name
            Value value = Value::MakeVarchar(HTTP_PORT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `HTTPPort`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->HTTPPort()));
            ValueExpression v...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `HTTP_PORT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(HTTP_PORT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## I

### `Ignore`

```
                }
                case SnapshotScope::kIgnore: {
                    scope_str = "Ignore";
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Index`

```
        }
        case ShowStmtType::kIndex: {
            output_names_->reserve(2);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Infinity`

```
    //        {
    //            const std::string table_dir = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(),
    //          ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `InfinityContext`

```
    //        {
    //            const std::string table_dir = fmt::format("{}/{}", InfinityContext::instance().config()->DataDir(),
    //          ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Init`

```

void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Initialize`

```
    for (auto &table_detail_ptr : tables_detail) {
        // Initialize the output data block
        if (!output_block_ptr) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `IntegerOption`

```

            IntegerOption *integer_option = static_cast<IntegerOption *>(base_option);
            Value value = Value::MakeBigInt(integer_option->va...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError("Invalid chunk scan type");
        }
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `InvalidConfig`

```
    if (*object_name_ == "time_zone_bias") {
        operator_state->status_ = Status::InvalidConfig(fmt::format("Option: {} doesn't exist.", *object_...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `IsClusterRole`

```
            case GlobalVariable::kFollowerNum: {
                if (InfinityContext::instance().IsClusterRole()) {
                    std::shared_pt...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `KVInstance`

```
    NewTxn *txn = query_context->GetNewTxn();
    KVInstance *kv_instance = txn->kv_instance();
    auto all_key_values = kv_instance->GetAllKeyValue(...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LOG_DIR_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(LOG_DIR_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LOG_FILENAME_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(LOG_FILENAME_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LOG_FILE_MAX_SIZE_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(LOG_FILE_MAX_SIZE_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LOG_FILE_ROTATE_COUNT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(LOG_FILE_ROTATE_COUNT_OPTION_NAME);
            ValueExpression value_expr(val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LOG_LEVEL_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(LOG_LEVEL_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LOG_TO_STDOUT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(LOG_TO_STDOUT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LOG_TRACE`

```
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_manager->CollectWalEntries();
    LOG_TRACE(fmt::format("WAL Entries count: {}", wal_entr...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ListDatabase`

```
    std::vector<std::string> db_names;
    Status status = txn->ListDatabase(db_names);
    if (!status.ok()) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ListIndex`

```
    std::vector<std::string> index_names;
    status = txn->ListIndex(db_name_, *object_name_, index_names);
    if (!status.ok()) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Log`

```
void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogDir`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->LogDir());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogFileMaxSize`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->LogFileMaxSize()));
            ValueExpres...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogFileName`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->LogFileName());
            ValueExpression value_expr(val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogFileRotateCount`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->LogFileRotateCount()));
            ValueEx...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogLevel2Str`

```
            // option name type
            Value value = Value::MakeVarchar(LogLevel2Str(global_config->GetLogLevel()));
            ValueExpression ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogLevelOption`

```

            LogLevelOption *loglevel_option = static_cast<LogLevelOption *>(base_option);
            Value value = Value::MakeVarchar(LogLevel2Str(l...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogToStdout`

```
            // option name type
            Value value = global_config->LogToStdout() ? Value::MakeVarchar("true") : Value::MakeVarchar("false");
   ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `LogicalType`

```
void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
    auto bigint_type...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## M

### `MEM_INDEX_CAPACITY_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(MEM_INDEX_CAPACITY_OPTION_NAME);
            ValueExpression value_expr(value)...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Make`

```
    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MakeBigInt`

```
        {
            Value value = Value::MakeBigInt(chunk_index_info.first);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MakeBool`

```

            Value value = Value::MakeBool(InfinityContext::instance().storage()->new_catalog()->GetProfile());
            ValueExpression value_expr...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MakeDouble`

```
            f64 cpu_usage = SystemInfo::CPUUsage();
            Value value = Value::MakeDouble(cpu_usage * 100);
            ValueExpression value_ex...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MakeMetaTree`

```
    auto *new_catalog = query_context->storage()->new_catalog();
    auto meta_tree_ptr = new_catalog->MakeMetaTree();
    auto meta_json = meta_tree_...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MakeUniquePtr`

```
    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MakeVarchar`

```
        {
            Value value = Value::MakeVarchar("database_name");
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Max`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->LogFileMaxSize()));
            ValueExpres...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MemIndexCapacity`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->MemIndexCapacity()));
            ValueExpr...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MemIndexTracerInfo`

```
    //    Txn *txn = query_context->GetTxn();
    //    std::vector<MemIndexTracerInfo> mem_index_tracer_info_array = mem_index_tracer->GetMemIndexTra...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Memory`

```
        }
        case ShowStmtType::kMemory: {
            output_names_->reserve(2);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MemoryUsage`

```
        }
        case GlobalVariable::kSystemMemoryUsage: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MetaBaseCache`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::vector<std::shared_ptr<MetaBaseCache>> cache_items = meta_cache->GetAllCacheItems();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MetaCache`

```
    Storage *storage = query_context->storage();
    MetaCache *meta_cache = storage->meta_cache();
    std::vector<std::shared_ptr<MetaBaseCache>> ca...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `MetaCacheType`

```
        // db_cache
        CacheStatus db_cache_status = meta_cache->GetCacheStatus(MetaCacheType::kCreateDB);
        {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## N

### `NewTxn`

```
    Status status;
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(database_info, status) = txn->GetDatabaseInfo(db_name_);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `NewTxnManager`

```
void PhysicalShow::ExecuteShowTasks(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    NewTxnManager *txn_mgr = query_context-...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Next`

```
        }
        case GlobalVariable::kNextTxnID: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `NoSysVar`

```
        default: {
            operator_state->status_ = Status::NoSysVar(*object_name_);
            RecoverableError(operator_state->status_);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `NodeInfo`

```
        case GlobalVariable::kFollowerNum: {
            std::shared_ptr<NodeInfo> this_node = InfinityContext::instance().cluster_manager()->ThisNode...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `NodeRole`

```
            std::shared_ptr<NodeInfo> this_node = InfinityContext::instance().cluster_manager()->ThisNode();
            if (this_node->node_role() ==...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Not`

```
        default: {
            Status status = Status::NotSupport("Not implemented show type");
            RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport("Not implemented show type");
            RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## O

### `OPTIMIZE_INTERVAL_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(OPTIMIZE_INTERVAL_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ObjAddr`

```
    }
    std::unordered_map<std::string, ObjAddr> file_map = persistence_manager->GetAllFiles();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ObjStat`

```

    std::unordered_map<std::string, std::shared_ptr<ObjStat>> object_map = persistence_manager->GetAllObjects();
    for (const auto &object_pair : o...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `OpenFileCount`

```
        }
        case GlobalVariable::kOpenFileCount: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `OperatorState`

```

bool PhysicalShow::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ShowOperatorState *show_operator_state = (ShowOperatorSt...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `OptimizationProcessor`

```

            OptimizationProcessor *optimize_processor = query_context->storage()->optimization_processor();
            Value value = Value::MakeBigI...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Optimize`

```
        }
        case ShowStmtType::kListOptimize: {
            output_names_->reserve(5);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `OptimizeIndexInterval`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->OptimizeIndexInterval()));
            Valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Option`

```
            // option name type
            Value value = Value::MakeVarchar(FlushOptionTypeToString(global_config->FlushMethodAtCommit()));
         ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Output`

```

        // Output record no
        ValueExpression record_no_expr(Value::MakeVarchar(fmt::format("{}", i)));
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## P

### `PEER_CONNECT_TIMEOUT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_CONNECT_TIMEOUT_OPTION_NAME);
            ValueExpression value_expr(valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PEER_RECV_TIMEOUT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_RECV_TIMEOUT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PEER_RETRY_COUNT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_RETRY_COUNT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PEER_RETRY_DELAY_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_RETRY_DELAY_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PEER_SEND_TIMEOUT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_SEND_TIMEOUT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_SERVER_CONNECTION_POOL_SIZE_OPTION_NAME);
            ValueExpression val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PEER_SERVER_IP_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_SERVER_IP_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PEER_SERVER_PORT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(PEER_SERVER_PORT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PERSISTENCE_DIR_OPTION_NAME`

```
                // option name
                Value value = Value::MakeVarchar(PERSISTENCE_DIR_OPTION_NAME);
                ValueExpression value_ex...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NAME`

```
                // option name
                Value value = Value::MakeVarchar(PERSISTENCE_OBJECT_SIZE_LIMIT_OPTION_NAME);
                ValueExpre...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `POSTGRES_PORT_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(POSTGRES_PORT_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Partition`

```
        for (const auto &meta_pair : all_key_values) {
            auto keys = infinity::Partition(meta_pair.first, '|');
            if (keys[0] == k...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Peer`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->PeerServerIP());
            ValueExpression value_expr(va...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerConnectTimeout`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PeerConnectTimeout()));
            ValueEx...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerRecvTimeout`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PeerRecvTimeout()));
            ValueExpre...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerRetryCount`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PeerRetryCount()));
            ValueExpres...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerRetryDelay`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PeerRetryDelay()));
            ValueExpres...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerSendTimeout`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PeerSendTimeout()));
            ValueExpre...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerServerConnectionPoolSize`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PeerServerConnectionPoolSize()));
         ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerServerIP`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->PeerServerIP());
            ValueExpression value_expr(va...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PeerServerPort`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PeerServerPort()));
            ValueExpres...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Persistence`

```
        }
        case ShowStmtType::kPersistenceFiles: {
            output_names_->reserve(4);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PersistenceDir`

```
                // option name type
                Value value = Value::MakeVarchar(global_config->PersistenceDir());
                ValueExpression...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PersistenceManager`

```

    PersistenceManager *persistence_manager = query_context->persistence_manager();
    if (persistence_manager == nullptr) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PersistenceObjectSizeLimit`

```
                // option name type
                Value value = Value::MakeVarchar(std::to_string(global_config->PersistenceObjectSizeLimit()));
   ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PhysicalShow`

```

void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Postgres`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PostgresPort()));
            ValueExpressi...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `PostgresPort`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->PostgresPort()));
            ValueExpressi...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Prepare`

```

    // Prepare the output data block
    std::unique_ptr<DataBlock> output_block_ptr = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Profile`

```
        }
        case ShowStmtType::kProfiles: {

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ProfileHistorySize`

```
            auto *catalog_ptr = query_context->storage()->new_catalog();
            Value value = Value::MakeBigInt(catalog_ptr->ProfileHistorySize()...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## Q

### `Query`

```

void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `QueryContext`

```

void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `QueryInfo`

```
    SessionManager *session_manager = query_context->session_manager();
    std::map<u64, std::shared_ptr<QueryInfo>> query_map = session_manager->Que...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `QueryRecords`

```
    SessionManager *session_manager = query_context->session_manager();
    std::map<u64, std::shared_ptr<QueryInfo>> query_map = session_manager->Que...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## R

### `RECORD_RUNNING_QUERY_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(RECORD_RUNNING_QUERY_OPTION_NAME);
            ValueExpression value_expr(valu...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `RESOURCE_DIR_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(RESOURCE_DIR_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `RPC`

```
            // option name type
            Value value = Value::MakeVarchar("Thrift RPC port");
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Range`

```

    std::set<Range> &deleted_ranges = iter->second->deleted_ranges_;
    for (auto &range : deleted_ranges) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Real`

```
            // option name type
            Value value = Value::MakeVarchar("Real-time index building row capacity");
            ValueExpression val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `RecordRunningQuery`

```
            // option name type
            Value value = global_config->RecordRunningQuery() ? Value::MakeVarchar("true") : Value::MakeVarchar("false...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `RecoverableError`

```
            Status status = Status::NotSupport("Not implemented show type");
            RecoverableError(status);
        }
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Release`

```

        fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
                   version_major(),
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ResourcePath`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->ResourcePath());
            ValueExpression value_expr(va...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Result`

```
                TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("variables"), nullptr, output_column_defs);
...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ResultCache`

```
    switch (global_var) {
        case GlobalVariable::kResultCache: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ResultCacheManager`

```
            }
            ResultCacheManager *cache_mgr = query_context->storage()->GetResultCacheManagerPtr();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Rollbacked`

```
                    // option description
                    Value value = Value::MakeVarchar("Rollbacked transaction count in this session");
      ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `RowID`

```
    std::string base_name;
    RowID base_row_id;
    size_t row_cnt = 0;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `RunningTaskCount`

```
            BGTaskProcessor *bg_processor = query_context->storage()->bg_processor();
            size_t running_task_count = bg_processor->RunningTas...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `RunningTaskText`

```
            BGTaskProcessor *bg_processor = query_context->storage()->bg_processor();
            Value value = Value::MakeVarchar(bg_processor->Runni...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## S

### `SERVER_ADDRESS_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(SERVER_ADDRESS_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SNAPSHOT_DIR_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(SNAPSHOT_DIR_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(SPARSE_INDEX_BUILDING_WORKER_OPTION_NAME);
            ValueExpression value_e...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SegmentEntry`

```
        {
            //            SegmentEntry::SegmentStatusToString(segment_info->status_)
            Value value = Value::MakeVarchar("No value"...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SegmentIndexInfo`

```
    // Get tables from catalog
    std::shared_ptr<SegmentIndexInfo> segment_index_info;
    Status status;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SegmentInfo`

```
void PhysicalShow::ExecuteShowSegments(QueryContext *query_context, ShowOperatorState *show_operator_state) {
    std::vector<std::shared_ptr<SegmentI...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SegmentStatusToString`

```
        {
            //            SegmentEntry::SegmentStatusToString(segment_info->status_)
            Value value = Value::MakeVarchar("No value"...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ServerAddress`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->ServerAddress());
            ValueExpression value_expr(v...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Session`

```

        case ShowStmtType::kSessionVariable: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SessionManager`

```

            SessionManager *session_manager = query_context->session_manager();
            u64 session_count = session_manager->GetSessionCount();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SessionNotFound`

```
    if (query_info_ptr == nullptr) {
        Status status = Status::SessionNotFound(*session_id_);
        RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SessionVariable`

```

        case ShowStmtType::kSessionVariable: {
            output_names_->reserve(1);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SetComplete`

```
    ShowOperatorState *show_operator_state = (ShowOperatorState *)(operator_state);
    DeferFn defer_fn([&]() { show_operator_state->SetComplete(); }...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Show`

```

void PhysicalShow::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ShowOperatorState`

```
bool PhysicalShow::Execute(QueryContext *query_context, OperatorState *operator_state) {
    ShowOperatorState *show_operator_state = (ShowOperatorSta...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ShowStmtType`

```
    switch (show_type_) {
        case ShowStmtType::kDatabase: {
            output_names_->reserve(2);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Snapshot`

```
        }
        case ShowStmtType::kListSnapshots: {
            output_names_->reserve(5);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SnapshotBrief`

```
    std::string snapshot_dir = query_context->global_config()->SnapshotDir();
    std::vector<SnapshotBrief> snapshot_list = SnapshotBrief::GetSnapsho...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SnapshotDir`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->SnapshotDir());
            ValueExpression value_expr(val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SnapshotScope`

```
            switch (snapshot_brief.scope_) {
                case SnapshotScope::kTable: {
                    scope_str = "Table";
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Sparse`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->SparseIndexBuildingWorker()));
            ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SparseIndexBuildingWorker`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->SparseIndexBuildingWorker()));
            ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Status`

```
        default: {
            Status status = Status::NotSupport("Not implemented show type");
            RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Storage`

```
                    std::string task_count = "N/A";
                    if (query_context->storage()->GetStorageMode() == StorageMode::kWritable) {
  ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `StorageMode`

```
                    std::string task_count = "N/A";
                    if (query_context->storage()->GetStorageMode() == StorageMode::kWritable) {
  ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `StringOption`

```

            StringOption *string_option = static_cast<StringOption *>(base_option);
            std::string value_str;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `System`

```
        }
        case GlobalVariable::kSystemMemoryUsage: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `SystemInfo`

```

            i64 memory_usage = SystemInfo::MemoryUsage();
            Value value = Value::MakeBigInt(memory_usage);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## T

### `TEMP_DIR_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(TEMP_DIR_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TIME_ZONE_OPTION_NAME`

```
        { // option name
            Value value = Value::MakeVarchar(TIME_ZONE_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TODO`

```
        {
            std::string segment_size_str = "TODO";
            //            std::string full_segment_dir = fmt::format("{}/seg_{}")
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Table`

```
        }
        case ShowStmtType::kTable: {
            output_names_->reserve(2);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TableDef`

```

            std::shared_ptr<TableDef> table_def =
                TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::s...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TableDetail`

```
    // Get tables from catalog
    std::vector<std::shared_ptr<TableDetail>> tables_detail;
    Status status;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TableIndexInfo`

```
    // Get tables from catalog
    std::shared_ptr<TableIndexInfo> table_index_info;
    Status status;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TableInfo`

```
    // Get tables from catalog
    std::shared_ptr<TableInfo> table_info;
    Status status;
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TableType`

```
                TableDef::Make(std::make_shared<std::string>("default_db"), std::make_shared<std::string>("variables"), nullptr, output_column_defs);
...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Task`

```
        }
        case ShowStmtType::kTasks: {
            output_names_->reserve(4);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TempDir`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->TempDir());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Temporary`

```
            // option name type
            Value value = Value::MakeVarchar("Temporary data directory");
            ValueExpression value_expr(value...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ThisNode`

```
        case GlobalVariable::kFollowerNum: {
            std::shared_ptr<NodeInfo> this_node = InfinityContext::instance().cluster_manager()->ThisNode...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Thrift`

```
            // option name type
            Value value = Value::MakeVarchar("Thrift RPC port");
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Time`

```
    size_t row_cnt = 0;
    TxnTimeStamp deprecate_ts = 0;

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TimeZone`

```
            // option name type
            i64 time_zone_bias = global_config->TimeZoneBias();
            if (time_zone_bias >= 0) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TimeZoneBias`

```
            // option name type
            i64 time_zone_bias = global_config->TimeZoneBias();
            if (time_zone_bias >= 0) {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ToJson`

```
    auto meta_tree_ptr = new_catalog->MakeMetaTree();
    auto meta_json = meta_tree_ptr->ToJson();

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ToLower`

```
    std::string function_name = *function_name_;
    ToLower(function_name);
    if (function_name == "server_version") {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ToString`

```
        {
            Value value = Value::MakeVarchar(base_row_id.ToString());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TotalRequestCount`

```
            BufferManager *buffer_manager = query_context->storage()->buffer_manager();
            u64 total_request_count = buffer_manager->TotalReq...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TransactionID`

```
    std::vector<std::shared_ptr<TxnContext>> txn_context_histories;
    TransactionID this_txn_id;
    NewTxnManager *new_txn_manager = query_context-...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TransactionNotFound`

```
    if (txn_info.get() == nullptr) {
        Status status = Status::TransactionNotFound(*txn_id_);
        RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Txn`

```
    Status status;
    NewTxn *txn = query_context->GetNewTxn();
    std::tie(database_info, status) = txn->GetDatabaseInfo(db_name_);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnCheckpointInfo`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnCheckpointInfo>> txn_checkpoint_info_...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnCleanInfo`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnCleanInfo>> txn_clean_info_list = txn...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnCompactInfo`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnCompactInfo>> txn_compact_info_list =...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnContext`

```
void PhysicalShow::ExecuteShowTransactionHistory(QueryContext *query_context, ShowOperatorState *operator_state) {
    std::vector<std::shared_ptr<Txn...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnID`

```
        }
        case GlobalVariable::kNextTxnID: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnImportInfo`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnImportInfo>> txn_import_info_list = t...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnInfo`

```

    std::vector<TxnInfo> txn_info_array;
    NewTxnManager *new_txn_manager = query_context->storage()->new_txn_manager();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnOptimizeInfo`

```
    NewTxnManager *txn_manager = query_context->storage()->new_txn_manager();
    std::vector<std::shared_ptr<TxnOptimizeInfo>> txn_optimize_info_list...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnState2Str`

```
            // txn state
            Value value = Value::MakeVarchar(TxnState2Str(txn_context->state_));
            ValueExpression value_expr(value...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    size_t row_cnt = 0;
    TxnTimeStamp deprecate_ts = 0;

```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## U

### `Unknown`

```
    } else {
        Status status = Status::Unknown(fmt::format("function: {}", function_name));
        RecoverableError(status);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Invalid chunk scan type");
        }
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Unused`

```
        }
        case GlobalVariable::kUnusedBufferObjectCount: {
            std::vector<std::shared_ptr<ColumnDef>> output_column_defs = {
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Use`

```
                    // option description
                    Value value = Value::MakeVarchar("Use jemalloc to profile Infinity");
                  ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Utility`

```
    //            *table_index_info->index_entry_dir_); std::string index_size_str; if (query_context->persistence_manager() == nullptr) {
    //     ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## V

### `VERSION_OPTION_NAME`

```
        {
            Value value = Value::MakeVarchar(VERSION_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Value`

```
        {
            Value value = Value::MakeVarchar("database_name");
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `ValueExpression`

```
            Value value = Value::MakeVarchar("database_name");
            ValueExpression value_expr(value);
            value_expr.AppendToChunk(out...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `VarUtil`

```

    SessionVariable session_var = VarUtil::GetSessionVarByName(*object_name_);
    BaseSession *session_ptr = query_context->current_session();
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Virtual`

```
    //            *table_index_info->index_entry_dir_); std::string index_size_str; if (query_context->persistence_manager() == nullptr) {
    //     ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `VirtualStore`

```
    //            *table_index_info->index_entry_dir_); std::string index_size_str; if (query_context->persistence_manager() == nullptr) {
    //     ...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## W

### `WAL`

```
            // option name
            Value value = Value::MakeVarchar(WAL_DIR_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WALCompactThreshold`

```
            // option name type
            Value value = Value::MakeVarchar(std::to_string(global_config->WALCompactThreshold()));
            ValueE...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WALDir`

```
            // option name type
            Value value = Value::MakeVarchar(global_config->WALDir());
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WAL_COMPACT_THRESHOLD_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(WAL_COMPACT_THRESHOLD_OPTION_NAME);
            ValueExpression value_expr(val...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WAL_DIR_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(WAL_DIR_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WAL_FLUSH_OPTION_NAME`

```
            // option name
            Value value = Value::MakeVarchar(WAL_FLUSH_OPTION_NAME);
            ValueExpression value_expr(value);
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WaitingGCObjectCount`

```
            BufferManager *buffer_manager = query_context->storage()->buffer_manager();
            std::vector<size_t> size_list = buffer_manager->Wa...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WalCmd`

```
                // command_type
                std::string command_type = WalCmd::WalCommandTypeToString(cmd_ref->GetType());
                Value v...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WalCommandTypeToString`

```
                // command_type
                std::string command_type = WalCmd::WalCommandTypeToString(cmd_ref->GetType());
                Value v...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WalEntry`

```
    WalManager *wal_manager = query_context->storage()->wal_manager();
    std::vector<std::shared_ptr<WalEntry>> wal_entries = wal_manager->CollectWa...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `WalManager`

```

            WalManager *wal_manager = query_context->storage()->wal_manager();
            Value value = Value::MakeVarchar(wal_manager->GetWalFilena...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)

### `Write`

```
            // option name type
            Value value = Value::MakeVarchar("Write ahead log data directory");
            ValueExpression value_expr...
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_show_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
