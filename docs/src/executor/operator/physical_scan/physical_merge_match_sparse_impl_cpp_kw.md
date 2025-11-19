# Keywords Index: physical_merge_match_sparse_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_merge_match_sparse_impl.cpp`
**Total Keywords:** 212

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `auto`

```
bool PhysicalMergeMatchSparse::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_sparse_state = static_cast<...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `BaseExpression`

```
                                                   std::shared_ptr<MatchSparseExpression> match_sparse_expr,
                                         ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `BaseTableRef`

```
                                                   u64 table_index,
                                                   std::shared_ptr<BaseTableRef> b...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Begin`

```
        auto merge_knn = std::make_unique<MergeHeap>(query_n, topn, std::optional<f32>());
        merge_knn->Begin();
        match_sparse_data.merge...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `base_table_ref`

```
                                                   u64 table_index,
                                                   std::shared_ptr<BaseTableRef> b...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `block`

```
import :default_values;
import :data_block;
import :value;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `bool`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                                ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `break`

```
            ExecuteInner<CompareMin>(query_context, merge_match_sparse_state);
            break;
        }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `buffer_manager`

```
import :infinity_exception;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `CompareMin`

```
        case SparseMetricType::kInnerProduct: {
            ExecuteInner<CompareMin>(query_context, merge_match_sparse_state);
            break;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `cache_result`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                                ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `case`

```
    switch (match_sparse_expr_->metric_type_) {
        case SparseMetricType::kInnerProduct: {
            ExecuteInner<CompareMin>(query_context, me...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `char`

```

        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `column`

```
import :value;
import :column_vector;
import :physical_scan_base;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `column_count`

```
    }
    int column_n = input_data.column_count() - 2;
    if (column_n < 0) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `column_n`

```
    }
    int column_n = input_data.column_count() - 2;
    if (column_n < 0) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `column_vector`

```
import :value;
import :column_vector;
import :physical_scan_base;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `column_vectors`

```
    auto *merge_knn = static_cast<MergeHeap *>(match_sparse_data.merge_knn_base_.get());
    auto &dist_column = *input_data.column_vectors[column_n];...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `count`

```
    }
    int column_n = input_data.column_count() - 2;
    if (column_n < 0) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## D

### `DataBlock`

```
        if (operator_state->data_block_array_.empty()) {
            operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
     ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `DataType`

```
void PhysicalMergeMatchSparse::ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *operator_state) {
    DataType result_type = m...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `data`

```
import :default_values;
import :data_block;
import :value;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :value;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `data_block_array_`

```

        if (operator_state->data_block_array_.empty()) {
            operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import sparse_info;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `default`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `default_values`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `dist_column`

```
    auto *merge_knn = static_cast<MergeHeap *>(match_sparse_data.merge_knn_base_.get());
    auto &dist_column = *input_data.column_vectors[column_n];...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `dists`

```
    auto &row_id_column = *input_data.column_vectors[column_n + 1];
    auto dists = reinterpret_cast<ResultType *>(dist_column.data());
    auto row_...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `double`

```
        case LogicalType::kDouble: {
            ExecuteInner<double, C>(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## E

### `End`

```
    if (operator_state->input_complete_) {
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalMergeMatchSparse::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_sparse_state = static_cast...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `ExecuteInner`

```
        case SparseMetricType::kInnerProduct: {
            ExecuteInner<CompareMin>(query_context, merge_match_sparse_state);
            break;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Expected`

```
size_t PhysicalMergeMatchSparse::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchSparse?");
    return 0;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `emplace_back`

```
        if (operator_state->data_block_array_.empty()) {
            operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
     ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `empty`

```

        if (operator_state->data_block_array_.empty()) {
            operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## F

### `Finalized`

```
    auto &input_data = *operator_state->input_data_block_;
    if (!input_data.Finalized()) {
        UnrecoverableError("Input data block is not fina...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `f32`

```
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
        auto merge_knn = std::make_unique<MergeHeap>(query_n, topn, std::optional<f32>()...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `filter_expression`

```
                                                   std::shared_ptr<MatchSparseExpression> match_sparse_expr,
                                         ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `filter_expression_`

```
    : PhysicalScanBase(id, PhysicalOperatorType::kMergeMatchSparse, std::move(left), nullptr, table_index, base_table_ref, load_metas, cache_result),
...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `finalized`

```
    if (!input_data.Finalized()) {
        UnrecoverableError("Input data block is not finalized");
    }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `float`

```
        case LogicalType::kFloat: {
            ExecuteInner<float, C>(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `fmt`

```
    if (column_n < 0) {
        UnrecoverableError(fmt::format("Invalid column count, {}", column_n));
    }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `format`

```
    if (column_n < 0) {
        UnrecoverableError(fmt::format("Invalid column count, {}", column_n));
    }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## G

### `GetDistancesByIdx`

```
        for (size_t query_id = 0; query_id < query_n; ++query_id) {
            result_dists_list.emplace_back(reinterpret_cast<char *>(merge_knn->Get...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `GetIDsByIdx`

```
            result_dists_list.emplace_back(reinterpret_cast<char *>(merge_knn->GetDistancesByIdx(query_id)));
            row_ids_list.emplace_back(me...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `GetOutputTypes`

```
            operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
            operator_state->data_block_array_[0]->Init(*GetOut...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `GetSize`

```
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `get`

```
    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
        auto merge_knn = std:...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## H

### `heap`

```
    if (operator_state->input_complete_) {
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Init`

```

void PhysicalMergeMatchSparse::Init(QueryContext *query_context) { left_->Init(query_context); }

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Input`

```
    if (!input_data.Finalized()) {
        UnrecoverableError("Input data block is not finalized");
    }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError("Invalid result type.");
        }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `i16`

```
        case LogicalType::kSmallInt: {
            ExecuteInner<i16, C>(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `i32`

```
        case LogicalType::kInteger: {
            ExecuteInner<i32, C>(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `i64`

```
        case LogicalType::kBigInt: {
            ExecuteInner<i64, C>(query_context, operator_state);
            break;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `implemented`

```
        default: {
            UnrecoverableError("Not implemented yet");
        }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `import`

```

import :physical_merge_match_sparse;
import :query_context;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_merge_match_sparse.impl;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_merge_match_sparse.impl;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :buffer_manager;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `input_complete_`

```

    if (operator_state->input_complete_) {
        merge_knn->End(); // reorder the heap
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `input_data`

```

    auto &input_data = *operator_state->input_data_block_;
    if (!input_data.Finalized()) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `input_data_block_`

```

    auto &input_data = *operator_state->input_data_block_;
    if (!input_data.Finalized()) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `int`

```
import match_sparse_expr;
import internal_types;
import logical_type;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `internal_types`

```
import match_sparse_expr;
import internal_types;
import logical_type;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `knn_result_handler`

```
import :physical_scan_base;
import :knn_result_handler;
import :merge_knn;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    auto *merge_match_sparse_state = static_cast<MergeMatchSparseOperatorState *>(operator_state);
    LOG_DEBUG("PhysicalMergeMatchSparse::Execute");...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `LoadMeta`

```
                                                   std::shared_ptr<BaseExpression> filter_expression,
                                                ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `LogicalType`

```
    switch (result_type.type()) {
        case LogicalType::kTinyInt: {
            ExecuteInner<i8, C>(query_context, operator_state);
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `left`

```
PhysicalMergeMatchSparse::PhysicalMergeMatchSparse(u64 id,
                                                   std::unique_ptr<PhysicalOperator> left,
...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `left_`

```

void PhysicalMergeMatchSparse::Init(QueryContext *query_context) { left_->Init(query_context); }

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `load_metas`

```
                                                   std::shared_ptr<BaseExpression> filter_expression,
                                                ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `logger`

```
import :operator_state;
import :logger;
import :status;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
        if (operator_state->data_block_array_.empty()) {
            operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
     ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `MatchSparseExpression`

```
                                                   std::shared_ptr<BaseTableRef> base_table_ref,
                                                   st...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `MergeHeap`

```

    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `MergeKnn`

```

    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `MergeMatchSparseOperatorState`

```
bool PhysicalMergeMatchSparse::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_sparse_state = static_cast<...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `MergeSparseFunctionData`

```
    size_t topn = match_sparse_expr_->topn_;
    MergeSparseFunctionData &match_sparse_data = operator_state->merge_sparse_function_data_;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `make_unique`

```
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
        auto merge_knn = std::make_unique<MergeHeap>(query_n, topn, std::optional<f32>()...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `match_sparse_data`

```
    size_t topn = match_sparse_expr_->topn_;
    MergeSparseFunctionData &match_sparse_data = operator_state->merge_sparse_function_data_;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `match_sparse_expr`

```
import sparse_info;
import match_sparse_expr;
import internal_types;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `match_sparse_expr_`

```
    : PhysicalScanBase(id, PhysicalOperatorType::kMergeMatchSparse, std::move(left), nullptr, table_index, base_table_ref, load_metas, cache_result),
...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `match_sparse_scan_function_data`

```
import :merge_knn;
import :match_sparse_scan_function_data;
import :result_cache_manager;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `merge_knn`

```
import :knn_result_handler;
import :merge_knn;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `merge_knn_base_`

```
    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
        auto merge_knn = std:...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `merge_match_sparse_state`

```
bool PhysicalMergeMatchSparse::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_sparse_state = static_cast<...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `merge_sparse_function_data_`

```
    size_t topn = match_sparse_expr_->topn_;
    MergeSparseFunctionData &match_sparse_data = operator_state->merge_sparse_function_data_;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `metric_type_`

```

    switch (match_sparse_expr_->metric_type_) {
        case SparseMetricType::kInnerProduct: {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_merge_match_sparse.impl;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `move`

```
                                                   bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kMergeMatchSparse, std::move(le...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## N

### `Not`

```
size_t PhysicalMergeMatchSparse::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchSparse?");
    return 0;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `nullptr`

```
                                                   bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kMergeMatchSparse, std::move(le...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMergeMatchSparse::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_sparse_state = static_cast...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :logger;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `optional`

```
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
        auto merge_knn = std::make_unique<MergeHeap>(query_n, topn, std::optional<f32>()...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## P

### `PhysicalMergeMatchSparse`

```

PhysicalMergeMatchSparse::PhysicalMergeMatchSparse(u64 id,
                                                   std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `PhysicalOperator`

```
PhysicalMergeMatchSparse::PhysicalMergeMatchSparse(u64 id,
                                                   std::unique_ptr<PhysicalOperator> left,
...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                                   bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kMergeMatchSparse, std::move(le...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `PhysicalScanBase`

```
                                                   bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kMergeMatchSparse, std::move(le...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `physical_merge_match_sparse`

```

module infinity_core:physical_merge_match_sparse.impl;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `physical_operator_type`

```
import :query_context;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `physical_scan_base`

```
import :column_vector;
import :physical_scan_base;
import :knn_result_handler;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalMergeMatchSparse::Init(QueryContext *query_context) { left_->Init(query_context); }

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `query_context`

```
import :physical_merge_match_sparse;
import :query_context;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `query_id`

```
        std::vector<RowID *> row_ids_list;
        for (size_t query_id = 0; query_id < query_n; ++query_id) {
            result_dists_list.emplace_b...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `query_n`

```
void PhysicalMergeMatchSparse::ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *operator_state) {
    size_t query_n = match_s...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `query_n_`

```
void PhysicalMergeMatchSparse::ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *operator_state) {
    size_t query_n = match_s...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## R

### `ResultType`

```

template <typename ResultType, template <typename, typename> typename C>
void PhysicalMergeMatchSparse::ExecuteInner(QueryContext *query_context, Mer...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `RowID`

```
    auto dists = reinterpret_cast<ResultType *>(dist_column.data());
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t ro...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `reinterpret_cast`

```
    auto &row_id_column = *input_data.column_vectors[column_n + 1];
    auto dists = reinterpret_cast<ResultType *>(dist_column.data());
    auto row_...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `reorder`

```
    if (operator_state->input_complete_) {
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `result`

```
import :physical_scan_base;
import :knn_result_handler;
import :merge_knn;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `result_cache_manager`

```
import :match_sparse_scan_function_data;
import :result_cache_manager;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `result_dists_list`

```

        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `result_n`

```
        merge_knn->End(); // reorder the heap
        i64 result_n = merge_knn->GetSize();

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `result_type`

```
void PhysicalMergeMatchSparse::ExecuteInner(QueryContext *query_context, MergeMatchSparseOperatorState *operator_state) {
    DataType result_type = m...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `return`

```
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchSparse?");
    return 0;
}
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `row_count`

```
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t row_n = input_data.row_count();
    merge_knn->Search(dists, row_ids, r...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `row_id_column`

```
    auto &dist_column = *input_data.column_vectors[column_n];
    auto &row_id_column = *input_data.column_vectors[column_n + 1];
    auto dists = rei...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `row_ids`

```
    auto dists = reinterpret_cast<ResultType *>(dist_column.data());
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t ro...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `row_ids_list`

```
        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
        for (size_t query_id = 0; query_id < query_n; ++quer...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `row_n`

```
    auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
    size_t row_n = input_data.row_count();
    merge_knn->Search(dists, row_ids, r...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## S

### `Search`

```
    size_t row_n = input_data.row_count();
    merge_knn->Search(dists, row_ids, row_n);

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `SetComplete`

```
        this->SetOutput(result_dists_list, row_ids_list, sizeof(ResultType), result_n, query_context, operator_state);
        operator_state->SetComp...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `SetOutput`

```
        }
        this->SetOutput(result_dists_list, row_ids_list, sizeof(ResultType), result_n, query_context, operator_state);
        operator_stat...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `SparseMetricType`

```
    switch (match_sparse_expr_->metric_type_) {
        case SparseMetricType::kInnerProduct: {
            ExecuteInner<CompareMin>(query_context, me...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `shared_ptr`

```
                                                   u64 table_index,
                                                   std::shared_ptr<BaseTableRef> b...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `size_t`

```

size_t PhysicalMergeMatchSparse::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchSparse?");
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `sizeof`

```
        }
        this->SetOutput(result_dists_list, row_ids_list, sizeof(ResultType), result_n, query_context, operator_state);
        operator_stat...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `sparse_info`

```
import data_type;
import sparse_info;
import match_sparse_expr;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalMergeMatchSparse::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_sparse_state = static_cast<...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `status`

```
import :logger;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `std`

```
PhysicalMergeMatchSparse::PhysicalMergeMatchSparse(u64 id,
                                                   std::unique_ptr<PhysicalOperator> left,
...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `switch`

```

    switch (match_sparse_expr_->metric_type_) {
        case SparseMetricType::kInnerProduct: {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## T

### `TaskletCount`

```

size_t PhysicalMergeMatchSparse::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchSparse?");
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `Type`

```
                                                   bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kMergeMatchSparse, std::move(le...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `table_index`

```
                                                   std::unique_ptr<PhysicalOperator> left,
                                                   u64 tabl...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `template`

```

template <template <typename, typename> typename C>
void PhysicalMergeMatchSparse::ExecuteInner(QueryContext *query_context, MergeMatchSparseOperator...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `topn`

```
    size_t query_n = match_sparse_expr_->query_n_;
    size_t topn = match_sparse_expr_->topn_;
    MergeSparseFunctionData &match_sparse_data = opera...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `topn_`

```
    size_t query_n = match_sparse_expr_->query_n_;
    size_t topn = match_sparse_expr_->topn_;
    MergeSparseFunctionData &match_sparse_data = opera...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `true`

```

    return true;
}
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `type`

```
import :query_context;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `typename`

```

template <template <typename, typename> typename C>
void PhysicalMergeMatchSparse::ExecuteInner(QueryContext *query_context, MergeMatchSparseOperator...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `UnrecoverableError`

```
size_t PhysicalMergeMatchSparse::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchSparse?");
    return 0;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `u64`

```

PhysicalMergeMatchSparse::PhysicalMergeMatchSparse(u64 id,
                                                   std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `unique_ptr`

```
PhysicalMergeMatchSparse::PhysicalMergeMatchSparse(u64 id,
                                                   std::unique_ptr<PhysicalOperator> left,
...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `using`

```

    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    if (match_sparse_data.merge_knn_base_.get() == nullptr) {
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `value`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `vector`

```
import :value;
import :column_vector;
import :physical_scan_base;
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `void`

```

void PhysicalMergeMatchSparse::Init(QueryContext *query_context) { left_->Init(query_context); }

```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `yet`

```
        default: {
            UnrecoverableError("Not implemented yet");
        }
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_sparse_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
