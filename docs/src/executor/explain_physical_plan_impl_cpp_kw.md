# Keywords Index: explain_physical_plan_impl.cpp

**Source:** `src/executor/explain_physical_plan_impl.cpp`
**Total Keywords:** 500

---


## A

### `AGGREGATE`

```
        if (intent_size != 0) {
            agg_header = std::string(intent_size - 2, ' ') + "-> AGGREGATE ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ALLOCATION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW MEMORY ALLOCATION ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Aggregate`

```
    switch (op->operator_type()) {
        case PhysicalOperatorType::kAggregate: {
            Explain((PhysicalAggregate *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `AggregateTableIndex`

```
        std::string aggregate_table_index =
            std::string(intent_size, ' ') + " - aggregate table index: #" + std::to_string(aggregate_node-...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `actual_row_count`

```
            output_columns_str +=
                " - output columns: [id, status, dir, size, block_count, row_capacity, row_count, actual_row_count, ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `agg_header`

```
    {
        std::string agg_header;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `aggregate`

```
import :physical_knn_scan;
import :physical_aggregate;
import :physical_sort;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `aggregate_expression_str`

```
    {
        std::string aggregate_expression_str = std::string(intent_size, ' ') + " - aggregate: [";
        if (aggregates_count != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `aggregate_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalAggregate *aggregate_node,
                                  std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `aggregate_table_index`

```
    {
        std::string aggregate_table_index =
            std::string(intent_size, ' ') + " - aggregate table index: #" + std::to_string(aggregate...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `aggregates`

```
    size_t groups_count = aggregate_node->groups_.size();
    size_t aggregates_count = aggregate_node->aggregates_.size();
    if (groups_count == 0 ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `aggregates_`

```
    size_t groups_count = aggregate_node->groups_.size();
    size_t aggregates_count = aggregate_node->aggregates_.size();
    if (groups_count == 0 ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `aggregates_count`

```
    size_t groups_count = aggregate_node->groups_.size();
    size_t aggregates_count = aggregate_node->aggregates_.size();
    if (groups_count == 0 ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `alias`

```

    // Table alias and name
    std::string table_name = std::string(intent_size, ' ') + " - table name: " + table_scan_node->table_alias() + "(";
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `any`

```
        if (order_by_count == 0) {
            UnrecoverableError("ORDER BY without any expression.");
        }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `arguments`

```
    // Embedding info
    std::string embedding_info = std::string(intent_size, ' ') + " - embedding info: " + knn_expr_raw->arguments().at(0)->Name()...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `auto`

```
    {
        auto &&db_name = create_node->base_table_ref_->db_name();
        std::string db_name_str = std::string(intent_size, ' ') + " - database...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `BLOCK`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW BLOCKS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `BLOCKS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW BLOCKS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `BUFFER`

```
            if (intent_size != 0) {
                show_str = std::string(intent_size - 2, ' ') + "-> SHOW BUFFER ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `BVECS`

```
        }
        case CopyFileType::kBVECS: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `BaseExpression`

```
                insert_str += ", ";
            const std::vector<std::shared_ptr<BaseExpression>> &value = insert_node->value_list()[idx];
          ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `BaseTableRef`

```

    const BaseTableRef *base_table_ref = read_cache_node->base_table_ref();
    // Table alias and name
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Both`

```
    if (groups_count == 0 && aggregates_count == 0) {
        UnrecoverableError("Both groups and aggregates are empty.");
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `back`

```
        create_header_str += "(" + std::to_string(create_node->node_id()) + ")";
        result->emplace_back(std::make_shared<std::string>(create_hea...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `base_expression`

```
import :infinity_exception;
import :base_expression;
import :knn_expression;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `base_table_ref`

```
import :logger;
import :base_table_ref;
import :meta_info;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `base_table_ref_`

```
    {
        auto &&db_name = create_node->base_table_ref_->db_name();
        std::string db_name_str = std::string(intent_size, ' ') + " - database...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `begin`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [txn, begin, commit,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `block_count`

```
            std::string output_columns_str =
                std::string(intent_size, ' ') + " - output columns: [schema, table, type, column_count, r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `block_size`

```
            std::string output_columns_str =
                std::string(intent_size, ' ') + " - output columns: [schema, table, type, column_count, r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `bool`

```
                                  std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result,
                                  bool is_recurs...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `break`

```
            Explain((PhysicalAggregate *)op, result, intent_size);
            break;
        }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `buffered_type`

```

            std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [path, status, size, buffered_type, type]";
        ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `builder`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [record_no, parser, ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## C

### `CACHE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CACHES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CACHES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CACHES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CATALOG`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CATALOG ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CHECK`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CHECKPOINTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CHECKPOINT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CHECKPOINTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CHECKPOINTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CHECKPOINTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CHUNK`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW INDEX CHUNKS";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CHUNKS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW INDEX CHUNKS";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CLEAN`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CLEANS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CLEANS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CLEANS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `COLLECTION`

```
        if (intent_size != 0) {
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE COLLECTION ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `COLUMN`

```
            if (intent_size != 0) {
                show_str = std::string(intent_size - 2, ' ') + "-> SHOW COLUMN ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `COMPACT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW COMPACT ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CONFIG`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CONFIGS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CONFIGS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CONFIGS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CREATE`

```
        if (intent_size != 0) {
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE SCHEMA ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CROSS`

```
        if (intent_size != 0) {
            cross_product_header = std::string(intent_size - 2, ' ') + "-> CROSS PRODUCT ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CSR`

```
        }
        case CopyFileType::kCSR: {
            auto file_type = std::make_shared<std::string>(std::string(intent_size, ' ') + " - type: CSR"...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CSV`

```
    switch (import_node->FileType()) {
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CheckStmtType`

```
    switch (check_node->check_type()) {
        case CheckStmtType::kSystem: {
            std::string check_str;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Collection`

```
        }
        case PhysicalOperatorType::kCreateCollection: {
            Explain((PhysicalCreateCollection *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Column`

```

    // Column definition
    {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ColumnDef`

```
        }
        const std::vector<std::shared_ptr<ColumnDef>> &columns = create_node->table_definition()->columns();

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CommonQueryFilter`

```
    // filter expression
    if (const CommonQueryFilter *filter = match_node->common_query_filter(); filter) {
        {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Conditions`

```

    // Conditions
    {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Conflict`

```

    // Conflict type
    {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ConflictTypeToStr`

```
    {
        std::string conflict_type_str = std::string(intent_size, ' ') + " - conflict type: " + ConflictTypeToStr(create_node->conflict_type());
...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `CopyFileType`

```
    switch (import_node->FileType()) {
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `cache`

```
import :physical_operator_type;
import :physical_read_cache;
import :physical_unnest;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `cache_type`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [cache_type, number,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `case`

```
    switch (op->operator_type()) {
        case PhysicalOperatorType::kAggregate: {
            Explain((PhysicalAggregate *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `check`

```
import :physical_unnest_aggregate;
import :physical_check;
import :explain_logical_plan;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `check_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalCheck *check_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<std:...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `check_statement`

```
import show_statement;
import check_statement;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `check_str`

```
        case CheckStmtType::kSystem: {
            std::string check_str;
            if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `check_type`

```
                                  i64 intent_size) {
    switch (check_node->check_type()) {
        case CheckStmtType::kSystem: {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `checkpoint_row_count`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [id, path, size, row...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `checkpoint_ts`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [id, path, size, row...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `child`

```
    if (knn_scan_node->left() != nullptr) {
        UnrecoverableError("Knn scan node have children nodes.");
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `children`

```
    if (knn_scan_node->left() != nullptr) {
        UnrecoverableError("Knn scan node have children nodes.");
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `chunks`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [txn, begin, commit,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `col`

```
import :physical_create_index_prepare;
import :physical_create_collection;
import :physical_drop_schema;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `collection`

```
import :physical_create_index_prepare;
import :physical_create_collection;
import :physical_drop_schema;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `collection_name`

```
    {
        std::string collection_name_str = std::string(intent_size, ' ') + " - collection name: " + *create_node->collection_name();
        resu...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `collection_name_str`

```
    {
        std::string collection_name_str = std::string(intent_size, ' ') + " - collection name: " + *create_node->collection_name();
        resu...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `collections`

```
        case ShowStmtType::kCollections: {
            UnrecoverableError("Show collections are not supported now");
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `column`

```
import extra_ddl_info;
import column_def;
import statement_common;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `column_count`

```
    {
        size_t column_count = create_node->table_definition()->column_count();
        if (column_count == 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import statement_common;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `column_name`

```

            std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [column_name, column_type, constraint]";
           ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `column_names`

```
            std::string output_columns_str =
                std::string(intent_size, ' ') + " - output columns: [index_name, method_type, column_name...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `column_type`

```

            std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [column_name, column_type, constraint]";
           ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `columns`

```
    {
        std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [OK]";
        result->emplace_back(std::make_share...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `columns_str`

```
    {
        std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [OK]";
        result->emplace_back(std::make_share...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `command_type`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [commit_ts, transact...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `commit`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [commit_ts, transact...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `commit_ts`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [commit_ts, transact...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `common_query_filter`

```
import :knn_expression;
import :common_query_filter;
import :logger;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `common_query_filter_`

```
    // filter expression
    if (knn_scan_node->common_query_filter_ and knn_scan_node->common_query_filter_->original_filter_) {
        std::string ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `condition`

```
    std::string filter_str = std::string(intent_size, ' ') + " - filter: ";
    ExplainLogicalPlan::Explain(filter_node->condition().get(), filter_str...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `condition_str`

```
    {
        std::string condition_str = std::string(intent_size, ' ') + " - filters: [";

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `conditions`

```

        size_t conditions_count = join_node->conditions().size();
        if (conditions_count == 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `conditions_count`

```

        size_t conditions_count = join_node->conditions().size();
        if (conditions_count == 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `config_name`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [config_name, value,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `conflict`

```
    {
        std::string conflict_type_str = std::string(intent_size, ' ') + " - conflict type: " + ConflictTypeToStr(create_node->conflict_type());
...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `conflict_type`

```
    {
        std::string conflict_type_str = std::string(intent_size, ' ') + " - conflict type: " + ConflictTypeToStr(create_node->conflict_type());
...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `conflict_type_`

```
    {
        std::string conflict_type_str = std::string(intent_size, ' ') + " - conflict type: " + ConflictTypeToStr(create_node->conflict_type());
...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `conflict_type_str`

```
    {
        std::string conflict_type_str = std::string(intent_size, ' ') + " - conflict type: " + ConflictTypeToStr(create_node->conflict_type());
...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `const`

```

void ExplainPhysicalPlan::Explain(const PhysicalOperator *op,
                                  std::shared_ptr<std::vector<std::shared_ptr<std::stri...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `constraint`

```

            std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [column_name, column_type, constraint]";
           ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `count`

```
    {
        size_t column_count = create_node->table_definition()->column_count();
        if (column_count == 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `create_header_str`

```
    {
        std::string create_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `create_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalCreateSchema *create_node,
                                  std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `create_view_info`

```
    {
        std::string schema_name_str = std::string(intent_size, ' ') + " - database name: " + create_node->create_view_info()->schema_name_;
    ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `cross_product_header`

```
    {
        std::string cross_product_header;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `cross_product_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalCrossProduct *cross_product_node,
                                  std::shared_ptr<std::vector<std::...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## D

### `DATA`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASE ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `DATABASE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASE ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `DATABASES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `DELETE`

```
    if (intent_size != 0) {
        header = std::string(intent_size - 2, ' ') + "-> DELETE FROM ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `DROP`

```
        if (intent_size != 0) {
            drop_header_str = std::string(intent_size - 2, ' ') + "-> DROP SCHEMA ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `database`

```
    {
        std::string schema_name_str = std::string(intent_size, ' ') + " - database name: " + *create_node->schema_name();
        result->emplac...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `db_name`

```
    {
        auto &&db_name = create_node->base_table_ref_->db_name();
        std::string db_name_str = std::string(intent_size, ' ') + " - database...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `db_name_`

```
        auto &&db_name = create_node->base_table_ref_->db_name();
        std::string db_name_str = std::string(intent_size, ' ') + " - database name:...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `db_name_str`

```
        auto &&db_name = create_node->base_table_ref_->db_name();
        std::string db_name_str = std::string(intent_size, ' ') + " - database name:...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `decltype`

```
        auto limit = top_node->GetLimit();
        static_assert(std::is_same_v<decltype(limit), u32>);
        auto offset = top_node->GetOffset();
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Unexpected physical operator type");
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `definition`

```
    {
        std::string table_name_str = std::string(intent_size, ' ') + " - table name: " + *create_node->table_definition()->table_name();
       ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `delete_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalDelete *delete_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `deleted_size`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [file_name, referenc...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `delimiter`

```

            std::shared_ptr<std::string> delimiter =
                std::make_shared<std::string>(std::string(intent_size, ' ') + " - delimiter: " +...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `description`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [config_name, value,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `detail`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [type, name, commit_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `dimension`

```

    std::string embedding_dimension_str = std::string(intent_size + 2, ' ') + " - dimension: " + std::to_string(knn_expr_raw->dimension_);
    result...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `dimension_`

```

    std::string embedding_dimension_str = std::string(intent_size + 2, ' ') + " - dimension: " + std::to_string(knn_expr_raw->dimension_);
    result...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `dir`

```
            output_columns_str +=
                " - output columns: [id, status, dir, size, block_count, row_capacity, row_count, actual_row_count, ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `distance`

```

    std::string distance_type_str =
        std::string(intent_size + 2, ' ') + " - distance type: " + KnnExpr::KnnDistanceType2Str(knn_expr_raw->dis...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `distance_type_`

```

    std::string distance_type_str =
        std::string(intent_size + 2, ' ') + " - distance type: " + KnnExpr::KnnDistanceType2Str(knn_expr_raw->dis...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `distance_type_str`

```

    std::string distance_type_str =
        std::string(intent_size + 2, ' ') + " - distance type: " + KnnExpr::KnnDistanceType2Str(knn_expr_raw->dis...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `drop_header_str`

```
    {
        std::string drop_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `drop_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalDropSchema *drop_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## E

### `EXCEPT`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> EXCEPT ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `EXPORT`

```
        if (intent_size != 0) {
            export_header_str = std::string(intent_size - 2, ' ') + "-> EXPORT ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Embedding`

```
    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression_.get();
    // Embedding info
    std::string embedding_info = std::string(intent_size...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Embedding2String`

```
        std::string(intent_size + 2, ' ') + " - query embedding: " +
        EmbeddingT::Embedding2String(knn_expr_raw->query_embedding_, knn_expr_raw...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
    std::string embedding_type_str =
        std::string(intent_size + 2, ' ') + " - element type: " + EmbeddingT::EmbeddingDataType2String(knn_expr_r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `EmbeddingT`

```
    std::string embedding_type_str =
        std::string(intent_size + 2, ' ') + " - element type: " + EmbeddingT::EmbeddingDataType2String(knn_expr_r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Explain`

```

void ExplainPhysicalPlan::Explain(const PhysicalOperator *op,
                                  std::shared_ptr<std::vector<std::shared_ptr<std::stri...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ExplainLogicalPlan`

```
        for (size_t idx = 0; idx < expr_count - 1; ++idx) {
            ExplainLogicalPlan::Explain(project_node->expressions_[idx].get(), expression_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ExplainPhysicalPlan`

```

void ExplainPhysicalPlan::Explain(const PhysicalOperator *op,
                                  std::shared_ptr<std::vector<std::shared_ptr<std::stri...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Expressions`

```

    // Expressions
    {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `element`

```
    std::string embedding_type_str =
        std::string(intent_size + 2, ' ') + " - element type: " + EmbeddingT::EmbeddingDataType2String(knn_expr_r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `else`

```
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE SCHEMA ";
        } else {
            create_header_str = "CREATE SCHE...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `embedding`

```
    // Embedding info
    std::string embedding_info = std::string(intent_size, ' ') + " - embedding info: " + knn_expr_raw->arguments().at(0)->Name()...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `embedding_data_type_`

```
    std::string embedding_type_str =
        std::string(intent_size + 2, ' ') + " - element type: " + EmbeddingT::EmbeddingDataType2String(knn_expr_r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `embedding_dimension_str`

```

    std::string embedding_dimension_str = std::string(intent_size + 2, ' ') + " - dimension: " + std::to_string(knn_expr_raw->dimension_);
    result...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `embedding_info`

```
    // Embedding info
    std::string embedding_info = std::string(intent_size, ' ') + " - embedding info: " + knn_expr_raw->arguments().at(0)->Name()...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `embedding_type_str`

```

    std::string embedding_type_str =
        std::string(intent_size + 2, ' ') + " - element type: " + EmbeddingT::EmbeddingDataType2String(knn_expr_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `emplace_back`

```
        create_header_str += "(" + std::to_string(create_node->node_id()) + ")";
        result->emplace_back(std::make_shared<std::string>(create_hea...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `empty`

```
    if (groups_count == 0 && aggregates_count == 0) {
        UnrecoverableError("Both groups and aggregates are empty.");
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `end_position`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [start_position, end...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `except_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalExcept *except_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `executor`

```
            output_columns_str += " - output columns: [record_no, parser, logical planner, optimizer, physical planner, pipeline builder, task "
     ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `explain_header_str`

```
                                  i64 intent_size) {
    std::string explain_header_str;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `explain_logical_plan`

```
import :physical_check;
import :explain_logical_plan;
import :logical_show;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `explain_physical_plan`

```

module infinity_core:explain_physical_plan.impl;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `export_header_str`

```
    {
        std::string export_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `export_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalExport *export_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `expr_count`

```
        std::string expression_str = std::string(intent_size, ' ') + " - expressions: [";
        size_t expr_count = project_node->expressions_.size(...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `expression`

```
import :infinity_exception;
import :base_expression;
import :knn_expression;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `expression_count`

```
        std::vector<std::shared_ptr<BaseExpression>> expression_list = unnest_node->expression_list();
        size_t expression_count = expression_li...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `expression_list`

```
        std::string unnest_expression_str = std::string(intent_size, ' ') + " - unnest expression: [";
        std::vector<std::shared_ptr<BaseExpress...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `expression_str`

```
    {
        std::string expression_str = std::string(intent_size, ' ') + " - expressions: [";
        size_t expr_count = project_node->expressions_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `expressions`

```
    {
        std::string expression_str = std::string(intent_size, ' ') + " - expressions: [";
        size_t expr_count = project_node->expressions_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `expressions_`

```
        std::string expression_str = std::string(intent_size, ' ') + " - expressions: [";
        size_t expr_count = project_node->expressions_.size(...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `extra_ddl_info`

```
import knn_expr;
import extra_ddl_info;
import column_def;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## F

### `FILE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PROFILES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FILTER`

```
    if (intent_size != 0) {
        filter_node_header = std::string(intent_size - 2, ' ') + "-> FILTER ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FLUSH`

```
    if (intent_size != 0) {
        flush_header_str = std::string(intent_size - 2, ' ') + "-> FLUSH ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FROM`

```
    if (intent_size != 0) {
        header = std::string(intent_size - 2, ' ') + "-> DELETE FROM ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FUNCTION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW FUNCTION";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FUSION`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> FUSION ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FVECS`

```
        }
        case CopyFileType::kFVECS: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FileType`

```

    switch (import_node->FileType()) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FilterExpression`

```
    std::string filter_str = std::string(intent_size, ' ') + " - filter: ";
    ExplainLogicalPlan::Explain(index_scan_node->FilterExpression().get(),...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `FlushType`

```
    switch (flush_node->flush_type()) {
        case FlushType::kCatalog:
            flush_header_str += "CATALOG (" + std::to_string(flush_node->nod...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Fusion`

```
        }
        case PhysicalOperatorType::kFusion: {
            Explain((PhysicalFusion *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `file_name`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [file_name, object_n...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `file_path`

```
    {
        std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(intent_size, ' ') + " - file: " + import_node->file_path()...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `file_type`

```
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_size, ' ') + ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `filter`

```
import :physical_project;
import :physical_filter;
import :physical_table_scan;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `filter_expr`

```
            std::string filter_str = std::string(intent_size, ' ') + " - index filter: ";
            if (const auto *filter_expr = filter->index_filt...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `filter_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalFilter *filter_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `filter_node_header`

```
                                  i64 intent_size) {
    std::string filter_node_header;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `filter_str`

```
    // filter expression
    std::string filter_str = std::string(intent_size, ' ') + " - filter: ";
    ExplainLogicalPlan::Explain(filter_node->cond...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `filters`

```
    {
        std::string condition_str = std::string(intent_size, ' ') + " - filters: [";

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `flush_header_str`

```
                                  i64 intent_size) {
    std::string flush_header_str;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `flush_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalFlush *flush_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<std:...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `flush_statement`

```
import statement_common;
import flush_statement;
import internal_types;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `flush_type`

```

    switch (flush_node->flush_type()) {
        case FlushType::kCatalog:
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `fmt`

```
    if (column_count == 0) {
        UnrecoverableError(fmt::format("No column in table: {}.", table_scan_node->table_alias()));
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `format`

```
    if (column_count == 0) {
        UnrecoverableError(fmt::format("No column in table: {}.", table_scan_node->table_alias()));
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `fusion`

```
import :physical_match_tensor_scan;
import :physical_fusion;
import :physical_match_sparse_scan;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `fusion_expr_`

```
    // Fusion expression
    std::string table_index = std::string(intent_size, ' ') + " - fusion: #" + fusion_node->fusion_expr_->ToString();
    res...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `fusion_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalFusion *fusion_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## G

### `GLOBAL`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW GLOBAL VARIABLE ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GetLimit`

```
    {
        auto limit = top_node->GetLimit();
        static_assert(std::is_same_v<decltype(limit), u32>);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GetOffset`

```
        static_assert(std::is_same_v<decltype(limit), u32>);
        auto offset = top_node->GetOffset();
        static_assert(std::is_same_v<decltyp...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GetOrderbyTypes`

```
        }
        auto &order_by_types = top_node->GetOrderbyTypes();
        for (size_t idx = 0; idx < order_by_count - 1; ++idx) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GetOutputNames`

```
        std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [";
        std::shared_ptr<std::vector<std::string>> out...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GetOutputTypes`

```
        for (size_t idx = 0; idx < column_count - 1; ++idx) {
            columns_str += create_node->GetOutputNames()->at(idx) + " " + create_node->G...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GetSortExpressions`

```
        std::string sort_expression_str = std::string(intent_size, ' ') + " - sort expressions: [";
        auto &sort_expressions = top_node->GetSort...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GetTopN`

```

    std::string top_n_expression = std::string(intent_size, ' ') + " - Top N: " + std::to_string(match_tensor_node->GetTopN());
    result->emplace_b...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Group`

```

    // Group by expressions
    if (groups_count != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `GroupTableIndex`

```
        std::string group_table_index =
            std::string(intent_size, ' ') + " - group by table index: #" + std::to_string(aggregate_node->Grou...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `get`

```
        for (size_t idx = 0; idx < expr_count - 1; ++idx) {
            ExplainLogicalPlan::Explain(project_node->expressions_[idx].get(), expression_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `group`

```
                                  i64 intent_size) {
    size_t groups_count = aggregate_node->groups_.size();
    size_t aggregates_count = aggregate...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `group_by_expression_str`

```

        std::string group_by_expression_str = std::string(intent_size, ' ') + " - group by: [";
        for (size_t idx = 0; idx < groups_count - 1; ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `group_table_index`

```
        // Group by table index
        std::string group_table_index =
            std::string(intent_size, ' ') + " - group by table index: #" + std...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `groups`

```
                                  i64 intent_size) {
    size_t groups_count = aggregate_node->groups_.size();
    size_t aggregates_count = aggregate...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `groups_`

```
                                  i64 intent_size) {
    size_t groups_count = aggregate_node->groups_.size();
    size_t aggregates_count = aggregate...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `groups_count`

```
                                  i64 intent_size) {
    size_t groups_count = aggregate_node->groups_.size();
    size_t aggregates_count = aggregate...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## H

### `HASH`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> HASH ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `HISTORY`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW TRANSACTION HISTORY";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `hash_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalHash *hash_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<std::s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `have`

```
    if (knn_scan_node->left() != nullptr) {
        UnrecoverableError("Knn scan node have children nodes.");
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `header`

```
    {
        std::string create_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `hit_count`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [cache_type, number,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `hit_rate`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [cache_type, number,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## I

### `IMPORT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW IMPORT ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `INDEX`

```
        if (intent_size != 0) {
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE INDEX ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `INDEXES`

```
            if (intent_size != 0) {
                show_str = std::string(intent_size - 2, ' ') + "-> SHOW INDEXES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `INSERT`

```
        if (intent_size != 0) {
            insert_header_str = std::string(intent_size - 2, ' ') + "-> INSERT ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `INTERSECT`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> INTERSECT ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Index`

```
        }
        case PhysicalOperatorType::kIndexScan: {
            Explain((PhysicalIndexScan *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Invalid`

```
        }
        case PhysicalOperatorType::kInvalid: {
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `i64`

```
                                  bool is_recursive,
                                  i64 intent_size) {
    switch (op->operator_type()) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `idx`

```
        std::string columns_str = std::string(intent_size, ' ') + " - columns: [";
        for (size_t idx = 0; idx < column_count - 1; ++idx) {
     ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `implemented`

```
void ExplainPhysicalPlan::Explain(const PhysicalUnionAll *, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &, i64) {
    Status status = S...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `import`

```

import :explain_physical_plan;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `import_header_str`

```
    {
        std::string import_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `import_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalImport *import_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `index`

```
import :physical_union_all;
import :physical_index_scan;
import :physical_dummy_scan;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `index_def_ptr_`

```
    {
        std::string index_def_str = std::string(intent_size, ' ') + " - index definition: " + create_node->index_def_ptr_->ToString();
        r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `index_def_str`

```
    {
        std::string index_def_str = std::string(intent_size, ' ') + " - index definition: " + create_node->index_def_ptr_->ToString();
        r...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `index_filter_`

```
            std::string filter_str = std::string(intent_size, ' ') + " - index filter: ";
            if (const auto *filter_expr = filter->index_filt...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `index_name`

```

            std::string output_columns_str = std::string(intent_size, ' ') + " - output columns: [index_name, table_name, db_name, size, row_count]";...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `index_scan_header`

```
                                  i64 intent_size) {
    std::string index_scan_header;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `index_scan_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalIndexScan *index_scan_node,
                                  std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:explain_physical_plan.impl;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:explain_physical_plan.impl;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `infinity_exception`

```
import :logical_show;
import :infinity_exception;
import :base_expression;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `info`

```
import :base_table_ref;
import :meta_info;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `insert`

```
import :physical_drop_collection;
import :physical_insert;
import :physical_project;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `insert_header_str`

```
    {
        std::string insert_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `insert_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalInsert *insert_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `insert_str`

```
    {
        std::string insert_str;
        insert_str = " - values ";
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `intent_size`

```
                                  bool is_recursive,
                                  i64 intent_size) {
    switch (op->operator_type()) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `internal_types`

```
import flush_statement;
import internal_types;
import show_statement;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `intersect_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalIntersect *intersect_node,
                                  std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `is_recursive`

```
                                  std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result,
                                  bool is_recurs...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `is_same_v`

```
        auto limit = top_node->GetLimit();
        static_assert(std::is_same_v<decltype(limit), u32>);
        auto offset = top_node->GetOffset();
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## J

### `JOIN`

```
    if (intent_size != 0) {
        join_header = std::string(intent_size - 2, ' ') + "-> NESTED LOOP JOIN";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `JSON`

```
        }
        case CopyFileType::kJSON: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_si...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `JSONL`

```
        }
        case CopyFileType::kJSONL: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `join_header`

```
                                  i64 intent_size) {
    std::string join_header;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `join_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalNestedLoopJoin *join_node,
                                  std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## K

### `KEYS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> LIST CATALOG KEYS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `KNN`

```
    if (intent_size != 0) {
        knn_scan_header = std::string(intent_size - 2, ' ') + "-> KNN SCAN ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Knn`

```
        }
        case PhysicalOperatorType::kKnnScan: {
            Explain((PhysicalKnnScan *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `KnnDistanceType2Str`

```
    std::string distance_type_str =
        std::string(intent_size + 2, ' ') + " - distance type: " + KnnExpr::KnnDistanceType2Str(knn_expr_raw->dist...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `KnnExpr`

```

    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression_.get();
    // Embedding info
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `KnnExpression`

```

    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression_.get();
    // Embedding info
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `key`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [key, value]";
     ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `knn`

```
import :physical_table_scan;
import :physical_knn_scan;
import :physical_aggregate;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `knn_expr`

```
import :base_expression;
import :knn_expression;
import :common_query_filter;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `knn_expr_raw`

```

    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression_.get();
    // Embedding info
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `knn_expression`

```
import :base_expression;
import :knn_expression;
import :common_query_filter;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `knn_expression_`

```

    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression_.get();
    // Embedding info
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `knn_scan_header`

```
                                  i64 intent_size) {
    std::string knn_scan_header;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `knn_scan_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalKnnScan *knn_scan_node,
                                  std::shared_ptr<std::vector<std::shared_ptr...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `LIMIT`

```
        if (intent_size != 0) {
            limit_header = std::string(intent_size - 2, ' ') + "-> LIMIT ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `LIST`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> LIST CATALOG KEYS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `LOG`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW LOGS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `LOGS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW LOGS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `LOOP`

```
    if (intent_size != 0) {
        join_header = std::string(intent_size - 2, ' ') + "-> NESTED LOOP JOIN";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `left`

```
    if (is_recursive) {
        if (op->left() != nullptr) {
            ExplainPhysicalPlan::Explain(op->left(), result, is_recursive, intent_size + ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `leftover`

```
        {
            std::string filter_str = std::string(intent_size, ' ') + " - leftover filter: ";
            if (const auto *filter_expr = filte...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `leftover_filter_`

```
            std::string filter_str = std::string(intent_size, ' ') + " - leftover filter: ";
            if (const auto *filter_expr = filter->leftove...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `limit_after_offset`

```
        static_assert(std::is_same_v<decltype(offset), u32>);
        auto limit_after_offset = limit - offset;
        if (limit_after_offset < 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `limit_expr`

```
        std::string limit_value_str = std::string(intent_size, ' ') + " - limit: ";
        ExplainLogicalPlan::Explain(limit_node->limit_expr().get()...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `limit_header`

```
    {
        std::string limit_header;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `limit_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalLimit *limit_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<std:...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `limit_value_str`

```
    {
        std::string limit_value_str = std::string(intent_size, ' ') + " - limit: ";
        ExplainLogicalPlan::Explain(limit_node->limit_expr()...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `list`

```
        insert_str = " - values ";
        size_t value_count = insert_node->value_list().size();
        if (value_count == 0) {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `logger`

```
import :common_query_filter;
import :logger;
import :base_table_ref;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `logical`

```
import :physical_check;
import :explain_logical_plan;
import :logical_show;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `logical_show`

```
import :explain_logical_plan;
import :logical_show;
import :infinity_exception;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## M

### `MATCH`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> MATCH ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `MEM`

```
            if (intent_size != 0) {
                show_str = std::string(intent_size - 2, ' ') + "-> SHOW MEM INDEX ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `MEMORY`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW MEMORY ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `MERGE`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> MERGE PARALLEL AGGREGATE ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Match`

```
        }
        case PhysicalOperatorType::kMergeMatchTensor: {
            Explain((PhysicalMergeMatchTensor *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `MatchSparse`

```
        }
        case PhysicalOperatorType::kMatchSparseScan: {
            Explain((PhysicalMatchSparseScan *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `MatchSparseScan`

```
        }
        case PhysicalOperatorType::kMatchSparseScan: {
            Explain((PhysicalMatchSparseScan *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `MatchTensor`

```
        }
        case PhysicalOperatorType::kMergeMatchTensor: {
            Explain((PhysicalMergeMatchTensor *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `MatchTensorScan`

```
        }
        case PhysicalOperatorType::kMatchTensorScan: {
            Explain((PhysicalMatchTensorScan *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Merge`

```
        }
        case PhysicalOperatorType::kJoinMerge: {
            Explain((PhysicalSortMergeJoin *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `make_shared`

```
        create_header_str += "(" + std::to_string(create_node->node_id()) + ")";
        result->emplace_back(std::make_shared<std::string>(create_hea...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match`

```
import :physical_merge_knn;
import :physical_merge_match_tensor;
import :physical_match;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_expr`

```

    std::string match_expression = std::string(intent_size, ' ') + " - match expression: " + match_node->match_expr()->ToString();
    result->emplac...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_expression`

```

    std::string match_expression = std::string(intent_size, ' ') + " - match expression: " + match_node->match_expr()->ToString();
    result->emplac...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMatch *match_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<std:...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_sparse_expr`

```

    std::string match_sparse_expression =
        std::string(intent_size, ' ') + " - MatchSparse expression: " + merge_match_sparse_node->match_spar...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_sparse_expression`

```

    std::string match_sparse_expression =
        std::string(intent_size, ' ') + " - MatchSparse expression: " + merge_match_sparse_node->match_spar...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_sparse_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMatchSparseScan *match_sparse_node,
                                  std::shared_ptr<std::vector<std...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_tensor_expr`

```

    std::string match_tensor_expression =
        std::string(intent_size, ' ') + " - MatchTensor expression: " + match_tensor_node->match_tensor_exp...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_tensor_expression`

```

    std::string match_tensor_expression =
        std::string(intent_size, ' ') + " - MatchTensor expression: " + match_tensor_node->match_tensor_exp...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `match_tensor_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMatchTensorScan *match_tensor_node,
                                  std::shared_ptr<std::vector<std...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge`

```
import :physical_hash_join;
import :physical_sort_merge_join;
import :physical_index_join;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_aggregate_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeAggregate *merge_aggregate_node,
                                  std::shared_ptr<std::vector<s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_hash_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeHash *merge_hash_node,
                                  std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_knn_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeKnn *merge_knn_node,
                                  std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_limit_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeLimit *merge_limit_node,
                                  std::shared_ptr<std::vector<std::shar...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_match_sparse_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeMatchSparse *merge_match_sparse_node,
                                  std::shared_ptr<std::vec...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_match_tensor_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeMatchTensor *merge_match_tensor_node,
                                  std::shared_ptr<std::vec...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_parallel_aggregate_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeParallelAggregate *merge_parallel_aggregate_node,
                                  std::shared_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_sort_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeSort *merge_sort_node,
                                  std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `merge_top_node`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeTop *merge_top_node,
                                  std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `meta_data_json`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [meta_data_json]";
 ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `meta_info`

```
import :base_table_ref;
import :meta_info;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `method_type`

```
            std::string output_columns_str =
                std::string(intent_size, ' ') + " - output columns: [index_name, method_type, column_name...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `module`

```

module infinity_core:explain_physical_plan.impl;

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `move`

```
        std::string(intent_size, ' ') + " - MatchTensor expression: " + match_tensor_node->match_tensor_expr()->ToString();
    result->emplace_back(s...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## N

### `NESTED`

```
    if (intent_size != 0) {
        join_header = std::string(intent_size - 2, ' ') + "-> NESTED LOOP JOIN";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Name`

```
                    insert_str += ", ";
                insert_str += value_expr->Name();
                if (col == column_count - 1)
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `None`

```
            } else {
                filter_str += "None";
            }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Not`

```
void ExplainPhysicalPlan::Explain(const PhysicalUnionAll *, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &, i64) {
    Status status = S...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `NotSupport`

```
void ExplainPhysicalPlan::Explain(const PhysicalUnionAll *, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &, i64) {
    Status status = S...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `new_chunk`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [txn, begin, commit,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `new_segment`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [txn, begin, commit,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `node`

```

void ExplainPhysicalPlan::Explain(const PhysicalCreateSchema *create_node,
                                  std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `node_id`

```

        create_header_str += "(" + std::to_string(create_node->node_id()) + ")";
        result->emplace_back(std::make_shared<std::string>(create_he...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `nodes`

```
    if (knn_scan_node->left() != nullptr) {
        UnrecoverableError("Knn scan node have children nodes.");
    }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `now`

```
        case ShowStmtType::kCollections: {
            UnrecoverableError("Show collections are not supported now");
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `nullptr`

```
    if (is_recursive) {
        if (op->left() != nullptr) {
            ExplainPhysicalPlan::Explain(op->left(), result, is_recursive, intent_size + ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `number`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [cache_type, number,...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## O

### `OBJECT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PERSISTENCE OBJECTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `OBJECTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PERSISTENCE OBJECTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `OPTIMIZE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW OPTIMIZE ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ORDER`

```
        if (order_by_count == 0) {
            UnrecoverableError("ORDER BY without any expression.");
        }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Output`

```

    // Output column
    {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `object_name`

```
            std::string show_column_table_str = std::string(intent_size, ' ') + " - table/collection: ";
            show_column_table_str += *(show_n...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## P

### `PARALLEL`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> PARALLEL AGGREGATE ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PARQUET`

```
        }
        case CopyFileType::kPARQUET: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PERSISTENCE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PERSISTENCE OBJECTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PRODUCT`

```
        if (intent_size != 0) {
            cross_product_header = std::string(intent_size - 2, ' ') + "-> CROSS PRODUCT ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PROFILES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PROFILES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PROJECT`

```
        if (intent_size != 0) {
            project_header = std::string(intent_size - 2, ' ') + "-> PROJECT ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalAggregate`

```
        case PhysicalOperatorType::kAggregate: {
            Explain((PhysicalAggregate *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalAlter`

```
        case PhysicalOperatorType::kAlter: {
            Explain((PhysicalAlter *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalCheck`

```
        case PhysicalOperatorType::kCheck: {
            Explain(static_cast<const PhysicalCheck *>(op), result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalCreateCollection`

```
        case PhysicalOperatorType::kCreateCollection: {
            Explain((PhysicalCreateCollection *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalCreateIndexPrepare`

```
        case PhysicalOperatorType::kCreateIndexPrepare: {
            Explain((PhysicalCreateIndexPrepare *)op, result, intent_size);
            brea...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalCreateSchema`

```
        case PhysicalOperatorType::kCreateDatabase: {
            Explain((PhysicalCreateSchema *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalCreateTable`

```
        case PhysicalOperatorType::kCreateTable: {
            Explain((PhysicalCreateTable *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalCreateView`

```
        case PhysicalOperatorType::kCreateView: {
            Explain((PhysicalCreateView *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalCrossProduct`

```
        case PhysicalOperatorType::kCrossProduct: {
            Explain((PhysicalCrossProduct *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalDelete`

```
        case PhysicalOperatorType::kDelete: {
            Explain((PhysicalDelete *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalDropCollection`

```
        case PhysicalOperatorType::kDropCollection: {
            Explain((PhysicalDropCollection *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalDropSchema`

```
        case PhysicalOperatorType::kDropDatabase: {
            Explain((PhysicalDropSchema *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalDropTable`

```
        case PhysicalOperatorType::kDropTable: {
            Explain((PhysicalDropTable *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalDropView`

```
        case PhysicalOperatorType::kDropView: {
            Explain((PhysicalDropView *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalDummyScan`

```
        case PhysicalOperatorType::kDummyScan: {
            Explain((PhysicalDummyScan *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalExcept`

```

void ExplainPhysicalPlan::Explain(const PhysicalExcept *except_node,
                                  std::shared_ptr<std::vector<std::shared_ptr<st...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalExport`

```
        case PhysicalOperatorType::kExport: {
            Explain((PhysicalExport *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalFilter`

```
        case PhysicalOperatorType::kFilter: {
            Explain((PhysicalFilter *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalFlush`

```
        case PhysicalOperatorType::kFlush: {
            Explain((PhysicalFlush *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalFusion`

```
        case PhysicalOperatorType::kFusion: {
            Explain((PhysicalFusion *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalHash`

```
        case PhysicalOperatorType::kJoinHash: {
            Explain((PhysicalHashJoin *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalHashJoin`

```
        case PhysicalOperatorType::kJoinHash: {
            Explain((PhysicalHashJoin *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalImport`

```
        case PhysicalOperatorType::kImport: {
            Explain((PhysicalImport *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalIndexJoin`

```
        case PhysicalOperatorType::kJoinIndex: {
            Explain((PhysicalIndexJoin *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalIndexScan`

```
        case PhysicalOperatorType::kIndexScan: {
            Explain((PhysicalIndexScan *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalInsert`

```
        case PhysicalOperatorType::kInsert: {
            Explain((PhysicalInsert *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalIntersect`

```

void ExplainPhysicalPlan::Explain(const PhysicalIntersect *intersect_node,
                                  std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalKnnScan`

```
        case PhysicalOperatorType::kKnnScan: {
            Explain((PhysicalKnnScan *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalLimit`

```
        case PhysicalOperatorType::kLimit: {
            Explain((PhysicalLimit *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMatch`

```
        case PhysicalOperatorType::kMatch: {
            Explain((PhysicalMatch *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMatchSparseScan`

```
        case PhysicalOperatorType::kMatchSparseScan: {
            Explain((PhysicalMatchSparseScan *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMatchTensorScan`

```
        case PhysicalOperatorType::kMatchTensorScan: {
            Explain((PhysicalMatchTensorScan *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeAggregate`

```
        case PhysicalOperatorType::kMergeAggregate: {
            Explain((PhysicalMergeAggregate *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeHash`

```

void ExplainPhysicalPlan::Explain(const PhysicalMergeHash *merge_hash_node,
                                  std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeKnn`

```
        case PhysicalOperatorType::kMergeKnn: {
            Explain((PhysicalMergeKnn *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeLimit`

```
        case PhysicalOperatorType::kMergeLimit: {
            Explain((PhysicalMergeLimit *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeMatchSparse`

```
        case PhysicalOperatorType::kMergeMatchSparse: {
            Explain((PhysicalMergeMatchSparse *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeMatchTensor`

```
        case PhysicalOperatorType::kMergeMatchTensor: {
            Explain((PhysicalMergeMatchTensor *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeParallelAggregate`

```
        case PhysicalOperatorType::kMergeParallelAggregate: {
            Explain((PhysicalMergeParallelAggregate *)op, result, intent_size);
        ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeSort`

```
        case PhysicalOperatorType::kMergeSort: {
            Explain((PhysicalMergeSort *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalMergeTop`

```
        case PhysicalOperatorType::kMergeTop: {
            Explain((PhysicalMergeTop *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalNestedLoopJoin`

```
        case PhysicalOperatorType::kJoinNestedLoop: {
            Explain((PhysicalNestedLoopJoin *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalOperator`

```

void ExplainPhysicalPlan::Explain(const PhysicalOperator *op,
                                  std::shared_ptr<std::vector<std::shared_ptr<std::stri...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
    switch (op->operator_type()) {
        case PhysicalOperatorType::kAggregate: {
            Explain((PhysicalAggregate *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalParallelAggregate`

```
        case PhysicalOperatorType::kParallelAggregate: {
            Explain((PhysicalParallelAggregate *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalProject`

```
        case PhysicalOperatorType::kProjection: {
            Explain((PhysicalProject *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalReadCache`

```
        case PhysicalOperatorType::kReadCache: {
            Explain(static_cast<const PhysicalReadCache *>(op), result, intent_size);
            bre...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalShow`

```
        case PhysicalOperatorType::kShow: {
            Explain((PhysicalShow *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalSink`

```
        case PhysicalOperatorType::kSink: {
            Explain((PhysicalSink *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalSort`

```
        case PhysicalOperatorType::kJoinMerge: {
            Explain((PhysicalSortMergeJoin *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalSortMergeJoin`

```
        case PhysicalOperatorType::kJoinMerge: {
            Explain((PhysicalSortMergeJoin *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalSource`

```
        case PhysicalOperatorType::kSource: {
            Explain((PhysicalSource *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalTableScan`

```
        case PhysicalOperatorType::kTableScan: {
            Explain((PhysicalTableScan *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalTop`

```
        case PhysicalOperatorType::kTop: {
            Explain((PhysicalTop *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalUnionAll`

```
        case PhysicalOperatorType::kUnionAll: {
            Explain((PhysicalUnionAll *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalUnnest`

```
        case PhysicalOperatorType::kUnnest: {
            Explain(static_cast<const PhysicalUnnest *>(op), result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalUnnestAggregate`

```
        case PhysicalOperatorType::kUnnestAggregate: {
            Explain(static_cast<const PhysicalUnnestAggregate *>(op), result, intent_size);
   ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `PhysicalUpdate`

```
        case PhysicalOperatorType::kUpdate: {
            Explain((PhysicalUpdate *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## Q

### `QUERIES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW QUERIES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `QUERY`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW QUERY ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Query`

```

    // Query embedding
    std::string query_embedding =
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## R

### `Read`

```
        }
        case PhysicalOperatorType::kReadCache: {
            Explain(static_cast<const PhysicalReadCache *>(op), result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `RecoverableError`

```
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
}
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## S

### `SCAN`

```
    if (intent_size != 0) {
        table_scan_header = std::string(intent_size - 2, ' ') + "-> TABLE SCAN ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SCHEMA`

```
        if (intent_size != 0) {
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE SCHEMA ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SEGMENT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW INDEX SEGMENT";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SEGMENTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SEGMENTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SESSION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SESSION VARIABLE ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SHOW`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASE ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SINK`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> SINK ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SNAPSHOTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SNAPSHOTS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SORT`

```
        if (intent_size != 0) {
            sort_header = std::string(intent_size - 2, ' ') + "-> SORT ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SOURCE`

```
    if (intent_size != 0) {
        explain_header_str = std::string(intent_size - 2, ' ') + "-> SOURCE ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SYSTEM`

```
                check_str = std::string(intent_size - 2, ' ');
                check_str += "-> CHECK SYSTEM ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Schema`

```
        case PhysicalOperatorType::kCreateDatabase: {
            Explain((PhysicalCreateSchema *)op, result, intent_size);
            break;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `SelectStatement`

```
            ExplainLogicalPlan::Explain(sort_node->expressions_[idx].get(), sort_expression_str);
            sort_expression_str += " " + SelectState...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Show`

```
        }
        case PhysicalOperatorType::kShow: {
            Explain((PhysicalShow *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ShowStmtType`

```
    switch (show_node->show_type()) {
        case ShowStmtType::kDatabase: {
            std::string show_str;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Status`

```
void ExplainPhysicalPlan::Explain(const PhysicalUnionAll *, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &, i64) {
    Status status = S...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## T

### `TABLE`

```
        if (intent_size != 0) {
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE TABLE ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TABLES`

```
            if (intent_size != 0) {
                show_str = std::string(intent_size - 2, ' ') + "-> SHOW TABLES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TASKS`

```
            if (intent_size != 0) {
                show_str = std::string(intent_size - 2, ' ') + "-> SHOW TASKS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TOP`

```
        if (intent_size != 0) {
            top_header = std::string(intent_size - 2, ' ') + "-> TOP ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TRANSACTION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW TRANSACTIONS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TRANSACTIONS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW TRANSACTIONS ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Table`

```
        }
        case PhysicalOperatorType::kTableScan: {
            Explain((PhysicalTableScan *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TableAlias`

```
    // Table alias and name
    std::string table_name = std::string(intent_size, ' ') + " - table name: " + knn_scan_node->TableAlias() + "(";

```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TableIndex`

```
    {
        std::string table_index = std::string(intent_size, ' ') + " - table index: #" + std::to_string(project_node->TableIndex());
        resu...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `TableInfo`

```

    TableInfo *table_info = delete_node->table_info_.get();
    header += *table_info->db_name_ + "." + *table_info->table_name_;
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Text`

```

    // Text
    {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `ToString`

```
        for (size_t idx = 0; idx < column_count - 1; ++idx) {
            columns_str += columns[idx]->ToString() + ", ";
        }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Top`

```
        }
        case PhysicalOperatorType::kTop: {
            Explain((PhysicalTop *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## U

### `UPDATE`

```
    if (intent_size != 0) {
        header = std::string(intent_size - 2, ' ') + "-> UPDATE ";
    } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Unexpected`

```
        default: {
            UnrecoverableError("Unexpected physical operator type");
        }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Unnest`

```
        }
        case PhysicalOperatorType::kUnnest: {
            Explain(static_cast<const PhysicalUnnest *>(op), result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unexpected physical operator type");
        }
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## V

### `VARIABLE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SESSION VARIABLE ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `VARIABLES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SESSION VARIABLES ";
            } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `VIEW`

```
        if (intent_size != 0) {
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE VIEW ";
        } else {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Values`

```

    // Values
    {
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `View`

```
        }
        case PhysicalOperatorType::kCreateView: {
            Explain((PhysicalCreateView *)op, result, intent_size);
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


## Y

### `Yes`

```
            std::shared_ptr<std::string> header =
                std::make_shared<std::string>(std::string(intent_size, ' ') + " - header: " + (impor...
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_physical_plan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
