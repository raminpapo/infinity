# Keywords Index: fulltext_benchmark.cpp

**Source:** `benchmark/local_infinity/fulltext/fulltext_benchmark.cpp`
**Total Keywords:** 404

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `American`

```
                                          "social custom \"harmful chemical\"",
                                          "\"annual American awards\""...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `App`

```
int main(int argc, char *argv[]) {
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `add_option`

```
    size_t insert_batch = 500;
    app.add_option("--mode", mode, "Benchmark mode, one of insert, import, merge, query")
        ->required()
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `admp`

```
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump",...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `already`

```

    // NOTE: ~CreateStatement() has already deleted or freed index_info, index_info->index_param_list_.
    LOG_INFO(fmt::format("Create index cost: ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `annual`

```
                                          "social custom \"harmful chemical\"",
                                          "\"annual American awards\""...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `app`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `argc`

```

int main(int argc, char *argv[]) {
    CLI::App app{"fulltext_benchmark"};
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `argv`

```

int main(int argc, char *argv[]) {
    CLI::App app{"fulltext_benchmark"};
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <csignal>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `auto`

```
                std::string val_str;
                [[maybe_unused]] auto error = doc[columns[i]].get<std::string>(val_str);
                assert(e...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `awards`

```
                                          "social custom \"harmful chemical\"",
                                          "\"annual American awards\""...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `BaseProfiler`

```

    BaseProfiler profiler;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Begin`

```

    profiler.Begin();
    ImportOptions import_options;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Benchmark`

```

void BenchmarkImport(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, const std::string &import_from) {...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `BenchmarkCreateIndex`

```

void BenchmarkCreateIndex(std::shared_ptr<Infinity> infinity,
                          const std::string &db_name,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `BenchmarkImport`

```

void BenchmarkImport(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, const std::string &import_from) {...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `BenchmarkInsert`

```

void BenchmarkInsert(std::shared_ptr<Infinity> infinity,
                     const std::string &db_name,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `BenchmarkMoreQuery`

```
}
void BenchmarkMoreQuery(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, int query_times = 10) {
    B...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `BenchmarkOptimize`

```

void BenchmarkOptimize(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name) {
    BaseProfiler profiler;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `BenchmarkQuery`

```

void BenchmarkQuery(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name) {
    std::string fields = "text";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `batch`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `batch_cache`

```
    profiler.Begin();
    std::vector<std::tuple<char *, char *, char *>> batch_cache;
    ReadJsonl(input_file, (size_t)(-1), batch_cache);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `benchmark`

```
    }
    LOG_INFO(fmt::format("run benchmark query {} times cost: {}", query_times, profiler.ElapsedToString()));
    profiler.End();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `blob`

```
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `break`

```
        if (input_file.eof())
            break;
        else if (line.length() == 0)
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## C

### `CLI`

```
int main(int argc, char *argv[]) {
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CLI11`

```
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CLIUtils`

```
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CheckedTransformer`

```
        ->required()
        ->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
    app.add_option("--insert-batch", insert_batch, "bat...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Cleanup`

```

    printf("Cleanup /var/infinity\n");
    system("rm -rf /var/infinity/data /var/infinity/log /var/infinity/persistence /var/infinity/tmp /var/infin...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ColumnDef`

```
std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
    ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ConflictType`

```
    CreateDatabaseOptions create_db_options;
    create_db_options.conflict_type_ = ConflictType::kIgnore;
    infinity->CreateDatabase(db_name, std::...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ConstantExpr`

```
    std::vector<std::string> orig_columns{"id", "title", "text"};
    std::unique_ptr<ConstantExpr> const_expr;
    size_t num_inserted = 0;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ConstraintType`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDef(0, col1_type, std::move(col1_name), ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CopyFileType`

```
    if (extension == ".jsonl") {
        import_options.copy_file_type_ = CopyFileType::kJSONL;
    } else if (extension == ".json") {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Create`

```

std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateDatabase`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    CreateDatabaseOptions create_db_options;
    create_db_options.conflict_type_ =...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateDatabaseOptions`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    CreateDatabaseOptions create_db_options;
    create_db_options.conflict_type_ =...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateDbAndTable`

```

std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateIndex`

```

void BenchmarkCreateIndex(std::shared_ptr<Infinity> infinity,
                          const std::string &db_name,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateIndexOptions`

```
    std::string index_comment = "";
    auto r = infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, CreateIndexOptions(...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateStatement`

```

    // NOTE: ~CreateStatement() has already deleted or freed index_info, index_info->index_param_list_.
    LOG_INFO(fmt::format("Create index cost: ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateTable`

```

    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `CreateTableOptions`

```

    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `case`

```
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
        case SIGUSR2: {
            // http://jemalloc.net/jemalloc.3.html
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <csignal>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `catch`

```
        app.parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return app.exit(e);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `char`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `chemical`

```
    std::vector<std::string> query_vec = {"harmful \"social custom\"",
                                          "social custom \"harmful chemical\"",...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `class`

```
    // Using enumerations in an option
    enum class Mode : u8 { kInsert, kImport, kMerge, kQuery };
    std::map<std::string, Mode> mode_map{{"inser...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `clear`

```
    size_t lines_readed = 0;
    batch.clear();
    static const char *columns[3] = {"id", "title", "text"};
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `close`

```
    }
    input_file.close();
    LOG_INFO(fmt::format("Insert data {} rows cost: {}", num_rows, profiler.ElapsedToString()));
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `cnt`

```
            auto result_id = reinterpret_cast<const RowID *>(column.data());
            auto cnt = column.Size();
            for (size_t i = 0; i < ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col1_def`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDef(0, col1_type, std::move(col1_name), ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col1_name`

```
    {
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col1_type`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDe...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col2_def`

```
        auto col2_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col2_def = new ColumnDef(0, col2_type, std::move(col2_name), ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col2_name`

```
    {
        std::string col2_name = "title";
        auto col2_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col2_type`

```
        std::string col2_name = "title";
        auto col2_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col2_def = new Colum...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col3_def`

```
        auto col3_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col3_def = new ColumnDef(0, col3_type, std::move(col3_name), ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col3_name`

```
    {
        std::string col3_name = "text";
        auto col3_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `col3_type`

```
        std::string col3_name = "text";
        auto col3_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col3_def = new Column...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `column`

```
import create_index_info;
import column_def;
import data_type;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `column_def`

```
import create_index_info;
import column_def;
import data_type;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `column_defs`

```
std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
    ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `column_expr`

```
import search_expr;
import column_expr;
import insert_row_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `column_name_`

```
    index_info->index_type_ = IndexType::kFullText;
    index_info->column_name_ = "text";
    index_info->index_param_list_ = new std::vector<InitPar...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `column_vectors`

```
        {
            auto &cv = result.result_table_->GetDataBlockById(0)->column_vectors;
            auto &column = *cv[0];
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `columns`

```
    batch.clear();
    static const char *columns[3] = {"id", "title", "text"};
    while (lines_readed < lines_to_read) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `columns_`

```
            auto insert_row = std::make_unique<InsertRowExpr>();
            insert_row->columns_ = orig_columns;
            const_expr = std::make_u...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `compat`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;
import internal_types;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `conflict_type_`

```
    CreateDatabaseOptions create_db_options;
    create_db_options.conflict_type_ = ConflictType::kIgnore;
    infinity->CreateDatabase(db_name, std::...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `const`

```
import parsed_expr;
import constant_expr;
import match_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `const_expr`

```
    std::vector<std::string> orig_columns{"id", "title", "text"};
    std::unique_ptr<ConstantExpr> const_expr;
    size_t num_inserted = 0;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `constant_expr`

```
import parsed_expr;
import constant_expr;
import match_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `continue`

```
        else if (line.length() == 0)
            continue;
        else {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `copy_file_type_`

```
    if (extension == ".jsonl") {
        import_options.copy_file_type_ = CopyFileType::kJSONL;
    } else if (extension == ".json") {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `corpus`

```
    std::string srcfile = test_data_path();
    srcfile += "/benchmark/dbpedia-entity/corpus.jsonl";
    // srcfile += "/benchmark/enwiki.33332620.csv...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `cost`

```
    infinity->Import(db_name, table_name, import_from, std::move(import_options));
    LOG_INFO(fmt::format("Import data cost: {}", profiler.ElapsedTo...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `cpp`

```
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `create`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `create_db_options`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    CreateDatabaseOptions create_db_options;
    create_db_options.conflict_type_ =...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `create_index_info`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `create_tb_options`

```

    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `csignal`

```
#include <cassert>
#include <csignal>
#include <filesystem>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `csv`

```
        import_options.copy_file_type_ = CopyFileType::kJSON;
    } else if (extension == ".csv") {
        import_options.copy_file_type_ = CopyFileT...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `custom`

```
    std::string fields = "text";
    std::vector<std::string> query_vec = {"harmful \"social custom\"",
                                          "soc...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## D

### `Data`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDe...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `DataType`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDe...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `DropTable`

```

    DropTableOptions drop_tb_options;
    drop_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `DropTableOptions`

```

    DropTableOptions drop_tb_options;
    drop_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Dump`

```
            int rc = mallctl("prof.dump", NULL, NULL, NULL, 0);
            printf("Dump memory profile %d\n", rc);
            break;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `data`

```
import column_def;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `data_path`

```

    std::string data_path = "/var/infinity";

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `db_name`

```

std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `dbpedia`

```
    std::string db_name = "default_db";
    std::string table_name = "ft_dbpedia_benchmark";
    std::string index_name = "ft_dbpedia_index";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `default`

```
#endif
        default: {
            // Ignore
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `default_db`

```

    std::string db_name = "default_db";
    std::string table_name = "ft_dbpedia_benchmark";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `defined`

```
    switch (signal_number) {
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
        case SIGUSR2: {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `deleted`

```
        infinity->Insert(db_name, table_name, insert_rows);
        // NOTE: ~InsertStatement() has deleted or freed columns, values, value_list, cons...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `doc`

```
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_str);
            char *elems[3];
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `document`

```
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_str);
            char *elems[3];
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `doesn`

```
    if (!VirtualStore::Exists(import_from)) {
        LOG_ERROR(fmt::format("Data file doesn't exist: {}", import_from));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `drop_tb_options`

```

    DropTableOptions drop_tb_options;
    drop_tb_options.conflict_type_ = ConflictType::kIgnore;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `dump`

```
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump", NULL, NULL, NULL, 0);
            printf("Dump mem...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## E

### `ENABLE_JEMALLOC_PROF`

```
#include <unistd.h>
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ElapsedToString`

```
    infinity->Import(db_name, table_name, import_from, std::move(import_options));
    LOG_INFO(fmt::format("Import data cost: {}", profiler.ElapsedTo...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `End`

```
    LOG_INFO(fmt::format("Import data cost: {}", profiler.ElapsedToString()));
    profiler.End();
}
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Exists`

```
void BenchmarkImport(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, const std::string &import_from) {
...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `each`

```
        ->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
    app.add_option("--insert-batch", insert_batch, "batch size of each inser...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `elems`

```
            simdjson::document doc = parser.iterate(json_str);
            char *elems[3];
            for (size_t i = 0; i < 3; i++) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `else`

```
            break;
        else if (line.length() == 0)
            continue;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `emplace_back`

```
            const_expr->str_value_ = std::get<0>(t);
            insert_row->values_.emplace_back(std::move(const_expr));
            const_expr = std...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `endif`

```
#include <jemalloc/jemalloc.h>
#endif

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `entity`

```
    std::string srcfile = test_data_path();
    srcfile += "/benchmark/dbpedia-entity/corpus.jsonl";
    // srcfile += "/benchmark/enwiki.33332620.csv...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `enum`

```
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `enumerations`

```
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
    enum class Mode : u8 { kInsert, kImpor...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `enwiki`

```
    srcfile += "/benchmark/dbpedia-entity/corpus.jsonl";
    // srcfile += "/benchmark/enwiki.33332620.csv";

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `eof`

```
        std::getline(input_file, line);
        if (input_file.eof())
            break;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `error`

```
                std::string val_str;
                [[maybe_unused]] auto error = doc[columns[i]].get<std::string>(val_str);
                assert(e...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `examples`

```
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `exist`

```
    if (!VirtualStore::Exists(import_from)) {
        LOG_ERROR(fmt::format("Data file doesn't exist: {}", import_from));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `exit`

```
    } catch (const CLI::ParseError &e) {
        return app.exit(e);
    }
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `exprs`

```
        {
            auto exprs = new std::vector<ParsedExpr *>();

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `extension`

```
    ImportOptions import_options;
    std::string extension = std::filesystem::__cxx11::path(import_from).filename().extension().string();
    if (ext...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;
import statement_common;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## F

### `Fail`

```
    if (!input_file.is_open()) {
        LOG_ERROR(fmt::format("Failed to open file {}", insert_from));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Failed`

```
    if (!input_file.is_open()) {
        LOG_ERROR(fmt::format("Failed to open file {}", insert_from));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Flush`

```
    if (r.IsOk()) {
        r = infinity->Flush();
    } else {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `FunctionExpr`

```
        {
            auto select_rowid_expr = new FunctionExpr();
            select_rowid_expr->func_name_ = "row_id";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `false`

```
        }
        infinity->Search(db_name, table_name, search_expr, nullptr, nullptr, nullptr, output_columns, nullptr, nullptr, nullptr, nullptr, fa...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `fields`

```
void BenchmarkQuery(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name) {
    std::string fields = "text";
...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `fields_`

```
            auto *match_expr = new MatchExpr();
            match_expr->fields_ = fields;
            match_expr->matching_text_ = match_text;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `filename`

```
    ImportOptions import_options;
    std::string extension = std::filesystem::__cxx11::path(import_from).filename().extension().string();
    if (ext...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `filesystem`

```
#include <csignal>
#include <filesystem>
#include <unistd.h>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `fmt`

```
    if (!VirtualStore::Exists(import_from)) {
        LOG_ERROR(fmt::format("Data file doesn't exist: {}", import_from));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `format`

```
    if (!VirtualStore::Exists(import_from)) {
        LOG_ERROR(fmt::format("Data file doesn't exist: {}", import_from));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `freed`

```
        infinity->Insert(db_name, table_name, insert_rows);
        // NOTE: ~InsertStatement() has deleted or freed columns, values, value_list, cons...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ft_dbpedia_benchmark`

```
    std::string db_name = "default_db";
    std::string table_name = "ft_dbpedia_benchmark";
    std::string index_name = "ft_dbpedia_index";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ft_dbpedia_index`

```
    std::string table_name = "ft_dbpedia_benchmark";
    std::string index_name = "ft_dbpedia_index";
    std::string srcfile = test_data_path();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `fulltext_benchmark`

```
int main(int argc, char *argv[]) {
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `func_name_`

```
            auto select_rowid_expr = new FunctionExpr();
            select_rowid_expr->func_name_ = "row_id";
            auto select_score_expr = ne...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `function_expr`

```
import match_expr;
import function_expr;
import search_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## G

### `GetDataBlockById`

```
        {
            auto &cv = result.result_table_->GetDataBlockById(0)->column_vectors;
            auto &column = *cv[0];
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `get`

```
        line.clear();
        std::getline(input_file, line);
        if (input_file.eof())
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `getline`

```
        line.clear();
        std::getline(input_file, line);
        if (input_file.eof())
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `github`

```
    CLI::App app{"fulltext_benchmark"};
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## H

### `harmful`

```
    std::string fields = "text";
    std::vector<std::string> query_vec = {"harmful \"social custom\"",
                                          "soc...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `has`

```
        infinity->Insert(db_name, table_name, insert_rows);
        // NOTE: ~InsertStatement() has deleted or freed columns, values, value_list, cons...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `hpp`

```

#include "toml.hpp"

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `html`

```
        case SIGUSR2: {
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `http`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## I

### `Ignore`

```
    CreateDatabaseOptions create_db_options;
    create_db_options.conflict_type_ = ConflictType::kIgnore;
    infinity->CreateDatabase(db_name, std::...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Import`

```

void BenchmarkImport(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, const std::string &import_from) {...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ImportOptions`

```
    profiler.Begin();
    ImportOptions import_options;
    std::string extension = std::filesystem::__cxx11::path(import_from).filename().extension()...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `IndexInfo`

```
    profiler.Begin();
    auto index_info = new IndexInfo();
    index_info->index_type_ = IndexType::kFullText;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `IndexType`

```
    auto index_info = new IndexInfo();
    index_info->index_type_ = IndexType::kFullText;
    index_info->column_name_ = "text";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Infinity`

```

std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `InitParameter`

```
    index_info->column_name_ = "text";
    index_info->index_param_list_ = new std::vector<InitParameter *>();

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Insert`

```

void BenchmarkInsert(std::shared_ptr<Infinity> infinity,
                     const std::string &db_name,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `InsertRowExpr`

```
    while (num_inserted < num_rows) {
        auto insert_rows = new std::vector<InsertRowExpr *>();
        insert_rows->reserve(insert_batch);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `InsertStatement`

```
        infinity->Insert(db_name, table_name, insert_rows);
        // NOTE: ~InsertStatement() has deleted or freed columns, values, value_list, cons...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `IsOk`

```
    auto r = infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, CreateIndexOptions());
    if (r.IsOk()) {
        r = ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ifdef`

```
#include <unistd.h>
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ifstream`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ignore_case`

```
        ->required()
        ->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
    app.add_option("--insert-batch", insert_batch, "bat...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `import`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `import_from`

```

void BenchmarkImport(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, const std::string &import_from) {...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `import_options`

```
    profiler.Begin();
    ImportOptions import_options;
    std::string extension = std::filesystem::__cxx11::path(import_from).filename().extension()...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `include`

```

#include "toml.hpp"

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `index`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `index_comment`

```

    std::string index_comment = "";
    auto r = infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, CreateIndexOptions...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `index_info`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `index_name`

```
                          const std::string &table_name,
                          const std::string &index_name) {
    BaseProfiler profiler;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `index_param_list_`

```
    index_info->column_name_ = "text";
    index_info->index_param_list_ = new std::vector<InitParameter *>();

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `index_type_`

```
    auto index_info = new IndexInfo();
    index_info->index_type_ = IndexType::kFullText;
    index_info->column_name_ = "text";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `infinity`

```
import std.compat;
import infinity_core;
import compilation_config;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `infinity_core`

```
import std.compat;
import infinity_core;
import compilation_config;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `input_file`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `insert`

```
import column_expr;
import insert_row_expr;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `insert_batch`

```
                     const std::string &insert_from,
                     size_t insert_batch) {
    std::ifstream input_file(insert_from);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `insert_from`

```
                     const std::string &table_name,
                     const std::string &insert_from,
                     size_t insert_batch) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `insert_row`

```
import column_expr;
import insert_row_expr;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `insert_row_expr`

```
import column_expr;
import insert_row_expr;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `insert_rows`

```
    while (num_inserted < num_rows) {
        auto insert_rows = new std::vector<InsertRowExpr *>();
        insert_rows->reserve(insert_batch);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `int`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `internal_types`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `is_open`

```
    std::ifstream input_file(insert_from);
    if (!input_file.is_open()) {
        LOG_ERROR(fmt::format("Failed to open file {}", insert_from));
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `iterate`

```
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_str);
            char *elems[3];
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## J

### `jemalloc`

```
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
#endif
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `json`

```
        else {
            simdjson::padded_string json_str(line);
            simdjson::parser parser;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `json_str`

```
        else {
            simdjson::padded_string json_str(line);
            simdjson::parser parser;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `jsonl`

```
    std::string extension = std::filesystem::__cxx11::path(import_from).filename().extension().string();
    if (extension == ".jsonl") {
        impo...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LOG_ERROR`

```
    if (!VirtualStore::Exists(import_from)) {
        LOG_ERROR(fmt::format("Data file doesn't exist: {}", import_from));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LOG_INFO`

```
    infinity->Import(db_name, table_name, import_from, std::move(import_options));
    LOG_INFO(fmt::format("Import data cost: {}", profiler.ElapsedTo...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LiteralType`

```
            insert_row->columns_ = orig_columns;
            const_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
            const_expr...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LocalConnect`

```

    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    CreateDatabaseOptions create_db_options;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LocalInit`

```

    Infinity::LocalInit(data_path);
    // SetLogLevel(LogLevel::kTrace);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LocalUnInit`

```

    Infinity::LocalUnInit();
}
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LogLevel`

```
    Infinity::LocalInit(data_path);
    // SetLogLevel(LogLevel::kTrace);

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `LogicalType`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDe...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `length`

```
            break;
        else if (line.length() == 0)
            continue;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `line`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `lines_readed`

```
    std::string line;
    size_t lines_readed = 0;
    batch.clear();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `lines_to_read`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `log`

```
import internal_types;
import logical_type;
import create_index_info;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import create_index_info;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## M

### `MatchExpr`

```

            auto *match_expr = new MatchExpr();
            match_expr->fields_ = fields;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Merge`

```
    infinity->Optimize(db_name, table_name);
    LOG_INFO(fmt::format("Merge index cost: {}", profiler.ElapsedToString()));
    profiler.End();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Mode`

```
    // Using enumerations in an option
    enum class Mode : u8 { kInsert, kImport, kMerge, kQuery };
    std::map<std::string, Mode> mode_map{{"inser...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `main`

```

int main(int argc, char *argv[]) {
    CLI::App app{"fulltext_benchmark"};
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `make_shared`

```
        std::string col1_name = "id";
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDe...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `make_unique`

```
            auto &t = batch_cache[num_inserted + i];
            auto insert_row = std::make_unique<InsertRowExpr>();
            insert_row->columns_...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `mallctl`

```
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump", NULL, NULL, NULL, 0);
            printf("Dump mem...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `malloc`

```
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
#endif
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `malloc_stats_print`

```
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump",...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `map`

```
    enum class Mode : u8 { kInsert, kImport, kMerge, kQuery };
    std::map<std::string, Mode> mode_map{{"insert", Mode::kInsert}, {"import", Mode::kI...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `match_expr`

```
import constant_expr;
import match_expr;
import function_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `match_text`

```

    for (auto match_text : query_vec) {
        BaseProfiler profiler;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `matching_text_`

```
            match_expr->fields_ = fields;
            match_expr->matching_text_ = match_text;
            exprs->push_back(match_expr);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `maybe_unused`

```
                std::string val_str;
                [[maybe_unused]] auto error = doc[columns[i]].get<std::string>(val_str);
                assert(e...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `memcpy`

```
                char *val_buf = (char *)malloc(val_str.length() + 1);
                memcpy(val_buf, val_str.data(), val_str.length());
             ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `memory`

```
            int rc = mallctl("prof.dump", NULL, NULL, NULL, 0);
            printf("Dump memory profile %d\n", rc);
            break;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `merge`

```
    enum class Mode : u8 { kInsert, kImport, kMerge, kQuery };
    std::map<std::string, Mode> mode_map{{"insert", Mode::kInsert}, {"import", Mode::kI...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `mode`

```
    enum class Mode : u8 { kInsert, kImport, kMerge, kQuery };
    std::map<std::string, Mode> mode_map{{"insert", Mode::kInsert}, {"import", Mode::kI...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `mode_map`

```
    enum class Mode : u8 { kInsert, kImport, kMerge, kQuery };
    std::map<std::string, Mode> mode_map{{"insert", Mode::kInsert}, {"import", Mode::kI...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `move`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDef(0, col1_type, std::move(col1_name), ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## N

### `NOTE`

```
        infinity->Insert(db_name, table_name, insert_rows);
        // NOTE: ~InsertStatement() has deleted or freed columns, values, value_list, cons...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `NULL`

```
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump", NULL, NULL, NULL, 0);
            printf("Dump mem...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `net`

```
        case SIGUSR2: {
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `new`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDef(0, col1_type, std::move(col1_name), ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `nullptr`

```
        }
        infinity->Search(db_name, table_name, search_expr, nullptr, nullptr, nullptr, output_columns, nullptr, nullptr, nullptr, nullptr, fa...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `num_inserted`

```
    std::unique_ptr<ConstantExpr> const_expr;
    size_t num_inserted = 0;
    while (num_inserted < num_rows) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `num_rows`

```
    ReadJsonl(input_file, (size_t)(-1), batch_cache);
    size_t num_rows = batch_cache.size();
    LOG_INFO(fmt::format("ReadJsonl {} rows cost: {}",...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## O

### `Optimize`

```

void BenchmarkOptimize(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name) {
    BaseProfiler profiler;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Other`

```
            // Ignore
            printf("Other type of signal: %d\n", signal_number);
        }
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `one`

```
                                          "harmful chemical",
                                          "\"one of\""};

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `only`

```
        ->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
    app.add_option("--insert-batch", insert_batch, "batch size of each inser...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `open`

```
    std::ifstream input_file(insert_from);
    if (!input_file.is_open()) {
        LOG_ERROR(fmt::format("Failed to open file {}", insert_from));
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `option`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    CreateDatabaseOptions create_db_options;
    create_db_options.conflict_type_ =...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `orig_columns`

```
    profiler.Begin();
    std::vector<std::string> orig_columns{"id", "title", "text"};
    std::unique_ptr<ConstantExpr> const_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `output_columns`

```

        std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
        {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## P

### `ParseError`

```
        app.parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return app.exit(e);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ParsedExpr`

```
        {
            auto exprs = new std::vector<ParsedExpr *>();

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `padded_string`

```
        else {
            simdjson::padded_string json_str(line);
            simdjson::parser parser;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `parse`

```
import statement_common;
import parsed_expr;
import constant_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `parsed_expr`

```
import statement_common;
import parsed_expr;
import constant_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `parser`

```
            simdjson::padded_string json_str(line);
            simdjson::parser parser;
            simdjson::document doc = parser.iterate(json_str)...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `path`

```

    std::string data_path = "/var/infinity";

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `persistence`

```
    printf("Cleanup /var/infinity\n");
    system("rm -rf /var/infinity/data /var/infinity/log /var/infinity/persistence /var/infinity/tmp /var/infini...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `printf`

```
            int rc = mallctl("prof.dump", NULL, NULL, NULL, 0);
            printf("Dump memory profile %d\n", rc);
            break;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `prof`

```

    BaseProfiler profiler;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `profile`

```

    BaseProfiler profiler;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `profiler`

```

    BaseProfiler profiler;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `push_back`

```
            }
            batch.push_back({elems[0], elems[1], elems[2]});
            lines_readed++;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## Q

### `Query`

```

void BenchmarkQuery(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name) {
    std::string fields = "text";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `query`

```
    std::string fields = "text";
    std::vector<std::string> query_vec = {"harmful \"social custom\"",
                                          "soc...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `query_times`

```
}
void BenchmarkMoreQuery(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, int query_times = 10) {
    B...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `query_vec`

```
    std::string fields = "text";
    std::vector<std::string> query_vec = {"harmful \"social custom\"",
                                          "soc...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## R

### `ReadJsonl`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `RegisterSignal`

```

void RegisterSignal() {
    struct sigaction sig_action;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `RowID`

```
            auto &column = *cv[0];
            auto result_id = reinterpret_cast<const RowID *>(column.data());
            auto cnt = column.Size();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `reinterpret_cast`

```
            auto &column = *cv[0];
            auto result_id = reinterpret_cast<const RowID *>(column.data());
            auto cnt = column.Size();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `release`

```
            insert_row->values_.emplace_back(std::move(const_expr));
            insert_rows->push_back(insert_row.release());
        }
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `result`

```
        /*
        auto result = infinity->Search(db_name, table_name, search_expr, nullptr, output_columns);
        {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `result_id`

```
            auto &column = *cv[0];
            auto result_id = reinterpret_cast<const RowID *>(column.data());
            auto cnt = column.Size();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `result_table_`

```
        {
            auto &cv = result.result_table_->GetDataBlockById(0)->column_vectors;
            auto &column = *cv[0];
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `return`

```
    infinity->CreateTable(db_name, table_name, std::move(column_defs), std::vector<TableConstraint *>{}, std::move(create_tb_options));
    return inf...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `row_id`

```
            auto select_rowid_expr = new FunctionExpr();
            select_rowid_expr->func_name_ = "row_id";
            auto select_score_expr = ne...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `rows`

```
    ReadJsonl(input_file, (size_t)(-1), batch_cache);
    size_t num_rows = batch_cache.size();
    LOG_INFO(fmt::format("ReadJsonl {} rows cost: {}",...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `run`

```
    }
    LOG_INFO(fmt::format("run benchmark query {} times cost: {}", query_times, profiler.ElapsedToString()));
    profiler.End();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## S

### `SA_SIGINFO`

```
    struct sigaction sig_action;
    sig_action.sa_flags = SA_SIGINFO;
    sig_action.sa_sigaction = SignalHandler;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `SIGUSR2`

```
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
        case SIGUSR2: {
            // http://jemalloc.net/jemalloc.3.html
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `SUCCESS`

```
                [[maybe_unused]] auto error = doc[columns[i]].get<std::string>(val_str);
                assert(error == simdjson::SUCCESS);
         ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Search`

```
        profiler.Begin();
        auto *search_expr = new SearchExpr();
        {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `SearchExpr`

```
        profiler.Begin();
        auto *search_expr = new SearchExpr();
        {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `SetExprs`

```
            exprs->push_back(match_expr);
            search_expr->SetExprs(exprs);
        }
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `SetLogLevel`

```
    Infinity::LocalInit(data_path);
    // SetLogLevel(LogLevel::kTrace);

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `SignalHandler`

```

void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Size`

```
            auto result_id = reinterpret_cast<const RowID *>(column.data());
            auto cnt = column.Size();
            for (size_t i = 0; i < ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `sa_flags`

```
    struct sigaction sig_action;
    sig_action.sa_flags = SA_SIGINFO;
    sig_action.sa_sigaction = SignalHandler;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `sa_mask`

```
    sig_action.sa_sigaction = SignalHandler;
    sigemptyset(&sig_action.sa_mask);
#ifdef ENABLE_JEMALLOC_PROF
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `sa_sigaction`

```
    sig_action.sa_flags = SA_SIGINFO;
    sig_action.sa_sigaction = SignalHandler;
    sigemptyset(&sig_action.sa_mask);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `score`

```
            select_rowid_expr->func_name_ = "row_id";
            auto select_score_expr = new FunctionExpr();
            select_score_expr->func_nam...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `search_expr`

```
import function_expr;
import search_expr;
import column_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `select_rowid_expr`

```
        {
            auto select_rowid_expr = new FunctionExpr();
            select_rowid_expr->func_name_ = "row_id";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `select_score_expr`

```
            select_rowid_expr->func_name_ = "row_id";
            auto select_score_expr = new FunctionExpr();
            select_score_expr->func_nam...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `set`

```
        auto col1_type = std::make_shared<DataType>(LogicalType::kVarchar);
        auto col1_def = new ColumnDef(0, col1_type, std::move(col1_name), ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `sig_action`

```
void RegisterSignal() {
    struct sigaction sig_action;
    sig_action.sa_flags = SA_SIGINFO;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `sigaction`

```
void RegisterSignal() {
    struct sigaction sig_action;
    sig_action.sa_flags = SA_SIGINFO;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `sigemptyset`

```
    sig_action.sa_sigaction = SignalHandler;
    sigemptyset(&sig_action.sa_mask);
#ifdef ENABLE_JEMALLOC_PROF
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `siginfo_t`

```

void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `signal`

```
#include <cassert>
#include <csignal>
#include <filesystem>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `signal_number`

```

void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `simdjson`

```
        else {
            simdjson::padded_string json_str(line);
            simdjson::parser parser;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `size`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `size_t`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `sleep`

```
            BenchmarkOptimize(infinity, db_name, table_name);
            sleep(10);
            BenchmarkMoreQuery(infinity, db_name, table_name, 1);
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `social`

```
    std::string fields = "text";
    std::vector<std::string> query_vec = {"harmful \"social custom\"",
                                          "soc...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `srcfile`

```
    std::string index_name = "ft_dbpedia_index";
    std::string srcfile = test_data_path();
    srcfile += "/benchmark/dbpedia-entity/corpus.jsonl";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `statement_common`

```
import extra_ddl_info;
import statement_common;
import parsed_expr;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `static`

```
    batch.clear();
    static const char *columns[3] = {"id", "title", "text"};
    while (lines_readed < lines_to_read) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `static_cast`

```
        default: {
            printf("Unsupported benchmark mode: %u\n", static_cast<u8>(mode));
        }
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `std`

```
#include <filesystem>
#include <unistd.h>
#ifdef ENABLE_JEMALLOC_PROF
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `str_value_`

```
            const_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
            const_expr->str_value_ = std::get<0>(t);
            insert...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `string`

```
void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
    si...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `struct`

```
void RegisterSignal() {
    struct sigaction sig_action;
    sig_action.sa_flags = SA_SIGINFO;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `switch`

```
void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `system`

```
#include <csignal>
#include <filesystem>
#include <unistd.h>
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## T

### `TableConstraint`

```
    create_tb_options.conflict_type_ = ConflictType::kIgnore;
    infinity->CreateTable(db_name, table_name, std::move(column_defs), std::vector<Table...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ToString`

```
    infinity->Import(db_name, table_name, import_from, std::move(import_options));
    LOG_INFO(fmt::format("Import data cost: {}", profiler.ElapsedTo...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `ToUint64`

```
            for (size_t i = 0; i < cnt; ++i) {
                LOG_INFO(fmt::format("result_id[{}] = {}", i, result_id[i].ToUint64()));
            }
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `table_name`

```

std::shared_ptr<Infinity> CreateDbAndTable(const std::string &db_name, const std::string &table_name) {
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `test_data_path`

```
    std::string index_name = "ft_dbpedia_index";
    std::string srcfile = test_data_path();
    srcfile += "/benchmark/dbpedia-entity/corpus.jsonl";
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `text`

```
    batch.clear();
    static const char *columns[3] = {"id", "title", "text"};
    while (lines_readed < lines_to_read) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `time`

```
        */
        LOG_INFO(fmt::format("Query text: {}, time cost: {}", match_text, profiler.ElapsedToString()));
        profiler.End();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `times`

```
}
void BenchmarkMoreQuery(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, int query_times = 10) {
    B...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `title`

```
    batch.clear();
    static const char *columns[3] = {"id", "title", "text"};
    while (lines_readed < lines_to_read) {
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `tmp`

```
    printf("Cleanup /var/infinity\n");
    system("rm -rf /var/infinity/data /var/infinity/log /var/infinity/persistence /var/infinity/tmp /var/infini...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `toml`

```

#include "toml.hpp"

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `transform`

```
        ->required()
        ->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
    app.add_option("--insert-batch", insert_batch, "bat...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `try`

```
    app.add_option("--insert-batch", insert_batch, "batch size of each insert, valid only at insert and merge mode, default value 500");
    try {
   ...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `tuple`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `type`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Unsupported`

```
    } else {
        LOG_ERROR(fmt::format("Unsupported file extension: {}", extension));
        return;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `Using`

```
    // https://github.com/CLIUtils/CLI11/blob/main/examples/enum.cpp
    // Using enumerations in an option
    enum class Mode : u8 { kInsert, kImpor...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `unique_ptr`

```
    std::vector<std::string> orig_columns{"id", "title", "text"};
    std::unique_ptr<ConstantExpr> const_expr;
    size_t num_inserted = 0;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `unistd`

```
#include <filesystem>
#include <unistd.h>
#ifdef ENABLE_JEMALLOC_PROF
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `VirtualStore`

```
void BenchmarkImport(std::shared_ptr<Infinity> infinity, const std::string &db_name, const std::string &table_name, const std::string &import_from) {
...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `val_buf`

```
                assert(error == simdjson::SUCCESS);
                char *val_buf = (char *)malloc(val_str.length() + 1);
                memcpy(val_b...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `val_str`

```
            for (size_t i = 0; i < 3; i++) {
                std::string val_str;
                [[maybe_unused]] auto error = doc[columns[i]].get<st...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `valid`

```
        ->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
    app.add_option("--insert-batch", insert_batch, "batch size of each inser...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `value`

```
            const_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
            const_expr->str_value_ = std::get<0>(t);
            insert...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `value_list`

```
        infinity->Insert(db_name, table_name, insert_rows);
        // NOTE: ~InsertStatement() has deleted or freed columns, values, value_list, cons...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `values`

```
            const_expr->str_value_ = std::get<0>(t);
            insert_row->values_.emplace_back(std::move(const_expr));
            const_expr = std...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `values_`

```
            const_expr->str_value_ = std::get<0>(t);
            insert_row->values_.emplace_back(std::move(const_expr));
            const_expr = std...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `var`

```

    std::string data_path = "/var/infinity";

```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `vector`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `void`

```

void ReadJsonl(std::ifstream &input_file, size_t lines_to_read, std::vector<std::tuple<char *, char *, char *>> &batch) {
    std::string line;
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `wal`

```
    printf("Cleanup /var/infinity\n");
    system("rm -rf /var/infinity/data /var/infinity/log /var/infinity/persistence /var/infinity/tmp /var/infini...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `while`

```
    static const char *columns[3] = {"id", "title", "text"};
    while (lines_readed < lines_to_read) {
        line.clear();
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fulltext_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
