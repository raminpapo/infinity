# Keywords Index: sql_statement_ut.cpp

**Source:** `src/unit_test/parser/sql_statement_ut.cpp`
**Total Keywords:** 247

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `abc`

```
    {
        std::string input_sql = "INSERT INTO t1 VALUES ('abc', 333);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `all`

```
    {
        std::string input_sql = "select * from t1 intersect select * from t2 union all select * from t3;";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `arguments_`

```
            EXPECT_EQ(where_func->func_name_, "=");
            ColumnExpr *where_left_expr = (ColumnExpr *)(*where_func->arguments_)[0];
            ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `auto`

```
        EXPECT_EQ(statement->type_, StatementType::kShow);
        auto *show_statement = (ShowStatement *)(statement);
        EXPECT_EQ(show_stateme...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `BLOCK`

```
    {
        std::string input_sql = "SHOW TABLE default_db.t1 SEGMENT 3 BLOCKS";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `BLOCKS`

```
    {
        std::string input_sql = "SHOW TABLE default_db.t1 SEGMENT 3 BLOCKS";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `BaseStatement`

```

        BaseStatement *statement = (*result->statements_ptr_)[0];
        EXPECT_EQ(statement->type_, StatementType::kShow);
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class StatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `base_statement`

```
import sql_parser;
import base_statement;
import create_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `block_id_`

```
        EXPECT_EQ(show_statement->segment_id_.value(), 3);
        EXPECT_EQ(show_statement->block_id_.value(), 5);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `CREATE`

```
    {
        std::string input_sql = "CREATE TABLE t1 AS SELECT a, b FROM t2;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `ColumnExpr`

```
            {
                ColumnExpr *col0 = (ColumnExpr *)(*select->select_list_)[0];
                ColumnExpr *col1 = (ColumnExpr *)(*select->...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `ConflictType`

```
        EXPECT_EQ(create_statement->create_info_->type_, DDLType::kIndex);
        EXPECT_EQ(create_statement->create_info_->conflict_type_, ConflictT...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `ConstantExpr`

```
            ColumnExpr *where_left_expr = (ColumnExpr *)(*where_func->arguments_)[0];
            ConstantExpr *where_right_expr = (ConstantExpr *)(*w...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `CopyFileType`

```
            auto *copy_statement = (CopyStatement *)(statement);
            EXPECT_EQ(copy_statement->copy_file_type_, CopyFileType::kCSV);
         ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `CopyStatement`

```
            EXPECT_EQ(statement->type_, StatementType::kCopy);
            auto *copy_statement = (CopyStatement *)(statement);
            EXPECT_EQ(...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `CreateIndexInfo`

```

        auto create_index_info = static_cast<CreateIndexInfo *>(create_statement->create_info_.get());
        EXPECT_EQ(create_index_info->index_nam...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `CreateStatement`

```
            EXPECT_EQ(statement->type_, StatementType::kCreate);
            auto *create_statement = (CreateStatement *)(statement);
            EXPE...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `CreateTableInfo`

```
            EXPECT_EQ(create_statement->create_info_->type_, DDLType::kTable);
            CreateTableInfo *table_info = (CreateTableInfo *)create_sta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class StatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `col0`

```
            {
                ColumnExpr *col0 = (ColumnExpr *)(*select->select_list_)[0];
                ColumnExpr *col1 = (ColumnExpr *)(*select->...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `col1`

```
                ColumnExpr *col0 = (ColumnExpr *)(*select->select_list_)[0];
                ColumnExpr *col1 = (ColumnExpr *)(*select->select_list_)[...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `column_expr`

```
import insert_statement;
import column_expr;
import function_expr;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `column_name`

```
            UpdateExpr *up0_expr = (*update_statement->update_expr_array_)[0];
            EXPECT_EQ(up0_expr->column_name, "a");
            EXPECT_E...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `column_name_`

```
        EXPECT_EQ(index_info1->index_type_, IndexType::kIVF);
        EXPECT_EQ(index_info1->column_name_, "c1");
        EXPECT_EQ(index_info1->index...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `conflict_type_`

```
        EXPECT_EQ(create_statement->create_info_->type_, DDLType::kIndex);
        EXPECT_EQ(create_statement->create_info_->conflict_type_, ConflictT...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `constant_expr`

```
import function_expr;
import constant_expr;
import extra_ddl_info;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `copy_file_type_`

```
            auto *copy_statement = (CopyStatement *)(statement);
            EXPECT_EQ(copy_statement->copy_file_type_, CopyFileType::kCSV);
         ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `copy_from_`

```
            EXPECT_EQ(copy_statement->copy_file_type_, CopyFileType::kCSV);
            EXPECT_EQ(copy_statement->copy_from_, false);
            EXPE...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `copy_statement`

```
import drop_statement;
import copy_statement;
import show_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `create_index_info`

```
import extra_ddl_info;
import create_index_info;
import create_table_info;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `create_info_`

```
            auto *create_statement = (CreateStatement *)(statement);
            EXPECT_EQ(create_statement->create_info_->type_, DDLType::kTable);
  ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `create_statement`

```
import base_statement;
import create_statement;
import drop_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `create_table_info`

```
import create_index_info;
import create_table_info;
import drop_table_info;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `csv`

```
    {
        std::string input_sql = "copy t1 to '/usr/filename' with (format csv, header, delimiter '|');";
        parser->Parse(input_sql, result....
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## D

### `DATABASE`

```
    {
        std::string input_sql = "SHOW DATABASE default_db";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `DDLType`

```
            auto *create_statement = (CreateStatement *)(statement);
            EXPECT_EQ(create_statement->create_info_->type_, DDLType::kTable);
  ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `DESCRIBE`

```
    {
        std::string input_sql = "DESCRIBE t1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `DROP`

```
    {
        std::string input_sql = "DROP INDEX index1 ON table1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `DropIndexInfo`

```
            EXPECT_EQ(drop_statement->drop_info_->type_, DDLType::kIndex);
            DropIndexInfo *drop_info = (DropIndexInfo *)drop_statement->dro...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `DropStatement`

```
            EXPECT_EQ(statement->type_, StatementType::kDrop);
            auto *drop_statement = (DropStatement *)(statement);
            EXPECT_EQ(...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `DropTableInfo`

```
            EXPECT_EQ(drop_statement->drop_info_->type_, DDLType::kTable);
            DropTableInfo *drop_info = (DropTableInfo *)drop_statement->dro...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `db_name_`

```
            EXPECT_EQ(t1->table_name_, "t1");
            EXPECT_EQ(t1->db_name_, "");

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `def`

```
    {
        std::string input_sql = "SHOW DATABASE default_db";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `default_db`

```
    {
        std::string input_sql = "SHOW DATABASE default_db";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `delimiter`

```
    {
        std::string input_sql = "copy t1 to '/usr/filename' with (format csv, header, delimiter '|');";
        parser->Parse(input_sql, result....
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `delimiter_`

```
            EXPECT_EQ(copy_statement->header_, true);
            EXPECT_EQ(copy_statement->delimiter_, '|');
        }
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `drop_index_info`

```
import drop_table_info;
import drop_index_info;
import table_reference;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `drop_info`

```
            auto *drop_statement = (DropStatement *)(statement);
            EXPECT_EQ(drop_statement->drop_info_->type_, DDLType::kIndex);
          ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `drop_info_`

```
            auto *drop_statement = (DropStatement *)(statement);
            EXPECT_EQ(drop_statement->drop_info_->type_, DDLType::kIndex);
          ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `drop_statement`

```
import create_statement;
import drop_statement;
import copy_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `drop_table_info`

```
import create_table_info;
import drop_table_info;
import drop_index_info;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## E

### `EXISTS`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (c1) USING IVF WITH(metric = l2);";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `EXPECT_EQ`

```
        BaseStatement *statement = (*result->statements_ptr_)[0];
        EXPECT_EQ(statement->type_, StatementType::kShow);
        auto *show_statem...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
            EXPECT_EQ(where_left_expr->names_[0], "c");
            EXPECT_STREQ(where_right_expr->str_value_, "O'K");

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `EXPECT_TRUE`

```

        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `empty`

```

        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `error_message_`

```

        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `extra_ddl_info`

```
import constant_expr;
import extra_ddl_info;
import create_index_info;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## F

### `FROM`

```
    {
        std::string input_sql = "CREATE TABLE t1 AS SELECT a, b FROM t2;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `FunctionExpr`

```
            EXPECT_EQ(update_statement->schema_name_, "");
            FunctionExpr *where_func = (FunctionExpr *)(update_statement->where_expr_);
   ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `false`

```
        EXPECT_EQ(show_statement->schema_name_, "default_db");
        EXPECT_EQ(show_statement->index_name_.has_value(), false);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `file_path_`

```
            EXPECT_EQ(copy_statement->table_name_, "t1");
            EXPECT_EQ(copy_statement->file_path_, "/usr/filename");
            EXPECT_EQ(co...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `filename`

```
    {
        std::string input_sql = "copy t1 to '/usr/filename' with (format csv, header, delimiter '|');";
        parser->Parse(input_sql, result....
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `format`

```
    {
        std::string input_sql = "copy t1 to '/usr/filename' with (format csv, header, delimiter '|');";
        parser->Parse(input_sql, result....
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `from`

```
                EXPECT_EQ(select->table_ref_->type_, TableRefType::kTable);
                auto *from_table = (TableReference *)select->table_ref_;
 ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `from_table`

```
                EXPECT_EQ(select->table_ref_->type_, TableRefType::kTable);
                auto *from_table = (TableReference *)select->table_ref_;
 ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `func_name_`

```
            FunctionExpr *where_func = (FunctionExpr *)(update_statement->where_expr_);
            EXPECT_EQ(where_func->func_name_, "=");
          ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import constant_expr;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## G

### `get`

```
        std::string input_sql = "SHOW DATABASE default_db";
        parser->Parse(input_sql, result.get());

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import sql_parser;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `good_test1`

```

TEST_F(StatementParsingTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## H

### `has_value`

```
        EXPECT_EQ(show_statement->schema_name_, "default_db");
        EXPECT_EQ(show_statement->index_name_.has_value(), false);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `header`

```
    {
        std::string input_sql = "copy t1 to '/usr/filename' with (format csv, header, delimiter '|');";
        parser->Parse(input_sql, result....
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `header_`

```
            EXPECT_EQ(copy_statement->file_path_, "/usr/filename");
            EXPECT_EQ(copy_statement->header_, true);
            EXPECT_EQ(copy_s...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## I

### `INDEX`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (c1) USING IVF WITH(metric = l2);";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `INSERT`

```
    {
        std::string input_sql = "INSERT INTO t1 VALUES ('abc', 333);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `INTO`

```
    {
        std::string input_sql = "INSERT INTO t1 VALUES ('abc', 333);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `IVF`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (c1) USING IVF WITH(metric = l2);";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `IndexInfo`

```

        auto create_index_info = static_cast<CreateIndexInfo *>(create_statement->create_info_.get());
        EXPECT_EQ(create_index_info->index_nam...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `IndexType`

```
        IndexInfo *index_info1 = create_index_info->index_info_;
        EXPECT_EQ(index_info1->index_type_, IndexType::kIVF);
        EXPECT_EQ(index...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `InsertStatement`

```
            EXPECT_EQ(statement->type_, StatementType::kInsert);
            auto *insert_statement = (InsertStatement *)(statement);
            EXPE...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `idx1`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (c1) USING IVF WITH(metric = l2);";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `index1`

```
    {
        std::string input_sql = "DROP INDEX index1 ON table1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `index_info1`

```

        IndexInfo *index_info1 = create_index_info->index_info_;
        EXPECT_EQ(index_info1->index_type_, IndexType::kIVF);
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `index_info_`

```

        IndexInfo *index_info1 = create_index_info->index_info_;
        EXPECT_EQ(index_info1->index_type_, IndexType::kIVF);
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `index_name_`

```
        EXPECT_EQ(show_statement->schema_name_, "default_db");
        EXPECT_EQ(show_statement->index_name_.has_value(), false);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `index_param_list_`

```
        EXPECT_EQ(index_info1->column_name_, "c1");
        EXPECT_EQ(index_info1->index_param_list_->size(), 1u);
        EXPECT_EQ((*index_info1->in...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `index_type_`

```
        IndexInfo *index_info1 = create_index_info->index_info_;
        EXPECT_EQ(index_info1->index_type_, IndexType::kIVF);
        EXPECT_EQ(index...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.sql_statement;

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.sql_statement;

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `input_sql`

```
    {
        std::string input_sql = "SHOW DATABASE default_db";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `insert0_expr`

```

            ConstantExpr *insert0_expr = (ConstantExpr *)(insert_statement->insert_rows_.at(0)->values_[0].get());
            EXPECT_STREQ(insert0_e...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `insert1_expr`

```
            EXPECT_STREQ(insert0_expr->str_value_, "abc");
            ConstantExpr *insert1_expr = (ConstantExpr *)(insert_statement->insert_rows_.at...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `insert2_expr`

```

            ConstantExpr *insert2_expr = (ConstantExpr *)(insert_statement->insert_rows_.at(1)->values_[0].get());
            EXPECT_STREQ(insert2_e...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `insert3_expr`

```
            EXPECT_STREQ(insert2_expr->str_value_, "def");
            ConstantExpr *insert3_expr = (ConstantExpr *)(insert_statement->insert_rows_.at...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `insert_rows_`

```
            EXPECT_EQ(insert_statement->schema_name_, "");
            EXPECT_EQ(insert_statement->insert_rows_.size(), 1u);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `insert_statement`

```
import update_statement;
import insert_statement;
import column_expr;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `integer_value_`

```
            EXPECT_EQ(up0_expr->column_name, "a");
            EXPECT_EQ(((ConstantExpr *)(up0_expr->value))->integer_value_, 1);
            UpdateEx...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `intersect`

```
    {
        std::string input_sql = "select * from t1 intersect select * from t2 union all select * from t3;";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## J

### `json`

```
    {
        std::string input_sql = "copy t1 to '/usr/filename' with (format json, header, delimiter '|');";
        parser->Parse(input_sql, result...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## M

### `make_shared`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `metric`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (c1) USING IVF WITH(metric = l2);";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## N

### `NOT`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (c1) USING IVF WITH(metric = l2);";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `names_`

```
                ColumnExpr *col1 = (ColumnExpr *)(*select->select_list_)[1];
                EXPECT_EQ(col0->names_[0], "a");
                EXPECT_E...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class StatementParsingTest : public BaseTest {};
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `nested_select_`

```

            TableReference *t2 = (TableReference *)select_statement->nested_select_->table_ref_;
            EXPECT_EQ(t2->table_name_, "t2");
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `nullptr`

```
        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## P

### `Parse`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `ParserResult`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `param_name_`

```
        EXPECT_EQ(index_info1->index_param_list_->size(), 1u);
        EXPECT_EQ((*index_info1->index_param_list_)[0]->param_name_, "metric");
       ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `param_value_`

```
        EXPECT_EQ((*index_info1->index_param_list_)[0]->param_name_, "metric");
        EXPECT_EQ((*index_info1->index_param_list_)[0]->param_value_, ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `parser`

```
import global_resource_usage;
import sql_parser;
import base_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `parser_result`

```
import table_reference;
import parser_result;
import statement_common;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class StatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## R

### `Reset`

```

        result->Reset();
    }
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `result`

```
import table_reference;
import parser_result;
import statement_common;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## S

### `SEGMENT`

```
    {
        std::string input_sql = "SHOW TABLE t1 SEGMENTS";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `SEGMENTS`

```
    {
        std::string input_sql = "SHOW TABLE t1 SEGMENTS";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `SELECT`

```
    {
        std::string input_sql = "CREATE TABLE t1 AS SELECT a, b FROM t2;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `SET`

```
    {
        std::string input_sql = "UPDATE t1 SET a = 1, b = 2 WHERE c = 'O''K';";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `SHOW`

```
    {
        std::string input_sql = "SHOW DATABASE default_db";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `SQLParser`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `SelectStatement`

```
            EXPECT_EQ(table_info->schema_name_, "");
            auto *select = (SelectStatement *)(table_info->select_);
            {
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `SetOperatorType`

```
            auto *select_statement = (SelectStatement *)(statement);
            EXPECT_EQ(select_statement->set_op_, SetOperatorType::kExcept);
     ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `ShowStatement`

```
        EXPECT_EQ(statement->type_, StatementType::kShow);
        auto *show_statement = (ShowStatement *)(statement);
        EXPECT_EQ(show_stateme...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `ShowStmtType`

```
        auto *show_statement = (ShowStatement *)(statement);
        EXPECT_EQ(show_statement->show_type_, ShowStmtType::kDatabase);
        EXPECT_EQ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `StatementParsingTest`

```
using namespace infinity;
class StatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `StatementType`

```
        BaseStatement *statement = (*result->statements_ptr_)[0];
        EXPECT_EQ(statement->type_, StatementType::kShow);
        auto *show_statem...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `schema_name_`

```
        EXPECT_EQ(show_statement->table_name_, "");
        EXPECT_EQ(show_statement->schema_name_, "default_db");
        EXPECT_EQ(show_statement->i...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `segment_id_`

```
        EXPECT_EQ(show_statement->index_name_.has_value(), false);
        EXPECT_EQ(show_statement->segment_id_.value(), 1);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `select`

```
import show_statement;
import select_statement;
import update_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `select_`

```
import show_statement;
import select_statement;
import update_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `select_list_`

```
            {
                ColumnExpr *col0 = (ColumnExpr *)(*select->select_list_)[0];
                ColumnExpr *col1 = (ColumnExpr *)(*select->...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `select_statement`

```
import show_statement;
import select_statement;
import update_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `set_op_`

```
            auto *select_statement = (SelectStatement *)(statement);
            EXPECT_EQ(select_statement->set_op_, SetOperatorType::kExcept);
     ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `shared_ptr`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `show_statement`

```
import copy_statement;
import show_statement;
import select_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `show_type_`

```
        auto *show_statement = (ShowStatement *)(statement);
        EXPECT_EQ(show_statement->show_type_, ShowStmtType::kDatabase);
        EXPECT_EQ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `size`

```
            EXPECT_EQ(insert_statement->schema_name_, "");
            EXPECT_EQ(insert_statement->insert_rows_.size(), 1u);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `sql_parser`

```
import global_resource_usage;
import sql_parser;
import base_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `sql_statement`

```

module infinity_core:ut.sql_statement;

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `statement`

```

module infinity_core:ut.sql_statement;

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `statement_common`

```
import parser_result;
import statement_common;

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `statements_ptr_`

```
        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `static_cast`

```
        EXPECT_EQ(statement->type_, StatementType::kCreate);
        auto create_statement = static_cast<CreateStatement *>(statement);
        EXPECT...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `std`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `str_value_`

```
            EXPECT_EQ(where_left_expr->names_[0], "c");
            EXPECT_STREQ(where_right_expr->str_value_, "O'K");

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `string`

```
    {
        std::string input_sql = "SHOW DATABASE default_db";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## T

### `TABLE`

```
    {
        std::string input_sql = "CREATE TABLE t1 AS SELECT a, b FROM t2;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `TABLES`

```
    {
        std::string input_sql = "SHOW TABLES;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `TEST_F`

```

TEST_F(StatementParsingTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `TableRefType`

```

                EXPECT_EQ(select->table_ref_->type_, TableRefType::kTable);
                auto *from_table = (TableReference *)select->table_ref_;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `TableReference`

```
                EXPECT_EQ(select->table_ref_->type_, TableRefType::kTable);
                auto *from_table = (TableReference *)select->table_ref_;
 ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `table1`

```
    {
        std::string input_sql = "DROP INDEX index1 ON table1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `table_info`

```
import create_index_info;
import create_table_info;
import drop_table_info;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `table_name_`

```
        EXPECT_EQ(show_statement->show_type_, ShowStmtType::kDatabase);
        EXPECT_EQ(show_statement->table_name_, "");
        EXPECT_EQ(show_sta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `table_ref_`

```

                EXPECT_EQ(select->table_ref_->type_, TableRefType::kTable);
                auto *from_table = (TableReference *)select->table_ref_;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `table_reference`

```
import drop_index_info;
import table_reference;
import parser_result;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `true`

```
            EXPECT_EQ(copy_statement->file_path_, "/usr/filename");
            EXPECT_EQ(copy_statement->header_, true);
            EXPECT_EQ(copy_s...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `type_`

```
        BaseStatement *statement = (*result->statements_ptr_)[0];
        EXPECT_EQ(statement->type_, StatementType::kShow);
        auto *show_statem...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## U

### `UPDATE`

```
    {
        std::string input_sql = "UPDATE t1 SET a = 1, b = 2 WHERE c = 'O''K';";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `USING`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (c1) USING IVF WITH(metric = l2);";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `UpdateExpr`

```

            UpdateExpr *up0_expr = (*update_statement->update_expr_array_)[0];
            EXPECT_EQ(up0_expr->column_name, "a");
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `UpdateStatement`

```
            EXPECT_EQ(statement->type_, StatementType::kUpdate);
            auto *update_statement = (UpdateStatement *)(statement);
            EXPE...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `union`

```
    {
        std::string input_sql = "select * from t1 intersect select * from t2 union all select * from t3;";
        parser->Parse(input_sql, resu...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `up0_expr`

```

            UpdateExpr *up0_expr = (*update_statement->update_expr_array_)[0];
            EXPECT_EQ(up0_expr->column_name, "a");
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `up1_expr`

```
            EXPECT_EQ(((ConstantExpr *)(up0_expr->value))->integer_value_, 1);
            UpdateExpr *up1_expr = (*update_statement->update_expr_arra...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `update_expr_array_`

```

            UpdateExpr *up0_expr = (*update_statement->update_expr_array_)[0];
            EXPECT_EQ(up0_expr->column_name, "a");
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `update_statement`

```
import select_statement;
import update_statement;
import insert_statement;
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class StatementParsingTest : public BaseTest {};
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `usr`

```
    {
        std::string input_sql = "copy t1 to '/usr/filename' with (format csv, header, delimiter '|');";
        parser->Parse(input_sql, result....
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## V

### `VALUES`

```
    {
        std::string input_sql = "INSERT INTO t1 VALUES ('abc', 333);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `value`

```
        EXPECT_EQ(show_statement->schema_name_, "default_db");
        EXPECT_EQ(show_statement->index_name_.has_value(), false);

```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `values_`

```

            ConstantExpr *insert0_expr = (ConstantExpr *)(insert_statement->insert_rows_.at(0)->values_[0].get());
            EXPECT_STREQ(insert0_e...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `WHERE`

```
    {
        std::string input_sql = "UPDATE t1 SET a = 1, b = 2 WHERE c = 'O''K';";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `where_expr_`

```
            EXPECT_EQ(update_statement->schema_name_, "");
            FunctionExpr *where_func = (FunctionExpr *)(update_statement->where_expr_);
   ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `where_func`

```
            EXPECT_EQ(update_statement->schema_name_, "");
            FunctionExpr *where_func = (FunctionExpr *)(update_statement->where_expr_);
   ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `where_left_expr`

```
            EXPECT_EQ(where_func->func_name_, "=");
            ColumnExpr *where_left_expr = (ColumnExpr *)(*where_func->arguments_)[0];
            ...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `where_right_expr`

```
            ColumnExpr *where_left_expr = (ColumnExpr *)(*where_func->arguments_)[0];
            ConstantExpr *where_right_expr = (ConstantExpr *)(*w...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_statement_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
