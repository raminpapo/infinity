# Keywords Index: physical_sort_impl.cpp

**Source:** `src/executor/operator/physical_sort_impl.cpp`
**Total Keywords:** 206

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `AppendWith`

```
        for (size_t column_id = 0; column_id < output_column_vectors.size(); ++column_id) {
            output_column_vectors[column_id]->AppendWith(*...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `auto`

```
    bool Compare(BlockRawIndex left_index, BlockRawIndex right_index) {
        auto &left = eval_results_[left_index.block_idx_];
        auto &right...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `BaseExpression`

```
                        const std::vector<std::unique_ptr<DataBlock>> &order_by_blocks,
                        const std::vector<std::shared_ptr<Base...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `BlockRawIndex`

```

struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Blocks`

```

    // Blocks -> Expressions
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_results_;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `base_expression`

```
import :expression_state;
import :base_expression;
import :expression_evaluator;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `begin`

```

    auto ptr_a = indexes_a.begin();
    auto ptr_b = indexes_b.begin();
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block`

```
import :data_table;
import :data_block;
import :default_values;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block_comparator`

```
    auto &expr_states = (static_cast<SortOperatorState *>(operator_state))->expr_states_;
    auto block_comparator = Comparator(prefer_left_function_...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block_count`

```
    size_t start_block_index = output_blocks.size();
    auto block_count = (block_indexes.size() + DEFAULT_BLOCK_CAPACITY - 1) / DEFAULT_BLOCK_CAPACI...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block_id`

```
struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
    ~BlockRawIndex() = default;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block_idx`

```
struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
    ~BlockRawIndex() = default;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block_idx_`

```
struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
    ~BlockRawIndex() = default;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block_index`

```
                     std::vector<std::unique_ptr<DataBlock>> &output_blocks,
                     const std::vector<BlockRawIndex> &block_indexes) {
 ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `block_indexes`

```
                     std::vector<std::unique_ptr<DataBlock>> &output_blocks,
                     const std::vector<BlockRawIndex> &block_indexes) {
 ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `bool`

```

    bool Compare(BlockRawIndex left_index, BlockRawIndex right_index) {
        auto &left = eval_results_[left_index.block_idx_];
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `ColumnVector`

```
    // Blocks -> Expressions
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_results_;
};
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Comparator`

```

class Comparator {
public:
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Compare`

```
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `CompareTwoRowAndPreferLeft`

```
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Complete`

```

    if (!prev_op_state->Complete()) {
        return false;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `CopyWithIndexes`

```

void CopyWithIndexes(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                     std::vector<std::unique_ptr<DataBlock>> &outpu...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `careful`

```
    std::sort(block_indexes.begin(), block_indexes.end(), [&block_comparator](BlockRawIndex x, BlockRawIndex y) -> bool {
        // Be careful! std::...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `class`

```

class Comparator {
public:
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `clear`

```
    CopyWithIndexes(pre_op_state->data_block_array_, sort_operator_state->unmerge_sorted_blocks_, block_indexes);
    prev_op_state->data_block_array_...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `column_id`

```

        for (size_t column_id = 0; column_id < output_column_vectors.size(); ++column_id) {
            output_column_vectors[column_id]->AppendWith(...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `column_vector`

```
import :default_values;
import :column_vector;
import :expression_state;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `column_vectors`

```
        auto &block_index = block_indexes[index_idx];
        const std::vector<std::shared_ptr<ColumnVector>> &output_column_vectors =
            ou...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `comparator`

```

std::vector<BlockRawIndex> MergeTwoIndexes(std::vector<BlockRawIndex> &&indexes_a, std::vector<BlockRawIndex> &&indexes_b, Comparator &comparator) {
...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `const`

```
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    size_t start_block_index = output_blocks.size();
    auto block_count = (block_indexes.size() + DEFAULT_BLOCK_CAPACITY - 1) / DEFAULT_BLOCK_CAPACI...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `DataBlock`

```
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<DataBlock>> ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `data_block`

```
import :data_table;
import :data_block;
import :default_values;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `data_block_array_`

```

    block_indexes.reserve(pre_op_state->data_block_array_.size() * DEFAULT_BLOCK_CAPACITY);
    // filling block_indexes
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :data_block;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `default`

```
import :data_block;
import :default_values;
import :column_vector;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `default_values`

```
import :data_block;
import :default_values;
import :column_vector;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalSort::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `ExpressionState`

```
                        const std::vector<std::shared_ptr<BaseExpression>> &expressions,
                        std::vector<std::shared_ptr<Expressio...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Expressions`

```

    // Blocks -> Expressions
    std::vector<std::vector<std::shared_ptr<ColumnVector>>> eval_results_;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `else`

```
            ++ptr_a;
        } else {
            merged_indexes.push_back(*ptr_b);
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `emplace_back`

```
    for (u32 i = 0; i < sort_expr_count; ++i) {
        sort_functions.emplace_back(PhysicalTop::GenerateSortFunction(order_by_types_[i], expressions_...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `empty`

```
    void Init() {
        if (order_by_blocks_.empty()) {
            return;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `end`

```

    while (ptr_a != indexes_a.end() && ptr_b != indexes_b.end()) {
        if (comparator.Compare(*ptr_a, *ptr_b)) {
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `eval_results_`

```
        }
        eval_results_ = TopSolver::GetEvalColumns(expressions_, expr_states_, order_by_blocks_);
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `explicit`

```
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `expr_states`

```
                        const std::vector<std::shared_ptr<BaseExpression>> &expressions,
                        std::vector<std::shared_ptr<Expressio...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `expr_states_`

```
                        std::vector<std::shared_ptr<ExpressionState>> &expr_states)
        : prefer_left_function_(prefer_left_function), order_by_bl...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `expression_evaluator`

```
import :base_expression;
import :expression_evaluator;
import :physical_operator_type;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `expression_state`

```
import :column_vector;
import :expression_state;
import :base_expression;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `expressions`

```
                        const std::vector<std::unique_ptr<DataBlock>> &order_by_blocks,
                        const std::vector<std::shared_ptr<Base...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `expressions_`

```
                        std::vector<std::shared_ptr<ExpressionState>> &expr_states)
        : prefer_left_function_(prefer_left_function), order_by_bl...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## F

### `Finalize`

```
    for (size_t i = 0; i < block_count; ++i) {
        output_blocks[i + start_block_index]->Finalize();
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `false`

```
    if (!prev_op_state->Complete()) {
        return false;
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `filling`

```
    block_indexes.reserve(pre_op_state->data_block_array_.size() * DEFAULT_BLOCK_CAPACITY);
    // filling block_indexes
    for (u32 block_id = 0; bl...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `function`

```
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## G

### `Generate`

```
    for (u32 i = 0; i < sort_expr_count; ++i) {
        sort_functions.emplace_back(PhysicalTop::GenerateSortFunction(order_by_types_[i], expressions_...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `GenerateSortFunction`

```
    for (u32 i = 0; i < sort_expr_count; ++i) {
        sort_functions.emplace_back(PhysicalTop::GenerateSortFunction(order_by_types_[i], expressions_...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `GetEvalColumns`

```
        }
        eval_results_ = TopSolver::GetEvalColumns(expressions_, expr_states_, order_by_blocks_);
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `get`

```
        for (size_t column_id = 0; column_id < output_column_vectors.size(); ++column_id) {
            output_column_vectors[column_id]->AppendWith(*...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Init`

```

    void Init() {
        if (order_by_blocks_.empty()) {
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `import`

```

import :physical_sort;
import :query_context;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `index_idx`

```
    }
    for (size_t index_idx = 0; index_idx < block_indexes.size(); ++index_idx) {
        auto &block_index = block_indexes[index_idx];
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `indexes`

```

std::vector<BlockRawIndex> MergeTwoIndexes(std::vector<BlockRawIndex> &&indexes_a, std::vector<BlockRawIndex> &&indexes_b, Comparator &comparator) {
...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `indexes_a`

```

std::vector<BlockRawIndex> MergeTwoIndexes(std::vector<BlockRawIndex> &&indexes_a, std::vector<BlockRawIndex> &&indexes_b, Comparator &comparator) {
...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `indexes_b`

```

std::vector<BlockRawIndex> MergeTwoIndexes(std::vector<BlockRawIndex> &&indexes_a, std::vector<BlockRawIndex> &&indexes_b, Comparator &comparator) {
...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `indexes_group`

```

std::vector<BlockRawIndex> MergeIndexes(std::vector<std::vector<BlockRawIndex>> &indexes_group, size_t l, size_t r, Comparator &comparator) {
    if ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_sort.impl;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_sort.impl;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `infinity_exception`

```
import :data_block;
import :infinity_exception;
import :status;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `input_blocks`

```

void CopyWithIndexes(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                     std::vector<std::unique_ptr<DataBlock>> &outpu...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `insert`

```
    if (ptr_a != indexes_a.end()) {
        merged_indexes.insert(merged_indexes.end(), ptr_a, indexes_a.end());
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `instead`

```
    std::sort(block_indexes.begin(), block_indexes.end(), [&block_comparator](BlockRawIndex x, BlockRawIndex y) -> bool {
        // Be careful! std::...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `left`

```
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `left_index`

```

    bool Compare(BlockRawIndex left_index, BlockRawIndex right_index) {
        auto &left = eval_results_[left_index.block_idx_];
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `logger`

```
import :physical_top;
import :logger;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
    for (size_t i = 0; i < block_count; ++i) {
        auto sorted_datablock = DataBlock::MakeUniquePtr();
        sorted_datablock->Init(input_blocks...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `MergeIndexes`

```

std::vector<BlockRawIndex> MergeIndexes(std::vector<std::vector<BlockRawIndex>> &indexes_group, size_t l, size_t r, Comparator &comparator) {
    if ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `MergeTwoIndexes`

```

std::vector<BlockRawIndex> MergeTwoIndexes(std::vector<BlockRawIndex> &&indexes_a, std::vector<BlockRawIndex> &&indexes_b, Comparator &comparator) {
...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `merge_comparator`

```
    auto &unmerge_sorted_blocks = sort_operator_state->unmerge_sorted_blocks_;
    auto merge_comparator = Comparator(prefer_left_function_, unmerge_s...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `merge_indexes`

```
    }
    auto merge_indexes = MergeIndexes(indexes_group, 0, indexes_group.size() - 1, merge_comparator);
    indexes_group.clear();
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `merged_indexes`

```
    }
    std::vector<BlockRawIndex> merged_indexes;
    merged_indexes.reserve(indexes_a.size() + indexes_b.size());
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `mid`

```
        return indexes_group[l];
    size_t mid = (l + r) >> 1;
    return MergeTwoIndexes(MergeIndexes(indexes_group, l, mid, comparator), MergeIndex...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_sort.impl;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `move`

```

        output_blocks.push_back(std::move(sorted_datablock));
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `needs`

```
    std::sort(block_indexes.begin(), block_indexes.end(), [&block_comparator](BlockRawIndex x, BlockRawIndex y) -> bool {
        // Be careful! std::...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalSort::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `offset`

```
struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
    ~BlockRawIndex() = default;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `offset_`

```
struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
    ~BlockRawIndex() = default;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :data_block;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `order_by_blocks`

```
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<DataBlock>> ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `order_by_blocks_`

```
                        std::vector<std::shared_ptr<ExpressionState>> &expr_states)
        : prefer_left_function_(prefer_left_function), order_by_bl...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `order_by_types_`

```
void PhysicalSort::Init(QueryContext *query_context) {
    auto sort_expr_count = order_by_types_.size();
    if (sort_expr_count != expressions_.size...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `ordering`

```
    }
    std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>>
   ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `output_blocks`

```
void CopyWithIndexes(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                     std::vector<std::unique_ptr<DataBlock>> &output...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `output_column_vectors`

```
        auto &block_index = block_indexes[index_idx];
        const std::vector<std::shared_ptr<ColumnVector>> &output_column_vectors =
            ou...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## P

### `PhysicalSort`

```

void PhysicalSort::Init(QueryContext *query_context) {
    auto sort_expr_count = order_by_types_.size();
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `PhysicalTop`

```
    for (u32 i = 0; i < sort_expr_count; ++i) {
        sort_functions.emplace_back(PhysicalTop::GenerateSortFunction(order_by_types_[i], expressions_...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `physical_operator_type`

```
import :expression_evaluator;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `physical_sort`

```

module infinity_core:physical_sort.impl;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `physical_top`

```
import :status;
import :physical_top;
import :logger;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `pre_op_state`

```
    std::vector<BlockRawIndex> block_indexes;
    auto pre_op_state = operator_state->prev_op_state_;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `prefer_left_function`

```
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `prefer_left_function_`

```
                        std::vector<std::shared_ptr<ExpressionState>> &expr_states)
        : prefer_left_function_(prefer_left_function), order_by_bl...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `prev_op_state`

```
bool PhysicalSort::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *sort_o...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `prev_op_state_`

```
bool PhysicalSort::Execute(QueryContext *, OperatorState *operator_state) {
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *sort_o...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `private`

```

private:
    const CompareTwoRowAndPreferLeft &prefer_left_function_;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `ptr_a`

```

    auto ptr_a = indexes_a.begin();
    auto ptr_b = indexes_b.begin();
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `ptr_b`

```
    auto ptr_a = indexes_a.begin();
    auto ptr_b = indexes_b.begin();

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `public`

```
class Comparator {
public:
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `push`

```
        if (comparator.Compare(*ptr_a, *ptr_b)) {
            merged_indexes.push_back(*ptr_a);
            ++ptr_a;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `push_back`

```
        if (comparator.Compare(*ptr_a, *ptr_b)) {
            merged_indexes.push_back(*ptr_a);
            ++ptr_a;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalSort::Init(QueryContext *query_context) {
    auto sort_expr_count = order_by_types_.size();
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `query_context`

```
import :physical_sort;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `return`

```
        if (order_by_blocks_.empty()) {
            return;
        }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `right_index`

```

    bool Compare(BlockRawIndex left_index, BlockRawIndex right_index) {
        auto &left = eval_results_[left_index.block_idx_];
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `row_count`

```
    for (u32 block_id = 0; block_id < pre_op_state->data_block_array_.size(); block_id++) {
        for (u32 offset = 0; offset < pre_op_state->data_b...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `SetComplete`

```
    sort_operator_state->unmerge_sorted_blocks_.clear();
    sort_operator_state->SetComplete();
    return true;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `SortOperatorState`

```
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *sort_operator_state = static_cast<SortOperatorState *>(operator_state);

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `shared_ptr`

```
                        const std::vector<std::unique_ptr<DataBlock>> &order_by_blocks,
                        const std::vector<std::shared_ptr<Base...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `size`

```
    std::vector<BlockRawIndex> merged_indexes;
    merged_indexes.reserve(indexes_a.size() + indexes_b.size());

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `size_t`

```

std::vector<BlockRawIndex> MergeIndexes(std::vector<std::vector<BlockRawIndex>> &indexes_group, size_t l, size_t r, Comparator &comparator) {
    if ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `sort`

```

module infinity_core:physical_sort.impl;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `sort_expr_count`

```
void PhysicalSort::Init(QueryContext *query_context) {
    auto sort_expr_count = order_by_types_.size();
    if (sort_expr_count != expressions_.size...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `sort_functions`

```
    std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>>
        s...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `sort_operator_state`

```
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *sort_operator_state = static_cast<SortOperatorState *>(operator_state);

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `sorted_datablock`

```
    for (size_t i = 0; i < block_count; ++i) {
        auto sorted_datablock = DataBlock::MakeUniquePtr();
        sorted_datablock->Init(input_blocks...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `start_block_index`

```

    size_t start_block_index = output_blocks.size();
    auto block_count = (block_indexes.size() + DEFAULT_BLOCK_CAPACITY - 1) / DEFAULT_BLOCK_CAPAC...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `static_cast`

```
    auto *prev_op_state = operator_state->prev_op_state_;
    auto *sort_operator_state = static_cast<SortOperatorState *>(operator_state);

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :physical_top;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `strict`

```
    std::sort(block_indexes.begin(), block_indexes.end(), [&block_comparator](BlockRawIndex x, BlockRawIndex y) -> bool {
        // Be careful! std::...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `strong_ordering`

```
    }
    std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>>
   ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `struct`

```

struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## T

### `TopSolver`

```
        }
        eval_results_ = TopSolver::GetEvalColumns(expressions_, expr_states_, order_by_blocks_);
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `true`

```
    sort_operator_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `types`

```
        auto sorted_datablock = DataBlock::MakeUniquePtr();
        sorted_datablock->Init(input_blocks[0]->types());

```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (sort_expr_count != expressions_.size()) {
        UnrecoverableError("order_by_types_.size() != expressions_.size()");
    }
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `u32`

```
struct BlockRawIndex {
    BlockRawIndex(u32 block_idx, u32 offset) : block_idx_(block_idx), offset_(offset) {}
    ~BlockRawIndex() = default;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `unique_ptr`

```
    explicit Comparator(const CompareTwoRowAndPreferLeft &prefer_left_function,
                        const std::vector<std::unique_ptr<DataBlock>> ...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `unmerge_sorted_blocks`

```

    // copy with block_indexes and push to unmerge_sorted_blocks
    for (size_t i = 0; i < block_count; ++i) {
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `unmerge_sorted_blocks_`

```

    CopyWithIndexes(pre_op_state->data_block_array_, sort_operator_state->unmerge_sorted_blocks_, block_indexes);
    prev_op_state->data_block_array...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `vector`

```
import :default_values;
import :column_vector;
import :expression_state;
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `void`

```

    void Init() {
        if (order_by_blocks_.empty()) {
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `while`

```

    while (ptr_a != indexes_a.end() && ptr_b != indexes_b.end()) {
        if (comparator.Compare(*ptr_a, *ptr_b)) {
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_sort_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
