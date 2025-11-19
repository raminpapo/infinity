# Keywords Index: sql_parser_ut.cpp

**Source:** `src/unit_test/parser/sql_parser_ut.cpp`
**Total Keywords:** 261

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `auto`

```
        EXPECT_TRUE(result->error_message_.empty());
        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `BaseStatement`

```
        EXPECT_FALSE(result->error_message_.empty());
        //        BaseStatement *statement = (*result->statements_ptr_)[0];
        //
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class SQLParserTest : public BaseTest {};

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `BitmapInfo`

```
            //                EXPECT_EQ(column_def->name_, "ab");
            //                std::shared_ptr<TypeInfo> type_info = BitmapInfo::Make...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `bad_create_index_1`

```

TEST_F(SQLParserTest, bad_create_index_1) {
    using namespace infinity;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `bad_test1`

```

TEST_F(SQLParserTest, bad_test1) {
    using namespace infinity;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `base_statement`

```
import embedding_info;
import base_statement;
import create_statement;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `bigint`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'bigint', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplace...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `bit`

```

    inputs.emplace_back("SELECT KNN(c1, [1,0,1,0,1,1,0,0], 8, 'bit', 'hamming') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    i...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `bitmap`

```
                                //                           "                 aa blob(10), "
                                //                      ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `blob`

```
                                "                 z decimal(14, 12), "
                                //                           "                 ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `boolean`

```
    {
        std::string input_sql = "create table t1 (a boolean primary key not null null unique,"
                                "                ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `box`

```
                                "                 q lseg, "
                                "                 r box, "
                               ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `buffer`

```
    inputs.emplace_back("flush log;");
    inputs.emplace_back("flush buffer;");
    inputs.emplace_back("optimize t1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `CREATE`

```
    {
        std::string input_sql = "CREATE INDEX ON t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `ConflictType`

```
            EXPECT_EQ(create_statement->create_info_->type_, DDLType::kTable);
            EXPECT_EQ(create_statement->create_info_->conflict_type_, C...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `ConstraintType`

```
                EXPECT_EQ(column_def->constraints_.size(), 4u);
                EXPECT_EQ(column_def->constraints_.contains(ConstraintType::kPrimaryKe...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `CreateIndexInfo`

```
        //
        //        auto create_index_info = static_cast<CreateIndexInfo *>(create_statement->create_info_.get());
        //        EXPECT_E...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `CreateStatement`

```
            EXPECT_EQ(statement->type_, StatementType::kCreate);
            auto *create_statement = (CreateStatement *)(statement);
            EXPE...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `CreateTableInfo`

```

            auto *create_table_info = (CreateTableInfo *)(create_statement->create_info_.get());
            EXPECT_EQ(create_table_info->schema_name...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `circle`

```
                                //                           "                 t polygon, "
                                "                 u circle...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class SQLParserTest : public BaseTest {};

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `collection`

```
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
    inputs.emplace_back("create schema s1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column1`

```
                EXPECT_EQ(create_table_info->constraints_[0]->constraint_, ConstraintType::kPrimaryKey);
                const std::string &column1 = ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column2`

```
                const std::string &column1 = (*(create_table_info->constraints_[0]->names_ptr_))[0];
                const std::string &column2 = (*(c...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column3`

```
                EXPECT_EQ(create_table_info->constraints_[1]->constraint_, ConstraintType::kUnique);
                const std::string &column3 = (*(c...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column4`

```
                const std::string &column3 = (*(create_table_info->constraints_[1]->names_ptr_))[0];
                const std::string &column4 = (*(c...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column_def`

```
import create_index_info;
import column_def;
import parser_result;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column_defs_`

```
            EXPECT_EQ(create_table_info->table_name_, std::string("t1"));
            EXPECT_EQ(create_table_info->column_defs_.size(), 27u);

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column_id`

```

            u64 column_id = 0;
            {
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column_name_`

```
        //        EXPECT_EQ(index_info->index_type_, IndexType::kIVFFlat);
        //        EXPECT_EQ(index_info->column_name_, "a");
        //     ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column_type`

```
                EXPECT_EQ(column_def->name_, "a");
                DataType column_type(LogicalType::kBoolean, nullptr);
                EXPECT_EQ(*co...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `column_type_`

```
                DataType column_type(LogicalType::kBoolean, nullptr);
                EXPECT_EQ(*column_def->column_type_, column_type);
             ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `conflict_type_`

```
            EXPECT_EQ(create_statement->create_info_->type_, DDLType::kTable);
            EXPECT_EQ(create_statement->create_info_->conflict_type_, C...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `const`

```

    for (const std::string &input : inputs) {
        parser->Parse(input, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `constraint_`

```
            {
                EXPECT_EQ(create_table_info->constraints_[0]->constraint_, ConstraintType::kPrimaryKey);
                const std::stri...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `constraints_`

```
                EXPECT_EQ(*column_def->column_type_, column_type);
                EXPECT_EQ(column_def->constraints_.size(), 4u);
                EXP...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `contains`

```
                EXPECT_EQ(column_def->constraints_.size(), 4u);
                EXPECT_EQ(column_def->constraints_.contains(ConstraintType::kPrimaryKe...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `cosine`

```
    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplace...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `cout`

```
        parser->Parse(input, result.get());
        //        std::cout << result->ToString() << std::endl;
        result->Reset();
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `create`

```
import base_statement;
import create_statement;
import extra_ddl_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `create_index_info`

```
import create_table_info;
import create_index_info;
import column_def;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `create_info_`

```
            auto *create_statement = (CreateStatement *)(statement);
            EXPECT_EQ(create_statement->create_info_->type_, DDLType::kTable);
  ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `create_statement`

```
import base_statement;
import create_statement;
import extra_ddl_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `create_table_info`

```
import extra_ddl_info;
import create_table_info;
import create_index_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `csv`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## D

### `DDLType`

```
            auto *create_statement = (CreateStatement *)(statement);
            EXPECT_EQ(create_statement->create_info_->type_, DDLType::kTable);
  ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `DELETE`

```

    inputs.emplace_back("DELETE FROM products");
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `DataType`

```
                EXPECT_EQ(column_def->name_, "a");
                DataType column_type(LogicalType::kBoolean, nullptr);
                EXPECT_EQ(*co...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `DecimalInfo`

```
                EXPECT_EQ(column_def->name_, "x");
                std::shared_ptr<TypeInfo> type_info = DecimalInfo::Make(0, 0);
                Data...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `data`

```
import parser_result;
import data_type;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `data_type`

```
import parser_result;
import data_type;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `date`

```
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
    inputs.emplace_back("delete from s1.products where obsoletion_date = 'today'");
...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `datetime`

```
                                "                 k time primary key not null null,"
                                "                 l datetime prim...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `db1`

```
    {
        std::string input_sql = "CREATE INDEX idx1 ON db1.t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `decimal`

```
import type_info;
import decimal_info;
import embedding_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `decimal_info`

```
import type_info;
import decimal_info;
import embedding_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `default_db`

```
        //        EXPECT_EQ(create_index_info->index_name_, "");
        //        EXPECT_EQ(create_index_info->schema_name_, "default_db");
        /...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `delete`

```
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
    inputs.emplace_back("delete from s1.products where obsoletion_date = 'today'");
...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `delimiter`

```
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv, header);");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `describe`

```
    inputs.emplace_back("show tables;");
    inputs.emplace_back("describe t1;");
    inputs.emplace_back("describe s1.t1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `distance1`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `double`

```
    inputs.emplace_back(
        "SELECT KNN(c1, [1.222222222222, 2.11111111111111], 2, 'double', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY dist...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `drop`

```

    inputs.emplace_back("drop collection c1;");
    inputs.emplace_back("drop schema s1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## E

### `EXISTS`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `EXPECT_EQ`

```
        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_, StatementType::kCreate);
            auto *create_s...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `EXPECT_FALSE`

```

        EXPECT_FALSE(result->error_message_.empty());
        EXPECT_TRUE(result->statements_ptr_ == nullptr);
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `EXPECT_TRUE`

```

        EXPECT_TRUE(result->error_message_.empty());
        for (auto &statement : *result->statements_ptr_) {
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `EmbeddingDataType`

```
                EXPECT_EQ(column_def->name_, "ac");
                std::shared_ptr<TypeInfo> type_info = EmbeddingInfo::Make(EmbeddingDataType::kElem...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `EmbeddingInfo`

```
                EXPECT_EQ(column_def->name_, "ac");
                std::shared_ptr<TypeInfo> type_info = EmbeddingInfo::Make(EmbeddingDataType::kElem...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `embedding`

```
import decimal_info;
import embedding_info;
import base_statement;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `embedding_info`

```
import decimal_info;
import embedding_info;
import base_statement;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `emplace_back`

```
    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
    inputs.emplace_back("create schema s1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `empty`

```

        EXPECT_TRUE(result->error_message_.empty());
        for (auto &statement : *result->statements_ptr_) {
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `endl`

```
        parser->Parse(input, result.get());
        //        std::cout << result->ToString() << std::endl;
        result->Reset();
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `error_message_`

```

        EXPECT_TRUE(result->error_message_.empty());
        for (auto &statement : *result->statements_ptr_) {
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `exists`

```
    inputs.emplace_back("create schema s1;");
    inputs.emplace_back("create collection if not exists c2;");
    inputs.emplace_back("create schema i...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `extra_ddl_info`

```
import create_statement;
import extra_ddl_info;
import create_table_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## F

### `FROM`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `filename`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `float`

```

    inputs.emplace_back("SELECT KNN(c1, [1.0, 2.0], 2, 'float', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.empl...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `flush`

```
    inputs.emplace_back("describe s1.t1;");
    inputs.emplace_back("flush data;");
    inputs.emplace_back("flush log;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `format`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `from`

```
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv, header, delimiter '|');");
    inputs.emplace_back("copy t2 from '/usr/filename'...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## G

### `get`

```
    for (const std::string &input : inputs) {
        parser->Parse(input, result.get());
        //        std::cout << result->ToString() << std::en...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import sql_parser;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `good_create_index_1`

```

TEST_F(SQLParserTest, good_create_index_1) {
    using namespace infinity;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `good_test1`

```

TEST_F(SQLParserTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `good_test2`

```

TEST_F(SQLParserTest, good_test2) {
    using namespace infinity;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## H

### `hamming`

```

    inputs.emplace_back("SELECT KNN(c1, [1,0,1,0,1,1,0,0], 8, 'bit', 'hamming') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    i...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `header`

```
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv, header...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `hugeint`

```
                                "                 e bigint null,"
                                "                 f hugeint unique,"
               ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## I

### `INDEX`

```
    {
        std::string input_sql = "CREATE INDEX ON t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `IVF`

```
    {
        std::string input_sql = "CREATE INDEX ON t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `IVFFlat`

```
        //        IndexInfo * index_info = index_info_list[0];
        //        EXPECT_EQ(index_info->index_type_, IndexType::kIVFFlat);
        //  ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `IndexInfo`

```
        //
        //        auto create_index_info = static_cast<CreateIndexInfo *>(create_statement->create_info_.get());
        //        EXPECT_E...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `IndexType`

```
        //        IndexInfo * index_info = index_info_list[0];
        //        EXPECT_EQ(index_info->index_type_, IndexType::kIVFFlat);
        //  ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `IndexTypeToString`

```
        //        EXPECT_TRUE(index_info->index_param_list_->empty());
        //        EXPECT_EQ(IndexInfo::IndexTypeToString(index_info->index_type...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `idx1`

```
    {
        std::string input_sql = "CREATE INDEX idx1 ON t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `idx3`

```
    {
        std::string input_sql = "CREATE INDEX idx3 ON t1 (a) USING IVF WITH (metric = l2);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `index_info`

```
import create_table_info;
import create_index_info;
import column_def;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `index_info_`

```
        //
        //        Vector<IndexInfo *>& index_info_list = *(create_index_info->index_info_list_);
        //        EXPECT_EQ(index_info_lis...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `index_info_list`

```
        //
        //        Vector<IndexInfo *>& index_info_list = *(create_index_info->index_info_list_);
        //        EXPECT_EQ(index_info_lis...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `index_info_list_`

```
        //
        //        Vector<IndexInfo *>& index_info_list = *(create_index_info->index_info_list_);
        //        EXPECT_EQ(index_info_lis...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `index_name_`

```
        //        auto create_index_info = static_cast<CreateIndexInfo *>(create_statement->create_info_.get());
        //        EXPECT_EQ(create_in...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `index_param_list_`

```
        //        EXPECT_EQ(index_info->column_name_, "a");
        //        EXPECT_TRUE(index_info->index_param_list_->empty());
        //        E...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `index_type_`

```
        //        IndexInfo * index_info = index_info_list[0];
        //        EXPECT_EQ(index_info->index_type_, IndexType::kIVFFlat);
        //  ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.sql_parser;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.sql_parser;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `input`

```

    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `input_sql`

```
    {
        std::string input_sql = "create table t1 (a boolean primary key not null null unique,"
                                "                ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `inputs`

```

    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `int`

```
import sql_parser;
import internal_types;
import logical_type;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `integer`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `internal_types`

```
import sql_parser;
import internal_types;
import logical_type;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `KNN`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `key`

```
    {
        std::string input_sql = "create table t1 (a boolean primary key not null null unique,"
                                "                ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `LIMIT`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `LogicalType`

```
                EXPECT_EQ(column_def->name_, "a");
                DataType column_type(LogicalType::kBoolean, nullptr);
                EXPECT_EQ(*co...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `line`

```
                                "                 o point, "
                                "                 p line, "
                             ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `log`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import type_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `lseg`

```
                                "                 p line, "
                                "                 q lseg, "
                              ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## M

### `Make`

```
                EXPECT_EQ(column_def->name_, "x");
                std::shared_ptr<TypeInfo> type_info = DecimalInfo::Make(0, 0);
                Data...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `metric`

```
    {
        std::string input_sql = "CREATE INDEX idx3 ON t1 (a) USING IVF WITH (metric = l2);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## N

### `NOT`

```
    {
        std::string input_sql = "CREATE INDEX IF NOT EXISTS idx1 ON t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `name_`

```
            auto *create_table_info = (CreateTableInfo *)(create_statement->create_info_.get());
            EXPECT_EQ(create_table_info->schema_name_...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `names_ptr_`

```
                EXPECT_EQ(create_table_info->constraints_[0]->constraint_, ConstraintType::kPrimaryKey);
                const std::string &column1 = ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class SQLParserTest : public BaseTest {};
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `null`

```
    {
        std::string input_sql = "create table t1 (a boolean primary key not null null unique,"
                                "                ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `nullptr`

```
                EXPECT_EQ(column_def->name_, "a");
                DataType column_type(LogicalType::kBoolean, nullptr);
                EXPECT_EQ(*co...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## O

### `ORDER`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `obsoletion_date`

```
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
    inputs.emplace_back("delete from s1.products where obsoletion_date = 'today'");
...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `optimize`

```
    inputs.emplace_back("flush buffer;");
    inputs.emplace_back("optimize t1;");

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## P

### `Parse`

```
using namespace infinity;
class SQLParserTest : public BaseTest {};

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `ParserResult`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `param_name_`

```
        EXPECT_EQ(index_info->index_param_list_->size(), 1u);
        EXPECT_EQ((*index_info->index_param_list_)[0]->param_name_, "metric");
        E...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `param_value_`

```
        EXPECT_EQ((*index_info->index_param_list_)[0]->param_name_, "metric");
        EXPECT_EQ((*index_info->index_param_list_)[0]->param_value_, "l...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `parser`

```

module infinity_core:ut.sql_parser;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `parser_result`

```
import column_def;
import parser_result;
import data_type;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `path`

```
                                "                 r box, "
                                //                           "                 s path, "
  ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `point`

```
                                "                 n uuid null unique, "
                                "                 o point, "
                 ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `polygon`

```
                                //                           "                 s path, "
                                //                           ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `price`

```
    inputs.emplace_back("DELETE FROM products");
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
    inputs.emplace_back("delete fro...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `primary`

```
    {
        std::string input_sql = "create table t1 (a boolean primary key not null null unique,"
                                "                ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `products`

```

    inputs.emplace_back("DELETE FROM products");
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class SQLParserTest : public BaseTest {};

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## R

### `Reset`

```
        //        std::cout << result->ToString() << std::endl;
        result->Reset();
    }
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `real`

```
                                "                 h double primary key not null,"
                                "                 i real primary key...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `result`

```
import column_def;
import parser_result;
import data_type;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## S

### `SELECT`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `SET`

```
    inputs.emplace_back("delete from s1.products where obsoletion_date = 'today'");
    inputs.emplace_back("UPDATE products SET price = price * 1.10 ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `SQLParser`

```
using namespace infinity;
class SQLParserTest : public BaseTest {};

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `SQLParserTest`

```
using namespace infinity;
class SQLParserTest : public BaseTest {};

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `StatementType`

```
        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_, StatementType::kCreate);
            auto *create_s...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `StringToIndexType`

```
        //        EXPECT_EQ(IndexInfo::IndexTypeToString(index_info->index_type_), "IVFFlat");
        //        EXPECT_EQ(IndexInfo::StringToIndexTyp...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `schema`

```
    inputs.emplace_back("create collection c1;");
    inputs.emplace_back("create schema s1;");
    inputs.emplace_back("create collection if not exis...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `schema_name_`

```
            auto *create_table_info = (CreateTableInfo *)(create_statement->create_info_.get());
            EXPECT_EQ(create_table_info->schema_name_...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `show`

```
    inputs.emplace_back("copy t2 to '/usr/filename' with (format xml);");
    inputs.emplace_back("show tables;");
    inputs.emplace_back("describe t...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `size`

```
            EXPECT_EQ(create_table_info->table_name_, std::string("t1"));
            EXPECT_EQ(create_table_info->column_defs_.size(), 27u);

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `smallint`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'smallint', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.empla...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `sql_parser`

```

module infinity_core:ut.sql_parser;

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `statement`

```
import embedding_info;
import base_statement;
import create_statement;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `statements_ptr_`

```
        EXPECT_TRUE(result->error_message_.empty());
        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `static_cast`

```
        //        EXPECT_EQ(statement->type_, StatementType::kCreate);
        //        auto create_statement = static_cast<CreateStatement *>(statem...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `std`

```

    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `string`

```

    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SQLParserTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `ToString`

```
        parser->Parse(input, result.get());
        //        std::cout << result->ToString() << std::endl;
        result->Reset();
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `TypeInfo`

```
                EXPECT_EQ(column_def->name_, "x");
                std::shared_ptr<TypeInfo> type_info = DecimalInfo::Make(0, 0);
                Data...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `table`

```
import extra_ddl_info;
import create_table_info;
import create_index_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `table_name_`

```
            EXPECT_EQ(create_table_info->schema_name_, std::string(""));
            EXPECT_EQ(create_table_info->table_name_, std::string("t1"));
   ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `tables`

```
    inputs.emplace_back("copy t2 to '/usr/filename' with (format xml);");
    inputs.emplace_back("show tables;");
    inputs.emplace_back("describe t...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `time`

```
                                "                 j date primary key unique,"
                                "                 k time primary key not...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `timestamp`

```
                                "                 l datetime primary key not null unique, "
                                "                 m timest...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `tinyint`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'tinyint', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `today`

```
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
    inputs.emplace_back("delete from s1.products where obsoletion_date = 'today'");
...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `true`

```
                EXPECT_EQ(column_def->constraints_.size(), 4u);
                EXPECT_EQ(column_def->constraints_.contains(ConstraintType::kPrimaryKe...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `type_`

```
import logical_type;
import type_info;
import decimal_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `type_info`

```
import logical_type;
import type_info;
import decimal_info;
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## U

### `UPDATE`

```
    inputs.emplace_back("delete from s1.products where obsoletion_date = 'today'");
    inputs.emplace_back("UPDATE products SET price = price * 1.10 ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `USING`

```
    {
        std::string input_sql = "CREATE INDEX ON t1 (a) USING IVF;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `u64`

```

            u64 column_id = 0;
            {
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `unique`

```
    {
        std::string input_sql = "create table t1 (a boolean primary key not null null unique,"
                                "                ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class SQLParserTest : public BaseTest {};
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `usr`

```
    inputs.emplace_back("drop schema if exists s2;");
    inputs.emplace_back("copy t1 to '/usr/filename' with (format csv);");
    inputs.emplace_bac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `uuid`

```
                                "                 m timestamp not null unique, "
                                "                 n uuid null unique,...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## V

### `Vector`

```
        //
        //        Vector<IndexInfo *>& index_info_list = *(create_index_info->index_info_list_);
        //        EXPECT_EQ(index_info_lis...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `varchar`

```
                                "                 u circle, "
                                "                 w varchar, "
                         ...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `vector`

```

    std::vector<std::string> inputs;
    inputs.emplace_back("create collection c1;");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `WHERE`

```

    inputs.emplace_back("SELECT KNN(c1, [1, 2], 2, 'integer', 'l2') AS distance1 FROM t1 WHERE a > 0 ORDER BY distance1 LIMIT 3;");
    inputs.emplac...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `where`

```
    inputs.emplace_back("DELETE FROM products WHERE price = 10");
    inputs.emplace_back("delete from s1.products where obsoletion_date = 'today'");
...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## X

### `xml`

```

    inputs.emplace_back("copy t2 from '/usr/filename' with (format xml);");
    inputs.emplace_back("copy t2 to '/usr/filename' with (format xml);");
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_parser_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
