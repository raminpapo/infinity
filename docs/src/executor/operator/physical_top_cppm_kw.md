# Keywords Index: physical_top.cppm

**Source:** `src/executor/operator/physical_top.cppm`
**Total Keywords:** 208

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `ASC`

```
    u32 sort_expr_count_{};                                         // number of expressions to sort
    std::vector<OrderType> order_by_types_;      ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `accumulate`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `all`

```
        }
        // Prefer left if all expressions are equal
        return true;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `array`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `auto`

```
        for (u32 i = 0; i < sort_expr_count_; ++i) {
            auto compare_result = sort_functions_[i](left[i], left_id, right[i], right_id);
     ...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `BaseExpression`

```
                       const CompareTwoRowAndPreferLeft &prefer_left_function,
                       const std::vector<std::shared_ptr<BaseExpression...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :expression_state;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `block`

```
import :data_table;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `bool`

```
    ~CompareTwoRowAndPreferLeft() = default;
    bool Compare(const std::vector<std::shared_ptr<ColumnVector>> &left,
                 u32 left_id,
```

[↑ Back to docs](physical_top_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Call`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `ColumnVector`

```
    explicit CompareTwoRowAndPreferLeft(
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Compare`

```

export class CompareTwoRowAndPreferLeft {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `CompareTwoRowAndPreferLeft`

```

export class CompareTwoRowAndPreferLeft {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `call`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `class`

```

export class CompareTwoRowAndPreferLeft {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :load_meta;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `common`

```
    bool total_hits_count_flag_{};
    // TODO: save a common threshold value for all tasks
};
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `compare`

```
        for (u32 i = 0; i < sort_expr_count_; ++i) {
            auto compare_result = sort_functions_[i](left[i], left_id, right[i], right_id);
     ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `compare_id_for_heap_`

```
    std::vector<std::shared_ptr<ExpressionState>> &expr_states_;
    std::function<bool(std::pair<u32, u32> &, std::pair<u32, u32> &)> compare_id_for_...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `compare_order`

```
    static std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
    GenerateSor...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `compare_result`

```
        for (u32 i = 0; i < sort_expr_count_; ++i) {
            auto compare_result = sort_functions_[i](left[i], left_id, right[i], right_id);
     ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `const`

```
    explicit CompareTwoRowAndPreferLeft(
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_top_cppm_docs.md)


## D

### `DESC`

```
    u32 sort_expr_count_{};                                         // number of expressions to sort
    std::vector<OrderType> order_by_types_;      ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `DataBlock`

```
    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const s...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final {
        return PhysicalCommonFunctionUsingLoadMeta:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `data_block`

```
import :data_table;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `data_block_array`

```
    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const s...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `data_table`

```
import :expression_state;
import :data_table;
import :data_block;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `data_type`

```
import select_statement;
import data_type;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `default`

```
public:
    CompareTwoRowAndPreferLeft() = default;
    explicit CompareTwoRowAndPreferLeft(
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Explain`

```

    // for OperatorState and Explain
    inline auto const &GetSortExpressions() const { return sort_expressions_; }
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `ExpressionState`

```
                       const std::vector<std::shared_ptr<BaseExpression>> &expressions,
                       std::vector<std::shared_ptr<ExpressionS...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `equal`

```
            auto compare_result = sort_functions_[i](left[i], left_id, right[i], right_id);
            if (compare_result != std::strong_ordering::eq...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `explicit`

```
    CompareTwoRowAndPreferLeft() = default;
    explicit CompareTwoRowAndPreferLeft(
        std::vector<std::function<std::strong_ordering(const std:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `export`

```

export module infinity_core:physical_top;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `expr_states`

```
                       std::vector<std::shared_ptr<ExpressionState>> &expr_stats)
        : limit_(limit), prefer_left_function_(prefer_left_function)...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `expr_states_`

```
                       std::vector<std::shared_ptr<ExpressionState>> &expr_stats)
        : limit_(limit), prefer_left_function_(prefer_left_function)...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `expr_stats`

```
                       const std::vector<std::shared_ptr<BaseExpression>> &expressions,
                       std::vector<std::shared_ptr<ExpressionS...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `expression_state`

```
import :base_expression;
import :expression_state;
import :data_table;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `expressions`

```
        }
        // Prefer left if all expressions are equal
        return true;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `expressions_`

```
                       std::vector<std::shared_ptr<ExpressionState>> &expr_stats)
        : limit_(limit), prefer_left_function_(prefer_left_function)...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## F

### `Finalize`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `final`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `function`

```
    explicit CompareTwoRowAndPreferLeft(
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `functions`

```
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>>
     ...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## G

### `GenerateSortFunction`

```
    static std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>
    GenerateSor...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetEvalColumns`

```
    // for Top and MergeTop
    static std::vector<std::vector<std::shared_ptr<ColumnVector>>> GetEvalColumns(const std::vector<std::shared_ptr<BaseEx...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetInnerCompareFunction`

```
    // for MergeTop
    inline auto const &GetInnerCompareFunction() const { return prefer_left_function_; }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetLimit`

```
    // for Explain
    inline auto GetLimit() const { return limit_; }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetOffset`

```
    // for Explain
    inline auto GetOffset() const { return offset_; }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetOrderbyTypes`

```
    // for Explain
    inline auto const &GetOrderbyTypes() const { return order_by_types_; }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputName...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final {
        return PhysicalCommonFunctionUsingLoadMeta:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `GetSortExpressions`

```
    // for OperatorState and Explain
    inline auto const &GetSortExpressions() const { return sort_expressions_; }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## H

### `HandleOutputOffset`

```
    // for Top and MergeTop
    static void HandleOutputOffset(std::vector<std::unique_ptr<DataBlock>> &output_data_block_array, u32 offset);

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Init`

```

    void Init();

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_top;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_top;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :physical_limit;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputName...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `input_data_block_array`

```
    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const s...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `internal_types`

```

import internal_types;
import select_statement;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `into`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `LoadMeta`

```
                         std::vector<OrderType> order_by_types,
                         std::shared_ptr<std::vector<LoadMeta>> load_metas,
          ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `left`

```
    ~CompareTwoRowAndPreferLeft() = default;
    bool Compare(const std::vector<std::shared_ptr<ColumnVector>> &left,
                 u32 left_id,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `left_`

```
    bool Compare(const std::vector<std::shared_ptr<ColumnVector>> &left,
                 u32 left_id,
                 const std::vector<std::shared_...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `left_id`

```
    bool Compare(const std::vector<std::shared_ptr<ColumnVector>> &left,
                 u32 left_id,
                 const std::vector<std::shared_...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `limit_`

```
                       std::vector<std::shared_ptr<ExpressionState>> &expr_stats)
        : limit_(limit), prefer_left_function_(prefer_left_function)...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `load_meta`

```
import :column_vector;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `load_metas`

```
                         std::vector<OrderType> order_by_types,
                         std::shared_ptr<std::vector<LoadMeta>> load_metas,
          ...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## M

### `MergeTop`

```

    // for Top and MergeTop
    static std::vector<std::vector<std::shared_ptr<ColumnVector>>> GetEvalColumns(const std::vector<std::shared_ptr<BaseE...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `module`

```

export module infinity_core:physical_top;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `move`

```
            &&sort_functions)
        : sort_functions_(std::move(sort_functions)) {
        sort_expr_count_ = sort_functions_.size();
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `multiple`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `nullptr`

```
                         bool total_hits_count_flag)
        : PhysicalOperator(PhysicalOperatorType::kTop, std::move(left), nullptr, id, load_metas),...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `number`

```
    u32 offset_{};                                                  // offset value
    u32 sort_expr_count_{};                                       ...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `OrderType`

```
                         std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                         std::vector<OrderType> order_by_types...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `offset`

```

    void Finalize(std::vector<std::unique_ptr<DataBlock>> &output_data_block_array, u32 solved, u32 offset);

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `offset_`

```
                         bool total_hits_count_flag)
        : PhysicalOperator(PhysicalOperatorType::kTop, std::move(left), nullptr, id, load_metas),...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `once`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `order_by_types`

```
                         std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                         std::vector<OrderType> order_by_types...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `order_by_types_`

```
        : PhysicalOperator(PhysicalOperatorType::kTop, std::move(left), nullptr, id, load_metas), limit_(limit), offset_(offset),
          order_by_t...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `output`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `output_data_block_array`

```
    void Solve(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
               std::vector<std::unique_ptr<DataBlock>> &output_d...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `override`

```

    ~PhysicalTop() override = default;

```

[↑ Back to docs](physical_top_cppm_docs.md)


## P

### `PhysicalCommonFunctionUsingLoadMeta`

```
    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputNames...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalTop : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `PhysicalOperatorType`

```
                         bool total_hits_count_flag)
        : PhysicalOperator(PhysicalOperatorType::kTop, std::move(left), nullptr, id, load_metas),...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `PhysicalTop`

```

export class PhysicalTop : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Prefer`

```

export class CompareTwoRowAndPreferLeft {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `pair`

```
    std::vector<std::shared_ptr<ExpressionState>> &expr_states_;
    std::function<bool(std::pair<u32, u32> &, std::pair<u32, u32> &)> compare_id_for_...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `physical_limit`

```
import :infinity_exception;
import :physical_limit;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `physical_top`

```

export module infinity_core:physical_top;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `prefer_left_function`

```
    explicit TopSolver(u32 limit,
                       const CompareTwoRowAndPreferLeft &prefer_left_function,
                       const std::vec...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `prefer_left_function_`

```
                       std::vector<std::shared_ptr<ExpressionState>> &expr_stats)
        : limit_(limit), prefer_left_function_(prefer_left_function)...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `private`

```

private:
    u32 sort_expr_count_{};
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `public`

```
export class CompareTwoRowAndPreferLeft {
public:
    CompareTwoRowAndPreferLeft() = default;
```

[↑ Back to docs](physical_top_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_top_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `result`

```
        for (u32 i = 0; i < sort_expr_count_; ++i) {
            auto compare_result = sort_functions_[i](left[i], left_id, right[i], right_id);
     ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `return`

```
            if (compare_result != std::strong_ordering::equal) {
                return compare_result == std::strong_ordering::less;
            }
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `right_id`

```
                 const std::vector<std::shared_ptr<ColumnVector>> &right,
                 u32 right_id) const {
        for (u32 i = 0; i < sort_expr...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_top_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Solve`

```

export class TopSolver {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Sort`

```
    // for OperatorState and Explain
    inline auto const &GetSortExpressions() const { return sort_expressions_; }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `same`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `save`

```
    bool total_hits_count_flag_{};
    // TODO: save a common threshold value for all tasks
};
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `select_statement`

```
import internal_types;
import select_statement;
import data_type;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `selected_row_ids`

```
    void WriteToOutput(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
                       const std::vector<std::pair<u32, ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `shared_ptr`

```
    explicit CompareTwoRowAndPreferLeft(
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `size`

```
        : sort_functions_(std::move(sort_functions)) {
        sort_expr_count_ = sort_functions_.size();
    }
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `solved`

```

    void Finalize(std::vector<std::unique_ptr<DataBlock>> &output_data_block_array, u32 solved, u32 offset);

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `sort`

```
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>>
     ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `sort_expr_count_`

```
        : sort_functions_(std::move(sort_functions)) {
        sort_expr_count_ = sort_functions_.size();
    }
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `sort_expression`

```
                         u32 offset,
                         std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                         ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `sort_expressions`

```
                         u32 offset,
                         std::vector<std::shared_ptr<BaseExpression>> sort_expressions,
                         ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `sort_expressions_`

```
        : PhysicalOperator(PhysicalOperatorType::kTop, std::move(left), nullptr, id, load_metas), limit_(limit), offset_(offset),
          order_by_t...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `sort_functions`

```
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std::shared_ptr<ColumnVector> &, u32)>>
     ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `sort_functions_`

```
            &&sort_functions)
        : sort_functions_(std::move(sort_functions)) {
        sort_expr_count_ = sort_functions_.size();
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `static`

```
    // for Top and MergeTop
    static std::vector<std::vector<std::shared_ptr<ColumnVector>>> GetEvalColumns(const std::vector<std::shared_ptr<BaseEx...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `string`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final {
        return PhysicalCommonFunctionUsingLoadMeta::GetOutputName...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `strong_ordering`

```
    explicit CompareTwoRowAndPreferLeft(
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std:...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## T

### `TODO`

```
    bool total_hits_count_flag_{};
    // TODO: save a common threshold value for all tasks
};
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `TaskletCount`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Top`

```

export class TopSolver {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `TopSolver`

```

export class TopSolver {
public:
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `tasks`

```
    bool total_hits_count_flag_{};
    // TODO: save a common threshold value for all tasks
};
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `then`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `threshold`

```
    bool total_hits_count_flag_{};
    // TODO: save a common threshold value for all tasks
};
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `times`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `total_hits_count_flag`

```
                         std::shared_ptr<std::vector<LoadMeta>> load_metas,
                         bool total_hits_count_flag)
        : PhysicalOpe...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `total_hits_count_flag_`

```
        : PhysicalOperator(PhysicalOperatorType::kTop, std::move(left), nullptr, id, load_metas), limit_(limit), offset_(offset),
          order_by_t...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `true`

```
        // Prefer left if all expressions are equal
        return true;
    }
```

[↑ Back to docs](physical_top_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `Usage`

```

    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `u32`

```
    explicit CompareTwoRowAndPreferLeft(
        std::vector<std::function<std::strong_ordering(const std::shared_ptr<ColumnVector> &, u32, const std:...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalTop(u64 id,
                         std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `unique_ptr`

```
    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const s...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `value`

```
private:
    u32 limit_{};                                                   // limit value
    u32 offset_{};                                        ...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :load_meta;
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `void`

```
    // Usage: Call `Solve()` multiple times to accumulate result into the same output block array, then call `Finalize()` once.
    void Solve(const s...
```

[↑ Back to docs](physical_top_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `WriteToOutput`

```

    void WriteToOutput(const std::vector<std::unique_ptr<DataBlock>> &input_data_block_array,
                       const std::vector<std::pair<u32,...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_top_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_top_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_top_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
