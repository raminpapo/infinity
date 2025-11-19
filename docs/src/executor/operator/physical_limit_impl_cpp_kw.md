# Keywords Index: physical_limit_impl.cpp

**Source:** `src/executor/operator/physical_limit_impl.cpp`
**Total Keywords:** 175

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `AddHitsCount`

```

void LimitCounter::AddHitsCount(u64 row_count) { total_hits_count_ += row_count; }

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `AppendWith`

```
        block->Init(output_types);
        block->AppendWith(input_block.get(), offset, append_count);
        block->Finalize();
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `AtomicCounter`

```

size_t AtomicCounter::Offset(size_t row_count) {
    auto success = false;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `append_count`

```
        }
        const auto append_count = std::min(row_count - offset, limit);
        auto block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `auto`

```
size_t AtomicCounter::Offset(size_t row_count) {
    auto success = false;
    size_t result = 0;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `BaseExpression`

```
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr<BaseExpression> limit_expr,
        ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `base_expression`

```
import :physical_limit;
import :base_expression;
import :default_values;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `big_int`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `block`

```
import :operator_state;
import :data_block;
import :status;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `block_id`

```

    for (size_t block_id = 0; block_id < input_blocks.size(); ++block_id) {
        input_row_count += input_blocks[block_id]->row_count();
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `block_start_idx`

```
    size_t limit = counter->Limit(input_row_count - offset);
    size_t block_start_idx = input_blocks.size();

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `bool`

```

bool AtomicCounter::IsLimitOver() {
    if (limit_ < 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `break`

```
            block_start_idx = block_id;
            break;
        }
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Complete`

```
    operator_state->prev_op_state_->data_block_array_.clear();
    if (counter_->IsLimitOver() || operator_state->prev_op_state_->Complete()) {
      ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `clear`

```

    operator_state->prev_op_state_->data_block_array_.clear();
    if (counter_->IsLimitOver() || operator_state->prev_op_state_->Complete()) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `compare_exchange_strong`

```
        if (last_offset > 0) {
            success = offset_.compare_exchange_strong(current_offset, last_offset);
            result = row_count;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `const`

```
bool PhysicalLimit::Execute(QueryContext *query_context,
                            const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
    ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `continue`

```
        if (row_count == 0) {
            continue;
        }
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `counter`

```

    counter_ = std::make_unique<AtomicCounter>(offset, limit);
}
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `counter_`

```

    counter_ = std::make_unique<AtomicCounter>(offset, limit);
}
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `current_limit`

```
    while (!success) {
        i64 current_limit = limit_;
        if (current_limit <= 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `current_offset`

```
    while (!success) {
        i64 current_offset = offset_;
        if (current_offset <= 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## D

### `DataBlock`

```
bool PhysicalLimit::Execute(QueryContext *query_context,
                            const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
    ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :status;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `data_block_array_`

```
    auto result = Execute(query_context,
                          operator_state->prev_op_state_->data_block_array_,
                          operat...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :default_values;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `default_values`

```
import :base_expression;
import :default_values;
import :load_meta;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## E

### `Execute`

```
// | a | b | c | d | e | f
bool PhysicalLimit::Execute(QueryContext *query_context,
                            const std::vector<std::unique_ptr<Data...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `else`

```
            result = row_count;
        } else {
            success = offset_.compare_exchange_strong(current_offset, 0);
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `expression_type`

```
import :infinity_exception;
import :expression_type;
import :value_expression;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## F

### `Finalize`

```
        block->AppendWith(input_block.get(), offset, append_count);
        block->Finalize();
        output_blocks.push_back(std::move(block));
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `false`

```
size_t AtomicCounter::Offset(size_t row_count) {
    auto success = false;
    size_t result = 0;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `front`

```

    const auto output_types = input_blocks.front()->types();
    for (size_t block_id = block_start_idx; block_id < input_blocks.size(); ++block_id) ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## G

### `GetValue`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `get`

```

    if (offset_expr_.get() != nullptr) {
        offset = (static_pointer_cast<ValueExpression>(offset_expr_))->GetValue().value_.big_int;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Init`

```

void PhysicalLimit::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `InvalidParameterValue`

```
    if (limit_ < 0) {
        Status status = Status::InvalidParameterValue("Limit", std::to_string(limit_), "larger than 0");
        RecoverableErro...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `IsLimitOver`

```

bool AtomicCounter::IsLimitOver() {
    if (limit_ < 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `i64`

```
    while (!success) {
        i64 current_offset = offset_;
        if (current_offset <= 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `import`

```

import :physical_limit;
import :base_expression;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_limit.impl;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_limit.impl;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :expression_type;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `input_block`

```
bool PhysicalLimit::Execute(QueryContext *query_context,
                            const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
    ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `input_blocks`

```
bool PhysicalLimit::Execute(QueryContext *query_context,
                            const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
    ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `input_row_count`

```
                            bool total_hits_count_flag) {
    size_t input_row_count = 0;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Limit`

```

void LimitCounter::AddHitsCount(u64 row_count) { total_hits_count_ += row_count; }

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `LimitCounter`

```

void LimitCounter::AddHitsCount(u64 row_count) { total_hits_count_ += row_count; }

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `LimitOperatorState`

```
        if (total_hits_count_flag_) {
            LimitOperatorState *limit_operator_state = (LimitOperatorState *)operator_state;
            limit_o...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `LoadMeta`

```
                             std::shared_ptr<BaseExpression> offset_expr,
                             std::shared_ptr<std::vector<LoadMeta>> load_met...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `larger`

```
    if (limit_ < 0) {
        Status status = Status::InvalidParameterValue("Limit", std::to_string(limit_), "larger than 0");
        RecoverableErro...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `last_limit`

```
        }
        i64 last_limit = current_limit - row_count;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `last_offset`

```
        }
        i64 last_offset = current_offset - row_count;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `left`

```
PhysicalLimit::PhysicalLimit(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `limit_`

```
    while (!success) {
        i64 current_limit = limit_;
        if (current_limit <= 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `limit_expr`

```
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr<BaseExpression> limit_expr,
        ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `limit_expr_`

```
                             bool total_hits_count_flag)
    : PhysicalOperator(PhysicalOperatorType::kLimit, std::move(left), nullptr, id, load_metas...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `limit_operator_state`

```
        if (total_hits_count_flag_) {
            LimitOperatorState *limit_operator_state = (LimitOperatorState *)operator_state;
            limit_o...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `load_meta`

```
import :default_values;
import :load_meta;
import :query_context;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `load_metas`

```
                             std::shared_ptr<BaseExpression> offset_expr,
                             std::shared_ptr<std::vector<LoadMeta>> load_met...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `logger`

```
import :value_expression;
import :logger;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
        const auto append_count = std::min(row_count - offset, limit);
        auto block = DataBlock::MakeUniquePtr();
        block->Init(output_typ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `make_unique`

```

    counter_ = std::make_unique<AtomicCounter>(offset, limit);
}
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `min`

```
        }
        const auto append_count = std::min(row_count - offset, limit);
        auto block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_limit.impl;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `move`

```
                             bool total_hits_count_flag)
    : PhysicalOperator(PhysicalOperatorType::kLimit, std::move(left), nullptr, id, load_metas...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `nullptr`

```
                             bool total_hits_count_flag)
    : PhysicalOperator(PhysicalOperatorType::kLimit, std::move(left), nullptr, id, load_metas...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## O

### `Offset`

```

size_t AtomicCounter::Offset(size_t row_count) {
    auto success = false;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `OperatorState`

```

bool PhysicalLimit::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto result = Execute(query_context,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `offset`

```
    while (!success) {
        i64 current_offset = offset_;
        if (current_offset <= 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `offset_`

```
    while (!success) {
        i64 current_offset = offset_;
        if (current_offset <= 0) {
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `offset_expr`

```
                             std::shared_ptr<BaseExpression> limit_expr,
                             std::shared_ptr<BaseExpression> offset_expr,
   ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `offset_expr_`

```
    : PhysicalOperator(PhysicalOperatorType::kLimit, std::move(left), nullptr, id, load_metas), limit_expr_(std::move(limit_expr)),
      offset_expr_...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :data_block;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `output_blocks`

```
                            const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                            std::vector<std::unique_ptr<DataB...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `output_types`

```

    const auto output_types = input_blocks.front()->types();
    for (size_t block_id = block_start_idx; block_id < input_blocks.size(); ++block_id) ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## P

### `PhysicalLimit`

```

PhysicalLimit::PhysicalLimit(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `PhysicalOperator`

```
PhysicalLimit::PhysicalLimit(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                             bool total_hits_count_flag)
    : PhysicalOperator(PhysicalOperatorType::kLimit, std::move(left), nullptr, id, load_metas...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `physical_limit`

```

module infinity_core:physical_limit.impl;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `physical_operator_type`

```
import :default_values;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `prev_op_state_`

```
    auto result = Execute(query_context,
                          operator_state->prev_op_state_->data_block_array_,
                          operat...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `push_back`

```
        block->Finalize();
        output_blocks.push_back(std::move(block));
        offset = 0;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalLimit::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `query_context`

```
import :load_meta;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::InvalidParameterValue("Limit", std::to_string(limit_), "larger than 0");
        RecoverableError(status);
    }
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `result`

```
    auto success = false;
    size_t result = 0;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `return`

```
        if (current_offset <= 0) {
            return 0;
        }
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `row_count`

```

void LimitCounter::AddHitsCount(u64 row_count) { total_hits_count_ += row_count; }

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `SetComplete`

```
        }
        operator_state->SetComplete();
    }
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Status`

```
    if (limit_ < 0) {
        Status status = Status::InvalidParameterValue("Limit", std::to_string(limit_), "larger than 0");
        RecoverableErro...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `shared_ptr`

```
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr<BaseExpression> limit_expr,
        ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `size`

```

size_t AtomicCounter::Offset(size_t row_count) {
    auto success = false;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `size_t`

```

size_t AtomicCounter::Offset(size_t row_count) {
    auto success = false;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `static_pointer_cast`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `status`

```
import :data_block;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `std`

```
    if (limit_ < 0) {
        Status status = Status::InvalidParameterValue("Limit", std::to_string(limit_), "larger than 0");
        RecoverableErro...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `success`

```
size_t AtomicCounter::Offset(size_t row_count) {
    auto success = false;
    size_t result = 0;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## T

### `TotalHitsCount`

```
            limit_operator_state->total_hits_count_flag_ = true;
            limit_operator_state->total_hits_count_ = counter_->TotalHitsCount();
   ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `than`

```
    if (limit_ < 0) {
        Status status = Status::InvalidParameterValue("Limit", std::to_string(limit_), "larger than 0");
        RecoverableErro...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `to_string`

```
    if (limit_ < 0) {
        Status status = Status::InvalidParameterValue("Limit", std::to_string(limit_), "larger than 0");
        RecoverableErro...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `total_hits_count_`

```

void LimitCounter::AddHitsCount(u64 row_count) { total_hits_count_ += row_count; }

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `total_hits_count_flag`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas,
                             bool total_hits_count_flag)
    : Physica...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `total_hits_count_flag_`

```
    : PhysicalOperator(PhysicalOperatorType::kLimit, std::move(left), nullptr, id, load_metas), limit_expr_(std::move(limit_expr)),
      offset_expr_...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `true`

```
    if (offset == input_row_count) {
        return true;
    }
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `types`

```

    const auto output_types = input_blocks.front()->types();
    for (size_t block_id = block_start_idx; block_id < input_blocks.size(); ++block_id) ...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## U

### `UnSyncCounter`

```

size_t UnSyncCounter::Offset(size_t row_count) {
    size_t result = 0;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `u64`

```

void LimitCounter::AddHitsCount(u64 row_count) { total_hits_count_ += row_count; }

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `unique_ptr`

```
PhysicalLimit::PhysicalLimit(u64 id,
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## V

### `ValueExpression`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `value_`

```
import :expression_type;
import :value_expression;
import :logger;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `value_expression`

```
import :expression_type;
import :value_expression;
import :logger;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `vector`

```
                             std::shared_ptr<BaseExpression> offset_expr,
                             std::shared_ptr<std::vector<LoadMeta>> load_met...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `void`

```

void LimitCounter::AddHitsCount(u64 row_count) { total_hits_count_ += row_count; }

```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `while`

```

    while (!success) {
        i64 current_offset = offset_;
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
