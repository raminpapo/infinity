# Keywords Index: physical_aggregate.cppm

**Source:** `src/executor/operator/physical_aggregate.cppm`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `AggregateTableIndex`

```

    inline u64 AggregateTableIndex() const { return aggregate_index_; }

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `aggregate_index`

```
                               std::vector<std::shared_ptr<BaseExpression>> aggregates,
                               u64 aggregate_index,
          ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `aggregate_index_`

```
        : PhysicalOperator(PhysicalOperatorType::kAggregate, std::move(left), nullptr, id, load_metas), groups_(std::move(groups)),
          aggregat...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `aggregates`

```
                               u64 groupby_index,
                               std::vector<std::shared_ptr<BaseExpression>> aggregates,
            ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `aggregates_`

```
        : PhysicalOperator(PhysicalOperatorType::kAggregate, std::move(left), nullptr, id, load_metas), groups_(std::move(groups)),
          aggregat...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `BaseExpression`

```
                               std::unique_ptr<PhysicalOperator> left,
                               std::vector<std::shared_ptr<BaseExpression>> gro...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `base_expression`

```
import :hash_table;
import :base_expression;
import :load_meta;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `char`

```
                                std::vector<std::unique_ptr<DataBlock>> &output_blocks,
                                std::vector<std::unique_ptr<ch...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `class`

```

export class PhysicalAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `const`

```

    void GroupByInputTable(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                           std::vector<std::unique_ptr<DataBl...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## D

### `DataBlock`

```

    void GroupByInputTable(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                           std::vector<std::unique_ptr<DataBl...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `DataTable`

```

    void GenerateGroupByResult(const std::shared_ptr<DataTable> &input_table, std::shared_ptr<DataTable> &output_table, HashTable &hash_table);

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `data_block`

```
import :infinity_exception;
import :data_block;
import :logger;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `data_table`

```
import :physical_operator_type;
import :data_table;
import :hash_table;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `default`

```

    ~PhysicalAggregate() override = default;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `end_`

```
    i64 start_{};
    i64 end_{};
};
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalAggregate(u64 id,
                               std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `export`

```

export module infinity_core:physical_aggregate;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `final`

```

export class PhysicalAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## G

### `GenerateGroupByResult`

```

    void GenerateGroupByResult(const std::shared_ptr<DataTable> &input_table, std::shared_ptr<DataTable> &output_table, HashTable &hash_table);

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `GetHashRanges`

```

    std::vector<HashRange> GetHashRanges(i64 parallel_count) const;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `GroupByInputTable`

```

    void GroupByInputTable(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                           std::vector<std::unique_ptr<DataBl...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `GroupTableIndex`

```

    inline u64 GroupTableIndex() const { return groupby_index_; }

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `groupby_index`

```
                               std::vector<std::shared_ptr<BaseExpression>> groups,
                               u64 groupby_index,
                ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `groupby_index_`

```
        : PhysicalOperator(PhysicalOperatorType::kAggregate, std::move(left), nullptr, id, load_metas), groups_(std::move(groups)),
          aggregat...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `groups`

```
                               std::unique_ptr<PhysicalOperator> left,
                               std::vector<std::shared_ptr<BaseExpression>> gro...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `groups_`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kAggregate, std::mo...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## H

### `HashRange`

```

export struct HashRange {
    i64 start_{};
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `HashTable`

```
                           std::vector<std::unique_ptr<DataBlock>> &output_blocks,
                           HashTable &hash_table);

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `hash_table`

```
import :data_table;
import :hash_table;
import :base_expression;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `IsSink`

```

    bool IsSink() const override { return true; }

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `i64`

```
export struct HashRange {
    i64 start_{};
    i64 end_{};
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_aggregate;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_aggregate;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :data_block;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `inline`

```

    inline u64 GroupTableIndex() const { return groupby_index_; }

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `input_blocks`

```

    void GroupByInputTable(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                           std::vector<std::unique_ptr<DataBl...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `input_table`

```

    void GenerateGroupByResult(const std::shared_ptr<DataTable> &input_table, std::shared_ptr<DataTable> &output_table, HashTable &hash_table);

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `LoadMeta`

```
                               u64 aggregate_index,
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : Physic...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `left`

```
    explicit PhysicalAggregate(u64 id,
                               std::unique_ptr<PhysicalOperator> left,
                               std::vect...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `load_meta`

```
import :base_expression;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `load_metas`

```
                               u64 aggregate_index,
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : Physic...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `logger`

```
import :data_block;
import :logger;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `module`

```

export module infinity_core:physical_aggregate;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `move`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kAggregate, std::mo...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `nullptr`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kAggregate, std::mo...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `output_blocks`

```
    void GroupByInputTable(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                           std::vector<std::unique_ptr<DataBlo...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `output_table`

```

    void GenerateGroupByResult(const std::shared_ptr<DataTable> &input_table, std::shared_ptr<DataTable> &output_table, HashTable &hash_table);

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `override`

```

    ~PhysicalAggregate() override = default;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## P

### `PhysicalAggregate`

```

export class PhysicalAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `PhysicalOperatorType`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kAggregate, std::mo...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `parallel_count`

```

    std::vector<HashRange> GetHashRanges(i64 parallel_count) const;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `physical_aggregate`

```

export module infinity_core:physical_aggregate;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :data_table;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `private`

```

private:
    u64 groupby_index_{};
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `public`

```

export class PhysicalAggregate final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `return`

```

    inline u64 GroupTableIndex() const { return groupby_index_; }

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `SimpleAggregateExecute`

```

    bool SimpleAggregateExecute(const std::vector<std::unique_ptr<DataBlock>> &input_blocks,
                                std::vector<std::unique_...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `shared_ptr`

```
                               std::unique_ptr<PhysicalOperator> left,
                               std::vector<std::shared_ptr<BaseExpression>> gro...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `start_`

```
export struct HashRange {
    i64 start_{};
    i64 end_{};
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `states`

```
                                std::vector<std::unique_ptr<DataBlock>> &output_blocks,
                                std::vector<std::unique_ptr<ch...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `std`

```
    explicit PhysicalAggregate(u64 id,
                               std::unique_ptr<PhysicalOperator> left,
                               std::vect...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `struct`

```

export struct HashRange {
    i64 start_{};
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## T

### `task_completed`

```
                                std::vector<std::unique_ptr<char[]>> &states,
                                bool task_completed);

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `true`

```

    bool IsSink() const override { return true; }

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalAggregate(u64 id,
                               std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `unique_ptr`

```
    explicit PhysicalAggregate(u64 id,
                               std::unique_ptr<PhysicalOperator> left,
                               std::vect...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `vector`

```
                               std::unique_ptr<PhysicalOperator> left,
                               std::vector<std::shared_ptr<BaseExpression>> gro...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_aggregate_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
