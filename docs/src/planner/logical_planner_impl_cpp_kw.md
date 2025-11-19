# Keywords Index: logical_planner_impl.cpp

**Source:** `src/planner/logical_planner_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Add`

```
        }
        case AlterStatementType::kAddColumns: {
            auto *add_columns_statement = static_cast<AddColumnsStatement *>(statement);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `AddColumnsStatement`

```
        case AlterStatementType::kAddColumns: {
            auto *add_columns_statement = static_cast<AddColumnsStatement *>(statement);
            s...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `After`

```
Status LogicalPlanner::BuildDelete(const DeleteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    // FIXME: After supporting ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Alter`

```
        }
        case StatementType::kAlter: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `AlterIndexStatement`

```
        case AlterStatementType::kAlterIndex: {
            auto *alter_index_statement = static_cast<AlterIndexStatement *>(statement);
            t...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `AlterStatement`

```
            }
            return BuildAlter(const_cast<AlterStatement *>(static_cast<const AlterStatement *>(statement)), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `AlterStatementType`

```
    switch (statement->type_) {
        case AlterStatementType::kRenameTable: {
            auto *rename_table_statement = static_cast<RenameTableSta...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `AppendOperator`

```
    // FIXME: check if we need to append operator
    //    this->AppendOperator(logical_insert, bind_context_ptr);

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ArrayInfo`

```
        case LogicalType::kArray: {
            auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            if (const ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Attempt`

```
            if (storage_mode != StorageMode::kWritable) {
                return Status::InvalidNodeRole("Attempt to write on non-writable node");
   ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `add`

```
            std::vector<ColumnID> bloom_filter_columns;
            // spilt the param_value string by ',', find corresponding column id and add to bl...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `add_columns_statement`

```
        case AlterStatementType::kAddColumns: {
            auto *add_columns_statement = static_cast<AddColumnsStatement *>(statement);
            s...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `affect`

```
            assert(index_info->index_param_list_ != nullptr);
            // The following check might affect performance
            IndexHnsw::Valid...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `also`

```
                } else {
                    // LogicalType are same and type info is also OK.
                    dst_value = std::move(src_value);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `alter_index_statement`

```
        case AlterStatementType::kAlterIndex: {
            auto *alter_index_statement = static_cast<AlterIndexStatement *>(statement);
            t...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `alter_statement`

```
import execute_statement;
import alter_statement;
import command_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `append`

```
        } else {
            // append default values
            size_t table_column_count = table_info->column_count_;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `approach`

```

    // Build SELECT plan - use the exact same approach as BuildSelect
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinde...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `array_info`

```
import embedding_info;
import array_info;
import type_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `auto`

```
    // check
    const auto row_count = statement->insert_rows_.size();
    if (row_count == 0) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BaseExpression`

```
    // Create value list
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_array(row_count);
    // Rearrange the inserted valu...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BaseStatement`

```

Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == null...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BindCompact`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BindContext`

```

Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == null...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BindDelete`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BindSchemaName`

```
Status LogicalPlanner::BuildInsert(InsertStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    BindSchemaName(statement->schema_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BindSelect`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BindUpdate`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BlockIndex`

```

    std::shared_ptr<BlockIndex> block_index;
    block_index = std::make_shared<BlockIndex>();
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Bloom`

```
            for (ColumnID column_id : bloom_filter_columns) {
                if (auto &def = table_def_ptr->columns()[column_id]; def->type()->Suppor...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BoundCastFunc`

```
                    // one.
                    BoundCastFunc cast = CastFunction::GetBoundFunc(value_type, *table_column_type);
                    a...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BoundCompactStatement`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BoundDeleteStatement`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BoundSelectStatement`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BoundUpdateStatement`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Build`

```

Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == null...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildAlter`

```
            }
            return BuildAlter(const_cast<AlterStatement *>(static_cast<const AlterStatement *>(statement)), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCheck`

```
        case StatementType::kCheck: {
            return BuildCheck(static_cast<const CheckStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCommand`

```
        case StatementType::kCommand: {
            return BuildCommand(static_cast<const CommandStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCompact`

```
            }
            return BuildCompact(static_cast<const CompactStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCopy`

```
        case StatementType::kCopy: {
            return BuildCopy(const_cast<CopyStatement *>(static_cast<const CopyStatement *>(statement)), bind_con...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCreate`

```
            }
            return BuildCreate(const_cast<CreateStatement *>(static_cast<const CreateStatement *>(statement)), bind_context_ptr);
      ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCreateCollection`

```
        case DDLType::kCollection: {
            return BuildCreateCollection(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCreateDatabase`

```
        case DDLType::kDatabase: {
            return BuildCreateDatabase(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCreateIndex`

```
        case DDLType::kIndex: {
            return BuildCreateIndex(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCreateTable`

```
        case DDLType::kTable: {
            return BuildCreateTable(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildCreateView`

```
        case DDLType::kView: {
            return BuildCreateView(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildDelete`

```
            }
            return BuildDelete(static_cast<const DeleteStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildDrop`

```
            }
            return BuildDrop(const_cast<DropStatement *>(static_cast<const DropStatement *>(statement)), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildDropCollection`

```
        case DDLType::kCollection: {
            return BuildDropCollection(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildDropIndex`

```
        case DDLType::kIndex: {
            return BuildDropIndex(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildDropSchema`

```
        case DDLType::kDatabase: {
            return BuildDropSchema(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildDropTable`

```
        case DDLType::kTable: {
            return BuildDropTable(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildDropView`

```
        case DDLType::kView: {
            return BuildDropView(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildExecute`

```
        case StatementType::kExecute: {
            return BuildExecute(static_cast<const ExecuteStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildExplain`

```
        case StatementType::kExplain: {
            return BuildExplain(static_cast<const ExplainStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildExport`

```
        // Export
        return BuildExport(statement, bind_context_ptr);
    }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildExpression`

```
            }
            auto value_expr = bind_context_ptr->expression_binder_->BuildExpression(*val, bind_context_ptr.get(), 0, true);
            ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildFlush`

```
            }
            return BuildFlush(static_cast<const FlushStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildFlushBuffer`

```
        case FlushType::kBuffer: {
            return BuildFlushBuffer(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildFlushCatalog`

```
        case FlushType::kCatalog: {
            return BuildFlushCatalog(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildFlushData`

```
        case FlushType::kData: {
            return BuildFlushData(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildFlushLog`

```
        case FlushType::kLog: {
            return BuildFlushLog(statement, bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildImport`

```
        // Import
        return BuildImport(statement, bind_context_ptr);
    } else {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildInsert`

```
            }
            return BuildInsert(const_cast<InsertStatement *>(static_cast<const InsertStatement *>(statement)), bind_context_ptr);
      ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildInsertSelect`

```
    } else {
        return BuildInsertSelect(statement, bind_context_ptr);
    }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildInsertValue`

```
    if (statement->select_ == nullptr) {
        return BuildInsertValue(statement, bind_context_ptr);
    } else {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildOptimize`

```
            }
            return BuildOptimize(const_cast<OptimizeStatement *>(static_cast<const OptimizeStatement *>(statement)), bind_context_ptr);
...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildPlan`

```
    std::unique_ptr<BoundSelectStatement> bound_statement_ptr = query_binder_ptr->BindSelect(*statement);
    this->logical_plan_ = bound_statement_pt...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildPlans`

```
    std::unique_ptr<BoundCompactStatement> bound_statement_ptr = query_binder_ptr->BindCompact(*statement);
    this->logical_plans_ = bound_statement...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildPrepare`

```
        case StatementType::kPrepare: {
            return BuildPrepare(static_cast<const PrepareStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildSelect`

```
        case StatementType::kSelect: {
            return BuildSelect(static_cast<const SelectStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildShow`

```
        case StatementType::kShow: {
            return BuildShow(const_cast<ShowStatement *>(static_cast<const ShowStatement *>(statement)), bind_con...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `BuildUpdate`

```
            }
            return BuildUpdate(static_cast<const UpdateStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `base_expression`

```
import :bound_cast_func;
import :base_expression;
import :table_def;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `base_index_ptr`

```
    IndexInfo *index_info = create_index_info->index_info_;
    std::shared_ptr<IndexBase> base_index_ptr{nullptr};
    std::string index_filename = f...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `base_statement`

```
import insert_row_expr;
import base_statement;
import select_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `base_table_ref`

```
import :index_full_text;
import :base_table_ref;
import :table_ref;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `batch`

```
    if (row_count == 0) {
        RecoverableError(Status::NotSupport("No insert batch row found!"));
    } else if (row_count > INSERT_BATCH_ROW_LIMI...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `begin`

```
            // remove duplicate column id
            std::sort(bloom_filter_columns.begin(), bloom_filter_columns.end());
            bloom_filter_co...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bind_context`

```
import :logical_planner;
import :bind_context;
import :infinity_exception;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bind_context_ptr`

```

Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == null...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `block_id_`

```
                                                                statement->segment_id_,
                                                              ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `block_index`

```
import :infinity_context;
import :block_index;
import :new_txn;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bloom`

```
        }
        if (param_name == "bloom_filter_columns") {
            std::vector<ColumnID> bloom_filter_columns;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bloom_filter_columns`

```
        }
        if (param_name == "bloom_filter_columns") {
            std::vector<ColumnID> bloom_filter_columns;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bool`

```
            std::vector<std::shared_ptr<BaseExpression>> rewrite_value_list(table_column_count);
            std::vector<bool> has_value(table_column_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bound_cast_func`

```
import :cast_function;
import :bound_cast_func;
import :base_expression;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bound_compact_statement`

```
import :bound_select_statement;
import :bound_compact_statement;
import :insert_binder;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bound_delete_statement`

```
import :query_binder;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bound_select_statement`

```
import :bound_update_statement;
import :bound_select_statement;
import :bound_compact_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bound_statement_ptr`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    std::unique_ptr<Bou...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `bound_update_statement`

```
import :bound_delete_statement;
import :bound_update_statement;
import :bound_select_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `break`

```
        case LogicalType::kDateTime: {
            break;
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `build_bloom_filter_`

```
                if (auto &def = table_def_ptr->columns()[column_id]; def->type()->SupportBloomFilter()) {
                    def->build_bloom_filter_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## C

### `COLUMN_IDENTIFIER_CREATE`

```
                            case SpecialType::kCreateTs: {
                                column_idx_array.emplace_back(COLUMN_IDENTIFIER_CREATE);
  ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_DELETE`

```
                            case SpecialType::kDeleteTs: {
                                column_idx_array.emplace_back(COLUMN_IDENTIFIER_DELETE);
  ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_ROW_ID`

```
                            case SpecialType::kRowID: {
                                column_idx_array.emplace_back(COLUMN_IDENTIFIER_ROW_ID);
     ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CSV`

```
Status LogicalPlanner::BuildExport(const CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    // Currently export only supp...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Can`

```
                                          statement->schema_name_,
                                          statement->table_name_); // Can't be reru...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CastExpression`

```
                    BoundCastFunc cast = CastFunction::GetBoundFunc(value_type, *table_column_type);
                    auto cast_expr = std::make_sh...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CastFunction`

```
                    // one.
                    BoundCastFunc cast = CastFunction::GetBoundFunc(value_type, *table_column_type);
                    a...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Check`

```
        }
        case StatementType::kCheck: {
            return BuildCheck(static_cast<const CheckStatement *>(statement), bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CheckColumnIfIndexed`

```
                bool has_index = false;
                status = NewCatalog::CheckColumnIfIndexed(*table_meta, column_id, has_index);
                ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CheckStatement`

```
        case StatementType::kCheck: {
            return BuildCheck(static_cast<const CheckStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CheckStmtType`

```
    switch (statement->check_type_) {
        case CheckStmtType::kSystem: {
            this->logical_plan_ =
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CheckTable`

```
        }
        case CommandType::kCheckTable: {
            CheckTable *check_table = (CheckTable *)(command_statement->command_info_.get());
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Column`

```
                const auto &column_name = insert_row.columns_[column_idx];
                const ColumnDef *column_def = table_info->GetColumnDefByNam...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ColumnCountMismatch`

```
            if (column_idx_array.size() != 1) {
                Status status = Status::ColumnCountMismatch(fmt::format("Attempt to export {} columns ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ColumnDef`

```
                const auto &column_name = insert_row.columns_[column_idx];
                const ColumnDef *column_def = table_info->GetColumnDefByNam...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ColumnExpr`

```
                case ParsedExprType::kColumn: {
                    ColumnExpr *column_expr = static_cast<ColumnExpr *>(expr);
                    if ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ColumnID`

```
        if (param_name == "bloom_filter_columns") {
            std::vector<ColumnID> bloom_filter_columns;
            // spilt the param_value strin...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ColumnNotExist`

```
                if (!status.ok()) {
                    if (status.code() != ErrorCode::kColumnNotExist) {
                        RecoverableError(st...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CommandStatement`

```
        case StatementType::kCommand: {
            return BuildCommand(static_cast<const CommandStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CommandType`

```
    switch (command_statement->command_info_->type()) {
        case CommandType::kUse: {
            UseCmd *use_command_info = (UseCmd *)(command_st...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CompactStatement`

```
            }
            return BuildCompact(static_cast<const CompactStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CopyFileType`

```
    switch (statement->copy_file_type_) {
        case CopyFileType::kJSONL:
        case CopyFileType::kFVECS:
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CopyFileTypeToStr`

```
            Status status =
                Status::NotSupport(fmt::format("Exporting file type: {} isn't supported.", *CopyFileTypeToStr(statement->c...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CopyStatement`

```
        case StatementType::kCopy: {
            return BuildCopy(const_cast<CopyStatement *>(static_cast<const CopyStatement *>(statement)), bind_con...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Create`

```
        }
        case StatementType::kCreate: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CreateCollectionInfo`

```
Status LogicalPlanner::BuildCreateCollection(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *create_coll...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CreateIndexInfo`

```
Status LogicalPlanner::BuildCreateIndex(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *create_index_inf...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CreateSchemaInfo`

```
Status LogicalPlanner::BuildCreateDatabase(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *create_schema...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CreateStatement`

```
            }
            return BuildCreate(const_cast<CreateStatement *>(static_cast<const CreateStatement *>(statement)), bind_context_ptr);
      ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CreateTableInfo`

```
Status LogicalPlanner::BuildCreateTable(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *create_table_inf...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `CreateViewInfo`

```
#if 0
    CreateViewInfo *create_view_info = (CreateViewInfo *)(statement->create_info_.get());

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Creating`

```
    //    if (create_index_info->column_names_->size() != 1) {
    //        UnrecoverableError("Creating index only support single column now.");
   ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Currently`

```
Status LogicalPlanner::BuildExport(const CopyStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    // Currently export only supp...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `can`

```
            bloom_filter_columns.erase(std::unique(bloom_filter_columns.begin(), bloom_filter_columns.end()), bloom_filter_columns.end());
           ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `case`

```
    switch (statement->Type()) {
        case StatementType::kSelect: {
            return BuildSelect(static_cast<const SelectStatement *>(statement)...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `cast`

```
import :logical_node;
import :cast_expression;
import :cast_function;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `cast_expr`

```
import :logical_node;
import :cast_expression;
import :cast_function;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `cast_expression`

```
import :logical_node;
import :cast_expression;
import :cast_function;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `cast_function`

```
import :cast_expression;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `catalog`

```
import :table_meta;
import :new_catalog;
import :kv_store;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `check`

```
import :logical_command;
import :logical_check;
import :explain_logical_plan;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `check_statement`

```
import compact_statement;
import check_statement;
import optimize_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `check_table`

```
        case CommandType::kCheckTable: {
            CheckTable *check_table = (CheckTable *)(command_statement->command_info_.get());
            aut...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `check_type_`

```

    switch (statement->check_type_) {
        case CheckStmtType::kSystem: {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `child`

```

    // Create INSERT node with SELECT as child
    auto logical_insert = std::make_shared<LogicalInsert>(bind_context_ptr->GetNewLogicalNodeId(),
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `chunk_id_`

```
                                                                std::nullopt,
                                                                statemen...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `code`

```
                if (!status.ok()) {
                    if (status.code() != ErrorCode::kColumnNotExist) {
                        RecoverableError(st...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `collection_name_`

```
    std::shared_ptr<std::string> schema_name_ptr = std::make_shared<std::string>(create_collection_info->schema_name_);
    std::shared_ptr<std::strin...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `collection_name_ptr`

```
    std::shared_ptr<std::string> schema_name_ptr = std::make_shared<std::string>(create_collection_info->schema_name_);
    std::shared_ptr<std::strin...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column`

```
import drop_view_info;
import column_def;
import statement_common;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_comment`

```
        const std::string &column_name = create_table_info->column_defs_[idx]->name();
        const std::string &column_comment = create_table_info->...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_count`

```
            assert(insert_row.columns_.size() == src_value_list.size());
            const auto column_count = src_value_list.size();
            size...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_count_`

```
            const auto column_count = src_value_list.size();
            size_t table_column_count = table_info->column_count_;
            // Create ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_def`

```
import drop_view_info;
import column_def;
import statement_common;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_defs`

```
    std::vector<std::shared_ptr<ColumnDef>> columns;
    size_t column_count = create_table_info->column_defs_.size();
    if (column_count == 0) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_defs_`

```
    std::vector<std::shared_ptr<ColumnDef>> columns;
    size_t column_count = create_table_info->column_defs_.size();
    if (column_count == 0) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_expr`

```
import statement_common;
import column_expr;
import function_expr;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_id`

```
            std::vector<bool> has_value(table_column_count, false);
            for (size_t column_idx = 0; column_idx < column_count; ++column_idx) {...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_id_`

```
                                                                statement->chunk_id_,
                                                                ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_idx`

```
            std::vector<bool> has_value(table_column_count, false);
            for (size_t column_idx = 0; column_idx < column_count; ++column_idx) {...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_idx_array`

```

    std::vector<u64> column_idx_array;
    if (statement->expr_array_ != nullptr) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_name`

```
            for (size_t column_idx = 0; column_idx < column_count; ++column_idx) {
                const auto &column_name = insert_row.columns_[colum...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_name_`

```
            // spilt the param_value string by ',', find corresponding column id and add to bloom_filter_columns
            std::istringstream column...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_name_stream`

```
            // spilt the param_value string by ',', find corresponding column id and add to bloom_filter_columns
            std::istringstream column...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_names`

```
    }
    //    if (create_index_info->column_names_->size() != 1) {
    //        UnrecoverableError("Creating index only support single column now."...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_names_`

```
    }
    //    if (create_index_info->column_names_->size() != 1) {
    //        UnrecoverableError("Creating index only support single column now."...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `column_type_`

```
                size_t table_column_idx = table_info->GetColumnIdxByID(column_def->id());
                const std::shared_ptr<DataType> &table_colum...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `columns`

```
        }
        if ((!insert_row->columns_.empty()) && insert_row->columns_.size() != insert_row->values_.size()) {
            RecoverableError(Sta...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `columns_`

```
        }
        if ((!insert_row->columns_.empty()) && insert_row->columns_.size() != insert_row->values_.size()) {
            RecoverableError(Sta...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `columns_ptr`

```
    // Check if columns is given.
    std::shared_ptr<std::vector<std::string>> columns_ptr;
    size_t column_count = create_view_info->view_columns_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `command`

```
import :logical_explain;
import :logical_command;
import :logical_check;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `command_info_`

```
Status LogicalPlanner::BuildCommand(const CommandStatement *command_statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    switch (command_s...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `command_statement`

```
import alter_statement;
import command_statement;
import compact_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `comment`

```
        const std::string &column_name = create_table_info->column_defs_[idx]->name();
        const std::string &column_comment = create_table_info->...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `comment_`

```
                                                             std::make_shared<std::string>(create_table_info->table_name_),
                          ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `comment_ptr`

```
    std::shared_ptr<std::string> schema_name_ptr = std::make_shared<std::string>(create_schema_info->schema_name_);
    std::shared_ptr<std::string> c...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `compact_statement`

```
import :bound_select_statement;
import :bound_compact_statement;
import :insert_binder;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `conflict_type_`

```
                                                                                          bind_context_ptr->GenerateTableIndex(),
                    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `const`

```

Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == null...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `const_cast`

```
            }
            return BuildInsert(const_cast<InsertStatement *>(static_cast<const InsertStatement *>(statement)), bind_context_ptr);
      ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `constraints_`

```
                                                                            column_name,
                                                             ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `contains`

```

        if (dedup_set.contains(column_name)) {
            return Status::DuplicateColumnName(column_name);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `continue`

```
                if (has_value[column_idx]) {
                    continue;
                }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `copy_file_type_`

```
    // Currently export only support jsonl and CSV
    switch (statement->copy_file_type_) {
        case CopyFileType::kJSONL:
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `copy_from_`

```
    BindSchemaName(statement->schema_name_);
    if (statement->copy_from_) {
        StorageMode storage_mode = InfinityContext::instance().storage()...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `copy_statement`

```
import flush_statement;
import copy_statement;
import explain_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `correct`

```
                    // If the inserted value type mismatches with table
                    // column type, cast the inserted value type to correct
  ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `corresponding`

```
            std::vector<ColumnID> bloom_filter_columns;
            // spilt the param_value string by ',', find corresponding column id and add to bl...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `count`

```
    // check
    const auto row_count = statement->insert_rows_.size();
    if (row_count == 0) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create`

```
import :logical_alter;
import :logical_create_table;
import :logical_create_collection;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_collection_info`

```
import create_index_info;
import create_collection_info;
import create_view_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_index_info`

```
import create_table_info;
import create_index_info;
import create_collection_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_info_`

```
Status LogicalPlanner::BuildCreate(CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    BindSchemaName(statement->create_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_schema_info`

```
import extra_ddl_info;
import create_schema_info;
import create_table_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_statement`

```
import delete_statement;
import create_statement;
import drop_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_table_info`

```
import create_schema_info;
import create_table_info;
import create_index_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_timestamp`

```
    std::string table_key;
    TxnTimeStamp create_timestamp;
    Status status = new_txn->GetTableMeta(schema_name, table_name, db_meta, table_meta, ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `create_view_info`

```
import create_collection_info;
import create_view_info;
import drop_collection_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `created`

```
            bloom_filter_columns.erase(std::unique(bloom_filter_columns.begin(), bloom_filter_columns.end()), bloom_filter_columns.end());
           ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## D

### `DBMeta`

```
    NewTxn *new_txn = query_context_ptr_->GetNewTxn();
    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DDLType`

```
    switch (statement->ddl_type()) {
        case DDLType::kTable: {
            return BuildCreateTable(statement, bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DataType`

```
                size_t table_column_idx = table_info->GetColumnIdxByID(column_def->id());
                const std::shared_ptr<DataType> &table_colum...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DeleteStatement`

```
            }
            return BuildDelete(static_cast<const DeleteStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Dimension`

```
            if (auto *embedding_info = static_cast<const EmbeddingInfo *>(data_type.type_info().get());
                embedding_info->Dimension() > ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Drop`

```
        }
        case StatementType::kDrop: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DropCollectionInfo`

```
Status LogicalPlanner::BuildDropCollection(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *drop_collection...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DropColumnsStatement`

```
        case AlterStatementType::kDropColumns: {
            auto *drop_columns_statement = static_cast<DropColumnsStatement *>(statement);
          ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DropIndexInfo`

```
Status LogicalPlanner::BuildDropIndex(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *drop_index_info = (D...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DropSchemaInfo`

```
Status LogicalPlanner::BuildDropSchema(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *drop_schema_info = ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DropStatement`

```
            }
            return BuildDrop(const_cast<DropStatement *>(static_cast<const DropStatement *>(statement)), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DropTableInfo`

```
Status LogicalPlanner::BuildDropTable(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *drop_table_info = (D...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DropViewInfo`

```
Status LogicalPlanner::BuildDropView(const DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *drop_view_info = (Dro...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DroppingUsingDb`

```
    if (drop_schema_info->schema_name_ == query_context_ptr_->schema_name()) {
        RecoverableError(Status::DroppingUsingDb(drop_schema_info->sche...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DumpIndexCmd`

```

            auto *dump_index = static_cast<DumpIndexCmd *>(command_statement->command_info_.get());
            if (dump_index->db_name().empty()) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Duplicate`

```
        if (dedup_set.contains(column_name)) {
            return Status::DuplicateColumnName(column_name);
        } else {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DuplicateColumnName`

```
        if (dedup_set.contains(column_name)) {
            return Status::DuplicateColumnName(column_name);
        } else {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `DuplicatedFile`

```
    if (VirtualStore::Exists(statement->file_path_)) {
        Status status = Status::DuplicatedFile(statement->file_path_);
        RecoverableError...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `data`

```
import optimize_statement;
import data_type;

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `data_type`

```
import optimize_statement;
import data_type;

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `db_info`

```
            NewTxn *new_txn = query_context_ptr_->GetNewTxn();
            auto [db_info, status] = new_txn->GetDatabaseInfo(use_command_info->db_name...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `db_meta`

```
import :meta_info;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `db_name`

```
    }
    table_info->db_name_ = std::make_shared<std::string>(schema_name);
    table_info->table_name_ = std::make_shared<std::string>(table_name);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `db_name_`

```
    }
    table_info->db_name_ = std::make_shared<std::string>(schema_name);
    table_info->table_name_ = std::make_shared<std::string>(table_name);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ddl_type`

```
    BindSchemaName(statement->create_info_->schema_name_);
    switch (statement->ddl_type()) {
        case DDLType::kTable: {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `dedup_set`

```
    }
    std::set<std::string> dedup_set;
    columns.reserve(column_count);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `def`

```
import :base_expression;
import :table_def;
import :logical_alter;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `default`

```
import :status;
import :default_values;
import :index_base;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<TableDef> table_def_ptr = TableDef::Make(std::make_shared<std::string>("default_db"),
                                           ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `default_expr_`

```
                auto default_value_expr =
                    bind_context_ptr->expression_binder_->BuildExpression(*column_def->default_expr_.get(), ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `default_value_expr`

```
                auto &dst_value = rewrite_value_list[column_idx];
                auto default_value_expr =
                    bind_context_ptr->expr...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :index_base;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `delete_statement`

```
import :query_binder;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `delimiter_`

```
                                                                                  statement->header_,
                                                ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `dimension`

```
                    false,
                    fmt::format("Embedding dimension: {} is larger than EMBEDDING_LIMIT: {}", embedding_info->Dimension(), ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `does`

```
            if (dst_value_list.size() != table_column_count) {
                RecoverableError(Status::SyntaxError(fmt::format("INSERT failed: The nu...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop`

```
import :logical_delete;
import :logical_drop_table;
import :logical_drop_collection;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_collection_info`

```
import create_view_info;
import drop_collection_info;
import embedding_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_columns_statement`

```
        case AlterStatementType::kDropColumns: {
            auto *drop_columns_statement = static_cast<DropColumnsStatement *>(statement);
          ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_index_info`

```
import type_info;
import drop_index_info;
import drop_schema_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_info_`

```
Status LogicalPlanner::BuildDrop(DropStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    BindSchemaName(statement->drop_info_-...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_schema_info`

```
import drop_index_info;
import drop_schema_info;
import drop_table_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_statement`

```
import create_statement;
import drop_statement;
import show_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_table_info`

```
import drop_schema_info;
import drop_table_info;
import drop_view_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `drop_view_info`

```
import drop_table_info;
import drop_view_info;
import column_def;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `dst_value`

```
        }
        auto &dst_value_list = value_list_array[idx];
        if (!insert_row.columns_.empty()) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `dst_value_list`

```
        }
        auto &dst_value_list = value_list_array[idx];
        if (!insert_row.columns_.empty()) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `dump_index`

```

            auto *dump_index = static_cast<DumpIndexCmd *>(command_statement->command_info_.get());
            if (dump_index->db_name().empty()) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `duplicate`

```
            }
            // remove duplicate column id
            std::sort(bloom_filter_columns.begin(), bloom_filter_columns.end());
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## E

### `EMBEDDING_LIMIT`

```
            if (auto *embedding_info = static_cast<const EmbeddingInfo *>(data_type.type_info().get());
                embedding_info->Dimension() > ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ElemType`

```
            auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            if (const auto [element_success, err_msg] = Ve...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Embedding`

```
        }
        case LogicalType::kEmbedding: {
            if (auto *embedding_info = static_cast<const EmbeddingInfo *>(data_type.type_info().get(...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `EmbeddingInfo`

```
        case LogicalType::kEmbedding: {
            if (auto *embedding_info = static_cast<const EmbeddingInfo *>(data_type.type_info().get());
      ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `EmptyColumnName`

```
            case IdentifierValidationStatus::kEmpty:
                return Status::EmptyColumnName();
            case IdentifierValidationStatus::kE...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `EmptyDBName`

```
        case IdentifierValidationStatus::kEmpty:
            return Status::EmptyDBName();
        case IdentifierValidationStatus::kExceedLimit:
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `EmptyTableName`

```
        case IdentifierValidationStatus::kEmpty:
            return Status::EmptyTableName();
        case IdentifierValidationStatus::kExceedLimit:
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ErrorCode`

```
                if (!status.ok()) {
                    if (status.code() != ErrorCode::kColumnNotExist) {
                        RecoverableError(st...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExceedColumnNameLength`

```
            case IdentifierValidationStatus::kExceedLimit:
                return Status::ExceedColumnNameLength(column_name.length());
            ca...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExceedDBNameLength`

```
        case IdentifierValidationStatus::kExceedLimit:
            return Status::ExceedDBNameLength(create_schema_info->schema_name_.length());
     ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExceedTableNameLength`

```
        case IdentifierValidationStatus::kExceedLimit:
            return Status::ExceedTableNameLength(create_table_info->table_name_.length());
    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Execute`

```
        }
        case StatementType::kExecute: {
            return BuildExecute(static_cast<const ExecuteStatement *>(statement), bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExecuteStatement`

```
        case StatementType::kExecute: {
            return BuildExecute(static_cast<const ExecuteStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Exists`

```
    std::string to_write_path;
    if (VirtualStore::Exists(statement->file_path_)) {
        Status status = Status::DuplicatedFile(statement->file_p...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Explain`

```
        }
        case StatementType::kExplain: {
            return BuildExplain(static_cast<const ExplainStatement *>(statement), bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExplainAST`

```
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std::vector<std::shared_ptr<std::string>>>();
    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExplainLogicalPlan`

```
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std::vector<std::shared_ptr<std::string>>>();
    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExplainStatement`

```
        case StatementType::kExplain: {
            return BuildExplain(static_cast<const ExplainStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ExplainType`

```
    switch (statement->type_) {
        case ExplainType::kAst: {
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = s...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Export`

```
    } else {
        // Export
        return BuildExport(statement, bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Exporting`

```
            Status status =
                Status::NotSupport(fmt::format("Exporting file type: {} isn't supported.", *CopyFileTypeToStr(statement->c...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `element`

```
            auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            if (const auto [element_success, err_msg] = Ve...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `element_success`

```
            auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            if (const auto [element_success, err_msg] = Ve...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `else`

```
        return BuildInsertValue(statement, bind_context_ptr);
    } else {
        return BuildInsertSelect(statement, bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `embedding_info`

```
import drop_collection_info;
import embedding_info;
import array_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `emplace_back`

```
            auto value_expr = bind_context_ptr->expression_binder_->BuildExpression(*val, bind_context_ptr.get(), 0, true);
            src_value_list...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `empty`

```
    // Get table name
    if (table_name.empty()) {
        UnrecoverableError("Insert statement missing table table_name.");
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `end`

```
        } else {
            // append default values
            size_t table_column_count = table_info->column_count_;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `endif`

```
    return Status::OK();
#endif
}
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `erase`

```
            std::sort(bloom_filter_columns.begin(), bloom_filter_columns.end());
            bloom_filter_columns.erase(std::unique(bloom_filter_colum...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `err_msg`

```
            auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            if (const auto [element_success, err_msg] = Ve...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `error`

```
            if (const auto [element_success, err_msg] = VerifyColumnDataType(array_info->ElemType()); !element_success) {
                return std::...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `error_status`

```
                            default: {
                                Status error_status = Status::NotSupport(fmt::format("Not support to export: {}...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `exact`

```

    // Build SELECT plan - use the exact same approach as BuildSelect
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinde...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `exception`

```
import :bind_context;
import :infinity_exception;
import :query_binder;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `execute_statement`

```
import prepare_statement;
import execute_statement;
import alter_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `existence`

```

    // Check the file existence
    std::string to_write_path;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `explain_ast`

```
import :explain_logical_plan;
import :explain_ast;
import :virtual_store;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `explain_logical_plan`

```
import :logical_check;
import :explain_logical_plan;
import :explain_ast;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `explain_node`

```

    std::shared_ptr<LogicalExplain> explain_node = std::make_shared<LogicalExplain>(bind_context_ptr->GetNewLogicalNodeId(), statement->type_);

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `explain_statement`

```
import copy_statement;
import explain_statement;
import prepare_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `export`

```
import :logical_optimize;
import :logical_export;
import :logical_import;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `expr_array`

```
    std::vector<u64> column_idx_array;
    if (statement->expr_array_ != nullptr) {
        // Export columns
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `expr_array_`

```
    std::vector<u64> column_idx_array;
    if (statement->expr_array_ != nullptr) {
        // Export columns
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `expression`

```
import :logical_node;
import :cast_expression;
import :cast_function;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `expression_binder_`

```
Status LogicalPlanner::BuildInsertValue(const InsertStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    bind_context_ptr->expr...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `extra_ddl_info`

```
import parsed_expr;
import extra_ddl_info;
import create_schema_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## F

### `FIXME`

```

    // FIXME: check if we need to append operator
    //    this->AppendOperator(logical_insert, bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `FVECS`

```
        case CopyFileType::kJSONL:
        case CopyFileType::kFVECS:
        case CopyFileType::kCSV:
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `FileNotFound`

```
    if (!VirtualStore::Exists(statement->file_path_)) {
        RecoverableError(Status::FileNotFound(statement->file_path_));
    }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `FlushStatement`

```
            }
            return BuildFlush(static_cast<const FlushStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `FlushType`

```
    switch (statement->type()) {
        case FlushType::kCatalog: {
            return BuildFlushCatalog(statement, bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `FunctionExpr`

```
                case ParsedExprType::kFunction: {
                    FunctionExpr *function_expr = static_cast<FunctionExpr *>(expr);
               ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `failed`

```
            if (dst_value_list.size() != table_column_count) {
                RecoverableError(Status::SyntaxError(fmt::format("INSERT failed: The nu...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `false`

```
            std::vector<std::shared_ptr<BaseExpression>> rewrite_value_list(table_column_count);
            std::vector<bool> has_value(table_column_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `file_name_`

```
                                                                "",
                                                                statement->file_na...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `file_path_`

```
    std::string to_write_path;
    if (VirtualStore::Exists(statement->file_path_)) {
        Status status = Status::DuplicatedFile(statement->file_p...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `filter`

```
        }
        if (param_name == "bloom_filter_columns") {
            std::vector<ColumnID> bloom_filter_columns;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `find`

```
            std::vector<ColumnID> bloom_filter_columns;
            // spilt the param_value string by ',', find corresponding column id and add to bl...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `find_first_not_of`

```
                // remove leading and trailing spaces
                if (size_t start = column_name.find_first_not_of(' '); start != std::string::npo...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `find_last_not_of`

```
                }
                if (size_t end = column_name.find_last_not_of(' '); end != std::string::npos) {
                    column_name = co...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `flush_statement`

```
import show_statement;
import flush_statement;
import copy_statement;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `fmt`

```
                if (column_def == nullptr) {
                    RecoverableError(Status::SyntaxError(fmt::format("INSERT: Column {} not found in tabl...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `following`

```
            assert(index_info->index_param_list_ != nullptr);
            // The following check might affect performance
            IndexHnsw::Valid...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `format`

```
                if (column_def == nullptr) {
                    RecoverableError(Status::SyntaxError(fmt::format("INSERT: Column {} not found in tabl...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `found`

```
    if (row_count == 0) {
        RecoverableError(Status::NotSupport("No insert batch row found!"));
    } else if (row_count > INSERT_BATCH_ROW_LIMI...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `func_name_`

```
                    auto [special_function_ptr, status] =
                        NewCatalog::GetSpecialFunctionByNameNoExcept(query_context_ptr_->sto...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import insert_row_expr;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `function_name_`

```
                                                                std::nullopt,
                                                                statemen...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `functions`

```
                default: {
                    Status status = Status::NotSupport("Only column or some special functions are supported to export");
  ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## G

### `GenerateTableIndex`

```
                                                          table_info,
                                                          bind_context_ptr->Gene...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Get`

```
        case StatementType::kInsert: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetBoundFunc`

```
                    // one.
                    BoundCastFunc cast = CastFunction::GetBoundFunc(value_type, *table_column_type);
                    a...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetColIdByName`

```
                // find column id by column name
                if (size_t column_id = table_def_ptr->GetColIdByName(column_name); column_id == stati...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetColumnDefByIdx`

```
                }
                const ColumnDef *column_def = table_info->GetColumnDefByIdx(column_idx);
                if (!column_def->has_defaul...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetColumnDefByName`

```
                const auto &column_name = insert_row.columns_[column_idx];
                const ColumnDef *column_def = table_info->GetColumnDefByNam...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetColumnIDByColumnName`

```
                ColumnID column_id = 0;
                std::tie(column_id, status) = table_meta->GetColumnIDByColumnName(column_def->name());
       ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetColumnIdByName`

```
                        case 1: {
                            u64 column_idx = table_info->GetColumnIdByName(column_expr->names_[0]);
                ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetColumnIdxByID`

```
                }
                size_t table_column_idx = table_info->GetColumnIdxByID(column_def->id());
                const std::shared_ptr<Data...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetDatabaseInfo`

```
            NewTxn *new_txn = query_context_ptr_->GetNewTxn();
            auto [db_info, status] = new_txn->GetDatabaseInfo(use_command_info->db_name...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetNewLogicalNodeId`

```
    // Create logical insert node.
    auto logical_insert = std::make_shared<LogicalInsert>(bind_context_ptr->GetNewLogicalNodeId(),
                ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetNewTxn`

```
    std::shared_ptr<TableInfo> table_info;
    NewTxn *new_txn = query_context_ptr_->GetNewTxn();
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetSpecialFunctionByNameNoExcept`

```
                    auto [special_function_ptr, status] =
                        NewCatalog::GetSpecialFunctionByNameNoExcept(query_context_ptr_->sto...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetStorageMode`

```
        case StatementType::kInsert: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetTableInfo`

```
    table_info = std::make_shared<TableInfo>();
    status = table_meta->GetTableInfo(*table_info);
    if (!status.ok()) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetTableMeta`

```
    TxnTimeStamp create_timestamp;
    Status status = new_txn->GetTableMeta(schema_name, table_name, db_meta, table_meta, create_timestamp, &table_ke...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `GetTableRef`

```
    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(this->query_context_ptr_, bind_context_ptr);
    auto base_table_ref...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Got`

```
            if (!val) {
                RecoverableError(Status::SyntaxError("INSERT: Invalid input value! Got nullptr expr"));
            }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `generated`

```
                    }
                    if (column_expr->generated_) {
                        UnrecoverableError("Column expression shouldn't be ge...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `generated_`

```
                    }
                    if (column_expr->generated_) {
                        UnrecoverableError("Column expression shouldn't be ge...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `get`

```
Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == nullp...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `getline`

```
            std::string column_name;
            while (std::getline(column_name_stream, column_name, ',')) {
                // remove leading and tr...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `given`

```

    // Check if columns is given.
    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## H

### `has_default_value`

```
                const ColumnDef *column_def = table_info->GetColumnDefByIdx(column_idx);
                if (!column_def->has_default_value()) {
     ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `has_index`

```
                }
                bool has_index = false;
                status = NewCatalog::CheckColumnIfIndexed(*table_meta, column_id, has_index)...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `has_value`

```
            std::vector<std::shared_ptr<BaseExpression>> rewrite_value_list(table_column_count);
            std::vector<bool> has_value(table_column_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `header_`

```
                                                                                  statement->file_path_,
                                             ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `here`

```
Status LogicalPlanner::BuildDelete(const DeleteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    // FIXME: After supporting ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## I

### `INSERT`

```
        RecoverableError(Status::NotSupport("No insert batch row found!"));
    } else if (row_count > INSERT_BATCH_ROW_LIMIT) {
        RecoverableEr...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `INSERT_BATCH_ROW_LIMIT`

```
        RecoverableError(Status::NotSupport("No insert batch row found!"));
    } else if (row_count > INSERT_BATCH_ROW_LIMIT) {
        RecoverableEr...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `INTO`

```
    // Rearrange the inserted value to match the table.
    // SELECT INTO TABLE (c, a) VALUES (1, 2); => SELECT INTO TABLE (a, b, c) VALUES( 2, NULL,...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IdentifierValidation`

```
        const std::string &column_comment = create_table_info->column_defs_[idx]->comment();
        switch (IdentifierValidation(column_name)) {
    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IdentifierValidationStatus`

```
        switch (IdentifierValidation(column_name)) {
            case IdentifierValidationStatus::kOk:
                break;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Import`

```
        }
        // Import
        return BuildImport(statement, bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexBMP`

```
            assert(index_info->index_param_list_ != nullptr);
            IndexBMP::ValidateColumnDataType(base_table_ref, index_info->column_name_); ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexBase`

```
    IndexInfo *index_info = create_index_info->index_info_;
    std::shared_ptr<IndexBase> base_index_ptr{nullptr};
    std::string index_filename = f...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexDiskAnn`

```
            assert(index_info->index_param_list_ != nullptr);
            IndexDiskAnn::ValidateColumnDataType(base_table_ref, index_info->column_name...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexEMVB`

```
            assert(index_info->index_param_list_ != nullptr);
            IndexEMVB::ValidateColumnDataType(base_table_ref, index_info->column_name_);...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexFullText`

```
            assert(index_info->index_param_list_ != nullptr);
            IndexFullText::ValidateColumnDataType(base_table_ref, index_info->column_nam...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexHnsw`

```
            // The following check might affect performance
            IndexHnsw::ValidateColumnDataType(base_table_ref, index_info->column_name_, *(...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexIVF`

```
            assert(index_info->index_param_list_ != nullptr);
            auto ivf_ptr = IndexIVF::Make(index_name, index_comment, index_filename, {in...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexInfo`

```
Status LogicalPlanner::BuildCreateIndex(const CreateStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    auto *create_index_inf...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexSecondary`

```
        case IndexType::kSecondary: {
            IndexSecondary::ValidateColumnDataType(base_table_ref, index_info->column_name_); // may throw excep...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `IndexType`

```
    switch (index_info->index_type_) {
        case IndexType::kFullText: {
            assert(index_info->index_param_list_ != nullptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InfinityContext`

```
        case StatementType::kInsert: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Input`

```
        if (insert_row->values_.empty()) {
            RecoverableError(Status::SyntaxError("INSERT: Input value list is empty."));
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Insert`

```
        }
        case StatementType::kInsert: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InsertBinder`

```
Status LogicalPlanner::BuildInsertValue(const InsertStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    bind_context_ptr->expr...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InsertRowExpr`

```
    for (size_t idx = 0; idx < row_count; ++idx) {
        const InsertRowExpr &insert_row = *(statement->insert_rows_[idx]);
        std::vector<std:...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InsertStatement`

```
            }
            return BuildInsert(const_cast<InsertStatement *>(static_cast<const InsertStatement *>(statement)), bind_context_ptr);
      ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Invalid`

```
            if (storage_mode != StorageMode::kWritable) {
                return Status::InvalidNodeRole("Attempt to write on non-writable node");
   ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InvalidColumnName`

```
            case IdentifierValidationStatus::kInvalidName: {
                return Status::InvalidColumnName(column_name);
            }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InvalidIdentifierName`

```
        case IdentifierValidationStatus::kInvalidName: {
            return Status::InvalidIdentifierName(create_schema_info->schema_name_);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InvalidIndexName`

```
    if (table_name->empty()) {
        Status status = Status::InvalidIndexName("No index name.");
        RecoverableError(status);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InvalidIndexType`

```
        case IndexType::kInvalid: {
            Status status = Status::InvalidIndexType("Invalid index");
            RecoverableError(status);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InvalidNodeRole`

```
            if (storage_mode != StorageMode::kWritable) {
                return Status::InvalidNodeRole("Attempt to write on non-writable node");
   ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `InvalidTableName`

```
        case IdentifierValidationStatus::kInvalidName: {
            return Status::InvalidTableName(create_table_info->table_name_);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `idx`

```

    for (size_t idx = 0; idx < row_count; ++idx) {
        const auto &insert_row = statement->insert_rows_[idx];
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `import`

```

import :logical_planner;
import :bind_context;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index`

```
import :logical_create_view;
import :logical_create_index;
import :logical_delete;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_base`

```
import :default_values;
import :index_base;
import :index_ivf;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_bmp`

```
import :index_emvb;
import :index_bmp;
import :index_full_text;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_comment`

```
    auto table_name = std::make_shared<std::string>(create_index_info->table_name_);
    auto index_comment = std::make_shared<std::string>(create_ind...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_diskann`

```
import :index_hnsw;
import :index_diskann;
import :index_secondary;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_emvb`

```
import :index_secondary;
import :index_emvb;
import :index_bmp;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_filename`

```
    std::shared_ptr<IndexBase> base_index_ptr{nullptr};
    std::string index_filename = fmt::format("{}_{}", create_index_info->table_name_, *index_n...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_full_text`

```
import :index_bmp;
import :index_full_text;
import :base_table_ref;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_hnsw`

```
import :index_ivf;
import :index_hnsw;
import :index_diskann;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `index_info`

```
import create_table_info;
import create_index_info;
import create_collection_info;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalAddColumns`

```
            }
            this->logical_plan_ = std::make_shared<LogicalAddColumns>(bind_context_ptr->GetNewLogicalNodeId(), table_info, std::move(col...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalAlterIndex`

```
            auto *alter_index_statement = static_cast<AlterIndexStatement *>(statement);
            this->logical_plan_ = std::make_shared<LogicalAlt...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalCheck`

```
            this->logical_plan_ =
                std::make_shared<LogicalCheck>(bind_context_ptr->GetNewLogicalNodeId(), CheckStmtType::kSystem, std:...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalCommand`

```
            std::shared_ptr<LogicalNode> logical_command =
                std::make_shared<LogicalCommand>(bind_context_ptr->GetNewLogicalNodeId(), c...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalCreateCollection`

```

    std::shared_ptr<LogicalNode> logical_create_collection_operator = LogicalCreateCollection::Make(bind_context_ptr->GetNewLogicalNodeId(),
        ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalCreateIndex`

```

    auto logical_create_index_operator = std::make_shared<LogicalCreateIndex>(bind_context_ptr->GetNewLogicalNodeId(),
                              ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalCreateSchema`

```
    std::shared_ptr<LogicalNode> logical_create_schema_operator =
        LogicalCreateSchema::Make(bind_context_ptr->GetNewLogicalNodeId(), schema_na...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalCreateTable`

```

    std::shared_ptr<LogicalNode> logical_create_table_operator = LogicalCreateTable::Make(bind_context_ptr->GetNewLogicalNodeId(),
                  ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalCreateView`

```

    std::shared_ptr<LogicalNode> logical_create_view_operator = LogicalCreateView::Make(bind_context_ptr->GetNewLogicalNodeId(),
                    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalDropCollection`

```
    std::shared_ptr<LogicalNode> logical_drop_collection =
        std::make_shared<LogicalDropCollection>(bind_context_ptr->GetNewLogicalNodeId(),
  ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalDropColumns`

```
            }
            this->logical_plan_ = std::make_shared<LogicalDropColumns>(bind_context_ptr->GetNewLogicalNodeId(), table_info, std::move(co...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalDropIndex`

```

    std::shared_ptr<LogicalNode> logical_drop_index = std::make_shared<LogicalDropIndex>(bind_context_ptr->GetNewLogicalNodeId(),
                   ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalDropSchema`

```
    std::shared_ptr<LogicalNode> logical_drop_schema =
        std::make_shared<LogicalDropSchema>(bind_context_ptr->GetNewLogicalNodeId(), schema_nam...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalDropTable`

```
    std::shared_ptr<LogicalNode> logical_drop_table =
        std::make_shared<LogicalDropTable>(bind_context_ptr->GetNewLogicalNodeId(), schema_name_...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalDropView`

```
    std::shared_ptr<LogicalNode> logical_drop_view =
        std::make_shared<LogicalDropView>(bind_context_ptr->GetNewLogicalNodeId(), schema_name_pt...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalExplain`

```

    std::shared_ptr<LogicalExplain> explain_node = std::make_shared<LogicalExplain>(bind_context_ptr->GetNewLogicalNodeId(), statement->type_);

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalExport`

```

    std::shared_ptr<LogicalNode> logical_export = std::make_shared<LogicalExport>(bind_context_ptr->GetNewLogicalNodeId(),
                          ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalFlush`

```
Status LogicalPlanner::BuildFlushCatalog(const FlushStatement *, std::shared_ptr<BindContext> &bind_context_ptr) {
    std::shared_ptr<LogicalNode> lo...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalImport`

```

    std::shared_ptr<LogicalNode> logical_import = std::make_shared<LogicalImport>(bind_context_ptr->GetNewLogicalNodeId(),
                          ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalInsert`

```
                DataType value_type = src_value->Type();
                if ((value_type != *table_column_type) && LogicalInsert::NeedCastInInsert(val...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalNode`

```
    // Create logical insert node.
    auto logical_insert = std::make_shared<LogicalInsert>(bind_context_ptr->GetNewLogicalNodeId(),
                ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalOptimize`

```
    std::shared_ptr<LogicalNode> logical_optimize =
        std::make_shared<LogicalOptimize>(bind_context_ptr->GetNewLogicalNodeId(),
               ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalPlanner`

```

Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == null...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalRenameTable`

```
            this->logical_plan_ =
                std::make_shared<LogicalRenameTable>(bind_context_ptr->GetNewLogicalNodeId(), table_info, rename_tab...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalShow`

```
        case ShowStmtType::kDatabase: {
            this->logical_plan_ = std::make_shared<LogicalShow>(bind_context_ptr->GetNewLogicalNodeId(),
     ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `LogicalType`

```
                } else {
                    // LogicalType are same and type info is also OK.
                    dst_value = std::move(src_value);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## M

### `Make`

```
    if (bind_context_ptr.get() == nullptr) {
        bind_context_ptr = BindContext::Make(nullptr);
    }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## N

### `NULL`

```
    // Rearrange the inserted value to match the table.
    // SELECT INTO TABLE (c, a) VALUES (1, 2); => SELECT INTO TABLE (a, b, c) VALUES( 2, NULL,...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `NeedCastInInsert`

```
                DataType value_type = src_value->Type();
                if ((value_type != *table_column_type) && LogicalInsert::NeedCastInInsert(val...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `NewCatalog`

```
                    auto [special_function_ptr, status] =
                        NewCatalog::GetSpecialFunctionByNameNoExcept(query_context_ptr_->sto...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `NewInit`

```
    block_index = std::make_shared<BlockIndex>();
    block_index->NewInit(table_meta);

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `NewTxn`

```
    std::shared_ptr<TableInfo> table_info;
    NewTxn *new_txn = query_context_ptr_->GetNewTxn();
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `NoColumnDefined`

```
    if (column_count == 0) {
        return Status::NoColumnDefined(create_table_info->table_name_);
    }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Not`

```
    if (row_count == 0) {
        RecoverableError(Status::NotSupport("No insert batch row found!"));
    } else if (row_count > INSERT_BATCH_ROW_LIMI...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `NotSupport`

```
    if (row_count == 0) {
        RecoverableError(Status::NotSupport("No insert batch row found!"));
    } else if (row_count > INSERT_BATCH_ROW_LIMI...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## O

### `Only`

```
                default: {
                    Status status = Status::NotSupport("Only column or some special functions are supported to export");
  ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `OptimizeStatement`

```
            }
            return BuildOptimize(const_cast<OptimizeStatement *>(static_cast<const OptimizeStatement *>(statement)), bind_context_ptr);
...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
        // Export columns
        std::vector<ParsedExpr *> &expr_array = *statement->expr_array_;
        column_idx_array.reserve(expr_array.size())...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ParsedExprType`

```
            switch (expr->type_) {
                case ParsedExprType::kColumn: {
                    ColumnExpr *column_expr = static_cast<ColumnExp...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Prepare`

```
        }
        case StatementType::kPrepare: {
            return BuildPrepare(static_cast<const PrepareStatement *>(statement), bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `PrepareStatement`

```
        case StatementType::kPrepare: {
            return BuildPrepare(static_cast<const PrepareStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## Q

### `QueryBinder`

```
Status LogicalPlanner::BuildSelect(const SelectStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    std::unique_ptr<QueryBinder...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## R

### `Rearrange`

```
    std::vector<std::vector<std::shared_ptr<BaseExpression>>> value_list_array(row_count);
    // Rearrange the inserted value to match the table.
   ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `RenameTableStatement`

```
        case AlterStatementType::kRenameTable: {
            auto *rename_table_statement = static_cast<RenameTableStatement *>(statement);

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## S

### `SELECT`

```
    // Rearrange the inserted value to match the table.
    // SELECT INTO TABLE (c, a) VALUES (1, 2); => SELECT INTO TABLE (a, b, c) VALUES( 2, NULL,...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `STAR`

```
                    if (column_expr->star_) {
                        RecoverableError(Status::NotSupport("Not support to export STAR expression"));
 ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `SelectStatement`

```
        case StatementType::kSelect: {
            return BuildSelect(static_cast<const SelectStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `SetDBName`

```
            if (dump_index->db_name().empty()) {
                dump_index->SetDBName(query_context_ptr_->schema_name());
            }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `SetText`

```
            }
            explain_node->SetText(texts_ptr);
            break;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ShowStatement`

```
        case StatementType::kShow: {
            return BuildShow(const_cast<ShowStatement *>(static_cast<const ShowStatement *>(statement)), bind_con...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ShowStmtType`

```
    switch (statement->show_type_) {
        case ShowStmtType::kDatabase: {
            this->logical_plan_ = std::make_shared<LogicalShow>(bind_cont...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `SpecialType`

```
                        switch (special_function_ptr->special_type()) {
                            case SpecialType::kRowID: {
                      ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Specify`

```
    } else {
        // Specify the view column
        if (column_count != bound_statement_ptr->names_ptr_->size()) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `StatementType`

```
    switch (statement->Type()) {
        case StatementType::kSelect: {
            return BuildSelect(static_cast<const SelectStatement *>(statement)...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Status`

```

Status LogicalPlanner::Build(const BaseStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    if (bind_context_ptr.get() == null...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `StorageMode`

```
        case StatementType::kInsert: {
            StorageMode storage_mode = InfinityContext::instance().storage()->GetStorageMode();
            if ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `SupportBloomFilter`

```
            for (ColumnID column_id : bloom_filter_columns) {
                if (auto &def = table_def_ptr->columns()[column_id]; def->type()->Suppor...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `SyntaxError`

```
        if (insert_row->values_.empty()) {
            RecoverableError(Status::SyntaxError("INSERT: Input value list is empty."));
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## T

### `TABLE`

```
    // Rearrange the inserted value to match the table.
    // SELECT INTO TABLE (c, a) VALUES (1, 2); => SELECT INTO TABLE (a, b, c) VALUES( 2, NULL,...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `TableDef`

```

    std::shared_ptr<TableDef> table_def_ptr = TableDef::Make(std::make_shared<std::string>("default_db"),
                                           ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `TableInfo`

```

    std::shared_ptr<TableInfo> table_info;
    NewTxn *new_txn = query_context_ptr_->GetNewTxn();
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `TableMeta`

```
    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
    std::string table_key;
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `The`

```
            if (dst_value_list.size() != table_column_count) {
                RecoverableError(Status::SyntaxError(fmt::format("INSERT failed: The nu...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ToString`

```
                if (!column_def->has_default_value()) {
                    RecoverableError(Status::SyntaxError(fmt::format("INSERT: No default value...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Truncate`

```
Status LogicalPlanner::BuildDelete(const DeleteStatement *statement, std::shared_ptr<BindContext> &bind_context_ptr) {
    // FIXME: After supporting ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    std::string table_key;
    TxnTimeStamp create_timestamp;
    Status status = new_txn->GetTableMeta(schema_name, table_name, db_meta, table_meta, ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Type`

```
    }
    switch (statement->Type()) {
        case StatementType::kSelect: {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## U

### `Unexpected`

```
                        case 0: {
                            Status status = Status::UnexpectedError("No column name is given");
                    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `UnexpectedError`

```
                        case 0: {
                            Status status = Status::UnexpectedError("No column name is given");
                    ...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Uninitialized`

```
            if (storage_mode == StorageMode::kUnInitialized) {
                UnrecoverableError("Uninitialized storage mode");
            }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (storage_mode == StorageMode::kUnInitialized) {
                UnrecoverableError("Uninitialized storage mode");
            }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `UpdateStatement`

```
            }
            return BuildUpdate(static_cast<const UpdateStatement *>(statement), bind_context_ptr);
        }
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `UseCmd`

```
        case CommandType::kUse: {
            UseCmd *use_command_info = (UseCmd *)(command_statement->command_info_.get());

```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## V

### `VALUES`

```
    // Rearrange the inserted value to match the table.
    // SELECT INTO TABLE (c, a) VALUES (1, 2); => SELECT INTO TABLE (a, b, c) VALUES( 2, NULL,...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `ValidateColumnDataType`

```
            assert(index_info->index_param_list_ != nullptr);
            IndexFullText::ValidateColumnDataType(base_table_ref, index_info->column_nam...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `VerifyColumnDataType`

```

std::pair<bool, std::string> VerifyColumnDataType(const DataType &data_type) {
    switch (data_type.type()) {
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `View`

```
        }
        case DDLType::kView: {
            return BuildCreateView(statement, bind_context_ptr);
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `VirtualStore`

```
    std::string to_write_path;
    if (VirtualStore::Exists(statement->file_path_)) {
        Status status = Status::DuplicatedFile(statement->file_p...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
