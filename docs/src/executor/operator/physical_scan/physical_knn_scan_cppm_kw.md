# Keywords Index: physical_knn_scan.cppm

**Source:** `src/executor/operator/physical_scan/physical_knn_scan.cppm`
**Total Keywords:** 182

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `Actual`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    i64 real_query_embedding_dimension_ = 0; // Actual dimension of query embedding (for...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalKnnScan(u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std::shar...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `BlockEntryCount`

```

    size_t BlockEntryCount() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `BlockMeta`

```

class BlockMeta;
class TableIndexMeta;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `BlockScanTaskCount`

```

    size_t BlockScanTaskCount() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `base_table_ref`

```
import :physical_operator_type;
import :base_table_ref;
import :meta_info;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `because`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `block_column_entries_`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `block_column_entries_size_`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `block_metas_`

```

    std::unique_ptr<std::vector<BlockMeta *>> block_metas_{};
    std::shared_ptr<TableIndexMeta> table_index_meta_{};
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `block_parallel_options_`

```

    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `ColumnDataT`

```

    template <LogicalType t, typename ColumnDataT>
    void ExecuteInternalByColumnDataType(QueryContext *query_context, KnnScanOperatorState *knn_sc...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `ColumnDataType`

```
    template <LogicalType t, typename ColumnDataT>
    void ExecuteInternalByColumnDataType(QueryContext *query_context, KnnScanOperatorState *knn_sca...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `ColumnIDs`

```

    std::vector<size_t> &ColumnIDs() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `CommonQueryFilter`

```
                             std::shared_ptr<KnnExpression> knn_expression,
                             const std::shared_ptr<CommonQueryFilter> &com...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `class`

```

class BlockMeta;
class TableIndexMeta;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `column_elem_type_`

```
    EmbeddingDataType real_knn_query_elem_type_ = EmbeddingDataType::kElemInvalid;
    EmbeddingDataType column_elem_type_ = EmbeddingDataType::kElemI...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `column_embedding_dimension_`

```
    EmbeddingDataType column_elem_type_ = EmbeddingDataType::kElemInvalid;
    size_t column_embedding_dimension_ = 0; // dimension of a single vector...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `column_logical_type_`

```
    size_t column_embedding_dimension_ = 0; // dimension of a single vector for kEmbedding and kMultiVector
    LogicalType column_logical_type_ = Log...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `common_query_filter`

```
import :knn_expression;
import :common_query_filter;
import :physical_filter_scan_base;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `const`

```
                             std::shared_ptr<KnnExpression> knn_expression,
                             const std::shared_ptr<CommonQueryFilter> &com...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## D

### `DataType`

```
                             std::shared_ptr<std::vector<std::string>> output_names,
                             std::shared_ptr<std::vector<std::sha...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `DistanceDataType`

```

    template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
    void ExecuteInternalBy...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `data`

```

import data_type;
import logical_type;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `dimension`

```
    EmbeddingDataType column_elem_type_ = EmbeddingDataType::kElemInvalid;
    size_t column_embedding_dimension_ = 0; // dimension of a single vector...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## E

### `EmbeddingDataType`

```
    void *real_knn_query_embedding_ptr_ = nullptr;
    EmbeddingDataType real_knn_query_elem_type_ = EmbeddingDataType::kElemInvalid;
    EmbeddingDat...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `ExecuteDispatchHelper`

```
    template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
    friend struct ExecuteDi...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `ExecuteInternalByColumnDataType`

```
    template <LogicalType t, typename ColumnDataT>
    void ExecuteInternalByColumnDataType(QueryContext *query_context, KnnScanOperatorState *knn_sca...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `ExecuteInternalByColumnDataTypeAndQueryDataType`

```
    template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
    void ExecuteInternalByC...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `ExecuteInternalByColumnLogicalType`

```
    template <LogicalType t>
    void ExecuteInternalByColumnLogicalType(QueryContext *query_context, KnnScanOperatorState *knn_scan_operator_state);

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `embedding`

```
    std::shared_ptr<KnnExpression> knn_expression_{};
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `evaluation`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalKnnScan(u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `export`

```

export module infinity_core:physical_knn_scan;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## F

### `FDE`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `final`

```

export class PhysicalKnnScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `friend`

```
    template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
    friend struct ExecuteDi...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `from`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `function`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `function_query_embedding_holder_`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `functions`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    i64 real_query_embedding_dimension_ = 0; // Actual dimension of query embedding (for...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## G

### `GetColumnID`

```
private:
    size_t GetColumnID() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## H

### `Holds`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `InitBlockParallelOption`

```
private:
    void InitBlockParallelOption();

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `IsKnnMinHeap`

```

    inline bool IsKnnMinHeap() const { return knn_expression_->IsKnnMinHeap(); }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `i64`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    i64 real_query_embedding_dimension_ = 0; // Actual dimension of query embedding (for...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `index_entries_size_`

```
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_ will be moved into KnnScanSharedData
    u32 index_entries_si...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_knn_scan;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_knn_scan;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import :value;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `into`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `KnnExpression`

```
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std::shared_ptr<KnnExpression> knn_expression,...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `KnnScanOperatorState`

```
    template <LogicalType t>
    void ExecuteInternalByColumnLogicalType(QueryContext *query_context, KnnScanOperatorState *knn_scan_operator_state);

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `KnnScanSharedData`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `knn_expression`

```
import :load_meta;
import :knn_expression;
import :common_query_filter;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `knn_expression_`

```

    inline bool IsKnnMinHeap() const { return knn_expression_->IsKnnMinHeap(); }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `knn_scan_operator_state`

```
    template <LogicalType t>
    void ExecuteInternalByColumnLogicalType(QueryContext *query_context, KnnScanOperatorState *knn_scan_operator_state);

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `knn_table_index`

```
                             std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                             u64 knn_table_index,
 ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `LoadMeta`

```
                             u64 knn_table_index,
                             std::shared_ptr<std::vector<LoadMeta>> load_metas);

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `LogicalType`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `load_meta`

```
import :meta_info;
import :load_meta;
import :knn_expression;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `load_metas`

```
                             u64 knn_table_index,
                             std::shared_ptr<std::vector<LoadMeta>> load_metas);

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `meta_info`

```
import :base_table_ref;
import :meta_info;
import :load_meta;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `module`

```

export module infinity_core:physical_knn_scan;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `moved`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `need`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `nodiscard`

```

    //    [[nodiscard]] TableInfo *table_info() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `nullptr`

```
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding data from FDE function evaluation
    void *real_knn_query_embed...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator_type;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `output_names`

```
                             const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                             std::shared_ptr<std::vector<s...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `output_state`

```

    bool Execute(QueryContext *query_context, OperatorState *output_state) final;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `output_types`

```
                             std::shared_ptr<std::vector<std::string>> output_names,
                             std::shared_ptr<std::vector<std::sha...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `override`

```

    ~PhysicalKnnScan() override;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## P

### `PhysicalFilterScanBase`

```

export class PhysicalKnnScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `PhysicalKnnScan`

```

export class PhysicalKnnScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `PlanWithIndex`

```

    void PlanWithIndex(QueryContext *query_context);

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `pair`

```

    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `physical_filter_scan_base`

```
import :common_query_filter;
import :physical_filter_scan_base;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `physical_knn_scan`

```

export module infinity_core:physical_knn_scan;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `physical_operator_type`

```
import :operator_state;
import :physical_operator_type;
import :base_table_ref;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `private`

```

private:
    size_t GetColumnID() const;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `public`

```

export class PhysicalKnnScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `query`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## R

### `real_knn_query_elem_type_`

```
    void *real_knn_query_embedding_ptr_ = nullptr;
    EmbeddingDataType real_knn_query_elem_type_ = EmbeddingDataType::kElemInvalid;
    EmbeddingDat...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `real_knn_query_embedding_holder_`

```
    std::shared_ptr<KnnExpression> knn_expression_{};
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `real_knn_query_embedding_ptr_`

```
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding data from FDE function evaluation
    void *real_knn_query_embed...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `real_query_embedding_dimension_`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    i64 real_query_embedding_dimension_ = 0; // Actual dimension of query embedding (for...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `SegmentIndexMeta`

```
class TableIndexMeta;
class SegmentIndexMeta;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `segment_index_metas_`

```
    std::shared_ptr<TableIndexMeta> table_index_meta_{};
    std::unique_ptr<std::vector<std::shared_ptr<SegmentIndexMeta>>> segment_index_metas_{};

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalKnnScan(u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std::shar...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `single`

```
    EmbeddingDataType column_elem_type_ = EmbeddingDataType::kElemInvalid;
    size_t column_embedding_dimension_ = 0; // dimension of a single vector...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `size_t`

```

    std::vector<size_t> &ColumnIDs() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `std`

```
    explicit PhysicalKnnScan(u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std::shar...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `string`

```
                             const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                             std::shared_ptr<std::vector<s...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `struct`

```
    template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
    friend struct ExecuteDi...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## T

### `TableAlias`

```

    [[nodiscard]] std::string TableAlias() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `TableIndexMeta`

```
class BlockMeta;
class TableIndexMeta;
class SegmentIndexMeta;
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `TableInfo`

```

    //    [[nodiscard]] TableInfo *table_info() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `TaskletCount`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `table_index_meta_`

```
    std::unique_ptr<std::vector<BlockMeta *>> block_metas_{};
    std::shared_ptr<TableIndexMeta> table_index_meta_{};
    std::unique_ptr<std::vector...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `table_info`

```

    //    [[nodiscard]] TableInfo *table_info() const;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `template`

```

    template <LogicalType t>
    void ExecuteInternalByColumnLogicalType(QueryContext *query_context, KnnScanOperatorState *knn_scan_operator_state);
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `typename`

```

    template <LogicalType t, typename ColumnDataT>
    void ExecuteInternalByColumnDataType(QueryContext *query_context, KnnScanOperatorState *knn_sc...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `u32`

```

    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalKnnScan(u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<std::vector<BlockMeta *>> block_metas_{};
    std::shared_ptr<TableIndexMeta> table_index_meta_{};
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## V

### `Value`

```
    std::shared_ptr<void> real_knn_query_embedding_holder_{};
    Value function_query_embedding_holder_{LogicalType::kInvalid}; // Holds embedding da...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `value`

```
import internal_types;
import :value;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `vector`

```
                             const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                             std::shared_ptr<std::vector<s...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `will`

```
    std::vector<std::pair<u32, u32>> block_parallel_options_;
    u32 block_column_entries_size_ = 0; // need this value because block_column_entries_...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
