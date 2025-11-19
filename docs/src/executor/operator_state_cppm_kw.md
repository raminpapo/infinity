# Keywords Index: operator_state.cppm

**Source:** `src/executor/operator_state.cppm`
**Total Keywords:** 369

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Aggregate`

```

// Aggregate
export struct AggregateOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `AggregateOperatorState`

```
// Aggregate
export struct AggregateOperatorState : public OperatorState {
    inline explicit AggregateOperatorState(std::vector<std::unique_ptr<char...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `AggregateSourceState`

```

export struct AggregateSourceState : public SourceState {
    explicit AggregateSourceState(i64 hash_start, i64 hash_end)
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Alter`

```

// Alter
export struct AlterOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `AlterOperatorState`

```
// Alter
export struct AlterOperatorState : public OperatorState {
    inline explicit AlterOperatorState() : OperatorState(PhysicalOperatorType::kAlt...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `agg`

```

    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> in...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `all`

```

// Merge Parallel Aggregate
export struct MergeParallelAggregateOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `BlockingQueue`

```

    BlockingQueue<std::shared_ptr<FragmentDataBase>> source_queue_{"QueueSourceState"};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `before`

```
    bool input_complete_{false};
    // This is to cache all input data before calculation.
    std::map<u64, std::vector<std::unique_ptr<DataBlock>>>...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `block_row_cnts_`

```

    std::vector<size_t> block_row_cnts_{};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `blocking_queue`

```
import :create_index_data;
import :blocking_queue;
import :expression_state;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `bool`

```

    inline bool Ok() const { return status_.ok(); }

```

[↑ Back to docs](operator_state_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Check`

```

// Check
export struct CheckOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CheckOperatorState`

```
// Check
export struct CheckOperatorState : public OperatorState {
    inline explicit CheckOperatorState() : OperatorState(PhysicalOperatorType::kChe...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Collection`

```

// Create Collection
export struct CreateCollectionOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ColumnDef`

```

    std::shared_ptr<ColumnDef> result_def_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Command`

```

// Command
export struct CommandOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CommandOperatorState`

```
// Command
export struct CommandOperatorState : public OperatorState {
    inline explicit CommandOperatorState() : OperatorState(PhysicalOperatorType...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Compact`

```
class KnnScanFunctionData;
class CompactStateData;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CompactOperatorState`

```
// Compact
export struct CompactOperatorState : public OperatorState {
    CompactOperatorState(std::shared_ptr<CompactStateData> compact_state_data);
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CompactSourceState`

```

export struct CompactSourceState : public SourceState {
    explicit CompactSourceState() : SourceState(SourceStateType::kCompact) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CompactStateData`

```
class KnnScanFunctionData;
class CompactStateData;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Complete`

```

    inline void SetComplete() { complete_ = true; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ConnectToPrevOutputOpState`

```

    inline void ConnectToPrevOutputOpState(OperatorState *prev_op_state) { prev_op_state_ = prev_op_state; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Create`

```

// Create Table
export struct CreateTableOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CreateCollectionOperatorState`

```
// Create Collection
export struct CreateCollectionOperatorState : public OperatorState {
    inline explicit CreateCollectionOperatorState() : Operat...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CreateDatabaseOperatorState`

```
// Create Database
export struct CreateDatabaseOperatorState : public OperatorState {
    inline explicit CreateDatabaseOperatorState() : OperatorStat...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CreateIndexPrepareOperatorState`

```

export struct CreateIndexPrepareOperatorState : public OperatorState {
    inline explicit CreateIndexPrepareOperatorState() : OperatorState(Physical...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CreateTableOperatorState`

```
// Create Table
export struct CreateTableOperatorState : public OperatorState {
    inline explicit CreateTableOperatorState() : OperatorState(Physica...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CreateViewOperatorState`

```
// Create View
export struct CreateViewOperatorState : public OperatorState {
    inline explicit CreateViewOperatorState() : OperatorState(PhysicalOp...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Cross`

```

// Cross Product
export struct CrossProductOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `CrossProductOperatorState`

```
// Cross Product
export struct CrossProductOperatorState : public OperatorState {
    inline explicit CrossProductOperatorState() : OperatorState(Phys...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `cache`

```
    bool input_complete_{false};
    // This is to cache all input data before calculation.
    std::map<u64, std::vector<std::unique_ptr<DataBlock>>>...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `calculation`

```
    bool input_complete_{false};
    // This is to cache all input data before calculation.
    std::map<u64, std::vector<std::unique_ptr<DataBlock>>>...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `char`

```
export struct AggregateOperatorState : public OperatorState {
    inline explicit AggregateOperatorState(std::vector<std::unique_ptr<char[]>> states)
...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `class`

```

class TableScanFunctionData;
class KnnScanFunctionData;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `code`

```

    bool Ignore() const { return status_.code() == ErrorCode::kIgnore; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `column_def`

```
import internal_types;
// import column_def;
import data_type;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `column_names_`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types_{};
    std::shared_ptr<std::vector<std::string>> column_names_{};
    std::v...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `column_types_`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types_{};
    std::shared_ptr<std::vector<std::string>> column_names_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `compact_idx_`

```

    size_t compact_idx_{};
    std::shared_ptr<CompactStateData> compact_state_data_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `compact_state_data`

```
export struct CompactOperatorState : public OperatorState {
    CompactOperatorState(std::shared_ptr<CompactStateData> compact_state_data);
    ~Compa...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `compact_state_data_`

```
    size_t compact_idx_{};
    std::shared_ptr<CompactStateData> compact_state_data_{};
    std::unique_ptr<std::string> result_msg_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `complete_`

```

    bool complete_{false};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `const`

```

    inline bool Ok() const { return status_.ok(); }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `count`

```

    bool total_hits_count_flag_{};
    size_t total_hits_count_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `count_`

```

    bool total_hits_count_flag_{};
    size_t total_hits_count_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `create_index_data`

```
import :merge_knn_data;
import :create_index_data;
import :blocking_queue;
```

[↑ Back to docs](operator_state_cppm_docs.md)


## D

### `DataBlock`

```
    PhysicalOperatorType operator_type_{PhysicalOperatorType::kInvalid};
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    st...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types_{};
    std::shared_ptr<std::vector<std::string>> column_names_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Database`

```

// Create Database
export struct CreateDatabaseOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Delete`

```

// Delete
export struct DeleteOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `DeleteOperatorState`

```
// Delete
export struct DeleteOperatorState : public OperatorState {
    inline explicit DeleteOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Drop`

```

// Drop Table
export struct DropTableOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `DropCollectionOperatorState`

```
// Drop Collection
export struct DropCollectionOperatorState : public OperatorState {
    inline explicit DropCollectionOperatorState() : OperatorStat...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `DropDatabaseOperatorState`

```
// Drop Database
export struct DropDatabaseOperatorState : public OperatorState {
    inline explicit DropDatabaseOperatorState() : OperatorState(Phys...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `DropIndexOperatorState`

```

export struct DropIndexOperatorState : public OperatorState {
    inline explicit DropIndexOperatorState() : OperatorState(PhysicalOperatorType::kDro...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `DropTableOperatorState`

```
// Drop Table
export struct DropTableOperatorState : public OperatorState {
    inline explicit DropTableOperatorState() : OperatorState(PhysicalOpera...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `DropViewOperatorState`

```
// Drop View
export struct DropViewOperatorState : public OperatorState {
    inline explicit DropViewOperatorState() : OperatorState(PhysicalOperator...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `data`

```
import :physical_operator_type;
import :fragment_data;
import :data_block;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `data_block`

```
import :fragment_data;
import :data_block;
import :match_tensor_scan_function_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `data_block_array_`

```
    PhysicalOperatorType operator_type_{PhysicalOperatorType::kInvalid};
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    st...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `data_type`

```
// import column_def;
import data_type;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `default`

```
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
    virtual ~OperatorState() = default;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `delete`

```
    std::shared_ptr<TableDef> table_def_{};
    // For insert, update, delete, update
    std::unique_ptr<std::string> result_msg_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `drained`

```
    // Fusion is the first op, no previous operator state.
    // This is to tell op that source is drained.
    bool input_complete_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)


## E

### `EmptySourceState`

```

export struct EmptySourceState : public SourceState {
    explicit EmptySourceState() : SourceState(SourceStateType::kEmpty) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Error`

```

    inline bool Error() const { return !status_.ok(); }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ErrorCode`

```

    bool Ignore() const { return status_.code() == ErrorCode::kIgnore; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Explain`

```

// Explain
export struct ExplainOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ExplainOperatorState`

```
// Explain
export struct ExplainOperatorState : public OperatorState {
    inline explicit ExplainOperatorState() : OperatorState(PhysicalOperatorType...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Export`

```

// Export
export struct ExportOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ExportOperatorState`

```
// Export
export struct ExportOperatorState : public OperatorState {
    inline explicit ExportOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ExpressionState`

```
    inline explicit MergeTopOperatorState() : OperatorState(PhysicalOperatorType::kMergeTop) {}
    std::vector<std::shared_ptr<ExpressionState>> expr...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `empty_result_`

```

    bool empty_result_{false};
    bool total_hits_count_flag_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `empty_source_`

```
    Status status_{};
    bool empty_source_{false};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `enum`

```
// Source
export enum class SourceStateType {
    kInvalid,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `error_message_`

```
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `execution_count_`

```
    std::vector<std::unique_ptr<DataBlock>> input_data_blocks_;
    u32 execution_count_{}; // count of middle result update
    bool input_complete_{...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `explicit`

```
export struct OperatorState {
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
    virtual ~Op...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `export`

```

export module infinity_core:operator_state;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `expr_states_`

```
    inline explicit MergeTopOperatorState() : OperatorState(PhysicalOperatorType::kMergeTop) {}
    std::vector<std::shared_ptr<ExpressionState>> expr...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `expression`

```
import :blocking_queue;
import :expression_state;
import :status;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `expression_state`

```
import :blocking_queue;
import :expression_state;
import :status;
```

[↑ Back to docs](operator_state_cppm_docs.md)


## F

### `Filter`

```

// Filter
export struct FilterOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `FilterOperatorState`

```
// Filter
export struct FilterOperatorState : public OperatorState {
    inline explicit FilterOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Flush`

```

// Flush
export struct FlushOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `FlushOperatorState`

```
// Flush
export struct FlushOperatorState : public OperatorState {
    inline explicit FlushOperatorState() : OperatorState(PhysicalOperatorType::kFlu...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `For`

```
    std::shared_ptr<TableDef> table_def_{};
    // For insert, update, delete, update
    std::unique_ptr<std::string> result_msg_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `FragmentDataBase`

```

    BlockingQueue<std::shared_ptr<FragmentDataBase>> source_queue_{"QueueSourceState"};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Fusion`

```

// Fusion
export struct FusionOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `FusionOperatorState`

```
// Fusion
export struct FusionOperatorState : public OperatorState {
    inline explicit FusionOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `false`

```
    Status status_{};
    bool empty_source_{false};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `first`

```

    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> in...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `fragment_data`

```
import :physical_operator_type;
import :fragment_data;
import :data_block;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `fragment_data_queues_`

```
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    std::vector<BlockingQueue<std::shared_ptr<FragmentDataBase>> *> fragment_data_que...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `fragment_id`

```

    inline void SetTaskNum(u64 fragment_id, u64 num_tasks) { num_tasks_[fragment_id] = num_tasks; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `fragment_id_`

```
    inline explicit SinkState(SinkStateType state_type, u64 fragment_id, u64 task_id)
        : fragment_id_(fragment_id), task_id_(task_id), state_ty...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `from`

```
        : OperatorState(PhysicalOperatorType::kIndexScan), segment_ids_(std::move(segment_ids)) {}
    std::unique_ptr<std::vector<SegmentID>> segment...
```

[↑ Back to docs](operator_state_cppm_docs.md)


## G

### `GetData`

```

    bool GetData();

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `GetNextDataBlock`

```

    inline std::shared_ptr<DataBlock> GetNextDataBlock() { return nullptr; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `GlobalBlockID`

```
export struct TableScanSourceState : public SourceState {
    explicit TableScanSourceState(std::shared_ptr<std::vector<GlobalBlockID>> global_ids)
  ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `get`

```

    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> in...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `global_block_id`

```

import :global_block_id;
import :physical_operator_type;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `global_ids`

```
export struct TableScanSourceState : public SourceState {
    explicit TableScanSourceState(std::shared_ptr<std::vector<GlobalBlockID>> global_ids)
  ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `global_ids_`

```
    explicit TableScanSourceState(std::shared_ptr<std::vector<GlobalBlockID>> global_ids)
        : SourceState(SourceStateType::kTableScan), global_i...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_cppm_docs.md)


## H

### `Hash`

```
    std::vector<std::unique_ptr<char[]>> states_;
    HashTable hash_table_;
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `HashJoinOperatorState`

```
// Hash Join
export struct HashJoinOperatorState : public OperatorState {
    inline explicit HashJoinOperatorState() : OperatorState(PhysicalOperator...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `HashOperatorState`

```
// Hash
export struct HashOperatorState : public OperatorState {
    inline explicit HashOperatorState() : OperatorState(PhysicalOperatorType::kHash) ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `HashTable`

```
    std::vector<std::unique_ptr<char[]>> states_;
    HashTable hash_table_;
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `hash_end`

```
export struct AggregateSourceState : public SourceState {
    explicit AggregateSourceState(i64 hash_start, i64 hash_end)
        : SourceState(Source...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `hash_end_`

```
    explicit AggregateSourceState(i64 hash_start, i64 hash_end)
        : SourceState(SourceStateType::kAggregate), hash_start_(hash_start), hash_end_...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `hash_start`

```
export struct AggregateSourceState : public SourceState {
    explicit AggregateSourceState(i64 hash_start, i64 hash_end)
        : SourceState(Source...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `hash_start_`

```
    explicit AggregateSourceState(i64 hash_start, i64 hash_end)
        : SourceState(SourceStateType::kAggregate), hash_start_(hash_start), hash_end_...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `hash_table`

```
import :status;
import :hash_table;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `hash_table_`

```
    std::vector<std::unique_ptr<char[]>> states_;
    HashTable hash_table_;
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_cppm_docs.md)


## I

### `Ignore`

```

    bool Ignore() const { return status_.code() == ErrorCode::kIgnore; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Import`

```

// Import
export struct ImportOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ImportOperatorState`

```
// Import
export struct ImportOperatorState : public OperatorState {
    inline explicit ImportOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Index`

```

// IndexScan
export struct IndexScanOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `IndexJoinOperatorState`

```
// Index Join
export struct IndexJoinOperatorState : public OperatorState {
    inline explicit IndexJoinOperatorState() : OperatorState(PhysicalOpera...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `IndexScan`

```

// IndexScan
export struct IndexScanOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `IndexScanOperatorState`

```
// IndexScan
export struct IndexScanOperatorState : public OperatorState {
    inline explicit IndexScanOperatorState(std::unique_ptr<std::vector<Segm...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `IndexScanSourceState`

```
        : OperatorState(PhysicalOperatorType::kIndexScan), segment_ids_(std::move(segment_ids)) {}
    std::unique_ptr<std::vector<SegmentID>> segment...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Input`

```

    // Input status
    OperatorState *prev_op_state_{nullptr};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Insert`

```

// Insert
export struct InsertOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `InsertOperatorState`

```
// Insert
export struct InsertOperatorState : public OperatorState {
    inline explicit InsertOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `i64`

```
export struct AggregateSourceState : public SourceState {
    explicit AggregateSourceState(i64 hash_start, i64 hash_end)
        : SourceState(Source...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `import`

```

import :global_block_id;
import :physical_operator_type;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `infinity`

```

export module infinity_core:operator_state;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:operator_state;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `inline`

```
export struct OperatorState {
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
    virtual ~Op...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `input`

```

    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> in...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `input_complete_`

```
    MergeHashTable hash_table_;
    bool input_complete_{false};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `input_data_block_`

```
    // std::vector<std::unique_ptr<DataBlock>> input_data_blocks_{nullptr};
    std::unique_ptr<DataBlock> input_data_block_{nullptr};
    MergeHashTa...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `input_data_blocks_`

```
    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> inp...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `insert`

```
    std::shared_ptr<TableDef> table_def_{};
    // For insert, update, delete, update
    std::unique_ptr<std::string> result_msg_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `internal_types`

```

import internal_types;
// import column_def;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `into`

```

    std::unique_ptr<std::vector<SegmentID>> segment_ids_; // will be moved into IndexScanOperatorState
};
```

[↑ Back to docs](operator_state_cppm_docs.md)


## J

### `Join`

```

// Hash Join
export struct HashJoinOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Knn`

```
class TableScanFunctionData;
class KnnScanFunctionData;
class CompactStateData;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `KnnScan`

```
class TableScanFunctionData;
class KnnScanFunctionData;
class CompactStateData;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `KnnScanFunctionData`

```
class TableScanFunctionData;
class KnnScanFunctionData;
class CompactStateData;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `KnnScanOperatorState`

```
// KnnScan
export struct KnnScanOperatorState : public OperatorState {
    KnnScanOperatorState();
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `KnnScanSourceState`

```

export struct KnnScanSourceState : public SourceState {
    explicit KnnScanSourceState() : SourceState(SourceStateType::kKnnScan) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `knn`

```
import :table_def;
import :merge_knn_data;
import :create_index_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `knn_scan_function_data_`

```
    //    std::vector<std::shared_ptr<DataBlock>> output_data_blocks_{};
    std::unique_ptr<KnnScanFunctionData> knn_scan_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Limit`

```

// Limit
export struct LimitOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `LimitOperatorState`

```
// Limit
export struct LimitOperatorState : public OperatorState {
    inline explicit LimitOperatorState() : OperatorState(PhysicalOperatorType::kLim...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Loop`

```

// Nested Loop
export struct NestedLoopOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](operator_state_cppm_docs.md)


## M

### `MarkCompletedTask`

```
private:
    void MarkCompletedTask(u64 fragment_id);
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Match`

```

// MatchTensorScan
export struct MatchTensorScanOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchOperatorState`

```
// Match
export struct MatchOperatorState : public OperatorState {
    inline explicit MatchOperatorState() : OperatorState(PhysicalOperatorType::kMat...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchSparseScan`

```

// MatchSparseScan
export struct MatchSparseScanOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchSparseScanFunctionData`

```

    MatchSparseScanFunctionData match_sparse_scan_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchSparseScanOperatorState`

```
// MatchSparseScan
export struct MatchSparseScanOperatorState : public OperatorState {
    inline explicit MatchSparseScanOperatorState() : OperatorSt...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchSparseScanSourceState`

```

export struct MatchSparseScanSourceState : public SourceState {
    explicit MatchSparseScanSourceState(std::shared_ptr<std::vector<GlobalBlockID>> g...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchTensorScan`

```

// MatchTensorScan
export struct MatchTensorScanOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchTensorScanFunctionData`

```

    std::unique_ptr<MatchTensorScanFunctionData> match_tensor_scan_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchTensorScanOperatorState`

```
// MatchTensorScan
export struct MatchTensorScanOperatorState : public OperatorState {
    inline explicit MatchTensorScanOperatorState() : OperatorSt...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MatchTensorScanSourceState`

```

export struct MatchTensorScanSourceState : public SourceState {
    explicit MatchTensorScanSourceState() : SourceState(SourceStateType::kMatchTensor...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MaterializeSinkState`

```

export struct MaterializeSinkState : public SinkState {
    inline explicit MaterializeSinkState(u64 fragment_id, u64 task_id) : SinkState(SinkStateT...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Merge`

```

// Merge Aggregate
export struct MergeAggregateOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeAggregateOperatorState`

```
// Merge Aggregate
export struct MergeAggregateOperatorState : public OperatorState {
    inline explicit MergeAggregateOperatorState() : OperatorStat...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeHashOperatorState`

```
// Merge Hash
export struct MergeHashOperatorState : public OperatorState {
    inline explicit MergeHashOperatorState() : OperatorState(PhysicalOpera...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeHashTable`

```
    std::unique_ptr<DataBlock> input_data_block_{nullptr};
    MergeHashTable hash_table_;
    bool input_complete_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeJoinOperatorState`

```
// Merge Join
export struct MergeJoinOperatorState : public OperatorState {
    inline explicit MergeJoinOperatorState() : OperatorState(PhysicalOpera...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeKnnFunctionData`

```
    bool input_complete_{false};
    std::shared_ptr<MergeKnnFunctionData> merge_knn_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeKnnOperatorState`

```
// Merge Knn
export struct MergeKnnOperatorState : public OperatorState {
    inline explicit MergeKnnOperatorState() : OperatorState(PhysicalOperator...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeLimitOperatorState`

```
// Merge Limit
export struct MergeLimitOperatorState : public OperatorState {
    inline explicit MergeLimitOperatorState() : OperatorState(PhysicalOp...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeMatchSparse`

```

// MergeMatchSparse
export struct MergeMatchSparseOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeMatchSparseOperatorState`

```
// MergeMatchSparse
export struct MergeMatchSparseOperatorState : public OperatorState {
    inline explicit MergeMatchSparseOperatorState() : Operato...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeMatchTensor`

```

// MergeMatchTensor
export struct MergeMatchTensorOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeMatchTensorOperatorState`

```
// MergeMatchTensor
export struct MergeMatchTensorOperatorState : public OperatorState {
    inline explicit MergeMatchTensorOperatorState() : Operato...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeParallelAggregateOperatorState`

```
// Merge Parallel Aggregate
export struct MergeParallelAggregateOperatorState : public OperatorState {
    inline explicit MergeParallelAggregateOpera...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeSortOperatorState`

```
// Merge Sort
export struct MergeSortOperatorState : public OperatorState {
    inline explicit MergeSortOperatorState() : OperatorState(PhysicalOpera...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeSparseFunctionData`

```
    bool input_complete_{false};
    MergeSparseFunctionData merge_sparse_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MergeTopOperatorState`

```
// Merge Top
export struct MergeTopOperatorState : public OperatorState {
    inline explicit MergeTopOperatorState() : OperatorState(PhysicalOperator...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `MessageSinkState`

```

export struct MessageSinkState : public SinkState {
    inline explicit MessageSinkState() : SinkState(SinkStateType::kMessage, 0, 0) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `map`

```
    // This is to cache all input data before calculation.
    std::map<u64, std::vector<std::unique_ptr<DataBlock>>> input_data_blocks_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `match_sparse_scan_function_data`

```
import :match_tensor_scan_function_data;
import :match_sparse_scan_function_data;
import :table_def;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `match_sparse_scan_function_data_`

```

    MatchSparseScanFunctionData match_sparse_scan_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `match_tensor_scan_function_data`

```
import :data_block;
import :match_tensor_scan_function_data;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `match_tensor_scan_function_data_`

```

    std::unique_ptr<MatchTensorScanFunctionData> match_tensor_scan_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `merge`

```
import :table_def;
import :merge_knn_data;
import :create_index_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `merge_knn_data`

```
import :table_def;
import :merge_knn_data;
import :create_index_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `merge_knn_function_data_`

```
    bool input_complete_{false};
    std::shared_ptr<MergeKnnFunctionData> merge_knn_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `merge_sparse_function_data_`

```
    bool input_complete_{false};
    MergeSparseFunctionData merge_sparse_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `message_`

```
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `middle`

```

    std::vector<std::unique_ptr<DataBlock>> middle_sorted_data_blocks_; // middle result
    u32 middle_result_count_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `middle_result_count_`

```
    std::vector<std::unique_ptr<DataBlock>> middle_sorted_data_blocks_; // middle result
    u32 middle_result_count_{};
    std::vector<std::unique_p...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `middle_sorted_data_blocks_`

```

    std::vector<std::unique_ptr<DataBlock>> middle_sorted_data_blocks_; // middle result
    u32 middle_result_count_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `module`

```

export module infinity_core:operator_state;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `move`

```
    inline explicit AggregateOperatorState(std::vector<std::unique_ptr<char[]>> states)
        : OperatorState(PhysicalOperatorType::kAggregate), sta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `moved`

```
        : OperatorState(PhysicalOperatorType::kIndexScan), segment_ids_(std::move(segment_ids)) {}
    std::unique_ptr<std::vector<SegmentID>> segment...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `mutable`

```

    mutable std::mutex sent_data_mutex_;
    bool sent_data_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `mutex`

```

    mutable std::mutex sent_data_mutex_;
    bool sent_data_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)


## N

### `Nested`

```

// Nested Loop
export struct NestedLoopOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `NestedLoopOperatorState`

```
// Nested Loop
export struct NestedLoopOperatorState : public OperatorState {
    inline explicit NestedLoopOperatorState() : OperatorState(PhysicalOp...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `next_idx_`

```
    std::unique_ptr<std::vector<SegmentID>> segment_ids_; // moved from IndexScanSourceState
    u32 next_idx_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `next_op_state_`

```

    inline void SetNextOpState(OperatorState *op_state) { next_op_state_ = op_state; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline SinkStateType state_type() const { return state_type_; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `nullptr`

```
    // Input status
    OperatorState *prev_op_state_{nullptr};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `num_tasks`

```

    inline void SetTaskNum(u64 fragment_id, u64 num_tasks) { num_tasks_[fragment_id] = num_tasks; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `num_tasks_`

```

    inline void SetTaskNum(u64 fragment_id, u64 num_tasks) { num_tasks_[fragment_id] = num_tasks; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `number`

```

    std::map<u64, u64> num_tasks_; // fragment_id -> number of pending tasks

```

[↑ Back to docs](operator_state_cppm_docs.md)


## O

### `OperatorState`

```

export struct OperatorState {
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Optimize`

```

// Optimize
export struct OptimizeOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `OptimizeOperatorState`

```
// Optimize
export struct OptimizeOperatorState : public OperatorState {
    inline explicit OptimizeOperatorState() : OperatorState(PhysicalOperatorT...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Output`

```

    inline void ConnectToPrevOutputOpState(OperatorState *prev_op_state) { prev_op_state_ = prev_op_state; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `op_state`

```
    // Input status
    OperatorState *prev_op_state_{nullptr};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `operator`

```

export module infinity_core:operator_state;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `operator_state`

```

export module infinity_core:operator_state;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `operator_type`

```
import :global_block_id;
import :physical_operator_type;
import :fragment_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `operator_type_`

```
export struct OperatorState {
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
    virtual ~Op...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `output_`

```

    //    std::vector<std::shared_ptr<DataBlock>> output_data_blocks_{};
    std::unique_ptr<KnnScanFunctionData> knn_scan_function_data_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `output_data_blocks_`

```

    //    std::vector<std::shared_ptr<DataBlock>> output_data_blocks_{};
    std::unique_ptr<KnnScanFunctionData> knn_scan_function_data_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)


## P

### `Parallel`

```

// Merge Parallel Aggregate
export struct MergeParallelAggregateOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ParallelAggregateOperatorState`

```
// Merge Parallel Aggregate
export struct MergeParallelAggregateOperatorState : public OperatorState {
    inline explicit MergeParallelAggregateOpera...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `PhysicalOperatorType`

```
export struct OperatorState {
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
    virtual ~Op...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Product`

```

// Cross Product
export struct CrossProductOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Projection`

```

// Projection
export struct ProjectionOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ProjectionOperatorState`

```
// Projection
export struct ProjectionOperatorState : public OperatorState {
    inline explicit ProjectionOperatorState() : OperatorState(PhysicalOpe...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `pending`

```

    std::map<u64, u64> num_tasks_; // fragment_id -> number of pending tasks

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `physical_operator_type`

```
import :global_block_id;
import :physical_operator_type;
import :fragment_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `prev_op_state`

```
    // Input status
    OperatorState *prev_op_state_{nullptr};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `prev_op_state_`

```
    // Input status
    OperatorState *prev_op_state_{nullptr};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `previous`

```

    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> in...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `private`

```

private:
    void MarkCompletedTask(u64 fragment_id);
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ptr`

```
    // Input status
    OperatorState *prev_op_state_{nullptr};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `public`

```
// Aggregate
export struct AggregateOperatorState : public OperatorState {
    inline explicit AggregateOperatorState(std::vector<std::unique_ptr<char...
```

[↑ Back to docs](operator_state_cppm_docs.md)


## Q

### `QueueSinkState`

```

export struct QueueSinkState : public SinkState {
    inline explicit QueueSinkState(u64 fragment_id, u64 task_id) : SinkState(SinkStateType::kQueue,...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `QueueSourceState`

```

export struct QueueSourceState : public SourceState {
    inline explicit QueueSourceState() : SourceState(SourceStateType::kQueue) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)


## R

### `ReadCacheState`

```

export struct ReadCacheState : public OperatorState {
    inline explicit ReadCacheState() : OperatorState(PhysicalOperatorType::kReadCache) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ResultSinkState`

```

export struct ResultSinkState : public SinkState {
    inline explicit ResultSinkState() : SinkState(SinkStateType::kResult, 0, 0) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `result`

```

    std::vector<std::unique_ptr<DataBlock>> middle_sorted_data_blocks_; // middle result
    u32 middle_result_count_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `result_def_`

```

    std::shared_ptr<ColumnDef> result_def_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `result_msg_`

```

    std::unique_ptr<std::string> result_msg_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `return`

```

    inline bool Ok() const { return status_.ok(); }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SegmentID`

```
export struct IndexScanOperatorState : public OperatorState {
    inline explicit IndexScanOperatorState(std::unique_ptr<std::vector<SegmentID>> &&seg...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SetComplete`

```

    inline void SetComplete() { complete_ = true; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SetNextOpState`

```

    inline void SetNextOpState(OperatorState *op_state) { next_op_state_ = op_state; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SetPrevOpState`

```

    inline void SetPrevOpState(OperatorState *prev_op_state) { prev_op_state_ = prev_op_state; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SetTaskNum`

```

    inline void SetTaskNum(u64 fragment_id, u64 num_tasks) { num_tasks_[fragment_id] = num_tasks; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Show`

```

// Show
export struct ShowOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `ShowOperatorState`

```
// Show
export struct ShowOperatorState : public OperatorState {
    inline explicit ShowOperatorState() : OperatorState(PhysicalOperatorType::kShow) ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Since`

```

    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> in...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Sink`

```

// Sink
export enum class SinkStateType {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SinkState`

```
// Sink
export enum class SinkStateType {
    kInvalid,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SinkStateType`

```
// Sink
export enum class SinkStateType {
    kInvalid,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Sort`

```

// Sort
export struct SortOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SortOperatorState`

```
// Sort
export struct SortOperatorState : public OperatorState {
    inline explicit SortOperatorState() : OperatorState(PhysicalOperatorType::kSort) ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Source`

```
        : OperatorState(PhysicalOperatorType::kIndexScan), segment_ids_(std::move(segment_ids)) {}
    std::unique_ptr<std::vector<SegmentID>> segment...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SourceState`

```
        : OperatorState(PhysicalOperatorType::kIndexScan), segment_ids_(std::move(segment_ids)) {}
    std::unique_ptr<std::vector<SegmentID>> segment...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SourceStateType`

```
// Source
export enum class SourceStateType {
    kInvalid,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Status`

```
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};
    bool empty_source_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `SummarySinkState`

```

export struct SummarySinkState : public SinkState {
    inline explicit SummarySinkState() : SinkState(SinkStateType::kSummary, 0, 0), count_(0), sum...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `segment_ids`

```
export struct IndexScanOperatorState : public OperatorState {
    inline explicit IndexScanOperatorState(std::unique_ptr<std::vector<SegmentID>> &&seg...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `segment_ids_`

```
    inline explicit IndexScanOperatorState(std::unique_ptr<std::vector<SegmentID>> &&segment_ids)
        : OperatorState(PhysicalOperatorType::kIndex...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `sent_data_`

```

    mutable std::mutex sent_data_mutex_;
    bool sent_data_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `sent_data_mutex_`

```

    mutable std::mutex sent_data_mutex_;
    bool sent_data_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `shared_ptr`

```

    //    std::vector<std::shared_ptr<DataBlock>> output_data_blocks_{};
    std::unique_ptr<KnnScanFunctionData> knn_scan_function_data_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `size_t`

```
    bool total_hits_count_flag_{};
    size_t total_hits_count_{};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `source`

```
    Status status_{};
    bool empty_source_{false};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `source_queue_`

```

    BlockingQueue<std::shared_ptr<FragmentDataBase>> source_queue_{"QueueSourceState"};

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `state`

```

export module infinity_core:operator_state;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `state_type`

```
export struct SourceState {
    inline explicit SourceState(SourceStateType state_type) : state_type_(state_type) {}

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `state_type_`

```
export struct SourceState {
    inline explicit SourceState(SourceStateType state_type) : state_type_(state_type) {}

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `states`

```
export struct AggregateOperatorState : public OperatorState {
    inline explicit AggregateOperatorState(std::vector<std::unique_ptr<char[]>> states)
...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `states_`

```
    inline explicit AggregateOperatorState(std::vector<std::unique_ptr<char[]>> states)
        : OperatorState(PhysicalOperatorType::kAggregate), sta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `status`

```
import :expression_state;
import :status;
import :hash_table;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `status_`

```

    inline bool Ok() const { return status_.ok(); }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `std`

```
    PhysicalOperatorType operator_type_{PhysicalOperatorType::kInvalid};
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    st...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `string`

```
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `struct`

```

export struct OperatorState {
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `sum_`

```
    u64 count_{0};
    u64 sum_{0};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)


## T

### `Table`

```

class TableScanFunctionData;
class KnnScanFunctionData;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `TableDef`

```
    //    std::vector<std::shared_ptr<DataBlock>> output_{};
    std::shared_ptr<TableDef> table_def_{};
    // For insert, update, delete, update
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `TableScan`

```

class TableScanFunctionData;
class KnnScanFunctionData;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `TableScanFunctionData`

```

class TableScanFunctionData;
class KnnScanFunctionData;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `TableScanOperatorState`

```
// TableScan
export struct TableScanOperatorState : public OperatorState {
    TableScanOperatorState();
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `TableScanSourceState`

```

export struct TableScanSourceState : public SourceState {
    explicit TableScanSourceState(std::shared_ptr<std::vector<GlobalBlockID>> global_ids)
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `This`

```

    /// Since merge agg is the first op, no previous operator state. This ptr is to get input data.
    // std::vector<std::unique_ptr<DataBlock>> in...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Top`

```

// Merge Top
export struct MergeTopOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `TopOperatorState`

```
// Merge Top
export struct MergeTopOperatorState : public OperatorState {
    inline explicit MergeTopOperatorState() : OperatorState(PhysicalOperator...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `table_def`

```
import :match_sparse_scan_function_data;
import :table_def;
import :merge_knn_data;
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `table_def_`

```
    //    std::vector<std::shared_ptr<DataBlock>> output_{};
    std::shared_ptr<TableDef> table_def_{};
    // For insert, update, delete, update
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `table_scan_function_data_`

```

    std::unique_ptr<TableScanFunctionData> table_scan_function_data_{};
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `task_id`

```
    virtual ~SinkState() {}
    inline explicit SinkState(SinkStateType state_type, u64 fragment_id, u64 task_id)
        : fragment_id_(fragment_id),...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `task_id_`

```
    inline explicit SinkState(SinkStateType state_type, u64 fragment_id, u64 task_id)
        : fragment_id_(fragment_id), task_id_(task_id), state_ty...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `tasks`

```

    inline void SetTaskNum(u64 fragment_id, u64 num_tasks) { num_tasks_[fragment_id] = num_tasks; }

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `tell`

```
    // Fusion is the first op, no previous operator state.
    // This is to tell op that source is drained.
    bool input_complete_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `that`

```
    // Fusion is the first op, no previous operator state.
    // This is to tell op that source is drained.
    bool input_complete_{false};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `total_hits_count_`

```

    bool total_hits_count_flag_{};
    size_t total_hits_count_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `total_hits_count_flag_`

```

    bool total_hits_count_flag_{};
    size_t total_hits_count_{};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `true`

```

    inline void SetComplete() { complete_ = true; }

```

[↑ Back to docs](operator_state_cppm_docs.md)


## U

### `UnionAll`

```

// UnionAll
export struct UnionAllOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `UnionAllOperatorState`

```
// UnionAll
export struct UnionAllOperatorState : public OperatorState {
    inline explicit UnionAllOperatorState() : OperatorState(PhysicalOperatorT...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Unnest`

```

// Unnest
export struct UnnestOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `UnnestAggregateOperatorState`

```
// Unnest
export struct UnnestAggregateOperatorState : public OperatorState {
    inline explicit UnnestAggregateOperatorState() : OperatorState(Physi...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `UnnestOperatorState`

```
// Unnest
export struct UnnestOperatorState : public OperatorState {
    inline explicit UnnestOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `Update`

```
};
// Update
export struct UpdateOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `UpdateOperatorState`

```
// Update
export struct UpdateOperatorState : public OperatorState {
    inline explicit UpdateOperatorState() : OperatorState(PhysicalOperatorType::k...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `u32`

```
    std::vector<std::unique_ptr<DataBlock>> middle_sorted_data_blocks_; // middle result
    u32 middle_result_count_{};
    std::vector<std::unique_p...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `u64`

```

    u64 count_{0};
    u64 sum_{0};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `unique_ptr`

```
    PhysicalOperatorType operator_type_{PhysicalOperatorType::kInvalid};
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    st...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `unmerge_sorted_blocks_`

```
    std::vector<std::shared_ptr<ExpressionState>> expr_states_; // expression states
    std::vector<std::unique_ptr<DataBlock>> unmerge_sorted_blocks...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `update`

```
    std::vector<std::unique_ptr<DataBlock>> input_data_blocks_;
    u32 execution_count_{}; // count of middle result update
    bool input_complete_{...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `View`

```

// Create View
export struct CreateViewOperatorState : public OperatorState {
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `vector`

```
    PhysicalOperatorType operator_type_{PhysicalOperatorType::kInvalid};
    std::vector<std::unique_ptr<DataBlock>> data_block_array_{};
    //    st...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `virtual`

```
    inline explicit OperatorState(PhysicalOperatorType operator_type) : operator_type_(operator_type) {}
    virtual ~OperatorState() = default;

```

[↑ Back to docs](operator_state_cppm_docs.md)

### `void`

```

    inline void ConnectToPrevOutputOpState(OperatorState *prev_op_state) { prev_op_state_ = prev_op_state; }

```

[↑ Back to docs](operator_state_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `will`

```

    std::unique_ptr<std::vector<SegmentID>> segment_ids_; // will be moved into IndexScanOperatorState
};
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](operator_state_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
