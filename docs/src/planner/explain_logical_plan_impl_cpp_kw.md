# Keywords Index: explain_logical_plan_impl.cpp

**Source:** `src/planner/explain_logical_plan_impl.cpp`
**Total Keywords:** 500

---


## A

### `AGGREGATE`

```
    if (intent_size != 0) {
        unnest_node_header_str = fmt::format("{}-> UNNEST AGGREGATE ", std::string(intent_size - 2, ' '));
    } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ALLOCATION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW MEMORY ALLOCATION ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `AND`

```
            Explain(between_expression->arguments()[1].get(), expr_str);
            expr_str += " AND ";
            Explain(between_expression->argu...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Aggregate`

```
    switch (statement->operator_type()) {
        case LogicalNodeType::kAggregate: {
            Explain((LogicalAggregate *)statement, result, inten...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `AggregateExpression`

```
        case ExpressionType::kAggregate: {
            auto *aggregate_expression = (AggregateExpression *)base_expression;
            if (aggregate_...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `AggregateTableIndex`

```
    //        std::string aggregate_table_index =
    //            std::string(intent_size, ' ') + " - aggregate table index: #" + std::to_string(unn...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `actual_row_count`

```
            output_columns_str +=
                " - output columns: [id, status, dir, size, block_count, row_capacity, row_count, actual_row_count, ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `agg_header`

```
    {
        std::string agg_header;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregate`

```
import :logical_knn_scan;
import :logical_aggregate;
import :logical_sort;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregate_expression`

```
import :knn_expression;
import :aggregate_expression;
import :cast_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregate_expression_str`

```
    {
        std::string aggregate_expression_str = std::string(intent_size, ' ') + " - aggregate: [";
        if (aggregates_count != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregate_function_`

```
            }
            expr_str += aggregate_expression->aggregate_function_.name();
            expr_str += "(";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregate_index_`

```
        aggregate_table_index += " - aggregate table index: #";
        aggregate_table_index += std::to_string(aggregate_node->aggregate_index_);
   ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregate_node`

```

Status ExplainLogicalPlan::Explain(const LogicalUnnestAggregate *unnest_aggregate_node,
                                   std::shared_ptr<std::vecto...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregate_table_index`

```
    //    {
    //        std::string aggregate_table_index =
    //            std::string(intent_size, ' ') + " - aggregate table index: #" + std::t...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregates`

```
    size_t groups_count = unnest_aggregate_node->groups_.size();
    size_t aggregates_count = unnest_aggregate_node->aggregates_.size();

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregates_`

```
    size_t groups_count = unnest_aggregate_node->groups_.size();
    size_t aggregates_count = unnest_aggregate_node->aggregates_.size();

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `aggregates_count`

```
    size_t groups_count = unnest_aggregate_node->groups_.size();
    size_t aggregates_count = unnest_aggregate_node->aggregates_.size();

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `alias`

```

    // Table alias and name
    std::string table_name = std::string(intent_size, ' ');
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `any`

```
        if (order_by_count == 0) {
            UnrecoverableError("ORDER BY without any expression.");
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `append`

```
        std::string columns_str;
        columns_str.append(std::string(intent_size, ' ')).append(" - columns: [");
        for (size_t idx = 0; idx <...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `argument`

```
    embedding_info += " - embedding info: ";
    embedding_info += knn_expr_raw->arguments().at(0)->Name();
    result->emplace_back(std::make_shared<...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `argument_count`

```
            expr_str += "(";
            size_t argument_count = function_expression->arguments().size();
            for (size_t idx = 0; idx < argum...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `arguments`

```
    embedding_info += " - embedding info: ";
    embedding_info += knn_expr_raw->arguments().at(0)->Name();
    result->emplace_back(std::make_shared<...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `auto`

```
            for (size_t col = 0; col < column_count; ++col) {
                auto &value_expr = value[idx];
                if (col == 0)
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `BETWEEN`

```
            Explain(between_expression->arguments()[0].get(), expr_str);
            expr_str += " BETWEEN ";
            Explain(between_expression->...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `BLOCK`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW BLOCKS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `BLOCKS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW BLOCKS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `BUFFER`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW BUFFER ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `BVECS`

```
        }
        case CopyFileType::kBVECS: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(fmt::format("{} - ty...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `BaseExpression`

```
                insert_str += ", ";
            const std::vector<std::shared_ptr<BaseExpression>> &value = insert_node->value_list()[idx];
          ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Between`

```
        }
        case ExpressionType::kBetween: {
            auto *between_expression = (BetweenExpression *)base_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `BetweenExpression`

```
        case ExpressionType::kBetween: {
            auto *between_expression = (BetweenExpression *)base_expression;
            if (between_expressi...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Binary`

```
            if (function_expression->arguments().size() == 2) {
                // Binary function
                if (consider_add_parentheses) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Both`

```
    if (groups_count == 0 && aggregate_node == 0) {
        UnrecoverableError("Both groups and aggregates are empty.");
    }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `back`

```
        create_header_str += fmt::format("({})", create_node->node_id());
        result->emplace_back(std::make_shared<std::string>(create_header_str...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `base_expression`

```
import :logical_check;
import :base_expression;
import :expression_type;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `base_table_ref`

```
    {
        std::string schema_name_str = std::string(intent_size, ' ') + " - database name: " + *create_node->base_table_ref()->db_name();
        ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `between_expression`

```
import :function_expression;
import :between_expression;
import :in_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `binding`

```
            expr_str += " (#";
            expr_str += std::to_string(column_expression->binding().table_idx);
            expr_str += ".";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `block`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [database, table, ty...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `block_count`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [database, table, ty...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `block_id`

```

            if (show_node->block_id().has_value()) {
                std::string output_columns_str = std::string(intent_size, ' ');
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `bool`

```

Status ExplainLogicalPlan::Explain(const BaseExpression *base_expression, std::string &expr_str, bool consider_add_parentheses) {
    switch (base_ex...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `break`

```
            Explain((LogicalAggregate *)statement, result, intent_size);
            break;
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `buffered_type`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [path, status, size,...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `builder`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [record_no, parser, ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## C

### `CACHE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> LIST CACHES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CACHES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> LIST CACHES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CASE`

```

            expr_str += "CASE ";
            size_t case_expr_count = case_expression->CaseExpr().size();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CAST`

```
            }
            expr_str += "CAST(";
            Explain(cast_expression->arguments()[0].get(), expr_str);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CATALOG`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CATALOG ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CHECK`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CHECKPOINTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CHECKPOINT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CHECKPOINTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CHECKPOINTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CHECKPOINTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CHUNK`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW INDEX CHUNKS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CHUNKS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW INDEX CHUNKS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CLEAN`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CLEAN ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `COLLECTION`

```
        if (intent_size != 0) {
            create_header_str = fmt::format("{}-> CREATE COLLECTION ", std::string(intent_size - 2, ' '));
        } e...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `COLUMN`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW BLOCK COLUMN";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `COMPACT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW COMPACT ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CONFIG`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CONFIGS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CONFIGS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW CONFIGS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CREATE`

```
        if (intent_size != 0) {
            create_header_str = fmt::format("{}-> CREATE SCHEMA ", std::string(intent_size - 2, ' '));
        } else ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CROSS`

```
            cross_product_header = std::string(intent_size - 2, ' ');
            cross_product_header += "-> CROSS PRODUCT ";
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CSR`

```
        }
        case CopyFileType::kCSR: {
            auto file_type = std::make_shared<std::string>(fmt::format("{} - type: CSR", std::string(inte...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CSV`

```
    switch (import_node->FileType()) {
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::s...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CaseExpr`

```
        case ExpressionType::kCase: {
            auto *case_expression = (CaseExpression *)base_expression;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CaseExpression`

```
        case ExpressionType::kCase: {
            auto *case_expression = (CaseExpression *)base_expression;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CastExpression`

```
        case ExpressionType::kCast: {
            auto *cast_expression = (CastExpression *)base_expression;
            if (cast_expression->argument...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CheckStmtType`

```
    switch (check_node->check_type()) {
        case CheckStmtType::kInvalid: {
            UnrecoverableError("Invalid check statement type");
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Collection`

```
        }
        case LogicalNodeType::kCreateCollection: {
            Explain((LogicalCreateCollection *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Column`

```

    // Column definition
    {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ColumnDef`

```
        }
        const std::vector<std::shared_ptr<ColumnDef>> &columns = create_node->table_definitions()->columns();

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ColumnExpression`

```
        case ExpressionType::kColumn: {
            ColumnExpression *column_expression = (ColumnExpression *)base_expression;
            expr_str +=...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Conditions`

```

    // Conditions
    {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Conflict`

```

    // Conflict type
    {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ConflictTypeToStr`

```
        std::string conflict_type_str =
            fmt::format("{} - conflict type: {}", std::string(intent_size, ' '), ConflictTypeToStr(create_node...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `CopyFileType`

```
    switch (import_node->FileType()) {
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::s...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `case`

```
import :cast_expression;
import :case_expression;
import :column_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `case_expr_count`

```
            expr_str += "CASE ";
            size_t case_expr_count = case_expression->CaseExpr().size();
            for (size_t idx = 0; idx < case_...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `case_expression`

```
import :cast_expression;
import :case_expression;
import :column_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `cast`

```
import :aggregate_expression;
import :cast_expression;
import :case_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `cast_expression`

```
import :aggregate_expression;
import :cast_expression;
import :case_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `check`

```
import :logical_node_type;
import :logical_check;
import :base_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `check_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalCheck *check_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `check_ptr`

```
        case CheckStmtType::kSystem: {
            std::string check_ptr;
            if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `check_statement`

```
import show_statement;
import check_statement;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `check_type`

```
ExplainLogicalPlan::Explain(const LogicalCheck *check_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
   ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `checkpoint_row_count`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [id, path, size, row...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `checkpoint_ts`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [id, path, size, row...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `children`

```
    if (import_node->left_node().get() != nullptr or import_node->right_node().get() != nullptr) {
        UnrecoverableError("Import node have childr...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `col`

```
import :logical_create_index;
import :logical_create_collection;
import :logical_create_view;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `collection`

```
import :logical_create_index;
import :logical_create_collection;
import :logical_create_view;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `collection_name`

```
    {
        std::string collection_name_str = fmt::format("{} - collection name: {}", std::string(intent_size, ' '), *create_node->collection_name()...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `collection_name_str`

```
    {
        std::string collection_name_str = fmt::format("{} - collection name: {}", std::string(intent_size, ' '), *create_node->collection_name()...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `collections`

```
        case ShowStmtType::kCollections: {
            UnrecoverableError("Show collections are not supported now");
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column`

```
import :case_expression;
import :column_expression;
import :function_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_count`

```
    {
        size_t column_count = create_node->table_definitions()->column_count();
        if (column_count == 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import join_reference;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_expression`

```
import :case_expression;
import :column_expression;
import :function_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_id`

```
            std::string show_column_str = std::string(intent_size, ' ');
            show_column_str += " - column: " + std::to_string(*show_node->col...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_idx`

```
            expr_str += ".";
            expr_str += std::to_string(column_expression->binding().column_idx);
            expr_str += ")";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_index`

```
            expr_str += " (#";
            expr_str += std::to_string(reference_expression->column_index());
            expr_str += ")";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_name`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [column_name, column...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_names`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [index_name, index_t...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `column_type`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [column_name, column...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `columns`

```
    {
        std::string output_columns_str = fmt::format("{} - output columns: [OK]", std::string(intent_size, ' '));
        result->emplace_back(s...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `columns_str`

```
    {
        std::string output_columns_str = fmt::format("{} - output columns: [OK]", std::string(intent_size, ' '));
        result->emplace_back(s...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `condition`

```
    {
        std::string condition_str = std::string(intent_size, ' ');
        condition_str += " - filters: [";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `condition_str`

```
    {
        std::string condition_str = std::string(intent_size, ' ');
        condition_str += " - filters: [";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `conditions_`

```

        size_t conditions_count = join_node->conditions_.size();
        if (conditions_count == 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `conditions_count`

```

        size_t conditions_count = join_node->conditions_.size();
        if (conditions_count == 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `config`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [config_name, value,...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `config_name`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [config_name, value,...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `conflict`

```
    {
        std::string conflict_type_str =
            fmt::format("{} - conflict type: {}", std::string(intent_size, ' '), ConflictTypeToStr(creat...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `conflict_type`

```
    {
        std::string conflict_type_str =
            fmt::format("{} - conflict type: {}", std::string(intent_size, ' '), ConflictTypeToStr(creat...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `conflict_type_`

```
    {
        std::string conflict_type_str =
            fmt::format("{} - conflict type: {}", std::string(intent_size, ' '), ConflictTypeToStr(creat...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `conflict_type_str`

```
    {
        std::string conflict_type_str =
            fmt::format("{} - conflict type: {}", std::string(intent_size, ' '), ConflictTypeToStr(creat...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `consider_add_parentheses`

```

Status ExplainLogicalPlan::Explain(const BaseExpression *base_expression, std::string &expr_str, bool consider_add_parentheses) {
    switch (base_ex...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `const`

```
Status
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `constraint`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [column_name, column...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `create_header_str`

```
    {
        std::string create_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `create_node`

```

Status ExplainLogicalPlan::Explain(const LogicalCreateSchema *create_node,
                                   std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `create_view_info`

```
        std::string schema_name_str =
            fmt::format("{} - database name: {}", std::string(intent_size, ' '), create_node->create_view_info()...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `cross_product_header`

```
    {
        std::string cross_product_header;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `cross_product_node`

```

Status ExplainLogicalPlan::Explain(const LogicalCrossProduct *cross_product_node,
                                   std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## D

### `DATA`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASE ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `DATABASE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASE ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `DATABASES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `DESCRIBE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> DESCRIBE TABLE/COLLECTION ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `DROP`

```
        } else {
            drop_header_str = "DROP SCHEMA ";
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `database`

```
    {
        std::string schema_name_str = fmt::format("{} - database name: {}", std::string(intent_size, ' '), *create_node->schema_name());
       ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `db_name`

```
    {
        std::string schema_name_str = std::string(intent_size, ' ') + " - database name: " + *create_node->base_table_ref()->db_name();
        ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `db_name_`

```
    {
        std::string schema_name_str = fmt::format("{} - database name: {}", std::string(intent_size, ' '), *(insert_node->table_info()->db_name_...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Unexpected logical node type");
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `definition`

```
        std::string table_name_str =
            fmt::format("{} - table name: {}", std::string(intent_size, ' '), *create_node->table_definitions()->...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `delete_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalDelete *delete_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `delimiter`

```

            std::shared_ptr<std::string> delimiter =
                std::make_shared<std::string>(fmt::format("{} - header: {} - delimiter: ", std::...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `description`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [config_name, value,...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `dimension`

```

    std::string embedding_dimension_str = std::string(intent_size + 2, ' ');
    embedding_dimension_str += " - dimension: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `dimension_`

```

    std::string embedding_dimension_str = std::string(intent_size + 2, ' ');
    embedding_dimension_str += " - dimension: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `dir`

```
            output_columns_str +=
                " - output columns: [id, status, dir, size, block_count, row_capacity, row_count, actual_row_count, ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `distance`

```

    std::string distance_type_str = std::string(intent_size + 2, ' ');
    distance_type_str += " - distance type: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `distance_type_`

```

    std::string distance_type_str = std::string(intent_size + 2, ' ');
    distance_type_str += " - distance type: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `distance_type_str`

```

    std::string distance_type_str = std::string(intent_size + 2, ' ');
    distance_type_str += " - distance type: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `drop_header_str`

```
    {
        std::string drop_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `drop_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalDropSchema *drop_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## E

### `ELSE`

```

            expr_str += " ELSE";
            Explain(case_expression->ElseExpr().get(), expr_str);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `END`

```
            Explain(case_expression->ElseExpr().get(), expr_str);
            expr_str += " END";
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `EXPORT`

```
            export_header_str = std::string(intent_size - 2, ' ');
            export_header_str += "-> EXPORT ";
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ElseExpr`

```
            expr_str += " ELSE";
            Explain(case_expression->ElseExpr().get(), expr_str);
            expr_str += " END";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Embedding`

```
    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression().get();
    // Embedding info
    std::string embedding_info = std::string(intent_siz...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Embedding2String`

```
    query_embedding += " - query embedding: ";
    query_embedding += EmbeddingT::Embedding2String(knn_expr_raw->query_embedding_, knn_expr_raw->embed...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
    embedding_type_str += " - element type: ";
    embedding_type_str += EmbeddingT::EmbeddingDataType2String(knn_expr_raw->embedding_data_type_);
   ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `EmbeddingT`

```
    embedding_type_str += " - element type: ";
    embedding_type_str += EmbeddingT::EmbeddingDataType2String(knn_expr_raw->embedding_data_type_);
   ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Explain`

```
Status
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ExplainLogicalPlan`

```
Status
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ExpressionType`

```
    switch (base_expression->type()) {
        case ExpressionType::kAggregate: {
            auto *aggregate_expression = (AggregateExpression *)base...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Expressions`

```

    // Expressions
    {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `element`

```
    std::string embedding_type_str = std::string(intent_size + 2, ' ');
    embedding_type_str += " - element type: ";
    embedding_type_str += Embed...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `else`

```
            create_header_str = fmt::format("{}-> CREATE SCHEMA ", std::string(intent_size - 2, ' '));
        } else {
            create_header_str ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `embedding`

```
    // Embedding info
    std::string embedding_info = std::string(intent_size, ' ');
    embedding_info += " - embedding info: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `embedding_data_type_`

```
    embedding_type_str += " - element type: ";
    embedding_type_str += EmbeddingT::EmbeddingDataType2String(knn_expr_raw->embedding_data_type_);
   ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `embedding_dimension_str`

```

    std::string embedding_dimension_str = std::string(intent_size + 2, ' ');
    embedding_dimension_str += " - dimension: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `embedding_info`

```
    // Embedding info
    std::string embedding_info = std::string(intent_size, ' ');
    embedding_info += " - embedding info: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `embedding_type_str`

```

    std::string embedding_type_str = std::string(intent_size + 2, ' ');
    embedding_type_str += " - element type: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `emplace_back`

```
        create_header_str += fmt::format("({})", create_node->node_id());
        result->emplace_back(std::make_shared<std::string>(create_header_str...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `empty`

```
    if (groups_count == 0 && aggregate_node == 0) {
        UnrecoverableError("Both groups and aggregates are empty.");
    }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `endif`

```
    }
#endif
}
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `executor`

```
            output_columns_str += " - output columns: [record_no, parser, logical planner, optimizer, physical planner, pipeline builder, task "
     ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `explain_logical_plan`

```

module infinity_core:explain_logical_plan.impl;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `export_header_str`

```
    {
        std::string export_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `export_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalExport *export_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expr_count`

```
        expression_str.append(std::string(intent_size, ' ')).append(" - expressions: [");
        size_t expr_count = project_node->expressions_.size(...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expr_str`

```

Status ExplainLogicalPlan::Explain(const BaseExpression *base_expression, std::string &expr_str, bool consider_add_parentheses) {
    switch (base_ex...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expression`

```
import :logical_check;
import :base_expression;
import :expression_type;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expression_count`

```
        const std::vector<std::shared_ptr<BaseExpression>> &expression_list = unnest_node->expression_list();
        size_t expression_count = expres...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expression_list`

```
        std::string unnest_expression_str = std::string(intent_size, ' ') + " - unnest expression: [";
        const std::vector<std::shared_ptr<BaseE...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expression_str`

```
    {
        std::string expression_str;
        expression_str.append(std::string(intent_size, ' ')).append(" - expressions: [");
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expression_type`

```
import :base_expression;
import :expression_type;
import :knn_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expressions`

```
        std::string expression_str;
        expression_str.append(std::string(intent_size, ' ')).append(" - expressions: [");
        size_t expr_coun...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `expressions_`

```
        expression_str.append(std::string(intent_size, ' ')).append(" - expressions: [");
        size_t expr_count = project_node->expressions_.size(...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `extra_ddl_info`

```
import select_statement;
import extra_ddl_info;
import column_def;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## F

### `FILE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PROFILES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FILES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PROFILES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FILTER`

```
    if (intent_size != 0) {
        filter_node_header = fmt::format("{}-> FILTER ", std::string(intent_size - 2, ' '));
    } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FLUSH`

```
        flush_header_str = std::string(intent_size - 2, ' ');
        flush_header_str += "-> FLUSH ";
    } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FUNCTION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW FUNCTION";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FVECS`

```
        }
        case CopyFileType::kFVECS: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(fmt::format("{} - ty...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FileType`

```

    switch (import_node->FileType()) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FlushType`

```
    switch (flush_node->flush_type()) {
        case FlushType::kCatalog:
            flush_header_str += "CATALOG (";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `FunctionExpression`

```
        case ExpressionType::kFunction: {
            FunctionExpression *function_expression = (FunctionExpression *)base_expression;
            if ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `file_path`

```
        std::shared_ptr<std::string> path =
            std::make_shared<std::string>(fmt::format("{} - file: {}", std::string(intent_size, ' '), impo...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `file_type`

```
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(fmt::format("{} - type: CSV", st...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `filter`

```
import :logical_project;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `filter_expression_`

```
    // filter expression
    if (knn_scan_node->filter_expression_.get() != nullptr) {
        std::string filter_str = std::string(intent_size, ' ');
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `filter_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalFilter *filter_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `filter_node_header`

```
ExplainLogicalPlan::Explain(const LogicalFilter *filter_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
 ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `filter_str`

```
    // filter expression
    std::string filter_str = std::string(intent_size, ' ');
    filter_str += " - filter: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `filters`

```
        std::string condition_str = std::string(intent_size, ' ');
        condition_str += " - filters: [";

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `flush_header_str`

```
ExplainLogicalPlan::Explain(const LogicalFlush *flush_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
   ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `flush_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalFlush *flush_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `flush_statement`

```
import statement_common;
import flush_statement;
import optimize_statement;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `flush_type`

```

    switch (flush_node->flush_type()) {
        case FlushType::kCatalog:
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `fmt`

```
        if (intent_size != 0) {
            create_header_str = fmt::format("{}-> CREATE SCHEMA ", std::string(intent_size - 2, ' '));
        } else ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `format`

```
        if (intent_size != 0) {
            create_header_str = fmt::format("{}-> CREATE SCHEMA ", std::string(intent_size - 2, ' '));
        } else ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `func_`

```
                // No argument function
                expr_str += function_expression->func_.name();
                expr_str += "()";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `function`

```
import :column_expression;
import :function_expression;
import :between_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `function_expression`

```
import :column_expression;
import :function_expression;
import :between_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `fusion_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalFusion *fusion_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## G

### `GLOBAL`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW GLOBAL VARIABLE ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `GetOutputNames`

```
        output_columns_str += " - output columns: [";
        std::shared_ptr<std::vector<std::string>> output_columns = filter_node->GetOutputNames()...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Group`

```

    // Group by expressions
    if (groups_count != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `GroupTableIndex`

```
        //        std::string group_table_index = std::string(intent_size, ' ') + " - group by table index: #" +
        //        std::to_string(unne...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `get`

```
    }
    if (statement->left_node().get() != nullptr) {
        ExplainLogicalPlan::Explain(statement->left_node().get(), result, intent_size + 2);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `getline`

```
    std::string line;
    while (std::getline(iss, line)) {
        result->emplace_back(std::make_shared<std::string>(std::move(line)));
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `group`

```

    size_t groups_count = unnest_aggregate_node->groups_.size();
    size_t aggregates_count = unnest_aggregate_node->aggregates_.size();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `group_by_expression_str`

```

        std::string group_by_expression_str = std::string(intent_size, ' ') + " - group by: [";
        for (size_t idx = 0; idx < groups_count - 1; ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `group_table_index`

```
        // Group by table index
        //        std::string group_table_index = std::string(intent_size, ' ') + " - group by table index: #" +
     ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `groupby_index_`

```
        group_table_index += " - group by table index: #";
        group_table_index += std::to_string(aggregate_node->groupby_index_);
        result...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `groups`

```

    size_t groups_count = unnest_aggregate_node->groups_.size();
    size_t aggregates_count = unnest_aggregate_node->aggregates_.size();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `groups_`

```

    size_t groups_count = unnest_aggregate_node->groups_.size();
    size_t aggregates_count = unnest_aggregate_node->aggregates_.size();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `groups_count`

```

    size_t groups_count = unnest_aggregate_node->groups_.size();
    size_t aggregates_count = unnest_aggregate_node->aggregates_.size();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## H

### `HISTORY`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW TRANSACTION HISTORY ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `has_value`

```

            if (show_node->segment_id().has_value()) {
                std::string output_columns_str = std::string(intent_size, ' ');
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `have`

```
            if (between_expression->arguments().size() != 3) {
                UnrecoverableError("Between expression should have three arguments.");
...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `header`

```
    {
        std::string create_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## I

### `IMPORT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW IMPORT ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `INDEX`

```
        if (intent_size != 0) {
            create_header_str = std::string(intent_size - 2, ' ') + "-> CREATE INDEX ";
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `INDEXES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW INDEXES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `INSERT`

```
        if (intent_size != 0) {
            insert_header_str = fmt::format("{}-> INSERT ", std::string(intent_size - 2, ' '));
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Import`

```
        }
        case LogicalNodeType::kImport: {
            Explain((LogicalImport *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `InExpression`

```
        case ExpressionType::kIn: {
            InExpression *in_expression = (InExpression *)base_expression;
            expr_str += "IN[";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Index`

```
        }
        case LogicalNodeType::kCreateIndex: {
            Explain((LogicalCreateIndex *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Invalid`

```
    switch (show_node->show_type()) {
        case ShowStmtType::kInvalid: {
            UnrecoverableError("Invalid show statement type");
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `i64`

```
Status
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `idx`

```
        columns_str.append(std::string(intent_size, ' ')).append(" - columns: [");
        for (size_t idx = 0; idx < column_count - 1; ++idx) {
     ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `if`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `implemented`

```
    {
        std::string sql_text = fmt::format("{} - text: Not implemented", std::string(intent_size, ' '));
        result->emplace_back(std::make_...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `import`

```

import :explain_logical_plan;
import :logical_node;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `import_header_str`

```
    {
        std::string import_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `import_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalImport *import_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `in_expression`

```
import :between_expression;
import :in_expression;
import :value_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index`

```
import :logical_create_table;
import :logical_create_index;
import :logical_create_collection;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index_def_str`

```
    {
        std::string index_def_str = std::string(intent_size, ' ') + " - index definition: " + create_node->index_definition()->ToString();
     ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index_definition`

```
    {
        std::string index_def_str = std::string(intent_size, ' ') + " - index definition: " + create_node->index_definition()->ToString();
     ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index_filter_`

```
    filter_str += " - filter: ";
    Explain(index_scan_node->index_filter_.get(), filter_str);
    result->emplace_back(std::make_shared<std::string>...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index_name`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [index_name, table_n...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index_scan_header`

```
                                   i64 intent_size) {
    std::string index_scan_header;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index_scan_node`

```

Status ExplainLogicalPlan::Explain(const LogicalIndexScan *index_scan_node,
                                   std::shared_ptr<std::vector<std::share...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `index_type`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [index_name, index_t...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:explain_logical_plan.impl;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:explain_logical_plan.impl;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `infinity_exception`

```
import :reference_expression;
import :infinity_exception;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `info`

```
import select_statement;
import extra_ddl_info;
import column_def;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `insert`

```
import :logical_drop_view;
import :logical_insert;
import :logical_delete;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `insert_header_str`

```
    {
        std::string insert_header_str;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `insert_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalInsert *insert_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `insert_str`

```
    {
        std::string insert_str;
        insert_str = " - values ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `intent_size`

```
Status
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import knn_expr;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `isn`

```
ExplainLogicalPlan::Explain(const LogicalDropView *drop_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
 ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `iss`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `istringstream`

```
ExplainLogicalPlan::Explain(const LogicalMatch *match_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
   ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## J

### `JOIN`

```
        if (conditions_count == 0) {
            UnrecoverableError("JOIN without any condition.");
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `JSON`

```
        }
        case CopyFileType::kJSON: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(fmt::format("{} - typ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `JSONL`

```
        }
        case CopyFileType::kJSONL: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(fmt::format("{} - ty...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `JoinReference`

```
        }
        join_header += JoinReference::ToString(join_node->join_type_);
        join_header += "(";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `join_header`

```
    {
        std::string join_header;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `join_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalJoin *join_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `join_reference`

```
import column_def;
import join_reference;
import statement_common;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `join_type_`

```
        }
        join_header += JoinReference::ToString(join_node->join_type_);
        join_header += "(";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## K

### `KEY`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> LIST CATALOG KEY ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `KNN`

```
        knn_scan_header = std::string(intent_size - 2, ' ');
        knn_scan_header += "-> KNN SCAN ";
    } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `KnnDistanceType2Str`

```
    distance_type_str += " - distance type: ";
    distance_type_str += KnnExpr::KnnDistanceType2Str(knn_expr_raw->distance_type_);
    result->emplac...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `KnnExpr`

```

    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression().get();
    // Embedding info
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `KnnExpression`

```

    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression().get();
    // Embedding info
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `knn_expr`

```
import :expression_type;
import :knn_expression;
import :aggregate_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `knn_expr_raw`

```

    KnnExpression *knn_expr_raw = knn_scan_node->knn_expression().get();
    // Embedding info
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `knn_expression`

```
import :expression_type;
import :knn_expression;
import :aggregate_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `knn_scan_header`

```
                                   i64 intent_size) {
    std::string knn_scan_header;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `knn_scan_node`

```

Status ExplainLogicalPlan::Explain(const LogicalKnnScan *knn_scan_node,
                                   std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LIMIT`

```
            limit_header = std::string(intent_size - 2, ' ');
            limit_header += "-> LIMIT ";
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LIST`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> LIST CATALOG KEY ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LOG`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW LOGS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LOGS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW LOGS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalAggregate`

```
        case LogicalNodeType::kAggregate: {
            Explain((LogicalAggregate *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalCheck`

```
        case LogicalNodeType::kCheck: {
            Explain((LogicalCheck *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalCreateCollection`

```
        case LogicalNodeType::kCreateCollection: {
            Explain((LogicalCreateCollection *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalCreateIndex`

```
        case LogicalNodeType::kCreateIndex: {
            Explain((LogicalCreateIndex *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalCreateSchema`

```
        case LogicalNodeType::kCreateSchema: {
            Explain((LogicalCreateSchema *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalCreateTable`

```
        case LogicalNodeType::kCreateTable: {
            Explain((LogicalCreateTable *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalCreateView`

```
        case LogicalNodeType::kCreateView: {
            Explain((LogicalCreateView *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalCrossProduct`

```
        case LogicalNodeType::kCrossProduct: {
            Explain((LogicalCrossProduct *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalDelete`

```
        case LogicalNodeType::kDelete:
            Explain((LogicalDelete *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalDropCollection`

```
        case LogicalNodeType::kDropCollection: {
            Explain((LogicalDropCollection *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalDropSchema`

```
        case LogicalNodeType::kDropSchema: {
            Explain((LogicalDropSchema *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalDropTable`

```
        case LogicalNodeType::kDropTable: {
            Explain((LogicalDropTable *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalDropView`

```
        case LogicalNodeType::kDropView: {
            Explain((LogicalDropView *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalExport`

```
        case LogicalNodeType::kExport: {
            Explain((LogicalExport *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalFilter`

```
        case LogicalNodeType::kFilter: {
            Explain((LogicalFilter *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalFlush`

```
        case LogicalNodeType::kFlush: {
            Explain((LogicalFlush *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalFusion`

```
        case LogicalNodeType::kFusion: {
            Explain((LogicalFusion *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalImport`

```
        case LogicalNodeType::kImport: {
            Explain((LogicalImport *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalIndexScan`

```
        case LogicalNodeType::kIndexScan: {
            Explain((LogicalIndexScan *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalInsert`

```
        case LogicalNodeType::kInsert: {
            Explain((LogicalInsert *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalJoin`

```
        case LogicalNodeType::kJoin: {
            Explain((LogicalJoin *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalKnnScan`

```
        case LogicalNodeType::kKnnScan: {
            Explain((LogicalKnnScan *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalLimit`

```
        case LogicalNodeType::kLimit: {
            Explain((LogicalLimit *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalMatch`

```
        case LogicalNodeType::kMatchSparseScan: {
            Explain((LogicalMatchSparseScan *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalMatchSparseScan`

```
        case LogicalNodeType::kMatchSparseScan: {
            Explain((LogicalMatchSparseScan *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalMatchTensorScan`

```
        case LogicalNodeType::kMatchTensorScan: {
            Explain((LogicalMatchTensorScan *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalNode`

```
Status
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalNodeType`

```
    switch (statement->operator_type()) {
        case LogicalNodeType::kAggregate: {
            Explain((LogicalAggregate *)statement, result, inten...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalOptimize`

```
        case LogicalNodeType::kOptimize: {
            Explain((LogicalOptimize *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalProject`

```
        case LogicalNodeType::kProjection: {
            Explain((LogicalProject *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalShow`

```
        case LogicalNodeType::kShow: {
            Explain((LogicalShow *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalSort`

```
        case LogicalNodeType::kSort: {
            Explain((LogicalSort *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalTableScan`

```
        case LogicalNodeType::kTableScan: {
            Explain((LogicalTableScan *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalTop`

```
        case LogicalNodeType::kTop: {
            Explain((LogicalTop *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalUnnest`

```
        case LogicalNodeType::kUnnest: {
            Explain((LogicalUnnest *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalUnnestAggregate`

```
        case LogicalNodeType::kUnnestAggregate: {
            Explain((LogicalUnnestAggregate *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `LogicalUpdate`

```
        case LogicalNodeType::kUpdate:
            Explain((LogicalUpdate *)statement, result, intent_size);
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `left_node`

```
    }
    if (statement->left_node().get() != nullptr) {
        ExplainLogicalPlan::Explain(statement->left_node().get(), result, intent_size + 2);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `limit_expression_`

```
        limit_value_str += " - limit: ";
        Explain(limit_node->limit_expression_.get(), limit_value_str);
        result->emplace_back(std::make...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `limit_header`

```
    {
        std::string limit_header;
        if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `limit_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalLimit *limit_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `limit_value_str`

```
    {
        std::string limit_value_str = std::string(intent_size, ' ');
        limit_value_str += " - limit: ";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `line`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [record_no, parser, ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `list`

```
        insert_str = " - values ";
        size_t value_count = insert_node->value_list().size();
        if (value_count == 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `load`

```

    // TODO: load meta
    return Status::OK();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical`

```

module infinity_core:explain_logical_plan.impl;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_aggregate`

```
import :logical_knn_scan;
import :logical_aggregate;
import :logical_sort;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_check`

```
import :logical_node_type;
import :logical_check;
import :base_expression;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_create_collection`

```
import :logical_create_index;
import :logical_create_collection;
import :logical_create_view;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_create_index`

```
import :logical_create_table;
import :logical_create_index;
import :logical_create_collection;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_create_schema`

```
import :logical_node;
import :logical_create_schema;
import :logical_create_table;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_create_table`

```
import :logical_create_schema;
import :logical_create_table;
import :logical_create_index;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_create_view`

```
import :logical_create_collection;
import :logical_create_view;
import :logical_drop_schema;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_cross_product`

```
import :logical_top;
import :logical_cross_product;
import :logical_join;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_delete`

```
import :logical_insert;
import :logical_delete;
import :logical_update;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_drop_collection`

```
import :logical_drop_table;
import :logical_drop_collection;
import :logical_drop_view;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_drop_schema`

```
import :logical_create_view;
import :logical_drop_schema;
import :logical_drop_table;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_drop_table`

```
import :logical_drop_schema;
import :logical_drop_table;
import :logical_drop_collection;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_drop_view`

```
import :logical_drop_collection;
import :logical_drop_view;
import :logical_insert;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_export`

```
import :logical_import;
import :logical_export;
import :logical_flush;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_filter`

```
import :logical_project;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_flush`

```
import :logical_export;
import :logical_flush;
import :logical_optimize;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_match_sparse_scan;
import :logical_fusion;
import :logical_unnest;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_import`

```
import :logical_show;
import :logical_import;
import :logical_export;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_insert`

```
import :logical_drop_view;
import :logical_insert;
import :logical_delete;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_join`

```
import :logical_cross_product;
import :logical_join;
import :logical_show;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_index_scan;
import :logical_knn_scan;
import :logical_aggregate;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_limit`

```
import :logical_sort;
import :logical_limit;
import :logical_top;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_match`

```
import :logical_optimize;
import :logical_match;
import :logical_match_tensor_scan;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_match_sparse_scan`

```
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
import :logical_fusion;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_match;
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_node`

```
import :explain_logical_plan;
import :logical_node;
import :logical_create_schema;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_unnest_aggregate;
import :logical_node_type;
import :logical_check;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_optimize`

```
import :logical_flush;
import :logical_optimize;
import :logical_match;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_project`

```
import :logical_update;
import :logical_project;
import :logical_filter;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_show`

```
import :logical_join;
import :logical_show;
import :logical_import;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_sort`

```
import :logical_aggregate;
import :logical_sort;
import :logical_limit;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_top`

```
import :logical_limit;
import :logical_top;
import :logical_cross_product;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_unnest`

```
import :logical_fusion;
import :logical_unnest;
import :logical_unnest_aggregate;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_unnest_aggregate`

```
import :logical_unnest;
import :logical_unnest_aggregate;
import :logical_node_type;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `logical_update`

```
import :logical_delete;
import :logical_update;
import :logical_project;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## M

### `MEMINDEX`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW MEMINDEX ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `MEMORY`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW MEMORY ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `More`

```
            if (aggregate_expression->arguments().size() != 1) {
                UnrecoverableError("More than one argument in aggregate function");
 ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `make_shared`

```
        create_header_str += fmt::format("({})", create_node->node_id());
        result->emplace_back(std::make_shared<std::string>(create_header_str...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `match_node`

```
Status
ExplainLogicalPlan::Explain(const LogicalMatch *match_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `match_tensor_node`

```

Status ExplainLogicalPlan::Explain(const LogicalMatchTensorScan *match_tensor_node,
                                   std::shared_ptr<std::vector<st...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `meta`

```

    // TODO: load meta
    return Status::OK();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `move`

```
    while (std::getline(iss, line)) {
        result->emplace_back(std::make_shared<std::string>(std::move(line)));
    }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## N

### `Name`

```
                    insert_str += ", ";
                insert_str += value_expr->Name();
                if (col == column_count - 1)
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Not`

```
    {
        std::string sql_text = fmt::format("{} - text: Not implemented", std::string(intent_size, ' '));
        result->emplace_back(std::make_...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `NotSupport`

```
ExplainLogicalPlan::Explain(const LogicalDropView *drop_node, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
 ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `names_ptr`

```
    {
        size_t column_count = create_node->names_ptr()->size();
        if (column_count == 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `node`

```
import :explain_logical_plan;
import :logical_node;
import :logical_create_schema;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `node_id`

```

        create_header_str += fmt::format("({})", create_node->node_id());
        result->emplace_back(std::make_shared<std::string>(create_header_st...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `nodes`

```
    if (import_node->left_node().get() != nullptr or import_node->right_node().get() != nullptr) {
        UnrecoverableError("Import node have childr...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `now`

```
        case ShowStmtType::kCollections: {
            UnrecoverableError("Show collections are not supported now");
            break;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `nullptr`

```
    }
    if (statement->left_node().get() != nullptr) {
        ExplainLogicalPlan::Explain(statement->left_node().get(), result, intent_size + 2);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## O

### `OBJECT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PERSISTENCE OBJECTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `OBJECTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PERSISTENCE OBJECTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `OPTIMIZE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW OPTIMIZE ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ORDER`

```
        if (order_by_count == 0) {
            UnrecoverableError("ORDER BY without any expression.");
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Output`

```

    // Output column
    {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `object_name`

```
            show_column_table_str += " - table/collection: ";
            show_column_table_str += *(show_node->object_name());
            result->em...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `offset`

```

    if (limit_node->offset_expression_.get() != nullptr) {
        std::string offset_value_str = std::string(intent_size, ' ');
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `offset_expression_`

```

    if (limit_node->offset_expression_.get() != nullptr) {
        std::string offset_value_str = std::string(intent_size, ' ');
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `offset_value_str`

```
    if (limit_node->offset_expression_.get() != nullptr) {
        std::string offset_value_str = std::string(intent_size, ' ');
        offset_value_...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `one`

```
            if (aggregate_expression->arguments().size() != 1) {
                UnrecoverableError("More than one argument in aggregate function");
 ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `operator_type`

```
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
    s...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `optimize_header_str`

```
                                   i64 intent_size) {
    std::string optimize_header_str;
    if (intent_size != 0) {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `optimize_node`

```

Status ExplainLogicalPlan::Explain(const LogicalOptimize *optimize_node,
                                   std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `optimize_statement`

```
import flush_statement;
import optimize_statement;
import show_statement;
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `optimizer`

```
            std::string output_columns_str = std::string(intent_size, ' ');
            output_columns_str += " - output columns: [record_no, parser, ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## P

### `PARQUET`

```
        }
        case CopyFileType::kPARQUET: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(fmt::format("{} - ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `PERSISTENCE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PERSISTENCE FILES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `PRODUCT`

```
            cross_product_header = std::string(intent_size - 2, ' ');
            cross_product_header += "-> CROSS PRODUCT ";
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `PROFILES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW PROFILES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `PROJECT`

```
        if (intent_size != 0) {
            project_header = fmt::format("{}-> PROJECT ", std::string(intent_size - 2, ' '));
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## Q

### `QUERIES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW QUERIES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `QUERY`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW QUERY ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Query`

```

    // Query embedding
    std::string query_embedding = std::string(intent_size + 2, ' ');
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## R

### `ReferenceExpression`

```
        case ExpressionType::kReference: {
            ReferenceExpression *reference_expression = (ReferenceExpression *)base_expression;
           ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## S

### `SCAN`

```
        table_scan_header = std::string(intent_size - 2, ' ');
        table_scan_header += "-> TABLE SCAN ";
    } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SCHEMA`

```
        if (intent_size != 0) {
            create_header_str = fmt::format("{}-> CREATE SCHEMA ", std::string(intent_size - 2, ' '));
        } else ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SEGMENT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW INDEX SEGMENT ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SEGMENTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SEGMENTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SESSION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SESSION VARIABLE ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SHOW`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW DATABASE ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SNAPSHOT`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SNAPSHOTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SNAPSHOTS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SNAPSHOTS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SORT`

```
            sort_header = std::string(intent_size - 2, ' ');
            sort_header += "-> SORT ";
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SYSTEM`

```
                check_ptr = std::string(intent_size - 2, ' ');
                check_ptr += "-> CHECK SYSTEM ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Schema`

```
        }
        case LogicalNodeType::kCreateSchema: {
            Explain((LogicalCreateSchema *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `SelectStatement`

```
            sort_expression_str += " ";
            sort_expression_str += SelectStatement::ToString(sort_node->order_by_types_[idx]);
            sor...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Show`

```
        }
        case LogicalNodeType::kShow: {
            Explain((LogicalShow *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ShowStmtType`

```
    switch (show_node->show_type()) {
        case ShowStmtType::kInvalid: {
            UnrecoverableError("Invalid show statement type");
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Status`

```

Status
ExplainLogicalPlan::Explain(const LogicalNode *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size)...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## T

### `TABLE`

```
        if (intent_size != 0) {
            create_header_str = fmt::format("{}-> CREATE TABLE ", std::string(intent_size - 2, ' '));
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `TABLES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW TABLES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `THEN`

```

                expr_str += " THEN(";
                Explain(check.then_expr_.get(), expr_str);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `TODO`

```

    // TODO: load meta
    return Status::OK();
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `TOP`

```
        if (intent_size != 0) {
            top_header = std::string(intent_size - 2, ' ') + "-> TOP ";
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `TRANSACTION`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW TRANSACTIONS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `TRANSACTIONS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW TRANSACTIONS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Table`

```
            break;
        case LogicalNodeType::kCreateTable: {
            Explain((LogicalCreateTable *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `TableAlias`

```
    table_name += " - table name: ";
    table_name += table_scan_node->TableAlias();
    table_name += "(";
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `TableIndex`

```
    //        std::string aggregate_table_index =
    //            std::string(intent_size, ' ') + " - aggregate table index: #" + std::to_string(unn...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Text`

```

    // Text
    {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ToString`

```
        for (size_t idx = 0; idx < column_count - 1; ++idx) {
            columns_str.append(columns[idx]->ToString()).append(", ");
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Type`

```
    switch (statement->operator_type()) {
        case LogicalNodeType::kAggregate: {
            Explain((LogicalAggregate *)statement, result, inten...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## U

### `UNNEST`

```
    if (intent_size != 0) {
        unnest_node_header_str = fmt::format("{}-> UNNEST ", std::string(intent_size - 2, ' '));
    } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Unary`

```
            if (function_expression->arguments().size() == 1) {
                // Unary function
                expr_str += function_expression->fun...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Unexpected`

```
        default: {
            UnrecoverableError("Unexpected logical node type");
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Unnest`

```
        }
        case LogicalNodeType::kUnnest: {
            Explain((LogicalUnnest *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unexpected logical node type");
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError("Unsupported expression type");
        }
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## V

### `VARIABLE`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SESSION VARIABLE ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `VARIABLES`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW SESSION VARIABLES ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `VIEW`

```
        if (intent_size != 0) {
            create_header_str = fmt::format("{}-> CREATE VIEW ", std::string(intent_size - 2, ' '));
        } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `VIEWS`

```
                show_str = std::string(intent_size - 2, ' ');
                show_str += "-> SHOW VIEWS ";
            } else {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `ValueExpression`

```
        case ExpressionType::kValue: {
            ValueExpression *value_expression = (ValueExpression *)base_expression;
            expr_str += val...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Values`

```

    // Values
    {
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `View`

```
        }
        case LogicalNodeType::kCreateView: {
            Explain((LogicalCreateView *)statement, result, intent_size);
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `WHEN`

```
                auto &check = case_expression->CaseExpr()[idx];
                expr_str += " WHEN(";
                Explain(check.when_expr_.get(), ...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


## Y

### `Yes`

```
            std::shared_ptr<std::string> header =
                std::make_shared<std::string>(fmt::format("{} - header: {}", std::string(intent_size...
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_logical_plan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
