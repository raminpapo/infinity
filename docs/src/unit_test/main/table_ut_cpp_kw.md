# Keywords Index: table_ut.cpp

**Source:** `src/unit_test/main/table_ut.cpp`
**Total Keywords:** 179

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `AST`

```
            EXPECT_TRUE(explain_ast.IsOk());
            //            fmt::print("AST: {}\n", explain_ast.ToString());
        }
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `auto`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class InfinityTableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ColumnDef`

```
    {
        std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ColumnExpr`

```
            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
            ColumnExpr *col2 = new ColumnExpr();
            ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ConflictType`

```
        CreateTableOptions create_tb_options;
        create_tb_options.conflict_type_ = ConflictType::kIgnore;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ConstraintType`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `CreateDatabase`

```
    {
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `CreateDatabaseOptions`

```
    {
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `CreateTable`

```

        CreateTableOptions create_tb_options;
        create_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `CreateTableOptions`

```

        CreateTableOptions create_tb_options;
        create_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `cases`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class InfinityTableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col1`

```
        // init column defs
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_sh...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col1_def`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col1_name`

```
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128));
        std::str...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col1_type`

```
        // init column defs
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_sh...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col2`

```

        std::shared_ptr<DataType> col2_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::string col2_name = "col2";
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col2_def`

```
        std::string col2_name = "col2";
        auto col2_def = std::make_unique<ColumnDef>(0, col2_type, col2_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col2_name`

```
        std::shared_ptr<DataType> col2_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::string col2_name = "col2";
        auto c...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col2_type`

```

        std::shared_ptr<DataType> col2_type = std::make_shared<DataType>(LogicalType::kBigInt);
        std::string col2_name = "col2";
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column`

```
import parsed_expr;
import column_expr;
import extra_ddl_info;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_def`

```
import knn_expr;
import column_def;
import explain_statement;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_defs`

```
    {
        std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_expr`

```
import parsed_expr;
import column_expr;
import extra_ddl_info;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `conflict_type_`

```
        CreateTableOptions create_tb_options;
        create_tb_options.conflict_type_ = ConflictType::kIgnore;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `create_db_opts`

```
    {
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `create_result`

```

        QueryResult create_result =
            infinity->CreateTable(db_name, table_name, std::move(column_defs), std::vector<TableConstraint *>{}, ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `create_tb_options`

```

        CreateTableOptions create_tb_options;
        create_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## D

### `DataType`

```
        // init column defs
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_sh...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Destroy`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data_block`

```
import :query_result;
import :data_block;
import :value;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data_type`

```
import explain_statement;
import data_type;
import search_expr;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `db1`

```
        CreateDatabaseOptions create_db_opts;
        infinity->CreateDatabase("db1", create_db_opts, "");

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `db_name`

```

        std::string db_name = "db1";
        std::string table_name = "knn_table";
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `defs`

```
    {
        std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `dirty`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## E

### `EXPECT_TRUE`

```
        QueryResult result = infinity->GetDatabase("db1");
        EXPECT_TRUE(result.IsOk());
    }
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Earlier`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `EmbeddingDataType`

```
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Embeddin...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `EmbeddingInfo`

```
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Embeddin...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Explain`

```

            QueryResult explain_ast = infinity->Explain(db_name,
                                                        table_name,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ExplainType`

```
                                                        table_name,
                                                        ExplainType::kAst,
       ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import parsed_expr;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `emplace_back`

```
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
        column_defs.emplace_back(col1_def.re...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_ast`

```

            QueryResult explain_ast = infinity->Explain(db_name,
                                                        table_name,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_fragment`

```

            QueryResult explain_fragment = infinity->Explain(db_name,
                                                             table_name,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_opt`

```

            QueryResult explain_optimized_logical = infinity->Explain(db_name,
                                                                      ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_optimized_logical`

```

            QueryResult explain_optimized_logical = infinity->Explain(db_name,
                                                                      ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_phy`

```

            QueryResult explain_phy = infinity->Explain(db_name,
                                                        table_name,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_pipeline`

```

            QueryResult explain_pipeline = infinity->Explain(db_name,
                                                             table_name,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_statement`

```
import column_def;
import explain_statement;
import data_type;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `explain_unopt`

```

            QueryResult explain_unopt = infinity->Explain(db_name,
                                                          table_name,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `extra_ddl_info`

```
import column_expr;
import extra_ddl_info;
import knn_expr;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## F

### `Fragment`

```
                                                             table_name,
                                                             ExplainType::kFr...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `first`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `fmt`

```
            EXPECT_TRUE(explain_ast.IsOk());
            //            fmt::print("AST: {}\n", explain_ast.ToString());
        }
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## G

### `GetDatabase`

```

        QueryResult result = infinity->GetDatabase("db1");
        EXPECT_TRUE(result.IsOk());
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `GetHomeDir`

```
    Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Infinity`

```
using namespace infinity;
class InfinityTableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `InfinityTableTest`

```
using namespace infinity;
class InfinityTableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `IsOk`

```
        QueryResult result = infinity->GetDatabase("db1");
        EXPECT_TRUE(result.IsOk());
    }
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `init`

```

module infinity_core:ut.table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `instance`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import embedding_info;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `knn_expr`

```
import extra_ddl_info;
import knn_expr;
import column_def;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `knn_table`

```
        std::string db_name = "db1";
        std::string table_name = "knn_table";

```

[↑ Back to docs](table_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `LocalConnect`

```

    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    {
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `LocalDisconnect`

```

    infinity->LocalDisconnect();
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `LocalInit`

```
    RemoveDbDirs();
    Infinity::LocalInit(path);

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `LocalUnInit`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
    std::string path = GetHomeDir();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `LogicalType`

```
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Embeddin...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `leave`

```
    using namespace infinity;
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    Infinity::LocalUnInit();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `logical`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## M

### `make_shared`

```
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Embeddin...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `make_unique`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `move`

```
    std::string path = GetHomeDir();
    RemoveDbDirs();
    Infinity::LocalInit(path);
```

[↑ Back to docs](table_ut_cpp_docs.md)


## N

### `names_`

```
            ColumnExpr *col2 = new ColumnExpr();
            col2->names_.emplace_back(col2_name);
            output_columns->emplace_back(col2);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class InfinityTableTest : public BaseTest {};
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `new`

```
        {
            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
            ColumnExpr *col2 = new ColumnExpr();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `nullptr`

```

        SearchExpr *search_expr = nullptr;

```

[↑ Back to docs](table_ut_cpp_docs.md)


## O

### `Optimized`

```
            EXPECT_TRUE(explain_optimized_logical.IsOk());
            //            fmt::print("Optimized logical plan: {}\n", explain_opt.ToString()...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `output_columns`

```
        {
            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
            ColumnExpr *col2 = new ColumnExpr();
```

[↑ Back to docs](table_ut_cpp_docs.md)


## P

### `ParsedExpr`

```
        {
            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
            ColumnExpr *col2 = new ColumnExpr();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Physical`

```
                                                        table_name,
                                                        ExplainType::kPhysical,
  ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Pipeline`

```
                                                             table_name,
                                                             ExplainType::kPi...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `parsed_expr`

```
import embedding_info;
import parsed_expr;
import column_expr;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `path`

```
    Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `plan`

```
            EXPECT_TRUE(explain_unopt.IsOk());
            //            fmt::print("Unoptimized logical plan: {}\n", explain_unopt.ToString());
     ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `print`

```
            EXPECT_TRUE(explain_ast.IsOk());
            //            fmt::print("AST: {}\n", explain_ast.ToString());
        }
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class InfinityTableTest : public BaseTest {};

```

[↑ Back to docs](table_ut_cpp_docs.md)


## Q

### `QueryResult`

```

        QueryResult result = infinity->GetDatabase("db1");
        EXPECT_TRUE(result.IsOk());
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `query_options`

```
import :value;
import :query_options;
import :status;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `query_result`

```
import :infinity;
import :query_result;
import :data_block;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
    std::string path = GetHomeDir();
    RemoveDbDirs();
    Infinity::LocalInit(path);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `release`

```
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
        column_defs.emplace_back(col1_def.re...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `result`

```
import :infinity;
import :query_result;
import :data_block;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## S

### `SearchExpr`

```

        SearchExpr *search_expr = nullptr;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `search_expr`

```
import data_type;
import search_expr;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `set`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    {
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `status`

```
import :query_options;
import :status;
import third_party;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `std`

```
    Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `string`

```
    Infinity::LocalUnInit();
    std::string path = GetHomeDir();
    RemoveDbDirs();
```

[↑ Back to docs](table_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(InfinityTableTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TableConstraint`

```
        QueryResult create_result =
            infinity->CreateTable(db_name, table_name, std::move(column_defs), std::vector<TableConstraint *>{}, s...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ToString`

```
            EXPECT_TRUE(explain_ast.IsOk());
            //            fmt::print("AST: {}\n", explain_ast.ToString());
        }
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table`

```

module infinity_core:ut.table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_name`

```
        std::string db_name = "db1";
        std::string table_name = "knn_table";

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `test1`

```

TEST_F(InfinityTableTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `third_party`

```
import :status;
import third_party;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Unoptimized`

```
            EXPECT_TRUE(explain_unopt.IsOk());
            //            fmt::print("Unoptimized logical plan: {}\n", explain_unopt.ToString());
     ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class InfinityTableTest : public BaseTest {};
```

[↑ Back to docs](table_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `value`

```
import :data_block;
import :value;
import :query_options;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `vector`

```
    {
        std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](table_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
