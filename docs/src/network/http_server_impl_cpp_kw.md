# Keywords Index: http_server_impl.cpp

**Source:** `src/network/http_server_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `API`

```

        // Call Infinity API to list snapshots
        QueryResult result = infinity->ListSnapshots();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AddColumns`

```

class AddColumnsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AddColumnsHandler`

```

class AddColumnsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminListAllNodesHandler`

```

class AdminListAllNodesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminRemoveNode`

```

class AdminRemoveNodeHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminRemoveNodeHandler`

```

class AdminRemoveNodeHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminSetAdmin`

```
            if (role == "admin") {
                result = infinity->AdminSetAdmin();
            } else if (role == "standalone") {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminSetFollower`

```
            } else if (role == "follower") {
                result = infinity->AdminSetFollower(doc["name"].get<std::string>(), doc["address"].get<st...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminSetLeader`

```
            } else if (role == "leader") {
                result = infinity->AdminSetLeader(doc["name"].get<std::string>());
            } else if (r...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminSetLearner`

```
            } else if (role == "learner") {
                result = infinity->AdminSetLearner(doc["name"].get<std::string>(), doc["address"].get<std:...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminSetNodeRoleHandler`

```

class AdminSetNodeRoleHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminSetStandalone`

```
            } else if (role == "standalone") {
                result = infinity->AdminSetStandalone();
            } else if (role == "leader") {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowConfigs`

```

        auto result = infinity->AdminShowConfigs();
        if (result.IsOk()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowCurrentNode`

```

class AdminShowCurrentNodeHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowCurrentNodeHandler`

```

class AdminShowCurrentNodeHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowLogs`

```

class AdminShowLogsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowLogsHandler`

```

class AdminShowLogsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowNode`

```

class AdminShowNodeByNameHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowNodeByNameHandler`

```

class AdminShowNodeByNameHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowNodeConfigsHandler`

```

class AdminShowNodeConfigsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowNodeVariableHandler`

```

class AdminShowNodeVariableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowNodeVariablesHandler`

```

class AdminShowNodeVariablesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowNodes`

```

        QueryResult result = infinity->AdminShowNodes();
        if (result.IsOk()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowVariable`

```

        auto result = infinity->AdminShowVariables();
        if (result.IsOk()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AdminShowVariables`

```

        auto result = infinity->AdminShowVariables();
        if (result.IsOk()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AlterIndex`

```

class AlterIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AlterIndexHandler`

```

class AlterIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `AlterIndexOptions`

```

        AlterIndexOptions alter_index_options;
        alter_index_options.index_name_ = index_name;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `App_StopSimple`

```
// oatpp example
// https://github.com/oatpp/example-server-stop/blob/master/src/App_StopSimple.cpp

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ArrayInfo`

```
        }
        auto type_info = ArrayInfo::Make(std::move(*element_type));
        column_type = std::make_shared<DataType>(LogicalType::kArray, st...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Assume`

```
            json_response["error_code"] = 0;
            DataBlock *data_block = result.result_table_->GetDataBlockById(0).get(); // Assume the config...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `address`

```
                    {
                        std::string node_address = data_block->GetValue(3, row).ToString();
                        node_json["a...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `admin`

```
            ToLower(role);
            if (role == "admin") {
                result = infinity->AdminSetAdmin();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `allocations`

```
                    }
                    json_response["memory_allocations"].push_back(json_table);
                }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `already`

```
        if (!status_.compare_exchange_strong(expected, HTTPServerStatus::kStarting)) {
            UnrecoverableError("HTTP server is already running....
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `alter`

```

        AlterIndexOptions alter_index_options;
        alter_index_options.index_name_ = index_name;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `alter_index_options`

```

        AlterIndexOptions alter_index_options;
        alter_index_options.index_name_ = index_name;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `alternating`

```
                size_t blocks_count = result_table->DataBlockCount();
                // The ShowSnapshot result has key-value pairs in alternating ro...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `arguments_`

```
                                    func_expr->func_name_ = "fde";
                                    func_expr->arguments_ = new std::vector<ParsedE...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `array`

```
import decimal_info;
import array_info;
import column_def;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `array_expr`

```
                                        // Create a sub-array for this row
                                        auto sub_array_expr = std::make_uni...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `array_info`

```
import decimal_info;
import array_info;
import column_def;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `array_result`

```
                                    for (auto row : tensor_array) {
                                        auto row_array_result = row.get_array();
 ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `attrib_name`

```
                    // variable name
                    const std::string &attrib_name = data_block->GetValue(0, row).ToString();
                   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `attrib_value`

```
                    // variable value
                    const std::string &attrib_value = data_block->GetValue(1, row).ToString();
                 ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `auto`

```
        const size_t dimension = std::stoull(tokens[1]);
        const auto &etype = tokens[2];
        EmbeddingDataType e_data_type;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `BigIntT`

```
                            auto commit_value = commit_column->GetValueByIndex(row_idx);
                            snapshot_obj["commit"] = commit_v...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `BuildConstantExprFromJson`

```
                    default: {
                        default_expr = BuildConstantExprFromJson(val.raw_json());
                        break;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `BuildConstantSparseExprFromJson`

```
                        default_expr =
                            BuildConstantSparseExprFromJson(val.raw_json(), dynamic_cast<const SparseInfo *>(co...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `bfloat16`

```
            e_data_type = EmbeddingDataType::kElemFloat16;
        } else if (etype == "bfloat16") {
            e_data_type = EmbeddingDataType::kEle...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `big_int`

```
                    Value value = data_block->GetValue(1, 0);
                    json_response["deleted_rows"] = value.value_.big_int;
              ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `bigint`

```
            i_data_type = EmbeddingDataType::kElemInt32;
        } else if (itype == "bigint" || itype == "int64") {
            i_data_type = Embeddi...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `bit`

```
            e_data_type = EmbeddingDataType::kElemBFloat16;
        } else if (etype == "bit") {
            e_data_type = EmbeddingDataType::kElemBit...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `blob`

```
// oatpp example
// https://github.com/oatpp/example-server-stop/blob/master/src/App_StopSimple.cpp

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `block`

```
import :defer_op;
import :data_block;
import :data_table;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `block_id`

```
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < block_rows; ++block_id) {
   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `block_idx`

```

                for (size_t block_idx = 0; block_idx < blocks_count; ++block_idx) {
                    auto data_block = result_table->GetDataBlockB...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `block_rows`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `blocks`

```
                    }
                    json_response["blocks"].push_back(json_block);
                }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `blocks_count`

```
            if (result_table != nullptr) {
                size_t blocks_count = result_table->DataBlockCount();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `body_info`

```
        // get create option
        std::string body_info = request->readBodyToString();
        simdjson::padded_string json_pad(body_info);
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `body_info_str`

```

        std::string body_info_str = request->readBodyToString();
        simdjson::padded_string json_pad(body_info_str);
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `bool`

```
                if (simdjson::value val; doc["header"].get(val) == simdjson::SUCCESS) {
                    export_options.header_ = val.get<bool>();
...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `bool_value`

```
                            auto const_expr = std::make_unique<ConstantExpr>(LiteralType::kBoolean);
                            const_expr->bool_valu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `bool_value_`

```
                            auto const_expr = std::make_unique<ConstantExpr>(LiteralType::kBoolean);
                            const_expr->bool_valu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `boolean`

```
                    switch (value.type()) {
                        case simdjson::json_type::boolean: {
                            // Generate const...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `break`

```
                            BuildConstantSparseExprFromJson(val.raw_json(), dynamic_cast<const SparseInfo *>(column_type->type_info().get()));
       ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `buffer`

```
        HTTPStatus http_status;
        QueryResult result = infinity->Query("show buffer");

```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## C

### `CODE_200`

```
            json_response["error_code"] = 0;
            http_status = HTTPStatus::CODE_200;
        } else {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CODE_400`

```
            json_response["error_msg"] = "Snapshot name is required";
            http_status = HTTPStatus::CODE_400;
            return ResponseFacto...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CODE_500`

```
            json_response["error_msg"] = result.ErrorMsg();
            http_status = HTTPStatus::CODE_500;
        }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CREATE`

```
                json_response["error_code"] = 3074;
                json_response["error_msg"] = "'CREATE OPTION' field value should be string type";
...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Call`

```

        // Call Infinity API to list snapshots
        QueryResult result = infinity->ListSnapshots();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Check`

```

                            // Check for FDE function call
                            if (simdjson::value fde_func; value_obj["function"].get(fde_fu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Column`

```

std::pair<std::shared_ptr<DataType>, infinity::Status> ParseColumnType(const std::span<const std::string> tokens, std::string_view json_sv) {
    sim...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ColumnCount`

```
                auto row_count = data_block->row_count();
                auto column_cnt = result.result_table_->ColumnCount();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ColumnDef`

```

infinity::Status ParseColumnDefs(std::string_view json_sv, std::vector<ColumnDef *> &column_definitions) {
    simdjson::padded_string json_pad(json_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ColumnExpr`

```
                        } else {
                            auto *expr = new ColumnExpr();
                            expr->names_.emplace_back(colu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CompactTable`

```

class CompactTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CompactTableHandler`

```

class CompactTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ConflictType`

```
                if (option == "ignore_if_exists") {
                    options.conflict_type_ = ConflictType::kIgnore;
                } else if (opt...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ConstantExpr`

```
                    default: {
                        default_expr = BuildConstantExprFromJson(val.raw_json());
                        break;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ConstraintType`

```
        if (column_type) {
            std::set<ConstraintType> constraints;
            if (simdjson::array array; element["constraints"].get(array) ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Convert`

```

            // Convert QueryResult to JSON format
            nlohmann::json snapshots_array = nlohmann::json::array();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CopyFileType`

```
            if (file_type_str == "csv") {
                export_options.copy_file_type_ = CopyFileType::kCSV;
            } else if (file_type_str ==...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Create`

```

class CreateDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateDatabase`

```

class CreateDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateDatabaseHandler`

```

class CreateDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateDatabaseOptions`

```

        CreateDatabaseOptions options;
        if (simdjson::value val; doc["create_option"].get(val) == simdjson::SUCCESS) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateDatabaseSnapshot`

```

class CreateDatabaseSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateDatabaseSnapshotHandler`

```

class CreateDatabaseSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateIndex`

```

class CreateIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateIndexHandler`

```

class CreateIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateIndexOptions`

```

        CreateIndexOptions options;
        if (simdjson::value val; doc["create_option"].get(val) == simdjson::SUCCESS) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateSystemSnapshot`

```

class CreateSystemSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateSystemSnapshotHandler`

```

class CreateSystemSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateTable`

```

class CreateTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateTableHandler`

```

class CreateTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateTableOptions`

```

        CreateTableOptions options;
        if (simdjson::value val; doc["create_option"].get(val) == simdjson::SUCCESS) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateTableSnapshot`

```

class CreateTableSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `CreateTableSnapshotHandler`

```

class CreateTableSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `c_str`

```
                            auto const_expr = std::make_unique<ConstantExpr>(LiteralType::kString);
                            const_expr->str_value_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `call`

```

                            // Check for FDE function call
                            if (simdjson::value fde_func; value_obj["function"].get(fde_fu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `can`

```
                                    json_response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
                                    json_respo...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `cannot`

```
                                json_response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
                                json_response["err...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `case`

```
                switch (column_type->type()) {
                    case LogicalType::kSparse: {
                        default_expr =
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `catch`

```
            column_type = std::move(result_type);
        } catch (std::exception &e) {
            return infinity::Status::ParserError("type syntax ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `check`

```

                            // check array type
                            if (simdjson::value val_arr; value_obj.count_fields() == 1 && value_obj["...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `chunk`

```
        auto segment_id = std::strtoll(request->getPathVariable("segment_id").get()->c_str(), nullptr, 0);
        auto chunk_id = std::strtoll(reques...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `chunk_id`

```
        auto segment_id = std::strtoll(request->getPathVariable("segment_id").get()->c_str(), nullptr, 0);
        auto chunk_id = std::strtoll(reques...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `class`

```

class ListDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `clause`

```
            simdjson::document doc = parser.iterate(json_pad);
            auto update_clause = doc["update"];

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `clear`

```
            auto result = infinity->CreateTable(database_name, table_name, column_definitions, table_constraint, options);
            column_definiti...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `code`

```
            }
            json_response["error_code"] = 0;
            http_status = HTTPStatus::CODE_200;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `col`

```
import :query_options;
import :column_vector;
import :infinity_context;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `col_def`

```
            }
            auto *col_def = new ColumnDef(column_id++, column_type, column_name, constraints, table_comment, default_expr);
            ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column`

```
import :query_options;
import :column_vector;
import :infinity_context;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_cnt`

```
                auto row_count = data_block->row_count();
                auto column_cnt = result.result_table_->ColumnCount();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_def`

```
import array_info;
import column_def;
import internal_types;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_def_ptr`

```

        std::vector<ColumnDef *> column_def_ptrs;
        DeferFn defer_free_column_def_ptrs([&]() {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_def_ptrs`

```

        std::vector<ColumnDef *> column_def_ptrs;
        DeferFn defer_free_column_def_ptrs([&]() {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_definitions`

```

infinity::Status ParseColumnDefs(std::string_view json_sv, std::vector<ColumnDef *> &column_definitions) {
    simdjson::padded_string json_pad(json_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_defs`

```
        }
        std::vector<std::shared_ptr<ColumnDef>> column_defs;
        for (auto &column_def_ptr : column_def_ptrs) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_expr`

```
import function_expr;
import column_expr;
import type_info;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_id`

```
    simdjson::document doc = parser.iterate(json_pad);
    for (size_t column_id = 0; auto element : doc.get_array()) {
        std::string_view eleme...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_name`

```
        std::string_view element_sv = element.raw_json();
        std::string column_name;
        if (simdjson::value val; element["name"].get(val) !...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_name_`

```
                auto insert_one_row = std::make_unique<InsertRowExpr>();
                for (std::set<std::string> column_name_set; auto field : elem...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_name_set`

```
                auto insert_one_row = std::make_unique<InsertRowExpr>();
                for (std::set<std::string> column_name_set; auto field : elem...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_names`

```

        std::vector<std::string> column_names;
        for (auto column : doc["column_names"].get_array()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_type`

```
    simdjson::document doc = parser.iterate(json_pad);
    std::shared_ptr<DataType> column_type;
    if (tokens.empty()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_value`

```
                        const std::string &column_name = result.result_table_->GetColumnNameById(col);
                        const std::string &colu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_vector`

```
import :query_options;
import :column_vector;
import :infinity_context;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `column_vectors`

```
                        // Extract snapshot name (column 0)
                        auto &name_column = data_block->column_vectors[0];
               ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `columns`

```
            std::string file_path = doc["file_path"].get<std::string>();
            std::vector<ParsedExpr *> *export_columns{nullptr};
            D...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `columns_`

```
                    }
                    insert_one_row->columns_.emplace_back(key);
                    auto value = field.value();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `command_statement`

```
import constant_expr;
import command_statement;
import knn_expr;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `comment`

```

            std::string table_comment;
            if (simdjson::value val; element["comment"].get(val) == simdjson::SUCCESS) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `commit`

```

                        // Extract commit timestamp (column 3)
                        auto &commit_column = data_block->column_vectors[3];
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `commit_column`

```
                        // Extract commit timestamp (column 3)
                        auto &commit_column = data_block->column_vectors[3];
          ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `commit_timestamp`

```
                                    create_time = value;
                                } else if (key == "commit_timestamp") {
                     ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `commit_ts`

```
                std::string snapshot_name_value, scope, create_time, size;
                i64 commit_ts = 0;

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `commit_value`

```
                        if (commit_column->data_type()->type() == LogicalType::kBigInt) {
                            auto commit_value = commit_colum...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `compact`

```
    router->route("PUT", "/databases/{database_name}/tables/{table_name}/docs", std::make_shared<UpdateHandler>());
    router->route("PUT", "/databas...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `compare_exchange_strong`

```
        auto expected = HTTPServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, HTTPServerStatus::kStarting)) {
           ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `config`

```
            json_response["error_code"] = 0;
            DataBlock *data_block = result.result_table_->GetDataBlockById(0).get(); // Assume the config...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `config_name`

```
                Value name_value = data_block->GetValue(0, row);
                const std::string &config_name = name_value.ToString();
             ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `config_value`

```
                Value value = data_block->GetValue(1, row);
                const std::string &config_value = value.ToString();
                json_r...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `configs`

```
    // config
    router->route("GET", "/configs", std::make_shared<ShowConfigsHandler>());
    router->route("GET", "/configs/{config_name}", std::ma...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `conflict_type_`

```
                if (option == "ignore_if_exists") {
                    options.conflict_type_ = ConflictType::kIgnore;
                } else if (opt...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `connection_handler_`

```
    connection_provider_ = HttpConnectionProvider::createShared({ip_address, port, WebAddress::IP_4});
    connection_handler_ = HttpConnectionHandler...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `connection_provider_`

```

    connection_provider_ = HttpConnectionProvider::createShared({ip_address, port, WebAddress::IP_4});
    connection_handler_ = HttpConnectionHandle...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `consists`

```
                    for (size_t row_idx = 0; row_idx < row_count; row_idx += 2) {
                        // Each pair consists of a key row and a val...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `const`

```

import constant_expr;
import command_statement;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `const_expr`

```
                            // Generate constant expression
                            auto const_expr = std::make_unique<ConstantExpr>(LiteralType::...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `const_expr_2`

```

                                        std::unique_ptr<ConstantExpr> const_expr_2 = {};
                                        for (auto sub_sub_va...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `const_expr_3`

```

                                                    std::unique_ptr<ConstantExpr> const_expr_3 = {};
                                                ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `const_sparse_expr`

```
                            }
                            std::unique_ptr<ConstantExpr> const_sparse_expr = {};
                            if (value_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `constant`

```

import constant_expr;
import command_statement;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `constant_expr`

```

import constant_expr;
import command_statement;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `constraint`

```
        if (column_type) {
            std::set<ConstraintType> constraints;
            if (simdjson::array array; element["constraints"].get(array) ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `constraint_json`

```
            if (simdjson::array array; element["constraints"].get(array) == simdjson::SUCCESS) {
                for (auto constraint_json : array) {
...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `constraints`

```
        if (column_type) {
            std::set<ConstraintType> constraints;
            if (simdjson::array array; element["constraints"].get(array) ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `copy_file_type_`

```
            if (file_type_str == "csv") {
                export_options.copy_file_type_ = CopyFileType::kCSV;
            } else if (file_type_str ==...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `count_elements`

```

            if (!(doc.type() == simdjson::json_type::array && doc.count_elements() > 0)) {
                json_response["error_code"] = ErrorCode::k...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `count_fields`

```
                            // check array type
                            if (simdjson::value val_arr; value_obj.count_fields() == 1 && value_obj["a...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `cpp`

```
// oatpp example
// https://github.com/oatpp/example-server-stop/blob/master/src/App_StopSimple.cpp

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `create`

```
import expression_parser_result;
import create_index_info;
import statement_common;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `create_index_info`

```
import expression_parser_result;
import create_index_info;
import statement_common;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `create_option`

```
        simdjson::document doc = parser.iterate(json_pad);
        std::string option = doc["create_option"].get<std::string>();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `create_time`

```
                            export_columns->emplace_back(expr);
                        } else if (column_name == "_create_timestamp") {
             ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `create_timestamp`

```
                            export_columns->emplace_back(expr);
                        } else if (column_name == "_create_timestamp") {
             ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `cstring`

```

#include <cstring>

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `csv`

```
            ToLower(file_type_str);
            if (file_type_str == "csv") {
                export_options.copy_file_type_ = CopyFileType::kCSV;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `current`

```
    // admin
    router->route("POST", "/admin/node/current", std::make_shared<AdminSetNodeRoleHandler>());
    router->route("GET", "/admin/variables...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## D

### `DELETE`

```
    router->route("POST", "/databases/{database_name}", std::make_shared<CreateDatabaseHandler>());
    router->route("DELETE", "/databases/{database_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DML`

```

    // DML
    router->route("PUT", "/databases/{database_name}/tables/{table_name}", std::make_shared<ImportHandler>());
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DQL`

```

    // DQL
    router->route("GET", "/databases/{database_name}/tables/{table_name}/docs", std::make_shared<SelectHandler>());
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DROP`

```
                json_response["error_code"] = 3075;
                json_response["error_msg"] = "'DROP OPTION' field value should be string type";
  ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DataBlock`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DataBlockCount`

```
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
            for (size_t block_id = 0; block_id < ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DataType`

```

std::pair<std::shared_ptr<DataType>, infinity::Status> ParseColumnType(const std::span<const std::string> tokens, std::string_view json_sv) {
    sim...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DecimalInfo`

```
    } else if (tokens[0] == "decimal") {
        auto type_info = DecimalInfo::Make(doc["precision"].get<i64>(), doc["scale"].get<i64>());
        col...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DeferFn`

```
        auto infinity = Infinity::RemoteConnect();
        DeferFn defer_fn([&]() { infinity->RemoteDisconnect(); });

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Delete`

```

class DeleteHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DeleteHandler`

```

class DeleteHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropColumns`

```

class DropColumnsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropColumnsHandler`

```

class DropColumnsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropDatabase`

```

class DropDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropDatabaseHandler`

```

class DropDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropDatabaseOptions`

```
        simdjson::document doc = parser.iterate(json_pad);
        DropDatabaseOptions options;
        if (simdjson::value val; doc["drop_option"].ge...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropIndex`

```

class DropIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropIndexHandler`

```

class DropIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropIndexOptions`

```
        http_status = HTTPStatus::CODE_500;
        DropIndexOptions options{ConflictType::kInvalid};

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropSnapshot`

```

class DropSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropSnapshotHandler`

```

class DropSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropTable`

```

class DropTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropTableHandler`

```

class DropTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DropTableOptions`

```

        DropTableOptions options;
        if (simdjson::value val; doc["drop_option"].get(val) == simdjson::SUCCESS) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DumpIndex`

```

class DumpIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `DumpIndexHandler`

```

class DumpIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Duplicate`

```
                    if (const auto [_, success] = column_name_set.insert(key); !success) {
                        json_response["error_code"] = Error...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Duplicated`

```
                        json_response["error_code"] = ErrorCode::kDuplicateColumnName;
                        json_response["error_msg"] = fmt::forma...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `d_data_type`

```
        const auto &itype = tokens[3];
        EmbeddingDataType d_data_type;
        EmbeddingDataType i_data_type;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `data`

```
import :defer_op;
import :data_block;
import :data_table;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `data_block`

```
import :defer_op;
import :data_block;
import :data_table;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `data_body`

```

        std::string data_body = request->readBodyToString();
        try {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `data_table`

```
import :data_block;
import :data_table;
import :value;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `data_type`

```
import update_statement;
import data_type;

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `database`

```
                    const std::string &db_name = value.GetVarchar();
                    json_response["databases"].push_back(db_name);
              ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `database_name`

```
        // get database name
        std::string database_name = request->getPathVariable("database_name");

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `databases`

```
                    const std::string &db_name = value.GetVarchar();
                    json_response["databases"].push_back(db_name);
              ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `db_comment`

```

        std::string db_comment;
        if (simdjson::value val; doc["comment"].get(val) == simdjson::SUCCESS) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `db_name`

```
                    Value value = data_block->GetValue(0, i);
                    const std::string &db_name = value.GetVarchar();
                   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `decide`

```
                                json_response["error_code"] = ErrorCode::kInvalidEmbeddingDataType;
                                json_response["err...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `decimal`

```
import sparse_info;
import decimal_info;
import array_info;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `decimal_info`

```
import sparse_info;
import decimal_info;
import array_info;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `default`

```

            std::shared_ptr<ParsedExpr> default_expr{nullptr};
            if (simdjson::value val; element["default"].get(val) == simdjson::SUCCESS)...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `default_expr`

```

            std::shared_ptr<ParsedExpr> default_expr{nullptr};
            if (simdjson::value val; element["default"].get(val) == simdjson::SUCCESS)...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `defer_fn`

```
        auto infinity = Infinity::RemoteConnect();
        DeferFn defer_fn([&]() { infinity->RemoteDisconnect(); });

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `defer_fn_column_def`

```
        std::vector<TableConstraint *> table_constraint;
        DeferFn defer_fn_column_def([&]() {
            for (auto &column_def : column_defini...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `defer_free_column_def_ptrs`

```
        std::vector<ColumnDef *> column_def_ptrs;
        DeferFn defer_free_column_def_ptrs([&]() {
            for (auto &column_def_ptr : column_de...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `defer_free_integer_array`

```
                        infinity::ConstantExpr *const_expr = nullptr;
                        DeferFn defer_free_integer_array([&]() {
               ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `defer_free_update_expr`

```
            std::vector<UpdateExpr *> *update_expr_array = new std::vector<UpdateExpr *>();
            DeferFn defer_free_update_expr_array([&]() {
 ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `defer_free_update_expr_array`

```
            std::vector<UpdateExpr *> *update_expr_array = new std::vector<UpdateExpr *>();
            DeferFn defer_free_update_expr_array([&]() {
 ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `defer_op`

```
import :status;
import :defer_op;
import :data_block;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `definitions`

```

infinity::Status ParseColumnDefs(std::string_view json_sv, std::vector<ColumnDef *> &column_definitions) {
    simdjson::padded_string json_pad(json_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `delete`

```
            for (auto &column_def : column_definitions) {
                delete column_def;
                column_def = nullptr;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `delete_timestamp`

```
                            export_columns->emplace_back(expr);
                        } else if (column_name == "_delete_timestamp") {
             ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `deleted_rows`

```
                    Value value = data_block->GetValue(1, 0);
                    json_response["deleted_rows"] = value.value_.big_int;
              ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `delimiter`

```
                }
                if (simdjson::value val; doc["delimiter"].get(val) == simdjson::SUCCESS) {
                    std::string delimiter...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `delimiter_`

```
                    }
                    export_options.delimiter_ = delimiter[0];
                } else {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `description`

```
                for (auto &element : json_res["tables"]) {
                    json_response[element["name"]] = element["description"];
              ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `destroy`

```

    WebEnvironment::destroy();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `details`

```

        // Call Infinity API to show snapshot details
        QueryResult result = infinity->ShowSnapshot(snapshot_name);
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `dim_const_expr`

```
                                    // Parse target dimension
                                    auto dim_const_expr = std::make_unique<ConstantExpr>...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `dim_result`

```
                                    auto tensor_data_result = value_obj["tensor_data"].get_array();
                                    auto target_di...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `dimension`

```
        }
        const size_t dimension = std::stoull(tokens[1]);
        const auto &etype = tokens[2];
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::shared_ptr<DataType> column_type;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `docs`

```
    router->route("PUT", "/databases/{database_name}/tables/{table_name}", std::make_shared<ImportHandler>());
    router->route("POST", "/databases/{...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::shared_ptr<DataType> column_type;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `does`

```
                json_response["error_code"] = ErrorCode::kNoSuchSystemVar;
                json_response["error_msg"] = fmt::format("variable does not...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `double`

```
            e_data_type = EmbeddingDataType::kElemFloat;
        } else if (etype == "double" || etype == "float64") {
            e_data_type = Embed...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `double_array_`

```
                                                                }
                                                                const_expr_3->double...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `double_sparse_array_`

```
                                        if (const_sparse_expr->literal_type_ == LiteralType::kDoubleSparseArray) {
                                   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `double_value`

```
                                    auto const_expr = std::make_unique<ConstantExpr>(LiteralType::kDouble);
                                    const_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `double_value_`

```
                                    auto const_expr = std::make_unique<ConstantExpr>(LiteralType::kDouble);
                                    const_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `drop`

```

        // get drop option
        HTTPStatus http_status;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `drop_option`

```
        DropDatabaseOptions options;
        if (simdjson::value val; doc["drop_option"].get(val) == simdjson::SUCCESS) {
            if (val.is_strin...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `dtype`

```
        const size_t dimension = std::stoull(tokens[1]);
        const auto &dtype = tokens[2];
        const auto &itype = tokens[3];
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `dump`

```
        }
        return ResponseFactory::createResponse(http_status, json_response.dump());
    }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `dynamic_cast`

```
                        default_expr =
                            BuildConstantSparseExprFromJson(val.raw_json(), dynamic_cast<const SparseInfo *>(co...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## E

### `Each`

```
                    for (size_t row_idx = 0; row_idx < row_count; row_idx += 2) {
                        // Each pair consists of a key row and a val...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Embedding`

```
        const auto &etype = tokens[2];
        EmbeddingDataType e_data_type;
        if (etype == "int" || etype == "integer" || etype == "int32") {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `EmbeddingDataType`

```
        const auto &etype = tokens[2];
        EmbeddingDataType e_data_type;
        if (etype == "int" || etype == "integer" || etype == "int32") {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `EmbeddingInfo`

```
        }
        auto type_info = EmbeddingInfo::Make(e_data_type, dimension);
        auto logical_type_v = LogicalType::kInvalid;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Empty`

```
    if (tokens.empty()) {
        return {nullptr, infinity::Status::ParserError("Empty column type")};
    } else if (tokens[0] == "vector" || tokens...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Error`

```
    if (tokens.empty()) {
        return {nullptr, infinity::Status::ParserError("Empty column type")};
    } else if (tokens[0] == "vector" || tokens...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ErrorCode`

```
        } else {
            json_response["error_code"] = result.ErrorCode();
            json_response["error_msg"] = result.ErrorMsg();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ErrorMsg`

```
            json_response["error_code"] = result.ErrorCode();
            json_response["error_msg"] = result.ErrorMsg();
            http_status = HT...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Expect`

```
        if (fields.type() != simdjson::json_type::array) {
            infinity::Status status = infinity::Status::InvalidColumnDefinition("Expect jso...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Explain`

```

class ExplainHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ExplainHandler`

```

class ExplainHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Export`

```

class ExportTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ExportOptions`

```
            simdjson::document doc = parser.iterate(json_pad);
            ExportOptions export_options;

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ExportTableHandler`

```

class ExportTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ExprParser`

```
                std::unique_ptr<ExpressionParserResult> expr_parsed_result = std::make_unique<ExpressionParserResult>();
                ExprParser ex...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ExpressionParserResult`

```
            if (filter_string != "") {
                std::unique_ptr<ExpressionParserResult> expr_parsed_result = std::make_unique<ExpressionParserR...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Extract`

```

                        // Extract snapshot name (column 0)
                        auto &name_column = data_block->column_vectors[0];
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `e_data_type`

```
        const auto &etype = tokens[2];
        EmbeddingDataType e_data_type;
        if (etype == "int" || etype == "integer" || etype == "int32") {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `each`

```
                // The ShowSnapshot result has key-value pairs in alternating rows
                // We need to extract the values for each field
   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `element`

```
    } else if (tokens[0] == "array") {
        auto [element_type, stat] = ParseColumnType(tokens.subspan<1>(), doc.raw_json());
        if (!stat.ok(...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `element_sv`

```
    for (size_t column_id = 0; auto element : doc.get_array()) {
        std::string_view element_sv = element.raw_json();
        std::string column_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `element_type`

```
    } else if (tokens[0] == "array") {
        auto [element_type, stat] = ParseColumnType(tokens.subspan<1>(), doc.raw_json());
        if (!stat.ok(...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `elements`

```

            if (!(doc.type() == simdjson::json_type::array && doc.count_elements() > 0)) {
                json_response["error_code"] = ErrorCode::k...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `else`

```
        return {nullptr, infinity::Status::ParserError("Empty column type")};
    } else if (tokens[0] == "vector" || tokens[0] == "multivector" || to...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `emplace_back`

```
            auto *col_def = new ColumnDef(column_id++, column_type, column_name, constraints, table_comment, default_expr);
            column_definit...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `empty`

```
    std::shared_ptr<DataType> column_type;
    if (tokens.empty()) {
        return {nullptr, infinity::Status::ParserError("Empty column type")};
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `err_status`

```
        try {
            auto [result_type, err_status] = ParseColumnType(tokens, element_sv);
            if (!err_status.ok()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `error`

```
        if (tokens.size() != 3) {
            return {nullptr, infinity::Status::ParserError("vector / multivector / tensor / tensorarray type syntax ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `error_code`

```
            }
            json_response["error_code"] = 0;
            http_status = HTTPStatus::CODE_200;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `error_msg`

```
            json_response["error_code"] = result.ErrorCode();
            json_response["error_msg"] = result.ErrorMsg();
            http_status = HT...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `etype`

```
        const size_t dimension = std::stoull(tokens[1]);
        const auto &etype = tokens[2];
        EmbeddingDataType e_data_type;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `example`

```

// oatpp example
// https://github.com/oatpp/example-server-stop/blob/master/src/App_StopSimple.cpp
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `exception`

```
import :value;
import :infinity_exception;
import :query_result;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `exist`

```
                std::string option = val.get<std::string>();
                if (option == "ignore_if_exists") {
                    options.conflict_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `expected`

```
    {
        auto expected = HTTPServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, HTTPServerStatus::kStarting)) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `export_columns`

```
            std::string file_path = doc["file_path"].get<std::string>();
            std::vector<ParsedExpr *> *export_columns{nullptr};
            D...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `export_options`

```
            simdjson::document doc = parser.iterate(json_pad);
            ExportOptions export_options;

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `expr_parsed_result`

```
            if (filter_string != "") {
                std::unique_ptr<ExpressionParserResult> expr_parsed_result = std::make_unique<ExpressionParserR...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## F

### `FDE`

```

                            // Check for FDE function call
                            if (simdjson::value fde_func; value_obj["function"].get(fde_fu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Field`

```
                json_response["error_code"] = ErrorCode::kInvalidCommand;
                json_response["error_msg"] = "Field 'role' is required";
   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Fill`

```

                // Fill the JSON object
                snapshot_obj["name"] = snapshot_name_value;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ForceCheckpoint`

```
        HTTPStatus http_status;
        QueryResult result = infinity->ForceCheckpoint();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ForceGlobalCheckpointHandler`

```

class ForceGlobalCheckpointHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `FunctionExpr`

```
                        if (column_name == "_row_id") {
                            auto *expr = new FunctionExpr();
                            expr-...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## G

### `GET`

```
    // database
    router->route("GET", "/databases", std::make_shared<ListDatabaseHandler>());
    router->route("POST", "/databases/{database_name}...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Generate`

```
                        case simdjson::json_type::boolean: {
                            // Generate constant expression
                            a...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Get`

```
            for (size_t block_id = 0; block_id < block_rows; ++block_id) {
                DataBlock *data_block = result.result_table_->GetDataBlockB...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `GetColumnNameById`

```
                        Value value = data_block->GetValue(col, row);
                        const std::string &column_name = result.result_table_->G...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `GetDataBlockById`

```
            for (size_t block_id = 0; block_id < block_rows; ++block_id) {
                DataBlock *data_block = result.result_table_->GetDataBlockB...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `GetValue`

```
                for (int i = 0; i < row_count; ++i) {
                    Value value = data_block->GetValue(0, i);
                    const std::str...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `GetValueByIndex`

```
                        if (name_column->data_type()->type() == LogicalType::kVarchar) {
                            auto varchar_value = name_column-...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `GetVarchar`

```
                    Value value = data_block->GetValue(0, i);
                    const std::string &db_name = value.GetVarchar();
                   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## H

### `HTTP`

```
        nlohmann::json json_response;
        HTTPStatus http_status;
        if (result.IsOk()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HTTPSearch`

```

        HTTPSearch::Process(infinity.get(), database_name, table_name, data_body, http_status, json_response);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HTTPServer`

```

std::thread HTTPServer::Start(const std::string &ip_address, u16 port) {
    {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HTTPServerStatus`

```
    {
        auto expected = HTTPServerStatus::kStopped;
        if (!status_.compare_exchange_strong(expected, HTTPServerStatus::kStarting)) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HTTPStatus`

```
        nlohmann::json json_response;
        HTTPStatus http_status;
        if (result.IsOk()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Http`

```

class ListDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HttpConnectionHandler`

```
    connection_provider_ = HttpConnectionProvider::createShared({ip_address, port, WebAddress::IP_4});
    connection_handler_ = HttpConnectionHandler...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HttpConnectionProvider`

```

    connection_provider_ = HttpConnectionProvider::createShared({ip_address, port, WebAddress::IP_4});
    connection_handler_ = HttpConnectionHandle...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HttpRequestHandler`

```

class ListDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `HttpRouter`

```

    std::shared_ptr<HttpRouter> router = HttpRouter::createShared();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## I

### `IP_4`

```

    connection_provider_ = HttpConnectionProvider::createShared({ip_address, port, WebAddress::IP_4});
    connection_handler_ = HttpConnectionHandle...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Import`

```

class ImportHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ImportHandler`

```

class ImportHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ImportOptions`

```
            simdjson::document doc = parser.iterate(json_pad);
            ImportOptions import_options;

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `IncomingRequest`

```
public:
    std::shared_ptr<OutgoingResponse> handle(const std::shared_ptr<IncomingRequest> &request) final {
        auto infinity = Infinity::Remote...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `IndexInfo`

```

        auto index_info = new IndexInfo();
        DeferFn release_index_info([&]() {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `IndexType`

```
                    ToUpper(version_str);
                    index_info->index_type_ = IndexInfo::StringToIndexType(version_str);
                   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Infinity`

```
    std::shared_ptr<OutgoingResponse> handle(const std::shared_ptr<IncomingRequest> &request) final {
        auto infinity = Infinity::RemoteConnect(...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `InitParameter`

```
            ToLower(index_info->column_name_);
            auto index_param_list = new std::vector<InitParameter *>();
            DeferFn release_ind...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Insert`

```

class InsertHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `InsertHandler`

```

class InsertHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `InsertRowExpr`

```
            }
            auto *insert_rows = new std::vector<InsertRowExpr *>();
            DeferFn free_insert_rows([&]() {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Invalid`

```
        } else {
            return {nullptr, infinity::Status::InvalidEmbeddingDataType(etype)};
        }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `InvalidColumnDefinition`

```
        if (simdjson::value val; element["name"].get(val) != simdjson::SUCCESS || !val.is_string()) {
            return infinity::Status::InvalidColu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `InvalidEmbeddingDataType`

```
        } else {
            return {nullptr, infinity::Status::InvalidEmbeddingDataType(etype)};
        }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `IsError`

```
                expr_parser.Parse(filter_string, expr_parsed_result.get());
                if (expr_parsed_result->IsError() || expr_parsed_result->e...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `IsOk`

```
        HTTPStatus http_status;
        if (result.IsOk()) {
            size_t block_rows = result.result_table_->DataBlockCount();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## J

### `JSON`

```
            } else if (file_type_str == "jsonl") {
                export_options.copy_file_type_ = CopyFileType::kJSONL;
            } else if (file_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ListDatabaseHandler`

```

class ListDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ListDatabases`

```

        auto result = infinity->ListDatabases();
        nlohmann::json json_response;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ListSnapshots`

```

class ListSnapshotsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ListSnapshotsHandler`

```

class ListSnapshotsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ListTableHandler`

```

class ListTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ListTableIndexes`

```

class ListTableIndexesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ListTableIndexesHandler`

```

class ListTableIndexesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `LiteralType`

```
                            // Generate constant expression
                            auto const_expr = std::make_unique<ConstantExpr>(LiteralType::...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `LogicalType`

```
        auto type_info = EmbeddingInfo::Make(e_data_type, dimension);
        auto logical_type_v = LogicalType::kInvalid;
        if (tokens[0] == "v...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## M

### `Make`

```
        }
        auto type_info = EmbeddingInfo::Make(e_data_type, dimension);
        auto logical_type_v = LogicalType::kInvalid;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## N

### `Name`

```
        if (simdjson::value val; element["name"].get(val) != simdjson::SUCCESS || !val.is_string()) {
            return infinity::Status::InvalidColu...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Node`

```

class AdminShowCurrentNodeHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Not`

```
        } else {
            return infinity::Status::NotSupport(
                fmt::format("{} type is not supported yet.", std::string(static_cast...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `NotSupport`

```
        } else {
            return infinity::Status::NotSupport(
                fmt::format("{} type is not supported yet.", std::string(static_cast...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## O

### `OPTION`

```
                json_response["error_code"] = 3074;
                json_response["error_msg"] = "'CREATE OPTION' field value should be string type";
...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Only`

```

                    // Only one block
                    DataBlock *data_block = result.result_table_->GetDataBlockById(0).get();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Optimize`

```

class OptimizeIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `OptimizeIndexHandler`

```

class OptimizeIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `OutgoingResponse`

```
public:
    std::shared_ptr<OutgoingResponse> handle(const std::shared_ptr<IncomingRequest> &request) final {
        auto infinity = Infinity::Remote...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## P

### `POST`

```
    router->route("GET", "/databases", std::make_shared<ListDatabaseHandler>());
    router->route("POST", "/databases/{database_name}", std::make_sha...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `PUT`

```
    // DML
    router->route("PUT", "/databases/{database_name}/tables/{table_name}", std::make_shared<ImportHandler>());
    router->route("POST", "/...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Parse`

```

std::pair<std::shared_ptr<DataType>, infinity::Status> ParseColumnType(const std::span<const std::string> tokens, std::string_view json_sv) {
    sim...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ParseColumnDefs`

```

infinity::Status ParseColumnDefs(std::string_view json_sv, std::vector<ColumnDef *> &column_definitions) {
    simdjson::padded_string json_pad(json_...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ParseColumnType`

```

std::pair<std::shared_ptr<DataType>, infinity::Status> ParseColumnType(const std::span<const std::string> tokens, std::string_view json_sv) {
    sim...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ParsedExpr`

```

            std::shared_ptr<ParsedExpr> default_expr{nullptr};
            if (simdjson::value val; element["default"].get(val) == simdjson::SUCCESS)...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ParserError`

```
    if (tokens.empty()) {
        return {nullptr, infinity::Status::ParserError("Empty column type")};
    } else if (tokens[0] == "vector" || tokens...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Process`

```

        HTTPSearch::Process(infinity.get(), database_name, table_name, data_body, http_status, json_response);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## Q

### `Query`

```
                auto table_name = request->getPathVariable("table_name");
                const QueryResult result = infinity->Delete(database_name, t...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `QueryResult`

```
                auto table_name = request->getPathVariable("table_name");
                const QueryResult result = infinity->Delete(database_name, t...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## R

### `RemoteConnect`

```
    std::shared_ptr<OutgoingResponse> handle(const std::shared_ptr<IncomingRequest> &request) final {
        auto infinity = Infinity::RemoteConnect(...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RemoteDisconnect`

```
        auto infinity = Infinity::RemoteConnect();
        DeferFn defer_fn([&]() { infinity->RemoteDisconnect(); });

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RenameTable`

```

class RenameTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RenameTableHandler`

```

class RenameTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ResponseFactory`

```
        }
        return ResponseFactory::createResponse(http_status, json_response.dump());
    }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RestoreDatabaseSnapshot`

```

class RestoreDatabaseSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RestoreDatabaseSnapshotHandler`

```

class RestoreDatabaseSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RestoreSystemSnapshot`

```

class RestoreSystemSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RestoreSystemSnapshotHandler`

```

class RestoreSystemSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RestoreTableSnapshot`

```

class RestoreTableSnapshotHandler final : public HttpRequestHandler {

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `RestoreTableSnapshotHandler`

```

class RestoreTableSnapshotHandler final : public HttpRequestHandler {

```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## S

### `SET`

```
    router->route("GET", "/variables/global/{variable_name}", std::make_shared<ShowGlobalVariableHandler>());
    router->route("SET", "/variables/glo...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `STATUS_RUNNING`

```
    connection_provider_->stop();
    if (server_->getStatus() == WebServer::STATUS_RUNNING) {
        server_->stop();
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SUCCESS`

```
        std::string column_name;
        if (simdjson::value val; element["name"].get(val) != simdjson::SUCCESS || !val.is_string()) {
            ret...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SelectHandler`

```

class SelectHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SetConfigHandler`

```

class SetConfigHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SetGlobalVariableHandler`

```

class SetGlobalVariableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SetScope`

```

        auto result = infinity->ShowVariables(SetScope::kGlobal);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SetSessionVariableHandler`

```

class SetSessionVariableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SetVariableOrConfig`

```
                        bool bool_value = var_value.get<bool>();
                        result = infinity->SetVariableOrConfig(var_name, bool_value, ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowBlock`

```

class ShowBlocksListHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowBlockColumn`

```

class ShowBlockColumnHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowBlockColumnHandler`

```

class ShowBlockColumnHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowBlockDetailHandler`

```

class ShowBlockDetailHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowBlocks`

```

class ShowBlocksListHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowBlocksListHandler`

```

class ShowBlocksListHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowBufferHandler`

```

class ShowBufferHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowColumns`

```

        auto result = infinity->ShowColumns(database_name, table_name);
        nlohmann::json json_response;
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowConfig`

```

class ShowConfigsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowConfigHandler`

```

class ShowConfigHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowConfigs`

```

class ShowConfigsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowConfigsHandler`

```

class ShowConfigsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowDatabase`

```

class ShowDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowDatabaseHandler`

```

class ShowDatabaseHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowFilesHandler`

```

class ShowFilesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowFilesInObject`

```
        HTTPStatus http_status;
        QueryResult result = infinity->ShowFilesInObject();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowGlobalVariableHandler`

```

class ShowGlobalVariableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowGlobalVariablesHandler`

```

class ShowGlobalVariablesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowIndex`

```

        auto result = infinity->ShowIndex(database_name, table_name, index_name);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowIndexChunk`

```
        auto chunk_id = std::strtoll(request->getPathVariable("chunk_id").get()->c_str(), nullptr, 0);
        auto result = infinity->ShowIndexChunk(...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowIndexSegment`

```

        auto result = infinity->ShowIndexSegment(database_name, table_name, index_name, segment_id);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowLogs`

```

class ShowLogsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowLogsHandler`

```

class ShowLogsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowMemIndexHandler`

```

class ShowMemIndexHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowMemory`

```

class ShowMemoryHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowMemoryAllocations`

```

class ShowMemoryAllocationsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowMemoryAllocationsHandler`

```

class ShowMemoryAllocationsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowMemoryHandler`

```

class ShowMemoryHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowMemoryObjects`

```

class ShowMemoryObjectsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowMemoryObjectsHandler`

```

class ShowMemoryObjectsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowObject`

```

class ShowObjectsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowObjectHandler`

```

class ShowObjectHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowObjects`

```

class ShowObjectsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowObjectsHandler`

```

class ShowObjectsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowProfilesHandler`

```

class ShowProfilesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowQueriesHandler`

```

class ShowQueriesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowQueryHandler`

```

class ShowQueryHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSegment`

```

class ShowSegmentDetailHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSegmentDetailHandler`

```

class ShowSegmentDetailHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSegments`

```

class ShowSegmentsListHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSegmentsListHandler`

```

class ShowSegmentsListHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSessionVariableHandler`

```

class ShowSessionVariableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSessionVariablesHandler`

```

class ShowSessionVariablesHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSnapshot`

```

class ShowSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowSnapshotHandler`

```

class ShowSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTable`

```
        std::string database_name = request->getPathVariable("database_name");
        auto result = infinity->ShowTables(database_name);
        nloh...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTableColumnsHandler`

```

class ShowTableColumnsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTableHandler`

```

class ShowTableHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTableIndexChunkHandler`

```

class ShowTableIndexChunkHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTableIndexDetailHandler`

```

class ShowTableIndexDetailHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTableIndexSegmentHandler`

```

class ShowTableIndexSegmentHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTables`

```
        std::string database_name = request->getPathVariable("database_name");
        auto result = infinity->ShowTables(database_name);
        nloh...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTransactionHandler`

```

class ShowTransactionHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowTransactionsHandler`

```

class ShowTransactionsHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowVariable`

```

        auto result = infinity->ShowVariables(SetScope::kGlobal);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ShowVariables`

```

        auto result = infinity->ShowVariables(SetScope::kGlobal);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Shutdown`

```

void HTTPServer::Shutdown() {
    {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Snapshot`

```

class CreateTableSnapshotHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Sparse`

```
        }
        auto type_info = SparseInfo::Make(d_data_type, i_data_type, dimension, SparseStoreType::kSort);
        column_type = std::make_shar...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SparseInfo`

```
        }
        auto type_info = SparseInfo::Make(d_data_type, i_data_type, dimension, SparseStoreType::kSort);
        column_type = std::make_shar...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SparseStoreType`

```
        }
        auto type_info = SparseInfo::Make(d_data_type, i_data_type, dimension, SparseStoreType::kSort);
        column_type = std::make_shar...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SplitStrByComma`

```
        std::vector<std::string> tokens;
        tokens = infinity::SplitStrByComma(value_type);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Start`

```

std::thread HTTPServer::Start(const std::string &ip_address, u16 port) {
    {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Status`

```

std::pair<std::shared_ptr<DataType>, infinity::Status> ParseColumnType(const std::span<const std::string> tokens, std::string_view json_sv) {
    sim...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `StringDeserialize`

```
    } else if (tokens.size() == 1) {
        column_type = DataType::StringDeserialize(tokens[0]);
    } else {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `StringToConstraintType`

```
                    ToLower(constraint);
                    constraints.insert(StringToConstraintType(constraint));
                }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `StringToIndexType`

```
                    ToUpper(version_str);
                    index_info->index_type_ = IndexInfo::StringToIndexType(version_str);
                   ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `SubArrayArray`

```
                                        if (const_expr == nullptr) {
                                            const_expr = std::make_unique<Constan...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## T

### `TableConstraint`

```
        std::vector<ColumnDef *> column_definitions;
        std::vector<TableConstraint *> table_constraint;
        DeferFn defer_fn_column_def([&](...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `The`

```
                size_t blocks_count = result_table->DataBlockCount();
                // The ShowSnapshot result has key-value pairs in alternating ro...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ToLower`

```
        }
        ToLower(value_type);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ToString`

```
        // get create option
        std::string body_info = request->readBodyToString();
        simdjson::padded_string json_pad(body_info);
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `ToUpper`

```
                    std::string version_str = value;
                    ToUpper(version_str);
                    index_info->index_type_ = IndexInfo...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Type`

```

std::pair<std::shared_ptr<DataType>, infinity::Status> ParseColumnType(const std::span<const std::string> tokens, std::string_view json_sv) {
    sim...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## U

### `URL`

```

        // Get snapshot name from URL path parameter
        std::string snapshot_name = request->getPathVariable("snapshot_name");
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `UnrecoverableError`

```
            } else {
                UnrecoverableError("ShowConfig: unsupported config value type.");
            }
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Unsupported`

```
                                    json_response["error_code"] = ErrorCode::kInvalidJsonFormat;
                                    json_response["er...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Update`

```

class UpdateHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `UpdateExpr`

```

            std::vector<UpdateExpr *> *update_expr_array = new std::vector<UpdateExpr *>();
            DeferFn defer_free_update_expr_array([&]() {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `UpdateHandler`

```

class UpdateHandler final : public HttpRequestHandler {
public:
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## V

### `Validate`

```
        std::string snapshot_name = request->getPathVariable("snapshot_name");
        // Validate snapshot name
        if (snapshot_name.empty()) {
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Value`

```
                for (int i = 0; i < row_count; ++i) {
                    Value value = data_block->GetValue(0, i);
                    const std::str...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `WebAddress`

```

    connection_provider_ = HttpConnectionProvider::createShared({ip_address, port, WebAddress::IP_4});
    connection_handler_ = HttpConnectionHandle...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `WebEnvironment`

```
    }
    WebEnvironment::init();

```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `WebServer`

```

    server_ = std::make_shared<WebServer>(connection_provider_, connection_handler_);

```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


## _

### `_create_timestamp`

```
                            export_columns->emplace_back(expr);
                        } else if (column_name == "_create_timestamp") {
             ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `_delete_timestamp`

```
                            export_columns->emplace_back(expr);
                        } else if (column_name == "_delete_timestamp") {
             ...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)

### `_row_id`

```
                        ToLower(column_name);
                        if (column_name == "_row_id") {
                            auto *expr = new Fun...
```

[↑ Back to docs](http_server_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
