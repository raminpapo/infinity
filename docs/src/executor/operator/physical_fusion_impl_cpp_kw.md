# Keywords Index: physical_fusion_impl.cpp

**Source:** `src/executor/operator/physical_fusion_impl.cpp`
**Total Keywords:** 398

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `AppendValue`

```
        Value v = Value::MakeFloat(doc.fusion_score_);
        output_data_block->column_vectors[column_n]->AppendValue(v);
        output_data_block-...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `AppendWith`

```
        for (size_t i = 0; i < column_n; ++i) {
            output_data_block->column_vectors[i]->AppendWith(*input_blocks[doc.from_block_idx_]->colum...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `access`

```
    }
    // 2. sort by RowID, and access blocks in order
    std::sort(rerank_docs.begin(), rerank_docs.end(), [](const MatchTensorRerankDoc &lhs, co...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `add`

```
        }
        // 4.2 add hidden columns: score, row_id
        Value v = Value::MakeFloat(doc.fusion_score_);
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `arrow_str`

```
std::string PhysicalFusion::ToString(i64 &space) const {
    std::string arrow_str;
    if (space != 0) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `atan`

```
                // Normalize the child score in R to [0, 1]
                double normalized_score = std::atan(doc.child_scores_[i]) / std::numbers::...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `auto`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `BaseTableRef`

```
PhysicalFusion::PhysicalFusion(const u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                            ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `BlockIndex`

```
                                        std::vector<std::unique_ptr<DataBlock>> &output_data_block_array) const {
    const BlockIndex *block_index = ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `BufferManager`

```
    }
    BufferManager *buffer_mgr = query_context->storage()->buffer_manager();
    std::vector<MatchTensorRerankDoc> rerank_docs;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `back_inserter`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `base_expression`

```
import :expression_state;
import :base_expression;
import :fusion_expression;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `base_rank`

```
    for (const auto &[fragment_id, input_blocks] : input_data_blocks) {
        size_t base_rank = 1;
        u32 from_block_idx = 0;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `base_table_ref`

```
PhysicalFusion::PhysicalFusion(const u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                            ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `base_table_ref_`

```
    : PhysicalOperator(PhysicalOperatorType::kFusion, std::move(left), std::move(right), id, load_metas), other_children_(std::move(other_children)),
...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `begin`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `binding`

```
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->b...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `block_id`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `block_idx`

```
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
    u32 from_row_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `block_index`

```
import :meta_info;
import :block_index;
import :mlas_matrix_multiply;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `block_index_`

```
                                        std::vector<std::unique_ptr<DataBlock>> &output_data_block_array) const {
    const BlockIndex *block_index = ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `blocks`

```
// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std:...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `bool`

```
    std::vector<float> child_scores_;
    std::vector<bool> mask_;
};
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `break`

```
                    min_heaps[i] = phy_knn_scan->IsKnnMinHeap();
                    break;
                }
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `buffer_manager`

```
import :logger;
import :buffer_manager;
import :meta_info;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `buffer_mgr`

```
    }
    BufferManager *buffer_mgr = query_context->storage()->buffer_manager();
    std::vector<MatchTensorRerankDoc> rerank_docs;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## C

### `COLUMN_NAME_SCORE`

```
        output_names_ = std::make_shared<std::vector<std::string>>(prev_output_names);
        (*output_names_)[output_names_->size() - 2] = COLUMN_NA...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `CalculateFusionMatchTensorRerankerScores`

```
    // 3. calculate score
    CalculateFusionMatchTensorRerankerScores(rerank_docs, buffer_mgr, column_data_type, column_id, block_index, *fusion_expr...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Cannot`

```
                default: {
                    UnrecoverableError(fmt::format("Cannot determine heap type of operator {}", int(child_op->operator_type...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ColumnDef`

```
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->binding().column_idx;
    const ColumnDef *column_def = table_info->Get...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ColumnID`

```
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->b...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Complete`

```
        fusion_operator_state->input_data_blocks_.clear();
        fusion_operator_state->SetComplete();
        return true;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `c_str`

```
        if (auto it = fusion_expr_->options_->options_.find("window_size"); it != fusion_expr_->options_->options_.end()) {
            long l = std::...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `calculate`

```

    // 2 calculate every doc's fusion_score
    if (fusion_method_ == FusionMethod::kRRF) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `capacity`

```
        // 4.1 get every doc's columns from input data blocks
        if (row_count == output_data_block->capacity()) {
            output_data_block-...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `case`

```
            switch (child_type) {
                case PhysicalOperatorType::kKnnScan: {
                    PhysicalKnnScan *phy_knn_scan = static_ca...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `char`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `child`

```
    float fusion_score_;
    std::vector<float> child_scores_;
    std::vector<bool> mask_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `child_op`

```
        for (size_t i = 0; i < num_children; i++) {
            PhysicalOperator *child_op = nullptr;
            if (i == 0)
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `child_scores_`

```
    float fusion_score_;
    std::vector<float> child_scores_;
    std::vector<bool> mask_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `child_type`

```
                child_op = other_children_[i - 2].get();
            auto child_type = child_op->operator_type();
            switch (child_type) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `clear`

```
        ExecuteRRFWeighted(fusion_operator_state->input_data_blocks_, fusion_operator_state->data_block_array_);
        fusion_operator_state->input_...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_count`

```
        for (const std::unique_ptr<DataBlock> &input_data_block : input_blocks) {
            if (input_data_block->column_count() != GetOutputTypes()...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_data_type`

```
    const ColumnDef *column_def = table_info->GetColumnDefByIdx(column_id);
    const DataType *column_data_type = column_def->type().get();
    switc...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_def`

```
import data_type;
import column_def;
import embedding_info;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_embedding_info`

```
    }
    const EmbeddingInfo *column_embedding_info = static_cast<const EmbeddingInfo *>(column_data_type->type_info().get());
    if (fusion_expr_->...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_expr_`

```
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->b...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_id`

```
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->b...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_idx`

```
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->b...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_n`

```
        const auto &input_blocks = input_data_blocks.at(doc.from_input_data_block_id_);
        size_t column_n = GetOutputTypes()->size() - 2;
      ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_name`

```
        default: {
            const auto error_info = fmt::format("Fusion MatchTensor column_name {} is not a Tensor or TensorArray column. column ty...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `column_vectors`

```
            }
            auto &row_id_column = *input_data_block->column_vectors[input_data_block->column_count() - 1];
            auto row_ids = re...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `columns`

```
    for (DocScore &doc : rescore_vec) {
        // 4.1 get every doc's columns from input data blocks
        if (row_count == output_data_block->capa...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `complete`

```
bool PhysicalFusion::ExecuteFirstOp(QueryContext *query_context, FusionOperatorState *fusion_operator_state) const {
    if (!fusion_operator_state->i...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `const`

```

PhysicalFusion::PhysicalFusion(const u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `contains`

```
                const RowID doc_id = row_ids[i];
                if (row_id_set.contains(doc_id.ToUint64())) {
                    // skip duplicate t...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `continue`

```
                if (rank < 1.0F)
                    continue;
                doc.fusion_score_ += 1.0F / (rank_constant + rank);
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `count`

```
        for (const std::unique_ptr<DataBlock> &input_data_block : input_blocks) {
            if (input_data_block->column_count() != GetOutputTypes()...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `current`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## D

### `DEFAULT_FUSION_OPTION_TOP_N`

```
    size_t rank_constant = 60;
    size_t topn = DEFAULT_FUSION_OPTION_TOP_N;
    std::vector<float> weights;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `DEFAULT_MATCH_TENSOR_OPTION_TOP_N`

```
    // prepare topn
    u32 topn = DEFAULT_MATCH_TENSOR_OPTION_TOP_N;
    // find topn
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `DataBlock`

```
// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std:...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `DataType`

```
        const auto prev_output_types_ptr = left_->GetOutputTypes();
        const std::vector<std::shared_ptr<DataType>> &prev_output_types = *prev_ou...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Dimension`

```
    const EmbeddingInfo *column_embedding_info = static_cast<const EmbeddingInfo *>(column_data_type->type_info().get());
    if (fusion_expr_->match_...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `DocScore`

```

struct DocScore {
    RowID row_id_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `data`

```
import :status;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `data_block`

```
import :status;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `data_block_array_`

```
    if (fusion_method_ == FusionMethod::kRRF || fusion_method_ == FusionMethod::kWeightedSum) {
        ExecuteRRFWeighted(fusion_operator_state->inpu...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import column_def;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `default`

```
import :load_meta;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `default_values`

```
import :load_meta;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `determine`

```
                default: {
                    UnrecoverableError(fmt::format("Cannot determine heap type of operator {}", int(child_op->operator_type...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `doc`

```
            for (size_t i = 0; i < row_n; i++) {
                RowID docId = row_ids[i];
                if (rescore_map.find(docId) == rescore_map....
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `doc_id`

```
                }
                size_t doc_idx = rescore_map[docId];
                DocScore &doc = rescore_vec[doc_idx];
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `doc_idx`

```
                }
                size_t doc_idx = rescore_map[docId];
                DocScore &doc = rescore_vec[doc_idx];
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `docs`

```

    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, con...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `double`

```
                while (std::getline(ss, item, ',')) {
                    double value = std::stod(item);
                    weights.push_back(value)...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `duplicate`

```
                if (row_id_set.contains(doc_id.ToUint64())) {
                    // skip duplicate target
                    continue;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## E

### `EmbeddingInfo`

```
    }
    const EmbeddingInfo *column_embedding_info = static_cast<const EmbeddingInfo *>(column_data_type->type_info().get());
    if (fusion_expr_->...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Execute`

```
// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std:...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ExecuteFirstOp`

```
    }
    return ExecuteFirstOp(query_context, static_cast<FusionOperatorState *>(operator_state));
}
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ExecuteMatchTensor`

```

void PhysicalFusion::ExecuteMatchTensor(QueryContext *query_context,
                                        const std::map<u64, std::vector<std::uni...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ExecuteNotFirstOp`

```
        // not the first op in fragment
        return ExecuteNotFirstOp(query_context, operator_state);
    }
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ExecuteRRFWeighted`

```
// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std:...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `elastic`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `elasticsearch`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `else`

```
            fusion_method_ = FusionMethod::kWeightedSum;
        } else if (to_lower_method == "match_tensor") {
            fusion_method_ = FusionMe...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `embedding_info`

```
import column_def;
import embedding_info;
import logical_type;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `emplace`

```
                row_id_set.insert(doc_id.ToUint64());
                rerank_docs.emplace_back(doc_id, input_data_block_id, block_id, i);
            ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `emplace_back`

```
                row_id_set.insert(doc_id.ToUint64());
                rerank_docs.emplace_back(doc_id, input_data_block_id, block_id, i);
            ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `end`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `equal`

```
    if (output_names_->size() != output_types_->size()) {
        UnrecoverableError(fmt::format("output_names_ size {} is not equal to output_types_ ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `erase`

```
    if (rerank_docs.size() > topn) {
        rerank_docs.erase(rerank_docs.begin() + topn, rerank_docs.end());
    }
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `error_info`

```
        default: {
            const auto error_info = fmt::format("Fusion MatchTensor column_name {} is not a Tensor or TensorArray column. column ty...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `every`

```

    // 2 calculate every doc's fusion_score
    if (fusion_method_ == FusionMethod::kRRF) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `expect`

```
            if (input_data_block->column_count() != GetOutputTypes()->size()) {
                UnrecoverableError(fmt::format("input_data_block colum...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `expression_evaluator`

```
import :column_vector;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;
import :base_expression;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## F

### `Finalize`

```
        if (row_count == output_data_block->capacity()) {
            output_data_block->Finalize();
            output_data_block_array.push_back(std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Fusion`

```

PhysicalFusion::PhysicalFusion(const u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `FusionExpression`

```
                               std::vector<std::unique_ptr<PhysicalOperator>> other_children,
                               std::shared_ptr<FusionExp...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `FusionMethod`

```
        if (to_lower_method == "weighted_sum") {
            fusion_method_ = FusionMethod::kWeightedSum;
        } else if (to_lower_method == "match...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `FusionOperatorState`

```
    }
    return ExecuteFirstOp(query_context, static_cast<FusionOperatorState *>(operator_state));
}
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `false`

```
                    doc.child_scores_.resize(num_children, 0.0f);
                    doc.mask_.resize(num_children, false);
                    resco...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `find`

```
    if (fusion_expr_->options_.get() != nullptr) {
        if (auto it = fusion_expr_->options_->options_.find("window_size"); it != fusion_expr_->opt...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `first`

```
    if (operator_state->prev_op_state_ != nullptr) {
        // not the first op in fragment
        return ExecuteNotFirstOp(query_context, operator_...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `float`

```
    u32 from_row_idx_;
    float fusion_score_;
    std::vector<float> child_scores_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fmt`

```
    if (output_names_->size() != output_types_->size()) {
        UnrecoverableError(fmt::format("output_names_ size {} is not equal to output_types_ ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `format`

```
    if (output_names_->size() != output_types_->size()) {
        UnrecoverableError(fmt::format("output_names_ size {} is not equal to output_types_ ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fragment`

```
    // 1 Prepare rescore_vec
    size_t fragment_idx = 0;
    for (const auto &[fragment_id, input_blocks] : input_data_blocks) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fragment_id`

```
    // 1 Prepare rescore_vec
    size_t fragment_idx = 0;
    for (const auto &[fragment_id, input_blocks] : input_data_blocks) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fragment_idx`

```
    // 1 Prepare rescore_vec
    size_t fragment_idx = 0;
    for (const auto &[fragment_id, input_blocks] : input_data_blocks) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `from`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `from_block_idx`

```
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
    u32 from_row_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `from_block_idx_`

```
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
    u32 from_row_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `from_input_data_block_id_`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `from_row_idx_`

```
    u32 from_block_idx_;
    u32 from_row_idx_;
    float fusion_score_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion`

```

module infinity_core:physical_fusion.impl;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion_expr`

```
import :base_expression;
import :fusion_expression;
import :load_meta;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion_expr_`

```
    : PhysicalOperator(PhysicalOperatorType::kFusion, std::move(left), std::move(right), id, load_metas), other_children_(std::move(other_children)),
...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion_expression`

```
import :base_expression;
import :fusion_expression;
import :load_meta;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion_method_`

```
        if (to_lower_method == "weighted_sum") {
            fusion_method_ = FusionMethod::kWeightedSum;
        } else if (to_lower_method == "match...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion_operator_state`

```

bool PhysicalFusion::ExecuteFirstOp(QueryContext *query_context, FusionOperatorState *fusion_operator_state) const {
    if (!fusion_operator_state->...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion_score`

```
    u32 from_row_idx_;
    float fusion_score_;
    std::vector<float> child_scores_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `fusion_score_`

```
    u32 from_row_idx_;
    float fusion_score_;
    std::vector<float> child_scores_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## G

### `GetColumnDefByIdx`

```
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->binding().column_idx;
    const ColumnDef *column_def = table_info->Get...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `GetOutputNames`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `GetOutputTypes`

```
    {
        const auto prev_output_types_ptr = left_->GetOutputTypes();
        const std::vector<std::shared_ptr<DataType>> &prev_output_types = *p...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `generate`

```

    // 4 generate output data blocks
    std::unique_ptr<DataBlock> output_data_block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `get`

```
    std::vector<float> weights;
    if (fusion_expr_->options_.get() != nullptr) {
        if (auto it = fusion_expr_->options_->options_.find("window...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `getline`

```
                std::string item;
                while (std::getline(ss, item, ',')) {
                    double value = std::stod(item);
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `guide`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## H

### `has`

```
bool PhysicalFusion::ExecuteNotFirstOp(QueryContext *query_context, OperatorState *operator_state) const {
    // this op has prev fusion op
    if (!...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `heap`

```
    } else {
        std::vector<bool> min_heaps(num_children, false);
        for (size_t i = 0; i < num_children; i++) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `hidden`

```
        }
        // 4.2 add hidden columns: score, row_id
        Value v = Value::MakeFloat(doc.fusion_score_);
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `html`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Init`

```

void PhysicalFusion::Init(QueryContext *query_context) {
    {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `IsKnnMinHeap`

```
                    PhysicalKnnScan *phy_knn_scan = static_cast<PhysicalKnnScan *>(child_op);
                    min_heaps[i] = phy_knn_scan->IsKnnMi...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `i64`

```

std::string PhysicalFusion::ToString(i64 &space) const {
    std::string arrow_str;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `implemented`

```
    }
    Status status = Status::NotSupport(fmt::format("Fusion method {} is not implemented.", fusion_expr_->method_));
    RecoverableError(std::mo...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `import`

```

import :physical_fusion;
import :query_context;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `incorrect`

```
            if (input_data_block->column_count() != GetOutputTypes()->size()) {
                UnrecoverableError(fmt::format("input_data_block colum...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `index`

```
import :meta_info;
import :block_index;
import :mlas_matrix_multiply;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_fusion.impl;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_fusion.impl;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :value;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `input`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `input_blocks`

```
    size_t fragment_idx = 0;
    for (const auto &[fragment_id, input_blocks] : input_data_blocks) {
        size_t base_rank = 1;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `input_complete_`

```
bool PhysicalFusion::ExecuteFirstOp(QueryContext *query_context, FusionOperatorState *fusion_operator_state) const {
    if (!fusion_operator_state->i...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `input_data_block`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `input_data_block_id`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `input_data_blocks`

```
// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std:...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `input_data_blocks_`

```
    if (fusion_method_ == FusionMethod::kRRF || fusion_method_ == FusionMethod::kWeightedSum) {
        ExecuteRRFWeighted(fusion_operator_state->inpu...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `insert`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `int`

```
import match_tensor_expr;
import internal_types;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `internal_types`

```
import match_tensor_expr;
import internal_types;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `invalid`

```
    if (fusion_expr_->match_tensor_expr_->search_method_ == MatchTensorSearchMethod::kInvalid) {
        const auto error_info = "Fusion MatchTensor m...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `is_min_heap`

```
                    auto *phy_read_cache = static_cast<PhysicalReadCache *>(child_op);
                    min_heaps[i] = phy_read_cache->is_min_heap(...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `item`

```
                std::stringstream ss(weight_str);
                std::string item;
                while (std::getline(ss, item, ',')) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `knn_expr`

```
import logical_type;
import knn_expr;
import match_tensor_expr;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `LoadMeta`

```
                               std::shared_ptr<FusionExpression> fusion_expr,
                               std::shared_ptr<std::vector<LoadMeta>> lo...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `LogicalType`

```
        output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>(prev_output_types);
        (*output_types_)[output_types_->size() - ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `left`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::unique_ptr<PhysicalOperator> left,
  ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `left_`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `lhs`

```
    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, cons...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `load_meta`

```
import :fusion_expression;
import :load_meta;
import :default_values;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `load_metas`

```
                               std::shared_ptr<FusionExpression> fusion_expr,
                               std::shared_ptr<std::vector<LoadMeta>> lo...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `logger`

```
import :value;
import :logger;
import :buffer_manager;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import knn_expr;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `long`

```
        if (auto it = fusion_expr_->options_->options_.find("window_size"); it != fusion_expr_->options_->options_.end()) {
            long l = std::...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## M

### `MakeFloat`

```
        // 4.2 add hidden columns: score, row_id
        Value v = Value::MakeFloat(doc.fusion_score_);
        output_data_block->column_vectors[colu...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `MakeUniquePtr`

```
    // 4 generate output data blocks
    std::unique_ptr<DataBlock> output_data_block = DataBlock::MakeUniquePtr();
    output_data_block->Init(*GetOu...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `MatchTensor`

```
        } else if (to_lower_method == "match_tensor") {
            fusion_method_ = FusionMethod::kMatchTensor;
        } else {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `MatchTensorRerankDoc`

```
    BufferManager *buffer_mgr = query_context->storage()->buffer_manager();
    std::vector<MatchTensorRerankDoc> rerank_docs;
    // 1. prepare query...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `MatchTensorSearchMethod`

```
    // validate match_method
    if (fusion_expr_->match_tensor_expr_->search_method_ == MatchTensorSearchMethod::kInvalid) {
        const auto error...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `make_shared`

```
        const std::vector<std::string> &prev_output_names = *prev_output_names_ptr;
        output_names_ = std::make_shared<std::vector<std::string>>...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `map`

```
// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std:...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `mask_`

```
    std::vector<float> child_scores_;
    std::vector<bool> mask_;
};
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `match_method`

```
    }
    // validate match_method
    if (fusion_expr_->match_tensor_expr_->search_method_ == MatchTensorSearchMethod::kInvalid) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `match_tensor`

```
import :mlas_matrix_multiply;
import :physical_match_tensor_scan;
import :physical_knn_scan;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `match_tensor_expr`

```
import knn_expr;
import match_tensor_expr;
import internal_types;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `match_tensor_expr_`

```
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    const ColumnID column_id = fusion_expr_->match_tensor_expr_->column_expr_->b...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `meta_info`

```
import :buffer_manager;
import :meta_info;
import :block_index;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `method`

```
    {
        std::string &method = fusion_expr_->method_;
        std::string to_lower_method;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `method_`

```
    {
        std::string &method = fusion_expr_->method_;
        std::string to_lower_method;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `min_heaps`

```
    } else {
        std::vector<bool> min_heaps(num_children, false);
        for (size_t i = 0; i < num_children; i++) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `mismatch`

```
    if (fusion_expr_->match_tensor_expr_->tensor_basic_embedding_dimension_ != column_embedding_info->Dimension()) {
        UnrecoverableError("Dimen...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :block_index;
import :mlas_matrix_multiply;
import :physical_match_tensor_scan;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `move`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kFusion, std::move(left...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## N

### `Normalize`

```
                    continue;
                // Normalize the child score in R to [0, 1]
                double normalized_score = std::atan(doc.chil...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `NotSupport`

```
                                                column_data_type->ToString());
            RecoverableError(Status::NotSupport(error_info));
         ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `noexcept`

```
    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, cons...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `normalized_score`

```
                // Normalize the child score in R to [0, 1]
                double normalized_score = std::atan(doc.child_scores_[i]) / std::numbers::...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `nullptr`

```
    std::vector<float> weights;
    if (fusion_expr_->options_.get() != nullptr) {
        if (auto it = fusion_expr_->options_->options_.find("window...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `num_children`

```
                                        std::vector<std::unique_ptr<DataBlock>> &output_data_block_array) const {
    size_t num_children = 2 + other_...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `num_weights`

```
    if (fusion_method_ == FusionMethod::kWeightedSum) {
        size_t num_weights = weights.size();
        if (num_weights < num_children) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `numbers`

```
                // Normalize the child score in R to [0, 1]
                double normalized_score = std::atan(doc.child_scores_[i]) / std::numbers::...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalFusion::Execute(QueryContext *query_context, OperatorState *operator_state) {
    if (operator_state->prev_op_state_ != nullptr) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `operator`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `option`

```
    std::vector<float> weights;
    if (fusion_expr_->options_.get() != nullptr) {
        if (auto it = fusion_expr_->options_->options_.find("window...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `options`

```
    std::vector<float> weights;
    if (fusion_expr_->options_.get() != nullptr) {
        if (auto it = fusion_expr_->options_->options_.find("window...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `options_`

```
    std::vector<float> weights;
    if (fusion_expr_->options_.get() != nullptr) {
        if (auto it = fusion_expr_->options_->options_.find("window...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `order`

```
    // 1. prepare query target rows
    for (std::unordered_set<u64> row_id_set; const auto &[input_data_block_id, input_blocks] : input_data_blocks) ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `other_children`

```
                               std::unique_ptr<PhysicalOperator> right,
                               std::vector<std::unique_ptr<PhysicalOperator>> ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `other_children_`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kFusion, std::move(left...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `output`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `output_data_block`

```
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std::vector<std::unique_ptr<DataBlock>>> &input_data_blocks,
                             ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `output_data_block_array`

```
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std::vector<std::unique_ptr<DataBlock>>> &input_data_blocks,
                             ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `output_names_`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `output_types_`

```
    {
        const auto prev_output_types_ptr = left_->GetOutputTypes();
        const std::vector<std::shared_ptr<DataType>> &prev_output_types = *p...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## P

### `PhysicalFusion`

```

PhysicalFusion::PhysicalFusion(const u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `PhysicalKnnScan`

```
                case PhysicalOperatorType::kKnnScan: {
                    PhysicalKnnScan *phy_knn_scan = static_cast<PhysicalKnnScan *>(child_op);
 ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `PhysicalMergeKnn`

```
                case PhysicalOperatorType::kMergeKnn: {
                    PhysicalMergeKnn *phy_merge_knn = static_cast<PhysicalMergeKnn *>(child_op...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `PhysicalOperator`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::unique_ptr<PhysicalOperator> left,
  ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalOperator(PhysicalOperatorType::kFusion, std::move(left...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `PhysicalReadCache`

```
                case PhysicalOperatorType::kReadCache: {
                    auto *phy_read_cache = static_cast<PhysicalReadCache *>(child_op);
      ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Prepare`

```
    std::map<RowID, size_t> rescore_map; // row_id to index of rescore_vec_
    // 1 Prepare rescore_vec
    size_t fragment_idx = 0;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `phy_knn_scan`

```
                case PhysicalOperatorType::kKnnScan: {
                    PhysicalKnnScan *phy_knn_scan = static_cast<PhysicalKnnScan *>(child_op);
 ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `phy_merge_knn`

```
                case PhysicalOperatorType::kMergeKnn: {
                    PhysicalMergeKnn *phy_merge_knn = static_cast<PhysicalMergeKnn *>(child_op...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `phy_read_cache`

```
                case PhysicalOperatorType::kReadCache: {
                    auto *phy_read_cache = static_cast<PhysicalReadCache *>(child_op);
      ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `physical_fusion`

```

module infinity_core:physical_fusion.impl;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `physical_knn_scan`

```
import :physical_match_tensor_scan;
import :physical_knn_scan;
import :physical_merge_knn;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `physical_match_tensor_scan`

```
import :mlas_matrix_multiply;
import :physical_match_tensor_scan;
import :physical_knn_scan;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `physical_merge_knn`

```
import :physical_knn_scan;
import :physical_merge_knn;
import :physical_read_cache;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `physical_read_cache`

```
import :physical_merge_knn;
import :physical_read_cache;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `prepare`

```
    }
    // prepare topn
    u32 topn = DEFAULT_MATCH_TENSOR_OPTION_TOP_N;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `prev`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `prev_op_state_`

```
bool PhysicalFusion::Execute(QueryContext *query_context, OperatorState *operator_state) {
    if (operator_state->prev_op_state_ != nullptr) {
      ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `prev_output_names`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `prev_output_names_ptr`

```
    {
        const auto prev_output_names_ptr = left_->GetOutputNames();
        const std::vector<std::string> &prev_output_names = *prev_output_nam...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `prev_output_types`

```
    {
        const auto prev_output_types_ptr = left_->GetOutputTypes();
        const std::vector<std::shared_ptr<DataType>> &prev_output_types = *p...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `prev_output_types_ptr`

```
    {
        const auto prev_output_types_ptr = left_->GetOutputTypes();
        const std::vector<std::shared_ptr<DataType>> &prev_output_types = *p...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `previous`

```
    if (!operator_state->prev_op_state_->Complete()) {
        UnrecoverableError("Fusion with previous fusion op, but prev_op_state_ is not complete....
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `push_back`

```
                    double value = std::stod(item);
                    weights.push_back(value);
                }
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalFusion::Init(QueryContext *query_context) {
    {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `query`

```
import :physical_fusion;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `query_context`

```
import :physical_fusion;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                                                column_data_type->ToString());
            RecoverableError(Status::NotSupport(error_info));
         ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Refers`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `RowID`

```
struct DocScore {
    RowID row_id_;
    u64 from_input_data_block_id_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rank`

```
    size_t num_children = 2 + other_children_.size();
    size_t rank_constant = 60;
    size_t topn = DEFAULT_FUSION_OPTION_TOP_N;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rank_constant`

```
    size_t num_children = 2 + other_children_.size();
    size_t rank_constant = 60;
    size_t topn = DEFAULT_FUSION_OPTION_TOP_N;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `reference`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `reinterpret_cast`

```
            auto &row_id_column = *input_data_block->column_vectors[input_data_block->column_count() - 1];
            auto row_ids = reinterpret_cast...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rerank_docs`

```
    BufferManager *buffer_mgr = query_context->storage()->buffer_manager();
    std::vector<MatchTensorRerankDoc> rerank_docs;
    // 1. prepare query...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rescore_map`

```
    std::vector<DocScore> rescore_vec;
    std::map<RowID, size_t> rescore_map; // row_id to index of rescore_vec_
    // 1 Prepare rescore_vec
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rescore_vec`

```

    std::vector<DocScore> rescore_vec;
    std::map<RowID, size_t> rescore_map; // row_id to index of rescore_vec_
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rescore_vec_`

```
    std::vector<DocScore> rescore_vec;
    std::map<RowID, size_t> rescore_map; // row_id to index of rescore_vec_
    // 1 Prepare rescore_vec
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `resize`

```
                    doc.from_row_idx_ = i;
                    doc.child_scores_.resize(num_children, 0.0f);
                    doc.mask_.resize(num_...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `return`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `reverse`

```

    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, con...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rhs`

```
    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, cons...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_count`

```
            auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
            size_t row_n = input_data_block->row_count();
            auto...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_id`

```
struct DocScore {
    RowID row_id_;
    u64 from_input_data_block_id_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_id_`

```
struct DocScore {
    RowID row_id_;
    u64 from_input_data_block_id_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_id_column`

```
            }
            auto &row_id_column = *input_data_block->column_vectors[input_data_block->column_count() - 1];
            auto row_ids = re...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_id_set`

```
    // 1. prepare query target rows
    for (std::unordered_set<u64> row_id_set; const auto &[input_data_block_id, input_blocks] : input_data_blocks) ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_ids`

```
            auto &row_id_column = *input_data_block->column_vectors[input_data_block->column_count() - 1];
            auto row_ids = reinterpret_cast...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_idx`

```
    u32 from_block_idx_;
    u32 from_row_idx_;
    float fusion_score_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_n`

```
            auto row_ids = reinterpret_cast<RowID *>(row_id_column.data());
            size_t row_n = input_data_block->row_count();
            auto...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_score_column`

```
            size_t row_n = input_data_block->row_count();
            auto &row_score_column = *input_data_block->column_vectors[input_data_block->col...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `row_scores`

```
            auto &row_score_column = *input_data_block->column_vectors[input_data_block->column_count() - 2];
            auto row_scores = reinterpre...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rows`

```
    std::vector<MatchTensorRerankDoc> rerank_docs;
    // 1. prepare query target rows
    for (std::unordered_set<u64> row_id_set; const auto &[input...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `rrf`

```

// Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html
void PhysicalFusion::ExecuteRRFWeighted(const std::map<u64, std...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `SetComplete`

```
        fusion_operator_state->input_data_blocks_.clear();
        fusion_operator_state->SetComplete();
        return true;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Status`

```
                                                column_data_type->ToString());
            RecoverableError(Status::NotSupport(error_info));
         ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `score`

```
    u32 from_row_idx_;
    float fusion_score_;
    std::vector<float> child_scores_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `score_`

```
    u32 from_row_idx_;
    float fusion_score_;
    std::vector<float> child_scores_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `search_method_`

```
    // validate match_method
    if (fusion_expr_->match_tensor_expr_->search_method_ == MatchTensorSearchMethod::kInvalid) {
        const auto error...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `second`

```
        if (auto it = fusion_expr_->options_->options_.find("window_size"); it != fusion_expr_->options_->options_.end()) {
            long l = std::...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `shared_ptr`

```
PhysicalFusion::PhysicalFusion(const u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                            ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `size`

```
        output_names_ = std::make_shared<std::vector<std::string>>(prev_output_names);
        (*output_names_)[output_names_->size() - 2] = COLUMN_NA...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `size_t`

```
                                        std::vector<std::unique_ptr<DataBlock>> &output_data_block_array) const {
    size_t num_children = 2 + other_...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `skip`

```
                if (row_id_set.contains(doc_id.ToUint64())) {
                    // skip duplicate target
                    continue;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `sort`

```

    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, con...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `stable_sort`

```
    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, cons...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `static_cast`

```
                case PhysicalOperatorType::kKnnScan: {
                    PhysicalKnnScan *phy_knn_scan = static_cast<PhysicalKnnScan *>(child_op);
 ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `status`

```
import :operator_state;
import :status;
import :data_block;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `stod`

```
                while (std::getline(ss, item, ',')) {
                    double value = std::stod(item);
                    weights.push_back(value)...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `stoi`

```
        if (auto topn_it = options.find("topn"); topn_it != options.end()) {
            if (const int topn_int = std::stoi(topn_it->second); topn_int...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `storage`

```
    }
    BufferManager *buffer_mgr = query_context->storage()->buffer_manager();
    std::vector<MatchTensorRerankDoc> rerank_docs;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `string`

```
    {
        std::string &method = fusion_expr_->method_;
        std::string to_lower_method;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `stringstream`

```
                const std::string &weight_str = it->second;
                std::stringstream ss(weight_str);
                std::string item;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `strtol`

```
        if (auto it = fusion_expr_->options_->options_.find("window_size"); it != fusion_expr_->options_->options_.end()) {
            long l = std::...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `struct`

```

struct DocScore {
    RowID row_id_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `switch`

```
            auto child_type = child_op->operator_type();
            switch (child_type) {
                case PhysicalOperatorType::kKnnScan: {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## T

### `TableInfo`

```
    const BlockIndex *block_index = base_table_ref_->block_index_.get();
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    con...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Tensor`

```
        } else if (to_lower_method == "match_tensor") {
            fusion_method_ = FusionMethod::kMatchTensor;
        } else {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `TensorArray`

```
        case LogicalType::kTensor:
        case LogicalType::kTensorArray: {
            break;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ToString`

```
                                                fusion_expr_->match_tensor_expr_->column_expr_->column_name(),
                                       ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `ToUint64`

```
                const RowID doc_id = row_ids[i];
                if (row_id_set.contains(doc_id.ToUint64())) {
                    // skip duplicate t...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `table_info`

```
    const BlockIndex *block_index = base_table_ref_->block_index_.get();
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    con...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `table_info_`

```
    const BlockIndex *block_index = base_table_ref_->block_index_.get();
    const TableInfo *table_info = base_table_ref_->table_info_.get();
    con...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `target`

```
    std::vector<MatchTensorRerankDoc> rerank_docs;
    // 1. prepare query target rows
    for (std::unordered_set<u64> row_id_set; const auto &[input...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `tensor`

```
import :mlas_matrix_multiply;
import :physical_match_tensor_scan;
import :physical_knn_scan;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `tensor_basic_embedding_dimension_`

```
    const EmbeddingInfo *column_embedding_info = static_cast<const EmbeddingInfo *>(column_data_type->type_info().get());
    if (fusion_expr_->match_...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `their`

```

    // 3 sort docs in reverse per their fusion_score
    std::stable_sort(std::begin(rescore_vec), std::end(rescore_vec), [](const DocScore &lhs, con...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `to_lower_method`

```
        std::string &method = fusion_expr_->method_;
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::ba...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `tolower`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `topn`

```
    size_t rank_constant = 60;
    size_t topn = DEFAULT_FUSION_OPTION_TOP_N;
    std::vector<float> weights;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `topn_int`

```
        if (auto topn_it = options.find("topn"); topn_it != options.end()) {
            if (const int topn_int = std::stoi(topn_it->second); topn_int...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `topn_it`

```
        const auto &options = fusion_expr_->options_->options_;
        if (auto topn_it = options.find("topn"); topn_it != options.end()) {
         ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `transform`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `true`

```
                assert(fragment_idx < num_children);
                doc.mask_[fragment_idx] = true;
                if (fusion_method_ == FusionMetho...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `type_info`

```
    }
    const EmbeddingInfo *column_embedding_info = static_cast<const EmbeddingInfo *>(column_data_type->type_info().get());
    if (fusion_expr_->...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (output_names_->size() != output_types_->size()) {
        UnrecoverableError(fmt::format("output_names_ size {} is not equal to output_types_ ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `u32`

```
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
    u32 from_row_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `u64`

```
    RowID row_id_;
    u64 from_input_data_block_id_;
    u32 from_block_idx_;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `unique_ptr`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::unique_ptr<PhysicalOperator> left,
  ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `unordered_set`

```
    // 1. prepare query target rows
    for (std::unordered_set<u64> row_id_set; const auto &[input_data_block_id, input_blocks] : input_data_blocks) ...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `unsigned`

```
        std::string to_lower_method;
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { r...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## V

### `Value`

```
        // 4.2 add hidden columns: score, row_id
        Value v = Value::MakeFloat(doc.fusion_score_);
        output_data_block->column_vectors[colu...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `validate`

```
    }
    // validate match_method
    if (fusion_expr_->match_tensor_expr_->search_method_ == MatchTensorSearchMethod::kInvalid) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `value`

```
import :load_meta;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `void`

```

void PhysicalFusion::Init(QueryContext *query_context) {
    {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `weight_str`

```
            if (auto it = fusion_expr_->options_->options_.find("weights"); it != fusion_expr_->options_->options_.end()) {
                const std:...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `weighted_sum`

```
        std::transform(method.begin(), method.end(), std::back_inserter(to_lower_method), [](unsigned char c) { return std::tolower(c); });
        if...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `weights`

```
    size_t topn = DEFAULT_FUSION_OPTION_TOP_N;
    std::vector<float> weights;
    if (fusion_expr_->options_.get() != nullptr) {
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `while`

```
                std::string item;
                while (std::getline(ss, item, ',')) {
                    double value = std::stod(item);
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `window_size`

```
    if (fusion_expr_->options_.get() != nullptr) {
        if (auto it = fusion_expr_->options_->options_.find("window_size"); it != fusion_expr_->opt...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_fusion_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
