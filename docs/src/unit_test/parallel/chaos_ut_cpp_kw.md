# Keywords Index: chaos_ut.cpp

**Source:** `src/unit_test/parallel/chaos_ut.cpp`
**Total Keywords:** 329

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    auto *search_expr = new SearchExpr();
    auto *exprs = new std::vector<ParsedE...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class ParallelTest : public BaseTestParamStr {};

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `base_size`

```

    int base_size = std::min((int)texts.size(), (int)vectors.size());
    int repeat_times = kDataSize / base_size;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :new_txn_manager;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `body`

```
    int index_;
    std::string body_;
    std::vector<double> others_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `body_`

```
    int index_;
    std::string body_;
    std::vector<double> others_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `body_expr`

```

        auto body_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
        body_expr->str_value_ = const_cast<char *>(row.body_.c_str());
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `body_index`

```
        index_info->index_param_list_ = new std::vector<InitParameter *>();
        auto result = infinity->CreateIndex(db_name, table_name, "body_ind...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `body_type`

```
    auto index_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto body_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `break`

```
                Delete(db_name, table_name);
                break;
            case 1:
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Cannot`

```
    if (!fin) {
        LOG_ERROR(fmt::format("Cannot open text data: {}", filepath));
    }
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ChaosTestExecution`

```

void ChaosTestExecution(const std::string &db_name, const std::string &table_name) {
    auto start_time = std::chrono::steady_clock::now();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ColumnDef`

```
    create_tb_options.conflict_type_ = ConflictType::kError;
    std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ColumnExpr`

```

    ColumnExpr *column_expr = new ColumnExpr();
    column_expr->names_.emplace_back("other_vector");
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ConflictType`

```
    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kError;
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ConstantExpr`

```

        auto index_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        index_expr->integer_value_ = row.index_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ConstraintType`

```

    column_defs.push_back(new ColumnDef(0, index_type, "index", std::set<ConstraintType>{}));
    column_defs.push_back(new ColumnDef(1, body_type, "...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `CreateIndex`

```
        index_info->index_param_list_ = new std::vector<InitParameter *>();
        auto result = infinity->CreateIndex(db_name, table_name, "body_ind...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `CreateIndexOptions`

```
        index_info->index_param_list_ = new std::vector<InitParameter *>();
        auto result = infinity->CreateIndex(db_name, table_name, "body_ind...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `CreateTable`

```

    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kError;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `CreateTableOptions`

```

    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kError;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `c_str`

```
        auto body_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
        body_expr->str_value_ = const_cast<char *>(row.body_.c_str());
...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `case`

```
        switch (rand_op) {
            case 0:
                Delete(db_name, table_name);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `chaos`

```

module infinity_core:ut.chaos;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `chaos_test`

```
    auto db_name = "default_db";
    auto table_name = "chaos_test";

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `char`

```
        auto body_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
        body_expr->str_value_ = const_cast<char *>(row.body_.c_str());
...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `chemical`

```
    match_expr->fields_ = "body^5";
    match_expr->matching_text_ = "harmful chemical";
    exprs->push_back(match_expr);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `chrono`

```
void ChaosTestExecution(const std::string &db_name, const std::string &table_name) {
    auto start_time = std::chrono::steady_clock::now();
    while...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `class`

```

class ParallelTest : public BaseTestParamStr {};

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `close`

```
    }
    fin.close();

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `column_def`

```
import create_index_info;
import column_def;
import data_type;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `column_defs`

```
    create_tb_options.conflict_type_ = ConflictType::kError;
    std::vector<ColumnDef *> column_defs;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `column_expr`

```
import constant_expr;
import column_expr;
import insert_row_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `column_expr_`

```
    column_expr->names_.emplace_back("other_vector");
    knn_expr->column_expr_ = column_expr;
    std::vector<ParsedExpr *> *exprs = new std::vector...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `column_name`

```
    UpdateExpr *update_expr1 = new UpdateExpr();
    update_expr1->column_name = "index";
    update_expr1->value = value1;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `column_name_`

```
        index_info->index_type_ = IndexType::kFullText;
        index_info->column_name_ = "body";
        index_info->index_param_list_ = new std::ve...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `columns`

```

    auto *output_columns = new std::vector<ParsedExpr *>();

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `columns_`

```
        auto insert_row = std::make_unique<InsertRowExpr>();
        insert_row->columns_ = {"index", "body", "other_vector"};

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `compilation_config`

```
import parsed_expr;
import compilation_config;
import internal_types;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `conflict_type_`

```
    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kError;
    std::vector<ColumnDef *> column_defs;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;
import column_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `const_cast`

```
        auto body_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
        body_expr->str_value_ = const_cast<char *>(row.body_.c_str());
...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;
import column_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `constexpr`

```

constexpr size_t kDataSize = 100000;
constexpr size_t kRunningTime = 30;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `create`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `create_index_info`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `create_tb_options`

```

    CreateTableOptions create_tb_options;
    create_tb_options.conflict_type_ = ConflictType::kError;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `csv`

```

    std::string fulltext_file_path = std::string(test_data_path()) + "/csv/enwiki_99.csv";
    auto data = DataPreprocessing(fulltext_file_path);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## D

### `DISABLED_SLOW_ChaosTest`

```

TEST_P(ParallelTest, DISABLED_SLOW_ChaosTest) {
    auto db_name = "default_db";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `DataPreprocessing`

```

std::vector<DataRow> DataPreprocessing(const std::string &filepath) {
    std::vector<std::string> texts;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `DataRow`

```

struct DataRow {
    int index_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `DataType`

```
    knn_expr->opt_params_ = new std::vector<InitParameter *>();
    knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
    auto embedding...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Delete`

```

void Delete(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `DropTable`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        DropTableOptions drop_tb_options;
        drop_tb_options.conflict_type...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `DropTableOptions`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        DropTableOptions drop_tb_options;
        drop_tb_options.conflict_type...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `data`

```
import column_def;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `data_rows`

```

    std::vector<DataRow> data_rows;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `data_size`

```
constexpr size_t kNumThread = 4;
constexpr size_t data_size = 100000;
constexpr size_t insert_delete_size = 100;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `db_name`

```

void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `default`

```
                break;
            default:
                FullTextSearch(db_name, table_name);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `default_db`

```
TEST_P(ParallelTest, DISABLED_SLOW_ChaosTest) {
    auto db_name = "default_db";
    auto table_name = "chaos_test";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `dimension_`

```
    auto knn_expr = new KnnExpr();
    knn_expr->dimension_ = 4;
    knn_expr->distance_type_ = KnnDistanceType::kL2;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `distance_type_`

```
    knn_expr->dimension_ = 4;
    knn_expr->distance_type_ = KnnDistanceType::kL2;
    knn_expr->topn_ = 3;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `double`

```
    std::string body_;
    std::vector<double> others_;
};
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `double_array_`

```
        auto vector_expr = std::make_unique<ConstantExpr>(LiteralType::kDoubleArray);
        vector_expr->double_array_ = row.others_;
        insert...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `drop`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        DropTableOptions drop_tb_options;
        drop_tb_options.conflict_type...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `drop_tb_options`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        DropTableOptions drop_tb_options;
        drop_tb_options.conflict_type...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    knn_expr->opt_params_ = new std::vector<InitParameter *>();
    knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
    auto embedding...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `EmbeddingInfo`

```

    auto embedding_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 4);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ExprParser`

```
    auto expr_parsed_result = std::make_unique<ExpressionParserResult>();
    ExprParser expr_parser;
    expr_parser.Parse(filter, expr_parsed_result...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ExpressionParserResult`

```

    auto expr_parsed_result = std::make_unique<ExpressionParserResult>();
    ExprParser expr_parser;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ef_construction`

```
        index_param_list->emplace_back(new InitParameter("m", "16"));
        index_param_list->emplace_back(new InitParameter("ef_construction", "50"...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `else`

```
        result = infinity->Flush();
    } else {
        LOG_ERROR(fmt::format("Insert failed: {}", result.ToString()));
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `embedding_data_ptr`

```
    knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
    auto embedding_data_ptr = new float[4];
    knn_expr->embedding_data_ptr_ = em...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `embedding_data_ptr_`

```
    auto embedding_data_ptr = new float[4];
    knn_expr->embedding_data_ptr_ = embedding_data_ptr;
    std::unique_ptr<float[]> queries_ptr(new float...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `embedding_data_type_`

```
    knn_expr->opt_params_ = new std::vector<InitParameter *>();
    knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
    auto embedding...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `embedding_info`

```
import insert_row_expr;
import embedding_info;
import compilation_config;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `emplace_back`

```

    output_columns->emplace_back(select_rowid_expr);
    output_columns->emplace_back(select_score_expr);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `enwiki_99`

```

    std::string fulltext_file_path = std::string(test_data_path()) + "/csv/enwiki_99.csv";
    auto data = DataPreprocessing(fulltext_file_path);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `expr_parsed_result`

```

    auto expr_parsed_result = std::make_unique<ExpressionParserResult>();
    ExprParser expr_parser;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `expr_parser`

```
import expression_parser_result;
import expr_parser;
import update_statement;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `expression`

```
import global_resource_usage;
import expression_parser_result;
import expr_parser;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `expression_parser_result`

```
import global_resource_usage;
import expression_parser_result;
import expr_parser;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `exprs`

```
    auto *search_expr = new SearchExpr();
    auto *exprs = new std::vector<ParsedExpr *>();
    auto *match_expr = new MatchExpr();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `exprs_ptr_`

```

    if (expr_parsed_result->IsError() || expr_parsed_result->exprs_ptr_->size() != 1) {
        LOG_ERROR(fmt::format("Invalid filter expression: {}"...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;
import statement_common;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## F

### `Fail`

```
        } else {
            LOG_ERROR(fmt::format("Fail to create table {}", result.ToString()));
            return;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Flush`

```
    if (result.IsOk()) {
        result = infinity->Flush();
    } else {
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `FullTextSearch`

```

void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `FunctionExpr`

```

    auto *select_rowid_expr = new FunctionExpr();
    select_rowid_expr->func_name_ = "row_id";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `failed`

```
    if (!result.IsOk()) {
        LOG_ERROR(fmt::format("Search failed: {}", result.ToString()));
        return;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `false`

```
    auto result =
        infinity->Search(db_name, table_name, search_expr, nullptr, nullptr, nullptr, output_columns, nullptr, nullptr, nullptr, nul...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `fields_`

```

    match_expr->fields_ = "body^5";
    match_expr->matching_text_ = "harmful chemical";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `filepath`

```

std::vector<DataRow> DataPreprocessing(const std::string &filepath) {
    std::vector<std::string> texts;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `filter`

```

    std::string filter = fmt::format("index >= {} and index < {}", pos, pos + insert_delete_size);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `fin`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `float`

```
    knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
    auto embedding_data_ptr = new float[4];
    knn_expr->embedding_data_ptr_ = em...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `fmt`

```
    if (!fin) {
        LOG_ERROR(fmt::format("Cannot open text data: {}", filepath));
    }
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `format`

```
    if (!fin) {
        LOG_ERROR(fmt::format("Cannot open text data: {}", filepath));
    }
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `fulltext_file_path`

```

    std::string fulltext_file_path = std::string(test_data_path()) + "/csv/enwiki_99.csv";
    auto data = DataPreprocessing(fulltext_file_path);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `func_name_`

```
    auto *select_rowid_expr = new FunctionExpr();
    select_rowid_expr->func_name_ = "row_id";

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `function_expr`

```
import match_expr;
import function_expr;
import parsed_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## G

### `gen`

```
size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<size_t> ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `get`

```
    std::string line;
    while (std::getline(fin, line)) {
        std::istringstream ss(line);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `getline`

```
    std::string line;
    while (std::getline(fin, line)) {
        std::istringstream ss(line);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `global_resource_usage`

```
import compilation_config;
import global_resource_usage;
import expression_parser_result;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## H

### `harmful`

```
    match_expr->fields_ = "body^5";
    match_expr->matching_text_ = "harmful chemical";
    exprs->push_back(match_expr);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `high`

```

size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         ParallelTest,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `IndexInfo`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        const auto index_info = new IndexInfo();
        index_info->index_type...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `IndexType`

```
        const auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kFullText;
        index_info->column_name_ = "body";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Infinity`

```
void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
  ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `InitParameter`

```
    knn_expr->topn_ = 3;
    knn_expr->opt_params_ = new std::vector<InitParameter *>();
    knn_expr->embedding_data_type_ = EmbeddingDataType::kElem...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Insert`

```

void Insert(const std::string &db_name, const std::string &table_name, std::vector<DataRow> data) {
    std::shared_ptr<Infinity> infinity = Infinity...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `InsertRowExpr`

```

    auto insert_rows = new std::vector<InsertRowExpr *>();
    insert_rows->reserve(insert_delete_size);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Invalid`

```
    if (expr_parsed_result->IsError() || expr_parsed_result->exprs_ptr_->size() != 1) {
        LOG_ERROR(fmt::format("Invalid filter expression: {}",...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `IsError`

```

    if (expr_parsed_result->IsError() || expr_parsed_result->exprs_ptr_->size() != 1) {
        LOG_ERROR(fmt::format("Invalid filter expression: {}"...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `IsOk`

```
        infinity->Search(db_name, table_name, search_expr, nullptr, nullptr, nullptr, output_columns, nullptr, nullptr, nullptr, nullptr, false);
    ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ifstream`

```
    std::vector<std::string> texts;
    std::ifstream fin(filepath);
    if (!fin) {
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :new_txn_manager;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_counter`

```
    data_rows.reserve(kDataSize);
    int index_counter = 0;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_expr`

```

        auto index_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        index_expr->integer_value_ = row.index_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_info`

```
import logical_type;
import create_index_info;
import column_def;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_param_list`

```
        index_info->column_name_ = "body";
        index_info->index_param_list_ = new std::vector<InitParameter *>();
        auto result = infinity-...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_param_list_`

```
        index_info->column_name_ = "body";
        index_info->index_param_list_ = new std::vector<InitParameter *>();
        auto result = infinity-...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_type`

```

    auto index_type = std::make_shared<DataType>(LogicalType::kInteger);
    auto body_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `index_type_`

```
        const auto index_info = new IndexInfo();
        index_info->index_type_ = IndexType::kFullText;
        index_info->column_name_ = "body";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.chaos;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `infinity_context`

```
import :status;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.chaos;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `insert_delete_size`

```
constexpr size_t data_size = 100000;
constexpr size_t insert_delete_size = 100;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `insert_row`

```
import column_expr;
import insert_row_expr;
import embedding_info;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `insert_row_expr`

```
import column_expr;
import insert_row_expr;
import embedding_info;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `insert_rows`

```

    auto insert_rows = new std::vector<InsertRowExpr *>();
    insert_rows->reserve(insert_delete_size);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `int`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `integer_value_`

```
        auto index_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        index_expr->integer_value_ = row.index_;
        insert_row->...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `internal_types`

```
import compilation_config;
import internal_types;
import logical_type;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `istringstream`

```
    while (std::getline(fin, line)) {
        std::istringstream ss(line);
        std::string tmp;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## J

### `join`

```
    for (auto &t : threads) {
        if (t.joinable()) {
            t.join();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `joinable`

```
    for (auto &t : threads) {
        if (t.joinable()) {
            t.join();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `KnnDistanceType`

```
    knn_expr->dimension_ = 4;
    knn_expr->distance_type_ = KnnDistanceType::kL2;
    knn_expr->topn_ = 3;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `KnnExpr`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    auto knn_expr = new KnnExpr();
    knn_expr->dimension_ = 4;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `knn_expr`

```
import update_statement;
import knn_expr;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `LOG_ERROR`

```
    if (!fin) {
        LOG_ERROR(fmt::format("Cannot open text data: {}", filepath));
    }
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `LiteralType`

```

        auto index_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        index_expr->integer_value_ = row.index_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `LocalConnect`

```
void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
  ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `LocalDisconnect`

```
    }
    infinity->LocalDisconnect();
}
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `LogicalType`

```

    auto vector_type = std::make_shared<DataType>(LogicalType::kEmbedding, embedding_info);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `line`

```
    }
    std::string line;
    while (std::getline(fin, line)) {
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `logger`

```
import :query_options;
import :logger;
import :profiler;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import create_index_info;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `low`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## M

### `MatchExpr`

```
    auto *exprs = new std::vector<ParsedExpr *>();
    auto *match_expr = new MatchExpr();

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `make_shared`

```

    auto embedding_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 4);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `make_unique`

```
        const auto &row = data[pos + i];
        auto insert_row = std::make_unique<InsertRowExpr>();
        insert_row->columns_ = {"index", "body",...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `match_expr`

```
import search_expr;
import match_expr;
import function_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `matching_text_`

```
    match_expr->fields_ = "body^5";
    match_expr->matching_text_ = "harmful chemical";
    exprs->push_back(match_expr);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `max_start`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    size_t max_start = data.size() > insert_delete_size ? data.size() - insert_dele...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `memmove`

```
    auto src_ptr = queries_ptr.get();
    memmove(knn_expr->embedding_data_ptr_, src_ptr, 4 * sizeof(float));

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `metric`

```
        index_param_list->emplace_back(new InitParameter("ef_construction", "50"));
        index_param_list->emplace_back(new InitParameter("metric",...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `min`

```

    int base_size = std::min((int)texts.size(), (int)vectors.size());
    int repeat_times = kDataSize / base_size;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `move`

```
    auto src_ptr = queries_ptr.get();
    memmove(knn_expr->embedding_data_ptr_, src_ptr, 4 * sizeof(float));

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `mt19937`

```
size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<size_t> ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         ParallelTest,
                         ::testing::Values(ParallelTest::NEW_CONFIG_PATH, ParallelTest::NEW_VFS_OFF_CONFIG_PATH...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         ParallelTest,
                         ::testing::Values(ParallelTest::NEW_CONFIG_PATH, ParallelTest::NEW_VFS_OFF_CONFIG_PATH...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `names_`

```
    ColumnExpr *column_expr = new ColumnExpr();
    column_expr->names_.emplace_back("other_vector");
    knn_expr->column_expr_ = column_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `new`

```
import :ut.base_test;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `new_txn`

```
import :ut.base_test;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `new_txn_manager`

```
import :ut.base_test;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `now`

```
void ChaosTestExecution(const std::string &db_name, const std::string &table_name) {
    auto start_time = std::chrono::steady_clock::now();
    while...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `nullptr`

```
    auto result =
        infinity->Search(db_name, table_name, search_expr, nullptr, nullptr, nullptr, output_columns, nullptr, nullptr, nullptr, nul...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `open`

```
    if (!fin) {
        LOG_ERROR(fmt::format("Cannot open text data: {}", filepath));
    }
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `opt_params_`

```
    knn_expr->topn_ = 3;
    knn_expr->opt_params_ = new std::vector<InitParameter *>();
    knn_expr->embedding_data_type_ = EmbeddingDataType::kElem...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `other_index`

```
        index_info->index_param_list_ = index_param_list;
        auto result = infinity->CreateIndex(db_name, table_name, "other_index", "", index_in...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `other_vector`

```
    ColumnExpr *column_expr = new ColumnExpr();
    column_expr->names_.emplace_back("other_vector");
    knn_expr->column_expr_ = column_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `others_`

```
    std::string body_;
    std::vector<double> others_;
};
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `output_columns`

```

    auto *output_columns = new std::vector<ParsedExpr *>();

```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## P

### `ParallelTest`

```

class ParallelTest : public BaseTestParamStr {};

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Parse`

```
    auto *search_expr = new SearchExpr();
    auto *exprs = new std::vector<ParsedExpr *>();
    auto *match_expr = new MatchExpr();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ParsedExpr`

```
    auto *search_expr = new SearchExpr();
    auto *exprs = new std::vector<ParsedExpr *>();
    auto *match_expr = new MatchExpr();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `parsed_expr`

```
import function_expr;
import parsed_expr;
import compilation_config;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `pos`

```
    size_t max_start = data.size() > insert_delete_size ? data.size() - insert_delete_size : 0;
    size_t pos = RandInt(0, max_start);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `profiler`

```
import :logger;
import :profiler;
import :virtual_store;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `public`

```

class ParallelTest : public BaseTestParamStr {};

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `push_back`

```
        if (std::getline(ss, tmp, '\t')) {
            texts.push_back(tmp);
        }
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## Q

### `queries_ptr`

```
    knn_expr->embedding_data_ptr_ = embedding_data_ptr;
    std::unique_ptr<float[]> queries_ptr(new float[4]);
    auto src_ptr = queries_ptr.get();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `query_options`

```
import :infinity;
import :query_options;
import :logger;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `query_result`

```
import :virtual_store;
import :query_result;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## R

### `RandInt`

```

size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `RunChaosTestInParallel`

```

void RunChaosTestInParallel(const std::string &db_name, const std::string &table_name) {
    std::vector<std::thread> threads;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `rand_op`

```
    while (std::chrono::steady_clock::now() - start_time < std::chrono::seconds(kRunningTime)) {
        int rand_op = RandInt(0, 3);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `random_device`

```
size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<size_t> ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `release`

```

        insert_rows->emplace_back(insert_row.release());
    }
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `repeat_times`

```
    int base_size = std::min((int)texts.size(), (int)vectors.size());
    int repeat_times = kDataSize / base_size;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `result`

```
import :virtual_store;
import :query_result;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `return`

```
    std::uniform_int_distribution<size_t> dist(low, high);
    return dist(gen);
}
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `row`

```
import column_expr;
import insert_row_expr;
import embedding_info;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `row_id`

```
    auto *select_rowid_expr = new FunctionExpr();
    select_rowid_expr->func_name_ = "row_id";

```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## S

### `Search`

```

void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `SearchExpr`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    auto *search_expr = new SearchExpr();
    auto *exprs = new std::vector<ParsedE...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `SetExprs`

```
    exprs->push_back(match_expr);
    search_expr->SetExprs(exprs);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `score`

```

    auto *select_score_expr = new FunctionExpr();
    select_score_expr->func_name_ = "score";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `search_expr`

```

import search_expr;
import match_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `seconds`

```
    auto start_time = std::chrono::steady_clock::now();
    while (std::chrono::steady_clock::now() - start_time < std::chrono::seconds(kRunningTime))...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `select_rowid_expr`

```

    auto *select_rowid_expr = new FunctionExpr();
    select_rowid_expr->func_name_ = "row_id";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `select_score_expr`

```

    auto *select_score_expr = new FunctionExpr();
    select_score_expr->func_name_ = "score";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `set`

```

    column_defs.push_back(new ColumnDef(0, index_type, "index", std::set<ConstraintType>{}));
    column_defs.push_back(new ColumnDef(1, body_type, "...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `shared_ptr`

```
void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
  ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `size`

```

constexpr size_t kDataSize = 100000;
constexpr size_t kRunningTime = 30;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `size_t`

```

constexpr size_t kDataSize = 100000;
constexpr size_t kRunningTime = 30;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `sizeof`

```
    auto src_ptr = queries_ptr.get();
    memmove(knn_expr->embedding_data_ptr_, src_ptr, 4 * sizeof(float));

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `src_ptr`

```
    std::unique_ptr<float[]> queries_ptr(new float[4]);
    auto src_ptr = queries_ptr.get();
    memmove(knn_expr->embedding_data_ptr_, src_ptr, 4 * ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `start_time`

```
void ChaosTestExecution(const std::string &db_name, const std::string &table_name) {
    auto start_time = std::chrono::steady_clock::now();
    while...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `statement_common`

```
import extra_ddl_info;
import statement_common;
import constant_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `static`

```
size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<size_t> ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `status`

```
import :new_txn;
import :status;
import :infinity_context;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `std`

```
    int index_;
    std::string body_;
    std::vector<double> others_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `steady_clock`

```
void ChaosTestExecution(const std::string &db_name, const std::string &table_name) {
    auto start_time = std::chrono::steady_clock::now();
    while...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `str_value_`

```
        auto body_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
        body_expr->str_value_ = const_cast<char *>(row.body_.c_str());
...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `strdup`

```
    auto *value2 = new ConstantExpr(LiteralType::kString);
    value2->str_value_ = strdup("infinity");
    UpdateExpr *update_expr2 = new UpdateExpr(...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `string`

```
    int index_;
    std::string body_;
    std::vector<double> others_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `struct`

```

struct DataRow {
    int index_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `switch`

```

        switch (rand_op) {
            case 0:
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(ParallelTest, DISABLED_SLOW_ChaosTest) {
    auto db_name = "default_db";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `TableConstraint`

```
        std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
        auto result = infinity->CreateTable(db_name, table_name, column_defs, s...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         ParallelTest,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `ToString`

```
    if (!result.IsOk()) {
        LOG_ERROR(fmt::format("Search failed: {}", result.ToString()));
        return;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `table`

```

void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `table_name`

```

void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `test_data_path`

```

    std::string fulltext_file_path = std::string(test_data_path()) + "/csv/enwiki_99.csv";
    auto data = DataPreprocessing(fulltext_file_path);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `testing`

```
                         ParallelTest,
                         ::testing::Values(ParallelTest::NEW_CONFIG_PATH, ParallelTest::NEW_VFS_OFF_CONFIG_PATH...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `text`

```
import :status;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `texts`

```
std::vector<DataRow> DataPreprocessing(const std::string &filepath) {
    std::vector<std::string> texts;
    std::ifstream fin(filepath);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `thread`

```
size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<size_t> ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `thread_local`

```
size_t RandInt(size_t low, size_t high) {
    static thread_local std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<size_t> ...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `threads`

```
void RunChaosTestInParallel(const std::string &db_name, const std::string &table_name) {
    std::vector<std::thread> threads;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `tmp`

```
        std::istringstream ss(line);
        std::string tmp;
        std::getline(ss, tmp, '\t');
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `topn_`

```
    knn_expr->distance_type_ = KnnDistanceType::kL2;
    knn_expr->topn_ = 3;
    knn_expr->opt_params_ = new std::vector<InitParameter *>();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Update`

```

void Update(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `UpdateExpr`

```

    std::vector<UpdateExpr *> *values = new std::vector<UpdateExpr *>();

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `uniform_int_distribution`

```
    static thread_local std::mt19937 gen(std::random_device{}());
    std::uniform_int_distribution<size_t> dist(low, high);
    return dist(gen);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `unique_ptr`

```
    knn_expr->embedding_data_ptr_ = embedding_data_ptr;
    std::unique_ptr<float[]> queries_ptr(new float[4]);
    auto src_ptr = queries_ptr.get();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `update_expr1`

```
    value1->integer_value_ = pos;
    UpdateExpr *update_expr1 = new UpdateExpr();
    update_expr1->column_name = "index";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `update_expr2`

```
    value2->str_value_ = strdup("infinity");
    UpdateExpr *update_expr2 = new UpdateExpr();
    update_expr2->column_name = "body";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `update_expr3`

```
    value3->double_array_ = {0.0, 0.0, 0.0, 0.0};
    UpdateExpr *update_expr3 = new UpdateExpr();
    update_expr3->column_name = "other_vector";
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `update_statement`

```
import expr_parser;
import update_statement;
import knn_expr;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## V

### `Values`

```
                         ParallelTest,
                         ::testing::Values(ParallelTest::NEW_CONFIG_PATH, ParallelTest::NEW_VFS_OFF_CONFIG_PATH...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `VectorSearch`

```

void VectorSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `value`

```
        auto index_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
        index_expr->integer_value_ = row.index_;
        insert_row->...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `value1`

```

    auto *value1 = new ConstantExpr(LiteralType::kInteger);
    value1->integer_value_ = pos;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `value2`

```

    auto *value2 = new ConstantExpr(LiteralType::kString);
    value2->str_value_ = strdup("infinity");
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `value3`

```

    auto *value3 = new ConstantExpr(LiteralType::kDoubleArray);
    value3->double_array_ = {0.0, 0.0, 0.0, 0.0};
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `values`

```
        index_expr->integer_value_ = row.index_;
        insert_row->values_.emplace_back(std::move(index_expr));

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `values_`

```
        index_expr->integer_value_ = row.index_;
        insert_row->values_.emplace_back(std::move(index_expr));

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `vector`

```
    std::string body_;
    std::vector<double> others_;
};
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `vector_expr`

```

        auto vector_expr = std::make_unique<ConstantExpr>(LiteralType::kDoubleArray);
        vector_expr->double_array_ = row.others_;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `vector_type`

```

    auto vector_type = std::make_shared<DataType>(LogicalType::kEmbedding, embedding_info);

```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `vectors`

```

    std::vector<std::vector<double>> vectors = {{0.0, 0.0, 0.0, 0.0},
                                                {1.1, 1.1, 1.1, 1.1},
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `virtual_store`

```
import :profiler;
import :virtual_store;
import :query_result;
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `void`

```

void FullTextSearch(const std::string &db_name, const std::string &table_name) {
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `while`

```
    std::string line;
    while (std::getline(fin, line)) {
        std::istringstream ss(line);
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chaos_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chaos_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
