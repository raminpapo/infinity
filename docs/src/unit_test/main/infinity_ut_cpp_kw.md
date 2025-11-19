# Keywords Index: infinity_ut.cpp

**Source:** `src/unit_test/main/infinity_ut.cpp`
**Total Keywords:** 227

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `active_txn_count`

```
    {
        QueryResult result = infinity->ShowVariable("active_txn_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `active_wal_filename`

```
    {
        QueryResult result = infinity->ShowVariable("active_wal_filename", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `auto`

```
        std::string col_name = "col1";
        auto col_def = new ColumnDef(0, col_type, col_name, std::set<ConstraintType>());
        column_defs.em...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class InfinityTest : public BaseTest {};

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `big_int`

```
        EXPECT_EQ(value.type().type(), LogicalType::kBigInt);
        EXPECT_EQ(value.value_.big_int, 11);

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `buffer_object_count`

```
    {
        QueryResult result = infinity->ShowVariable("buffer_object_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `buffer_usage`

```
    {
        QueryResult result = infinity->ShowVariable("buffer_usage", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ColumnCount`

```
        EXPECT_EQ(result.result_table_->row_count(), 1);
        EXPECT_EQ(result.result_table_->ColumnCount(), 3u);
        EXPECT_EQ(result.result_t...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ColumnDef`

```
        size_t column_count = 2;
        //        Vector<std::shared_ptr<ColumnDef>> columns;
        std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ColumnExpr`

```
        std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
        ColumnExpr *col1 = new ColumnExpr();
        col1->names_...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ConstantExpr`

```
        std::vector<std::unique_ptr<ParsedExpr>> values{};
        auto value1 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        value1...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ConstraintType`

```
        std::string col_name = "col1";
        auto col_def = new ColumnDef(0, col_type, col_name, std::set<ConstraintType>());
        column_defs.em...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `CreateDatabase`

```
    {
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `CreateDatabaseOptions`

```
    {
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `CreateTable`

```

        CreateTableOptions create_table_opts;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `CreateTableOptions`

```

        CreateTableOptions create_table_opts;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `c_str`

```
        const std::string &s2 = value.GetVarchar();
        EXPECT_STREQ(s2.c_str(), "default_db");
    }
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `cases`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class InfinityTest : public BaseTest {};

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `col1`

```
        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::string col_name = "col1";
        auto co...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `col1_name`

```
        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::string col1_name = "col1";
        auto co...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `col2`

```
        col_type = std::make_shared<DataType>(LogicalType::kBigInt);
        col_name = "col2";
        col_def = new ColumnDef(1, col_type, col_name,...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `col2_name`

```
        col_type = std::make_shared<DataType>(LogicalType::kSmallInt);
        std::string col2_name = "col2";
        col_def = new ColumnDef(1, col_...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `col_def`

```
        std::string col_name = "col1";
        auto col_def = new ColumnDef(0, col_type, col_name, std::set<ConstraintType>());
        column_defs.em...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `col_name`

```
        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::string col_name = "col1";
        auto co...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `col_type`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::string col_name = "col1";
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `column_count`

```

        size_t column_count = 2;
        //        Vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `column_def`

```
import insert_row_expr;
import column_def;
import data_type;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `column_defs`

```
        //        Vector<std::shared_ptr<ColumnDef>> columns;
        std::vector<ColumnDef *> column_defs;
        column_defs.reserve(column_count);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `column_expr`

```
import search_expr;
import column_expr;
import insert_row_expr;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `columns`

```
        size_t column_count = 2;
        //        Vector<std::shared_ptr<ColumnDef>> columns;
        std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `columns_`

```
        auto insert_row = new InsertRowExpr();
        insert_row->columns_ = std::move(columns);
        insert_row->values_ = std::move(values);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `command_statement`

```

#include "statement/command_statement.h"
#include "unit_test/gtest_expand.h"
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `connected_timestamp`

```
    {
        QueryResult result = infinity->ShowVariable("connected_timestamp", SetScope::kSession);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `const`

```
import parsed_expr;
import constant_expr;
import search_expr;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `constant_expr`

```
import parsed_expr;
import constant_expr;
import search_expr;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `create`

```
    {
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `create_db_opts`

```
    {
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `create_table_opts`

```

        CreateTableOptions create_table_opts;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `current_timestamp`

```
    {
        QueryResult result = infinity->ShowVariable("current_timestamp", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## D

### `DataBlock`

```
        EXPECT_EQ(result.result_table_->GetColumnNameById(0), "database");
        EXPECT_EQ(result.result_table_->DataBlockCount(), 1u);
        std:...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `DataBlockCount`

```
        EXPECT_EQ(result.result_table_->GetColumnNameById(0), "database");
        EXPECT_EQ(result.result_table_->DataBlockCount(), 1u);
        std:...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `DataType`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::string col_name = "col1";
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Destroy`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `DropDatabase`

```

        DropDatabaseOptions drop_db_opts;
        result = infinity->DropDatabase("db1", drop_db_opts);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `DropDatabaseOptions`

```

        DropDatabaseOptions drop_db_opts;
        result = infinity->DropDatabase("db1", drop_db_opts);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `DropTable`

```

        DropTableOptions drop_table_opts;
        result = infinity->DropTable("default_db", "table1", drop_table_opts);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `DropTableOptions`

```

        DropTableOptions drop_table_opts;
        result = infinity->DropTable("default_db", "table1", drop_table_opts);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `data_block`

```
import :query_result;
import :data_block;
import :value;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `data_table`

```
import :query_options;
import :data_table;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `database`

```
        EXPECT_EQ(result.result_table_->ColumnCount(), 3u);
        EXPECT_EQ(result.result_table_->GetColumnNameById(0), "database");
        EXPECT_...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `databases`

```
        infinity->Query("create database db1;");
        QueryResult result = infinity->Query("show databases;");
        std::shared_ptr<DataBlock> d...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `db1`

```
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
        QueryResult result = infinity->List...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `db2`

```

        result = infinity->GetDatabase("db2");
        EXPECT_FALSE(result.IsOk());
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `default_db`

```
        const std::string &s2 = value.GetVarchar();
        EXPECT_STREQ(s2.c_str(), "default_db");
    }
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `dirty`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `drop`

```

        DropDatabaseOptions drop_db_opts;
        result = infinity->DropDatabase("db1", drop_db_opts);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `drop_db_opts`

```

        DropDatabaseOptions drop_db_opts;
        result = infinity->DropDatabase("db1", drop_db_opts);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `drop_table_opts`

```

        DropTableOptions drop_table_opts;
        result = infinity->DropTable("default_db", "table1", drop_table_opts);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        QueryResult result = infinity->ListDatabases();
        EXPECT_EQ(result.result_table_->row_count(), 1);
        EXPECT_EQ(result.result_table...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        result = infinity->GetDatabase("db2");
        EXPECT_FALSE(result.IsOk());

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        const std::string &s2 = value.GetVarchar();
        EXPECT_STREQ(s2.c_str(), "default_db");
    }
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        result = infinity->GetDatabase("db1");
        EXPECT_TRUE(result.IsOk());

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Earlier`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `emplace_back`

```
        auto col_def = new ColumnDef(0, col_type, col_name, std::set<ConstraintType>());
        column_defs.emplace_back(col_def);

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `error`

```
    {
        QueryResult result = infinity->ShowVariable("error", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), false);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## F

### `false`

```
            infinity
                ->Search("default_db", "table1", search_expr, nullptr, nullptr, nullptr, output_columns, nullptr, nullptr, nullpt...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `filter`

```
        //                           Vector<Pair<ParsedExpr *, ParsedExpr *>> &fts_expr,
        //                           ParsedExpr *filter,
    ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `first`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `fts_expr`

```
        //        QueryResult Search(Vector<Pair<ParsedExpr *, ParsedExpr *>> &vector_expr,
        //                           Vector<Pair<ParsedExp...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## G

### `GetColumnNameById`

```
        EXPECT_EQ(result.result_table_->ColumnCount(), 3u);
        EXPECT_EQ(result.result_table_->GetColumnNameById(0), "database");
        EXPECT_...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `GetDataBlockById`

```
        EXPECT_EQ(result.result_table_->DataBlockCount(), 1u);
        std::shared_ptr<DataBlock> data_block = result.result_table_->GetDataBlockById(...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `GetDatabase`

```

        result = infinity->GetDatabase("db1");
        EXPECT_TRUE(result.IsOk());
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `GetHomeDir`

```
    infinity::Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `GetTable`

```

        result = infinity->GetTable("default_db", "table1");
        EXPECT_TRUE(result.IsOk());
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `GetValue`

```
        EXPECT_EQ(data_block->row_count(), 1u);
        Value value = data_block->GetValue(0, 0);
        const std::string &s2 = value.GetVarchar();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `GetVarchar`

```
        Value value = data_block->GetValue(0, 0);
        const std::string &s2 = value.GetVarchar();
        EXPECT_STREQ(s2.c_str(), "default_db");
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `gtest_expand`

```
#include "statement/command_statement.h"
#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Infinity`

```
using namespace infinity;
class InfinityTest : public BaseTest {};

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `InfinityTest`

```
using namespace infinity;
class InfinityTest : public BaseTest {};

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Insert`

```
        values.emplace_back(std::move(value2));
        auto insert_row = new InsertRowExpr();
        insert_row->columns_ = std::move(columns);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `InsertRowExpr`

```
        values.emplace_back(std::move(value2));
        auto insert_row = new InsertRowExpr();
        insert_row->columns_ = std::move(columns);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `IsOk`

```
        result = infinity->GetDatabase("db1");
        EXPECT_TRUE(result.IsOk());

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `include`

```

#include "statement/command_statement.h"
#include "unit_test/gtest_expand.h"
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.infinity;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.infinity;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `insert_row`

```
import column_expr;
import insert_row_expr;
import column_def;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `insert_row_expr`

```
import column_expr;
import insert_row_expr;
import column_def;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `insert_rows`

```
        insert_row->values_ = std::move(values);
        std::vector<InsertRowExpr *> *insert_rows = new std::vector<InsertRowExpr *>();
        inser...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `instance`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `integer_value_`

```
        auto value1 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        value1->integer_value_ = 11;
        values.emplace_back(std::mov...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import parsed_expr;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ListDatabases`

```
    {
        QueryResult result = infinity->ListDatabases();
        EXPECT_EQ(result.result_table_->row_count(), 1);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `LiteralType`

```
        std::vector<std::unique_ptr<ParsedExpr>> values{};
        auto value1 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        value1...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `LocalConnect`

```

    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `LocalDisconnect`

```
    }
    infinity->LocalDisconnect();

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `LocalInit`

```
    RemoveDbDirs();
    Infinity::LocalInit(path);

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `LocalUnInit`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
    std::string path = GetHomeDir()...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `LogicalType`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::string col_name = "col1";
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `leave`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## M

### `make_shared`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kBoolean);
        std::string col_name = "col1";
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `make_unique`

```
        std::vector<std::unique_ptr<ParsedExpr>> values{};
        auto value1 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        value1...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `move`

```
    std::string path = GetHomeDir();
    RemoveDbDirs();
    Infinity::LocalInit(path);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## N

### `names_`

```
        ColumnExpr *col1 = new ColumnExpr();
        col1->names_.emplace_back(col1_name);
        output_columns->emplace_back(col1);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class InfinityTest : public BaseTest {};
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `new`

```
        std::string col_name = "col1";
        auto col_def = new ColumnDef(0, col_type, col_name, std::set<ConstraintType>());
        column_defs.em...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `next_transaction_id`

```
    {
        QueryResult result = infinity->ShowVariable("next_transaction_id", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `nullptr`

```

        SearchExpr *search_expr = nullptr;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `offset`

```
        //                           Vector<ParsedExpr *> *output_columns,
        //                           ParsedExpr *offset,
        //        ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `output_columns`

```
        //                           ParsedExpr *filter,
        //                           Vector<ParsedExpr *> *output_columns,
        //        ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## P

### `Pair`

```

        //        QueryResult Search(Vector<Pair<ParsedExpr *, ParsedExpr *>> &vector_expr,
        //                           Vector<Pair<ParsedEx...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ParsedExpr`

```

        //        Vector<String> *columns, Vector<Vector<ParsedExpr *> *> *values

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `parsed_expr`

```
import internal_types;
import parsed_expr;
import constant_expr;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `path`

```
    infinity::Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `profile`

```
    {
        QueryResult result = infinity->ShowVariable("profile_record_capacity", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `profile_record_capacity`

```
    {
        QueryResult result = infinity->ShowVariable("profile_record_capacity", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class InfinityTest : public BaseTest {};

```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## Q

### `Query`

```
    {
        QueryResult result = infinity->ListDatabases();
        EXPECT_EQ(result.result_table_->row_count(), 1);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `QueryResult`

```
    {
        QueryResult result = infinity->ListDatabases();
        EXPECT_EQ(result.result_table_->row_count(), 1);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `query_count`

```
    {
        QueryResult result = infinity->ShowVariable("query_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `query_options`

```
import :value;
import :query_options;
import :data_table;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `query_result`

```
import :infinity;
import :query_result;
import :data_block;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
    std::string path = GetHomeDir();
    RemoveDbDirs();
    Infinity::LocalInit(path);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `result`

```
import :infinity;
import :query_result;
import :data_block;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `result_table_`

```
        QueryResult result = infinity->ListDatabases();
        EXPECT_EQ(result.result_table_->row_count(), 1);
        EXPECT_EQ(result.result_table...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `row_count`

```
        QueryResult result = infinity->ListDatabases();
        EXPECT_EQ(result.result_table_->row_count(), 1);
        EXPECT_EQ(result.result_table...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## S

### `Search`

```

        //        QueryResult Search(Vector<Pair<ParsedExpr *, ParsedExpr *>> &vector_expr,
        //                           Vector<Pair<ParsedEx...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `SearchExpr`

```

        SearchExpr *search_expr = nullptr;

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `SetScope`

```
    {
        QueryResult result = infinity->ShowVariable("total_commit_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ShowTables`

```

        result = infinity->ShowTables("default_db");
        std::shared_ptr<DataBlock> data_block = result.result_table_->GetDataBlockById(0);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `ShowVariable`

```
    {
        QueryResult result = infinity->ShowVariable("total_commit_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `String`

```

        //        Vector<String> *columns, Vector<Vector<ParsedExpr *> *> *values

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `schedule_policy`

```
    {
        QueryResult result = infinity->ShowVariable("schedule_policy", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `search_expr`

```
import constant_expr;
import search_expr;
import column_expr;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `session_count`

```
    {
        QueryResult result = infinity->ShowVariable("session_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `set`

```
        std::string col_name = "col1";
        auto col_def = new ColumnDef(0, col_type, col_name, std::set<ConstraintType>());
        column_defs.em...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `show`

```
        infinity->Query("create database db1;");
        QueryResult result = infinity->Query("show databases;");
        std::shared_ptr<DataBlock> d...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `size_t`

```

        size_t column_count = 2;
        //        Vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `statement`

```

#include "statement/command_statement.h"
#include "unit_test/gtest_expand.h"
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `std`

```
    infinity::Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `string`

```
    infinity::Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(InfinityTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `TableConstraint`

```

        result = infinity->CreateTable("default_db", "table1", column_defs, std::vector<TableConstraint *>(), create_table_opts);
        EXPECT_TRUE...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `table1`

```

        result = infinity->CreateTable("default_db", "table1", column_defs, std::vector<TableConstraint *>(), create_table_opts);
        EXPECT_TRUE...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `test1`

```

TEST_F(InfinityTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `test2`

```

TEST_F(InfinityTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `total_commit_count`

```
    {
        QueryResult result = infinity->ShowVariable("total_commit_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `total_rollback_count`

```
    {
        QueryResult result = infinity->ShowVariable("total_rollback_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `true`

```
        QueryResult result = infinity->ShowVariable("total_commit_count", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
    }
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `unique_ptr`

```
        std::vector<std::string> columns = {col1_name, col2_name};
        std::vector<std::unique_ptr<ParsedExpr>> values{};
        auto value1 = st...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `unit_test`

```
#include "statement/command_statement.h"
#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `unused_buffer_object`

```
    {
        QueryResult result = infinity->ShowVariable("unused_buffer_object", SetScope::kGlobal);
        EXPECT_EQ(result.IsOk(), true);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class InfinityTest : public BaseTest {};
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## V

### `Value`

```
        EXPECT_EQ(data_block->row_count(), 1u);
        Value value = data_block->GetValue(0, 0);
        const std::string &s2 = value.GetVarchar();
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Vector`

```
        size_t column_count = 2;
        //        Vector<std::shared_ptr<ColumnDef>> columns;
        std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `value`

```
import :data_block;
import :value;
import :query_options;
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `value1`

```
        std::vector<std::unique_ptr<ParsedExpr>> values{};
        auto value1 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        value1...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `value2`

```
        values.emplace_back(std::move(value1));
        auto value2 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        value2->integer_v...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `value_`

```
        auto value1 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        value1->integer_value_ = 11;
        values.emplace_back(std::mov...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `values`

```

        //        Vector<String> *columns, Vector<Vector<ParsedExpr *> *> *values

```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `values_`

```
        insert_row->columns_ = std::move(columns);
        insert_row->values_ = std::move(values);
        std::vector<InsertRowExpr *> *insert_rows ...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `vector`

```
        //        Vector<std::shared_ptr<ColumnDef>> columns;
        std::vector<ColumnDef *> column_defs;
        column_defs.reserve(column_count);
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `vector_expr`

```

        //        QueryResult Search(Vector<Pair<ParsedExpr *, ParsedExpr *>> &vector_expr,
        //                           Vector<Pair<ParsedEx...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
