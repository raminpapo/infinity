# Keywords Index: physical_merge_limit_impl.cpp

**Source:** `src/executor/operator/physical_merge_limit_impl.cpp`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `auto`

```
    }
    auto result = PhysicalLimit::Execute(query_context, limit_op_state->input_data_blocks_, limit_op_state->data_block_array_, counter_.get(), f...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `BaseExpression`

```
                                       std::shared_ptr<BaseTableRef> base_table_ref,
                                       std::shared_ptr<BaseExpres...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `BaseTableRef`

```
                                       std::unique_ptr<PhysicalOperator> left,
                                       std::shared_ptr<BaseTableRef> ba...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `base_expression`

```
import :query_context;
import :base_expression;
import :load_meta;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `base_table_ref`

```
                                       std::unique_ptr<PhysicalOperator> left,
                                       std::shared_ptr<BaseTableRef> ba...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `base_table_ref_`

```
    : PhysicalOperator(PhysicalOperatorType::kMergeLimit, std::move(left), nullptr, id, std::move(load_metas)),
      base_table_ref_(std::move(base_t...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `big_int`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `bool`

```

bool PhysicalMergeLimit::Execute(QueryContext *query_context, OperatorState *operator_state) {
    MergeLimitOperatorState *limit_op_state = (MergeLi...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `clear`

```
    }
    limit_op_state->input_data_blocks_.clear();
    return result;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `counter_`

```
    }
    counter_ = std::make_unique<UnSyncCounter>(offset, limit);
}
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## D

### `data_block_array_`

```
    }
    auto result = PhysicalLimit::Execute(query_context, limit_op_state->input_data_blocks_, limit_op_state->data_block_array_, counter_.get(), f...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalMergeLimit::Execute(QueryContext *query_context, OperatorState *operator_state) {
    MergeLimitOperatorState *limit_op_state = (MergeLi...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `empty`

```

    if (limit_op_state->input_data_blocks_.empty()) {
        if (counter_->IsLimitOver() || limit_op_state->input_complete_) {
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## F

### `false`

```
    }
    auto result = PhysicalLimit::Execute(query_context, limit_op_state->input_data_blocks_, limit_op_state->data_block_array_, counter_.get(), f...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## G

### `GetValue`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `get`

```

    if (offset_expr_.get() != nullptr) {
        offset = (static_pointer_cast<ValueExpression>(offset_expr_))->GetValue().value_.big_int;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `Init`

```

void PhysicalMergeLimit::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `IsLimitOver`

```
    if (limit_op_state->input_data_blocks_.empty()) {
        if (counter_->IsLimitOver() || limit_op_state->input_complete_) {
            limit_op_s...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `i64`

```
      base_table_ref_(std::move(base_table_ref)), limit_expr_(std::move(limit_expr)), offset_expr_(std::move(offset_expr)) {
    i64 offset = 0;
    i...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `import`

```

import :physical_merge_limit;
import :query_context;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_merge_limit.impl;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_merge_limit.impl;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `input_complete_`

```
    if (limit_op_state->input_data_blocks_.empty()) {
        if (counter_->IsLimitOver() || limit_op_state->input_complete_) {
            limit_op_s...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `input_data_blocks_`

```

    if (limit_op_state->input_data_blocks_.empty()) {
        if (counter_->IsLimitOver() || limit_op_state->input_complete_) {
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `LoadMeta`

```
                                       std::shared_ptr<BaseExpression> offset_expr,
                                       std::shared_ptr<std::vector...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `left`

```
PhysicalMergeLimit::PhysicalMergeLimit(u64 id,
                                       std::unique_ptr<PhysicalOperator> left,
                        ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `limit_expr`

```
                                       std::shared_ptr<BaseTableRef> base_table_ref,
                                       std::shared_ptr<BaseExpres...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `limit_expr_`

```
    : PhysicalOperator(PhysicalOperatorType::kMergeLimit, std::move(left), nullptr, id, std::move(load_metas)),
      base_table_ref_(std::move(base_t...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `limit_op_state`

```
bool PhysicalMergeLimit::Execute(QueryContext *query_context, OperatorState *operator_state) {
    MergeLimitOperatorState *limit_op_state = (MergeLim...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `load_meta`

```
import :base_expression;
import :load_meta;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `load_metas`

```
                                       std::shared_ptr<BaseExpression> offset_expr,
                                       std::shared_ptr<std::vector...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## M

### `MergeLimitOperatorState`

```
bool PhysicalMergeLimit::Execute(QueryContext *query_context, OperatorState *operator_state) {
    MergeLimitOperatorState *limit_op_state = (MergeLim...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `make_unique`

```
    }
    counter_ = std::make_unique<UnSyncCounter>(offset, limit);
}
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_merge_limit.impl;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `move`

```
                                       std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kMergeLimit, st...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `nullptr`

```
                                       std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kMergeLimit, st...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMergeLimit::Execute(QueryContext *query_context, OperatorState *operator_state) {
    MergeLimitOperatorState *limit_op_state = (MergeLi...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `offset`

```
                                       std::shared_ptr<BaseExpression> limit_expr,
                                       std::shared_ptr<BaseExpressi...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `offset_expr`

```
                                       std::shared_ptr<BaseExpression> limit_expr,
                                       std::shared_ptr<BaseExpressi...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `offset_expr_`

```
    : PhysicalOperator(PhysicalOperatorType::kMergeLimit, std::move(left), nullptr, id, std::move(load_metas)),
      base_table_ref_(std::move(base_t...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `operator_state`

```
import :physical_limit;
import :operator_state;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## P

### `PhysicalLimit`

```
    }
    auto result = PhysicalLimit::Execute(query_context, limit_op_state->input_data_blocks_, limit_op_state->data_block_array_, counter_.get(), f...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `PhysicalMergeLimit`

```

PhysicalMergeLimit::PhysicalMergeLimit(u64 id,
                                       std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `PhysicalOperator`

```
PhysicalMergeLimit::PhysicalMergeLimit(u64 id,
                                       std::unique_ptr<PhysicalOperator> left,
                        ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                       std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kMergeLimit, st...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `physical_limit`

```
import :value_expression;
import :physical_limit;
import :operator_state;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `physical_merge_limit`

```

module infinity_core:physical_merge_limit.impl;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `physical_operator_type`

```
import :load_meta;
import :physical_operator_type;
import :value_expression;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalMergeLimit::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `query_context`

```
import :physical_merge_limit;
import :query_context;
import :base_expression;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `result`

```
    }
    auto result = PhysicalLimit::Execute(query_context, limit_op_state->input_data_blocks_, limit_op_state->data_block_array_, counter_.get(), f...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `return`

```
        }
        return true;
    }
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `SetComplete`

```
        if (counter_->IsLimitOver() || limit_op_state->input_complete_) {
            limit_op_state->SetComplete();
        }
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `shared_ptr`

```
                                       std::unique_ptr<PhysicalOperator> left,
                                       std::shared_ptr<BaseTableRef> ba...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `static_pointer_cast`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `std`

```
PhysicalMergeLimit::PhysicalMergeLimit(u64 id,
                                       std::unique_ptr<PhysicalOperator> left,
                        ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## U

### `UnSyncCounter`

```
    }
    counter_ = std::make_unique<UnSyncCounter>(offset, limit);
}
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `u64`

```

PhysicalMergeLimit::PhysicalMergeLimit(u64 id,
                                       std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `unique_ptr`

```
PhysicalMergeLimit::PhysicalMergeLimit(u64 id,
                                       std::unique_ptr<PhysicalOperator> left,
                        ...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## V

### `ValueExpression`

```
    i64 offset = 0;
    i64 limit = (static_pointer_cast<ValueExpression>(limit_expr_))->GetValue().value_.big_int;

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `value_`

```
import :physical_operator_type;
import :value_expression;
import :physical_limit;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `value_expression`

```
import :physical_operator_type;
import :value_expression;
import :physical_limit;
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `vector`

```
                                       std::shared_ptr<BaseExpression> offset_expr,
                                       std::shared_ptr<std::vector...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `void`

```

void PhysicalMergeLimit::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_limit_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
