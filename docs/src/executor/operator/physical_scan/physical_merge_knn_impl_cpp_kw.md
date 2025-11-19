# Keywords Index: physical_merge_knn_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_merge_knn_impl.cpp`
**Total Keywords:** 178

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `auto`

```
bool PhysicalMergeKnn::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto merge_knn_op_state = static_cast<MergeKnnOperato...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `block`

```
import :merge_knn;
import :block_index;
import :buffer_manager;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `block_index`

```
import :merge_knn;
import :block_index;
import :buffer_manager;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `bool`

```

bool PhysicalMergeKnn::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto merge_knn_op_state = static_cast<MergeKnnOperat...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `break`

```
            UnrecoverableError("Invalid elem type");
            break;
        }
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `buffer_manager`

```
import :block_index;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `CompareMax`

```
                case MergeKnnHeapType::kMaxHeap: {
                    ExecuteInner<f32, CompareMax>(query_context, merge_knn_op_state);
             ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `CompareMin`

```
                case MergeKnnHeapType::kMinHeap: {
                    ExecuteInner<f32, CompareMin>(query_context, merge_knn_op_state);
             ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `case`

```
    switch (merge_knn_data.elem_type_) {
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid elem type");
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `char`

```
        size_t query_n = merge_knn_data.query_count_;
        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `column_count`

```
    }
    int column_n = input_data.column_count() - 2;
    if (column_n < 0) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `column_n`

```
    }
    int column_n = input_data.column_count() - 2;
    if (column_n < 0) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `column_vector`

```
import :value;
import :column_vector;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `column_vectors`

```

    auto &dist_column = *input_data.column_vectors[column_n];
    auto &row_id_column = *input_data.column_vectors[column_n + 1];
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `complete`

```
    auto merge_knn_op_state = static_cast<MergeKnnOperatorState *>(operator_state);
    if (merge_knn_op_state->input_complete_) {
        LOG_TRACE("...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## D

### `DataBlock`

```
        if (merge_knn_state->data_block_array_.empty()) {
            merge_knn_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
   ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `DataType`

```
    switch (merge_knn_data.elem_type_) {
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid elem type");
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `data`

```
import :infinity_exception;
import :merge_knn_data;
import :knn_result_handler;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :knn_expression;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `data_block_array_`

```

        if (merge_knn_state->data_block_array_.empty()) {
            merge_knn_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `default`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `default_values`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `dist_column`

```

    auto &dist_column = *input_data.column_vectors[column_n];
    auto &row_id_column = *input_data.column_vectors[column_n + 1];
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `dists`

```

    auto dists = reinterpret_cast<DataType *>(dist_column.data());
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `dynamic_cast`

```

    auto merge_knn = dynamic_cast<MergeKnn<DataType, C, DataType> *>(merge_knn_data.merge_knn_base_.get());
    if (merge_knn == nullptr) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    switch (merge_knn_data.elem_type_) {
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid elem type");
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `End`

```
    if (merge_knn_state->input_complete_) {
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalMergeKnn::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto merge_knn_op_state = static_cast<MergeKnnOperat...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `ExecuteInner`

```
                case MergeKnnHeapType::kMaxHeap: {
                    ExecuteInner<f32, CompareMax>(query_context, merge_knn_op_state);
             ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `elem`

```
    auto &merge_knn_data = *merge_knn_op_state->merge_knn_function_data_;
    switch (merge_knn_data.elem_type_) {
        case EmbeddingDataType::kEl...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `elem_type_`

```
    auto &merge_knn_data = *merge_knn_op_state->merge_knn_function_data_;
    switch (merge_knn_data.elem_type_) {
        case EmbeddingDataType::kEl...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `embedding_type`

```

import embedding_type;
import row_id;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `emplace_back`

```
        if (merge_knn_state->data_block_array_.empty()) {
            merge_knn_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
   ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `empty`

```

        if (merge_knn_state->data_block_array_.empty()) {
            merge_knn_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## F

### `Finalized`

```
    auto &input_data = *merge_knn_state->input_data_block_;
    if (!input_data.Finalized()) {
        UnrecoverableError("Input data block is not fin...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `f32`

```
                case MergeKnnHeapType::kMaxHeap: {
                    ExecuteInner<f32, CompareMax>(query_context, merge_knn_op_state);
             ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `finalized`

```
    if (!input_data.Finalized()) {
        UnrecoverableError("Input data block is not finalized");
    }
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## G

### `GetDistancesByIdx`

```
        for (size_t query_id = 0; query_id < query_n; ++query_id) {
            result_dists_list.emplace_back(reinterpret_cast<char *>(merge_knn->Get...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `GetIDsByIdx`

```
            result_dists_list.emplace_back(reinterpret_cast<char *>(merge_knn->GetDistancesByIdx(query_id)));
            row_ids_list.emplace_back(me...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `GetOutputTypes`

```
            merge_knn_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
            merge_knn_state->data_block_array_[0]->Init(*GetO...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `GetSize`

```
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `get`

```

    auto merge_knn = dynamic_cast<MergeKnn<DataType, C, DataType> *>(merge_knn_data.merge_knn_base_.get());
    if (merge_knn == nullptr) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## H

### `heap`

```
        case EmbeddingDataType::kElemFloat: {
            switch (merge_knn_data.heap_type_) {
                case MergeKnnHeapType::kInvalid: {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `heap_type_`

```
        case EmbeddingDataType::kElemFloat: {
            switch (merge_knn_data.heap_type_) {
                case MergeKnnHeapType::kInvalid: {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Init`

```

void PhysicalMergeKnn::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Input`

```
    if (merge_knn_op_state->input_complete_) {
        LOG_TRACE("PhysicalMergeKnn::Input is complete");
    }
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Invalid`

```
    switch (merge_knn_data.elem_type_) {
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid elem type");
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `i64`

```
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `implemented`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `import`

```

import :physical_merge_knn;
import :query_context;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_merge_knn.impl;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_merge_knn.impl;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :merge_knn_data;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `input_complete_`

```
    auto merge_knn_op_state = static_cast<MergeKnnOperatorState *>(operator_state);
    if (merge_knn_op_state->input_complete_) {
        LOG_TRACE("...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `input_data`

```

    auto &input_data = *merge_knn_state->input_data_block_;
    if (!input_data.Finalized()) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `input_data_block_`

```

    auto &input_data = *merge_knn_state->input_data_block_;
    if (!input_data.Finalized()) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `int`

```
    }
    int column_n = input_data.column_count() - 2;
    if (column_n < 0) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `invalid`

```
    if (column_n < 0) {
        UnrecoverableError("Input data block is invalid");
    }
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `knn`

```

module infinity_core:physical_merge_knn.impl;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `knn_expression`

```
import :data_block;
import :knn_expression;
import :value;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `knn_result_handler`

```
import :merge_knn_data;
import :knn_result_handler;
import :merge_knn;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (merge_knn_op_state->input_complete_) {
        LOG_TRACE("PhysicalMergeKnn::Input is complete");
    }
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `left`

```

void PhysicalMergeKnn::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `logger`

```
import :operator_state;
import :logger;
import :status;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
        if (merge_knn_state->data_block_array_.empty()) {
            merge_knn_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
   ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `MergeKnn`

```

void PhysicalMergeKnn::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `MergeKnnHeapType`

```
            switch (merge_knn_data.heap_type_) {
                case MergeKnnHeapType::kInvalid: {
                    UnrecoverableError("Invalid he...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `MergeKnnOperatorState`

```
bool PhysicalMergeKnn::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto merge_knn_op_state = static_cast<MergeKnnOperato...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `merge`

```

module infinity_core:physical_merge_knn.impl;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `merge_knn`

```

module infinity_core:physical_merge_knn.impl;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `merge_knn_base_`

```

    auto merge_knn = dynamic_cast<MergeKnn<DataType, C, DataType> *>(merge_knn_data.merge_knn_base_.get());
    if (merge_knn == nullptr) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `merge_knn_data`

```
import :infinity_exception;
import :merge_knn_data;
import :knn_result_handler;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `merge_knn_function_data_`

```

    auto &merge_knn_data = *merge_knn_op_state->merge_knn_function_data_;
    switch (merge_knn_data.elem_type_) {
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `merge_knn_op_state`

```
bool PhysicalMergeKnn::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto merge_knn_op_state = static_cast<MergeKnnOperato...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `merge_knn_state`

```
template <typename DataType, template <typename, typename> typename C>
void PhysicalMergeKnn::ExecuteInner(QueryContext *query_context, MergeKnnOperat...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_merge_knn.impl;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `nullptr`

```
    auto merge_knn = dynamic_cast<MergeKnn<DataType, C, DataType> *>(merge_knn_data.merge_knn_base_.get());
    if (merge_knn == nullptr) {
        Un...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMergeKnn::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto merge_knn_op_state = static_cast<MergeKnnOperat...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :logger;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## P

### `PhysicalMergeKnn`

```

void PhysicalMergeKnn::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `physical_merge_knn`

```

module infinity_core:physical_merge_knn.impl;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `physical_operator_type`

```
import :query_context;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalMergeKnn::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `query_context`

```
import :physical_merge_knn;
import :query_context;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `query_count_`

```

        size_t query_n = merge_knn_data.query_count_;
        std::vector<char *> result_dists_list;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `query_id`

```
        std::vector<RowID *> row_ids_list;
        for (size_t query_id = 0; query_id < query_n; ++query_id) {
            result_dists_list.emplace_b...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `query_n`

```

        size_t query_n = merge_knn_data.query_count_;
        std::vector<char *> result_dists_list;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
        }
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `RowID`

```
    auto dists = reinterpret_cast<DataType *>(dist_column.data());
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t row_...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `reinterpret_cast`

```

    auto dists = reinterpret_cast<DataType *>(dist_column.data());
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `reorder`

```
    if (merge_knn_state->input_complete_) {
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `result_dists_list`

```
        size_t query_n = merge_knn_data.query_count_;
        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `result_n`

```
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `return`

```
    }
    return true;
}
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `row_count`

```
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t row_n = input_data.row_count();
    merge_knn->Search(dists, row_ids, r...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `row_id`

```
import embedding_type;
import row_id;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `row_id_column`

```
    auto &dist_column = *input_data.column_vectors[column_n];
    auto &row_id_column = *input_data.column_vectors[column_n + 1];

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `row_ids`

```
    auto dists = reinterpret_cast<DataType *>(dist_column.data());
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t row_...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `row_ids_list`

```
        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
        for (size_t query_id = 0; query_id < query_n; ++quer...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `row_n`

```
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t row_n = input_data.row_count();
    merge_knn->Search(dists, row_ids, r...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## S

### `Search`

```
    size_t row_n = input_data.row_count();
    merge_knn->Search(dists, row_ids, row_n);

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `SetComplete`

```
        this->SetOutput(result_dists_list, row_ids_list, sizeof(DataType), result_n, query_context, merge_knn_state);
        merge_knn_state->SetComp...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `SetOutput`

```
        }
        this->SetOutput(result_dists_list, row_ids_list, sizeof(DataType), result_n, query_context, merge_knn_state);
        merge_knn_stat...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `Status`

```
        default: {
            Status status = Status::NotSupport("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `size_t`

```
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t row_n = input_data.row_count();
    merge_knn->Search(dists, row_ids, r...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `sizeof`

```
        }
        this->SetOutput(result_dists_list, row_ids_list, sizeof(DataType), result_n, query_context, merge_knn_state);
        merge_knn_stat...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalMergeKnn::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto merge_knn_op_state = static_cast<MergeKnnOperato...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `status`

```
import :logger;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `std`

```
        size_t query_n = merge_knn_data.query_count_;
        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `switch`

```
    auto &merge_knn_data = *merge_knn_op_state->merge_knn_function_data_;
    switch (merge_knn_data.elem_type_) {
        case EmbeddingDataType::kEl...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## T

### `template`

```

template <typename DataType, template <typename, typename> typename C>
void PhysicalMergeKnn::ExecuteInner(QueryContext *query_context, MergeKnnOpera...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `type`

```
import :query_context;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `typename`

```

template <typename DataType, template <typename, typename> typename C>
void PhysicalMergeKnn::ExecuteInner(QueryContext *query_context, MergeKnnOpera...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid elem type");
            break;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `value`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `vector`

```
import :value;
import :column_vector;

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `void`

```

void PhysicalMergeKnn::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_knn_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
