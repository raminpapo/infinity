# Keywords Index: physical_operator.cppm

**Source:** `src/executor/physical_operator.cppm`
**Total Keywords:** 208

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `AddOutputJobInfo`

```
    std::vector<OutputJobInfo> output_job_infos;
    void AddOutputJobInfo(const SegmentID segment_id,
                          const BlockID block_i...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `applied`

```

// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `auto`

```
    u32 output_row_id_{};
    friend auto operator<=>(const OutputJobInfo &, const OutputJobInfo &) = default;
};
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `BaseTableRef`

```

    void InputLoad(QueryContext *query_context, OperatorState *output_state, std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs);

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `BlockID`

```
    SegmentID segment_id_{};
    BlockID block_id_{};
    ColumnID column_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `BlockIndex`

```
class BufferManager;
struct BlockIndex;
struct DataBlock;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `BlockOffset`

```
    ColumnID column_id_{};
    BlockOffset block_offset_{};
    // target position
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `BufferManager`

```

class BufferManager;
struct BlockIndex;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `base_table_ref`

```
import :physical_operator_type;
import :base_table_ref;
import :infinity_type;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `based`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `block_id`

```
    SegmentID segment_id_{};
    BlockID block_id_{};
    ColumnID column_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `block_id_`

```
    SegmentID segment_id_{};
    BlockID block_id_{};
    ColumnID column_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `block_index`

```
    void
    OutputToDataBlock(BufferManager *buffer_mgr, const BlockIndex *block_index, const std::vector<std::unique_ptr<DataBlock>> &output_data_bl...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `block_offset`

```
    ColumnID column_id_{};
    BlockOffset block_offset_{};
    // target position
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `block_offset_`

```
    ColumnID column_id_{};
    BlockOffset block_offset_{};
    // target position
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `bool`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     bool cache_result = false...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `buffer_mgr`

```
    void
    OutputToDataBlock(BufferManager *buffer_mgr, const BlockIndex *block_index, const std::vector<std::unique_ptr<DataBlock>> &output_data_bl...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `ColumnID`

```
    BlockID block_id_{};
    ColumnID column_id_{};
    BlockOffset block_offset_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `cache_result`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     bool cache_result = false...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `cache_result_`

```
        : operator_id_(id), operator_type_(type), left_(std::move(left)), right_(std::move(right)), load_metas_(std::move(load_metas)),
          cach...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `class`

```
namespace infinity {
class DataTable;
class OperatorState;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `column_id`

```
    BlockID block_id_{};
    ColumnID column_id_{};
    BlockOffset block_offset_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `column_id_`

```
    BlockID block_id_{};
    ColumnID column_id_{};
    BlockOffset block_offset_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `common`

```

// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `const`

```
public:
    inline explicit PhysicalOperator(const PhysicalOperatorType type,
                                     std::unique_ptr<PhysicalOperator> l...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `cpp`

```
// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
export...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## D

### `DataBlock`

```
struct BlockIndex;
struct DataBlock;
export struct OutputToDataBlockHelper {
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `DataTable`

```
namespace infinity {
class DataTable;
class OperatorState;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `DataType`

```

    virtual std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const = 0;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("PhysicalOperator");
#endif
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `data`

```

import data_type;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `default`

```
    u32 output_row_id_{};
    friend auto operator<=>(const OutputJobInfo &, const OutputJobInfo &) = default;
};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `determins`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `done`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## E

### `Exchange`

```
public:
    // Exchange
    virtual bool IsExchange() const { return false; }
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `Execute`

```
    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Exe...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `emplace_back`

```
                          const u32 output_row_id) {
        output_job_infos.emplace_back(segment_id, block_id, column_id, block_offset, output_block...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `enable_shared_from_this`

```

export class PhysicalOperator : public std::enable_shared_from_this<PhysicalOperator> {

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("PhysicalOperator");
#endif
    }
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `execution`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `executor`

```
// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
export...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `explicit`

```
public:
    inline explicit PhysicalOperator(const PhysicalOperatorType type,
                                     std::unique_ptr<PhysicalOperator> l...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `export`

```

export module infinity_core:physical_operator;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## F

### `FillingTableRefs`

```

    virtual void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) {}

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `FragmentTask`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `false`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     bool cache_result = false...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `friend`

```
    u32 output_row_id_{};
    friend auto operator<=>(const OutputJobInfo &, const OutputJobInfo &) = default;
};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `function`

```

// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## G

### `GetName`

```

    virtual std::string GetName() const;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `GetOutputNames`

```

    virtual std::shared_ptr<std::vector<std::string>> GetOutputNames() const = 0;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `GetOutputTypes`

```

    virtual std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const = 0;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PhysicalOperator");
#endif
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `get`

```

    inline PhysicalOperator *left() const { return left_.get(); }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `global_resource_usage`

```
import :infinity_type;
import global_resource_usage;
import std;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
          cache_result_(cache_result) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PhysicalOperator");
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PhysicalOperator");
#endif
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `Init`

```

    virtual void Init(QueryContext *query_context) = 0;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `InputLoad`

```

    void InputLoad(QueryContext *query_context, OperatorState *output_state, std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs);

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `IsExchange`

```
    // Exchange
    virtual bool IsExchange() const { return false; }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `IsSink`

```
    // Sink
    virtual bool IsSink() const { return false; }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `ifdef`

```
          cache_result_(cache_result) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PhysicalOperator");
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `implementations`

```

// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `import`

```

import :physical_operator_type;
import :base_table_ref;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_operator;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_operator;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `infinity_type`

```
import :base_table_ref;
import :infinity_type;
import global_resource_usage;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `info`

```
struct OutputJobInfo {
    // src data info
    SegmentID segment_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `inline`

```
public:
    inline explicit PhysicalOperator(const PhysicalOperatorType type,
                                     std::unique_ptr<PhysicalOperator> l...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `LoadMeta`

```
class QueryContext;
struct LoadMeta;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `left`

```
    inline explicit PhysicalOperator(const PhysicalOperatorType type,
                                     std::unique_ptr<PhysicalOperator> left,
   ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `left_`

```
                                     bool cache_result = false)
        : operator_id_(id), operator_type_(type), left_(std::move(left)), right_(std::...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `load_metas`

```
                                     const u64 id,
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
           ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `load_metas_`

```
                                     bool cache_result = false)
        : operator_id_(id), operator_type_(type), left_(std::move(left)), right_(std::...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `member`

```

// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `module`

```

export module infinity_core:physical_operator;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `move`

```
                                     bool cache_result = false)
        : operator_id_(id), operator_type_(type), left_(std::move(left)), right_(std::...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
class DataTable;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `node_id`

```

    u64 node_id() const { return operator_id_; }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `nullptr`

```
    PhysicalOperatorType operator_type_{PhysicalOperatorType::kInvalid};
    std::unique_ptr<PhysicalOperator> left_{nullptr};
    std::unique_ptr<Phy...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## O

### `Operator`

```
class DataTable;
class OperatorState;
class QueryContext;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `OperatorState`

```
class DataTable;
class OperatorState;
class QueryContext;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `OutputJobInfo`

```

struct OutputJobInfo {
    // src data info
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `OutputToDataBlock`

```
struct DataBlock;
export struct OutputToDataBlockHelper {
    std::vector<OutputJobInfo> output_job_infos;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `OutputToDataBlockHelper`

```
struct DataBlock;
export struct OutputToDataBlockHelper {
    std::vector<OutputJobInfo> output_job_infos;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `operator`

```

export module infinity_core:physical_operator;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `operator_id_`

```
                                     bool cache_result = false)
        : operator_id_(id), operator_type_(type), left_(std::move(left)), right_(std::...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `operator_type`

```

import :physical_operator_type;
import :base_table_ref;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `operator_type_`

```
                                     bool cache_result = false)
        : operator_id_(id), operator_type_(type), left_(std::move(left)), right_(std::...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `operators`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output`

```
    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Exe...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_`

```
    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Exe...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_block_id`

```
    // target position
    u32 output_block_id_{};
    u32 output_column_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_block_id_`

```
    // target position
    u32 output_block_id_{};
    u32 output_column_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_column_id`

```
    u32 output_block_id_{};
    u32 output_column_id_{};
    u32 output_row_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_column_id_`

```
    u32 output_block_id_{};
    u32 output_column_id_{};
    u32 output_row_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_data_blocks`

```
    void
    OutputToDataBlock(BufferManager *buffer_mgr, const BlockIndex *block_index, const std::vector<std::unique_ptr<DataBlock>> &output_data_bl...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_job_infos`

```
export struct OutputToDataBlockHelper {
    std::vector<OutputJobInfo> output_job_infos;
    void AddOutputJobInfo(const SegmentID segment_id,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_row_id`

```
    u32 output_column_id_{};
    u32 output_row_id_{};
    friend auto operator<=>(const OutputJobInfo &, const OutputJobInfo &) = default;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_row_id_`

```
    u32 output_column_id_{};
    u32 output_row_id_{};
    friend auto operator<=>(const OutputJobInfo &, const OutputJobInfo &) = default;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `output_state`

```
    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Exe...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## P

### `ParallelExchange`

```

    virtual bool ParallelExchange() const { return false; }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `ParallelOperator`

```

    virtual bool ParallelOperator() const { return false; }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `ParallelSink`

```

    virtual bool ParallelSink() const { return false; }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `PhysicalCommonFunctionUsingLoadMeta`

```
// ref: src/executor/physical_operator.cpp:35
export struct PhysicalCommonFunctionUsingLoadMeta {
    static std::shared_ptr<std::vector<std::string>>...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalOperator : public std::enable_shared_from_this<PhysicalOperator> {

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `PhysicalOperatorType`

```
public:
    inline explicit PhysicalOperator(const PhysicalOperatorType type,
                                     std::unique_ptr<PhysicalOperator> l...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `physical`

```

export module infinity_core:physical_operator;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `physical_operator`

```

export module infinity_core:physical_operator;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `physical_operator_type`

```

import :physical_operator_type;
import :base_table_ref;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `position`

```
    BlockOffset block_offset_{};
    // target position
    u32 output_block_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `protected`

```

protected:
    u64 operator_id_;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `public`

```

export class PhysicalOperator : public std::enable_shared_from_this<PhysicalOperator> {

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `push`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## Q

### `QueryContext`

```
class OperatorState;
class QueryContext;
struct LoadMeta;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `query_context`

```

    virtual void Init(QueryContext *query_context) = 0;

```

[↑ Back to docs](physical_operator_cppm_docs.md)


## R

### `real`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `ref`

```
import :physical_operator_type;
import :base_table_ref;
import :infinity_type;
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `remaining`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `return`

```

    inline PhysicalOperator *left() const { return left_.get(); }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `returns`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `right_`

```
                                     bool cache_result = false)
        : operator_id_(id), operator_type_(type), left_(std::move(left)), right_(std::...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `SegmentID`

```
    // src data info
    SegmentID segment_id_{};
    BlockID block_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `SetCacheResult`

```

    void SetCacheResult(bool cache_result) { cache_result_ = cache_result; }

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `Sink`

```
public:
    // Sink
    virtual bool IsSink() const { return false; }
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `SinkOrderMatters`

```

    virtual bool SinkOrderMatters() const { return false; }
};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `schedule`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `segment_id`

```
    // src data info
    SegmentID segment_id_{};
    BlockID block_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `segment_id_`

```
    // src data info
    SegmentID segment_id_{};
    BlockID block_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `shared_ptr`

```
                                     const u64 id,
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
           ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `size_t`

```

    virtual size_t TaskletCount();

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `some`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `src`

```
// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
export...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `static`

```
export struct PhysicalCommonFunctionUsingLoadMeta {
    static std::shared_ptr<std::vector<std::string>> GetOutputNames(const PhysicalOperator &op);
 ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `std`

```
import global_resource_usage;
import std;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `string`

```

    virtual std::shared_ptr<std::vector<std::string>> GetOutputNames() const = 0;

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `struct`

```
class QueryContext;
struct LoadMeta;

```

[↑ Back to docs](physical_operator_cppm_docs.md)


## T

### `TaskletCount`

```

    virtual size_t TaskletCount();

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `table_refs`

```

    void InputLoad(QueryContext *query_context, OperatorState *output_state, std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs);

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `target`

```
    BlockOffset block_offset_{};
    // target position
    u32 output_block_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `three`

```

// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `type`

```

import :physical_operator_type;
import :base_table_ref;
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `u32`

```
    // target position
    u32 output_block_id_{};
    u32 output_column_id_{};
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `u64`

```
                                     std::unique_ptr<PhysicalOperator> right,
                                     const u64 id,
                     ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `unique_ptr`

```
    inline explicit PhysicalOperator(const PhysicalOperatorType type,
                                     std::unique_ptr<PhysicalOperator> left,
   ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `unordered_map`

```

    void InputLoad(QueryContext *query_context, OperatorState *output_state, std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs);

```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `vector`

```
                                     const u64 id,
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
           ...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `virtual`

```

    virtual ~PhysicalOperator() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `void`

```

    virtual void Init(QueryContext *query_context) = 0;

```

[↑ Back to docs](physical_operator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `when`

```

// three common implementations for physical operator member function when load_metas_ is applied
// ref: src/executor/physical_operator.cpp:35
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `whether`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `work`

```

    /// for push based execution. returns if done some real work. It determins whether FragmentTask schedule remaining operators.
    virtual bool Ex...
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_operator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
