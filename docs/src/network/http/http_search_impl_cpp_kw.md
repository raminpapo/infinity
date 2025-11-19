# Keywords Index: http_search_impl.cpp

**Source:** `src/network/http/http_search_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Add`

```

    // Add target dimension as second argument
    auto target_dim_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Avoiding`

```

    // Avoiding DeferFN auto free the output expressions
    std::vector<ParsedExpr *> *res = output_columns;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `all`

```
                            case LogicalType::kTinyInt:
                            case LogicalType::kSmallInt:
                            case Logi...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `analyze`

```
            } else if (key == "explain_type") {
                if (std::string type = value.get<std::string>(); type == "analyze") {
                ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `approach`

```
    if (has_query_vector) {
        // Traditional query_vector approach
        const auto [dimension, embedding_ptr] = ParseVector(query_vector_json...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `argument`

```
    fde_function->func_name_ = "FDE";
    fde_function->arguments_ = new std::vector<ParsedExpr *>();

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `arguments_`

```
    fde_function->func_name_ = "FDE";
    fde_function->arguments_ = new std::vector<ParsedExpr *>();

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `array`

```
                }
                if (value.type() != simdjson::json_type::array) {
                    response["error_code"] = ErrorCode::kInvalidEx...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `asc`

```
            ToLower(value);
            if (value == "asc") {
                order_by_expr->type_ = OrderType::kAsc;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ast`

```
        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
            auto...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `auto`

```
            if (output_columns != nullptr) {
                for (auto &expr : *output_columns) {
                    delete expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `BFloat16T`

```
        case EmbeddingDataType::kElemBFloat16: {
            BFloat16T *embedding_data_ptr = new BFloat16T[dimension];
            DeferFn defer_free_...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Body`

```
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["error_msg"] = "HTTP Body isn't json object";
        }
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `BuildConstantExprFromJson`

```
            try {
                tensor_expr = BuildConstantExprFromJson(value.raw_json());
            } catch (std::exception &e) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `begin`

```
    static constexpr std::array<std::string, 3> possible_keys{"fusion_method", "topn", "params"};
    std::set<std::string> possible_keys_set(possible...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `bit`

```
                response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
                response["error_msg"] = "bit embeddings should have dim...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `bit_idx`

```
                u8 unit = 0;
                for (size_t bit_idx = 0; bit_idx < 8; bit_idx++) {
                    simdjson::padded_string sub_pad(js...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `block_id`

```
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < block_rows; ++block_id) {
   ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `block_rows`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `bool`

```
        std::unique_ptr<ParsedExpr> having{};
        bool total_hits_count_flag{};

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `boolean`

```
                            }
                        } else if (option_value.type() == simdjson::json_type::boolean) {
                            to...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `both`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = "Every single search expression should not con...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `break`

```
                                json_result_cell[column_name] = value.ToInteger();
                                break;
                            ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## C

### `CODE_200`

```
            response["error_code"] = 0;
            http_status = HTTPStatus::CODE_200;
        } else {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `CODE_500`

```
                         nlohmann::json &response) {
    http_status = HTTPStatus::CODE_500;
    try {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Can`

```
        response["error_code"] = ErrorCode::kInvalidExpression;
        response["error_msg"] = "Can't recognize embedding/vector.";
        return {0...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ColumnCount`

```
                auto row_count = data_block->row_count();
                auto column_cnt = result.result_table_->ColumnCount();

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ColumnExpr`

```
                if (output_expr_str == "*") {
                    auto *column_expr = static_cast<ColumnExpr *>(expr_ptr);
                    column_...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ConstantExpr`

```
    std::string element_type{};
    std::shared_ptr<ConstantExpr> tensor_expr{};
    i64 topn = -1;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Create`

```

    // Create FDE function expression
    auto fde_function = std::make_unique<FunctionExpr>();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `c_str`

```
            ToLower(metric_type);
            if (!knn_expr->InitDistanceType(metric_type.c_str())) {
                response["error_code"] = ErrorCo...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `cannot`

```
        response["error_code"] = ErrorCode::kInvalidExpression;
        response["error_msg"] = "MatchDense expression cannot have both 'query_vector'...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `case`

```
                        switch (value.type().type()) {
                            case LogicalType::kTinyInt:
                            case Logica...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `cast`

```
        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
            auto...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `catch`

```
        }
    } catch (simdjson::simdjson_error &e) {
        response["error_code"] = ErrorCode::kInvalidJsonFormat;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `check`

```
    possible_keys_set.erase("params");
    // check if all required fields are set
    if (!possible_keys_set.empty()) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `child_expr`

```
    }
    auto child_expr = new std::vector<ParsedExpr *>();
    DeferFn defer_fn([&] {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `col`

```
import fusion_expr;
import column_expr;
import function_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `column_cnt`

```
                auto row_count = data_block->row_count();
                auto column_cnt = result.result_table_->ColumnCount();

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `column_expr`

```
import fusion_expr;
import column_expr;
import function_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `column_expr_`

```
            column_expr->names_.push_back(std::move(column_str));
            knn_expr->column_expr_ = column_expr.release();
        } else if (key =...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `column_name`

```
                        Value value = data_block->GetValue(col, row);
                        const std::string &column_name = result.result_table_->G...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `column_str`

```
            auto column_expr = std::make_unique<ColumnExpr>();
            auto column_str = value.get<std::string>();
            column_expr->names_...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `column_value`

```
                        const std::string &column_name = result.result_table_->GetColumnNameById(col);
                        const std::string &colu...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `const`

```
import function_expr;
import constant_expr;
import expr_parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `const_sparse_expr`

```
            }
            ConstantExpr *const_sparse_expr = query_sparse_expr.release();
            match_sparse_expr->SetQuerySparse(const_sparse_ex...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `constant_expr`

```
import function_expr;
import constant_expr;
import expr_parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `constexpr`

```
    // may have: "params"
    static constexpr std::array<std::string, 3> possible_keys{"fusion_method", "topn", "params"};
    std::set<std::string> ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `contain`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = "Every single search expression should not con...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `contains`

```
        match_tensor_json["match_method"] = "tensor";
        if (match_tensor_json.contains("topn")) {
            response["error_code"] = ErrorCode...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `content`

```
    // Transfer ownership of tensor_expr to FunctionExpr
    // Create a new ConstantExpr by moving from the shared_ptr content
    auto tensor_arg = ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `continue`

```
                    // do not put it into opt_params_
                    continue;
                }
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `count`

```
        std::unique_ptr<ParsedExpr> having{};
        bool total_hits_count_flag{};

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `count_elements`

```
    if (doc.type() == simdjson::json_type::array) {
        output_columns->reserve(doc.count_elements());
        for (auto output_expr : doc.get_arr...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `count_fields`

```
    }
    if (doc.count_fields() == 0) {
        response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## D

### `DataBlock`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `DataBlockCount`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `DeferFN`

```

    // Avoiding DeferFN auto free the output expressions
    std::vector<ParsedExpr *> *res = output_columns;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `DeferFn`

```

        DeferFn search_fn([&]() {
            if (search_expr != nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Dimension`

```
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_expr->embedding_data_type_);
        // Dimension will be determ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Duplicate`

```
            response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
            response["error_msg"] = fmt::format("Duplicate key {} in sparse...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `data`

```
import :infinity;
import :data_table;
import :defer_op;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `data_block`

```
import :query_result;
import :data_block;
import :value;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `data_table`

```
import :infinity;
import :data_table;
import :defer_op;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `db_name`

```
void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
                         const std::string &tabl...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `decide`

```
        response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
        response["error_msg"] = "Empty sparse vector, cannot decide type";
    ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `default`

```
                            }
                            default: {
                                json_result_cell[column_name] = value.ToString();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `defer_fn`

```

        DeferFn defer_fn([&]() {
            if (output_columns != nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `defer_fn_highlight`

```

        DeferFn defer_fn_highlight([&]() {
            if (highlight_columns != nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `defer_fn_order`

```

        DeferFn defer_fn_order([&]() {
            if (order_by_list != nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `defer_free_embedding`

```
            u8 *embedding_data_ptr = new u8[dimension / 8];
            DeferFn defer_free_embedding([&]() {
                if (embedding_data_ptr !=...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `defer_op`

```
import :data_table;
import :defer_op;
import :query_result;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `delete`

```
            if (search_expr != nullptr) {
                delete search_expr;
                search_expr = nullptr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `dense`

```
            ToLower(match_method);
            if (match_method == "dense") {
                auto match_dense_expr = ParseMatchDense(search_obj_sv, h...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `desc`

```
                order_by_expr->type_ = OrderType::kAsc;
            } else if (value == "desc") {
                order_by_expr->type_ = OrderType::kD...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `determination`

```
        // Dimension will be determined at runtime by the FDE function
        knn_expr->dimension_ = -1; // Placeholder for runtime determination
   ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `determined`

```
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_expr->embedding_data_type_);
        // Dimension will be determ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `dimension`

```
        // Traditional query_vector approach
        const auto [dimension, embedding_ptr] = ParseVector(query_vector_json, knn_expr->embedding_data_t...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `dimension_`

```
        }
        knn_expr->dimension_ = dimension;
        knn_expr->embedding_data_ptr_ = embedding_ptr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `distance`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `doc`

```
        simdjson::parser parser;
        simdjson::document doc = parser.iterate(json_pad);
        if (doc.type() != simdjson::json_type::object) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `document`

```
        simdjson::parser parser;
        simdjson::document doc = parser.iterate(json_pad);
        if (doc.type() != simdjson::json_type::object) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `double`

```
                if (const_sparse_expr->literal_type_ == LiteralType::kDoubleSparseArray) {
                    const_sparse_expr->double_sparse_array_...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `double_sparse_array_`

```
                if (const_sparse_expr->literal_type_ == LiteralType::kDoubleSparseArray) {
                    const_sparse_expr->double_sparse_array_...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `dump`

```
        match_tensor_json["topn"] = topn;
        auto match_tensor_expr = ParseMatchTensor(match_tensor_json.dump(), http_status, response);
        ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `duplicate`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = fmt::format("Unknown or duplicate MatchDense e...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## E

### `Either`

```
    possible_keys_set.erase("params");
    // Either "query_vector" or "fde" is required, but not both
    possible_keys_set.erase("query_vector");
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Embedding`

```
            try {
                knn_expr->embedding_data_type_ = EmbeddingT::String2EmbeddingDataType(element_type);
            } catch (std::excep...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `EmbeddingDataType`

```
            try {
                knn_expr->embedding_data_type_ = EmbeddingT::String2EmbeddingDataType(element_type);
            } catch (std::excep...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
        knn_expr->query_embedding_expr_ = std::move(fde_expr);
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_e...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `EmbeddingT`

```
            try {
                knn_expr->embedding_data_type_ = EmbeddingT::String2EmbeddingDataType(element_type);
            } catch (std::excep...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Empty`

```
        response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
        response["error_msg"] = "Empty sparse vector, cannot decide type";
    ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Error`

```
        if (doc.type() != simdjson::json_type::object) {
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["err...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ErrorCode`

```
        if (doc.type() != simdjson::json_type::object) {
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["err...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ErrorMsg`

```
            response["error_code"] = result.ErrorCode();
            response["error_msg"] = result.ErrorMsg();
            http_status = HTTPStatus::...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Every`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = "Every single search expression should not con...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Explain`

```

void HTTPSearch::Explain(Infinity *infinity_ptr,
                         const std::string &db_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ExplainType`

```

        ExplainType explain_type = ExplainType::kInvalid;
        for (auto elem : doc.get_object()) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ExprParser`

```
    std::unique_ptr<ExpressionParserResult> expr_parsed_result = std::make_unique<ExpressionParserResult>();
    ExprParser expr_parser;
    expr_pars...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ExpressionParserResult`

```
    }
    std::unique_ptr<ExpressionParserResult> expr_parsed_result = std::make_unique<ExpressionParserResult>();
    ExprParser expr_parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `elem`

```

        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `elem_type`

```
std::tuple<i64, void *>
HTTPSearch::ParseVector(std::string_view json_sv, EmbeddingDataType elem_type, HTTPStatus &http_status, nlohmann::json &respon...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `element`

```
    if (doc.type() == simdjson::json_type::array) {
        output_columns->reserve(doc.count_elements());
        for (auto output_expr : doc.get_arr...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `element_type`

```
    bool has_fde = false;
    // must have: "match_method", "fields", ("query_vector" OR "fde"), "element_type", "metric_type", "topn"
    // may have...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `else`

```
                }
            } else if (key == "highlight") {
                if (value.type() != simdjson::json_type::array) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `embedding`

```
            try {
                knn_expr->embedding_data_type_ = EmbeddingT::String2EmbeddingDataType(element_type);
            } catch (std::excep...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `embedding_data_ptr`

```
        knn_expr->dimension_ = dimension;
        knn_expr->embedding_data_ptr_ = embedding_ptr;
    } else if (has_fde) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `embedding_data_ptr_`

```
        knn_expr->dimension_ = dimension;
        knn_expr->embedding_data_ptr_ = embedding_ptr;
    } else if (has_fde) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `embedding_data_type_`

```
            try {
                knn_expr->embedding_data_type_ = EmbeddingT::String2EmbeddingDataType(element_type);
            } catch (std::excep...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `embedding_data_type_str_`

```
        knn_expr->query_embedding_expr_ = std::move(fde_expr);
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_e...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `embedding_ptr`

```
        // Traditional query_vector approach
        const auto [dimension, embedding_ptr] = ParseVector(query_vector_json, knn_expr->embedding_data_t...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `embeddings`

```
                response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
                response["error_msg"] = "bit embeddings should have dim...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `emplace_back`

```
            }
            output_columns->emplace_back(parsed_expr);
            parsed_expr = nullptr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `empty`

```
            expr_parser.Parse(output_expr_str, expr_parsed_result.get());
            if (expr_parsed_result->IsError() || expr_parsed_result->exprs_p...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `end`

```
    static constexpr std::array<std::string, 3> possible_keys{"fusion_method", "topn", "params"};
    std::set<std::string> possible_keys_set(possible...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `erase`

```
        ToLower(key);
        if (!possible_keys_set.erase(key)) {
            response["error_code"] = ErrorCode::kInvalidExpression;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `error`

```
        if (doc.type() != simdjson::json_type::object) {
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["err...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `error_code`

```
        if (doc.type() != simdjson::json_type::object) {
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["err...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `error_msg`

```
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["error_msg"] = "HTTP Body isn't json object";
        }
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `exception`

```
        child_expr = nullptr;
    } catch (std::exception &e) {
        delete search_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `explain_statement`

```
import statement_common;
import explain_statement;
import internal_types;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `explain_type`

```

        ExplainType explain_type = ExplainType::kInvalid;
        for (auto elem : doc.get_object()) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expr_`

```
import constant_expr;
import expr_parser;
import expression_parser_result;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expr_parsed_result`

```
    }
    std::unique_ptr<ExpressionParserResult> expr_parsed_result = std::make_unique<ExpressionParserResult>();
    ExprParser expr_parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expr_parser`

```
import constant_expr;
import expr_parser;
import expression_parser_result;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expr_ptr`

```

            auto &expr_ptr = expr_parsed_result->exprs_ptr_->at(0);
            if (expr_ptr->type_ == ParsedExprType::kColumn) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expression`

```
import expr_parser;
import expression_parser_result;
import statement_common;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expression_parser_result`

```
import expr_parser;
import expression_parser_result;
import statement_common;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `expressions`

```

    // Avoiding DeferFN auto free the output expressions
    std::vector<ParsedExpr *> *res = output_columns;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `exprs_ptr_`

```
    expr_parser.Parse(doc.get<std::string>(), expr_parsed_result.get());
    if (expr_parsed_result->IsError() || expr_parsed_result->exprs_ptr_->size...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `extra_params`

```
    }
    std::string extra_params_str{};
    if (fusion_expr->method_ == "match_tensor") {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `extra_params_str`

```
    }
    std::string extra_params_str{};
    if (fusion_expr->method_ == "match_tensor") {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## F

### `FDE`

```
    } else if (has_fde) {
        // FDE function approach
        auto fde_expr = ParseFDEFunction(fde_json, knn_expr->embedding_data_type_, http_sta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Failed`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = "Failed to parse query_tensor";
            re...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Filter`

```
                }
                having = ParseFilter(value.raw_json(), http_status, response);
                if (having == nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Float16T`

```
        case EmbeddingDataType::kElemFloat16: {
            Float16T *embedding_data_ptr = new Float16T[dimension];
            DeferFn defer_free_emb...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `FunctionExpr`

```
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == "_distance" or output_expr_str == "_score") {
     ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Fusion`

```
        if (fusion.error() == simdjson::SUCCESS) {
            auto fusion_expr = ParseFusion(search_obj_sv, http_status, response);
            if (!...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `FusionExpr`

```

std::unique_ptr<FusionExpr> HTTPSearch::ParseFusion(std::string_view json_sv, HTTPStatus &http_status, nlohmann::json &response) {
    simdjson::padd...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `f32`

```
        case EmbeddingDataType::kElemFloat: {
            f32 *embedding_data_ptr = new f32[dimension];
            DeferFn defer_free_embedding([&]()...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `false`

```
                                total_hits_count_flag = true;
                            } else if (value_str == "false") {
                         ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fde`

```
    std::string_view query_vector_json;
    std::string_view fde_json;
    bool has_query_vector = false;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fde_expr`

```
        // FDE function approach
        auto fde_expr = ParseFDEFunction(fde_json, knn_expr->embedding_data_type_, http_status, response);
        if...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fde_function`

```
    // Create FDE function expression
    auto fde_function = std::make_unique<FunctionExpr>();
    fde_function->func_name_ = "FDE";
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fde_json`

```
    std::string_view query_vector_json;
    std::string_view fde_json;
    bool has_query_vector = false;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `field`

```
                    response["error_code"] = ErrorCode::kInvalidExpression;
                    response["error_msg"] = "More than one output field.";...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `field_json_obj`

```
    std::set<std::string> possible_keys_set(possible_keys.begin(), possible_keys.end());
    for (auto field_json_obj : doc.get_object()) {
        au...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fields`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = "Every single search expression should not con...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fields_`

```
        } else if (key == "fields") {
            match_expr->fields_ = value.get<std::string>();
        } else if (key == "matching_text") {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `filter`

```
        }
        std::unique_ptr<ParsedExpr> filter{};
        std::unique_ptr<ParsedExpr> limit{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `filter_expr`

```
    expr_parsed_result->exprs_ptr_->at(0) = nullptr;
    std::unique_ptr<ParsedExpr> filter_expr(res);
    return filter_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `filter_expr_`

```
                if (param_k == "filter") {
                    if (knn_expr->filter_expr_) {
                        response["error_code"] = ErrorCod...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `find_doc`

```
            simdjson::padded_string find_pad(json_sv);
            simdjson::document find_doc = parser.iterate(find_pad);
            if (simdjson::v...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `find_pad`

```
        } else if (key == "query_tensor") {
            simdjson::padded_string find_pad(json_sv);
            simdjson::document find_doc = parser.it...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `first`

```
        simdjson::document find_doc = parser.iterate(find_pad);
        simdjson::field first_kv = *find_doc.get_object().begin();
        if (first_k...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `first_kv`

```
        simdjson::document find_doc = parser.iterate(find_pad);
        simdjson::field first_kv = *find_doc.get_object().begin();
        if (first_k...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `float`

```
            }
            case simdjson::number_type::floating_point_number: {
                const_sparse_expr = std::make_unique<ConstantExpr>(Lite...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `floating_point_number`

```
            }
            case simdjson::number_type::floating_point_number: {
                const_sparse_expr = std::make_unique<ConstantExpr>(Lite...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fmt`

```
                                response["error_code"] = ErrorCode::kInvalidExpression;
                                response["error_msg"] = fmt::f...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `following`

```
        response["error_msg"] =
            fmt::format("Invalid Fusion expression: following fields are required but not found: {}", fmt::join(possib...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `format`

```
                                response["error_code"] = ErrorCode::kInvalidExpression;
                                response["error_msg"] = fmt::f...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `found`

```
        response["error_msg"] =
            fmt::format("Invalid Fusion expression: following fields are required but not found: {}", fmt::join(possib...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fragment`

```
                    explain_type = ExplainType::kOpt;
                } else if (type == "fragment") {
                    explain_type = ExplainType:...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `free`

```
    std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
    DeferFn free_output_columns([&]() {
        if (output_columns !=...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `free_output_columns`

```
    std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
    DeferFn free_output_columns([&]() {
        if (output_columns !=...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `from`

```
    // Transfer ownership of tensor_expr to FunctionExpr
    // Create a new ConstantExpr by moving from the shared_ptr content
    auto tensor_arg = ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `func_name_`

```
            if (output_expr_str == "_row_id") {
                parsed_expr->func_name_ = "row_id";
            } else if (output_expr_str == "_simila...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `function`

```
import column_expr;
import function_expr;
import constant_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import constant_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fusion`

```
import match_sparse_expr;
import fusion_expr;
import column_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fusion_doc`

```
        simdjson::padded_string fusion_pad(fusion_params.dump());
        simdjson::document fusion_doc = parser.iterate(fusion_pad);
        if (fusi...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fusion_expr`

```
import match_sparse_expr;
import fusion_expr;
import column_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fusion_method`

```

        auto fusion = sub_doc["fusion_method"].get<std::string>();
        auto match = sub_doc["match_method"].get<std::string>();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fusion_pad`

```
    } else {
        simdjson::padded_string fusion_pad(fusion_params.dump());
        simdjson::document fusion_doc = parser.iterate(fusion_pad);
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `fusion_params`

```
    i64 topn = -1;
    nlohmann::json fusion_params;
    auto fusion_expr = std::make_unique<FusionExpr>();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## G

### `GetColumnNameById`

```
                        Value value = data_block->GetValue(col, row);
                        const std::string &column_name = result.result_table_->G...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `GetDataBlockById`

```
            for (size_t block_id = 0; block_id < block_rows; ++block_id) {
                DataBlock *data_block = result.result_table_->GetDataBlockB...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `GetValue`

```
                        nlohmann::json json_result_cell;
                        Value value = data_block->GetValue(col, row);
                       ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `get`

```

        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `get_array`

```
        output_columns->reserve(doc.count_elements());
        for (auto output_expr : doc.get_array()) {
            if (!output_expr.is_string()) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `get_number_type`

```
        }
        switch (first_kv.value().get_number_type()) {
            case simdjson::number_type::unsigned_integer:
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `get_object`

```

        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `good_v`

```
        }
        bool good_v = false;
        switch (sparse_v.get_number_type()) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `got`

```
                response["error_code"] = ErrorCode::kInvalidExpression;
                response["error_msg"] = fmt::format("MatchDense expression mat...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `group`

```
        std::vector<OrderByExpr *> *order_by_list{nullptr};
        std::vector<ParsedExpr *> *group_by_columns{nullptr};
        std::unique_ptr<Pars...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `group_by`

```
        std::vector<OrderByExpr *> *order_by_list{nullptr};
        std::vector<ParsedExpr *> *group_by_columns{nullptr};
        std::unique_ptr<Pars...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `group_by_columns`

```
        std::vector<OrderByExpr *> *order_by_list{nullptr};
        std::vector<ParsedExpr *> *group_by_columns{nullptr};
        std::unique_ptr<Pars...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## H

### `HTTP`

```

void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `HTTPSearch`

```

void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `HTTPStatus`

```
                         const std::string &input_json_str,
                         HTTPStatus &http_status,
                         nlohmann::json ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `has_fde`

```
    bool has_query_vector = false;
    bool has_fde = false;
    // must have: "match_method", "fields", ("query_vector" OR "fde"), "element_type", "m...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `has_query_vector`

```
    std::string_view fde_json;
    bool has_query_vector = false;
    bool has_fde = false;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `have`

```
    auto fusion_expr = std::make_unique<FusionExpr>();
    // must have: "fusion_method", "topn"
    // may have: "params"
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `having`

```
        std::vector<ParsedExpr *> *group_by_columns{nullptr};
        std::unique_ptr<ParsedExpr> having{};
        bool total_hits_count_flag{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `highlight`

```
        std::vector<ParsedExpr *> *output_columns{nullptr};
        std::vector<ParsedExpr *> *highlight_columns{nullptr};
        std::vector<OrderBy...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `highlight_columns`

```
        std::vector<ParsedExpr *> *output_columns{nullptr};
        std::vector<ParsedExpr *> *highlight_columns{nullptr};
        std::vector<OrderBy...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `hits`

```
        std::unique_ptr<ParsedExpr> having{};
        bool total_hits_count_flag{};

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `http_search`

```

module infinity_core:http_search.impl;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `http_status`

```
                         const std::string &input_json_str,
                         HTTPStatus &http_status,
                         nlohmann::json ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Infinity`

```

void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `InitDistanceType`

```
            ToLower(metric_type);
            if (!knn_expr->InitDistanceType(metric_type.c_str())) {
                response["error_code"] = ErrorCo...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `InitParameter`

```
                if (knn_expr->opt_params_ == nullptr) {
                    knn_expr->opt_params_ = new std::vector<InitParameter *>();
              ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Invalid`

```
        if (doc.type() != simdjson::json_type::object) {
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["err...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `IsError`

```
    expr_parser.Parse(doc.get<std::string>(), expr_parsed_result.get());
    if (expr_parsed_result->IsError() || expr_parsed_result->exprs_ptr_->size...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `IsOk`

```
        group_by_columns = nullptr;
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `i32`

```
        case EmbeddingDataType::kElemInt32: {
            i32 *embedding_data_ptr = new i32[dimension];
            DeferFn defer_free_embedding([&]()...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `i64`

```
    }
    i64 topn = -1;
    nlohmann::json fusion_params;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `idx`

```
                u8 unit = 0;
                for (size_t bit_idx = 0; bit_idx < 8; bit_idx++) {
                    simdjson::padded_string sub_pad(js...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ignore_index`

```
                }
                if (param_k == "ignore_index" && (std::string)param_v.get<std::string>() == "true") {
                    knn_expr->...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ignore_index_`

```
                if (param_k == "ignore_index" && (std::string)param_v.get<std::string>() == "true") {
                    knn_expr->ignore_index_ = tr...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `import`

```

import :http_search;
import :infinity;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `index_name`

```
                }
                if (param_k == "index_name") {
                    knn_expr->index_name_ = param_v.get<std::string>();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `index_name_`

```
                if (param_k == "index_name") {
                    knn_expr->index_name_ = param_v.get<std::string>();
                    continue;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:http_search.impl;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:http_search.impl;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `infinity_ptr`

```

void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `info`

```
        response["error_code"] = ErrorCode::kInvalidExpression;
        response["error_msg"] = fmt::format("Invalid Search expression, error info: {}...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `init_parameter`

```
                }
                auto *init_parameter = new InitParameter();
                init_parameter->param_name_ = param_k;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `input_json_str`

```
                         const std::string &table_name,
                         const std::string &input_json_str,
                         HTTPStatu...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `insert`

```
        }
        if (const auto [_, insert_ok] = key_set.insert(key_val); !insert_ok) {
            response["error_code"] = ErrorCode::kInvalidEmbed...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `insert_ok`

```
        }
        if (const auto [_, insert_ok] = key_set.insert(key_val); !insert_ok) {
            response["error_code"] = ErrorCode::kInvalidEmbed...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `int`

```
import explain_statement;
import internal_types;
import select_statement;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `integer`

```
        } else if (key == "topn") {
            if (!params.is_integer()) {
                response["error_code"] = ErrorCode::kInvalidExpression;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `integer_value_`

```
    auto target_dim_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
    target_dim_expr->integer_value_ = target_dimension;
    fde_func...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `internal_types`

```
import explain_statement;
import internal_types;
import select_statement;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `into`

```
                    }
                    // do not put it into opt_params_
                    continue;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `is_integer`

```
        } else if (key == "topn") {
            if (!params.is_integer()) {
                response["error_code"] = ErrorCode::kInvalidExpression;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `is_string`

```
                    if (option_key == "total_hits_count") {
                        if (option_value.is_string()) {
                            std::s...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `isn`

```
            response["error_code"] = ErrorCode::kInvalidJsonFormat;
            response["error_msg"] = "HTTP Body isn't json object";
        }
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `iterate`

```
        simdjson::parser parser;
        simdjson::document doc = parser.iterate(json_pad);
        if (doc.type() != simdjson::json_type::object) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## J

### `join`

```
        response["error_msg"] =
            fmt::format("Invalid Fusion expression: following fields are required but not found: {}", fmt::join(possib...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `json`

```
                         const std::string &table_name,
                         const std::string &input_json_str,
                         HTTPStatu...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `json_pad`

```
    try {
        simdjson::padded_string json_pad(input_json_str);
        simdjson::parser parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `json_result_cell`

```
                    for (size_t col = 0; col < column_cnt; ++col) {
                        nlohmann::json json_result_cell;
                        V...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `json_result_row`

```
                for (int row = 0; row < row_count; ++row) {
                    nlohmann::json json_result_row;
                    for (size_t col = ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `json_sv`

```

std::unique_ptr<ParsedExpr> HTTPSearch::ParseFilter(std::string_view json_sv, HTTPStatus &http_status, nlohmann::json &response) {
    simdjson::padd...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `json_type`

```
        simdjson::document doc = parser.iterate(json_pad);
        if (doc.type() != simdjson::json_type::object) {
            response["error_code"]...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `KnnExpr`

```

std::unique_ptr<KnnExpr> HTTPSearch::ParseMatchDense(std::string_view json_sv, HTTPStatus &http_status, nlohmann::json &response) {
    simdjson::pad...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `key`

```
        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
            auto...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `key_set`

```

    for (std::unordered_set<i64> key_set; auto sparse_it : doc.get_object()) {
        auto sparse_k = std::string(static_cast<std::string_view>(spar...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `key_val`

```
        auto sparse_v = sparse_it.value();
        i64 key_val = {};
        try {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `knn`

```
import parsed_expr;
import knn_expr;
import match_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `knn_expr`

```
import parsed_expr;
import knn_expr;
import match_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `LiteralType`

```
            case simdjson::number_type::signed_integer: {
                const_sparse_expr = std::make_unique<ConstantExpr>(LiteralType::kLongSparseA...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `LogicalType`

```
                        switch (value.type().type()) {
                            case LogicalType::kTinyInt:
                            case Logica...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `list`

```
        std::vector<ParsedExpr *> *highlight_columns{nullptr};
        std::vector<OrderByExpr *> *order_by_list{nullptr};
        std::vector<ParsedE...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `literal_type_`

```
            case simdjson::number_type::signed_integer: {
                if (const_sparse_expr->literal_type_ == LiteralType::kLongSparseArray) {
   ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `logical_type`

```
import select_statement;
import logical_type;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `long_sparse_array_`

```
                if (const_sparse_expr->literal_type_ == LiteralType::kLongSparseArray) {
                    const_sparse_expr->long_sparse_array_.fir...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## M

### `MatchDense`

```
            if (match_method == "dense") {
                auto match_dense_expr = ParseMatchDense(search_obj_sv, http_status, response);
            ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `MatchExpr`

```

std::unique_ptr<MatchExpr> HTTPSearch::ParseMatchText(std::string_view json_sv, HTTPStatus &http_status, nlohmann::json &response) {
    simdjson::pa...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `MatchSparse`

```
            } else if (match_method == "sparse") {
                auto match_sparse_expr = ParseMatchSparse(search_obj_sv, http_status, response);
  ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `MatchSparseExpr`

```

std::unique_ptr<MatchSparseExpr> HTTPSearch::ParseMatchSparse(std::string_view json_sv, HTTPStatus &http_status, nlohmann::json &response) {
    simd...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `MatchTensor`

```
            } else if (match_method == "tensor") {
                auto match_tensor_expr = ParseMatchTensor(search_obj_sv, http_status, response);
  ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `MatchTensorExpr`

```

std::unique_ptr<MatchTensorExpr> HTTPSearch::ParseMatchTensor(std::string_view json_sv, HTTPStatus &http_status, nlohmann::json &response) {
    simd...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `MatchText`

```
            } else if (match_method == "text") {
                auto match_text_expr = ParseMatchText(search_obj_sv, http_status, response);
        ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Missing`

```
                response["error_code"] = ErrorCode::kInvalidExpression;
                response["error_msg"] = "Missing element_type for query_tensor...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `More`

```
                    response["error_code"] = ErrorCode::kInvalidExpression;
                    response["error_msg"] = "More than one output field.";...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `make_unique`

```
    }
    std::unique_ptr<ExpressionParserResult> expr_parsed_result = std::make_unique<ExpressionParserResult>();
    ExprParser expr_parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match`

```
import knn_expr;
import match_expr;
import search_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_dense_expr`

```
            if (match_method == "dense") {
                auto match_dense_expr = ParseMatchDense(search_obj_sv, http_status, response);
            ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_expr`

```
import knn_expr;
import match_expr;
import search_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_method`

```
        auto fusion = sub_doc["fusion_method"].get<std::string>();
        auto match = sub_doc["match_method"].get<std::string>();

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_sparse_expr`

```
import match_tensor_expr;
import match_sparse_expr;
import fusion_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_tensor`

```
import search_expr;
import match_tensor_expr;
import match_sparse_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_tensor_expr`

```
import search_expr;
import match_tensor_expr;
import match_sparse_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_tensor_expr_`

```
        }
        fusion_expr->match_tensor_expr_ = std::move(match_tensor_expr);
    } else {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_tensor_json`

```
    if (fusion_expr->method_ == "match_tensor") {
        nlohmann::json match_tensor_json = fusion_params;
        match_tensor_json["match_method"] ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `match_text_expr`

```
            } else if (match_method == "text") {
                auto match_text_expr = ParseMatchText(search_obj_sv, http_status, response);
        ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `matching_text`

```
    std::string extra_params{};
    // must have: "match_method", "fields", "matching_text", "topn"
    // may have: "params"
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `matching_text_`

```
        } else if (key == "matching_text") {
            match_expr->matching_text_ = value.get<std::string>();
        } else if (key == "topn") {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `maxsim`

```
    auto match_tensor_expr = std::make_unique<MatchTensorExpr>();
    match_tensor_expr->SetSearchMethodStr("maxsim");
    std::string element_type{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `maybe_a_bug`

```
                            std::string value_str = option_value.get<std::string>();
                            [[maybe_unused]] auto maybe_a_bug = s...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `maybe_unused`

```
                            std::string value_str = option_value.get<std::string>();
                            [[maybe_unused]] auto maybe_a_bug = s...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `method`

```

        auto fusion = sub_doc["fusion_method"].get<std::string>();
        auto match = sub_doc["match_method"].get<std::string>();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `method_`

```
        if (key == "fusion_method") {
            std::string method_str = params.get<std::string>();
            ToLower(method_str);
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `method_str`

```
        if (key == "fusion_method") {
            std::string method_str = params.get<std::string>();
            ToLower(method_str);
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `metric_type`

```
    bool has_fde = false;
    // must have: "match_method", "fields", ("query_vector" OR "fde"), "element_type", "metric_type", "topn"
    // may have...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `move`

```
            ToLower(method_str);
            fusion_expr->method_ = std::move(method_str);
        } else if (key == "topn") {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `moving`

```
    // Transfer ownership of tensor_expr to FunctionExpr
    // Create a new ConstantExpr by moving from the shared_ptr content
    auto tensor_arg = ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `must`

```
        response["error_code"] = ErrorCode::kInvalidExpression;
        response["error_msg"] = fmt::format("Fusion expression must be a json object: ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## N

### `Not`

```
                response["error_code"] = ErrorCode::kInvalidExpression;
                response["error_msg"] = fmt::format("Not supported vector elem...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `names_`

```
            auto column_str = value.get<std::string>();
            column_expr->names_.push_back(std::move(column_str));
            knn_expr->column...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `new`

```

    std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>();
    DeferFn free_output_columns([&]() {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `nlohmann`

```
                         HTTPStatus &http_status,
                         nlohmann::json &response) {
    http_status = HTTPStatus::CODE_500;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `nullptr`

```
        SearchExpr *search_expr{};
        std::vector<ParsedExpr *> *output_columns{nullptr};
        std::vector<ParsedExpr *> *highlight_columns{nu...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `number`

```
        simdjson::field first_kv = *find_doc.get_object().begin();
        if (first_kv.value().type() != simdjson::json_type::number) {
            r...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `number_type`

```
        }
        switch (first_kv.value().get_number_type()) {
            case simdjson::number_type::unsigned_integer:
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## O

### `Only`

```
            response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
            response["error_msg"] = "Only support float as the embedding da...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Option`

```
                    response["error_code"] = ErrorCode::kInvalidExpression;
                    response["error_msg"] = "Option field should be object...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `OrderByExpr`

```
        std::vector<ParsedExpr *> *highlight_columns{nullptr};
        std::vector<OrderByExpr *> *order_by_list{nullptr};
        std::vector<ParsedE...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `OrderType`

```
            if (value == "asc") {
                order_by_expr->type_ = OrderType::kAsc;
            } else if (value == "desc") {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Output`

```
                    response["error_code"] = ErrorCode::kInvalidExpression;
                    response["error_msg"] = "Output field should be array"...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `object`

```
        simdjson::document doc = parser.iterate(json_pad);
        if (doc.type() != simdjson::json_type::object) {
            response["error_code"]...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `objects`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = "Search field should be list of objects";
    ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `offset`

```
        std::unique_ptr<ParsedExpr> limit{};
        std::unique_ptr<ParsedExpr> offset{};
        SearchExpr *search_expr{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `one`

```
                    response["error_code"] = ErrorCode::kInvalidExpression;
                    response["error_msg"] = "More than one output field.";...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `opt`

```
                }
            } else if (key == "option") {
                if (value.type() != simdjson::json_type::object) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `opt_params_`

```
                    }
                    // do not put it into opt_params_
                    continue;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `opt_params_ptr`

```
    auto match_sparse_expr = std::make_unique<MatchSparseExpr>();
    auto *opt_params_ptr = new std::vector<InitParameter *>();
    DeferFn release_o...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `option`

```
                }
            } else if (key == "option") {
                if (value.type() != simdjson::json_type::object) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `option_key`

```
                for (auto option : value.get_object()) {
                    auto option_key = std::string(static_cast<std::string_view>(option.unesca...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `option_value`

```
                    auto option_key = std::string(static_cast<std::string_view>(option.unescaped_key()));
                    auto option_value = opti...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `optional`

```
    }
    // "params" is optional
    possible_keys_set.erase("params");
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `options_text_`

```
    }
    match_expr->options_text_ = fmt::format("topn={}{}", topn, extra_params);
    return match_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `order_by_expr`

```
            ToLower(key);
            auto order_by_expr = std::make_unique<OrderByExpr>();
            if (key == "_row_id" or key == "_similarity" o...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `order_by_list`

```
        std::vector<ParsedExpr *> *highlight_columns{nullptr};
        std::vector<OrderByExpr *> *order_by_list{nullptr};
        std::vector<ParsedE...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `order_expr`

```

    for (auto order_expr : doc.get_array()) {
        for (auto expression : order_expr.get_object()) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `output`

```
        SearchExpr *search_expr{};
        std::vector<ParsedExpr *> *output_columns{nullptr};
        std::vector<ParsedExpr *> *highlight_columns{nu...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `output_columns`

```
        SearchExpr *search_expr{};
        std::vector<ParsedExpr *> *output_columns{nullptr};
        std::vector<ParsedExpr *> *highlight_columns{nu...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `output_expr`

```

    std::vector<std::string> output_exprs;
    if (doc.type() == simdjson::json_type::array) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `output_expr_str`

```
    for (auto output_expr : output_exprs) {
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `output_exprs`

```

    std::vector<std::string> output_exprs;
    if (doc.type() == simdjson::json_type::array) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ownership`

```

    // Transfer ownership of tensor_expr to FunctionExpr
    // Create a new ConstantExpr by moving from the shared_ptr content
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## P

### `Parse`

```
        }
        std::unique_ptr<ParsedExpr> filter{};
        std::unique_ptr<ParsedExpr> limit{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseFDEFunction`

```
        // FDE function approach
        auto fde_expr = ParseFDEFunction(fde_json, knn_expr->embedding_data_type_, http_status, response);
        if...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseFilter`

```
                }
                having = ParseFilter(value.raw_json(), http_status, response);
                if (having == nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseFusion`

```
        if (fusion.error() == simdjson::SUCCESS) {
            auto fusion_expr = ParseFusion(search_obj_sv, http_status, response);
            if (!...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseMatchDense`

```
            if (match_method == "dense") {
                auto match_dense_expr = ParseMatchDense(search_obj_sv, http_status, response);
            ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseMatchSparse`

```
            } else if (match_method == "sparse") {
                auto match_sparse_expr = ParseMatchSparse(search_obj_sv, http_status, response);
  ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseMatchTensor`

```
            } else if (match_method == "tensor") {
                auto match_tensor_expr = ParseMatchTensor(search_obj_sv, http_status, response);
  ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseMatchText`

```
            } else if (match_method == "text") {
                auto match_text_expr = ParseMatchText(search_obj_sv, http_status, response);
        ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseOutput`

```

                output_columns = ParseOutput(value.raw_json(), http_status, response);
                if (output_columns == nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseSearchExpr`

```
                }
                search_expr = ParseSearchExpr(value.raw_json(), http_status, response);
                if (!search_expr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseSort`

```

                order_by_list = ParseSort(value.raw_json(), http_status, response);
                if (order_by_list == nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseSparseVector`

```
        } else if (key == "query_vector") {
            std::unique_ptr<ConstantExpr> query_sparse_expr = ParseSparseVector(value.raw_json(), http_sta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParseVector`

```
        // Traditional query_vector approach
        const auto [dimension, embedding_ptr] = ParseVector(query_vector_json, knn_expr->embedding_data_t...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParsedExpr`

```
        }
        std::unique_ptr<ParsedExpr> filter{};
        std::unique_ptr<ParsedExpr> limit{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ParsedExprType`

```
            auto &expr_ptr = expr_parsed_result->exprs_ptr_->at(0);
            if (expr_ptr->type_ == ParsedExprType::kColumn) {
                if (...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Placeholder`

```
        // Dimension will be determined at runtime by the FDE function
        knn_expr->dimension_ = -1; // Placeholder for runtime determination
   ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Process`

```

void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `padded_string`

```
    try {
        simdjson::padded_string json_pad(input_json_str);
        simdjson::parser parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `param`

```
    i64 topn = -1;
    nlohmann::json fusion_params;
    auto fusion_expr = std::make_unique<FusionExpr>();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `param_it`

```
            }
            for (auto param_it : value.get_object()) {
                auto param_k = std::string(static_cast<std::string_view>(param_it...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `param_k`

```
            for (auto param : fusion_doc.get_object()) {
                std::string param_k = std::string((std::string_view)param.unescaped_key());
 ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `param_name_`

```
                auto parameter = std::make_unique<InitParameter>();
                parameter->param_name_ = param_k;
                parameter->param...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `param_v`

```
                std::string param_k = std::string((std::string_view)param.unescaped_key());
                std::string param_v = param.value().get<st...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `param_value_`

```
                parameter->param_name_ = param_k;
                parameter->param_value_ = param_v.get<std::string>();
                knn_expr->opt_...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `parameter`

```
                }
                auto parameter = std::make_unique<InitParameter>();
                parameter->param_name_ = param_k;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `params`

```
    i64 topn = -1;
    nlohmann::json fusion_params;
    auto fusion_expr = std::make_unique<FusionExpr>();
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `params_ptr`

```
    auto match_sparse_expr = std::make_unique<MatchSparseExpr>();
    auto *opt_params_ptr = new std::vector<InitParameter *>();
    DeferFn release_o...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `parse`

```

import parsed_expr;
import knn_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import knn_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `parser`

```
import constant_expr;
import expr_parser;
import expression_parser_result;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `physical`

```
import :value;
import :physical_import;
import :utility;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `physical_import`

```
import :value;
import :physical_import;
import :utility;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `pipeline`

```
                    explain_type = ExplainType::kPhysical;
                } else if (type == "pipeline") {
                    explain_type = Explain...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `positive`

```
        response["error_code"] = ErrorCode::kInvalidTopKType;
        response["error_msg"] = "Fusion expression topn field should be positive integer...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `possible_keys`

```
    // may have: "params"
    static constexpr std::array<std::string, 3> possible_keys{"fusion_method", "topn", "params"};
    std::set<std::string> ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `possible_keys_set`

```
    static constexpr std::array<std::string, 3> possible_keys{"fusion_method", "topn", "params"};
    std::set<std::string> possible_keys_set(possible...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `push_back`

```
                        }
                        json_result_row.push_back(json_result_cell);
                    }
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `put`

```
                         const std::string &table_name,
                         const std::string &input_json_str,
                         HTTPStatu...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## Q

### `QueryResult`

```

        const QueryResult result = infinity_ptr->Search(db_name,
                                                        table_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query`

```
import :defer_op;
import :query_result;
import :data_block;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query_embedding_expr_`

```
        }
        knn_expr->query_embedding_expr_ = std::move(fde_expr);
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2St...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query_result`

```
import :defer_op;
import :query_result;
import :data_block;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query_sparse_expr`

```
        } else if (key == "query_vector") {
            std::unique_ptr<ConstantExpr> query_sparse_expr = ParseSparseVector(value.raw_json(), http_sta...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query_tensor`

```
    std::string extra_params{};
    // must have: "match_method", "fields", "query_tensor", "element_type", "topn"
    // may have: "params"
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query_tensor_json`

```

    std::string_view query_tensor_json;
    i64 target_dimension = -1;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query_vector`

```
    i64 topn = -1;
    std::string_view query_vector_json;
    std::string_view fde_json;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `query_vector_json`

```
    i64 topn = -1;
    std::string_view query_vector_json;
    std::string_view fde_json;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## R

### `raw_json`

```

                output_columns = ParseOutput(value.raw_json(), http_status, response);
                if (output_columns == nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `recognize`

```
        response["error_code"] = ErrorCode::kInvalidExpression;
        response["error_msg"] = "Can't recognize embedding/vector.";
        return {0...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `release`

```
                                                        search_expr,
                                                        filter.release(),
       ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `release_opt`

```
    auto *opt_params_ptr = new std::vector<InitParameter *>();
    DeferFn release_opt([&]() {
        if (opt_params_ptr != nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `response`

```
                         HTTPStatus &http_status,
                         nlohmann::json &response) {
    http_status = HTTPStatus::CODE_500;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `result`

```
import :defer_op;
import :query_result;
import :data_block;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `result_table_`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `return`

```
                    response["error_msg"] = "More than one output field.";
                    return;
                }
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `row`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `row_count`

```
                DataBlock *data_block = result.result_table_->GetDataBlockById(block_id).get();
                auto row_count = data_block->row_count...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `row_id`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `runtime`

```
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_expr->embedding_data_type_);
        // Dimension will be determ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## S

### `SUCCESS`

```

        if (fusion.error() == simdjson::SUCCESS && match.error() == simdjson::SUCCESS) {
            response["error_code"] = ErrorCode::kInvalidExpr...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Search`

```

void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SearchExpr`

```
        std::unique_ptr<ParsedExpr> offset{};
        SearchExpr *search_expr{};
        std::vector<ParsedExpr *> *output_columns{nullptr};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SetExprs`

```
    try {
        search_expr->SetExprs(child_expr);
        child_expr = nullptr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SetMetricType`

```
            try {
                match_sparse_expr->SetMetricType(value.get<std::string>());
            } catch (std::exception &e) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SetOptParams`

```
    }
    match_sparse_expr->SetOptParams(topn, opt_params_ptr);
    opt_params_ptr = nullptr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SetOptions`

```
    }
    fusion_expr->SetOptions(fmt::format("topn={}{}", topn, extra_params_str));
    return fusion_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SetQuerySparse`

```
            ConstantExpr *const_sparse_expr = query_sparse_expr.release();
            match_sparse_expr->SetQuerySparse(const_sparse_expr);
         ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SetQueryTensorStr`

```
    try {
        match_tensor_expr->SetQueryTensorStr(std::move(element_type), tensor_expr.get());
    } catch (std::exception &e) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `SetSearchMethodStr`

```
    auto match_tensor_expr = std::make_unique<MatchTensorExpr>();
    match_tensor_expr->SetSearchMethodStr("maxsim");
    std::string element_type{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Sort`

```
                    response["error_code"] = ErrorCode::kInvalidExpression;
                    response["error_msg"] = "Sort field should be array";
...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Sparse`

```
            } else if (match_method == "sparse") {
                auto match_sparse_expr = ParseMatchSparse(search_obj_sv, http_status, response);
  ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `String2EmbeddingDataType`

```
            try {
                knn_expr->embedding_data_type_ = EmbeddingT::String2EmbeddingDataType(element_type);
            } catch (std::excep...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `score`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `search`

```

module infinity_core:http_search.impl;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `search_expr`

```
import match_expr;
import search_expr;
import match_tensor_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `search_fn`

```

        DeferFn search_fn([&]() {
            if (search_expr != nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `search_obj`

```
    child_expr->reserve(doc.count_elements());
    for (auto search_obj : doc.get_array()) {
        std::string_view search_obj_sv = search_obj.raw_j...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `search_obj_sv`

```
    for (auto search_obj : doc.get_array()) {
        std::string_view search_obj_sv = search_obj.raw_json();
        simdjson::padded_string sub_pad(...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `second`

```
                    const_sparse_expr->long_sparse_array_.first.push_back(key_val);
                    const_sparse_expr->long_sparse_array_.second.p...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `select_statement`

```
import internal_types;
import select_statement;
import logical_type;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `set`

```
        std::unique_ptr<ParsedExpr> limit{};
        std::unique_ptr<ParsedExpr> offset{};
        SearchExpr *search_expr{};
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `shared_ptr`

```
    std::string element_type{};
    std::shared_ptr<ConstantExpr> tensor_expr{};
    i64 topn = -1;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `should`

```
                    response["error_code"] = ErrorCode::kInvalidExpression;
                    response["error_msg"] = "Output field should be array"...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `signed_integer`

```
        switch (first_kv.value().get_number_type()) {
            case simdjson::number_type::unsigned_integer:
            case simdjson::number_type...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `simdjson`

```
    try {
        simdjson::padded_string json_pad(input_json_str);
        simdjson::parser parser;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `simdjson_error`

```
        }
    } catch (simdjson::simdjson_error &e) {
        response["error_code"] = ErrorCode::kInvalidJsonFormat;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `similarity`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `single`

```
            response["error_code"] = ErrorCode::kInvalidExpression;
            response["error_msg"] = "Every single search expression should not con...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `size`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `size_t`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sort`

```
                }
            } else if (key == "sort") {
                if (order_by_list != nullptr) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sparse`

```
import match_tensor_expr;
import match_sparse_expr;
import fusion_expr;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sparse_it`

```

    for (std::unordered_set<i64> key_set; auto sparse_it : doc.get_object()) {
        auto sparse_k = std::string(static_cast<std::string_view>(spar...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sparse_k`

```
    for (std::unordered_set<i64> key_set; auto sparse_it : doc.get_object()) {
        auto sparse_k = std::string(static_cast<std::string_view>(spars...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sparse_v`

```
        auto sparse_k = std::string(static_cast<std::string_view>(sparse_it.unescaped_key()));
        auto sparse_v = sparse_it.value();
        i64 ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `star_`

```
                    auto *column_expr = static_cast<ColumnExpr *>(expr_ptr);
                    column_expr->star_ = true;
                }
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `statement_common`

```
import expression_parser_result;
import statement_common;
import explain_statement;
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `static`

```
        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
            auto...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `static_cast`

```
        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
            auto...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `stoll`

```
        try {
            key_val = std::stoll(sparse_k);
        } catch (std::exception &e) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `string`

```
void HTTPSearch::Process(Infinity *infinity_ptr,
                         const std::string &db_name,
                         const std::string &tabl...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `string_view`

```
        for (auto elem : doc.get_object()) {
            auto key = std::string(static_cast<std::string_view>(elem.unescaped_key()));
            auto...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sub_doc`

```
        simdjson::parser sub_parser;
        simdjson::document sub_doc = sub_parser.iterate(sub_pad);

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sub_pad`

```
        std::string_view search_obj_sv = search_obj.raw_json();
        simdjson::padded_string sub_pad(search_obj_sv);
        simdjson::parser sub_p...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `sub_parser`

```
        simdjson::padded_string sub_pad(search_obj_sv);
        simdjson::parser sub_parser;
        simdjson::document sub_doc = sub_parser.iterate(s...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `support`

```
                response["error_code"] = ErrorCode::kInvalidExpression;
                response["error_msg"] = fmt::format("Not supported vector elem...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `supported`

```
                response["error_code"] = ErrorCode::kInvalidExpression;
                response["error_msg"] = fmt::format("Not supported vector elem...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `switch`

```
                        const std::string &column_name = result.result_table_->GetColumnNameById(col);
                        switch (value.type().ty...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## T

### `ToDouble`

```
                            case LogicalType::kDouble: {
                                json_result_cell[column_name] = value.ToDouble();
           ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ToFloat`

```
                            case LogicalType::kFloat: {
                                json_result_cell[column_name] = value.ToFloat();
             ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ToInteger`

```
                            case LogicalType::kBigInt: {
                                json_result_cell[column_name] = value.ToInteger();
          ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ToLower`

```
            auto value = elem.value();
            ToLower(key);
            if (key == "output") {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ToString`

```
                            default: {
                                json_result_cell[column_name] = value.ToString();
                             ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `ToUpper`

```
            std::string element_type = value.get<std::string>();
            ToUpper(element_type);
            try {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Traditional`

```
    if (has_query_vector) {
        // Traditional query_vector approach
        const auto [dimension, embedding_ptr] = ParseVector(query_vector_json...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Transfer`

```

    // Transfer ownership of tensor_expr to FunctionExpr
    // Create a new ConstantExpr by moving from the shared_ptr content
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `table_name`

```
                         const std::string &db_name,
                         const std::string &table_name,
                         const std::strin...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `target`

```
    std::string_view query_tensor_json;
    i64 target_dimension = -1;

```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `target_dim_expr`

```
    // Add target dimension as second argument
    auto target_dim_expr = std::make_unique<ConstantExpr>(LiteralType::kInteger);
    target_dim_expr->...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## U

### `Unknown`

```
                                response["error_code"] = ErrorCode::kInvalidExpression;
                                response["error_msg"] = fmt::f...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## V

### `Validate`

```

    // Validate query_vector vs fde usage
    if (has_query_vector && has_fde) {
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Value`

```
                        nlohmann::json json_result_cell;
                        Value value = data_block->GetValue(col, row);
                       ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


## _

### `_distance`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `_row_id`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `_score`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)

### `_similarity`

```
        std::string output_expr_str = output_expr;
        if (output_expr_str == "_row_id" or output_expr_str == "_similarity" or output_expr_str == ...
```

[↑ Back to docs](http_search_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
