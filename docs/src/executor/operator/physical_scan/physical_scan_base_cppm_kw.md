# Keywords Index: physical_scan_base.cppm

**Source:** `src/executor/operator/physical_scan/physical_scan_base.cppm`
**Total Keywords:** 136

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `AddCache`

```
    void
    AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) c...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `alias_`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `BaseTableRef`

```
                     const u64 table_index,
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_ptr<st...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `BlockIndex`

```
struct DataBlock;
struct BlockIndex;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `base_table_ref`

```
import :global_block_id;
import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `base_table_ref_`

```
        : PhysicalOperator(type, std::move(left), std::move(right), id, std::move(load_metas), cache_result), table_index_(table_index),
          bas...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `bool`

```
                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                     const bool cache_result = false)
        : PhysicalOperat...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `cache_mgr`

```
    void
    AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) c...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `cache_result`

```
                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                     const bool cache_result = false)
        : PhysicalOperat...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `char`

```
protected:
    void SetOutput(const std::vector<char *> &raw_result_dists_list,
                   const std::vector<RowID *> &row_ids_list,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `class`

```

class ResultCacheManager;
struct DataBlock;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `const`

```
public:
    PhysicalScanBase(const u64 id,
                     const PhysicalOperatorType type,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## D

### `DataBlock`

```
class ResultCacheManager;
struct DataBlock;
struct BlockIndex;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `export`

```

export module infinity_core:physical_scan_base;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## F

### `FillingTableRefs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `false`

```
                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                     const bool cache_result = false)
        : PhysicalOperat...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## G

### `GetBlockIndex`

```

    virtual BlockIndex *GetBlockIndex() const;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `GlobalBlockID`

```

    virtual std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `global_block_id`

```
import :physical_operator_type;
import :global_block_id;
import :base_table_ref;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `i64`

```

    virtual std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `import`

```

import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_scan_base;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_scan_base;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `insert`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `LoadMeta`

```
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
           ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `left`

```
                     const PhysicalOperatorType type,
                     std::unique_ptr<PhysicalOperator> left,
                     std::unique_pt...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `load_meta`

```
import :base_table_ref;
import :load_meta;
import :operator_state;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `load_metas`

```
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
           ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `meta_info`

```
import :query_context;
import :meta_info;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `module`

```

export module infinity_core:physical_scan_base;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `move`

```
                     const bool cache_result = false)
        : PhysicalOperator(type, std::move(left), std::move(right), id, std::move(load_metas), c...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## O

### `OperatorState`

```
                   QueryContext *query_context,
                   OperatorState *operator_state) const;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `operator_state`

```
import :load_meta;
import :operator_state;
import :query_context;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `output_data_blocks`

```
    void
    AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) c...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `override`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## P

### `PhysicalOperator`

```

export class PhysicalScanBase : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `PhysicalOperatorType`

```
    PhysicalScanBase(const u64 id,
                     const PhysicalOperatorType type,
                     std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `PhysicalScanBase`

```

export class PhysicalScanBase : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `PlanBlockEntries`

```

    virtual std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `parallel_count`

```

    virtual std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `physical_operator`

```

import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :global_block_id;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `physical_scan_base`

```

export module infinity_core:physical_scan_base;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `protected`

```

protected:
    void SetOutput(const std::vector<char *> &raw_result_dists_list,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `public`

```

export class PhysicalScanBase : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## Q

### `QueryContext`

```
                   i64 result_n,
                   QueryContext *query_context,
                   OperatorState *operator_state) const;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `query_context`

```
import :operator_state;
import :query_context;
import :meta_info;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## R

### `ResultCacheManager`

```

class ResultCacheManager;
struct DataBlock;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `RowID`

```
    void SetOutput(const std::vector<char *> &raw_result_dists_list,
                   const std::vector<RowID *> &row_ids_list,
                   s...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `raw_result_dists_list`

```
protected:
    void SetOutput(const std::vector<char *> &raw_result_dists_list,
                   const std::vector<RowID *> &row_ids_list,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `result_n`

```
                   size_t result_size,
                   i64 result_n,
                   QueryContext *query_context,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `result_size`

```
                   const std::vector<RowID *> &row_ids_list,
                   size_t result_size,
                   i64 result_n,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `return`

```

    u64 table_index() const { return table_index_; }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `row_ids_list`

```
    void SetOutput(const std::vector<char *> &raw_result_dists_list,
                   const std::vector<RowID *> &row_ids_list,
                   s...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `SetOutput`

```
protected:
    void SetOutput(const std::vector<char *> &raw_result_dists_list,
                   const std::vector<RowID *> &row_ids_list,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `shared_ptr`

```
                     const u64 table_index,
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_ptr<st...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `std`

```
                     const PhysicalOperatorType type,
                     std::unique_ptr<PhysicalOperator> left,
                     std::unique_pt...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `string`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `struct`

```
class ResultCacheManager;
struct DataBlock;
struct BlockIndex;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## T

### `TableAlias`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `TableInfo`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `TaskletCount`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `table_index`

```
                     std::unique_ptr<PhysicalOperator> right,
                     const u64 table_index,
                     std::shared_ptr<BaseTab...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `table_index_`

```
                     const bool cache_result = false)
        : PhysicalOperator(type, std::move(left), std::move(right), id, std::move(load_metas), c...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `table_info`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `table_info_`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `table_refs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :global_block_id;
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `u64`

```
public:
    PhysicalScanBase(const u64 id,
                     const PhysicalOperatorType type,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `unique_ptr`

```
                     const PhysicalOperatorType type,
                     std::unique_ptr<PhysicalOperator> left,
                     std::unique_pt...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `unordered_map`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `vector`

```
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
           ...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `virtual`

```

    virtual std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const;

```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `void`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
