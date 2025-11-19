# Keywords Index: physical_index_scan.cppm

**Source:** `src/executor/operator/physical_scan/physical_index_scan.cppm`
**Total Keywords:** 175

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `add_row_id`

```
                               std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                               bool add_row_id = ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `add_row_id_`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types_{};
    bool add_row_id_{};
    mutable std::vector<size_t> column_ids_{};
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `alias_`

```

    inline std::string table_alias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `auto`

```

    inline auto &FilterExpression() const { return index_filter_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `BaseExpression`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::shared_ptr<BaseExpression> index_filt...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalIndexScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `base_expression`

```
import :physical_scan_base;
import :base_expression;
import :load_meta;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `base_table_ref`

```
import :infinity_exception;
import :base_table_ref;
import :value;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `base_table_ref_`

```

    inline std::string table_alias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `block`

```
import :fast_rough_filter;
import :global_block_id;
import :roaring_bitmap;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `bool`

```
                               std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                               bool add_row_id = ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `cache_result`

```
                               bool add_row_id = true,
                               bool cache_result = false);

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `can`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `class`

```
// load columns by LoadMeta
export class PhysicalIndexScan final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `column_ids_`

```
    bool add_row_id_{};
    mutable std::vector<size_t> column_ids_{};
};
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `columns`

```
// output: only selected RowIDs
// load columns by LoadMeta
export class PhysicalIndexScan final : public PhysicalScanBase {
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## D

### `DataType`

```
                               std::shared_ptr<std::vector<std::string>> output_names,
                               std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `default`

```

    ~PhysicalIndexScan() final = default;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `different`

```

    // different from table scan:
    // table scan: one tasklet scan one block
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `ExecuteInternal`

```
private:
    void ExecuteInternal(QueryContext *query_context, IndexScanOperatorState *index_scan_operator_state) const;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `equivalent`

```

// for int range filter, x > n is equivalent to x >= n + 1
// for float range filter, x > f is equivalent to x >= std::nextafter(f, INFINITY)
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalIndexScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `export`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## F

### `FastRoughFilterEvaluator`

```
                               std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                               std::unique_ptr<FastRoug...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `FilterExpression`

```

    inline auto &FilterExpression() const { return index_filter_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `false`

```
                               bool add_row_id = true,
                               bool cache_result = false);

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `fast_rough_filter`

```
import :secondary_index_data;
import :fast_rough_filter;
import :global_block_id;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `fast_rough_filter_evaluator`

```
                               std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                               std::unique_ptr<FastRoug...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `fast_rough_filter_evaluator_`

```

    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_evaluator_{};

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `filter`

```
import :value;
import :knn_filter;
import :secondary_index_data;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `filter_expression_push_down`

```
import :roaring_bitmap;
import :filter_expression_push_down;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `final`

```
// load columns by LoadMeta
export class PhysicalIndexScan final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `float`

```
// for int range filter, x > n is equivalent to x >= n + 1
// for float range filter, x > f is equivalent to x >= std::nextafter(f, INFINITY)
// we ca...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `from`

```

    // different from table scan:
    // table scan: one tasklet scan one block
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `GlobalBlockID`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64) const override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `global_block_id`

```
import :fast_rough_filter;
import :global_block_id;
import :roaring_bitmap;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## I

### `INFINITY`

```
// for int range filter, x > n is equivalent to x >= n + 1
// for float range filter, x > f is equivalent to x >= std::nextafter(f, INFINITY)
// we ca...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `IndexFilterEvaluator`

```
                               std::shared_ptr<BaseExpression> index_filter,
                               std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `IndexScanOperatorState`

```
private:
    void ExecuteInternal(QueryContext *query_context, IndexScanOperatorState *index_scan_operator_state) const;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `i64`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64) const override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `index`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `index_filter`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::shared_ptr<BaseExpression> index_filt...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `index_filter_`

```
                               std::shared_ptr<BaseExpression> index_filter,
                               std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `index_filter_evaluator`

```
                               std::shared_ptr<BaseExpression> index_filter,
                               std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `index_filter_evaluator_`

```
    std::shared_ptr<BaseExpression> index_filter_{};
    std::unique_ptr<IndexFilterEvaluator> index_filter_evaluator_{};

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `index_scan_operator_state`

```
private:
    void ExecuteInternal(QueryContext *query_context, IndexScanOperatorState *index_scan_operator_state) const;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :base_table_ref;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `input`

```
private:
    // input from optimizer
    std::shared_ptr<BaseExpression> index_filter_{};
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `int`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `knn_filter`

```
import :value;
import :knn_filter;
import :secondary_index_data;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `LoadMeta`

```
// output: only selected RowIDs
// load columns by LoadMeta
export class PhysicalIndexScan final : public PhysicalScanBase {
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `load`

```
import :base_expression;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `load_meta`

```
import :base_expression;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `load_metas`

```
                               std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                               std::shared_ptr...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `module`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `mutable`

```
    bool add_row_id_{};
    mutable std::vector<size_t> column_ids_{};
};
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `nextafter`

```
// for int range filter, x > n is equivalent to x >= n + 1
// for float range filter, x > f is equivalent to x >= std::nextafter(f, INFINITY)
// we ca...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `one`

```
    // different from table scan:
    // table scan: one tasklet scan one block
    // index scan: one tasklet scan one segment
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `only`

```

// output: only selected RowIDs
// load columns by LoadMeta
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `optimizer`

```
private:
    // input from optimizer
    std::shared_ptr<BaseExpression> index_filter_{};
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `output`

```

// output: only selected RowIDs
// load columns by LoadMeta
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `output_names`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas,
                               std::shared_ptr<std::vector<std::stri...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `output_types`

```
                               std::shared_ptr<std::vector<std::string>> output_names,
                               std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `override`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## P

### `PhysicalIndexScan`

```
// load columns by LoadMeta
export class PhysicalIndexScan final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `PhysicalScanBase`

```
// load columns by LoadMeta
export class PhysicalIndexScan final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `PlanBlockEntries`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64) const override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `PlanSegments`

```

    std::vector<std::unique_ptr<std::vector<SegmentID>>> PlanSegments(u32 parallel_count) const;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `parallel_count`

```

    std::vector<std::unique_ptr<std::vector<SegmentID>>> PlanSegments(u32 parallel_count) const;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `physical_index_scan`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :physical_scan_base;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `physical_scan_base`

```
import :physical_operator_type;
import :physical_scan_base;
import :base_expression;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `private`

```

private:
    void ExecuteInternal(QueryContext *query_context, IndexScanOperatorState *index_scan_operator_state) const;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `public`

```
// load columns by LoadMeta
export class PhysicalIndexScan final : public PhysicalScanBase {
public:
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## R

### `RowIDs`

```

// output: only selected RowIDs
// load columns by LoadMeta
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `range`

```

// for int range filter, x > n is equivalent to x >= n + 1
// for float range filter, x > f is equivalent to x >= std::nextafter(f, INFINITY)
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `roaring_bitmap`

```
import :global_block_id;
import :roaring_bitmap;
import :filter_expression_push_down;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `SegmentID`

```

    std::vector<std::unique_ptr<std::vector<SegmentID>>> PlanSegments(u32 parallel_count) const;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `scan`

```

export module infinity_core:physical_index_scan;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `secondary_index_data`

```
import :knn_filter;
import :secondary_index_data;
import :fast_rough_filter;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `segment`

```
    // table scan: one tasklet scan one block
    // index scan: one tasklet scan one segment
    size_t TaskletCount() final;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `selected`

```

// output: only selected RowIDs
// load columns by LoadMeta
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalIndexScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `simplify`

```
// for float range filter, x > f is equivalent to x >= std::nextafter(f, INFINITY)
// we can use this to simplify the filter

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `size_t`

```
    // index scan: one tasklet scan one segment
    size_t TaskletCount() final;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `std`

```
// for int range filter, x > n is equivalent to x >= n + 1
// for float range filter, x > f is equivalent to x >= std::nextafter(f, INFINITY)
// we ca...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `string`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas,
                               std::shared_ptr<std::vector<std::stri...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## T

### `TableIndex`

```

    inline u64 TableIndex() const { return base_table_ref_->table_index_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `TaskletCount`

```
    // index scan: one tasklet scan one segment
    size_t TaskletCount() final;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `table`

```
import :infinity_exception;
import :base_table_ref;
import :value;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `table_alias`

```

    inline std::string table_alias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `table_index_`

```

    inline u64 TableIndex() const { return base_table_ref_->table_index_; }

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `tasklet`

```
    // different from table scan:
    // table scan: one tasklet scan one block
    // index scan: one tasklet scan one segment
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `true`

```
                               std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                               bool add_row_id = ...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `u32`

```

    std::vector<std::unique_ptr<std::vector<SegmentID>>> PlanSegments(u32 parallel_count) const;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalIndexScan(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `unique_ptr`

```
                               std::shared_ptr<BaseExpression> index_filter,
                               std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `value`

```
import :base_table_ref;
import :value;
import :knn_filter;
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `vector`

```
                               std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                               std::shared_ptr...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
