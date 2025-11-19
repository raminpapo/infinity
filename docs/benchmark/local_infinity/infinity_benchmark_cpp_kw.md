# Keywords Index: infinity_benchmark.cpp

**Source:** `benchmark/local_infinity/infinity_benchmark.cpp`
**Total Keywords:** 294

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <functional>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `auto`

```
    profiler.Begin();
    for (auto &thread : threads) {
        thread.join();
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `BaseProfiler`

```
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closure) {
  ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Begin`

```

    profiler.Begin();
    for (auto &thread : threads) {
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Benchmark`

```

    std::cout << ">>> Infinity Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times <<...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `base`

```
    std::vector<String> results;
    // Database
    {
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `benchmark`

```
            [[maybe_unused]] auto ignored =
                infinity->CreateTable("default_db", "benchmark_test", column_defs, std::vector<TableConstr...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `benchmark_sort`

```

                    [[maybe_unused]] auto ignored = infinity->Query("select c1, c2 from benchmark_sort order by c1");
                });
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `benchmark_test`

```
            [[maybe_unused]] auto ignored =
                infinity->CreateTable("default_db", "benchmark_test", column_defs, std::vector<TableConstr...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `break`

```
            std::cout << "File: " << sift_base_path << " doesn't exist" << std::endl;
            break;
        }
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CleanupDirectory`

```

    VirtualStore::CleanupDirectory(path);

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ColumnDef`

```
        size_t column_count = 2;
        std::vector<ColumnDef *> column_defs;
        column_defs.reserve(column_count);
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ColumnExpr`

```
                        std::vector<ParsedExpr *> *output_columns = new Vector<ParsedExpr *>();
                        ColumnExpr *col1 = new ColumnE...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ConflictType`

```
        CreateDatabaseOptions create_db_options;
        create_db_options.conflict_type_ = ConflictType::kIgnore;
        auto r1 = infinity->CreateD...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ConstantExpr`

```
                        insert_row->columns_ = {col_name_1, col_name_2};
                        auto value1 = std::make_unique<ConstantExpr>(LiteralT...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ConstraintType`

```
        String col_name_1 = "col1";
        auto col_def_1 = new ColumnDef(0, col_type, col_name_1, std::set<ConstraintType>());
        column_defs.e...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CopyFileType`

```
        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;
        auto r3 = infinity->Import(db_name, table...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Create`

```
    {
        CreateDatabaseOptions create_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CreateDatabase`

```
    {
        CreateDatabaseOptions create_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CreateDatabaseOptions`

```
    {
        CreateDatabaseOptions create_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CreateIndex`

```
        String index_comment = "";
        infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, CreateIndexOptions());
  ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CreateIndexOptions`

```
        String index_comment = "";
        infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, CreateIndexOptions());
  ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CreateTable`

```
    {
        CreateTableOptions create_table_opts;
        DropTableOptions drop_table_options;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `CreateTableOptions`

```
    {
        CreateTableOptions create_table_opts;
        DropTableOptions drop_table_options;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <functional>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `closure`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col1`

```
        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_1 = "col1";
        auto col_d...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col1_def`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col1_name`

```
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128));
        std::str...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col1_type`

```
        // init column defs
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_sh...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col2`

```
        col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_2 = "col2";
        auto col_def_2 = new ColumnDef(1, co...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col_def_1`

```
        String col_name_1 = "col1";
        auto col_def_1 = new ColumnDef(0, col_type, col_name_1, std::set<ConstraintType>());
        column_defs.e...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col_def_2`

```
        String col_name_2 = "col2";
        auto col_def_2 = new ColumnDef(1, col_type, col_name_2, std::set<ConstraintType>());
        column_defs.e...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col_name_1`

```
        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_1 = "col1";
        auto col_d...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col_name_2`

```
        col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_2 = "col2";
        auto col_def_2 = new ColumnDef(1, co...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `col_type`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_1 = "col1";
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column`

```
import parsed_expr;
import column_expr;
import constant_expr;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column_count`

```

        size_t column_count = 2;
        std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column_def`

```
import knn_expr;
import column_def;
import statement_common;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column_definitions`

```
                    size_t column_count = 2;
                    std::vector<ColumnDef *> column_definitions;
                    column_definitions.r...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column_defs`

```
        size_t column_count = 2;
        std::vector<ColumnDef *> column_defs;
        column_defs.reserve(column_count);
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column_expr`

```
import parsed_expr;
import column_expr;
import constant_expr;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column_name`

```
                        UpdateExpr *update_expr1 = new UpdateExpr();
                        update_expr1->column_name = col_name_1;
                 ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `column_name_`

```
        index_info->index_type_ = IndexType::kHnsw;
        index_info->column_name_ = col1_name;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `columns`

```
                    Measurement("Select", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `columns_`

```
                        auto insert_row = std::make_unique<InsertRowExpr>();
                        insert_row->columns_ = {col_name_1, col_name_2};
...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;
import embedding_info;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `conflict_type_`

```
        CreateDatabaseOptions create_db_options;
        create_db_options.conflict_type_ = ConflictType::kIgnore;
        auto r1 = infinity->CreateD...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `const`

```
import column_expr;
import constant_expr;
import update_statement;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `constant_expr`

```
import column_expr;
import constant_expr;
import update_statement;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `constexpr`

```

constexpr u64 second_unit = 1000 * 1000 * 1000;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `copy_file_type_`

```
        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;
        auto r3 = infinity->Import(db_name, table...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `cout`

```
            std::thread::id thread_id = std::this_thread::get_id();
            std::cout << ">>> std::thread ID: " << thread_id << " <<<" << std::end...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `create_db_options`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        CreateDatabaseOptions create_db_options;
        create_db_options.conf...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `create_db_opts`

```
    {
        CreateDatabaseOptions create_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `create_index_info`

```
import update_statement;
import create_index_info;
import extra_ddl_info;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `create_table_opts`

```
    {
        CreateTableOptions create_table_opts;
        DropTableOptions drop_table_options;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `create_tb_options`

```

        CreateTableOptions create_tb_options;
        create_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## D

### `DataType`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_1 = "col1";
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Database`

```
    std::vector<String> results;
    // Database
    {
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Databases`

```
        auto tims_costing_second =
            Measurement("List Databases", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Delete`

```
                auto tims_costing_second =
                    Measurement("Delete", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Describe`

```
            auto tims_costing_second =
                Measurement("Describe Tables", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity>...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Drop`

```
    {
        DropDatabaseOptions drop_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `DropDatabase`

```
    {
        DropDatabaseOptions drop_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `DropDatabaseOptions`

```
    {
        DropDatabaseOptions drop_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `DropTable`

```
        CreateTableOptions create_table_opts;
        DropTableOptions drop_table_options;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `DropTableOptions`

```
        CreateTableOptions create_table_opts;
        DropTableOptions drop_table_options;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import insert_row_expr;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `database`

```
            std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
            //            auto [ database, status ] = infinity->GetDatabase...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `db_name`

```

        std::string db_name = "default_db";
        std::string table_name = "knn_benchmark";
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `default_db`

```
            Measurement("Get Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
      ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `defs`

```
        size_t column_count = 2;
        std::vector<ColumnDef *> column_defs;
        column_defs.reserve(column_count);
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `doesn`

```
        if (!VirtualStore::Exists(sift_base_path)) {
            std::cout << "File: " << sift_base_path << " doesn't exist" << std::endl;
           ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `double`

```

double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closu...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `drop_db_opts`

```
    {
        DropDatabaseOptions drop_db_opts;
        auto tims_costing_second =
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `drop_table_options`

```
        CreateTableOptions create_table_opts;
        DropTableOptions drop_table_options;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## E

### `Elapsed`

```

    return static_cast<double>(profiler.Elapsed()) / second_unit;
}
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `EmbeddingDataType`

```
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Embeddin...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `EmbeddingInfo`

```
        std::shared_ptr<DataType> col1_type =
            std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Embeddin...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `End`

```
    }
    profiler.End();

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Exists`

```
        std::string sift_base_path = std::string(test_data_path()) + "/benchmark/sift/base.fvecs";
        if (!VirtualStore::Exists(sift_base_path)) ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ef_construction`

```
            index_param_list->emplace_back(new InitParameter("m", std::to_string(16)));
            index_param_list->emplace_back(new InitParameter("...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `embedding_info`

```
import compilation_config;
import embedding_info;
import logical_type;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `emplace_back`

```
    for (size_t i = 0; i < thread_num; ++i) {
        threads.emplace_back([=]() {
            std::thread::id thread_id = std::this_thread::get_id();
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `encode`

```
            index_param_list->emplace_back(new InitParameter("metric", "l2"));
            index_param_list->emplace_back(new InitParameter("encode", ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `endl`

```
            std::thread::id thread_id = std::this_thread::get_id();
            std::cout << ">>> std::thread ID: " << thread_id << " <<<" << std::end...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `exist`

```
        if (!VirtualStore::Exists(sift_base_path)) {
            std::cout << "File: " << sift_base_path << " doesn't exist" << std::endl;
           ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `extra_ddl_info`

```
import create_index_info;
import extra_ddl_info;
import knn_expr;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## F

### `File`

```
        if (!VirtualStore::Exists(sift_base_path)) {
            std::cout << "File: " << sift_base_path << " doesn't exist" << std::endl;
           ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `For`

```
    size_t thread_num = 16;
    // For Sift1M
    size_t total_times = 100 * 100;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `false`

```
                                                                         nullptr,
                                                                    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `fmt`

```
            });
        results.push_back(fmt::format("-> Get Database QPS: {}", total_times / tims_costing_second));
    }
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `format`

```
            });
        results.push_back(fmt::format("-> Get Database QPS: {}", total_times / tims_costing_second));
    }
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `from`

```

                    [[maybe_unused]] auto ignored = infinity->Query("select c1, c2 from benchmark_sort order by c1");
                });
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `function`

```
#include <cassert>
#include <functional>
#include <iostream>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `functional`

```
#include <cassert>
#include <functional>
#include <iostream>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `fvecs`

```

        std::string sift_base_path = std::string(test_data_path()) + "/benchmark/sift/base.fvecs";
        if (!VirtualStore::Exists(sift_base_path))...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## G

### `Get`

```
        auto tims_costing_second =
            Measurement("Get Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `GetDatabase`

```
            Measurement("Get Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
      ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `GetTable`

```
                    //                auto [ database, status ] = infinity->GetDatabase("default_db");
                    [[maybe_unused]] auto ignor...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `get_id`

```
        threads.emplace_back([=]() {
            std::thread::id thread_id = std::this_thread::get_id();
            std::cout << ">>> std::thread ID:...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## H

### `hnsw`

```

    // hnsw benchmark
    do {
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `hnsw_index`

```
        std::string table_name = "knn_benchmark";
        std::string index_name = "hnsw_index";

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## I

### `Import`

```

        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ImportOptions`

```

        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `IndexInfo`

```

        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `IndexType`

```
        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
        index_info->column_name_ = col1_name;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Infinity`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Init`

```

    Infinity::LocalInit(path);

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `InitParameter`

```
        {
            auto index_param_list = new std::vector<InitParameter *>();
            index_param_list->emplace_back(new InitParameter("m", st...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Insert`

```
                auto tims_costing_second =
                    Measurement("Insert", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `InsertRowExpr`

```
                    Measurement("Insert", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ignored`

```
            Measurement("Get Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
      ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `import`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `import_options`

```

        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `include`

```

#include <cassert>
#include <functional>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `index_comment`

```

        String index_comment = "";
        infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, CreateIndexOptions());
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `index_info`

```
import update_statement;
import create_index_info;
import extra_ddl_info;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `index_name`

```
        std::string table_name = "knn_benchmark";
        std::string index_name = "hnsw_index";

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `index_param_list`

```
        {
            auto index_param_list = new std::vector<InitParameter *>();
            index_param_list->emplace_back(new InitParameter("m", st...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `index_param_list_`

```
            index_param_list->emplace_back(new InitParameter("encode", "lvq"));
            index_info->index_param_list_ = index_param_list;
        ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `index_type_`

```
        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
        index_info->column_name_ = col1_name;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `infinity`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `infinity_core`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `init`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `insert_row`

```
import data_type;
import insert_row_expr;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `insert_row_expr`

```
import data_type;
import insert_row_expr;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `insert_rows`

```
                        insert_row->values_.emplace_back(std::move(value2));
                        auto insert_rows = new Vector<InsertRowExpr *>({i...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;
import parsed_expr;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `integer_value_`

```
                        auto value1 = std::make_unique<ConstantExpr>(LiteralType::kInteger);
                        value1->integer_value_ = i;
     ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import parsed_expr;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `iostream`

```
#include <functional>
#include <iostream>
#include <memory>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `item`

```
    std::cout << ">>> Infinity Benchmark End <<<" << std::endl;
    for (const auto &item : results) {
        std::cout << item << std::endl;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## J

### `join`

```
    for (auto &thread : threads) {
        thread.join();
    }
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `knn_benchmark`

```
        std::string db_name = "default_db";
        std::string table_name = "knn_benchmark";
        std::string index_name = "hnsw_index";
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `knn_expr`

```
import extra_ddl_info;
import knn_expr;
import column_def;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `List`

```
        auto tims_costing_second =
            Measurement("List Databases", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ListDatabases`

```
            Measurement("List Databases", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ListTables`

```
        // thread_id) {
        //         [[maybe_unused]] auto ignored = infinity->GetDatabase("default_db")->ListTables();
        //     });
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `LiteralType`

```
                        insert_row->columns_ = {col_name_1, col_name_2};
                        auto value1 = std::make_unique<ConstantExpr>(LiteralT...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `LocalConnect`

```
            for (size_t j = 0; j < shared_size; ++j) {
                std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
                ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `LocalDisconnect`

```
                closure(i * shared_size + j, infinity, thread_id);
                infinity->LocalDisconnect();
            }
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `LocalInit`

```

    Infinity::LocalInit(path);

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `LocalUnInit`

```
    }
    Infinity::LocalUnInit();
}
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `LogicalType`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_1 = "col1";
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `lvq`

```
            index_param_list->emplace_back(new InitParameter("metric", "l2"));
            index_param_list->emplace_back(new InitParameter("encode", ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## M

### `Measurement`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `main`

```

int main() {
    size_t thread_num = 16;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `make_shared`

```

        std::shared_ptr<DataType> col_type = std::make_shared<DataType>(LogicalType::kInteger);
        String col_name_1 = "col1";
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `make_unique`

```
                    Measurement("Insert", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `maybe_unused`

```
            Measurement("Get Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
      ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `memory`

```
#include <iostream>
#include <memory>
#include <thread>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `metric`

```
            index_param_list->emplace_back(new InitParameter("ef_construction", std::to_string(200)));
            index_param_list->emplace_back(new ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `move`

```
                        value1->integer_value_ = i;
                        insert_row->values_.emplace_back(std::move(value1));
                     ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## N

### `Num`

```
    std::cout << ">>> Infinity Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `names_`

```
                        ColumnExpr *col1 = new ColumnExpr();
                        col1->names_.emplace_back("col1");
                        output...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `new`

```
        String col_name_1 = "col1";
        auto col_def_1 = new ColumnDef(0, col_type, col_name_1, std::set<ConstraintType>());
        column_defs.e...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `nullptr`

```
                                                                         "benchmark_test",
                                                           ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `order`

```
#include <thread>
#include <unordered_set>

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `output_columns`

```
                    Measurement("Select", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## P

### `ParsedExpr`

```
                    Measurement("Select", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `parsed_expr`

```
import internal_types;
import parsed_expr;
import column_expr;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `path`

```

    String path = "/var/infinity";

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `profiler`

```
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closure) {
  ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `push_back`

```
            });
        results.push_back(fmt::format("-> Get Database QPS: {}", total_times / tims_costing_second));
    }
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## Q

### `QPS`

```
            });
        results.push_back(fmt::format("-> Get Database QPS: {}", total_times / tims_costing_second));
    }
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Query`

```

                    [[maybe_unused]] auto ignored = infinity->Query("select c1, c2 from benchmark_sort order by c1");
                });
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## R

### `rand`

```

        std::srand(static_cast<unsigned int>(std::time(nullptr)));

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `release`

```
                        insert_row->values_.emplace_back(std::move(value2));
                        auto insert_rows = new Vector<InsertRowExpr *>({i...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `results`

```

    std::vector<String> results;
    // Database
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `return`

```

    return static_cast<double>(profiler.Elapsed()) / second_unit;
}
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `run`

```
    //    {
    //        std::cout << "--- Start to run search benchmark: ";
    //        auto tims_costing_second = Measurement(thread_num, total_t...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## S

### `SEARCH`

```
    //        });
    //        results.push_back(fmt::format("-> SEARCH QPS: {}", total_times / tims_costing_second));
    //        std::cout << "OK...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Search`

```

                        [[maybe_unused]] auto ignored = infinity->Search("default_db",
                                                              ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Select`

```
                auto tims_costing_second =
                    Measurement("Select", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `ShowTable`

```
                    //                auto [ database, status ] = infinity->GetDatabase("default_db");
                    [[maybe_unused]] auto ignor...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Sift1M`

```
    size_t thread_num = 16;
    // For Sift1M
    size_t total_times = 100 * 100;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Sort`

```
        {
            auto tims_costing_second = Measurement("Insert for Select Sort",
                                                   thread_num,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Start`

```

    std::cout << ">>> Infinity Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times <<...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `String`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `search`

```
    //    {
    //        std::cout << "--- Start to run search benchmark: ";
    //        auto tims_costing_second = Measurement(thread_num, total_t...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `second_unit`

```

constexpr u64 second_unit = 1000 * 1000 * 1000;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `select`

```

                    [[maybe_unused]] auto ignored = infinity->Query("select c1, c2 from benchmark_sort order by c1");
                });
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `set`

```
#include <thread>
#include <unordered_set>

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `shared_ptr`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `shared_size`

```

    size_t shared_size = times / thread_num;
    for (size_t i = 0; i < thread_num; ++i) {
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `sift`

```

        std::string sift_base_path = std::string(test_data_path()) + "/benchmark/sift/base.fvecs";
        if (!VirtualStore::Exists(sift_base_path))...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `sift_base_path`

```

        std::string sift_base_path = std::string(test_data_path()) + "/benchmark/sift/base.fvecs";
        if (!VirtualStore::Exists(sift_base_path))...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `size_t`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `sort_row`

```
    {
        size_t sort_row = 1000 * 1000;
        size_t sort_times = 48 * 10;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `sort_times`

```
        size_t sort_row = 1000 * 1000;
        size_t sort_times = 48 * 10;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `srand`

```

        std::srand(static_cast<unsigned int>(std::time(nullptr)));

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
import data_type;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `static_cast`

```

    return static_cast<double>(profiler.Elapsed()) / second_unit;
}
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `status`

```
            std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
            //            auto [ database, status ] = infinity->GetDatabase...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `std`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `string`

```
            Measurement("Create Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
   ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## T

### `Table`

```
    }
    // Table
    {
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `TableConstraint`

```
            [[maybe_unused]] auto ignored =
                infinity->CreateTable("default_db", "benchmark_test", column_defs, std::vector<TableConstr...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Tables`

```
        // thread_id) {
        //         [[maybe_unused]] auto ignored = infinity->GetDatabase("default_db")->ListTables();
        //     });
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Time`

```
    std::cout << ">>> Infinity Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Times`

```
    std::cout << ">>> Infinity Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `table_name`

```
        std::string db_name = "default_db";
        std::string table_name = "knn_benchmark";
        std::string index_name = "hnsw_index";
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `test_data_path`

```

        std::string sift_base_path = std::string(test_data_path()) + "/benchmark/sift/base.fvecs";
        if (!VirtualStore::Exists(sift_base_path))...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `this_thread`

```
        threads.emplace_back([=]() {
            std::thread::id thread_id = std::this_thread::get_id();
            std::cout << ">>> std::thread ID:...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `thread`

```
#include <memory>
#include <thread>
#include <unordered_set>
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `thread_id`

```
        threads.emplace_back([=]() {
            std::thread::id thread_id = std::this_thread::get_id();
            std::cout << ">>> std::thread ID:...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `thread_num`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `threads`

```
    infinity::BaseProfiler profiler(name);
    std::vector<std::thread> threads;
    threads.reserve(thread_num);
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `time`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `times`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `tims_costing_second`

```
    {
        auto tims_costing_second =
            Measurement("Get Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infi...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `to_string`

```
            Measurement("Create Database", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
   ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `total_times`

```
    // For Sift1M
    size_t total_times = 100 * 100;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Update`

```
                auto tims_costing_second =
                    Measurement("Update", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `UpdateExpr`

```
                    Measurement("Update", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `u64`

```

constexpr u64 second_unit = 1000 * 1000 * 1000;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `unordered_set`

```
#include <thread>
#include <unordered_set>

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `unsigned`

```

        std::srand(static_cast<unsigned int>(std::time(nullptr)));

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `update_expr1`

```
                        value1->integer_value_ = i;
                        UpdateExpr *update_expr1 = new UpdateExpr();
                        updat...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `update_expr2`

```
                        value1->integer_value_ = i;
                        UpdateExpr *update_expr2 = new UpdateExpr();
                        updat...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `update_statement`

```
import constant_expr;
import update_statement;
import create_index_info;
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## V

### `Vector`

```
                    Measurement("Select", thread_num, total_times, [&](size_t i, std::shared_ptr<Infinity> infinity, std::thread::id thread_id) {
    ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `VirtualStore`

```

    VirtualStore::CleanupDirectory(path);

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `value`

```
                        insert_row->columns_ = {col_name_1, col_name_2};
                        auto value1 = std::make_unique<ConstantExpr>(LiteralT...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `value1`

```
                        insert_row->columns_ = {col_name_1, col_name_2};
                        auto value1 = std::make_unique<ConstantExpr>(LiteralT...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `value2`

```
                        insert_row->values_.emplace_back(std::move(value1));
                        auto value2 = std::make_unique<ConstantExpr>(Lite...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `values`

```
                        value1->integer_value_ = i;
                        insert_row->values_.emplace_back(std::move(value1));
                     ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `values_`

```
                        value1->integer_value_ = i;
                        insert_row->values_.emplace_back(std::move(value1));
                     ...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `var`

```

    String path = "/var/infinity";

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `vector`

```
    infinity::BaseProfiler profiler(name);
    std::vector<std::thread> threads;
    threads.reserve(thread_num);
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `void`

```
double
Measurement(String name, size_t thread_num, size_t times, const std::function<void(size_t, std::shared_ptr<Infinity>, std::thread::id)> &closur...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `while`

```
        infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, CreateIndexOptions());
    } while (false);

```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
