# Keywords Index: infinity_thrift_service_impl.cpp

**Source:** `src/network/infinity_thrift_service_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `AddColumns`

```

void InfinityThriftService::AddColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AddColumnsRequest &request) {
    st...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `AddColumnsRequest`

```

void InfinityThriftService::AddColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AddColumnsRequest &request) {
    st...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `AdminShowCurrentNode`

```

    auto result = infinity->AdminShowCurrentNode();

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `AlterIndex`

```

void InfinityThriftService::AlterIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AlterIndexRequest &request) {
    au...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `AlterIndexOptions`

```

AlterIndexOptions InfinityThriftService::GetParsedAlterIndexOptionFromProto(const infinity_thrift_rpc::AlterIndexOptions &options) {
    AlterIndexOp...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `AlterIndexRequest`

```

void InfinityThriftService::AlterIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::AlterIndexRequest &request) {
    au...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Analyze`

```
    switch (type) {
        case infinity_thrift_rpc::ExplainType::Analyze:
            return ExplainType::kAnalyze;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Array`

```
        case infinity_thrift_rpc::LogicType::Tensor:
        case infinity_thrift_rpc::LogicType::TensorArray:
        case infinity_thrift_rpc::Logic...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ArrayInfo`

```
            const auto element_data_type = GetColumnTypeFromProto(*type.physical_type.array_type.element_data_type);
            auto array_info = inf...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ArrayT`

```
            std::shared_ptr<infinity_thrift_rpc::DataType> element_thrift_type_shared{std::move(element_thrift_type_unique)};
            infinity_thr...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ArrayType`

```
            std::shared_ptr<infinity_thrift_rpc::DataType> element_thrift_type_shared{std::move(element_thrift_type_unique)};
            infinity_thr...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Ast`

```
            return ExplainType::kAnalyze;
        case infinity_thrift_rpc::ExplainType::Ast:
            return ExplainType::kAst;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `actual`

```
    if (column_count != all_column_vectors.size()) {
        ProcessStatus(response, Status::ColumnCountMismatch(fmt::format("expect: {}, actual: {}",...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `alias_`

```
    if (result) {
        result->alias_ = expr.alias_name;
    }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `alias_name`

```
    if (result) {
        result->alias_ = expr.alias_name;
    }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `all_column_vectors`

```
                                            std::shared_ptr<TableDef> table_def,
                                            std::vector<infinity_thri...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `alter_index_option`

```

    auto alter_index_option = GetParsedAlterIndexOptionFromProto(request.alter_index_options);

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `alter_index_options`

```

    auto alter_index_option = GetParsedAlterIndexOptionFromProto(request.alter_index_options);

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `alternating`

```
        size_t blocks_count = result.result_table_->DataBlockCount();
        // The ShowSnapshot result has key-value pairs in alternating rows
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `append`

```
    const i32 element_cnt = element_cnt_u;
    output_str.append(reinterpret_cast<const char *>(&element_cnt), sizeof(i32));
    const auto &element_t...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `arg`

```
    parsed_expr->func_name_ = function_expr.function_name;
    std::vector<ParsedExpr *> *arguments;
    arguments = new std::vector<ParsedExpr *>();
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `args`

```

    for (auto &args : function_expr.arguments) {
        arguments->emplace_back(GetParsedExprFromProto(status, args));
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `argument`

```
    parsed_expr->func_name_ = function_expr.function_name;
    std::vector<ParsedExpr *> *arguments;
    arguments = new std::vector<ParsedExpr *>();
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `arguments`

```
    parsed_expr->func_name_ = function_expr.function_name;
    std::vector<ParsedExpr *> *arguments;
    arguments = new std::vector<ParsedExpr *>();
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `arguments_`

```

    parsed_expr->arguments_ = arguments;
    return parsed_expr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `array_data_ptr`

```
    }
    auto *array_data_ptr = reinterpret_cast<const ArrayT *>(column_vector->data());
    std::string dst;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `array_info`

```
import sparse_info;
import array_info;
import in_expr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `array_type`

```
        case infinity_thrift_rpc::LogicType::Array: {
            const auto element_data_type = GetColumnTypeFromProto(*type.physical_type.array_type...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `asc`

```
    }
    if (expr.asc) {
        order_by_expr->type_ = OrderType::kAsc;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `auto`

```
std::pair<const char *, Status> ClientVersions::GetVersionByIndex(i64 version_index) {
    auto iter = client_version_map_.find(version_index);
    if...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `BFloat16`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kFloat16);
        case infinity_thrift_rpc::LogicType::BFloat16:
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `BFloat16T`

```
        auto ptr_double = (double *)(embedding_data.bf16_array_value.data());
        auto ptr_bfloat16 = (BFloat16T *)(embedding_data.bf16_array_valu...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `BMP`

```
            return IndexType::kEMVB;
        case infinity_thrift_rpc::IndexType::BMP:
            return IndexType::kBMP;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `BVECS`

```
            return {CopyFileType::kCSR, Status::OK()};
        case infinity_thrift_rpc::CopyFileType::BVECS:
            return {CopyFileType::kBVECS...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `BigInt`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kInteger);
        case infinity_thrift_rpc::LogicType::BigInt:
       ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `BigIntT`

```
                    auto commit_value = commit_column->GetValueByIndex(row_idx);
                    snapshot_info.__set_commit(commit_value.GetValue<...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Boolean`

```
    switch (type.logic_type) {
        case infinity_thrift_rpc::LogicType::Boolean:
            return std::make_shared<infinity::DataType>(infinity:...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `bf16_array_value`

```
        return {(void *)embedding_data.f16_array_value.data(), embedding_data.f16_array_value.size(), Status::OK()};
    } else if (embedding_data.__i...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `big_int`

```
            Value value = data_block->GetValue(1, 0);
            response.deleted_rows = value.value_.big_int;
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `block_count`

```
            Value value = data_block->GetValue(0, 4);
            response.block_count = value.value_.big_int;
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `block_id`

```

    const QueryResult result = infinity->ShowBlock(request.db_name, request.table_name, request.segment_id, request.block_id);
    if (result.IsOk())...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `block_idx`

```
    size_t blocks_count = result.result_table_->DataBlockCount();
    for (size_t block_idx = 0; block_idx < blocks_count; ++block_idx) {
        auto...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `blocks_count`

```
                                              std::vector<infinity_thrift_rpc::ColumnField> &columns) {
    size_t blocks_count = result.result_table_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `bool`

```
            auto parsed_expr = new ConstantExpr(LiteralType::kBoolean);
            parsed_expr->bool_value_ = expr.bool_value;
            return par...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `bool_value`

```
            auto parsed_expr = new ConstantExpr(LiteralType::kBoolean);
            parsed_expr->bool_value_ = expr.bool_value;
            return par...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `bool_value_`

```
            auto parsed_expr = new ConstantExpr(LiteralType::kBoolean);
            parsed_expr->bool_value_ = expr.bool_value;
            return par...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `boolean`

```
        } else if (value.type().type() == LogicalType::kBoolean) {
            response.config_value.bool_value = value.value_.boolean;
            re...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `both`

```

    // Validate that either embedding_data or query_embedding_expr is provided, but not both
    bool has_embedding_data = expr.__isset.embedding_dat...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `break`

```
            create_database_opts.conflict_type_ = ConflictType::kIgnore;
            break;
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `buffer_`

```
    for (size_t index = 0; index < row_count; ++index) {
        const char c = column_vector->buffer_->GetCompactBit(index) ? 1 : 0;
        dst.push...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CSR`

```
            return {CopyFileType::kFVECS, Status::OK()};
        case infinity_thrift_rpc::CopyFileType::CSR:
            return {CopyFileType::kCSR, ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CSV`

```
    switch (copy_file_type) {
        case infinity_thrift_rpc::CopyFileType::CSV:
            return {CopyFileType::kCSV, Status::OK()};
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Cleanup`

```

void InfinityThriftService::Cleanup(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) {
    auto [inf...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Clear`

```

u32 InfinityThriftService::ClearSessionMap() {
    std::lock_guard lock(infinity_session_map_mutex_);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ClearSessionMap`

```

u32 InfinityThriftService::ClearSessionMap() {
    std::lock_guard lock(infinity_session_map_mutex_);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ClientVersionMismatch`

```

        Status status3 = Status::ClientVersionMismatch(expected_version_ptr, request_version_ptr);
        response.__set_error_code(static_cast<i64>...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ClientVersions`

```

ClientVersions::ClientVersions() {
    client_version_map_[1] = std::string("0.2.0.dev2");
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnArray`

```
        case LogicalType::kArray:
            return infinity_thrift_rpc::ColumnType::ColumnArray;
        default: {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnBFloat16`

```
        case LogicalType::kBFloat16:
            return infinity_thrift_rpc::ColumnType::ColumnBFloat16;
        case LogicalType::kVarchar:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnBool`

```
        case LogicalType::kBoolean:
            return infinity_thrift_rpc::ColumnType::ColumnBool;
        case LogicalType::kTinyInt:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnCount`

```
        auto &columns = response.column_fields;
        columns.resize(result.result_table_->ColumnCount());
        ProcessDataBlocks(result, respons...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnCountMismatch`

```
    if (column_count != all_column_vectors.size()) {
        ProcessStatus(response, Status::ColumnCountMismatch(fmt::format("expect: {}, actual: {}",...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnDate`

```
        case LogicalType::kDate:
            return infinity_thrift_rpc::ColumnType::ColumnDate;
        case LogicalType::kTime:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnDateTime`

```
        case LogicalType::kDateTime:
            return infinity_thrift_rpc::ColumnType::ColumnDateTime;
        case LogicalType::kTimestamp:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnDef`

```
void InfinityThriftService::CreateTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableRequest &request) {
    s...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnEmbedding`

```
        case LogicalType::kEmbedding:
            return infinity_thrift_rpc::ColumnType::ColumnEmbedding;
        case LogicalType::kMultiVector:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnExpr`

```
        } else {
            ColumnExpr *expr = new ColumnExpr();
            expr->names_.emplace_back(column_name);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnField`

```
                                              infinity_thrift_rpc::SelectResponse &response,
                                              std::vector...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnFloat16`

```
        case LogicalType::kFloat16:
            return infinity_thrift_rpc::ColumnType::ColumnFloat16;
        case LogicalType::kBFloat16:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnFloat32`

```
        case LogicalType::kFloat:
            return infinity_thrift_rpc::ColumnType::ColumnFloat32;
        case LogicalType::kDouble:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnFloat64`

```
        case LogicalType::kDouble:
            return infinity_thrift_rpc::ColumnType::ColumnFloat64;
        case LogicalType::kFloat16:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnInt16`

```
        case LogicalType::kSmallInt:
            return infinity_thrift_rpc::ColumnType::ColumnInt16;
        case LogicalType::kInteger:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnInt32`

```
        case LogicalType::kInteger:
            return infinity_thrift_rpc::ColumnType::ColumnInt32;
        case LogicalType::kBigInt:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnInt64`

```
        case LogicalType::kBigInt:
            return infinity_thrift_rpc::ColumnType::ColumnInt64;
        case LogicalType::kFloat:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnInt8`

```
        case LogicalType::kTinyInt:
            return infinity_thrift_rpc::ColumnType::ColumnInt8;
        case LogicalType::kSmallInt:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnInterval`

```
        case LogicalType::kInterval:
            return infinity_thrift_rpc::ColumnType::ColumnInterval;
        case LogicalType::kArray:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnInvalid`

```
    }
    return infinity_thrift_rpc::ColumnType::ColumnInvalid;
}
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnMultiVector`

```
        case LogicalType::kMultiVector:
            return infinity_thrift_rpc::ColumnType::ColumnMultiVector;
        case LogicalType::kTensor:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnRowID`

```
        case LogicalType::kRowID:
            return infinity_thrift_rpc::ColumnType::ColumnRowID;
        case LogicalType::kSparse:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnSparse`

```
        case LogicalType::kSparse:
            return infinity_thrift_rpc::ColumnType::ColumnSparse;
        case LogicalType::kDate:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnTensor`

```
        case LogicalType::kTensor:
            return infinity_thrift_rpc::ColumnType::ColumnTensor;
        case LogicalType::kTensorArray:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnTensorArray`

```
        case LogicalType::kTensorArray:
            return infinity_thrift_rpc::ColumnType::ColumnTensorArray;
        case LogicalType::kRowID:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnTime`

```
        case LogicalType::kTime:
            return infinity_thrift_rpc::ColumnType::ColumnTime;
        case LogicalType::kDateTime:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnTimestamp`

```
        case LogicalType::kTimestamp:
            return infinity_thrift_rpc::ColumnType::ColumnTimestamp;
        case LogicalType::kInterval:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnType`

```
std::tuple<ColumnDef *, Status> InfinityThriftService::GetColumnDefFromProto(const infinity_thrift_rpc::ColumnDef &column_def) {
    auto column_def_d...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnVarchar`

```
        case LogicalType::kVarchar:
            return infinity_thrift_rpc::ColumnType::ColumnVarchar;
        case LogicalType::kEmbedding:
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ColumnVector`

```
                                                     size_t row_count,
                                                     const std::shared_ptr<Colu...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Command`

```

void InfinityThriftService::Command(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommandRequest &request) {
    auto [in...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CommandRequest`

```

void InfinityThriftService::Command(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommandRequest &request) {
    auto [in...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CommonRequest`

```

void InfinityThriftService::Disconnect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) {
    if (au...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CommonResponse`

```

void InfinityThriftService::Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) {
    i64 requ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Compact`

```

void InfinityThriftService::Compact(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CompactRequest &request) {
    auto [in...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CompactRequest`

```

void InfinityThriftService::Compact(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CompactRequest &request) {
    auto [in...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ConflictType`

```
        case infinity_thrift_rpc::CreateConflict::Ignore: {
            create_database_opts.conflict_type_ = ConflictType::kIgnore;
            break...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Connect`

```

void InfinityThriftService::Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) {
    i64 requ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ConnectRequest`

```

void InfinityThriftService::Connect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ConnectRequest &request) {
    i64 requ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ConstantExpr`

```

ConstantExpr *InfinityThriftService::GetConstantFromProto(Status &status, const infinity_thrift_rpc::ConstantExpr &expr) {
    switch (expr.literal_t...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Constraint`

```

    auto result = infinity->CreateTable(request.db_name, request.table_name, column_defs, std::vector<TableConstraint *>(), create_table_opts);
    P...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ConstraintType`

```

    auto constraints = std::set<ConstraintType>();

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Content`

```
    }
    LOG_TRACE(fmt::format("THRIFT: Command Type: {}, Test Command Content: {}", request.command_type, request.test_command_content));
    if (re...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CopyFileType`

```

std::tuple<CopyFileType, Status> InfinityThriftService::GetCopyFileType(infinity_thrift_rpc::CopyFileType::type copy_file_type) {
    switch (copy_fi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Cosine`

```
            return KnnDistanceType::kL2;
        case infinity_thrift_rpc::KnnDistanceType::Cosine:
            return KnnDistanceType::kCosine;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateConflict`

```
    switch (request.create_option.conflict_type) {
        case infinity_thrift_rpc::CreateConflict::Ignore: {
            create_database_opts.confli...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateDatabase`

```

void InfinityThriftService::CreateDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateDatabaseRequest &request) ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateDatabaseOptions`

```
void InfinityThriftService::CreateDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateDatabaseRequest &request) {...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateDatabaseRequest`

```

void InfinityThriftService::CreateDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateDatabaseRequest &request) ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateDatabaseSnapshot`

```

void InfinityThriftService::CreateDatabaseSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                                   ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateDatabaseSnapshotRequest`

```
void InfinityThriftService::CreateDatabaseSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                                   c...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateIndex`

```

void InfinityThriftService::CreateIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateIndexRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateIndexOptions`

```
void InfinityThriftService::CreateIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateIndexRequest &request) {
    C...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateIndexRequest`

```

void InfinityThriftService::CreateIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateIndexRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateSystemSnapshot`

```

void InfinityThriftService::CreateSystemSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                                 cons...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateSystemSnapshotRequest`

```
void InfinityThriftService::CreateSystemSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                                 const...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateTable`

```

void InfinityThriftService::CreateTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateTableOptions`

```

    CreateTableOptions create_table_opts;
    switch (request.create_option.conflict_type) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateTableRequest`

```

void InfinityThriftService::CreateTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateTableSnapshot`

```
// Snapshot operations
void InfinityThriftService::CreateTableSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CreateTableSnapshotRequest`

```
void InfinityThriftService::CreateTableSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                                const i...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `CurlyBracketsArray`

```
        }
        case infinity_thrift_rpc::LiteralType::CurlyBracketsArray: {
            auto parsed_expr = std::make_unique<ConstantExpr>(LiteralTy...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `c_str`

```
    }
    return {iter->second.c_str(), Status::OK()};
}
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `case`

```
    switch (request.create_option.conflict_type) {
        case infinity_thrift_rpc::CreateConflict::Ignore: {
            create_database_opts.confli...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `catch`

```
        }
    } catch (const std::exception &e) {
        response.__set_error_code((i64)(ErrorCode::kUnexpectedError));
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `char`

```

std::pair<const char *, Status> ClientVersions::GetVersionByIndex(i64 version_index) {
    auto iter = client_version_map_.find(version_index);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `child_expr`

```
            parsed_expr->curly_brackets_array_.reserve(expr.curly_brackets_array.size());
            for (const auto &child_expr : expr.curly_bracket...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `child_parsed_expr`

```
            for (const auto &child_expr : expr.curly_brackets_array) {
                const auto child_parsed_expr = GetConstantFromProto(status, chi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `chrono`

```
    // ++count_;
    // auto start1 = std::chrono::steady_clock::now();

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `clear`

```
    const auto session_count = infinity_session_map_.size();
    infinity_session_map_.clear();
    return session_count;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `client_version`

```
ClientVersions::ClientVersions() {
    client_version_map_[1] = std::string("0.2.0.dev2");
    client_version_map_[2] = std::string("0.2.0.dev3");
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## D

### `DECLARE_HANDLE_ARRAY_TYPE_RECURSIVELY`

```

#define DECLARE_HANDLE_ARRAY_TYPE_RECURSIVELY(TYPE)                                                                                                  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DataBlock`

```
        columns.resize(result.result_table_->ColumnCount());
        ProcessDataBlocks(result, response, columns);
    } else {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DataBlockCount`

```
                                              std::vector<infinity_thrift_rpc::ColumnField> &columns) {
    size_t blocks_count = result.result_table_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DataSize`

```
        const auto sparse_info = dynamic_cast<const SparseInfo *>(data_type.type_info().get());
        const auto data_size = sparse_info->DataSize(n...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DataType`

```
    if (column_def_data_type_ptr->type() == infinity::LogicalType::kInvalid) {
        return {nullptr, Status::InvalidDataType()};
    }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DataTypeToProtoColumnType`

```

infinity_thrift_rpc::ColumnType::type InfinityThriftService::DataTypeToProtoColumnType(const std::shared_ptr<DataType> &data_type) {
    switch (data...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DataTypeToProtoDataType`

```

std::unique_ptr<infinity_thrift_rpc::DataType> InfinityThriftService::DataTypeToProtoDataType(const std::shared_ptr<DataType> &data_type) {
    switc...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Date`

```
        }
        case infinity_thrift_rpc::LogicType::Date: {
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kDate);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DateTime`

```
        }
        case infinity_thrift_rpc::LogicType::DateTime: {
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kDat...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Decimal`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kHugeInt);
        case infinity_thrift_rpc::LogicType::Decimal:
      ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DeferFn`

```
    std::vector<InsertRowExpr *> *insert_rows = new std::vector<InsertRowExpr *>();
    DeferFn delete_insert_rows([&insert_rows] {
        if (insert...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Delete`

```

void InfinityThriftService::Delete(infinity_thrift_rpc::DeleteResponse &response, const infinity_thrift_rpc::DeleteRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DeleteRequest`

```

void InfinityThriftService::Delete(infinity_thrift_rpc::DeleteResponse &response, const infinity_thrift_rpc::DeleteRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DeleteResponse`

```

void InfinityThriftService::Delete(infinity_thrift_rpc::DeleteResponse &response, const infinity_thrift_rpc::DeleteRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Dimension`

```
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_expr->embedding_data_type_);
        // Dimension will be determ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Disconnect`

```

void InfinityThriftService::Disconnect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) {
    if (au...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DiskAnn`

```
            return IndexType::kBMP;
        case infinity_thrift_rpc::IndexType::DiskAnn:
            return IndexType::kDiskAnn;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Double`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kFloat);
        case infinity_thrift_rpc::LogicType::Double:
         ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DoubleArray`

```
        }
        case infinity_thrift_rpc::LiteralType::DoubleArray: {
            auto parsed_expr = new ConstantExpr(LiteralType::kDoubleArray);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DoubleTensor`

```
        }
        case infinity_thrift_rpc::LiteralType::DoubleTensor: {
            auto parsed_expr = new ConstantExpr(LiteralType::kSubArrayArray);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DoubleTensorArray`

```
        }
        case infinity_thrift_rpc::LiteralType::DoubleTensorArray: {
            auto parsed_expr = new ConstantExpr(LiteralType::kSubArrayAr...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropColumns`

```

void InfinityThriftService::DropColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropColumnsRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropColumnsRequest`

```

void InfinityThriftService::DropColumns(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropColumnsRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropConflict`

```
    switch (request.drop_option.conflict_type) {
        case infinity_thrift_rpc::DropConflict::Ignore: {
            drop_database_opts.conflict_typ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropDatabase`

```

void InfinityThriftService::DropDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropDatabaseRequest &request) {

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropDatabaseOptions`

```

    DropDatabaseOptions drop_database_opts;
    switch (request.drop_option.conflict_type) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropDatabaseRequest`

```

void InfinityThriftService::DropDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropDatabaseRequest &request) {

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropIndex`

```

void InfinityThriftService::DropIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropIndexRequest &request) {
    Drop...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropIndexOptions`

```
void InfinityThriftService::DropIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropIndexRequest &request) {
    DropI...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropIndexRequest`

```

void InfinityThriftService::DropIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropIndexRequest &request) {
    Drop...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropSnapshot`

```

void InfinityThriftService::DropSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropSnapshotRequest &request) {
  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropSnapshotRequest`

```

void InfinityThriftService::DropSnapshot(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropSnapshotRequest &request) {
  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropTable`

```

void InfinityThriftService::DropTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropTableRequest &request) {
    auto...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropTableOptions`

```

    DropTableOptions drop_table_opts;
    switch (request.drop_option.conflict_type) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DropTableRequest`

```

void InfinityThriftService::DropTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DropTableRequest &request) {
    auto...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DumpIndex`

```

void InfinityThriftService::DumpIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DumpIndexRequest &request) {
    auto...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `DumpIndexRequest`

```

void InfinityThriftService::DumpIndex(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::DumpIndexRequest &request) {
    auto...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## E

### `EMVB`

```
            return IndexType::kSecondary;
        case infinity_thrift_rpc::IndexType::EMVB:
            return IndexType::kEMVB;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Each`

```
            for (size_t row_idx = 0; row_idx < row_count; row_idx += 2) {
                // Each pair consists of a key row and a value row
         ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElemSize`

```
        case LogicalType::kRowID: {
            if (const auto element_data_size = array_info->ElemSize(); element_data.size() != element_data_size * ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElemType`

```
            auto *array_info = static_cast<const ArrayInfo *>(data_type->type_info().get());
            const auto &element_type = array_info->ElemTy...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementBFloat16`

```
            return EmbeddingDataType::kElemFloat16;
        case infinity_thrift_rpc::ElementType::ElementBFloat16:
            return EmbeddingDataTy...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementBit`

```
    switch (type) {
        case infinity_thrift_rpc::ElementType::ElementBit:
            return EmbeddingDataType::kElemBit;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementFloat16`

```
            return EmbeddingDataType::kElemDouble;
        case infinity_thrift_rpc::ElementType::ElementFloat16:
            return EmbeddingDataType...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementFloat32`

```
            return EmbeddingDataType::kElemInt64;
        case infinity_thrift_rpc::ElementType::ElementFloat32:
            return EmbeddingDataType:...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementFloat64`

```
            return EmbeddingDataType::kElemFloat;
        case infinity_thrift_rpc::ElementType::ElementFloat64:
            return EmbeddingDataType:...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementInt16`

```
            return EmbeddingDataType::kElemInt8;
        case infinity_thrift_rpc::ElementType::ElementInt16:
            return EmbeddingDataType::kE...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementInt32`

```
            return EmbeddingDataType::kElemInt16;
        case infinity_thrift_rpc::ElementType::ElementInt32:
            return EmbeddingDataType::k...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementInt64`

```
            return EmbeddingDataType::kElemInt32;
        case infinity_thrift_rpc::ElementType::ElementInt64:
            return EmbeddingDataType::k...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementInt8`

```
            return EmbeddingDataType::kElemUInt8;
        case infinity_thrift_rpc::ElementType::ElementInt8:
            return EmbeddingDataType::kE...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementType`

```

EmbeddingDataType InfinityThriftService::GetEmbeddingDataTypeFromProto(const infinity_thrift_rpc::ElementType::type &type) {
    switch (type) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ElementUInt8`

```
            return EmbeddingDataType::kElemBit;
        case infinity_thrift_rpc::ElementType::ElementUInt8:
            return EmbeddingDataType::kEl...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Embedding`

```
        case infinity_thrift_rpc::LogicType::MultiVector:
        case infinity_thrift_rpc::LogicType::Embedding: {
            const auto embedding_t...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingData`

```
        case infinity_thrift_rpc::LogicType::Embedding: {
            const auto embedding_type = GetEmbeddingDataTypeFromProto(type.physical_type.emb...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingDataType`

```
        case infinity_thrift_rpc::LogicType::Embedding: {
            const auto embedding_type = GetEmbeddingDataTypeFromProto(type.physical_type.emb...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
        }
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_expr->embedding_data_type_);
        // Dimension will...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingDataTypeToProtoElementType`

```
            embedding_type.__set_dimension(embedding_info->Dimension());
            embedding_type.__set_element_type(EmbeddingDataTypeToProtoElement...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingInfo`

```
            }
            auto embedding_info = EmbeddingInfo::Make(embedding_type, type.physical_type.embedding_type.dimension);
            infinity...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingSize`

```
    match_tensor_expr->dimension_ = dimension;
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_te...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingT`

```
        }
        knn_expr->embedding_data_type_str_ = EmbeddingT::EmbeddingDataType2String(knn_expr->embedding_data_type_);
        // Dimension will...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmbeddingType`

```
            auto data_type_proto = std::make_unique<infinity_thrift_rpc::DataType>();
            infinity_thrift_rpc::EmbeddingType embedding_type;
 ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `EmptySelectFields`

```
    if (request.__isset.select_list == false or request.select_list.empty()) {
        ProcessStatus(response, Status::EmptySelectFields());
        r...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Error`

```
        if (!status2.ok()) {
            UnrecoverableError(status2.message());
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ErrorCode`

```
    response.__set_session_id(infinity->GetSessionId());
    response.__set_error_code(static_cast<i64>(ErrorCode::kOk));
    LOG_TRACE(fmt::format("T...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ErrorMsg`

```
            response.__set_error_code((i64)(result.ErrorCode()));
            response.__set_error_msg(result.ErrorMsg());
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ErrorStr`

```
    if (!result.IsOk()) {
        response.__set_error_msg(result.ErrorStr());
        LOG_ERROR(fmt::format("{}: {}", error_header, result.ErrorStr()...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Explain`

```

void InfinityThriftService::Explain(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ExplainRequest &request) {
    auto [in...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ExplainRequest`

```

void InfinityThriftService::Explain(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ExplainRequest &request) {
    auto [in...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ExplainType`

```
    // Explain type
    auto explain_type = GetExplainTypeFromProto(request.explain_type);
    const QueryResult result = infinity->Explain(request.db...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Export`

```

void InfinityThriftService::Export(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ExportRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ExportOptions`

```

    ExportOptions export_options;
    export_options.copy_file_type_ = copy_file_type;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ExportRequest`

```

void InfinityThriftService::Export(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ExportRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Extract`

```

    // Extract snapshot data from result table
    if (result.result_table_ != nullptr) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## F

### `FDE`

```

    // Handle FDE function expression for query embedding
    if (expr.__isset.query_embedding_expr) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `FVECS`

```
            return {CopyFileType::kJSONL, Status::OK()};
        case infinity_thrift_rpc::CopyFileType::FVECS:
            return {CopyFileType::kFVE...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Float`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kDecimal);
        case infinity_thrift_rpc::LogicType::Float:
        ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Float16`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kDouble);
        case infinity_thrift_rpc::LogicType::Float16:
       ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Float16T`

```
        auto ptr_double = (double *)(embedding_data.f16_array_value.data());
        auto ptr_float16 = (Float16T *)(embedding_data.f16_array_value.da...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Flush`

```

void InfinityThriftService::Flush(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::FlushRequest &request) {
    auto [infini...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `FlushRequest`

```

void InfinityThriftService::Flush(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::FlushRequest &request) {
    auto [infini...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Fragment`

```
            return ExplainType::kOpt;
        case infinity_thrift_rpc::ExplainType::Fragment:
            return ExplainType::kFragment;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `FullText`

```
            return IndexType::kHnsw;
        case infinity_thrift_rpc::IndexType::FullText:
            return IndexType::kFullText;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `FunctionExpr`

```
            } else if (expr.type.__isset.function_expr) {
                parsed_expr = GetFunctionExprFromProto(constant_status, *expr.type.function_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `FusionExpr`

```
        for (size_t idx = 0; idx < fusion_expr_count; ++idx) {
            ParsedExpr *fusion_expr = GetFusionExprFromProto(request.search_expr.fusion...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## G

### `GenericMatchExpr`

```
            Status status;
            ParsedExpr *match_expr = GetGenericMatchExprFromProto(status, request.search_expr.match_exprs[idx]);
          ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetAndRemoveSessionID`

```
void InfinityThriftService::Disconnect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) {
    if (aut...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetArray`

```
    auto *array_info = dynamic_cast<const ArrayInfo *>(data_type.type_info().get());
    const auto [element_data, element_cnt_u] = column_vector->Get...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetColumnDefFromProto`

```
    for (auto &proto_column_def : request.column_defs) {
        auto [column_def, column_def_status] = GetColumnDefFromProto(proto_column_def);
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetColumnExprFromProto`

```

ColumnExpr *InfinityThriftService::GetColumnExprFromProto(const infinity_thrift_rpc::ColumnExpr &column_expr) {
    auto parsed_expr = new ColumnExpr...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetColumnTypeFromProto`

```
std::tuple<ColumnDef *, Status> InfinityThriftService::GetColumnDefFromProto(const infinity_thrift_rpc::ColumnDef &column_def) {
    auto column_def_d...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetCompactBit`

```
    for (size_t index = 0; index < row_count; ++index) {
        const char c = column_vector->buffer_->GetCompactBit(index) ? 1 : 0;
        dst.push...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetConstantFromProto`

```
            if (expr.type.__isset.constant_expr) {
                parsed_expr = GetConstantFromProto(constant_status, *expr.type.constant_expr);
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetConstraintTypeFromProto`

```
    for (auto constraint : column_def.constraints) {
        auto type = GetConstraintTypeFromProto(constraint);
        if (type == ConstraintType::k...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetCopyFileType`

```

std::tuple<CopyFileType, Status> InfinityThriftService::GetCopyFileType(infinity_thrift_rpc::CopyFileType::type copy_file_type) {
    switch (copy_fi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetDataBlockById`

```
    if (result.IsOk()) {
        std::shared_ptr<DataBlock> data_block = result.result_table_->GetDataBlockById(0);
        auto row_count = data_bloc...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetDatabase`

```

void InfinityThriftService::GetDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetDatabaseRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetDatabaseRequest`

```

void InfinityThriftService::GetDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetDatabaseRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetDistanceTypeFormProto`

```

    knn_expr->distance_type_ = GetDistanceTypeFormProto(expr.distance_type);
    if (knn_expr->distance_type_ == KnnDistanceType::kInvalid) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetEmbeddingDataTypeDataPtrFromProto`

```
    if (has_embedding_data) {
        auto [embedding_data_ptr, dimension, status2] = GetEmbeddingDataTypeDataPtrFromProto(expr.embedding_data);
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetEmbeddingDataTypeFromProto`

```
        case infinity_thrift_rpc::LogicType::Embedding: {
            const auto embedding_type = GetEmbeddingDataTypeFromProto(type.physical_type.emb...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetExplainTypeFromProto`

```
    // Explain type
    auto explain_type = GetExplainTypeFromProto(request.explain_type);
    const QueryResult result = infinity->Explain(request.db...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetFunctionExprFromProto`

```
            } else if (expr.type.__isset.function_expr) {
                parsed_expr = GetFunctionExprFromProto(constant_status, *expr.type.function_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetFusionExprFromProto`

```
        for (size_t idx = 0; idx < fusion_expr_count; ++idx) {
            ParsedExpr *fusion_expr = GetFusionExprFromProto(request.search_expr.fusion...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetGenericMatchExprFromProto`

```
            Status status;
            ParsedExpr *match_expr = GetGenericMatchExprFromProto(status, request.search_expr.match_exprs[idx]);
          ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetInExprFromProto`

```

InExpr *InfinityThriftService::GetInExprFromProto(Status &status, const infinity_thrift_rpc::InExpr &in_expr) {
    auto parsed_expr = std::make_uniq...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetIndexTypeFromProto`

```

    index_info_to_use->index_type_ = GetIndexTypeFromProto(request.index_info.index_type);
    if (index_info_to_use->index_type_ == IndexType::kInva...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetInfinityBySessionID`

```

    auto [infinity, status] = GetInfinityBySessionID(request.session_id);
    if (status.ok()) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetKnnExprFromProto`

```

KnnExpr *InfinityThriftService::GetKnnExprFromProto(Status &status, const infinity_thrift_rpc::KnnExpr &expr) {
    auto knn_expr = std::make_unique<...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetMatchExprFromProto`

```

MatchExpr *InfinityThriftService::GetMatchExprFromProto(Status &status, const infinity_thrift_rpc::MatchExpr &expr) {
    auto match_expr = std::make...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetMatchSparseExprFromProto`

```

MatchSparseExpr *InfinityThriftService::GetMatchSparseExprFromProto(Status &status, const infinity_thrift_rpc::MatchSparseExpr &expr) {
    auto matc...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetMatchTensorExprFromProto`

```

MatchTensorExpr *InfinityThriftService::GetMatchTensorExprFromProto(Status &status, const infinity_thrift_rpc::MatchTensorExpr &expr) {
    auto matc...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetMultiVector`

```
    const auto embedding_info = dynamic_cast<const EmbeddingInfo *>(data_type.type_info().get());
    const auto [raw_data, embedding_num] = column_ve...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetOrderByExprFromProto`

```
        for (auto &expr : request.order_by_list) {
            auto order_by_expr = GetOrderByExprFromProto(order_by_status, expr);
            DeferF...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetParsedAlterIndexOptionFromProto`

```

    auto alter_index_option = GetParsedAlterIndexOptionFromProto(request.alter_index_options);

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetParsedExprFromProto`

```
    for (auto &expr : request.select_list) {
        auto parsed_expr = GetParsedExprFromProto(parsed_expr_status, expr);
        DeferFn defer_fn4([&...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetSessionId`

```
    std::lock_guard<std::mutex> lock(infinity_session_map_mutex_);
    infinity_session_map_.emplace(infinity->GetSessionId(), infinity);
    response...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetSparseRaw`

```
        const auto idx_size = sparse_info->IndiceSize(nnz);
        auto [raw_data_ptr, raw_idx_ptr] = column_vector->buffer_->GetSparseRaw(data_value...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetTable`

```

void InfinityThriftService::GetTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetTableRequest &request) {
    auto [...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetTableRequest`

```

void InfinityThriftService::GetTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::GetTableRequest &request) {
    auto [...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetTensor`

```
    const auto embedding_info = dynamic_cast<const EmbeddingInfo *>(data_type.type_info().get());
    const auto [raw_data, embedding_num] = column_ve...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetTensorArray`

```
    const std::vector<std::pair<std::span<const char>, size_t>> tensor_data =
        column_vector->GetTensorArray(data_value, column_vector->buffer_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetUpdateExprFromProto`

```
        for (auto &update_expr : request.update_expr_array) {
            auto [parsed_expr, update_expr_status] = GetUpdateExprFromProto(update_expr)...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetValue`

```
            // delete row count
            Value value = data_block->GetValue(1, 0);
            response.deleted_rows = value.value_.big_int;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetValueByIndex`

```

                        auto key_value = key_column->GetValueByIndex(row_idx);
                        auto value_value = value_column->GetValueByInd...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetVarchar`

```
                Value value = data_block->GetValue(0, i);
                const auto &db_name = value.GetVarchar();
                response.db_names....
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetVarcharInner`

```
                                                       const std::shared_ptr<ColumnVector> &column_vector) {
    const std::span<const char> data = co...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `GetVersionByIndex`

```

std::pair<const char *, Status> ClientVersions::GetVersionByIndex(i64 version_index) {
    auto iter = client_version_map_.find(version_index);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## H

### `Hamming`

```
            return KnnDistanceType::kInnerProduct;
        case infinity_thrift_rpc::KnnDistanceType::Hamming:
            return KnnDistanceType::kHa...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Handle`

```

            // Handle different expression types
            if (expr.type.__isset.constant_expr) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleArrayType`

```
        case LogicalType::kArray: {
            HandleArrayType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleArrayTypeRecursively`

```
    template <>                                                                                                                                      \...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleBoolType`

```
        case LogicalType::kBoolean: {
            HandleBoolType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleColumnDef`

```

    HandleColumnDef(response, result.result_table_->ColumnCount(), result.result_table_->definition_ptr_, columns);
}
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleEmbeddingType`

```
        case LogicalType::kEmbedding: {
            HandleEmbeddingType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleMultiVectorType`

```
        case LogicalType::kMultiVector: {
            HandleMultiVectorType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandlePodType`

```
        case LogicalType::kDouble: {
            HandlePodType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleRowIDType`

```
        case LogicalType::kRowID: {
            HandleRowIDType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleSparseType`

```
        case LogicalType::kSparse: {
            HandleSparseType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleTensorArrayType`

```
        case LogicalType::kTensorArray: {
            HandleTensorArrayType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleTensorType`

```
        case LogicalType::kTensor: {
            HandleTensorType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleTimeRelatedTypes`

```
        case LogicalType::kInterval: {
            HandleTimeRelatedTypes(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HandleVarcharType`

```
        case LogicalType::kVarchar: {
            HandleVarcharType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Hnsw`

```
            return IndexType::kIVF;
        case infinity_thrift_rpc::IndexType::Hnsw:
            return IndexType::kHnsw;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `HugeInt`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kBigInt);
        case infinity_thrift_rpc::LogicType::HugeInt:
       ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## I

### `IVF`

```
    switch (type) {
        case infinity_thrift_rpc::IndexType::IVF:
            return IndexType::kIVF;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Ignore`

```
    switch (request.create_option.conflict_type) {
        case infinity_thrift_rpc::CreateConflict::Ignore: {
            create_database_opts.confli...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Import`

```
        default: {
            return {CopyFileType::kInvalid, Status::ImportFileFormatError("Not implemented yet")};
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ImportFileFormatError`

```
        default: {
            return {CopyFileType::kInvalid, Status::ImportFileFormatError("Not implemented yet")};
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ImportOptions`

```

    ImportOptions import_options;
    import_options.copy_file_type_ = copy_file_type;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ImportRequest`

```

void InfinityThriftService::Import(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::ImportRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InExpr`

```

InExpr *InfinityThriftService::GetInExprFromProto(Status &status, const infinity_thrift_rpc::InExpr &in_expr) {
    auto parsed_expr = std::make_uniq...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `IndexInfo`

```

    auto *index_info_to_use = new IndexInfo();

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `IndexType`

```

    index_info_to_use->index_type_ = GetIndexTypeFromProto(request.index_info.index_type);
    if (index_info_to_use->index_type_ == IndexType::kInva...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `IndiceSize`

```
        const auto data_size = sparse_info->DataSize(nnz);
        const auto idx_size = sparse_info->IndiceSize(nnz);
        auto [raw_data_ptr, raw...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Infinity`

```

std::mutex InfinityThriftService::infinity_session_map_mutex_;
std::unordered_map<u64, std::shared_ptr<Infinity>> InfinityThriftService::infinity_ses...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InfinityThriftService`

```

std::mutex InfinityThriftService::infinity_session_map_mutex_;
std::unordered_map<u64, std::shared_ptr<Infinity>> InfinityThriftService::infinity_ses...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InitParameter`

```
    for (size_t idx = 0; idx < properties_count; ++idx) {
        InitParameter *property = new InitParameter();
        property->param_name_ = reque...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InnerProduct`

```
            return KnnDistanceType::kCosine;
        case infinity_thrift_rpc::KnnDistanceType::InnerProduct:
            return KnnDistanceType::kInn...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Insert`

```

void InfinityThriftService::Insert(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::InsertRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InsertRequest`

```

void InfinityThriftService::Insert(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::InsertRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InsertRowExpr`

```

    std::vector<InsertRowExpr *> *insert_rows = new std::vector<InsertRowExpr *>();
    DeferFn delete_insert_rows([&insert_rows] {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InsertWithoutValues`

```
    if (request.fields.empty()) {
        ProcessStatus(response, Status::InsertWithoutValues());
        return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Int64`

```
            return EmbeddingDataType::kElemInt32;
        case infinity_thrift_rpc::ElementType::ElementInt64:
            return EmbeddingDataType::k...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Integer`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kSmallInt);
        case infinity_thrift_rpc::LogicType::Integer:
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `IntegerArray`

```
        }
        case infinity_thrift_rpc::LiteralType::IntegerArray: {
            auto parsed_expr = new ConstantExpr(LiteralType::kIntegerArray);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `IntegerTensor`

```
        }
        case infinity_thrift_rpc::LiteralType::IntegerTensor: {
            auto parsed_expr = new ConstantExpr(LiteralType::kSubArrayArray)...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `IntegerTensorArray`

```
        }
        case infinity_thrift_rpc::LiteralType::IntegerTensorArray: {
            auto parsed_expr = new ConstantExpr(LiteralType::kSubArrayA...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Interval`

```
        }
        case infinity_thrift_rpc::LogicType::Interval: {
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kInt...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            ProcessStatus(response, Status::InvalidConflictType());
            return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidConflictType`

```
        default: {
            ProcessStatus(response, Status::InvalidConflictType());
            return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidConstantType`

```
        default: {
            status = Status::InvalidConstantType();
            return nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidConstraintType`

```
        if (type == ConstraintType::kInvalid) {
            return {nullptr, Status::InvalidConstraintType()};
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidDataType`

```
    if (column_def_data_type_ptr->type() == infinity::LogicalType::kInvalid) {
        return {nullptr, Status::InvalidDataType()};
    }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidEmbeddingDataType`

```
    if (knn_expr->embedding_data_type_ == EmbeddingDataType::kElemInvalid) {
        status = Status::InvalidEmbeddingDataType("invalid");
        ret...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidIndexType`

```

        ProcessStatus(response, Status::InvalidIndexType("Invalid index"));
        return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidKnnDistanceType`

```
    if (knn_expr->distance_type_ == KnnDistanceType::kInvalid) {
        status = Status::InvalidKnnDistanceType();
        return nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidParameterValue`

```
    if (has_embedding_data && has_query_embedding_expr) {
        status = Status::InvalidParameterValue("KnnExpr", "both embedding_data and query_emb...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `InvalidParsedExprType`

```
            } else {
                constant_status = Status::InvalidParsedExprType();
            }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `IsOk`

```

    if (result.IsOk()) {
        auto &columns = response.column_fields;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## J

### `JSON`

```
            return {CopyFileType::kCSV, Status::OK()};
        case infinity_thrift_rpc::CopyFileType::JSON:
            return {CopyFileType::kJSON, ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `JSONL`

```
            return {CopyFileType::kJSON, Status::OK()};
        case infinity_thrift_rpc::CopyFileType::JSONL:
            return {CopyFileType::kJSON...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `KnnDistanceType`

```
    knn_expr->distance_type_ = GetDistanceTypeFormProto(expr.distance_type);
    if (knn_expr->distance_type_ == KnnDistanceType::kInvalid) {
        ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `KnnExpr`

```

KnnExpr *InfinityThriftService::GetKnnExprFromProto(Status &status, const infinity_thrift_rpc::KnnExpr &expr) {
    auto knn_expr = std::make_unique<...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `LOG_ERROR`

```
            response.__set_error_msg(status1.message());
            LOG_ERROR(status1.message());
            return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `LOG_TRACE`

```
    response.__set_error_code(static_cast<i64>(ErrorCode::kOk));
    LOG_TRACE(fmt::format("THRIFT: Connect success, new session {}", response.session...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (request.command_type != "test_command") {
        LOG_WARN(fmt::format("Not support command type: {}", request.command_type));
        return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Limit`

```

    // Limit
    ParsedExpr *limit = nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListDatabase`

```

void InfinityThriftService::ListDatabase(infinity_thrift_rpc::ListDatabaseResponse &response,
                                         const infinity...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListDatabaseRequest`

```
void InfinityThriftService::ListDatabase(infinity_thrift_rpc::ListDatabaseResponse &response,
                                         const infinity_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListDatabaseResponse`

```

void InfinityThriftService::ListDatabase(infinity_thrift_rpc::ListDatabaseResponse &response,
                                         const infinity...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListDatabases`

```

    auto result = infinity->ListDatabases();
    response.__set_error_code((i64)(result.ErrorCode()));
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListIndex`

```

void InfinityThriftService::ListIndex(infinity_thrift_rpc::ListIndexResponse &response, const infinity_thrift_rpc::ListIndexRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListIndexRequest`

```

void InfinityThriftService::ListIndex(infinity_thrift_rpc::ListIndexResponse &response, const infinity_thrift_rpc::ListIndexRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListIndexResponse`

```

void InfinityThriftService::ListIndex(infinity_thrift_rpc::ListIndexResponse &response, const infinity_thrift_rpc::ListIndexRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListSnapshots`

```

void InfinityThriftService::ProcessStatus(infinity_thrift_rpc::ListSnapshotsResponse &response,
                                          const Statu...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListSnapshotsRequest`

```
void InfinityThriftService::ListSnapshots(infinity_thrift_rpc::ListSnapshotsResponse &response,
                                          const infini...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListSnapshotsResponse`

```

void InfinityThriftService::ProcessStatus(infinity_thrift_rpc::ListSnapshotsResponse &response,
                                          const Statu...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListTable`

```

void InfinityThriftService::ListTable(infinity_thrift_rpc::ListTableResponse &response, const infinity_thrift_rpc::ListTableRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListTableIndexes`

```

    auto result = infinity->ListTableIndexes(request.db_name, request.table_name);
    if (result.IsOk()) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListTableRequest`

```

void InfinityThriftService::ListTable(infinity_thrift_rpc::ListTableResponse &response, const infinity_thrift_rpc::ListTableRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ListTableResponse`

```

void InfinityThriftService::ListTable(infinity_thrift_rpc::ListTableResponse &response, const infinity_thrift_rpc::ListTableRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `LiteralType`

```
    switch (expr.literal_type) {
        case infinity_thrift_rpc::LiteralType::Boolean: {
            auto parsed_expr = new ConstantExpr(LiteralType...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `LogicType`

```
    switch (type.logic_type) {
        case infinity_thrift_rpc::LogicType::Boolean:
            return std::make_shared<infinity::DataType>(infinity:...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `LogicalType`

```
    auto column_def_data_type_ptr = GetColumnTypeFromProto(column_def.data_type);
    if (column_def_data_type_ptr->type() == infinity::LogicalType::k...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## M

### `Make`

```
            }
            auto embedding_info = EmbeddingInfo::Make(embedding_type, type.physical_type.embedding_type.dimension);
            infinity...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `MatchExpr`

```
            Status status;
            ParsedExpr *match_expr = GetGenericMatchExprFromProto(status, request.search_expr.match_exprs[idx]);
          ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `MatchSparseExpr`

```

MatchSparseExpr *InfinityThriftService::GetMatchSparseExprFromProto(Status &status, const infinity_thrift_rpc::MatchSparseExpr &expr) {
    auto matc...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `MatchTensorExpr`

```

MatchTensorExpr *InfinityThriftService::GetMatchTensorExprFromProto(Status &status, const infinity_thrift_rpc::MatchTensorExpr &expr) {
    auto matc...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `MultiVector`

```
        case infinity_thrift_rpc::LogicType::TensorArray:
        case infinity_thrift_rpc::LogicType::MultiVector:
        case infinity_thrift_rpc::...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `MultiVectorT`

```
        case LogicalType::kMultiVector: {
            HandleMultiVectorType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            return {CopyFileType::kInvalid, Status::ImportFileFormatError("Not implemented yet")};
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `NotNull`

```
    switch (constraint) {
        case infinity_thrift_rpc::Constraint::NotNull:
            return ConstraintType::kNotNull;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Null`

```
    switch (constraint) {
        case infinity_thrift_rpc::Constraint::NotNull:
            return ConstraintType::kNotNull;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## O

### `Offset`

```

    // Offset
    ParsedExpr *offset = nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Opt`

```
void InfinityThriftService::CreateDatabase(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateDatabaseRequest &request) {...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Optimize`

```

void InfinityThriftService::Optimize(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::OptimizeRequest &request) {
    auto [...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `OptimizeRequest`

```

void InfinityThriftService::Optimize(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::OptimizeRequest &request) {
    auto [...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `OrderByExpr`

```
    // order by
    std::vector<OrderByExpr *> *order_by_list = nullptr;
    DeferFn defer_fn9([&]() {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `OrderType`

```
    if (expr.asc) {
        order_by_expr->type_ = OrderType::kAsc;
    } else {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
        for (auto &expr : field.parse_exprs) {
            ParsedExpr *parsed_expr = nullptr;

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Phase`

```
    // if (count_ % 10000 == 0) {
    //     LOG_ERROR(fmt::format("Phase 1: {} Phase 2: {} Phase 3: {} Phase 4: {}  Total: {} seconds",
    //       ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Physical`

```
            return ExplainType::kAst;
        case infinity_thrift_rpc::ExplainType::Physical:
            return ExplainType::kPhysical;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `PhysicalType`

```
            data_type_proto->__set_logic_type(infinity_thrift_rpc::LogicType::Varchar);
            infinity_thrift_rpc::PhysicalType physical_type;
 ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Pipeline`

```
            return ExplainType::kPhysical;
        case infinity_thrift_rpc::ExplainType::Pipeline:
            return ExplainType::kPipeline;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Placeholder`

```
        // Dimension will be determined at runtime by the FDE function
        knn_expr->dimension_ = -1; // Placeholder for runtime determination
   ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `PrimaryKey`

```
            return ConstraintType::kNull;
        case infinity_thrift_rpc::Constraint::PrimaryKey:
            return ConstraintType::kPrimaryKey;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ProcessColumnFieldType`

```
        output_column_field.__set_column_type(DataTypeToProtoColumnType(result_column_vector->data_type()));
        Status status = ProcessColumnFiel...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ProcessColumns`

```
        auto data_block = result.result_table_->GetDataBlockById(block_idx);
        Status status = ProcessColumns(data_block, result.result_table_->...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ProcessDataBlocks`

```
        columns.resize(result.result_table_->ColumnCount());
        ProcessDataBlocks(result, response, columns);
    } else {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ProcessQueryResult`

```
        auto result = infinity->CreateDatabase(request.db_name, create_database_opts, request.db_comment);
        ProcessQueryResult(response, result...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ProcessStatus`

```
        default: {
            ProcessStatus(response, Status::InvalidConflictType());
            return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## Q

### `QueryResult`

```
        auto result = infinity->CreateDatabase(request.db_name, create_database_opts, request.db_comment);
        ProcessQueryResult(response, result...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## R

### `RemoteConnect`

```

    auto infinity = Infinity::RemoteConnect();
    std::lock_guard<std::mutex> lock(infinity_session_map_mutex_);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RemoteDisconnect`

```
    }
    iter->second->RemoteDisconnect();
    infinity_session_map_.erase(session_id);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Remove`

```
void InfinityThriftService::Disconnect(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CommonRequest &request) {
    if (aut...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RenameTable`

```

void InfinityThriftService::RenameTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::RenameTableRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RenameTableRequest`

```

void InfinityThriftService::RenameTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::RenameTableRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Replace`

```
        }
        case infinity_thrift_rpc::CreateConflict::Replace: {
            create_database_opts.conflict_type_ = ConflictType::kReplace;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RestoreDatabaseSnapshot`

```
        } else if (request.scope == "database") {
            result = infinity->RestoreDatabaseSnapshot(request.snapshot_name);
        } else if (re...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RestoreSnapshot`

```

void InfinityThriftService::RestoreSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                            const infinity...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RestoreSnapshotRequest`

```
void InfinityThriftService::RestoreSnapshot(infinity_thrift_rpc::CommonResponse &response,
                                            const infinity_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RestoreSystemSnapshot`

```
        } else if (request.scope == "system") {
            result = infinity->RestoreSystemSnapshot(request.snapshot_name);
        } else {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `RestoreTableSnapshot`

```
        if (request.scope == "table") {
            result = infinity->RestoreTableSnapshot(request.snapshot_name);
        } else if (request.scope =...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## S

### `Search`

```
    // search expr
    SearchExpr *search_expr = nullptr;
    DeferFn defer_fn5([&]() {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SearchExpr`

```
    // search expr
    SearchExpr *search_expr = nullptr;
    DeferFn defer_fn5([&]() {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SearchOptions`

```
    std::memcpy(match_tensor_expr->query_tensor_data_ptr_.get(), embedding_data_ptr, copy_bytes);
    SearchOptions options(match_tensor_expr->options...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Secondary`

```
            return IndexType::kFullText;
        case infinity_thrift_rpc::IndexType::Secondary:
            return IndexType::kSecondary;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Select`

```

void InfinityThriftService::Select(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::SelectRequest &request) {
    // ++count...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SelectRequest`

```

void InfinityThriftService::Select(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::SelectRequest &request) {
    // ++count...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SelectResponse`

```

void InfinityThriftService::Select(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::SelectRequest &request) {
    // ++count...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SessionNotFound`

```
    if (iter == infinity_session_map_.end()) {
        return {nullptr, Status::SessionNotFound(session_id)};
    }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Set`

```
        search_expr = new SearchExpr();
        search_expr->SetExprs(search_expr_list);
        search_expr_list = nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetConfig`

```

void InfinityThriftService::SetConfig(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::SetConfigRequest &request) {
    auto...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetConfigRequest`

```

void InfinityThriftService::SetConfig(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::SetConfigRequest &request) {
    auto...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetExprs`

```
        search_expr = new SearchExpr();
        search_expr->SetExprs(search_expr_list);
        search_expr_list = nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetMetricType`

```

    match_sparse_expr->SetMetricType(expr.metric_type);

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetOptParams`

```
    }
    match_sparse_expr->SetOptParams(expr.topn, opt_params_ptr);

```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetOptions`

```
    fusion_expr->method_ = expr.method;
    fusion_expr->SetOptions(expr.options_text);
    if (expr.__isset.optional_match_tensor_expr) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetQuerySparse`

```

    match_sparse_expr->SetQuerySparse(constant_expr);
    constant_expr = nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetScope`

```
    if (request.config_value.__isset.string_value) {
        result = infinity->SetVariableOrConfig(request.config_name, request.config_value.string_v...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetSearchColumn`

```
    });
    match_sparse_expr->SetSearchColumn(column_expr);
    column_expr = nullptr;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetSearchMethodStr`

```
    auto match_tensor_expr = std::make_unique<MatchTensorExpr>();
    match_tensor_expr->SetSearchMethodStr(expr.search_method);
    match_tensor_expr...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SetVariableOrConfig`

```
    if (request.config_value.__isset.string_value) {
        result = infinity->SetVariableOrConfig(request.config_name, request.config_value.string_v...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlock`

```

void InfinityThriftService::ShowBlocks(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowBlocksRequest &request) {
    au...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlockColumn`

```

void InfinityThriftService::ShowBlockColumn(infinity_thrift_rpc::ShowBlockColumnResponse &response,
                                            const...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlockColumnRequest`

```
void InfinityThriftService::ShowBlockColumn(infinity_thrift_rpc::ShowBlockColumnResponse &response,
                                            const ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlockColumnResponse`

```

void InfinityThriftService::ShowBlockColumn(infinity_thrift_rpc::ShowBlockColumnResponse &response,
                                            const...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlockRequest`

```

void InfinityThriftService::ShowBlock(infinity_thrift_rpc::ShowBlockResponse &response, const infinity_thrift_rpc::ShowBlockRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlockResponse`

```

void InfinityThriftService::ShowBlock(infinity_thrift_rpc::ShowBlockResponse &response, const infinity_thrift_rpc::ShowBlockRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlocks`

```

void InfinityThriftService::ShowBlocks(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowBlocksRequest &request) {
    au...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowBlocksRequest`

```

void InfinityThriftService::ShowBlocks(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowBlocksRequest &request) {
    au...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowColumns`

```

void InfinityThriftService::ShowColumns(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowColumnsRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowColumnsRequest`

```

void InfinityThriftService::ShowColumns(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowColumnsRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowConfig`

```

void InfinityThriftService::ProcessStatus(infinity_thrift_rpc::ShowConfigResponse &response,
                                          const Status &...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowConfigRequest`

```

void InfinityThriftService::ShowConfig(infinity_thrift_rpc::ShowConfigResponse &response, const infinity_thrift_rpc::ShowConfigRequest &request) {
  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowConfigResponse`

```

void InfinityThriftService::ProcessStatus(infinity_thrift_rpc::ShowConfigResponse &response,
                                          const Status &...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowCurrentNode`

```

void InfinityThriftService::ShowCurrentNode(infinity_thrift_rpc::ShowCurrentNodeResponse &response,
                                            const...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowCurrentNodeRequest`

```
void InfinityThriftService::ShowCurrentNode(infinity_thrift_rpc::ShowCurrentNodeResponse &response,
                                            const ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowCurrentNodeResponse`

```

void InfinityThriftService::ShowCurrentNode(infinity_thrift_rpc::ShowCurrentNodeResponse &response,
                                            const...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowDatabase`

```

void InfinityThriftService::ShowDatabase(infinity_thrift_rpc::ShowDatabaseResponse &response,
                                         const infinity...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowDatabaseRequest`

```
void InfinityThriftService::ShowDatabase(infinity_thrift_rpc::ShowDatabaseResponse &response,
                                         const infinity_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowDatabaseResponse`

```

void InfinityThriftService::ShowDatabase(infinity_thrift_rpc::ShowDatabaseResponse &response,
                                         const infinity...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowIndex`

```

void InfinityThriftService::ShowIndex(infinity_thrift_rpc::ShowIndexResponse &response, const infinity_thrift_rpc::ShowIndexRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowIndexRequest`

```

void InfinityThriftService::ShowIndex(infinity_thrift_rpc::ShowIndexResponse &response, const infinity_thrift_rpc::ShowIndexRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowIndexResponse`

```

void InfinityThriftService::ShowIndex(infinity_thrift_rpc::ShowIndexResponse &response, const infinity_thrift_rpc::ShowIndexRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSegment`

```

void InfinityThriftService::ShowSegments(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowSegmentsRequest &request) {
  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSegmentRequest`

```

void InfinityThriftService::ShowSegment(infinity_thrift_rpc::ShowSegmentResponse &response, const infinity_thrift_rpc::ShowSegmentRequest &request) {...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSegmentResponse`

```

void InfinityThriftService::ShowSegment(infinity_thrift_rpc::ShowSegmentResponse &response, const infinity_thrift_rpc::ShowSegmentRequest &request) {...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSegments`

```

void InfinityThriftService::ShowSegments(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowSegmentsRequest &request) {
  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSegmentsRequest`

```

void InfinityThriftService::ShowSegments(infinity_thrift_rpc::SelectResponse &response, const infinity_thrift_rpc::ShowSegmentsRequest &request) {
  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSnapshot`

```

void InfinityThriftService::ProcessStatus(infinity_thrift_rpc::ShowSnapshotResponse &response,
                                          const Status...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSnapshotRequest`

```
void InfinityThriftService::ShowSnapshot(infinity_thrift_rpc::ShowSnapshotResponse &response,
                                         const infinity_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowSnapshotResponse`

```

void InfinityThriftService::ProcessStatus(infinity_thrift_rpc::ShowSnapshotResponse &response,
                                          const Status...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowTable`

```

    auto result = infinity->ShowTables(request.db_name);
    if (result.IsOk()) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowTableRequest`

```

void InfinityThriftService::ShowTable(infinity_thrift_rpc::ShowTableResponse &response, const infinity_thrift_rpc::ShowTableRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowTableResponse`

```

void InfinityThriftService::ShowTable(infinity_thrift_rpc::ShowTableResponse &response, const infinity_thrift_rpc::ShowTableRequest &request) {
    a...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ShowTables`

```

    auto result = infinity->ShowTables(request.db_name);
    if (result.IsOk()) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Size`

```
    match_tensor_expr->dimension_ = dimension;
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_te...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SmallInt`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kTinyInt);
        case infinity_thrift_rpc::LogicType::SmallInt:
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Snapshot`

```

void InfinityThriftService::ProcessStatus(infinity_thrift_rpc::ShowSnapshotResponse &response,
                                          const Status...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SnapshotInfo`

```
    if (result.result_table_ != nullptr) {
        infinity_thrift_rpc::SnapshotInfo snapshot_info;
        size_t blocks_count = result.result_table_...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Sparse`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kVarchar);
        case infinity_thrift_rpc::LogicType::Sparse: {
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SparseDoubleArray`

```
        }
        case infinity_thrift_rpc::LiteralType::SparseDoubleArray: {
            auto parsed_expr = new ConstantExpr(LiteralType::kDoubleSpar...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SparseInfo`

```
            }
            auto sparse_info = SparseInfo::Make(embedding_type, index_type, type.physical_type.sparse_type.dimension, SparseStoreType::k...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SparseIntegerArray`

```
        }
        case infinity_thrift_rpc::LiteralType::SparseIntegerArray: {
            auto parsed_expr = new ConstantExpr(LiteralType::kLongSpars...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SparseStoreType`

```
            }
            auto sparse_info = SparseInfo::Make(embedding_type, index_type, type.physical_type.sparse_type.dimension, SparseStoreType::k...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SparseT`

```

            infinity_thrift_rpc::SparseType sparse_type;
            auto *sparse_info = static_cast<SparseInfo *>(data_type->type_info().get());
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SparseType`

```

            infinity_thrift_rpc::SparseType sparse_type;
            auto *sparse_info = static_cast<SparseInfo *>(data_type->type_info().get());
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Status`

```

std::pair<const char *, Status> ClientVersions::GetVersionByIndex(i64 version_index) {
    auto iter = client_version_map_.find(version_index);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `String`

```
        }
        case infinity_thrift_rpc::LiteralType::String: {
            auto parsed_expr = new ConstantExpr(LiteralType::kString);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Success`

```
            response.__set_error_code((i64)(ErrorCode::kOk));
            response.__set_error_msg("RestoreSnapshot: Success");
        } else {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `SyntaxError`

```
    if (import_options.copy_file_type_ == CopyFileType::kCSV && delimiter_string.size() != 1) {
        ProcessStatus(response, Status::SyntaxError("C...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `THRIFT`

```
    response.__set_error_code(static_cast<i64>(ErrorCode::kOk));
    LOG_TRACE(fmt::format("THRIFT: Connect success, new session {}", response.session...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TYPE`

```

#define DECLARE_HANDLE_ARRAY_TYPE_RECURSIVELY(TYPE)                                                                                                  ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Table`

```

void InfinityThriftService::CreateTable(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::CreateTableRequest &request) {
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TableConstraint`

```

    auto result = infinity->CreateTable(request.db_name, request.table_name, column_defs, std::vector<TableConstraint *>(), create_table_opts);
    P...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TableDef`

```
                                            size_t column_count,
                                            std::shared_ptr<TableDef> table_def,
    ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Tensor`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kBFloat16);
        case infinity_thrift_rpc::LogicType::Tensor:
      ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TensorArray`

```
        case infinity_thrift_rpc::LogicType::Tensor:
        case infinity_thrift_rpc::LogicType::TensorArray:
        case infinity_thrift_rpc::Logic...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TensorArrayT`

```
        case LogicalType::kTensorArray: {
            HandleTensorArrayType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TensorT`

```
        case LogicalType::kTensor: {
            HandleTensorType(output_column_field, row_count, column_vector);
            break;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Test`

```
    }
    LOG_TRACE(fmt::format("THRIFT: Command Type: {}, Test Command Content: {}", request.command_type, request.test_command_content));
    if (re...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TestCommand`

```

    QueryResult result = infinity->TestCommand(request.test_command_content);
    ProcessQueryResult(response, result);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `The`

```
        size_t blocks_count = result.result_table_->DataBlockCount();
        // The ShowSnapshot result has key-value pairs in alternating rows
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Time`

```
        }
        case infinity_thrift_rpc::LogicType::Time: {
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kTime);
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Timestamp`

```
        }
        case infinity_thrift_rpc::LogicType::Timestamp: {
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kTi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `TinyInt`

```
            return std::make_shared<infinity::DataType>(infinity::LogicalType::kBoolean);
        case infinity_thrift_rpc::LogicType::TinyInt:
      ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ToLower`

```
    for (std::string column_name : request.columns) {
        ToLower(column_name);
        if (column_name == "_row_id") {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `ToString`

```
        default: {
            UnrecoverableError(fmt::format("Invalid logical data type: {}", data_type->ToString()));
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Total`

```
    // if (count_ % 10000 == 0) {
    //     LOG_ERROR(fmt::format("Phase 1: {} Phase 2: {} Phase 3: {} Phase 4: {}  Total: {} seconds",
    //       ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Type`

```
        case infinity_thrift_rpc::CreateConflict::Ignore: {
            create_database_opts.conflict_type_ = ConflictType::kIgnore;
            break...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## U

### `UnOpt`

```
            return ExplainType::kPipeline;
        case infinity_thrift_rpc::ExplainType::UnOpt:
            return ExplainType::kUnOpt;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Unexpected`

```
        case LogicalType::kInvalid: {
            UnrecoverableError(fmt::format("{}: Unexpected data type: {}", __func__, element_type.ToString()));
...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Unique`

```
            return ConstraintType::kPrimaryKey;
        case infinity_thrift_rpc::Constraint::Unique:
            return ConstraintType::kUnique;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Unreachable`

```
                default: {
                    UnrecoverableError("Unreachable code!");
                }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status2.ok()) {
            UnrecoverableError(status2.message());
        }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `UnsupportedVersionIndex`

```
    if (iter == client_version_map_.end()) {
        return {nullptr, Status::UnsupportedVersionIndex(version_index)};
    }
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Update`

```

void InfinityThriftService::Update(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::UpdateRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `UpdateExpr`

```

    std::vector<UpdateExpr *> *update_expr_array{nullptr};
    if (request.__isset.update_expr_array == true) {
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `UpdateRequest`

```

void InfinityThriftService::Update(infinity_thrift_rpc::CommonResponse &response, const infinity_thrift_rpc::UpdateRequest &request) {
    auto [infi...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## V

### `Validate`

```

    // Validate that either embedding_data or query_embedding_expr is provided, but not both
    bool has_embedding_data = expr.__isset.embedding_dat...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Value`

```
    if (request.fields.empty()) {
        ProcessStatus(response, Status::InsertWithoutValues());
        return;
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Varchar`

```
                Value value = data_block->GetValue(0, i);
                const auto &db_name = value.GetVarchar();
                response.db_names....
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `VarcharT`

```
            auto data_type_proto = std::make_unique<infinity_thrift_rpc::DataType>();
            infinity_thrift_rpc::VarcharType varchar_type;
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `VarcharType`

```
            auto data_type_proto = std::make_unique<infinity_thrift_rpc::DataType>();
            infinity_thrift_rpc::VarcharType varchar_type;
     ...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


## _

### `_create_timestamp`

```
            export_columns->emplace_back(expr);
        } else if (column_name == "_create_timestamp") {
            FunctionExpr *expr = new Function...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `_delete_timestamp`

```
            export_columns->emplace_back(expr);
        } else if (column_name == "_delete_timestamp") {
            FunctionExpr *expr = new Function...
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)

### `_row_id`

```
        ToLower(column_name);
        if (column_name == "_row_id") {
            FunctionExpr *expr = new FunctionExpr();
```

[↑ Back to docs](infinity_thrift_service_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
