# Keywords Index: knn_import_benchmark.cpp

**Source:** `benchmark/local_infinity/knn/knn_import_benchmark.cpp`
**Total Keywords:** 268

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `AlterIndex`

```
        if (args.encode_type_ == EncodeType::CompressToLVQ || args.encode_type_ == EncodeType::CompressToRabitq) {
            AlterIndexOptions optio...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `AlterIndexOptions`

```
        if (args.encode_type_ == EncodeType::CompressToLVQ || args.encode_type_ == EncodeType::CompressToRabitq) {
            AlterIndexOptions optio...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `App`

```
private:
    CLI::App app_;
};
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `add_option`

```
    BenchmarkArgs() : app_("knn_import_benchmark") {
        app_.add_option("--dataset", dataset_, "dataset")->required();
        app_.add_option("-...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `alter`

```
            if (!query_result.IsOk()) {
                std::cout << "Fail to alter index." << profiler.ElapsedToString() << std::endl;
              ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `app_`

```
public:
    BenchmarkArgs() : app_("knn_import_benchmark") {
        app_.add_option("--dataset", dataset_, "dataset")->required();
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `argc`

```

    void Parse(int argc, char *argv[]) {
        try {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `args`

```
int main(int argc, char *argv[]) {
    BenchmarkArgs args;
    args.Parse(argc, argv);
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `argv`

```

    void Parse(int argc, char *argv[]) {
        try {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `auto`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `BaseProfiler`

```

        infinity::BaseProfiler profiler;
        profiler.Begin();
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Begin`

```
        infinity::BaseProfiler profiler;
        profiler.Begin();
        QueryResult query_result = infinity->Import(db_name, table_name, base_path,...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Benchmark`

```

struct BenchmarkArgs {
public:
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `BenchmarkArgs`

```

struct BenchmarkArgs {
public:
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `BuildType`

```

enum class BuildType : i8 {
    PLAIN,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `base_path`

```
        std::shared_ptr<DataType> col1_type = nullptr;
        std::string base_path = args.data_path_;
        std::string table_name = args.table_na...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `benchmark`

```
public:
    BenchmarkArgs() : app_("knn_import_benchmark") {
        app_.add_option("--dataset", dataset_, "dataset")->required();
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `break`

```
            std::cout << "File: " << base_path << " doesn't exist" << std::endl;
            break;
        }
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `build`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `build_type`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `build_type_`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `build_type_map`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## C

### `CLI`

```
            ->required(false)
            ->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
        app_.add_option("--encode_ty...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CheckedTransformer`

```
            ->required(false)
            ->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
        app_.add_option("--encode_ty...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ColumnDef`

```
    do {
        std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CompressToLVQ`

```
    LVQ,
    CompressToLVQ,
    CompressToRabitq,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CompressToRabitq`

```
    CompressToLVQ,
    CompressToRabitq,
};
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ConflictType`

```
        CreateDatabaseOptions create_db_options;
        create_db_options.conflict_type_ = ConflictType::kIgnore;
        auto r1 = infinity->CreateD...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ConstraintType`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CopyFileType`

```
        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Create`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        CreateDatabaseOptions create_db_options;
        create_db_options.conf...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CreateDatabase`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        CreateDatabaseOptions create_db_options;
        create_db_options.conf...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CreateDatabaseOptions`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        CreateDatabaseOptions create_db_options;
        create_db_options.conf...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CreateIndex`

```
        std::string index_comment = "";
        query_result = infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, Creat...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CreateIndexOptions`

```
        std::string index_comment = "";
        query_result = infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, Creat...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CreateTable`

```
        //        auto [ data_base, status1 ] = infinity->GetDatabase(db_name);
        CreateTableOptions create_tb_options;
        create_tb_option...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `CreateTableOptions`

```
        //        auto [ data_base, status1 ] = infinity->GetDatabase(db_name);
        CreateTableOptions create_tb_options;
        create_tb_option...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `catch`

```
            app_.parse(argc, argv);
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `char`

```

    void Parse(int argc, char *argv[]) {
        try {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `class`

```

enum class BuildType : i8 {
    PLAIN,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `col1`

```
        // init column defs
        std::shared_ptr<DataType> col1_type = nullptr;
        std::string base_path = args.data_path_;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `col1_def`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `col1_name`

```

        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `col1_type`

```
        // init column defs
        std::shared_ptr<DataType> col1_type = nullptr;
        std::string base_path = args.data_path_;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `column`

```
import knn_expr;
import column_def;
import statement_common;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `column_def`

```
import knn_expr;
import column_def;
import statement_common;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `column_defs`

```
    do {
        std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `column_name_`

```
        index_info->index_type_ = IndexType::kHnsw;
        index_info->column_name_ = col1_name;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `compat`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;
import internal_types;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `compress_to_lvq`

```
    {"lvq", EncodeType::LVQ},
    {"compress_to_lvq", EncodeType::CompressToLVQ},
    {"compress_to_rabitq", EncodeType::CompressToRabitq},
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `compress_to_rabitq`

```
    {"compress_to_lvq", EncodeType::CompressToLVQ},
    {"compress_to_rabitq", EncodeType::CompressToRabitq},
};
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `config`

```
import infinity_core;
import compilation_config;
import internal_types;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `config_path`

```
        app_.add_option("--infinity_dir", infinity_dir_, "infinity dir")->required(false);
        app_.add_option("--config_path", config_path_, "con...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `config_path_`

```
        app_.add_option("--infinity_dir", infinity_dir_, "infinity dir")->required(false);
        app_.add_option("--config_path", config_path_, "con...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `conflict_type_`

```
        CreateDatabaseOptions create_db_options;
        create_db_options.conflict_type_ = ConflictType::kIgnore;
        auto r1 = infinity->CreateD...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `const`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `construction`

```
            ->transform(CLI::CheckedTransformer(encode_type_map, CLI::ignore_case));
        app_.add_option("--ef_construction", ef_construction_, "e...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `copy_file_type_`

```
        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `cost`

```
        QueryResult query_result = infinity->Import(db_name, table_name, base_path, import_options);
        std::cout << "Import data cost: " << prof...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `cout`

```

    std::cout << ">>> Import Benchmark Start <<<" << std::endl;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `create`

```
import embedding_info;
import create_index_info;
import extra_ddl_info;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `create_db_options`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        CreateDatabaseOptions create_db_options;
        create_db_options.conf...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `create_index_info`

```
import embedding_info;
import create_index_info;
import extra_ddl_info;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `create_tb_options`

```
        //        auto [ data_base, status1 ] = infinity->GetDatabase(db_name);
        CreateTableOptions create_tb_options;
        create_tb_option...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## D

### `DataType`

```
        // init column defs
        std::shared_ptr<DataType> col1_type = nullptr;
        std::string base_path = args.data_path_;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `data`

```
import statement_common;
import data_type;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `data_base`

```

        //        auto [ data_base, status1 ] = infinity->GetDatabase(db_name);
        CreateTableOptions create_tb_options;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `data_path_`

```
        if (dataset_ == "sift") {
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchm...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `dataset`

```
    BenchmarkArgs() : app_("knn_import_benchmark") {
        app_.add_option("--dataset", dataset_, "dataset")->required();
        app_.add_option("-...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `dataset_`

```
    BenchmarkArgs() : app_("knn_import_benchmark") {
        app_.add_option("--dataset", dataset_, "dataset")->required();
        app_.add_option("-...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `dataset_dir`

```
        app_.add_option("--M", M_, "M")->required(false);
        app_.add_option("--dataset_dir", dataset_dir_, "dataset dir")->required();
        a...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `dataset_dir_`

```
        app_.add_option("--M", M_, "M")->required(false);
        app_.add_option("--dataset_dir", dataset_dir_, "dataset dir")->required();
        a...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `db_name`

```

        std::string db_name = "default_db";
        std::string index_name = "hnsw_index";
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `default_db`

```

        std::string db_name = "default_db";
        std::string index_name = "hnsw_index";
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `defs`

```
    do {
        std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `dir`

```
        app_.add_option("--M", M_, "M")->required(false);
        app_.add_option("--dataset_dir", dataset_dir_, "dataset dir")->required();
        a...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `doesn`

```
        if (!VirtualStore::Exists(base_path)) {
            std::cout << "File: " << base_path << " doesn't exist" << std::endl;
            break;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## E

### `ElapsedToString`

```
        QueryResult query_result = infinity->Import(db_name, table_name, base_path, import_options);
        std::cout << "Import data cost: " << prof...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `EmbeddingDataType`

```
        if (args.dataset_ == "sift") {
            col1_type = std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Emb...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `EmbeddingInfo`

```
        if (args.dataset_ == "sift") {
            col1_type = std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Emb...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `EncodeType`

```

enum class EncodeType : i8 {
    PLAIN,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `End`

```
            std::cout << "Fail to create index." << profiler.ElapsedToString() << std::endl;
            profiler.End();
            break;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Exists`

```

        if (!VirtualStore::Exists(base_path)) {
            std::cout << "File: " << base_path << " doesn't exist" << std::endl;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ef_construction`

```
            ->transform(CLI::CheckedTransformer(encode_type_map, CLI::ignore_case));
        app_.add_option("--ef_construction", ef_construction_, "e...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ef_construction_`

```
            ->transform(CLI::CheckedTransformer(encode_type_map, CLI::ignore_case));
        app_.add_option("--ef_construction", ef_construction_, "e...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `else`

```
            table_name_ = "sift_benchmark";
        } else if (dataset_ == "gist") {
            data_path_ = dataset_dir_ + "/benchmark/gist_1m/gist_...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import create_index_info;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `emplace_back`

```
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
        column_defs.emplace_back(col1_def.re...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `encode`

```
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `encode_type`

```
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `encode_type_`

```
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `encode_type_map`

```
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `endl`

```

    std::cout << ">>> Import Benchmark Start <<<" << std::endl;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `enum`

```

enum class BuildType : i8 {
    PLAIN,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `exist`

```
        if (!VirtualStore::Exists(base_path)) {
            std::cout << "File: " << base_path << " doesn't exist" << std::endl;
            break;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `extra_ddl_info`

```
import create_index_info;
import extra_ddl_info;
import knn_expr;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## F

### `Fail`

```
        if (!query_result.IsOk()) {
            std::cout << "Fail to create index." << profiler.ElapsedToString() << std::endl;
            profiler....
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `File`

```
        if (!VirtualStore::Exists(base_path)) {
            std::cout << "File: " << base_path << " doesn't exist" << std::endl;
            break;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Flush`

```
        std::cout << "Create Index cost: " << profiler.ElapsedToString() << std::endl;
        query_result = infinity->Flush();
        profiler.End(...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `false`

```
        app_.add_option("--build_type", build_type_, "build type")
            ->required(false)
            ->transform(CLI::CheckedTransformer(build...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `from`

```
        }
        std::cout << "Import from: " << base_path << std::endl;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `fvecs`

```
        if (dataset_ == "sift") {
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchm...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## G

### `GetDatabase`

```

        //        auto [ data_base, status1 ] = infinity->GetDatabase(db_name);
        CreateTableOptions create_tb_options;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `GetTable`

```

        //        auto [ table, status2 ] = data_base->GetTable(table_name);

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `gist`

```
            table_name_ = "sift_benchmark";
        } else if (dataset_ == "gist") {
            data_path_ = dataset_dir_ + "/benchmark/gist_1m/gist_...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `gist_1m`

```
        } else if (dataset_ == "gist") {
            data_path_ = dataset_dir_ + "/benchmark/gist_1m/gist_base.fvecs";
            table_name_ = "gist...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `gist_base`

```
        } else if (dataset_ == "gist") {
            data_path_ = dataset_dir_ + "/benchmark/gist_1m/gist_base.fvecs";
            table_name_ = "gist...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `gist_benchmark`

```
            data_path_ = dataset_dir_ + "/benchmark/gist_1m/gist_base.fvecs";
            table_name_ = "gist_benchmark";
        } else if (dataset_ ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## H

### `hnsw`

```

    // hnsw benchmark
    do {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `hnsw_index`

```
        std::string db_name = "default_db";
        std::string index_name = "hnsw_index";

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## I

### `Import`

```

    std::cout << ">>> Import Benchmark Start <<<" << std::endl;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ImportOptions`

```

        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Index`

```

        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `IndexInfo`

```

        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `IndexType`

```
        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
        index_info->column_name_ = col1_name;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Infinity`

```

    Infinity::LocalInit(args.infinity_dir_, args.config_path_);

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `InitParameter`

```
        {
            auto index_param_list = new std::vector<InitParameter *>();
            index_param_list->emplace_back(new InitParameter("m", st...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Invalid`

```
        } else {
            UnrecoverableError("Invalid dataset");
        }
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `IsOk`

```

        if (!query_result.IsOk()) {
            std::cout << "Fail to create index." << profiler.ElapsedToString() << std::endl;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ignore_case`

```
            ->required(false)
            ->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
        app_.add_option("--encode_ty...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `import`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `import_options`

```

        ImportOptions import_options;
        import_options.copy_file_type_ = CopyFileType::kFVECS;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index`

```
import embedding_info;
import create_index_info;
import extra_ddl_info;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index_comment`

```

        std::string index_comment = "";
        query_result = infinity->CreateIndex(db_name, table_name, index_name, index_comment, index_info, Crea...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index_info`

```
import embedding_info;
import create_index_info;
import extra_ddl_info;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index_name`

```
        std::string db_name = "default_db";
        std::string index_name = "hnsw_index";

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index_name_`

```
            AlterIndexOptions options;
            options.index_name_ = index_name;
            if (args.encode_type_ == EncodeType::CompressToLVQ) {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index_param_list`

```
        {
            auto index_param_list = new std::vector<InitParameter *>();
            index_param_list->emplace_back(new InitParameter("m", st...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index_param_list_`

```
            }
            index_info->index_param_list_ = index_param_list;
        }
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `index_type_`

```
        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
        index_info->column_name_ = col1_name;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `infinity`

```
import std.compat;
import infinity_core;
import compilation_config;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `infinity_core`

```
import std.compat;
import infinity_core;
import compilation_config;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `infinity_dir`

```
        app_.add_option("--dataset_dir", dataset_dir_, "dataset dir")->required();
        app_.add_option("--infinity_dir", infinity_dir_, "infinity ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `infinity_dir_`

```
        app_.add_option("--dataset_dir", dataset_dir_, "dataset dir")->required();
        app_.add_option("--infinity_dir", infinity_dir_, "infinity ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `init`

```
import std.compat;
import infinity_core;
import compilation_config;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `int`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `internal_types`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `invalid`

```
public:
    std::string dataset_ = "invalid";
    BuildType build_type_ = BuildType::PLAIN;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `item`

```
    std::cout << ">>> Knn Import Benchmark End <<<" << std::endl;
    for (const auto &item : results) {
        std::cout << item << std::endl;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Knn`

```

    std::cout << ">>> Knn Import Benchmark End <<<" << std::endl;
    for (const auto &item : results) {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `knn_expr`

```
import extra_ddl_info;
import knn_expr;
import column_def;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `knn_import_benchmark`

```
public:
    BenchmarkArgs() : app_("knn_import_benchmark") {
        app_.add_option("--dataset", dataset_, "dataset")->required();
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `LSG`

```
    PLAIN,
    LSG,
};
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `LVQ`

```
    PLAIN,
    LVQ,
    CompressToLVQ,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `LocalConnect`

```

        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        CreateDatabaseOptions create_db_options;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `LocalInit`

```

    Infinity::LocalInit(args.infinity_dir_, args.config_path_);

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `LocalUnInit`

```
    }
    Infinity::LocalUnInit();
}
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `LogicalType`

```
        if (args.dataset_ == "sift") {
            col1_type = std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Emb...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import embedding_info;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `lsg`

```
    {"plain", BuildType::PLAIN},
    {"lsg", BuildType::LSG},
};
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `lvq`

```
    {"plain", EncodeType::PLAIN},
    {"lvq", EncodeType::LVQ},
    {"compress_to_lvq", EncodeType::CompressToLVQ},
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## M

### `main`

```

int main(int argc, char *argv[]) {
    BenchmarkArgs args;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `make_shared`

```
        if (args.dataset_ == "sift") {
            col1_type = std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(Emb...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `make_unique`

```
        std::string col1_name = "col1";
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
    ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `map`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `metric`

```
            index_param_list->emplace_back(new InitParameter("ef_construction", std::to_string(args.ef_construction_)));
            index_param_list-...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `move`

```
        create_db_options.conflict_type_ = ConflictType::kIgnore;
        auto r1 = infinity->CreateDatabase(db_name, std::move(create_db_options), ""...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `msmarco`

```
            table_name_ = "gist_benchmark";
        } else if (dataset_ == "msmarco") {
            data_path_ = dataset_dir_ + "/benchmark/msmarco_1m...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `msmarco_1m`

```
        } else if (dataset_ == "msmarco") {
            data_path_ = dataset_dir_ + "/benchmark/msmarco_1m/msmarco_base.fvecs";
            table_name...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `msmarco_base`

```
        } else if (dataset_ == "msmarco") {
            data_path_ = dataset_dir_ + "/benchmark/msmarco_1m/msmarco_base.fvecs";
            table_name...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `msmarco_benchmark`

```
            data_path_ = dataset_dir_ + "/benchmark/msmarco_1m/msmarco_base.fvecs";
            table_name_ = "msmarco_benchmark";
        } else {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `new`

```

        auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kHnsw;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `nullptr`

```
        // init column defs
        std::shared_ptr<DataType> col1_type = nullptr;
        std::string base_path = args.data_path_;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `opt_params_`

```
            if (args.encode_type_ == EncodeType::CompressToLVQ) {
                options.opt_params_.emplace_back(new InitParameter("compress_to_lvq"...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `options`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        CreateDatabaseOptions create_db_options;
        create_db_options.conf...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## P

### `PLAIN`

```
enum class BuildType : i8 {
    PLAIN,
    LSG,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Parse`

```

    void Parse(int argc, char *argv[]) {
        try {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `ParseError`

```
            app_.parse(argc, argv);
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `parse`

```
        try {
            app_.parse(argc, argv);
        } catch (const CLI::ParseError &e) {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `path`

```
        app_.add_option("--infinity_dir", infinity_dir_, "infinity dir")->required(false);
        app_.add_option("--config_path", config_path_, "con...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `plain`

```
const std::map<std::string, BuildType> BenchmarkArgs::build_type_map = {
    {"plain", BuildType::PLAIN},
    {"lsg", BuildType::LSG},
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `private`

```

private:
    CLI::App app_;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `profiler`

```

        infinity::BaseProfiler profiler;
        profiler.Begin();
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `public`

```
struct BenchmarkArgs {
public:
    const static std::map<std::string, BuildType> build_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## Q

### `QueryResult`

```
        profiler.Begin();
        QueryResult query_result = infinity->Import(db_name, table_name, base_path, import_options);
        std::cout << "I...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `query_result`

```
        profiler.Begin();
        QueryResult query_result = infinity->Import(db_name, table_name, base_path, import_options);
        std::cout << "I...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## R

### `release`

```
        auto col1_def = std::make_unique<ColumnDef>(0, col1_type, col1_name, std::set<ConstraintType>());
        column_defs.emplace_back(col1_def.re...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `results`

```

    std::vector<std::string> results;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `Start`

```

    std::cout << ">>> Import Benchmark Start <<<" << std::endl;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `set`

```
    BenchmarkArgs() : app_("knn_import_benchmark") {
        app_.add_option("--dataset", dataset_, "dataset")->required();
        app_.add_option("-...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `shared_ptr`

```
        // init column defs
        std::shared_ptr<DataType> col1_type = nullptr;
        std::string base_path = args.data_path_;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `sift`

```

        if (dataset_ == "sift") {
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `sift_1m`

```
        if (dataset_ == "sift") {
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchm...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `sift_base`

```
        if (dataset_ == "sift") {
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchm...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `sift_benchmark`

```
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchmark";
        } else if (dataset_ ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `size_t`

```
    EncodeType encode_type_ = EncodeType::LVQ;
    size_t ef_construction_ = 200;
    size_t M_ = 16;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
import data_type;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `static`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `status1`

```

        //        auto [ data_base, status1 ] = infinity->GetDatabase(db_name);
        CreateTableOptions create_tb_options;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `status2`

```

        //        auto [ table, status2 ] = data_base->GetTable(table_name);

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `std`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `string`

```
public:
    const static std::map<std::string, BuildType> build_type_map;
    const static std::map<std::string, EncodeType> encode_type_map;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `struct`

```

struct BenchmarkArgs {
public:
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## T

### `TableConstraint`

```
        create_tb_options.conflict_type_ = ConflictType::kIgnore;
        auto r2 = infinity->CreateTable(db_name, table_name, std::move(column_defs),...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `table`

```
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchmark";
        } else if (dataset_ ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `table_name`

```
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchmark";
        } else if (dataset_ ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `table_name_`

```
            data_path_ = dataset_dir_ + "/benchmark/sift_1m/sift_base.fvecs";
            table_name_ = "sift_benchmark";
        } else if (dataset_ ...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `test_data_path`

```

    std::string dataset_dir_ = std::string(test_data_path());
    std::string infinity_dir_ = "/var/infinity";
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `to_string`

```
            auto index_param_list = new std::vector<InitParameter *>();
            index_param_list->emplace_back(new InitParameter("m", std::to_stri...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `transform`

```
            ->required(false)
            ->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
        app_.add_option("--encode_ty...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `try`

```
    void Parse(int argc, char *argv[]) {
        try {
            app_.parse(argc, argv);
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `type`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `UnrecoverableError`

```
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
        }
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `VirtualStore`

```

        if (!VirtualStore::Exists(base_path)) {
            std::cout << "File: " << base_path << " doesn't exist" << std::endl;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `var`

```
    std::string dataset_dir_ = std::string(test_data_path());
    std::string infinity_dir_ = "/var/infinity";
    std::string config_path_;
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `vector`

```

    std::vector<std::string> results;

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `void`

```

    void Parse(int argc, char *argv[]) {
        try {
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `what`

```
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
        }
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `while`

```
        std::cout << "Flush data cost: " << profiler.ElapsedToString() << std::endl;
    } while (false);

```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_import_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
