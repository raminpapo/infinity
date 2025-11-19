# Keywords Index: physical_table_scan.cppm

**Source:** `src/executor/operator/physical_scan/physical_table_scan.cppm`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `add_row_id`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas,
                               bool add_row_id = false)
        : Ph...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `add_row_id_`

```
        : PhysicalScanBase(id, PhysicalOperatorType::kTableScan, nullptr, nullptr, 0, base_table_ref, load_metas),
          fast_rough_filter_evaluat...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalTableScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `BlockEntryCount`

```

    size_t BlockEntryCount() const;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `base_table_ref`

```
import :table_function_data;
import :base_table_ref;
import :meta_info;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `bool`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas,
                               bool add_row_id = false)
        : Ph...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `ColumnIDs`

```

    std::vector<size_t> &ColumnIDs() const;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `class`

```

export class PhysicalTableScan : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `column_ids_`

```
    bool add_row_id_;
    mutable std::vector<size_t> column_ids_;
};
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `const`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## D

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `default`

```

    ~PhysicalTableScan() override = default;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `ExecuteInternal`

```
private:
    void ExecuteInternal(QueryContext *query_context, TableScanOperatorState *table_scan_operator_state);

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalTableScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `export`

```

export module infinity_core:physical_table_scan;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## F

### `FastRoughFilterEvaluator`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::unique_ptr<FastRoughFilterEvaluator> ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `false`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas,
                               bool add_row_id = false)
        : Ph...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `fast_rough_filter`

```
import :load_meta;
import :fast_rough_filter;
import :physical_scan_base;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `fast_rough_filter_evaluator`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::unique_ptr<FastRoughFilterEvaluator> ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `fast_rough_filter_evaluator_`

```
        : PhysicalScanBase(id, PhysicalOperatorType::kTableScan, nullptr, nullptr, 0, base_table_ref, load_metas),
          fast_rough_filter_evaluat...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `final`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `global_block_id`

```
import :physical_operator_type;
import :global_block_id;
import :table_function_data;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `IsExchange`

```

    bool IsExchange() const override { return true; }

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_table_scan;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_table_scan;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `LoadMeta`

```
                               std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                               std::shared_ptr...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `load_meta`

```
import :meta_info;
import :load_meta;
import :fast_rough_filter;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `load_metas`

```
                               std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                               std::shared_ptr...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `meta_info`

```
import :base_table_ref;
import :meta_info;
import :load_meta;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `module`

```

export module infinity_core:physical_table_scan;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `move`

```
        : PhysicalScanBase(id, PhysicalOperatorType::kTableScan, nullptr, nullptr, 0, base_table_ref, load_metas),
          fast_rough_filter_evaluat...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `mutable`

```
    bool add_row_id_;
    mutable std::vector<size_t> column_ids_;
};
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `nullptr`

```
                               bool add_row_id = false)
        : PhysicalScanBase(id, PhysicalOperatorType::kTableScan, nullptr, nullptr, 0, base_tab...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `override`

```

    ~PhysicalTableScan() override = default;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## P

### `ParallelExchange`

```

    bool ParallelExchange() const override { return true; }

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `PhysicalOperatorType`

```
                               bool add_row_id = false)
        : PhysicalScanBase(id, PhysicalOperatorType::kTableScan, nullptr, nullptr, 0, base_tab...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `PhysicalScanBase`

```

export class PhysicalTableScan : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `PhysicalTableScan`

```

export class PhysicalTableScan : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :global_block_id;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `physical_scan_base`

```
import :fast_rough_filter;
import :physical_scan_base;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `physical_table_scan`

```

export module infinity_core:physical_table_scan;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `private`

```

private:
    void ExecuteInternal(QueryContext *query_context, TableScanOperatorState *table_scan_operator_state);
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `public`

```

export class PhysicalTableScan : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `return`

```

    bool ParallelExchange() const override { return true; }

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalTableScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `size_t`

```

    size_t BlockEntryCount() const;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `std`

```
    explicit PhysicalTableScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `struct`

```

struct BlockIndex;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## T

### `TableIndex`

```

    u64 TableIndex() const;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `TableScanOperatorState`

```
private:
    void ExecuteInternal(QueryContext *query_context, TableScanOperatorState *table_scan_operator_state);

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `table_alias`

```

    std::string table_alias() const;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `table_function_data`

```
import :global_block_id;
import :table_function_data;
import :base_table_ref;
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `table_scan_operator_state`

```
private:
    void ExecuteInternal(QueryContext *query_context, TableScanOperatorState *table_scan_operator_state);

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `true`

```

    bool ParallelExchange() const override { return true; }

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalTableScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `unique_ptr`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::unique_ptr<FastRoughFilterEvaluator> ...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `vector`

```
                               std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                               std::shared_ptr...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
