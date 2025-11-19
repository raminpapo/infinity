# Keywords Index: physical_planner_impl.cpp

**Source:** `src/executor/physical_planner_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Aggregate`

```
        // SELECT
        case LogicalNodeType::kAggregate: {
            result = BuildAggregate(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Alter`

```
        }
        case LogicalNodeType::kAlter: {
            result = BuildAlter(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `AlterStatementType`

```
    switch (logical_alter->type_) {
        case AlterStatementType::kRenameTable: {
            auto *logical_rename_table = static_cast<LogicalRenam...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `add_row_id_`

```
                                               logical_operator->load_metas(),
                                               logical_table_scan->add_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `aggregate_index`

```
                                                               logical_aggregate->aggregates_,
                                                       ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `aggregate_index_`

```
                                                               logical_aggregate->aggregates_,
                                                       ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `aggregates`

```
                                                               logical_aggregate->groupby_index_,
                                                    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `aggregates_`

```
                                                               logical_aggregate->groupby_index_,
                                                    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `all_columns_in_table_`

```
                                                            logical_update->update_columns_,
                                                         ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `alter_statement`

```
import explain_statement;
import alter_statement;

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `auto`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCreateIndex(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto logical_cre...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildAggregate`

```
        case LogicalNodeType::kAggregate: {
            result = BuildAggregate(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildAlter`

```
        case LogicalNodeType::kAlter: {
            result = BuildAlter(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCheck`

```
        case LogicalNodeType::kCheck: {
            result = BuildCheck(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCommand`

```
        case LogicalNodeType::kCommand: {
            result = BuildCommand(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCompact`

```
        case LogicalNodeType::kCompact: {
            result = BuildCompact(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCreateCollection`

```
        case LogicalNodeType::kCreateCollection: {
            result = BuildCreateCollection(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCreateDatabase`

```
        case LogicalNodeType::kCreateSchema: {
            result = BuildCreateDatabase(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCreateIndex`

```
        case LogicalNodeType::kCreateIndex: {
            result = BuildCreateIndex(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCreateTable`

```
        case LogicalNodeType::kCreateTable: {
            result = BuildCreateTable(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCreateView`

```
        case LogicalNodeType::kCreateView: {
            result = BuildCreateView(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildCrossProduct`

```
        case LogicalNodeType::kCrossProduct: {
            result = BuildCrossProduct(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildDelete`

```
        case LogicalNodeType::kDelete: {
            result = BuildDelete(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildDropCollection`

```
        case LogicalNodeType::kDropCollection: {
            result = BuildDropCollection(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildDropIndex`

```
        case LogicalNodeType::kDropIndex: {
            result = BuildDropIndex(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildDropSchema`

```
        case LogicalNodeType::kDropSchema: {
            result = BuildDropSchema(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildDropTable`

```
        case LogicalNodeType::kDropTable: {
            result = BuildDropTable(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildDropView`

```
        case LogicalNodeType::kDropView: {
            result = BuildDropView(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildDummyScan`

```
        case LogicalNodeType::kDummyScan: {
            result = BuildDummyScan(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildExcept`

```
        case LogicalNodeType::kExcept: {
            result = BuildExcept(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildExplain`

```
        case LogicalNodeType::kExplain: {
            result = BuildExplain(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildExport`

```
        case LogicalNodeType::kExport: {
            result = BuildExport(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildFilter`

```
        case LogicalNodeType::kFilter: {
            result = BuildFilter(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildFlush`

```
        case LogicalNodeType::kFlush: {
            result = BuildFlush(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildFusion`

```
        case LogicalNodeType::kFusion: {
            result = BuildFusion(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildImport`

```
        case LogicalNodeType::kImport: {
            result = BuildImport(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildIndexScan`

```
        case LogicalNodeType::kIndexScan: {
            result = BuildIndexScan(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildInsert`

```
        case LogicalNodeType::kInsert: {
            result = BuildInsert(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildIntersect`

```
        case LogicalNodeType::kIntersect: {
            result = BuildIntersect(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildJoin`

```
        case LogicalNodeType::kJoin: {
            result = BuildJoin(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildKnn`

```
        case LogicalNodeType::kKnnScan: {
            result = BuildKnn(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildLimit`

```
        case LogicalNodeType::kLimit: {
            result = BuildLimit(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildMatch`

```
        case LogicalNodeType::kMatch: {
            result = BuildMatch(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildMatchSparseScan`

```
        case LogicalNodeType::kMatchSparseScan: {
            result = BuildMatchSparseScan(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildMatchTensorScan`

```
        case LogicalNodeType::kMatchTensorScan: {
            result = BuildMatchTensorScan(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildOptimize`

```
        case LogicalNodeType::kOptimize: {
            result = BuildOptimize(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildPhysicalOperator`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildPreparedPlan`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPreparedPlan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    return std::ma...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildProjection`

```
        case LogicalNodeType::kProjection: {
            result = BuildProjection(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildReadCache`

```
        case LogicalNodeType::kReadCache: {
            result = BuildReadCache(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildShow`

```
        case LogicalNodeType::kShow: {
            result = BuildShow(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildSort`

```
        case LogicalNodeType::kSort: {
            result = BuildSort(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildTableScan`

```
        case LogicalNodeType::kTableScan: {
            result = BuildTableScan(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildTop`

```
        case LogicalNodeType::kTop: {
            result = BuildTop(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildUnion`

```
        case LogicalNodeType::kUnion: {
            result = BuildUnion(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildUnnest`

```
        case LogicalNodeType::kUnnest: {
            result = BuildUnnest(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildUnnestAggregate`

```
        case LogicalNodeType::kUnnestAggregate: {
            result = BuildUnnestAggregate(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildUpdate`

```
        case LogicalNodeType::kUpdate: {
            result = BuildUpdate(logical_operator);
            break;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `BuildViewScan`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildViewScan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    Status status = St...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `base_table_ref`

```
    auto logical_create_index = static_pointer_cast<LogicalCreateIndex>(logical_operator);
    std::shared_ptr<std::string> schema_name = logical_crea...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `base_table_ref_`

```
        return std::make_unique<PhysicalMergeAggregate>(query_context_ptr_->GetNextNodeID(),
                                                        l...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `begin_threshold_`

```
                                           std::move(logical_match->query_tree_),
                                           logical_match->begin_thre...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `big_int`

```
    if (logical_limit->offset_expression_.get() != nullptr) {
        offset = (static_pointer_cast<ValueExpression>(logical_limit->offset_expression_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `block_id`

```
                                          logical_show->segment_id(),
                                          logical_show->block_id(),
            ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `block_index`

```
import :load_meta;
import :block_index;
import :logger;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `bm25_params_`

```
                                           logical_match->ft_similarity_,
                                           logical_match->bm25_params_,
    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `bool`

```

    bool parallel = false;
    if (index_def_ptr->index_type_ == IndexType::kHnsw) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `break`

```
            result = BuildCreateTable(logical_operator);
            break;
        }
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `build`

```
    if (input_logical_node.get() != nullptr) {
        // INSERT SELECT case: build the child operator (SELECT)
        input_physical_operator = Buil...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Check`

```
        }
        case LogicalNodeType::kCheck: {
            result = BuildCheck(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `CheckColumn`

```
                                                  logical_operator->load_metas());
    match_tensor_scan_op->CheckColumn();
    match_tensor_scan_op->...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Compact`

```
        }
        case LogicalNodeType::kCompact: {
            result = BuildCompact(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Cross`

```
        }
        case LogicalNodeType::kCrossProduct: {
            result = BuildCrossProduct(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `cache_content_`

```
                                               logical_read_cache->base_table_ref_,
                                               logical_read_cache-...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `cache_result`

```
                                           logical_operator->load_metas(),
                                           true /*cache_result*/);
}
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `case`

```
        // DDL
        case LogicalNodeType::kCreateTable: {
            result = BuildCreateTable(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `check_type`

```
    return std::make_unique<PhysicalCheck>(logical_check->node_id(),
                                           logical_check->check_type(),
         ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `child`

```

    // Check if this is INSERT SELECT (has a child) or INSERT VALUES (no child)
    auto input_logical_node = logical_operator->left_node();
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `child_limit_op`

```
    } else {
        auto child_limit_op = std::make_unique<PhysicalLimit>(logical_operator->node_id(),
                                              ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `child_phy`

```
    for (size_t i = 0; i < num_other_children; i++) {
        std::unique_ptr<PhysicalOperator> child_phy = BuildPhysicalOperator(logical_fusion->othe...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `child_top_op`

```
        // need MergeTop
        auto child_top_op = std::make_unique<PhysicalTop>(logical_operator_top->node_id(),
                                  ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `chunk_id`

```
                                          logical_show->block_id(),
                                          logical_show->chunk_id(),
              ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `collection_name`

```
    return std::make_unique<PhysicalCreateCollection>(logical_create_collection->schema_name(),
                                                      ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `column_defs_`

```
            return std::make_unique<PhysicalAddColumns>(logical_add_columns->table_info_,
                                                        logi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `column_id`

```
                                            logical_export->row_limit(),
                                            logical_export->column_idx_array(...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `column_idx_array`

```
                                            logical_export->row_limit(),
                                            logical_export->column_idx_array(...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `column_map_`

```
                                               logical_read_cache->cache_content_,
                                               logical_read_cache->...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `column_names_`

```
            return std::make_unique<PhysicalDropColumns>(logical_drop_columns->table_info_,
                                                         l...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `command_info`

```
    auto *logical_command = (LogicalCommand *)(logical_operator.get());
    auto command_info = logical_command->command_info();
    return std::make_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `command_statement`

```
import create_index_info;
import command_statement;
import explain_statement;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `comment`

```
                                                  logical_create_schema->conflict_type(),
                                                  logical_cr...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `common_query_filter_`

```
                                           logical_match->top_n_,
                                           logical_match->common_query_filter_,
    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `compact_type_`

```
                                             logical_compact->base_table_ref_,
                                             logical_compact->compact_t...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `conditions_`

```
                                                    logical_join->join_type_,
                                                    logical_join->condit...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `conflict_type`

```
                                                 logical_create_table->GetOutputTypes(),
                                                 logical_crea...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `const`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `const_cast`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildAlter(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto *logical_alter = ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `create_index_info`

```

import create_index_info;
import command_statement;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `create_view_info`

```
                                                logical_create_view->types_ptr(),
                                                logical_create_view-...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## D

### `DDL`

```
    switch (logical_operator->operator_type()) {
        // DDL
        case LogicalNodeType::kCreateTable: {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `DML`

```

        // DML
        case LogicalNodeType::kInsert: {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `db_name_`

```
    auto logical_create_index = static_pointer_cast<LogicalCreateIndex>(logical_operator);
    std::shared_ptr<std::string> schema_name = logical_crea...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `delete`

```
import :physical_cross_product;
import :physical_delete;
import :physical_drop_collection;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `delimiter`

```
                                            logical_import->header(),
                                            logical_import->delimiter(),
       ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `dynamic_pointer_cast`

```

    std::shared_ptr<LogicalInsert> logical_insert_ptr = dynamic_pointer_cast<LogicalInsert>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## E

### `Explain`

```
        }
        case LogicalNodeType::kExplain: {
            result = BuildExplain(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `ExplainPhysicalPlan`

```
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std::vector<std::shared_ptr<std::string>>>();
    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `ExplainType`

```
    switch (logical_explain->explain_type()) {
        case ExplainType::kAst:
        case ExplainType::kUnOpt:
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `early_term_algo_`

```
                                           logical_match->begin_threshold_,
                                           logical_match->early_term_algo_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `else`

```
        return physical_agg_op;
    } else {
        return std::make_unique<PhysicalMergeAggregate>(query_context_ptr_->GetNextNodeID(),
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `explain`

```
import :physical_except;
import :physical_explain;
import :physical_export;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `explain_node`

```

    std::unique_ptr<PhysicalExplain> explain_node{nullptr};
    switch (logical_explain->explain_type()) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `explain_physical_plan`

```
import :match_sparse_expression;
import :explain_physical_plan;
import :status;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `explain_statement`

```
import command_statement;
import explain_statement;
import alter_statement;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `explain_type`

```
    std::unique_ptr<PhysicalExplain> explain_node{nullptr};
    switch (logical_explain->explain_type()) {
        case ExplainType::kAst:
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `expression`

```
import :value;
import :value_expression;
import :match_tensor_expression;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `expression_list`

```
                                            std::move(input_physical_operator),
                                            logical_unnest->expression...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `expressions_`

```
                                          std::move(input_physical_operator),
                                          logical_sort->expressions_,
  ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## F

### `FileType`

```
                                            logical_import->delimiter(),
                                            logical_import->FileType(),
     ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `false`

```

    bool parallel = false;
    if (index_def_ptr->index_type_ == IndexType::kHnsw) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `fast_rough_filter_evaluator_`

```
                                               logical_table_scan->base_table_ref_,
                                               std::move(logical_t...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `file_path`

```
                                            logical_import->table_info(),
                                            logical_import->file_path(),
   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `filter`

```
import :physical_export;
import :physical_filter;
import :physical_flush;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `final_result_columns_`

```
                                                            logical_update->all_columns_in_table_,
                                                   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `flush_type`

```
    LogicalFlush *logical_flush = (LogicalFlush *)(logical_operator.get());
    return std::make_unique<PhysicalFlush>(logical_flush->flush_type(), lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `from`

```
                                             merge_limit,
                                             merge_offset, // start from offset
            ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `ft_similarity_`

```
                                           logical_match->score_threshold_,
                                           logical_match->ft_similarity_,
...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `function_name`

```
                                          logical_show->transaction_id(),
                                          logical_show->function_name(),
   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `fusion_expr_`

```
                                            std::move(other_children),
                                            logical_fusion->fusion_expr_,
     ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## G

### `GetNextNodeID`

```
    } else {
        return std::make_unique<PhysicalMergeAggregate>(query_context_ptr_->GetNextNodeID(),
                                            ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `GetOutputNames`

```
                                                 logical_create_table->table_definitions(),
                                                 logical_c...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `GetOutputTypes`

```
                                                 logical_create_table->GetOutputNames(),
                                                 logical_crea...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `GetValue`

```
    if (logical_limit->offset_expression_.get() != nullptr) {
        offset = (static_pointer_cast<ValueExpression>(logical_limit->offset_expression_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `get`

```

    if (input_logical_node.get() != nullptr) {
        // INSERT SELECT case: build the child operator (SELECT)
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `group_by_index`

```
                                                     logical_unnest_aggregate->groups(),
                                                     logical_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `groupby_index_`

```
                                                               logical_aggregate->groups_,
                                                           ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `groups`

```
                                                               std::move(input_physical_operator),
                                                   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `groups_`

```
                                                               std::move(input_physical_operator),
                                                   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## H

### `has`

```
import :physical_optimize;
import :physical_hash;
import :physical_hash_join;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `have`

```
    if (logical_operator->right_node().get() != nullptr) {
        UnrecoverableError("Logical delete node shouldn't have right child.");
    }
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `header`

```
                                            logical_import->file_path(),
                                            logical_import->header(),
       ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `highlight_columns_`

```
                                             logical_operator->load_metas(),
                                             std::move(logical_project->h...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## I

### `INSERT`

```

    // Check if this is INSERT SELECT (has a child) or INSERT VALUES (no child)
    auto input_logical_node = logical_operator->left_node();
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `IndexType`

```
    bool parallel = false;
    if (index_def_ptr->index_type_ == IndexType::kHnsw) {
        parallel = true;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Init`

```
    //    }
    // Initialize the physical plan node
    result->Init(query_context_ptr_);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Initialize`

```
    //    }
    // Initialize the physical plan node
    result->Init(query_context_ptr_);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Invalid`

```
        }
        case ExplainType::kInvalid: {
            UnrecoverableError("Invalid explain type");
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `i64`

```

    i64 offset = 0;
    if (logical_limit->offset_expression_.get() != nullptr) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `import`

```

import :physical_planner;
import :physical_operator;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_def_ptr`

```
    std::shared_ptr<std::string> table_name = logical_create_index->base_table_ref()->table_info_->table_name_;
    const auto &index_def_ptr = logica...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_definition`

```
    std::shared_ptr<std::string> table_name = logical_create_index->base_table_ref()->table_info_->table_name_;
    const auto &index_def_ptr = logica...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_filter_`

```
                                               logical_index_scan->base_table_ref_,
                                               logical_index_scan-...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_filter_evaluator_`

```
                                               logical_index_scan->index_filter_,
                                               std::move(logical_ind...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_name`

```
                                               logical_drop_index->table_name(),
                                               logical_drop_index->in...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_name_`

```
            return std::make_unique<PhysicalAlterIndex>(logical_alter_index->table_info_,
                                                        logi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_options_`

```
                                                  logical_match_tensor->knn_threshold_,
                                                  logical_matc...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_reader_`

```
                                           logical_match->match_expr_,
                                           logical_match->index_reader_,
      ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `index_type_`

```
    bool parallel = false;
    if (index_def_ptr->index_type_ == IndexType::kHnsw) {
        parallel = true;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_planner.impl;

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_planner.impl;

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :load_meta;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `input`

```
    // Check if this is INSERT SELECT (has a child) or INSERT VALUES (no child)
    auto input_logical_node = logical_operator->left_node();
    std::...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `input_logical_node`

```
    // Check if this is INSERT SELECT (has a child) or INSERT VALUES (no child)
    auto input_logical_node = logical_operator->left_node();
    std::...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `input_physical_operator`

```
    auto input_logical_node = logical_operator->left_node();
    std::unique_ptr<PhysicalOperator> input_physical_operator = nullptr;

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `is_min_heap_`

```
                                               logical_read_cache->load_metas(),
                                               logical_read_cache->is...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `isn`

```
        default: {
            RecoverableError(Status::NotSupport("Alter statement isn't supported."));
        }
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## J

### `Join`

```
        }
        case LogicalNodeType::kJoin: {
            result = BuildJoin(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `join_type_`

```
    return std::make_unique<PhysicalNestedLoopJoin>(logical_operator->node_id(),
                                                    logical_join->joi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `knn_expression`

```
                                                                                     logical_knn_scan->base_table_ref_,
                              ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `knn_scan_op`

```
    auto *logical_knn_scan = (LogicalKnnScan *)(logical_operator.get());
    std::unique_ptr<PhysicalKnnScan> knn_scan_op = std::make_unique<PhysicalK...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `knn_table_index_`

```
                                                                                     logical_knn_scan->GetOutputTypes(),
                             ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `knn_threshold_`

```
                                                  logical_match_tensor->topn_,
                                                  logical_match_tensor-...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Limit`

```
        }
        case LogicalNodeType::kLimit: {
            result = BuildLimit(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LoadMeta`

```
                                                        logical_aggregate->GetOutputTypes(),
                                                        s...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Logical`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalAddColumns`

```
        case AlterStatementType::kAddColumns: {
            auto *logical_add_columns = static_cast<LogicalAddColumns *>(logical_alter);
            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalAggregate`

```
    }
    std::shared_ptr<LogicalAggregate> logical_aggregate = static_pointer_cast<LogicalAggregate>(logical_operator);
    std::unique_ptr<PhysicalO...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalAlter`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildAlter(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto *logical_alter = ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalAlterIndex`

```
        case AlterStatementType::kAlterIndex: {
            auto *logical_alter_index = static_cast<LogicalAlterIndex *>(logical_alter);
            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCheck`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCheck(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Logica...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCommand`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCommand(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto *logical_comman...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCompact`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCompact(const std::shared_ptr<LogicalNode> &logical_operator) const {
    const auto *logical_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCreateCollection`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCreateCollection(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCreateIndex`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCreateIndex(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto logical_cre...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCreateSchema`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCreateDatabase(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_p...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCreateTable`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCreateTable(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCreateView`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildCreateView(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<L...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalCrossProduct`

```

    std::shared_ptr<LogicalCrossProduct> logical_cross_product = static_pointer_cast<LogicalCrossProduct>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDelete`

```
    }
    std::shared_ptr<LogicalDelete> logical_delete = dynamic_pointer_cast<LogicalDelete>(logical_operator);
    auto input_logical_node = logical...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDropCollection`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildDropCollection(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_p...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDropColumns`

```
        case AlterStatementType::kDropColumns: {
            auto *logical_drop_columns = static_cast<LogicalDropColumns *>(logical_alter);
          ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDropIndex`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildDropIndex(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDropSchema`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildDropSchema(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<L...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDropTable`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildDropTable(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDropView`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildDropView(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Log...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalDummyScan`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildDummyScan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalExplain`

```

    std::shared_ptr<LogicalExplain> logical_explain = static_pointer_cast<LogicalExplain>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalExport`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildExport(const std::shared_ptr<LogicalNode> &logical_operator) const {
    LogicalExport *logica...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalFilter`

```

    std::shared_ptr<LogicalFilter> logical_filter = static_pointer_cast<LogicalFilter>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalFlush`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildFlush(const std::shared_ptr<LogicalNode> &logical_operator) const {
    LogicalFlush *logical_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalFusion`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildFusion(const std::shared_ptr<LogicalNode> &logical_operator) const {
    const auto logical_fu...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalImport`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildImport(const std::shared_ptr<LogicalNode> &logical_operator) const {
    LogicalImport *logica...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalIndexScan`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildIndexScan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalInsert`

```

    std::shared_ptr<LogicalInsert> logical_insert_ptr = dynamic_pointer_cast<LogicalInsert>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalJoin`

```

    std::shared_ptr<LogicalJoin> logical_join = static_pointer_cast<LogicalJoin>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalKnnScan`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildKnn(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto *logical_knn_scan =...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalLimit`

```

    std::shared_ptr<LogicalLimit> logical_limit = static_pointer_cast<LogicalLimit>(logical_operator);
    std::unique_ptr<PhysicalOperator> input_ph...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalMatch`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildMatch(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Logica...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalMatchSparseScan`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildMatchSparseScan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    const auto l...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalMatchTensorScan`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildMatchTensorScan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    const auto l...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalNode`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalNodeType`

```
        // DDL
        case LogicalNodeType::kCreateTable: {
            result = BuildCreateTable(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalOptimize`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildOptimize(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Log...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalProject`

```
    }
    std::shared_ptr<LogicalProject> logical_project = static_pointer_cast<LogicalProject>(logical_operator);
    std::unique_ptr<PhysicalOperato...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalReadCache`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildReadCache(const std::shared_ptr<LogicalNode> &logical_operator) const {
    const auto *logica...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalRenameTable`

```
        case AlterStatementType::kRenameTable: {
            auto *logical_rename_table = static_cast<LogicalRenameTable *>(logical_alter);
          ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalShow`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildShow(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Logical...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalSort`

```

    std::shared_ptr<LogicalSort> logical_sort = static_pointer_cast<LogicalSort>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalTableScan`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildTableScan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    std::shared_ptr<Lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalTop`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildTop(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto logical_operator_to...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalUnnest`

```

    auto *logical_unnest = static_cast<LogicalUnnest *>(logical_operator.get());
    return std::make_unique<PhysicalUnnest>(logical_unnest->node_id(...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalUnnestAggregate`

```

    auto *logical_unnest_aggregate = static_cast<LogicalUnnestAggregate *>(logical_operator.get());
    return std::make_unique<PhysicalUnnestAggrega...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `LogicalUpdate`

```
    }
    std::shared_ptr<LogicalUpdate> logical_update = dynamic_pointer_cast<LogicalUpdate>(logical_operator);
    auto input_logical_node = logical...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `large`

```
    if (merge_offset >= std::numeric_limits<u32>::max()) {
        Status status = Status::SyntaxError("Offset is too large");
        RecoverableErro...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `left`

```
    // Check if this is INSERT SELECT (has a child) or INSERT VALUES (no child)
    auto input_logical_node = logical_operator->left_node();
    std::...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `left_logical_node`

```
    std::vector<std::unique_ptr<PhysicalOperator>> other_children;
    if (const auto &left_logical_node = logical_operator->left_node(); left_logical...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `left_node`

```
    // Check if this is INSERT SELECT (has a child) or INSERT VALUES (no child)
    auto input_logical_node = logical_operator->left_node();
    std::...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `left_phy`

```

    std::unique_ptr<PhysicalOperator> left_physical_operator{};
    std::unique_ptr<PhysicalOperator> right_physical_operator{};
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `left_physical_operator`

```

    std::unique_ptr<PhysicalOperator> left_physical_operator{};
    std::unique_ptr<PhysicalOperator> right_physical_operator{};
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `limit_expression_`

```
                                               std::move(input_physical_operator),
                                               logical_limit->limit...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `load_meta`

```
import :infinity_exception;
import :load_meta;
import :block_index;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `load_metas`

```
                                                 logical_operator->node_id(),
                                                 logical_operator->load_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logger`

```
import :block_index;
import :logger;

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical`

```
import :physical_check;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_add_columns`

```
        case AlterStatementType::kAddColumns: {
            auto *logical_add_columns = static_cast<LogicalAddColumns *>(logical_alter);
            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_aggregate`

```
import :logical_knn_scan;
import :logical_aggregate;
import :logical_sort;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_alter`

```
import :logical_node_type;
import :logical_alter;
import :logical_create_schema;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_alter_index`

```
        case AlterStatementType::kAlterIndex: {
            auto *logical_alter_index = static_cast<LogicalAlterIndex *>(logical_alter);
            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_check`

```
import :logical_unnest_aggregate;
import :logical_check;
import :value;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_command`

```
import :logical_drop_index;
import :logical_command;
import :logical_compact;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_compact`

```
import :logical_command;
import :logical_compact;
import :logical_match;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_create_collection`

```
import :logical_create_table;
import :logical_create_collection;
import :logical_create_index;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_create_index`

```
import :logical_create_collection;
import :logical_create_index;
import :logical_drop_schema;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_create_schema`

```
import :logical_alter;
import :logical_create_schema;
import :logical_create_view;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_create_table`

```
import :logical_create_view;
import :logical_create_table;
import :logical_create_collection;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_create_view`

```
import :logical_create_schema;
import :logical_create_view;
import :logical_create_table;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_cross_product`

```
import :logical_top;
import :logical_cross_product;
import :logical_join;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_delete`

```
import :logical_insert;
import :logical_delete;
import :logical_update;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_drop_collection`

```
import :logical_drop_table;
import :logical_drop_collection;
import :logical_drop_view;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_drop_columns`

```
        case AlterStatementType::kDropColumns: {
            auto *logical_drop_columns = static_cast<LogicalDropColumns *>(logical_alter);
          ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_drop_index`

```
import :logical_explain;
import :logical_drop_index;
import :logical_command;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_drop_schema`

```
import :logical_create_index;
import :logical_drop_schema;
import :logical_drop_table;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_drop_table`

```
import :logical_drop_schema;
import :logical_drop_table;
import :logical_drop_collection;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_drop_view`

```
import :logical_drop_collection;
import :logical_drop_view;
import :logical_flush;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_dummy_scan`

```
import :logical_import;
import :logical_dummy_scan;
import :logical_explain;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_explain`

```
import :logical_dummy_scan;
import :logical_explain;
import :logical_drop_index;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_export`

```
import :logical_show;
import :logical_export;
import :logical_import;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_filter`

```
import :logical_project;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_flush`

```
import :logical_drop_view;
import :logical_flush;
import :logical_optimize;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_match_sparse_scan;
import :logical_fusion;
import :logical_read_cache;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_import`

```
import :logical_export;
import :logical_import;
import :logical_dummy_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_insert`

```
import :logical_optimize;
import :logical_insert;
import :logical_delete;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_insert_ptr`

```

    std::shared_ptr<LogicalInsert> logical_insert_ptr = dynamic_pointer_cast<LogicalInsert>(logical_operator);

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_join`

```
import :logical_cross_product;
import :logical_join;
import :logical_show;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_index_scan;
import :logical_knn_scan;
import :logical_aggregate;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_limit`

```
import :logical_sort;
import :logical_limit;
import :logical_top;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_match`

```
import :logical_compact;
import :logical_match;
import :logical_match_tensor_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_match_sparse`

```
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
import :logical_fusion;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_match_sparse_scan`

```
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
import :logical_fusion;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_match_tensor`

```
import :logical_match;
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_match;
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_node`

```
import :physical_check;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :logical_alter;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_operator`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_operator_top`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildTop(const std::shared_ptr<LogicalNode> &logical_operator) const {
    auto logical_operator_to...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_optimize`

```
import :logical_flush;
import :logical_optimize;
import :logical_insert;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_project`

```
import :logical_update;
import :logical_project;
import :logical_filter;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_read_cache`

```
import :logical_fusion;
import :logical_read_cache;
import :logical_unnest;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_rename_table`

```
        case AlterStatementType::kRenameTable: {
            auto *logical_rename_table = static_cast<LogicalRenameTable *>(logical_alter);
          ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_show`

```
import :logical_join;
import :logical_show;
import :logical_export;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_sort`

```
import :logical_aggregate;
import :logical_sort;
import :logical_limit;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_top`

```
import :logical_limit;
import :logical_top;
import :logical_cross_product;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_unnest`

```
import :logical_read_cache;
import :logical_unnest;
import :logical_unnest_aggregate;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_unnest_aggregate`

```
import :logical_unnest;
import :logical_unnest_aggregate;
import :logical_check;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `logical_update`

```
import :logical_delete;
import :logical_update;
import :logical_project;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## M

### `MatchSparseExpression`

```
                                                  logical_match_sparse->base_table_ref_,
                                                  std::static...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `MatchTensorExpression`

```
                                                  logical_match_tensor->base_table_ref_,
                                                  std::static...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `MergeTop`

```
    } else {
        // need MergeTop
        auto child_top_op = std::make_unique<PhysicalTop>(logical_operator_top->node_id(),
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `make_shared`

```
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            result = std::make_s...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `make_unique`

```
    std::shared_ptr<LogicalCreateTable> logical_create_table = static_pointer_cast<LogicalCreateTable>(logical_operator);
    return std::make_unique<...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `match_expr_`

```
                                           logical_match->base_table_ref_,
                                           logical_match->match_expr_,
    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `match_sparse_expression`

```
import :match_tensor_expression;
import :match_sparse_expression;
import :explain_physical_plan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `match_sparse_scan_op`

```
    const auto logical_match_sparse = std::static_pointer_cast<LogicalMatchSparseScan>(logical_operator);
    auto match_sparse_scan_op =
        std:...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `match_tensor_expression`

```
import :value_expression;
import :match_tensor_expression;
import :match_sparse_expression;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `match_tensor_scan_op`

```
    const auto logical_match_tensor = static_pointer_cast<LogicalMatchTensorScan>(logical_operator);
    auto match_tensor_scan_op =
        std::make...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `max`

```
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            result = std::make_s...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `max_node_id`

```

    //    if(logical_operator->node_id() > query_context_ptr_->max_node_id()) {
    //        query_context_ptr_->set_max_node_id(logical_operator->n...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `merge_limit`

```
import :physical_merge_knn;
import :physical_merge_limit;
import :physical_aggregate;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `merge_match_sparse_op`

```
    }
    auto merge_match_sparse_op =
        std::make_unique<PhysicalMergeMatchSparse>(query_context_ptr_->GetNextNodeID(),
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `merge_offset`

```
    auto input_physical_operator = BuildPhysicalOperator(input_logical_node);
    i64 merge_offset{};
    i64 merge_limit = (static_pointer_cast<Value...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `minimum_should_match_option_`

```
                                           logical_match->common_query_filter_,
                                           std::move(logical_match->mi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_planner.impl;

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `move`

```
                                            logical_insert_ptr->value_list(),
                                            std::move(input_physical_ope...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## N

### `NotSupport`

```
        default: {
            RecoverableError(Status::NotSupport("Alter statement isn't supported."));
        }
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `names_ptr`

```
    return std::make_unique<PhysicalCreateView>(logical_operator->node_id(),
                                                logical_create_view->name...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `need`

```
    } else {
        // need MergeTop
        auto child_top_op = std::make_unique<PhysicalTop>(logical_operator_top->node_id(),
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `new_table_name_`

```
            return std::make_unique<PhysicalRenameTable>(logical_rename_table->table_info_,
                                                         s...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `node`

```
import :physical_check;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `node_id`

```

    //    if(logical_operator->node_id() > query_context_ptr_->max_node_id()) {
    //        query_context_ptr_->set_max_node_id(logical_operator->n...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `nullptr`

```

    std::unique_ptr<PhysicalOperator> result{nullptr};
    switch (logical_operator->operator_type()) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `num_other_children`

```
    }
    size_t num_other_children = logical_fusion->other_children_.size();
    for (size_t i = 0; i < num_other_children; i++) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `numeric_limits`

```
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            result = std::make_s...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## O

### `Offset`

```
    if (merge_offset >= std::numeric_limits<u32>::max()) {
        Status status = Status::SyntaxError("Offset is too large");
        RecoverableErro...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `object_name`

```
                                          logical_show->schema_name(),
                                          logical_show->object_name(),
        ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `offset`

```
                                            logical_export->FileType(),
                                            logical_export->offset(),
        ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `offset_expression_`

```
    i64 offset = 0;
    if (logical_limit->offset_expression_.get() != nullptr) {
        offset = (static_pointer_cast<ValueExpression>(logical_limit...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `only`

```
    if (input_physical_operator->TaskletCount() <= 1) {
        // only Top
        return std::make_unique<PhysicalTop>(logical_operator_top->node_id...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `operator`

```
import :physical_planner;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :physical_aggregate;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `opt_params_`

```
                                                        logical_alter_index->index_name_,
                                                        std:...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `order_by_types_`

```
                                          logical_sort->expressions_,
                                          logical_sort->order_by_types_,
       ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `origin_type_`

```
    return std::make_unique<PhysicalReadCache>(logical_read_cache->node_id(),
                                               logical_read_cache->origi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `original_filter_`

```
                                                          std::static_pointer_cast<MatchTensorExpression>(logical_match_tensor->query_expression_),
  ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `other_children`

```
    std::unique_ptr<PhysicalOperator> left_phy = nullptr, right_phy = nullptr;
    std::vector<std::unique_ptr<PhysicalOperator>> other_children;
    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `other_children_`

```
    }
    size_t num_other_children = logical_fusion->other_children_.size();
    for (size_t i = 0; i < num_other_children; i++) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## P

### `PhysicalAddColumns`

```
            auto *logical_add_columns = static_cast<LogicalAddColumns *>(logical_alter);
            return std::make_unique<PhysicalAddColumns>(logic...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalAggregate`

```

    auto physical_agg_op = std::make_unique<PhysicalAggregate>(logical_aggregate->node_id(),
                                                        ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalAlterIndex`

```
            auto *logical_alter_index = static_cast<LogicalAlterIndex *>(logical_alter);
            return std::make_unique<PhysicalAlterIndex>(logic...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCheck`

```
    std::shared_ptr<LogicalCheck> logical_check = static_pointer_cast<LogicalCheck>(logical_operator);
    return std::make_unique<PhysicalCheck>(logi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCommand`

```
    auto command_info = logical_command->command_info();
    return std::make_unique<PhysicalCommand>(logical_command->node_id(),
                    ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCompact`

```
    }
    return std::make_unique<PhysicalCompact>(logical_compact->node_id(),
                                             logical_compact->base_tabl...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCreateCollection`

```
    std::shared_ptr<LogicalCreateCollection> logical_create_collection = static_pointer_cast<LogicalCreateCollection>(logical_operator);
    return st...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCreateIndexPrepare`

```

    return std::make_unique<PhysicalCreateIndexPrepare>(logical_create_index->node_id(),
                                                        logi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCreateSchema`

```
    std::shared_ptr<LogicalCreateSchema> logical_create_schema = static_pointer_cast<LogicalCreateSchema>(logical_operator);
    return std::make_uniq...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCreateTable`

```
    std::shared_ptr<LogicalCreateTable> logical_create_table = static_pointer_cast<LogicalCreateTable>(logical_operator);
    return std::make_unique<...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCreateView`

```
    std::shared_ptr<LogicalCreateView> logical_create_view = static_pointer_cast<LogicalCreateView>(logical_operator);
    return std::make_unique<Phy...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalCrossProduct`

```

    return std::make_unique<PhysicalCrossProduct>(logical_operator->node_id(),
                                                  std::move(left_physi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDelete`

```
    auto input_physical_operator = BuildPhysicalOperator(input_logical_node);
    auto physical_delete = std::make_unique<PhysicalDelete>(logical_oper...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDropCollection`

```
    std::shared_ptr<LogicalDropCollection> logical_drop_collection = static_pointer_cast<LogicalDropCollection>(logical_operator);
    return std::mak...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDropColumns`

```
            auto *logical_drop_columns = static_cast<LogicalDropColumns *>(logical_alter);
            return std::make_unique<PhysicalDropColumns>(lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDropIndex`

```
    std::shared_ptr<LogicalDropIndex> logical_drop_index = static_pointer_cast<LogicalDropIndex>(logical_operator);
    return std::make_unique<Physic...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDropSchema`

```
    std::shared_ptr<LogicalDropSchema> logical_drop_schema = static_pointer_cast<LogicalDropSchema>(logical_operator);
    return std::make_unique<Phy...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDropTable`

```

    return std::make_unique<PhysicalDropTable>(logical_drop_table->schema_name(),
                                               logical_drop_table->...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDropView`

```
    std::shared_ptr<LogicalDropView> logical_drop_view = static_pointer_cast<LogicalDropView>(logical_operator);
    return std::make_unique<PhysicalD...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDummyOperator`

```
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            result = std::make_s...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalDummyScan`

```
    std::shared_ptr<LogicalDummyScan> logical_show = static_pointer_cast<LogicalDummyScan>(logical_operator);
    return std::make_unique<PhysicalDumm...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalExplain`

```

    std::unique_ptr<PhysicalExplain> explain_node{nullptr};
    switch (logical_explain->explain_type()) {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalExport`

```
    LogicalExport *logical_export = (LogicalExport *)(logical_operator.get());
    return std::make_unique<PhysicalExport>(logical_export->node_id(),
...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalFilter`

```

    return std::make_unique<PhysicalFilter>(logical_operator->node_id(),
                                            std::move(input_physical_operato...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalFlush`

```
    LogicalFlush *logical_flush = (LogicalFlush *)(logical_operator.get());
    return std::make_unique<PhysicalFlush>(logical_flush->flush_type(), lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalFusion`

```
    }
    return std::make_unique<PhysicalFusion>(logical_fusion->node_id(),
                                            logical_fusion->base_table_re...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalHashJoin`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildIntersect(const std::shared_ptr<LogicalNode> &logical_operator) const {
    return std::make_u...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalImport`

```
    LogicalImport *logical_import = (LogicalImport *)(logical_operator.get());
    return std::make_unique<PhysicalImport>(logical_operator->node_id()...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalIndexScan`

```
    std::shared_ptr<LogicalIndexScan> logical_index_scan = static_pointer_cast<LogicalIndexScan>(logical_operator);
    return std::make_unique<Physic...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalInsert`

```

    return std::make_unique<PhysicalInsert>(logical_operator->node_id(),
                                            logical_insert_ptr->table_info()...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalKnnScan`

```
    auto *logical_knn_scan = (LogicalKnnScan *)(logical_operator.get());
    std::unique_ptr<PhysicalKnnScan> knn_scan_op = std::make_unique<PhysicalK...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalLimit`

```
    if (input_physical_operator->TaskletCount() <= 1 or offset != 0) {
        return std::make_unique<PhysicalLimit>(logical_operator->node_id(),
   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMatch`

```
    std::shared_ptr<LogicalMatch> logical_match = static_pointer_cast<LogicalMatch>(logical_operator);
    return std::make_unique<PhysicalMatch>(logi...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMatchSparseScan`

```
    auto match_sparse_scan_op =
        std::make_unique<PhysicalMatchSparseScan>(logical_match_sparse->node_id(),
                                   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMatchTensorScan`

```
    auto match_tensor_scan_op =
        std::make_unique<PhysicalMatchTensorScan>(logical_match_tensor->node_id(),
                                   ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMergeAggregate`

```
    } else {
        return std::make_unique<PhysicalMergeAggregate>(query_context_ptr_->GetNextNodeID(),
                                            ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMergeKnn`

```
    } else {
        return std::make_unique<PhysicalMergeKnn>(query_context_ptr_->GetNextNodeID(),
                                                  ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMergeLimit`

```
                                                              logical_limit->total_hits_count_flag_);
        return std::make_unique<PhysicalMergeLim...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMergeMatchSparse`

```
    auto merge_match_sparse_op =
        std::make_unique<PhysicalMergeMatchSparse>(query_context_ptr_->GetNextNodeID(),
                             ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMergeMatchTensor`

```
    } else {
        return std::make_unique<PhysicalMergeMatchTensor>(query_context_ptr_->GetNextNodeID(),
                                          ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalMergeTop`

```
                                                          logical_operator_top->total_hits_count_flag_);
        return std::make_unique<PhysicalMerge...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalNestedLoopJoin`

```

    return std::make_unique<PhysicalNestedLoopJoin>(logical_operator->node_id(),
                                                    logical_join->jo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalOperator`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalOptimize`

```
    std::shared_ptr<LogicalOptimize> logical_optimize = static_pointer_cast<LogicalOptimize>(logical_operator);
    return std::make_unique<PhysicalOp...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalPlanner`

```

std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPhysicalOperator(const std::shared_ptr<LogicalNode> &logical_operator) const {

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalPreparedPlan`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildPreparedPlan(const std::shared_ptr<LogicalNode> &logical_operator) const {
    return std::mak...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalProject`

```
    }
    return std::make_unique<PhysicalProject>(logical_operator->node_id(),
                                             logical_project->table_in...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalReadCache`

```
    const auto *logical_read_cache = static_cast<LogicalReadCache *>(logical_operator.get());
    return std::make_unique<PhysicalReadCache>(logical_r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalRenameTable`

```
            auto *logical_rename_table = static_cast<LogicalRenameTable *>(logical_alter);
            return std::make_unique<PhysicalRenameTable>(lo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalShow`

```
    std::shared_ptr<LogicalShow> logical_show = static_pointer_cast<LogicalShow>(logical_operator);
    return std::make_unique<PhysicalShow>(logical_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalSort`

```

    return std::make_unique<PhysicalSort>(logical_operator->node_id(),
                                          std::move(input_physical_operator),
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalTableScan`

```
    std::shared_ptr<LogicalTableScan> logical_table_scan = static_pointer_cast<LogicalTableScan>(logical_operator);
    return std::make_unique<Physic...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalTop`

```
        // only Top
        return std::make_unique<PhysicalTop>(logical_operator_top->node_id(),
                                             std::mo...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalUnionAll`

```
std::unique_ptr<PhysicalOperator> PhysicalPlanner::BuildUnion(const std::shared_ptr<LogicalNode> &logical_operator) const {
    return std::make_uniqu...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalUnnest`

```
    auto *logical_unnest = static_cast<LogicalUnnest *>(logical_operator.get());
    return std::make_unique<PhysicalUnnest>(logical_unnest->node_id()...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalUnnestAggregate`

```
    auto *logical_unnest_aggregate = static_cast<LogicalUnnestAggregate *>(logical_operator.get());
    return std::make_unique<PhysicalUnnestAggregat...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PhysicalUpdate`

```
    auto input_physical_operator = BuildPhysicalOperator(input_logical_node);
    auto physical_update = std::make_unique<PhysicalUpdate>(logical_oper...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `PlanWithIndex`

```
    match_tensor_scan_op->CheckColumn();
    match_tensor_scan_op->PlanWithIndex(query_context_ptr_);
    if (match_tensor_scan_op->TaskletCount() <= ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `parallel`

```
import :physical_merge_aggregate;
import :physical_merge_parallel_aggregate;
import :physical_merge_sort;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical`

```

module infinity_core:physical_planner.impl;

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_agg_op`

```

    auto physical_agg_op = std::make_unique<PhysicalAggregate>(logical_aggregate->node_id(),
                                                        ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_aggregate`

```
import :physical_operator_type;
import :physical_aggregate;
import :physical_alter;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_alter`

```
import :physical_aggregate;
import :physical_alter;
import :physical_create_collection;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_check`

```
import :physical_unnest_aggregate;
import :physical_check;
import :logical_node;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_command`

```
import :physical_drop_index;
import :physical_command;
import :physical_compact;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_compact`

```
import :physical_command;
import :physical_compact;
import :physical_match;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_create_collection`

```
import :physical_alter;
import :physical_create_collection;
import :physical_create_schema;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_create_index_prepare`

```
import :physical_fusion;
import :physical_create_index_prepare;
import :physical_read_cache;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_create_schema`

```
import :physical_create_collection;
import :physical_create_schema;
import :physical_create_table;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_create_table`

```
import :physical_create_schema;
import :physical_create_table;
import :physical_create_view;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_create_view`

```
import :physical_create_table;
import :physical_create_view;
import :physical_cross_product;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_cross_product`

```
import :physical_create_view;
import :physical_cross_product;
import :physical_delete;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_delete`

```
import :physical_cross_product;
import :physical_delete;
import :physical_drop_collection;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_drop_collection`

```
import :physical_delete;
import :physical_drop_collection;
import :physical_drop_schema;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_drop_index`

```
import :physical_update;
import :physical_drop_index;
import :physical_command;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_drop_schema`

```
import :physical_drop_collection;
import :physical_drop_schema;
import :physical_drop_table;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_drop_table`

```
import :physical_drop_schema;
import :physical_drop_table;
import :physical_drop_view;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_drop_view`

```
import :physical_drop_table;
import :physical_drop_view;
import :physical_dummy_operator;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_dummy_operator`

```
import :physical_drop_view;
import :physical_dummy_operator;
import :physical_dummy_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_dummy_scan`

```
import :physical_dummy_operator;
import :physical_dummy_scan;
import :physical_except;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_except`

```
import :physical_dummy_scan;
import :physical_except;
import :physical_explain;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_explain`

```
import :physical_except;
import :physical_explain;
import :physical_export;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_export`

```
import :physical_explain;
import :physical_export;
import :physical_filter;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_filter`

```
import :physical_export;
import :physical_filter;
import :physical_flush;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_flush`

```
import :physical_filter;
import :physical_flush;
import :physical_optimize;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_fusion`

```
import :physical_match_sparse_scan;
import :physical_fusion;
import :physical_create_index_prepare;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_hash`

```
import :physical_optimize;
import :physical_hash;
import :physical_hash_join;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_hash_join`

```
import :physical_hash;
import :physical_hash_join;
import :physical_index_join;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_import`

```
import :physical_index_join;
import :physical_import;
import :physical_index_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_index_join`

```
import :physical_hash_join;
import :physical_index_join;
import :physical_import;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_index_scan`

```
import :physical_import;
import :physical_index_scan;
import :physical_insert;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_insert`

```
import :physical_index_scan;
import :physical_insert;
import :physical_intersect;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_intersect`

```
import :physical_insert;
import :physical_intersect;
import :physical_knn_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_knn_scan`

```
import :physical_intersect;
import :physical_knn_scan;
import :physical_limit;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_limit`

```
import :physical_knn_scan;
import :physical_limit;
import :physical_merge_hash;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_match`

```
import :physical_compact;
import :physical_match;
import :physical_match_tensor_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_match_sparse_scan`

```
import :physical_match_tensor_scan;
import :physical_match_sparse_scan;
import :physical_fusion;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_match_tensor_scan`

```
import :physical_match;
import :physical_match_tensor_scan;
import :physical_match_sparse_scan;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_aggregate`

```
import :physical_aggregate;
import :physical_merge_aggregate;
import :physical_merge_parallel_aggregate;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_hash`

```
import :physical_limit;
import :physical_merge_hash;
import :physical_merge_knn;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_knn`

```
import :physical_merge_hash;
import :physical_merge_knn;
import :physical_merge_limit;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_limit`

```
import :physical_merge_knn;
import :physical_merge_limit;
import :physical_aggregate;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_match_sparse`

```
import :physical_merge_match_tensor;
import :physical_merge_match_sparse;
import :physical_merge_match_sparse;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_match_tensor`

```
import :physical_merge_top;
import :physical_merge_match_tensor;
import :physical_merge_match_sparse;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_parallel_aggregate`

```
import :physical_merge_aggregate;
import :physical_merge_parallel_aggregate;
import :physical_merge_sort;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_sort`

```
import :physical_merge_parallel_aggregate;
import :physical_merge_sort;
import :physical_merge_top;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_merge_top`

```
import :physical_merge_sort;
import :physical_merge_top;
import :physical_merge_match_tensor;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_nested_loop_join`

```
import :physical_merge_match_sparse;
import :physical_nested_loop_join;
import :physical_parallel_aggregate;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `physical_operator`

```
import :physical_planner;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        default: {
            RecoverableError(Status::NotSupport("Alter statement isn't supported."));
        }
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## S

### `SELECT`

```

        // SELECT
        case LogicalNodeType::kAggregate: {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Scan`

```

        // Scan
        case LogicalNodeType::kShow: {
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `SetCacheResult`

```
    if (match_tensor_scan_op->TaskletCount() <= 1) {
        match_tensor_scan_op->SetCacheResult(true);
        return match_tensor_scan_op;
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Sort`

```
        }
        case LogicalNodeType::kSort: {
            result = BuildSort(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Status`

```
        default: {
            RecoverableError(Status::NotSupport("Alter statement isn't supported."));
        }
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `SyntaxError`

```
    if (merge_offset < 0 or merge_limit <= merge_offset) {
        Status status = Status::SyntaxError("Limit <= 0 or offset < 0");
        Recoverabl...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## T

### `TableIndex`

```
                                           logical_match->bm25_params_,
                                           logical_match->TableIndex(),
      ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `TaskletCount`

```

    size_t tasklet_count = input_physical_operator->TaskletCount();

```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `TextArray`

```
                                                             logical_explain->explain_type(),
                                                        ...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Top`

```
        }
        case LogicalNodeType::kTop: {
            result = BuildTop(logical_operator);
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## U

### `Unknown`

```
        default: {
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError(fmt::format("Unknown logical node type: {}", logical_operator->name()));
            //            r...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## V

### `VALUES`

```

    // Check if this is INSERT SELECT (has a child) or INSERT VALUES (no child)
    auto input_logical_node = logical_operator->left_node();
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `ValueExpression`

```
    if (logical_limit->offset_expression_.get() != nullptr) {
        offset = (static_pointer_cast<ValueExpression>(logical_limit->offset_expression_...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_planner_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
