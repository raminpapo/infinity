# Keywords Index: physical_merge_top_impl.cpp

**Source:** `src/executor/operator/physical_merge_top_impl.cpp`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `auto`

```
bool PhysicalMergeTop::Execute(QueryContext *, OperatorState *operator_state) {
    auto &output_data_block_array = operator_state->data_block_array_;...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `BuildTop`

```
    if (merge_top_op_state->input_complete_) {
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_s...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `base_expression`

```
import :operator_state;
import :base_expression;
import :value_expression;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `begin`

```
        middle_data_block_array.insert(middle_data_block_array.end(),
                                       std::make_move_iterator(input_data_block_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `bool`

```

bool PhysicalMergeTop::Execute(QueryContext *, OperatorState *operator_state) {
    auto &output_data_block_array = operator_state->data_block_array_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `clear`

```
                                       std::make_move_iterator(input_data_block_array.end()));
        input_data_block_array.clear();
        executi...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :default_values;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `compare`

```
    }
    // copy compare function from PhysicalTop
    prefer_left_function_ = (reinterpret_cast<PhysicalTop *>(left()))->GetInnerCompareFunction();
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## D

### `data_block`

```
import :expression_evaluator;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `data_block_array_`

```
bool PhysicalMergeTop::Execute(QueryContext *, OperatorState *operator_state) {
    auto &output_data_block_array = operator_state->data_block_array_;...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `default_values`

```
import :column_vector;
import :default_values;
import :physical_top;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalMergeTop::Execute(QueryContext *, OperatorState *operator_state) {
    auto &output_data_block_array = operator_state->data_block_array_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `empty`

```
    auto &output_data_block_array = operator_state->data_block_array_;
    if (!output_data_block_array.empty()) {
        UnrecoverableError("output ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `end`

```
    if (!input_data_block_array.empty()) {
        middle_data_block_array.insert(middle_data_block_array.end(),
                                     ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `execution_count`

```
    auto &input_data_block_array = merge_top_op_state->input_data_blocks_;
    auto &execution_count = merge_top_op_state->execution_count_;
    if (!...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `execution_count_`

```
    auto &input_data_block_array = merge_top_op_state->input_data_blocks_;
    auto &execution_count = merge_top_op_state->execution_count_;
    if (!...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `expr_states_`

```
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_solver(limit_, prefer_left_function_, sort_expre...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `expression_evaluator`

```
import :infinity_exception;
import :expression_evaluator;
import :data_block;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `expression_state`

```
import :value_expression;
import :expression_state;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## F

### `Finalize`

```
        TopSolver top_solver(limit_, prefer_left_function_, sort_expressions_, merge_top_op_state->expr_states_);
        top_solver.Finalize(middle_d...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `from`

```
    }
    // copy compare function from PhysicalTop
    prefer_left_function_ = (reinterpret_cast<PhysicalTop *>(left()))->GetInnerCompareFunction();
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `function`

```
    }
    // copy compare function from PhysicalTop
    prefer_left_function_ = (reinterpret_cast<PhysicalTop *>(left()))->GetInnerCompareFunction();
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## G

### `GetInnerCompareFunction`

```
    // copy compare function from PhysicalTop
    prefer_left_function_ = (reinterpret_cast<PhysicalTop *>(left()))->GetInnerCompareFunction();
}
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `Init`

```

void PhysicalMergeTop::Init(QueryContext *query_context) {
    left()->Init(query_context);
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `Initialize`

```
    left()->Init(query_context);
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `import`

```

import :physical_merge_top;
import :query_context;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_merge_top.impl;

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_merge_top.impl;

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `infinity_exception`

```
import :expression_state;
import :infinity_exception;
import :expression_evaluator;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `initialized`

```
    if (merge_top_op_state->input_complete_) {
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_s...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `input_complete_`

```
    }
    if (merge_top_op_state->input_complete_) {
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `input_data_block_array`

```
    auto &middle_data_block_array = merge_top_op_state->middle_sorted_data_blocks_;
    auto &input_data_block_array = merge_top_op_state->input_data_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `input_data_blocks_`

```
    auto &middle_data_block_array = merge_top_op_state->middle_sorted_data_blocks_;
    auto &input_data_block_array = merge_top_op_state->input_data_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `insert`

```
    if (!input_data_block_array.empty()) {
        middle_data_block_array.insert(middle_data_block_array.end(),
                                     ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `left`

```
void PhysicalMergeTop::Init(QueryContext *query_context) {
    left()->Init(query_context);
    // Initialize sort parameters
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `limit_`

```
    if (merge_top_op_state->input_complete_) {
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_s...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `logger`

```
import :physical_top;
import :logger;

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## M

### `MergeTopOperatorState`

```
    }
    auto merge_top_op_state = static_cast<MergeTopOperatorState *>(operator_state);
    auto &middle_data_block_array = merge_top_op_state->midd...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `make_move_iterator`

```
        middle_data_block_array.insert(middle_data_block_array.end(),
                                       std::make_move_iterator(input_data_block_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `merge_top_op_state`

```
    }
    auto merge_top_op_state = static_cast<MergeTopOperatorState *>(operator_state);
    auto &middle_data_block_array = merge_top_op_state->midd...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `middle_data_block_array`

```
    auto merge_top_op_state = static_cast<MergeTopOperatorState *>(operator_state);
    auto &middle_data_block_array = merge_top_op_state->middle_sor...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `middle_sorted_data_blocks_`

```
    auto merge_top_op_state = static_cast<MergeTopOperatorState *>(operator_state);
    auto &middle_data_block_array = merge_top_op_state->middle_sor...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_merge_top.impl;

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `move`

```
        middle_data_block_array.insert(middle_data_block_array.end(),
                                       std::make_move_iterator(input_data_block_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMergeTop::Execute(QueryContext *, OperatorState *operator_state) {
    auto &output_data_block_array = operator_state->data_block_array_...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `offset`

```
    if (merge_top_op_state->input_complete_) {
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_s...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `offset_`

```
        TopSolver top_solver(limit_, prefer_left_function_, sort_expressions_, merge_top_op_state->expr_states_);
        top_solver.Finalize(middle_d...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :base_expression;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `order_by_types_`

```
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
    if (sort_expr_count_ != sort_expressions_.size()) {
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `output`

```
bool PhysicalMergeTop::Execute(QueryContext *, OperatorState *operator_state) {
    auto &output_data_block_array = operator_state->data_block_array_;...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `output_data_block_array`

```
bool PhysicalMergeTop::Execute(QueryContext *, OperatorState *operator_state) {
    auto &output_data_block_array = operator_state->data_block_array_;...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## P

### `PhysicalMergeTop`

```

void PhysicalMergeTop::Init(QueryContext *query_context) {
    left()->Init(query_context);
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `PhysicalPlanner`

```
    if (merge_top_op_state->input_complete_) {
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_s...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `PhysicalTop`

```
    }
    // copy compare function from PhysicalTop
    prefer_left_function_ = (reinterpret_cast<PhysicalTop *>(left()))->GetInnerCompareFunction();
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `parameters`

```
    left()->Init(query_context);
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `physical_merge_top`

```

module infinity_core:physical_merge_top.impl;

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `physical_top`

```
import :default_values;
import :physical_top;
import :logger;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `prefer_left_function_`

```
    // copy compare function from PhysicalTop
    prefer_left_function_ = (reinterpret_cast<PhysicalTop *>(left()))->GetInnerCompareFunction();
}
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalMergeTop::Init(QueryContext *query_context) {
    left()->Init(query_context);
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `query_context`

```
import :physical_merge_top;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## R

### `reinterpret_cast`

```
    // copy compare function from PhysicalTop
    prefer_left_function_ = (reinterpret_cast<PhysicalTop *>(left()))->GetInnerCompareFunction();
}
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `return`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `SetComplete`

```
        output_data_block_array = std::move(middle_data_block_array);
        operator_state->SetComplete();
        return true;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `size`

```
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
    if (sort_expr_count_ != sort_expressions_.size()) {
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `sort`

```
    left()->Init(query_context);
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `sort_expr_count_`

```
    // Initialize sort parameters
    sort_expr_count_ = order_by_types_.size();
    if (sort_expr_count_ != sort_expressions_.size()) {
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `sort_expressions_`

```
    sort_expr_count_ = order_by_types_.size();
    if (sort_expr_count_ != sort_expressions_.size()) {
        UnrecoverableError("order_by_types_.siz...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `static_cast`

```
    }
    auto merge_top_op_state = static_cast<MergeTopOperatorState *>(operator_state);
    auto &middle_data_block_array = merge_top_op_state->midd...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## T

### `TopSolver`

```
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_solver(limit_, prefer_left_function_, sort_expre...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `top_solver`

```
        // PhysicalPlanner::BuildTop() initialized `limit_` as `offset + limit`
        TopSolver top_solver(limit_, prefer_left_function_, sort_expre...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `true`

```
        operator_state->SetComplete();
        return true;
    }
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (sort_expr_count_ != sort_expressions_.size()) {
        UnrecoverableError("order_by_types_.size() != sort_expressions_.size()");
    }
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `value_expression`

```
import :base_expression;
import :value_expression;
import :expression_state;
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `void`

```

void PhysicalMergeTop::Init(QueryContext *query_context) {
    left()->Init(query_context);
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_top_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
