# Keywords Index: physical_match_tensor_scan.cppm

**Source:** `src/executor/operator/physical_scan/physical_match_tensor_scan.cppm`
**Total Keywords:** 187

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `alias_`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `atomic_uint32_t`

```

    mutable std::atomic_uint32_t task_executed_ = 0;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `BaseTableRef`

```
                                     u64 table_index,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
             ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `BlockIndex`

```
struct LoadMeta;
struct BlockIndex;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `BlockMeta`

```

class BlockMeta;
class TableIndexMeta;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `BufferManager`

```
struct MatchTensorRerankDoc;
class BufferManager;
export void CalculateFusionMatchTensorRerankerScores(std::vector<MatchTensorRerankDoc> &rerank_docs,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `base_table_ref`

```
import :match_tensor_expression;
import :base_table_ref;
import :common_query_filter;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `base_table_ref_`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `bfloat16`

```
// i64 -> i64
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `block_index`

```
                                                     ColumnID column_id,
                                                     const BlockIndex *block_...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `block_metas_`

```

    std::unique_ptr<std::vector<BlockMeta *>> block_metas_{};
    std::unique_ptr<TableIndexMeta> table_index_meta_{};
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `buffer_mgr`

```
export void CalculateFusionMatchTensorRerankerScores(std::vector<MatchTensorRerankDoc> &rerank_docs,
                                                 ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `CalculateFusionMatchTensorRerankerScores`

```
class BufferManager;
export void CalculateFusionMatchTensorRerankerScores(std::vector<MatchTensorRerankDoc> &rerank_docs,
                            ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `CheckColumn`

```

    void CheckColumn();

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `ColumnID`

```

    ColumnID SearchColumnID() const;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `CommonQueryFilter`

```
                                     std::shared_ptr<MatchTensorExpression> match_tensor_expression,
                                     const std::s...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `calc_match_tensor_aligned_holder_`

```
    // real MatchTensorExpression used in calculation
    std::shared_ptr<void> calc_match_tensor_aligned_holder_;
    std::unique_ptr<MatchTensorExpr...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `calc_match_tensor_expr_`

```
    std::shared_ptr<void> calc_match_tensor_aligned_holder_;
    std::unique_ptr<MatchTensorExpression> calc_match_tensor_expr_holder_;
    MatchTenso...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `calc_match_tensor_expr_holder_`

```
    std::shared_ptr<void> calc_match_tensor_aligned_holder_;
    std::unique_ptr<MatchTensorExpression> calc_match_tensor_expr_holder_;
    MatchTenso...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `calculation`

```

    // real MatchTensorExpression used in calculation
    std::shared_ptr<void> calc_match_tensor_aligned_holder_;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `char`

```
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data_type, Embeddi...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `class`

```

class BlockMeta;
class TableIndexMeta;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `column`

```

    // column to search
    ColumnID search_column_id_ = 0;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `column_data_type`

```
                                                     BufferManager *buffer_mgr,
                                                     const DataType *c...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `column_id`

```
    // column to search
    ColumnID search_column_id_ = 0;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `common_query_filter`

```
import :base_table_ref;
import :common_query_filter;
import :physical_filter_scan_base;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `common_query_filter_`

```

    [[nodiscard]] inline const CommonQueryFilter *common_query_filter() const { return common_query_filter_.get(); }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `const`

```
                                     std::shared_ptr<MatchTensorExpression> match_tensor_expression,
                                     const std::s...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## D

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `dim`

```
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data_type, Embeddi...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## E

### `EmbeddingDataType`

```
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data_type, Embeddi...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `ExecuteInner`

```

    void ExecuteInner(QueryContext *query_context, MatchTensorScanOperatorState *operator_state) const;
};
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalMatchTensorScan(u64 id,
                                     u64 table_index,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `export`

```

export module infinity_core:physical_match_tensor_scan;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `extra`

```

    // extra options from match_tensor_expr_
    u32 topn_ = 0;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## F

### `f32`

```
                                     u32 topn,
                                     std::optional<f32> knn_threshold,
                                ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `f64`

```
// i64 -> i64
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `final`

```

export class PhysicalMatchTensorScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `float16`

```
// i64 -> i64
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `from`

```

    // extra options from match_tensor_expr_
    u32 topn_ = 0;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## G

### `GetAlignedCast`

```
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data_type, Embeddi...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `GetKnnThreshold`

```

    [[nodiscard]] inline std::optional<f32> GetKnnThreshold() const { return knn_threshold_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `GetTopN`

```

    [[nodiscard]] inline u32 GetTopN() const { return topn_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `GlobalBlockID`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `get`

```

    //    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `global_block_id`

```
import :physical_filter_scan_base;
import :global_block_id;
import :logical_match_tensor_scan;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `i16`

```

// u8, i8, i16, i32 -> i32
// i64 -> i64
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `i32`

```

// u8, i8, i16, i32 -> i32
// i64 -> i64
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `i64`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `index_options`

```
                                     std::optional<f32> knn_threshold,
                                     const std::shared_ptr<MatchTensorScanIndex...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `index_options_`

```

    const std::shared_ptr<MatchTensorScanIndexOptions> &index_options() const { return index_options_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_match_tensor_scan;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_match_tensor_scan;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `knn_threshold`

```
                                     u32 topn,
                                     std::optional<f32> knn_threshold,
                                ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `knn_threshold_`

```

    [[nodiscard]] inline std::optional<f32> GetKnnThreshold() const { return knn_threshold_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `LoadMeta`

```
namespace infinity {
struct LoadMeta;
struct BlockIndex;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `load_metas`

```
                                     const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                                     std::shar...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `logical_match_tensor_scan`

```
import :global_block_id;
import :logical_match_tensor_scan;
import :meta_info;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## M

### `MatchTensorExpression`

```
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                                     std::shared_ptr<MatchTensorExp...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `MatchTensorRerankDoc`

```

struct MatchTensorRerankDoc;
class BufferManager;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `MatchTensorScanIndexOptions`

```
                                     std::optional<f32> knn_threshold,
                                     const std::shared_ptr<MatchTensorScanIndex...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `MatchTensorScanOperatorState`

```

    void ExecuteInner(QueryContext *query_context, MatchTensorScanOperatorState *operator_state) const;
};
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `match_tensor_expr`

```
import :physical_operator;
import :match_tensor_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `match_tensor_expr_`

```

    [[nodiscard]] inline const std::shared_ptr<MatchTensorExpression> &match_tensor_expr() const { return src_match_tensor_expr_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `match_tensor_expression`

```
import :physical_operator;
import :match_tensor_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `meta_info`

```
import :logical_match_tensor_scan;
import :meta_info;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `mutable`

```

    mutable std::atomic_uint32_t task_executed_ = 0;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
struct LoadMeta;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `new_embedding_data_type`

```
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data_type, Embeddi...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `nullptr`

```
    std::unique_ptr<MatchTensorExpression> calc_match_tensor_expr_holder_;
    MatchTensorExpression *calc_match_tensor_expr_ = nullptr;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `optional`

```
                                     u32 topn,
                                     std::optional<f32> knn_threshold,
                                ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `options`

```
                                     std::optional<f32> knn_threshold,
                                     const std::shared_ptr<MatchTensorScanIndex...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `override`

```

    ~PhysicalMatchTensorScan() override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## P

### `PhysicalFilterScanBase`

```

export class PhysicalMatchTensorScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `PhysicalMatchTensorScan`

```

export class PhysicalMatchTensorScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `PlanBlockEntries`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `PlanWithIndex`

```

    void PlanWithIndex(QueryContext *query_context);

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `parallel_count`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PlanBlockEntries(i64 parallel_count) const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `physical_filter_scan_base`

```
import :common_query_filter;
import :physical_filter_scan_base;
import :global_block_id;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `physical_match_tensor_scan`

```

export module infinity_core:physical_match_tensor_scan;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :match_tensor_expression;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<MatchTensorExpression> src_match_tensor_expr_;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `public`

```

export class PhysicalMatchTensorScan final : public PhysicalFilterScanBase {
public:
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## R

### `real`

```

    // real MatchTensorExpression used in calculation
    std::shared_ptr<void> calc_match_tensor_aligned_holder_;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `rerank_docs`

```
class BufferManager;
export void CalculateFusionMatchTensorRerankerScores(std::vector<MatchTensorRerankDoc> &rerank_docs,
                            ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## S

### `SearchColumnID`

```

    ColumnID SearchColumnID() const;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `SegmentIndexMeta`

```
class TableIndexMeta;
class SegmentIndexMeta;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `search`

```

    // column to search
    ColumnID search_column_id_ = 0;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `search_column_id_`

```
    // column to search
    ColumnID search_column_id_ = 0;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `segment_index_metas_`

```
    std::unique_ptr<TableIndexMeta> table_index_meta_{};
    std::unique_ptr<std::vector<std::shared_ptr<SegmentIndexMeta>>> segment_index_metas_{};

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `shared_ptr`

```
                                     u64 table_index,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
             ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `src_embedding_data_type`

```
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data_type, Embeddi...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `src_embedding_ptr`

```
// f32, f64, float16, bfloat16 -> f32
export void *GetAlignedCast(char *src_embedding_ptr, u32 dim, EmbeddingDataType src_embedding_data_type, Embeddi...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `src_match_tensor_expr`

```

    [[nodiscard]] inline const std::shared_ptr<MatchTensorExpression> &match_tensor_expr() const { return src_match_tensor_expr_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `src_match_tensor_expr_`

```

    [[nodiscard]] inline const std::shared_ptr<MatchTensorExpression> &match_tensor_expr() const { return src_match_tensor_expr_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `std`

```
                                     u64 table_index,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
             ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `struct`

```
namespace infinity {
struct LoadMeta;
struct BlockIndex;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## T

### `TableAlias`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `TableIndexMeta`

```
class BlockMeta;
class TableIndexMeta;
class SegmentIndexMeta;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `TableInfo`

```

    //    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `TaskletCount`

```

    size_t TaskletCount() override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `table_index`

```
    explicit PhysicalMatchTensorScan(u64 id,
                                     u64 table_index,
                                     std::shared_pt...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `table_index_meta_`

```
    std::unique_ptr<std::vector<BlockMeta *>> block_metas_{};
    std::unique_ptr<TableIndexMeta> table_index_meta_{};
    std::unique_ptr<std::vector...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `table_info`

```

    //    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `table_info_`

```

    //    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `task_executed_`

```

    mutable std::atomic_uint32_t task_executed_ = 0;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `topn`

```
                                     const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                                     u32 topn,
   ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `topn_`

```

    [[nodiscard]] inline u32 GetTopN() const { return topn_; }

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `u32`

```
                                     const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                                     u32 topn,
   ...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalMatchTensorScan(u64 id,
                                     u64 table_index,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `unique_ptr`

```
    std::shared_ptr<void> calc_match_tensor_aligned_holder_;
    std::unique_ptr<MatchTensorExpression> calc_match_tensor_expr_holder_;
    MatchTenso...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `used`

```

    // real MatchTensorExpression used in calculation
    std::shared_ptr<void> calc_match_tensor_aligned_holder_;
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `vector`

```
                                     const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                                     std::shar...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
