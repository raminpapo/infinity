# Keywords Index: operator_state_impl.cpp

**Source:** `src/executor/operator_state_impl.cpp`
**Total Keywords:** 199

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `Agg`

```
        }
        case PhysicalOperatorType::kMergeAggregate: {
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get()...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `auto`

```
void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
    if (it != num_tasks_.end()) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `bool`

```
// True or false doesn't mean the source data is error or not.
bool QueueSourceState::GetData() {
    std::shared_ptr<FragmentDataBase> fragment_data_...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `CompactOperatorState`

```

CompactOperatorState::CompactOperatorState(std::shared_ptr<CompactStateData> compact_state_data)
    : OperatorState(PhysicalOperatorType::kCompact),...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `CompactStateData`

```

CompactOperatorState::CompactOperatorState(std::shared_ptr<CompactStateData> compact_state_data)
    : OperatorState(PhysicalOperatorType::kCompact),...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `case`

```
    switch (fragment_data_base->type_) {
        case FragmentDataType::kData: {
            auto *fragment_data = static_cast<FragmentData *>(fragmen...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `child`

```
    } else {
        UnrecoverableError("Get unexpected data from child fragment");
    }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `compact_state_data`

```
import :knn_scan_data;
import :compact_state_data;

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `compact_state_data_`

```
CompactOperatorState::CompactOperatorState(std::shared_ptr<CompactStateData> compact_state_data)
    : OperatorState(PhysicalOperatorType::kCompact), ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `complete`

```

// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `completed`

```
                (!fragment_data->data_idx_.has_value() || fragment_data->data_idx_.value() + 1 == fragment_data->data_count_)) {
                // fr...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## D

### `data`

```
import :operator_state;
import :data_block;
import :physical_operator_type;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :physical_operator_type;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `data_block_`

```
            MergeKnnOperatorState *merge_knn_op_state = (MergeKnnOperatorState *)next_op_state;
            if (fragment_data->data_block_) {
        ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `data_count_`

```
            if (fragment_data->is_last_ &&
                (!fragment_data->data_idx_.has_value() || fragment_data->data_idx_.value() + 1 == fragment_...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `data_idx_`

```
            if (fragment_data->is_last_ &&
                (!fragment_data->data_idx_.has_value() || fragment_data->data_idx_.value() + 1 == fragment_...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `default`

```
TableScanOperatorState::TableScanOperatorState() : OperatorState(PhysicalOperatorType::kTableScan) {}
TableScanOperatorState::~TableScanOperatorState(...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `doesn`

```
// A false return value indicate there are more data need to read from source.
// True or false doesn't mean the source data is error or not.
bool Que...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `else`

```
        }
    } else {
        UnrecoverableError("Get unexpected data from child fragment");
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `empty`

```
    if (!source_queue_.TryDequeue(fragment_data_base)) {
        UnrecoverableError("This task should not be scheduled if the source queue is empty");...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `end`

```
    auto it = num_tasks_.find(fragment_id);
    if (it != num_tasks_.end()) {
        u64 &pending_tasks = it->second;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `erase`

```
        if (pending_tasks == 0) {
            num_tasks_.erase(it);
        }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `error`

```
// A false return value indicate there are more data need to read from source.
// True or false doesn't mean the source data is error or not.
bool Que...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## F

### `FFF`

```
            //     if (row == 0) {
            //         // LOG_WARN("FFF");
            //     } else {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `FragmentData`

```
bool QueueSourceState::GetData() {
    std::shared_ptr<FragmentDataBase> fragment_data_base = nullptr;
    if (!source_queue_.TryDequeue(fragment_data...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `FragmentDataBase`

```
bool QueueSourceState::GetData() {
    std::shared_ptr<FragmentDataBase> fragment_data_base = nullptr;
    if (!source_queue_.TryDequeue(fragment_data...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `FragmentDataType`

```
    switch (fragment_data_base->type_) {
        case FragmentDataType::kData: {
            auto *fragment_data = static_cast<FragmentData *>(fragmen...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `FragmentError`

```
        case FragmentDataType::kError: {
            auto *fragment_error = static_cast<FragmentError *>(fragment_data_base.get());
            if (th...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `FragmentNone`

```
        case FragmentDataType::kNone: {
            auto *fragment_none = static_cast<FragmentNone *>(fragment_data_base.get());
            MarkCompl...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `FusionOperatorState`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            FusionOperatorState *fusion_op_state = (FusionOpe...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `false`

```
// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
// True or false...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `find`

```
void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
    if (it != num_tasks_.end()) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `first`

```
            if (this->status_.ok()) {
                // Only record the first error of input data.
                this->status_ = std::move(fragment...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fmt`

```
            //         auto i = v.value_.integer;
            //         LOG_WARN(fmt::format("Merge Agg: task id {}, fragment id {}, completed {}, {}...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `format`

```
            //         auto i = v.value_.integer;
            //         LOG_WARN(fmt::format("Merge Agg: task id {}, fragment id {}, completed {}, {}...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fragment`

```
import :physical_operator_type;
import :fragment_data;
import :infinity_exception;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fragment_data`

```
import :physical_operator_type;
import :fragment_data;
import :infinity_exception;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fragment_data_base`

```
bool QueueSourceState::GetData() {
    std::shared_ptr<FragmentDataBase> fragment_data_base = nullptr;
    if (!source_queue_.TryDequeue(fragment_data...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fragment_error`

```
        case FragmentDataType::kError: {
            auto *fragment_error = static_cast<FragmentError *>(fragment_data_base.get());
            if (th...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fragment_id`

```

void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fragment_id_`

```
                // fragment completed
                MarkCompletedTask(fragment_data->fragment_id_);
            }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fragment_none`

```
        case FragmentDataType::kNone: {
            auto *fragment_none = static_cast<FragmentNone *>(fragment_data_base.get());
            MarkCompl...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `from`

```
    } else {
        UnrecoverableError("Get unexpected data from child fragment");
    }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `fusion_op_state`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            FusionOperatorState *fusion_op_state = (FusionOpe...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## G

### `Get`

```
    } else {
        UnrecoverableError("Get unexpected data from child fragment");
    }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `GetData`

```
// True or false doesn't mean the source data is error or not.
bool QueueSourceState::GetData() {
    std::shared_ptr<FragmentDataBase> fragment_data_...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `GetValue`

```
            //     } else {
            //         auto v = merge_aggregate_op_state->input_data_block_->GetValue(0, 0);
            //         auto t...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `get`

```
        case FragmentDataType::kData: {
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            if (fragm...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## H

### `has_value`

```
            if (fragment_data->is_last_ &&
                (!fragment_data->data_idx_.has_value() || fragment_data->data_idx_.value() + 1 == fragment_...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `import`

```

import :operator_state;
import :data_block;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `indicate`

```

// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:operator_state.impl;

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:operator_state.impl;

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `infinity_exception`

```
import :fragment_data;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `input`

```
            if (this->status_.ok()) {
                // Only record the first error of input data.
                this->status_ = std::move(fragment...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `input_complete_`

```
            }
            merge_knn_op_state->input_complete_ = completed;
            break;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `input_data_block_`

```
            if (fragment_data->data_block_) {
                merge_knn_op_state->input_data_block_ = std::move(fragment_data->data_block_);
         ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `input_data_blocks_`

```
            if (fragment_data->data_block_) {
                merge_match_tensor_op_state->input_data_blocks_.push_back(std::move(fragment_data->data_...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `integer`

```
            //         auto si = v.value_.small_int;
            //         auto i = v.value_.integer;
            //         LOG_WARN(fmt::format("Me...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `is_last_`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            if (fragment_data->is_last_ &&
                (!...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `KnnScanOperatorState`

```

KnnScanOperatorState::KnnScanOperatorState() : OperatorState(PhysicalOperatorType::kKnnScan) {}
KnnScanOperatorState::~KnnScanOperatorState() = defau...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `knn_scan_data`

```
import :table_scan_function_data;
import :knn_scan_data;
import :compact_state_data;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `LOG_WARN`

```
            //     if (row == 0) {
            //         // LOG_WARN("FFF");
            //     } else {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `limit_op_state`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeLimitOperatorState *limit_op_state = (MergeL...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :table_scan_function_data;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## M

### `MarkCompletedTask`

```

void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `Merge`

```
    switch (next_op_state->operator_type_) {
        case PhysicalOperatorType::kMergeKnn: {
            auto *fragment_data = static_cast<FragmentDat...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `MergeAggregateOperatorState`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeAggregateOperatorState *merge_aggregate_op_s...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `MergeKnnOperatorState`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeKnnOperatorState *merge_knn_op_state = (Merg...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `MergeLimitOperatorState`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeLimitOperatorState *limit_op_state = (MergeL...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `MergeMatchSparseOperatorState`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            auto *merge_match_sparse_op_state = static_cast<M...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `MergeMatchTensorOperatorState`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeMatchTensorOperatorState *merge_match_tensor...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `MergeTopOperatorState`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            auto top_op_state = (MergeTopOperatorState *)next...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `mean`

```
// A false return value indicate there are more data need to read from source.
// True or false doesn't mean the source data is error or not.
bool Que...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `merge_aggregate_op_state`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeAggregateOperatorState *merge_aggregate_op_s...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `merge_knn_op_state`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeKnnOperatorState *merge_knn_op_state = (Merg...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `merge_match_sparse_op_state`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            auto *merge_match_sparse_op_state = static_cast<M...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `merge_match_tensor_op_state`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            MergeMatchTensorOperatorState *merge_match_tensor...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `message`

```
            }
            // Get an error message from predecessor fragment
            MarkCompletedTask(fragment_error->fragment_id_);
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `module`

```

module infinity_core:operator_state.impl;

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `more`

```
// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
// True or false...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `move`

```
                // Only record the first error of input data.
                this->status_ = std::move(fragment_error->status_);
            }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            UnrecoverableError("Not support fragment data type");
            break;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `NotAllowEnqueue`

```
            if (limit_op_state->input_complete_) {
                source_queue_.NotAllowEnqueue();
            }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `need`

```
// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
// True or false...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `next_op_state`

```
    bool completed = num_tasks_.empty();
    OperatorState *next_op_state = this->next_op_state_;
    switch (next_op_state->operator_type_) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `next_op_state_`

```
    bool completed = num_tasks_.empty();
    OperatorState *next_op_state = this->next_op_state_;
    switch (next_op_state->operator_type_) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `nullptr`

```
bool QueueSourceState::GetData() {
    std::shared_ptr<FragmentDataBase> fragment_data_base = nullptr;
    if (!source_queue_.TryDequeue(fragment_data...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `num_tasks_`

```
void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
    if (it != num_tasks_.end()) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## O

### `Only`

```
            if (this->status_.ok()) {
                // Only record the first error of input data.
                this->status_ = std::move(fragment...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `OperatorState`

```

TableScanOperatorState::TableScanOperatorState() : OperatorState(PhysicalOperatorType::kTableScan) {}
TableScanOperatorState::~TableScanOperatorState...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `operator`

```

module infinity_core:operator_state.impl;

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `operator_state`

```

module infinity_core:operator_state.impl;

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `operator_type_`

```
    OperatorState *next_op_state = this->next_op_state_;
    switch (next_op_state->operator_type_) {
        case PhysicalOperatorType::kMergeKnn: {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## P

### `PhysicalOperatorType`

```

TableScanOperatorState::TableScanOperatorState() : OperatorState(PhysicalOperatorType::kTableScan) {}
TableScanOperatorState::~TableScanOperatorState...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `pending_tasks`

```
    if (it != num_tasks_.end()) {
        u64 &pending_tasks = it->second;
        pending_tasks--;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_block;
import :physical_operator_type;
import :fragment_data;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `predecessor`

```
            }
            // Get an error message from predecessor fragment
            MarkCompletedTask(fragment_error->fragment_id_);
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `push_back`

```
            if (fragment_data->data_block_) {
                merge_match_tensor_op_state->input_data_blocks_.push_back(std::move(fragment_data->data_...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## Q

### `QueueSourceState`

```

void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `queue`

```
    std::shared_ptr<FragmentDataBase> fragment_data_base = nullptr;
    if (!source_queue_.TryDequeue(fragment_data_base)) {
        UnrecoverableErro...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## R

### `read`

```
// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
// True or false...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `record`

```
            if (this->status_.ok()) {
                // Only record the first error of input data.
                this->status_ = std::move(fragment...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `return`

```

// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `row`

```
            // {
            //     auto row = merge_aggregate_op_state->input_data_block_->row_count();
            //     if (row == 0) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `row_count`

```
            // {
            //     auto row = merge_aggregate_op_state->input_data_block_->row_count();
            //     if (row == 0) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `scheduled`

```
    if (!source_queue_.TryDequeue(fragment_data_base)) {
        UnrecoverableError("This task should not be scheduled if the source queue is empty");...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `second`

```
    if (it != num_tasks_.end()) {
        u64 &pending_tasks = it->second;
        pending_tasks--;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `shared_ptr`

```

CompactOperatorState::CompactOperatorState(std::shared_ptr<CompactStateData> compact_state_data)
    : OperatorState(PhysicalOperatorType::kCompact),...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `should`

```
    if (!source_queue_.TryDequeue(fragment_data_base)) {
        UnrecoverableError("This task should not be scheduled if the source queue is empty");...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `small_int`

```
            //         auto ti = v.value_.tiny_int;
            //         auto si = v.value_.small_int;
            //         auto i = v.value_.inte...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `source`

```

// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `source_queue_`

```
    std::shared_ptr<FragmentDataBase> fragment_data_base = nullptr;
    if (!source_queue_.TryDequeue(fragment_data_base)) {
        UnrecoverableErro...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `static_cast`

```
        case FragmentDataType::kData: {
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            if (fragm...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `status_`

```
            auto *fragment_error = static_cast<FragmentError *>(fragment_data_base.get());
            if (this->status_.ok()) {
                // On...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `std`

```

CompactOperatorState::CompactOperatorState(std::shared_ptr<CompactStateData> compact_state_data)
    : OperatorState(PhysicalOperatorType::kCompact),...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `support`

```
        default: {
            UnrecoverableError("Not support fragment data type");
            break;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `switch`

```

    switch (fragment_data_base->type_) {
        case FragmentDataType::kData: {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## T

### `TableScanOperatorState`

```

TableScanOperatorState::TableScanOperatorState() : OperatorState(PhysicalOperatorType::kTableScan) {}
TableScanOperatorState::~TableScanOperatorState...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `This`

```
    if (!source_queue_.TryDequeue(fragment_data_base)) {
        UnrecoverableError("This task should not be scheduled if the source queue is empty");...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `True`

```
// A false return value indicate there are more data need to read from source.
// True or false doesn't mean the source data is error or not.
bool Que...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `TryDequeue`

```
    std::shared_ptr<FragmentDataBase> fragment_data_base = nullptr;
    if (!source_queue_.TryDequeue(fragment_data_base)) {
        UnrecoverableErro...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `table_scan_function_data`

```
import :logger;
import :table_scan_function_data;
import :knn_scan_data;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `task`

```
void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
    if (it != num_tasks_.end()) {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `task_id_`

```
            //         LOG_WARN(fmt::format("Merge Agg: task id {}, fragment id {}, completed {}, {} {} {}",
            //                           ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `there`

```
// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
// True or false...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `tiny_int`

```
            //         auto v = merge_aggregate_op_state->input_data_block_->GetValue(0, 0);
            //         auto ti = v.value_.tiny_int;
     ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `top_op_state`

```
            auto *fragment_data = static_cast<FragmentData *>(fragment_data_base.get());
            auto top_op_state = (MergeTopOperatorState *)next...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `total_hits_count_`

```
            }
            if (fragment_data->total_hits_count_flag_) {
                limit_op_state->total_hits_count_flag_ = true;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `total_hits_count_flag_`

```
            }
            if (fragment_data->total_hits_count_flag_) {
                limit_op_state->total_hits_count_flag_ = true;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `true`

```

// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `type`

```
import :data_block;
import :physical_operator_type;
import :fragment_data;
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `type_`

```

    switch (fragment_data_base->type_) {
        case FragmentDataType::kData: {
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `UnrecoverableError`

```
    } else {
        UnrecoverableError("Get unexpected data from child fragment");
    }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `u64`

```

void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `unexpected`

```
    } else {
        UnrecoverableError("Get unexpected data from child fragment");
    }
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `value`

```

// A true return value indicate the source is complete
// A false return value indicate there are more data need to read from source.
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `value_`

```
            //         auto v = merge_aggregate_op_state->input_data_block_->GetValue(0, 0);
            //         auto ti = v.value_.tiny_int;
     ...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `void`

```

void QueueSourceState::MarkCompletedTask(u64 fragment_id) {
    auto it = num_tasks_.find(fragment_id);
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](operator_state_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
