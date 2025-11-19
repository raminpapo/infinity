# Keywords Index: expression_selector_impl.cpp

**Source:** `src/executor/expression/expression_selector_impl.cpp`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Append`

```
            if (boolean_buffer.GetCompactBit(idx)) {
                output_true_select->Append(idx);
            }
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Attempting`

```
    if (expr->Type().type() != LogicalType::kBoolean) {
        UnrecoverableError("Attempting to select non-boolean expression");
    }
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `already`

```
    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
    ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &boolean_buffer = *(bool_column->buffer_);
    const auto &null_mask = bool_column->nulls_ptr_;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `BaseExpression`

```

size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `base_expression`

```
import :data_block;
import :base_expression;
import :expression_state;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `before`

```
    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
    ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `block`

```
import :expression_selector;
import :data_block;
import :base_expression;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `bool`

```
    if (expr->Type().type() != LogicalType::kBoolean) {
        UnrecoverableError("Attempting to select non-boolean expression");
    }
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `bool_column`

```
                                std::shared_ptr<Selection> &output_true_select) {
    std::shared_ptr<ColumnVector> bool_column = std::make_shared<Col...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `boolean`

```
    if (expr->Type().type() != LogicalType::kBoolean) {
        UnrecoverableError("Attempting to select non-boolean expression");
    }
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `boolean_buffer`

```
    }
    const auto &boolean_buffer = *(bool_column->buffer_);
    const auto &null_mask = bool_column->nulls_ptr_;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `buffer_`

```
    }
    const auto &boolean_buffer = *(bool_column->buffer_);
    const auto &null_mask = bool_column->nulls_ptr_;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `ColumnVector`

```
                                std::shared_ptr<Selection> &output_true_select) {
    std::shared_ptr<ColumnVector> bool_column = std::make_shared<Col...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `ColumnVectorType`

```
    std::shared_ptr<ColumnVector> bool_column = std::make_shared<ColumnVector>(std::make_shared<DataType>(LogicalType::kBoolean));
    bool_column->In...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `column`

```
import :roaring_bitmap;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `column_vector`

```
import :roaring_bitmap;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `const`

```

size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `count`

```
                                  DataBlock *output_data_block,
                                  size_t count) {
    this->input_data_ = input_data_b...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## D

### `DataBlock`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  const DataBlock *input_data_block,
      ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `DataType`

```
                                std::shared_ptr<Selection> &output_true_select) {
    std::shared_ptr<ColumnVector> bool_column = std::make_shared<Col...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `data`

```
import :expression_selector;
import :data_block;
import :base_expression;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `data_block`

```
import :expression_selector;
import :data_block;
import :base_expression;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## E

### `Execute`

```
    expr_evaluator.Init(input_data_);
    expr_evaluator.Execute(expr, state, bool_column);

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `ExpressionEvaluator`

```

    ExpressionEvaluator expr_evaluator;
    expr_evaluator.Init(input_data_);
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `ExpressionSelector`

```

size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `ExpressionState`

```
size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &sta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `else`

```
        });
    } else {
        for (size_t idx = 0; idx < count; ++idx) {
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `expr_evaluator`

```

    ExpressionEvaluator expr_evaluator;
    expr_evaluator.Init(input_data_);
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `expression`

```

module infinity_core:expression_selector.impl;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `expression_evaluator`

```
import :column_vector;
import :expression_evaluator;
import :logger;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `expression_selector`

```

module infinity_core:expression_selector.impl;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `expression_state`

```
import :base_expression;
import :expression_state;
import :selection;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## F

### `false`

```
    output_true_select->Initialize(count);
    std::shared_ptr<Selection> output_false_select = nullptr;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `function`

```
    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
    ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## G

### `GetCompactBit`

```
            }
            if (boolean_buffer.GetCompactBit(idx)) {
                output_true_select->Append(idx);
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `get`

```
    }
    if (output_true_select.get() == nullptr && output_false_select.get() == nullptr) {
        UnrecoverableError("No output select column vecto...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `given`

```
    if (output_true_select.get() == nullptr && output_false_select.get() == nullptr) {
        UnrecoverableError("No output select column vector is g...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Init`

```
    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_true_select->Initialize(count);
    std::shared_ptr<Sele...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Initialize`

```
    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_true_select->Initialize(count);
    std::shared_ptr<Sele...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `idx`

```
    if (nullable) {
        null_mask->RoaringBitmapApplyFunc([&](const u32 idx) -> bool {
            if (idx >= count) [[unlikely]] {
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `import`

```

import :expression_selector;
import :data_block;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:expression_selector.impl;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:expression_selector.impl;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `initialized`

```
    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
    ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `input`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  const DataBlock *input_data_block,
      ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `input_data_`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  const DataBlock *input_data_block,
      ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `input_data_block`

```
                                  std::shared_ptr<ExpressionState> &state,
                                  const DataBlock *input_data_block,
      ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `input_select`

```
    this->input_data_ = input_data_block;
    std::shared_ptr<Selection> input_select = nullptr;
    std::shared_ptr<Selection> output_true_select = s...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `into`

```

    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `LogicalType`

```
    }
    if (expr->Type().type() != LogicalType::kBoolean) {
        UnrecoverableError("Attempting to select non-boolean expression");
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `logger`

```
import :expression_evaluator;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## M

### `make_shared`

```
    std::shared_ptr<Selection> input_select = nullptr;
    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_t...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `module`

```

module infinity_core:expression_selector.impl;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `non`

```
    if (expr->Type().type() != LogicalType::kBoolean) {
        UnrecoverableError("Attempting to select non-boolean expression");
    }
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `null_mask`

```
    const auto &boolean_buffer = *(bool_column->buffer_);
    const auto &null_mask = bool_column->nulls_ptr_;
    if (nullable) {
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `nullable`

```
                                std::shared_ptr<Selection> &output_true_select,
                                bool nullable) {
    if (bool_column->...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `nullptr`

```
    this->input_data_ = input_data_block;
    std::shared_ptr<Selection> input_select = nullptr;
    std::shared_ptr<Selection> output_true_select = s...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `nulls_ptr_`

```
    const auto &boolean_buffer = *(bool_column->buffer_);
    const auto &null_mask = bool_column->nulls_ptr_;
    if (nullable) {
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `output`

```
                                  const DataBlock *input_data_block,
                                  DataBlock *output_data_block,
                 ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `output_data_block`

```
                                  const DataBlock *input_data_block,
                                  DataBlock *output_data_block,
                 ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `output_false_select`

```
    output_true_select->Initialize(count);
    std::shared_ptr<Selection> output_false_select = nullptr;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `output_true_select`

```
    std::shared_ptr<Selection> input_select = nullptr;
    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_t...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## R

### `RoaringBitmapApplyFunc`

```
    if (nullable) {
        null_mask->RoaringBitmapApplyFunc([&](const u32 idx) -> bool {
            if (idx >= count) [[unlikely]] {
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `return`

```
    output_data_block->Init(input_data_block, output_true_select);
    return output_true_select->Size();
}
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :selection;
import :roaring_bitmap;
import :column_vector;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Select`

```

size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Selection`

```
    this->input_data_ = input_data_block;
    std::shared_ptr<Selection> input_select = nullptr;
    std::shared_ptr<Selection> output_true_select = s...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Shrink`

```

    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `Size`

```
    output_data_block->Init(input_data_block, output_true_select);
    return output_true_select->Size();
}
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `select`

```

module infinity_core:expression_selector.impl;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `selection`

```
import :expression_state;
import :selection;
import :roaring_bitmap;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `shared_ptr`

```

size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `size_t`

```

size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `state`

```
import :base_expression;
import :expression_state;
import :selection;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `std`

```

size_t ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                  std::shared_ptr<ExpressionState> &st...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## T

### `Type`

```
    }
    if (expr->Type().type() != LogicalType::kBoolean) {
        UnrecoverableError("Attempting to select non-boolean expression");
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `throw`

```
    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
    ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `true`

```
    std::shared_ptr<Selection> input_select = nullptr;
    std::shared_ptr<Selection> output_true_select = std::make_shared<Selection>();
    output_t...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `type`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (output_true_select.get() == nullptr && output_false_select.get() == nullptr) {
        UnrecoverableError("No output select column vector is g...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `u32`

```
    if (nullable) {
        null_mask->RoaringBitmapApplyFunc([&](const u32 idx) -> bool {
            if (idx >= count) [[unlikely]] {
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `unlikely`

```
        null_mask->RoaringBitmapApplyFunc([&](const u32 idx) -> bool {
            if (idx >= count) [[unlikely]] {
                return false;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `vector`

```
import :roaring_bitmap;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `vector_type`

```
                                bool nullable) {
    if (bool_column->vector_type() != ColumnVectorType::kCompactBit || bool_column->data_type()->type...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `void`

```

void ExpressionSelector::Select(const std::shared_ptr<BaseExpression> &expr,
                                std::shared_ptr<ExpressionState> &state,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `will`

```
    // Shrink the input data block into output data block
    // this Init function will throw if output_data_block is already initialized before
    ...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_selector_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
