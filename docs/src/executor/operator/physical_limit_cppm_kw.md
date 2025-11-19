# Keywords Index: physical_limit.cppm

**Source:** `src/executor/operator/physical_limit.cppm`
**Total Keywords:** 143

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `AddHitsCount`

```

    void AddHitsCount(u64 row_count);

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `AtomicCounter`

```

export class AtomicCounter final : public LimitCounter {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `after`

```

    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `atomic`

```
private:
    std::atomic<u64> total_hits_count_{};
};
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `atomic_int64_t`

```
private:
    std::atomic_int64_t offset_{};
    std::atomic_int64_t limit_{};
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `BaseExpression`

```
                           std::unique_ptr<PhysicalOperator> left,
                           std::shared_ptr<BaseExpression> limit_expr,
            ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :value_expression;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `bool`

```

    virtual bool IsLimitOver() = 0;

```

[↑ Back to docs](physical_limit_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `class`

```

export class LimitCounter {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `const`

```

    size_t TotalHitsCount() const { return total_hits_count_; }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `counter`

```
                        std::vector<std::unique_ptr<DataBlock>> &output_blocks,
                        LimitCounter *counter,
                       ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `counter_`

```

    std::unique_ptr<LimitCounter> counter_{};
    bool total_hits_count_flag_{};
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## D

### `DataBlock`

```

struct DataBlock;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `DataType`

```

    [[nodiscard]] inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return left_->GetOutputTypes(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `data_table`

```
import :value_expression;
import :data_table;
import :load_meta;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `default`

```
public:
    virtual ~LimitCounter() = default;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## E

### `Execute`

```

    static bool Execute(QueryContext *query_context,
                        const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalLimit(u64 id,
                           std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `export`

```

export module infinity_core:physical_limit;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `final`

```

export class AtomicCounter final : public LimitCounter {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## G

### `GetOutputNames`

```

    [[nodiscard]] inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return left_->GetOutputNames(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return left_->GetOutputTypes(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) final;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `IsLimitOver`

```

    virtual bool IsLimitOver() = 0;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `i64`

```
public:
    AtomicCounter(i64 offset, i64 limit) : offset_(offset), limit_(limit) {}

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `index`

```

    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_limit;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_limit;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return left_->GetOutputNames(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `input_blocks`

```
    static bool Execute(QueryContext *query_context,
                        const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
            ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `Limit`

```

export class LimitCounter {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `LimitCounter`

```

export class LimitCounter {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `LoadMeta`

```
                           std::shared_ptr<BaseExpression> offset_expr,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `left`

```

    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `left_`

```

    [[nodiscard]] inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return left_->GetOutputNames(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `limit_`

```
public:
    AtomicCounter(i64 offset, i64 limit) : offset_(offset), limit_(limit) {}

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `limit_expr`

```
                           std::unique_ptr<PhysicalOperator> left,
                           std::shared_ptr<BaseExpression> limit_expr,
            ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `limit_expr_`

```

    [[nodiscard]] inline const std::shared_ptr<BaseExpression> &limit_expr() const { return limit_expr_; }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `load_meta`

```
import :data_table;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `load_metas`

```
                           std::shared_ptr<BaseExpression> offset_expr,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `module`

```

export module infinity_core:physical_limit;

```

[↑ Back to docs](physical_limit_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return left_->GetOutputNames(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## O

### `Offset`

```
    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `offset`

```

    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `offset_`

```
public:
    AtomicCounter(i64 offset, i64 limit) : offset_(offset), limit_(limit) {}

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `offset_expr`

```
                           std::shared_ptr<BaseExpression> limit_expr,
                           std::shared_ptr<BaseExpression> offset_expr,
       ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `offset_expr_`

```

    [[nodiscard]] inline const std::shared_ptr<BaseExpression> &offset_expr() const { return offset_expr_; }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `output_blocks`

```
                        const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                        std::vector<std::unique_ptr<DataBlock>> &...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `override`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)


## P

### `PhysicalLimit`

```

export class PhysicalLimit final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalLimit final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `physical_limit`

```

export module infinity_core:physical_limit;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `private`

```

private:
    std::atomic<u64> total_hits_count_{};
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `public`

```
export class LimitCounter {
public:
    virtual ~LimitCounter() = default;
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) final;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## R

### `Returns`

```

    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `return`

```

    size_t TotalHitsCount() const { return total_hits_count_; }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `row_count`

```
    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;

```

[↑ Back to docs](physical_limit_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `shared_ptr`

```
                           std::unique_ptr<PhysicalOperator> left,
                           std::shared_ptr<BaseExpression> limit_expr,
            ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `size_t`

```
    // Returns the left index after offset
    virtual size_t Offset(size_t row_count) = 0;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `static`

```

    static bool Execute(QueryContext *query_context,
                        const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `std`

```
private:
    std::atomic<u64> total_hits_count_{};
};
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `string`

```

    [[nodiscard]] inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return left_->GetOutputNames(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `struct`

```

struct DataBlock;

```

[↑ Back to docs](physical_limit_cppm_docs.md)


## T

### `TaskletCount`

```

    size_t TaskletCount() override { return left_->TaskletCount(); }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `TotalHitsCount`

```

    size_t TotalHitsCount() const { return total_hits_count_; }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `total_hits_count_`

```

    size_t TotalHitsCount() const { return total_hits_count_; }

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `total_hits_count_flag`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
                           bool total_hits_count_flag);

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `total_hits_count_flag_`

```
    std::unique_ptr<LimitCounter> counter_{};
    bool total_hits_count_flag_{};
};
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## U

### `UnSyncCounter`

```

export class UnSyncCounter final : public LimitCounter {
public:
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `u64`

```

    void AddHitsCount(u64 row_count);

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `unique_ptr`

```
    explicit PhysicalLimit(u64 id,
                           std::unique_ptr<PhysicalOperator> left,
                           std::shared_ptr<BaseE...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `value_expression`

```
import :base_expression;
import :value_expression;
import :data_table;
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `vector`

```
                           std::shared_ptr<BaseExpression> offset_expr,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `virtual`

```
public:
    virtual ~LimitCounter() = default;

```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `void`

```

    void AddHitsCount(u64 row_count);

```

[↑ Back to docs](physical_limit_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_limit_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_limit_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
