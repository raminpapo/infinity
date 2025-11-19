# Keywords Index: explain_ast_impl.cpp

**Source:** `src/planner/explain_ast_impl.cpp`
**Total Keywords:** 411

---


## A

### `ALL`

```
            case SetOperatorType::kUnionAll: {
                std::string union_all_str = std::string(intent_size, ' ') + "UNION ALL: ";
            ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ALLOCATION`

```
        case ShowStmtType::kMemoryAllocation: {
            result->emplace_back(std::make_shared<std::string>("SHOW MEMORY ALLOCATION"));
           ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Ascending`

```
            if (order_expr->type_ == OrderType::kAsc) {
                order_str += " Ascending, ";
            } else {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `alias`

```
                               i64 intent_size,
                               std::shared_ptr<std::string> alias_ptr) {
    Status status = Status::O...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `alias_`

```
                               i64 intent_size,
                               std::shared_ptr<std::string> alias_ptr) {
    Status status = Status::O...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `alias_ptr`

```
                               i64 intent_size,
                               std::shared_ptr<std::string> alias_ptr) {
    Status status = Status::O...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `alias_str`

```
                auto *with_expr = select_statement->with_exprs_->at(idx);
                std::shared_ptr<std::string> alias_str = std::make_shared<st...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `any`

```
            if (column_count == 0) {
                UnrecoverableError("Table definition without any columns");
            }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `auto`

```
            result->emplace_back(std::make_shared<std::string>(create_schema));
            auto *schema_info = (CreateSchemaInfo *)create_statement->...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BLOCK`

```
        case ShowStmtType::kBlocks: {
            result->emplace_back(std::make_shared<std::string>("SHOW BLOCKS: "));
            intent_size += 2;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BLOCKS`

```
        case ShowStmtType::kBlocks: {
            result->emplace_back(std::make_shared<std::string>("SHOW BLOCKS: "));
            intent_size += 2;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BUFFER`

```
        case ShowStmtType::kBuffer: {
            result->emplace_back(std::make_shared<std::string>("SHOW BUFFER"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BVECS`

```
        }
        case CopyFileType::kBVECS: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_s...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BaseStatement`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BaseTableReference`

```

Status ExplainAST::BuildBaseTableRef(const BaseTableReference *base_table_ref,
                                     std::shared_ptr<std::vector<std::...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildBaseTableRef`

```

    status = BuildBaseTableRef(select_statement->table_ref_, result, intent_size);
    if (!status.ok()) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildCheck`

```
Status
ExplainAST::BuildCheck(const CheckStatement *check_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildCopy`

```
        case StatementType::kCopy: {
            return BuildCopy((CopyStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildCreate`

```
        case StatementType::kCreate: {
            return BuildCreate((CreateStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildDrop`

```
        case StatementType::kDrop: {
            return BuildDrop((DropStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildFlush`

```
        case StatementType::kFlush: {
            return BuildFlush((FlushStatement *)statement, stmt_string, intent_size);
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildInsert`

```
        case StatementType::kInsert: {
            return BuildInsert((InsertStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildOptimize`

```
Status
ExplainAST::BuildOptimize(const OptimizeStatement *optimize_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64)...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildSelect`

```
        case StatementType::kSelect: {
            return BuildSelect((SelectStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `BuildShow`

```
        case StatementType::kShow: {
            return BuildShow((ShowStatement *)statement, stmt_string, intent_size);
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `back`

```
            std::string create_schema = std::string(intent_size, ' ') + "CREATE SCHEMA: ";
            result->emplace_back(std::make_shared<std::stri...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `base_statement`

```
import statement_common;
import base_statement;
import select_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `base_table_ref`

```
import drop_table_info;
import base_table_reference;
import cross_product_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `base_table_reference`

```
import drop_table_info;
import base_table_reference;
import cross_product_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `block`

```
            result->emplace_back(std::make_shared<std::string>(segment_info));
            std::string block_info = std::string(intent_size, ' ') + "b...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `block_id_`

```
            result->emplace_back(std::make_shared<std::string>(segment_info));
            std::string block_info = std::string(intent_size, ' ') + "b...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `block_info`

```
            result->emplace_back(std::make_shared<std::string>(segment_info));
            std::string block_info = std::string(intent_size, ' ') + "b...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `break`

```
        case StatementType::kUpdate:
            break;
        case StatementType::kDelete:
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## C

### `CACHE`

```
        case ShowStmtType::kListCaches: {
            result->emplace_back(std::make_shared<std::string>("LIST CACHES"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CACHES`

```
        case ShowStmtType::kListCaches: {
            result->emplace_back(std::make_shared<std::string>("LIST CACHES"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CATALOG`

```
        case ShowStmtType::kCatalog: {
            result->emplace_back(std::make_shared<std::string>("SHOW CATALOG"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CHECK`

```
        case ShowStmtType::kListCheckpoint: {
            result->emplace_back(std::make_shared<std::string>("LIST CHECKPOINT"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CHECKPOINT`

```
        case ShowStmtType::kListCheckpoint: {
            result->emplace_back(std::make_shared<std::string>("LIST CHECKPOINT"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CHUNK`

```
        case ShowStmtType::kIndexChunks: {
            result->emplace_back(std::make_shared<std::string>("SHOW INDEX CHUNKS: "));
            intent_...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CHUNKS`

```
        case ShowStmtType::kIndexChunks: {
            result->emplace_back(std::make_shared<std::string>("SHOW INDEX CHUNKS: "));
            intent_...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CLEAN`

```
        case ShowStmtType::kListClean: {
            result->emplace_back(std::make_shared<std::string>("LIST CLEAN"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `COLLECTION`

```
        case DDLType::kCollection: {
            std::string create_collection = std::string(intent_size, ' ') + "CREATE COLLECTION: ";
            re...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `COLUMN`

```
        case ShowStmtType::kColumns: {
            result->emplace_back(std::make_shared<std::string>("SHOW COLUMNS: "));
            intent_size += 2...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `COLUMNS`

```
        case ShowStmtType::kColumns: {
            result->emplace_back(std::make_shared<std::string>("SHOW COLUMNS: "));
            intent_size += 2...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `COMPACT`

```
        case ShowStmtType::kListCompact: {
            result->emplace_back(std::make_shared<std::string>("LIST COMPACT"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CONFIG`

```
        case ShowStmtType::kConfigs: {
            result->emplace_back(std::make_shared<std::string>("SHOW CONFIGS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CONFIGS`

```
        case ShowStmtType::kConfigs: {
            result->emplace_back(std::make_shared<std::string>("SHOW CONFIGS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CREATE`

```
        case DDLType::kDatabase: {
            std::string create_schema = std::string(intent_size, ' ') + "CREATE SCHEMA: ";
            result->empl...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CSR`

```
        }
        case CopyFileType::kCSR: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_siz...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CSV`

```
    switch (copy_statement->copy_file_type_) {
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_share...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CheckStatement`

```
Status
ExplainAST::BuildCheck(const CheckStatement *check_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_si...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CheckStmtType`

```
    switch (check_statement->check_type_) {
        case CheckStmtType::kSystem: {
            result->emplace_back(std::make_shared<std::string>("CHE...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Column`

```
        if (column_count && column_count != insert_row_expr->values_.size()) {
            RecoverableError(Status::SyntaxError("Column count and valu...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ConflictTypeToStr`

```
            result->emplace_back(std::make_shared<std::string>(schema_name));
            std::string conflict = std::string(intent_size, ' ') + "conf...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Constraints`

```
            if (constraint_count > 0) {
                std::string constraints_str = "Constraints: (";
                for (size_t idx = 0; idx < con...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CopyFileType`

```
    switch (copy_statement->copy_file_type_) {
        case CopyFileType::kCSV: {
            std::shared_ptr<std::string> file_type = std::make_share...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CopyStatement`

```
        case StatementType::kCopy: {
            return BuildCopy((CopyStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CreateCollectionInfo`

```
            result->emplace_back(std::make_shared<std::string>(create_collection));
            auto *collection_info = (CreateCollectionInfo *)create...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CreateSchemaInfo`

```
            result->emplace_back(std::make_shared<std::string>(create_schema));
            auto *schema_info = (CreateSchemaInfo *)create_statement->...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CreateStatement`

```
        case StatementType::kCreate: {
            return BuildCreate((CreateStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CreateTableInfo`

```
            result->emplace_back(std::make_shared<std::string>(create_table));
            auto *table_info = (CreateTableInfo *)create_statement->cre...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `CrossProductReference`

```
            from_str = std::string(intent_size, ' ') + "cross product";
            auto *cross_product_ref = (CrossProductReference *)base_table_ref;...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `case`

```
    switch (statement->Type()) {
        case StatementType::kSelect: {
            return BuildSelect((SelectStatement *)statement, stmt_string, inte...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `check_statement`

```
import optimize_statement;
import check_statement;
import parsed_expr;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `check_type_`

```
ExplainAST::BuildCheck(const CheckStatement *check_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
 ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `chunk`

```
            result->emplace_back(std::make_shared<std::string>(index_segment));
            std::string index_chunk = std::string(intent_size, ' ') + ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `chunk_id_`

```
            result->emplace_back(std::make_shared<std::string>(index_segment));
            std::string index_chunk = std::string(intent_size, ' ') + ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `collection_info`

```
import create_index_info;
import create_collection_info;
import drop_collection_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `collection_name`

```
            result->emplace_back(std::make_shared<std::string>(schema_name));
            std::string collection_name = std::string(intent_size, ' ') ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `collection_name_`

```
            result->emplace_back(std::make_shared<std::string>(schema_name));
            std::string collection_name = std::string(intent_size, ' ') ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `collections`

```
        case ShowStmtType::kCollections: {
            Status::NotSupport("Show collections");
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `column`

```
            result->emplace_back(std::make_shared<std::string>(conflict));
            std::string column_names = std::string(intent_size, ' ') + "col...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `column_alias_array_`

```
                from_str += " AS " + std::string(cross_product_ref->alias_->alias_);
                if (cross_product_ref->alias_->column_alias_array...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `column_count`

```

            size_t column_count = table_info->column_defs_.size();
            if (column_count == 0) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `column_defs_`

```

            size_t column_count = table_info->column_defs_.size();
            if (column_count == 0) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `column_id_`

```
            result->emplace_back(std::make_shared<std::string>(block_info));
            std::string column_info = std::string(intent_size, ' ') + "co...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `column_info`

```
            result->emplace_back(std::make_shared<std::string>(block_info));
            std::string column_info = std::string(intent_size, ' ') + "co...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `column_names`

```
            result->emplace_back(std::make_shared<std::string>(conflict));
            std::string column_names = std::string(intent_size, ' ') + "col...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `columns`

```
            result->emplace_back(std::make_shared<std::string>(conflict));
            std::string column_names = std::string(intent_size, ' ') + "col...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `columns_`

```
        auto *insert_row_expr = insert_statement->insert_rows_.at(idx).get();
        size_t column_count = insert_row_expr->columns_.size();
        ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `condition_`

```
            auto *join_reference = (JoinReference *)base_table_ref;
            from_str = std::string(intent_size, ' ') + "table join on: " + join_re...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `conflict`

```
            result->emplace_back(std::make_shared<std::string>(schema_name));
            std::string conflict = std::string(intent_size, ' ') + "conf...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `conflict_type_`

```
            result->emplace_back(std::make_shared<std::string>(schema_name));
            std::string conflict = std::string(intent_size, ' ') + "conf...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `const`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `constraint_count`

```

            size_t constraint_count = table_info->constraints_.size();
            if (constraint_count > 0) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `constraints_`

```

            size_t constraint_count = table_info->constraints_.size();
            if (constraint_count > 0) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `constraints_str`

```
            if (constraint_count > 0) {
                std::string constraints_str = "Constraints: (";
                for (size_t idx = 0; idx < con...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `copy_file_type_`

```

    switch (copy_statement->copy_file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `copy_from_`

```
ExplainAST::BuildCopy(const CopyStatement *copy_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
    ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `copy_statement`

```
import select_statement;
import copy_statement;
import insert_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `count`

```

            size_t column_count = table_info->column_defs_.size();
            if (column_count == 0) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create`

```
import insert_statement;
import create_statement;
import drop_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_collection`

```
import create_index_info;
import create_collection_info;
import drop_collection_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_collection_info`

```
import create_index_info;
import create_collection_info;
import drop_collection_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_index_info`

```
import create_table_info;
import create_index_info;
import create_collection_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_info_`

```
            result->emplace_back(std::make_shared<std::string>(create_schema));
            auto *schema_info = (CreateSchemaInfo *)create_statement->...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_schema`

```
import extra_ddl_info;
import create_schema_info;
import create_table_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_schema_info`

```
import extra_ddl_info;
import create_schema_info;
import create_table_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_statement`

```
import insert_statement;
import create_statement;
import drop_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_table`

```
import create_schema_info;
import create_table_info;
import create_index_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `create_table_info`

```
import create_schema_info;
import create_table_info;
import create_index_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `cross`

```
import base_table_reference;
import cross_product_reference;
import join_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `cross_product_ref`

```
import base_table_reference;
import cross_product_reference;
import join_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `cross_product_reference`

```
import base_table_reference;
import cross_product_reference;
import join_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## D

### `DATA`

```
        case ShowStmtType::kDatabase: {
            result->emplace_back(std::make_shared<std::string>("SHOW DATABASE: "));
            intent_size +=...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DATABASE`

```
        case ShowStmtType::kDatabase: {
            result->emplace_back(std::make_shared<std::string>("SHOW DATABASE: "));
            intent_size +=...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DATABASES`

```
        case ShowStmtType::kDatabases: {
            result->emplace_back(std::make_shared<std::string>("SHOW DATABASES"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DDL`

```
    switch (create_statement->ddl_type()) {
        case DDLType::kInvalid: {
            UnrecoverableError("Invalid DDL type.");
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DDLType`

```
    switch (create_statement->ddl_type()) {
        case DDLType::kInvalid: {
            UnrecoverableError("Invalid DDL type.");
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DROP`

```
        case DDLType::kDatabase: {
            std::string drop_schema = std::string(intent_size, ' ') + "DROP SCHEMA: ";
            result->emplace_...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Descending`

```
            } else {
                order_str += " Descending, ";
            }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DropCollectionInfo`

```
            result->emplace_back(std::make_shared<std::string>(drop_collection));
            auto *collection_info = (DropCollectionInfo *)drop_state...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DropSchemaInfo`

```
            result->emplace_back(std::make_shared<std::string>(drop_schema));
            auto *schema_info = (DropSchemaInfo *)drop_statement->drop_i...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DropStatement`

```
        case StatementType::kDrop: {
            return BuildDrop((DropStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `DropTableInfo`

```
            result->emplace_back(std::make_shared<std::string>(drop_table));
            auto *table_info = (DropTableInfo *)drop_statement->drop_info...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `database`

```
            intent_size += 2;
            std::string schema_name = std::string(intent_size, ' ') + "database: " + table_info->schema_name_;
         ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `db_name_`

```
            auto *table_reference = (TableReference *)base_table_ref;
            if (!table_reference->db_name_.empty()) {
                from_str +...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ddl_type`

```

    switch (create_statement->ddl_type()) {
        case DDLType::kInvalid: {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Unexpected statement type");
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `definition`

```
            if (column_count == 0) {
                UnrecoverableError("Table definition without any columns");
            }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `delimiter`

```

            std::shared_ptr<std::string> delimiter =
                std::make_shared<std::string>(std::string(intent_size, ' ') + "delimiter: " + co...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `delimiter_`

```
            std::shared_ptr<std::string> delimiter =
                std::make_shared<std::string>(std::string(intent_size, ' ') + "delimiter: " + cop...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_collection`

```
import create_collection_info;
import drop_collection_info;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_collection_info`

```
import create_collection_info;
import drop_collection_info;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_info_`

```
            result->emplace_back(std::make_shared<std::string>(drop_schema));
            auto *schema_info = (DropSchemaInfo *)drop_statement->drop_i...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_schema`

```

import drop_schema_info;
import drop_table_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_schema_info`

```

import drop_schema_info;
import drop_table_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_statement`

```
import create_statement;
import drop_statement;
import show_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_table`

```
import drop_schema_info;
import drop_table_info;
import base_table_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `drop_table_info`

```
import drop_schema_info;
import drop_table_info;
import base_table_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## E

### `EXCEPT`

```
            case SetOperatorType::kExcept: {
                std::string except_str = std::string(intent_size, ' ') + "EXCEPT: ";
                resu...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `EXECUTE`

```
        case StatementType::kExecute:
            return Status::NotSupport("Explain EXECUTE statement isn't supported.");
        case StatementType:...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `EXPORT`

```
    } else {
        // EXPORT
        result->emplace_back(std::make_shared<std::string>("EXPORT DATA:"));
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Explain`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ExplainAST`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `else`

```
            values += "), values: (";
        } else {
            values += "values: (";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `emplace_back`

```
            std::string create_schema = std::string(intent_size, ' ') + "CREATE SCHEMA: ";
            result->emplace_back(std::make_shared<std::stri...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `empty`

```
    if (row_count == 0) {
        UnrecoverableError("Insert rows list is empty");
    }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `except_str`

```
            case SetOperatorType::kExcept: {
                std::string except_str = std::string(intent_size, ' ') + "EXCEPT: ";
                resu...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `explain_ast`

```

module infinity_core:explain_ast.impl;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `export`

```
            if (!copy_statement->copy_from_) {
                // export
                std::shared_ptr<std::string> offset =
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `expr_`

```

    if (select_statement->where_expr_ != nullptr) {
        std::string filter_str = std::string(intent_size, ' ') + "filter: " + select_statement->w...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `expression`

```
        if (highlight_count == 0) {
            UnrecoverableError("No highlight expression");
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `extra_ddl_info`

```
import parsed_expr;
import extra_ddl_info;
import create_schema_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## F

### `FILE`

```
        case ShowStmtType::kCatalogToFile: {
            result->emplace_back(std::make_shared<std::string>("SHOW CATALOG TO FILE"));
            brea...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `FILES`

```
        case ShowStmtType::kPersistenceFiles: {
            result->emplace_back(std::make_shared<std::string>("SHOW PERSISTENCE FILES"));
           ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `FLUSH`

```
        case FlushType::kCatalog:
            result->emplace_back(std::make_shared<std::string>("FLUSH CATALOG"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `FUNCTION`

```
        case ShowStmtType::kFunction: {
            result->emplace_back(std::make_shared<std::string>("SHOW FUNCTION"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `FVECS`

```
        }
        case CopyFileType::kFVECS: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_s...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `FlushStatement`

```
        case StatementType::kFlush: {
            return BuildFlush((FlushStatement *)statement, stmt_string, intent_size);
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `FlushType`

```
    switch (flush_statement->type_) {
        case FlushType::kCatalog:
            result->emplace_back(std::make_shared<std::string>("FLUSH CATALOG"...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `file_path_`

```

    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(intent_size, ' ') + "file: " + copy_statement->file_path_);
    res...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `file_type`

```

    switch (copy_statement->copy_file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `filter`

```
    if (select_statement->where_expr_ != nullptr) {
        std::string filter_str = std::string(intent_size, ' ') + "filter: " + select_statement->wh...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `filter_str`

```
    if (select_statement->where_expr_ != nullptr) {
        std::string filter_str = std::string(intent_size, ' ') + "filter: " + select_statement->wh...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `flush_statement`

```
import show_statement;
import flush_statement;
import optimize_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `fmt`

```
                std::shared_ptr<std::string> offset =
                    std::make_shared<std::string>(std::string(intent_size, ' ') + fmt::format("o...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `format`

```
                std::shared_ptr<std::string> offset =
                    std::make_shared<std::string>(std::string(intent_size, ' ') + fmt::format("o...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `from_str`

```
                                     i64 intent_size) {
    std::string from_str;
    switch (base_table_ref->type_) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## G

### `GLOBAL`

```
        case ShowStmtType::kGlobalVariable: {
            result->emplace_back(std::make_shared<std::string>("SHOW GLOBAL VARIABLE"));
            bre...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `get`

```
            result->emplace_back(std::make_shared<std::string>(create_schema));
            auto *schema_info = (CreateSchemaInfo *)create_statement->...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `group_by`

```

    if (select_statement->group_by_list_ != nullptr) {
        std::string group_by = std::string(intent_size, ' ') + "groupby: ";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `group_by_list_`

```

    if (select_statement->group_by_list_ != nullptr) {
        std::string group_by = std::string(intent_size, ' ') + "groupby: ";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `group_count`

```
        std::string group_by = std::string(intent_size, ' ') + "groupby: ";
        size_t group_count = select_statement->group_by_list_->size();
   ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `groupby`

```
    if (select_statement->group_by_list_ != nullptr) {
        std::string group_by = std::string(intent_size, ' ') + "groupby: ";
        size_t grou...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## H

### `HISTORY`

```
        case ShowStmtType::kTransactionHistory: {
            result->emplace_back(std::make_shared<std::string>("SHOW TRANSACTION HISTORY"));
       ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `has`

```
                if (cross_product_ref->alias_->column_alias_array_ != nullptr) {
                    Status status = Status::SyntaxError("Table refere...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `having`

```

    if (select_statement->having_expr_ != nullptr) {
        std::string having_str = std::string(intent_size, ' ') + "having: " + select_statement->...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `having_expr_`

```

    if (select_statement->having_expr_ != nullptr) {
        std::string having_str = std::string(intent_size, ' ') + "having: " + select_statement->...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `having_str`

```
    if (select_statement->having_expr_ != nullptr) {
        std::string having_str = std::string(intent_size, ' ') + "having: " + select_statement->h...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `header`

```

            std::shared_ptr<std::string> header =
                std::make_shared<std::string>(std::string(intent_size, ' ') + "header: " + (copy_st...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `header_`

```
            std::shared_ptr<std::string> header =
                std::make_shared<std::string>(std::string(intent_size, ' ') + "header: " + (copy_sta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `highlight`

```

    if (select_statement->highlight_list_ != nullptr) {
        std::string highlight_str = std::string(intent_size, ' ') + "highlight: ";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `highlight_count`

```
        std::string highlight_str = std::string(intent_size, ' ') + "highlight: ";
        size_t highlight_count = select_statement->highlight_list_-...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `highlight_list_`

```

    if (select_statement->highlight_list_ != nullptr) {
        std::string highlight_str = std::string(intent_size, ' ') + "highlight: ";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `highlight_str`

```
    if (select_statement->highlight_list_ != nullptr) {
        std::string highlight_str = std::string(intent_size, ' ') + "highlight: ";
        siz...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## I

### `IMPORT`

```
        case ShowStmtType::kListImport: {
            result->emplace_back(std::make_shared<std::string>("LIST IMPORT"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `INDEX`

```
        case ShowStmtType::kIndex: {
            result->emplace_back(std::make_shared<std::string>("SHOW INDEX: "));
            intent_size += 2;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `INDEXES`

```
        case ShowStmtType::kIndexes: {
            result->emplace_back(std::make_shared<std::string>("SHOW INDEXES: "));
            intent_size += 2...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `INSERT`

```
                               i64 intent_size) {
    result->emplace_back(std::make_shared<std::string>("INSERT: "));
    intent_size += 2;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `INTERSECT`

```
            case SetOperatorType::kIntersect: {
                std::string intersect_str = std::string(intent_size, ' ') + "INTERSECT: ";
           ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Insert`

```
        }
        case StatementType::kInsert: {
            return BuildInsert((InsertStatement *)statement, stmt_string, intent_size);
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `InsertStatement`

```
        case StatementType::kInsert: {
            return BuildInsert((InsertStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Invalid`

```
    switch (create_statement->ddl_type()) {
        case DDLType::kInvalid: {
            UnrecoverableError("Invalid DDL type.");
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `i64`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `idx`

```

            for (size_t idx = 0; idx < column_count - 1; ++idx) {
                column_names += table_info->column_defs_[idx]->ToString() + ", ";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `idx2`

```
            values += "columns: (";
            for (size_t idx2 = 0; idx2 < column_count; ++idx2) {
                if (idx2) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `import`

```

import :explain_ast;
import :status;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `index`

```
import create_table_info;
import create_index_info;
import create_collection_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `index_chunk`

```
            result->emplace_back(std::make_shared<std::string>(index_segment));
            std::string index_chunk = std::string(intent_size, ' ') + ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `index_name`

```
            result->emplace_back(std::make_shared<std::string>(table_name));
            std::string index_name = std::string(intent_size, ' ') + "ind...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `index_name_`

```
            result->emplace_back(std::make_shared<std::string>(table_name));
            std::string index_name = std::string(intent_size, ' ') + "ind...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `index_segment`

```
            result->emplace_back(std::make_shared<std::string>(index_name));
            std::string index_segment = std::string(intent_size, ' ') + "...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:explain_ast.impl;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:explain_ast.impl;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `insert`

```
import copy_statement;
import insert_statement;
import create_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `insert_row_expr`

```
            values += ", ";
        auto *insert_row_expr = insert_statement->insert_rows_.at(idx).get();
        size_t column_count = insert_row_exp...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `insert_rows_`

```
    std::string values = std::string(intent_size, ' ') + "insert rows: (";
    const size_t row_count = insert_statement->insert_rows_.size();
    if ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `insert_statement`

```
import copy_statement;
import insert_statement;
import create_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `intent_size`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `intersect_str`

```
            case SetOperatorType::kIntersect: {
                std::string intersect_str = std::string(intent_size, ' ') + "INTERSECT: ";
           ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `isn`

```
        case StatementType::kPrepare:
            return Status::NotSupport("Explain PREPARE statement isn't supported.");
        case StatementType:...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## J

### `JSON`

```
        }
        case CopyFileType::kJSON: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_si...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `JSONL`

```
        }
        case CopyFileType::kJSONL: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent_s...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `JoinReference`

```

            auto *join_reference = (JoinReference *)base_table_ref;
            from_str = std::string(intent_size, ' ') + "table join on: " + join_r...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `join`

```
import cross_product_reference;
import join_reference;
import subquery_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `join_reference`

```
import cross_product_reference;
import join_reference;
import subquery_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## K

### `KEY`

```
        case ShowStmtType::kListCatalogKey: {
            result->emplace_back(std::make_shared<std::string>("LIST CATALOG KEY"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `LIST`

```
        case ShowStmtType::kListCatalogKey: {
            result->emplace_back(std::make_shared<std::string>("LIST CATALOG KEY"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `LOG`

```
        case ShowStmtType::kLogs: {
            result->emplace_back(std::make_shared<std::string>("SHOW LOGS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `LOGS`

```
        case ShowStmtType::kLogs: {
            result->emplace_back(std::make_shared<std::string>("SHOW LOGS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `left_`

```
            intent_size += 2;
            BuildBaseTableRef(join_reference->left_, result, intent_size);
            BuildBaseTableRef(join_reference-...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `limit_`

```

    if (select_statement->limit_expr_) {
        std::string limit_str = std::string(intent_size, ' ') + "limit: " + select_statement->limit_expr_->T...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `limit_expr_`

```

    if (select_statement->limit_expr_) {
        std::string limit_str = std::string(intent_size, ' ') + "limit: " + select_statement->limit_expr_->T...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `limit_str`

```
    if (select_statement->limit_expr_) {
        std::string limit_str = std::string(intent_size, ' ') + "limit: " + select_statement->limit_expr_->To...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `list`

```
    if (row_count == 0) {
        UnrecoverableError("Insert rows list is empty");
    }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## M

### `MEMINDEX`

```
        case ShowStmtType::kMemIndex: {
            result->emplace_back(std::make_shared<std::string>("SHOW MEMINDEX"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `MEMORY`

```
        case ShowStmtType::kMemory: {
            result->emplace_back(std::make_shared<std::string>("SHOW MEMORY"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `make_shared`

```
            std::string create_schema = std::string(intent_size, ' ') + "CREATE SCHEMA: ";
            result->emplace_back(std::make_shared<std::stri...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `mismatch`

```
        if (column_count && column_count != insert_row_expr->values_.size()) {
            RecoverableError(Status::SyntaxError("Column count and valu...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `module`

```

module infinity_core:explain_ast.impl;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## N

### `Not`

```
        case StatementType::kPrepare:
            return Status::NotSupport("Explain PREPARE statement isn't supported.");
        case StatementType:...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `NotSupport`

```
        case StatementType::kPrepare:
            return Status::NotSupport("Explain PREPARE statement isn't supported.");
        case StatementType:...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `nested_select_`

```
    intent_size -= 2;
    if (select_statement->nested_select_ != nullptr) {
        switch (select_statement->set_op_) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `nullptr`

```
    Status status = Status::OK();
    if (alias_ptr.get() != nullptr) {
        std::string select_str = std::string(intent_size, ' ') + "SELECT AS " ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## O

### `OBJECT`

```
        case ShowStmtType::kPersistenceObjects: {
            result->emplace_back(std::make_shared<std::string>("SHOW PERSISTENCE OBJECTS"));
       ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `OBJECTS`

```
        case ShowStmtType::kPersistenceObjects: {
            result->emplace_back(std::make_shared<std::string>("SHOW PERSISTENCE OBJECTS"));
       ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `OPTIMIZE`

```
        case ShowStmtType::kListOptimize: {
            result->emplace_back(std::make_shared<std::string>("LIST OPTIMIZE"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `OptimizeStatement`

```
Status
ExplainAST::BuildOptimize(const OptimizeStatement *optimize_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64)...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `OrderByExpr`

```
        for (size_t idx = 0; idx < order_count - 1; ++idx) {
            OrderByExpr *order_expr = select_statement->order_by_list_->at(idx);
        ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `OrderType`

```
            order_str += order_expr->expr_->ToString();
            if (order_expr->type_ == OrderType::kAsc) {
                order_str += " Ascendi...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `offset`

```

    if (select_statement->offset_expr_) {
        std::string offset_str = std::string(intent_size, ' ') + "offset: " + select_statement->offset_expr...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `offset_`

```

    if (select_statement->offset_expr_) {
        std::string offset_str = std::string(intent_size, ' ') + "offset: " + select_statement->offset_expr...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `offset_expr_`

```

    if (select_statement->offset_expr_) {
        std::string offset_str = std::string(intent_size, ' ') + "offset: " + select_statement->offset_expr...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `offset_str`

```
    if (select_statement->offset_expr_) {
        std::string offset_str = std::string(intent_size, ' ') + "offset: " + select_statement->offset_expr_...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `optimize_statement`

```
import flush_statement;
import optimize_statement;
import check_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `order_by_list_`

```

    if (select_statement->order_by_list_ != nullptr) {
        std::string order_str = std::string(intent_size, ' ') + "groupby: ";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `order_count`

```
        std::string order_str = std::string(intent_size, ' ') + "groupby: ";
        size_t order_count = select_statement->order_by_list_->size();
  ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `order_expr`

```
        for (size_t idx = 0; idx < order_count - 1; ++idx) {
            OrderByExpr *order_expr = select_statement->order_by_list_->at(idx);
        ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `order_str`

```
    if (select_statement->order_by_list_ != nullptr) {
        std::string order_str = std::string(intent_size, ' ') + "groupby: ";
        size_t ord...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## P

### `PARQUET`

```
        }
        case CopyFileType::kPARQUET: {
            std::shared_ptr<std::string> file_type = std::make_shared<std::string>(std::string(intent...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `PERSISTENCE`

```
        case ShowStmtType::kPersistenceFiles: {
            result->emplace_back(std::make_shared<std::string>("SHOW PERSISTENCE FILES"));
           ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `PREPARE`

```
        case StatementType::kPrepare:
            return Status::NotSupport("Explain PREPARE statement isn't supported.");
        case StatementType:...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ParsedExpr`

```
        for (size_t idx = 0; idx < select_count - 1; ++idx) {
            ParsedExpr *expr = select_statement->select_list_->at(idx);
            proj...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `parsed_expr`

```
import check_statement;
import parsed_expr;
import extra_ddl_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `path`

```

    std::shared_ptr<std::string> path = std::make_shared<std::string>(std::string(intent_size, ' ') + "file: " + copy_statement->file_path_);
    res...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `product`

```
import base_table_reference;
import cross_product_reference;
import join_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `projection`

```
    {
        std::string projection_str = std::string(intent_size, ' ') + "projection: ";
        size_t select_count = select_statement->select_list...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `projection_str`

```
    {
        std::string projection_str = std::string(intent_size, ' ') + "projection: ";
        size_t select_count = select_statement->select_list...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## Q

### `QUERIES`

```
        case ShowStmtType::kQueries: {
            result->emplace_back(std::make_shared<std::string>("SHOW QUERIES"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `QUERY`

```
        case ShowStmtType::kQuery: {
            result->emplace_back(std::make_shared<std::string>("SHOW QUERY"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (column_count && column_count != insert_row_expr->values_.size()) {
            RecoverableError(Status::SyntaxError("Column count and valu...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `reference`

```
import drop_table_info;
import base_table_reference;
import cross_product_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `result`

```
Status ExplainAST::BuildCreate(const CreateStatement *create_statement,
                               std::shared_ptr<std::vector<std::shared_ptr<std...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `return`

```
        case StatementType::kSelect: {
            return BuildSelect((SelectStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `right_`

```
            BuildBaseTableRef(join_reference->left_, result, intent_size);
            BuildBaseTableRef(join_reference->right_, result, intent_size);...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `row_count`

```
    std::string values = std::string(intent_size, ' ') + "insert rows: (";
    const size_t row_count = insert_statement->insert_rows_.size();
    if ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `row_limit`

```
                result->emplace_back(limit);
                std::shared_ptr<std::string> row_limit =
                    std::make_shared<std::string...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `row_limit_`

```
                std::shared_ptr<std::string> row_limit =
                    std::make_shared<std::string>(std::string(intent_size, ' ') + fmt::format...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `rows`

```
    result->emplace_back(std::make_shared<std::string>(table_name));
    std::string values = std::string(intent_size, ' ') + "insert rows: (";
    co...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## S

### `SCHEMA`

```
        case DDLType::kDatabase: {
            std::string create_schema = std::string(intent_size, ' ') + "CREATE SCHEMA: ";
            result->empl...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SEGMENT`

```
        case ShowStmtType::kIndexSegment: {
            result->emplace_back(std::make_shared<std::string>("SHOW INDEX SEGMENT: "));
            inten...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SEGMENTS`

```
        case ShowStmtType::kSegments: {
            result->emplace_back(std::make_shared<std::string>("SHOW SEGMENTS: "));
            intent_size +=...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SELECT`

```
    if (alias_ptr.get() != nullptr) {
        std::string select_str = std::string(intent_size, ' ') + "SELECT AS " + *alias_ptr;
        result->empl...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SESSION`

```
        case ShowStmtType::kSessionVariable: {
            result->emplace_back(std::make_shared<std::string>("SHOW SESSION VARIABLE"));
            b...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SHOW`

```
        case ShowStmtType::kDatabase: {
            result->emplace_back(std::make_shared<std::string>("SHOW DATABASE: "));
            intent_size +=...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SNAPSHOT`

```
        case ShowStmtType::kListSnapshots: {
            result->emplace_back(std::make_shared<std::string>("LIST SNAPSHOTS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SNAPSHOTS`

```
        case ShowStmtType::kListSnapshots: {
            result->emplace_back(std::make_shared<std::string>("LIST SNAPSHOTS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SYSTEM`

```
        case CheckStmtType::kSystem: {
            result->emplace_back(std::make_shared<std::string>("CHECK SYSTEM"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SelectStatement`

```
        case StatementType::kSelect: {
            return BuildSelect((SelectStatement *)statement, stmt_string, intent_size);
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SetOperatorType`

```
        switch (select_statement->set_op_) {
            case SetOperatorType::kUnion: {
                std::string union_str = std::string(intent_si...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Show`

```
            break;
        case StatementType::kShow: {
            return BuildShow((ShowStatement *)statement, stmt_string, intent_size);
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ShowStatement`

```
        case StatementType::kShow: {
            return BuildShow((ShowStatement *)statement, stmt_string, intent_size);
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ShowStmtType`

```
    switch (show_statement->show_type_) {
        case ShowStmtType::kDatabase: {
            result->emplace_back(std::make_shared<std::string>("SHOW...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `StatementType`

```
    switch (statement->Type()) {
        case StatementType::kSelect: {
            return BuildSelect((SelectStatement *)statement, stmt_string, inte...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Status`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SubqueryReference`

```
            from_str = std::string(intent_size, ' ') + "subquery table: ";
            auto *subquery_reference = (SubqueryReference *)base_table_ref;...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `SyntaxError`

```
        if (column_count && column_count != insert_row_expr->values_.size()) {
            RecoverableError(Status::SyntaxError("Column count and valu...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `schema_info`

```

import drop_schema_info;
import drop_table_info;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `schema_name`

```
            intent_size += 2;
            std::string schema_name = std::string(intent_size, ' ') + "table_name: " + schema_info->schema_name_;
      ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `schema_name_`

```
            intent_size += 2;
            std::string schema_name = std::string(intent_size, ' ') + "table_name: " + schema_info->schema_name_;
      ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `segment`

```
            result->emplace_back(std::make_shared<std::string>(index_name));
            std::string index_segment = std::string(intent_size, ' ') + "...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `segment_id_`

```
            result->emplace_back(std::make_shared<std::string>(index_name));
            std::string index_segment = std::string(intent_size, ' ') + "...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `segment_info`

```
            result->emplace_back(std::make_shared<std::string>(table_name));
            std::string segment_info = std::string(intent_size, ' ') + "s...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `select`

```
import base_statement;
import select_statement;
import copy_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `select_`

```
import base_statement;
import select_statement;
import copy_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `select_count`

```
        std::string projection_str = std::string(intent_size, ' ') + "projection: ";
        size_t select_count = select_statement->select_list_->siz...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `select_list_`

```
        std::string projection_str = std::string(intent_size, ' ') + "projection: ";
        size_t select_count = select_statement->select_list_->siz...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `select_statement`

```
import base_statement;
import select_statement;
import copy_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `select_statement_`

```
            intent_size += 2;
            BuildSelect(subquery_reference->select_statement_, result, intent_size);
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `select_str`

```
    if (alias_ptr.get() != nullptr) {
        std::string select_str = std::string(intent_size, ' ') + "SELECT AS " + *alias_ptr;
        result->empl...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `set_op_`

```
    if (select_statement->nested_select_ != nullptr) {
        switch (select_statement->set_op_) {
            case SetOperatorType::kUnion: {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `shared_ptr`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `show`

```
import drop_statement;
import show_statement;
import flush_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `show_statement`

```
import drop_statement;
import show_statement;
import flush_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `show_type_`

```

    switch (show_statement->show_type_) {
        case ShowStmtType::kDatabase: {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `size`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `size_t`

```

            size_t column_count = table_info->column_defs_.size();
            if (column_count == 0) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `statement`

```
import table_reference;
import statement_common;
import base_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `statement_common`

```
import table_reference;
import statement_common;
import base_statement;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `status`

```
import :explain_ast;
import :status;
import :infinity_exception;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `stmt_string`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `string`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `sub_table_ref`

```
            intent_size += 2;
            for (auto *sub_table_ref : cross_product_ref->tables_) {
                BuildBaseTableRef(sub_table_ref, re...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `subquery`

```
import join_reference;
import subquery_reference;
import table_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `subquery_reference`

```
import join_reference;
import subquery_reference;
import table_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `supported`

```
        case StatementType::kPrepare:
            return Status::NotSupport("Explain PREPARE statement isn't supported.");
        case StatementType:...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `switch`

```
Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) {...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## T

### `TABLE`

```
        case DDLType::kTable: {
            std::string create_table = std::string(intent_size, ' ') + "CREATE TABLE: ";
            result->emplace_b...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `TABLES`

```
        case ShowStmtType::kTables: {
            result->emplace_back(std::make_shared<std::string>("SHOW TABLES: "));
            intent_size += 2;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `TRANSACTION`

```
        case ShowStmtType::kTransactions: {
            result->emplace_back(std::make_shared<std::string>("SHOW TRANSACTIONS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `TRANSACTIONS`

```
        case ShowStmtType::kTransactions: {
            result->emplace_back(std::make_shared<std::string>("SHOW TRANSACTIONS"));
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Table`

```
        }
        case DDLType::kTable: {
            std::string create_table = std::string(intent_size, ' ') + "CREATE TABLE: ";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `TableRefType`

```
    switch (base_table_ref->type_) {
        case TableRefType::kCrossProduct: {
            from_str = std::string(intent_size, ' ') + "cross product...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `TableReference`

```

Status ExplainAST::BuildBaseTableRef(const BaseTableReference *base_table_ref,
                                     std::shared_ptr<std::vector<std::...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `ToString`

```
            for (size_t idx = 0; idx < column_count - 1; ++idx) {
                column_names += table_info->column_defs_[idx]->ToString() + ", ";
  ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Type`

```
Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) {...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `table`

```
import drop_schema_info;
import drop_table_info;
import base_table_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `table_info`

```
import drop_schema_info;
import drop_table_info;
import base_table_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `table_name`

```
            intent_size += 2;
            std::string schema_name = std::string(intent_size, ' ') + "table_name: " + schema_info->schema_name_;
      ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `table_name_`

```
            result->emplace_back(std::make_shared<std::string>(schema_name));
            std::string table_name = std::string(intent_size, ' ') + "ta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `table_ref_`

```

    status = BuildBaseTableRef(select_statement->table_ref_, result, intent_size);
    if (!status.ok()) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `table_reference`

```
import drop_table_info;
import base_table_reference;
import cross_product_reference;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `tables_`

```
            intent_size += 2;
            for (auto *sub_table_ref : cross_product_ref->tables_) {
                BuildBaseTableRef(sub_table_ref, re...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `to_string`

```
            result->emplace_back(std::make_shared<std::string>(index_name));
            std::string index_segment = std::string(intent_size, ' ') + "...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `type`

```
        default: {
            UnrecoverableError("Unexpected statement type");
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `type_`

```
            result->emplace_back(std::make_shared<std::string>(schema_name));
            std::string conflict = std::string(intent_size, ' ') + "conf...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## U

### `UNION`

```
            case SetOperatorType::kUnion: {
                std::string union_str = std::string(intent_size, ' ') + "UNION: ";
                result-...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Unexpected`

```
        default: {
            UnrecoverableError("Unexpected statement type");
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unexpected statement type");
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `union_all_str`

```
            case SetOperatorType::kUnionAll: {
                std::string union_all_str = std::string(intent_size, ' ') + "UNION ALL: ";
            ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `union_str`

```
            case SetOperatorType::kUnion: {
                std::string union_str = std::string(intent_size, ' ') + "UNION: ";
                result-...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## V

### `VARIABLE`

```
        case ShowStmtType::kSessionVariable: {
            result->emplace_back(std::make_shared<std::string>("SHOW SESSION VARIABLE"));
            b...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `VARIABLES`

```
        case ShowStmtType::kSessionVariables: {
            result->emplace_back(std::make_shared<std::string>("SHOW SESSION VARIABLES"));
           ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `VIEW`

```
        case DDLType::kView: {
            return Status::NotSupport("DROP VIEW: Not supported");
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `value`

```
    result->emplace_back(std::make_shared<std::string>(table_name));
    std::string values = std::string(intent_size, ' ') + "insert rows: (";
    co...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `values`

```
    result->emplace_back(std::make_shared<std::string>(table_name));
    std::string values = std::string(intent_size, ' ') + "insert rows: (";
    co...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `values_`

```
        size_t column_count = insert_row_expr->columns_.size();
        if (column_count && column_count != insert_row_expr->values_.size()) {
       ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `vector`

```

Status ExplainAST::Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size) ...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `view`

```
        case DDLType::kView: {
            return Status::NotSupport("Explain create view isn't supported");
        }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `views`

```
        case ShowStmtType::kTasks: {
            Status::NotSupport("Show views");
            break;
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `where_expr_`

```

    if (select_statement->where_expr_ != nullptr) {
        std::string filter_str = std::string(intent_size, ' ') + "filter: " + select_statement->w...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `with_count`

```

            size_t with_count = select_statement->with_exprs_->size();
            for (size_t idx = 0; idx < with_count; ++idx) {
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `with_expr`

```
    {
        if (select_statement->with_exprs_ != nullptr) {
            std::string with_str = std::string(intent_size, ' ') + "WITH";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `with_exprs_`

```
    {
        if (select_statement->with_exprs_ != nullptr) {
            std::string with_str = std::string(intent_size, ' ') + "WITH";
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `with_str`

```
        if (select_statement->with_exprs_ != nullptr) {
            std::string with_str = std::string(intent_size, ' ') + "WITH";
            result-...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `without`

```
            if (column_count == 0) {
                UnrecoverableError("Table definition without any columns");
            }
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


## Y

### `Yes`

```
            std::shared_ptr<std::string> header =
                std::make_shared<std::string>(std::string(intent_size, ' ') + "header: " + (copy_sta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
