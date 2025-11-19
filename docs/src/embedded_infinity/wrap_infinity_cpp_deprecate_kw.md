# Keywords Index: wrap_infinity.cpp.deprecate

**Source:** `src/embedded_infinity/wrap_infinity.cpp.deprecate`
**Total Keywords:** 500

---


## A

### `AddColumns`

```

WrapQueryResult WrapAddColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<WrapColumnDef> wrapped_column_defs) {...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `AdminShowCurrentNode`

```
WrapQueryResult WrapShowCurrentNode(Infinity &instance) {
    auto query_result = instance.AdminShowCurrentNode();
    return WrapQueryResult(query_re...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Array`

```
        }
        case LiteralType::kIntegerArray: {
            constant_expr->long_array_ = i64_array_value;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ArrayInfo`

```
            auto element_data_type = GetDataTypeFromWrapDataType(*array_type);
            type_info_ptr = ArrayInfo::Make(std::move(element_data_type...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ArrayT`

```

void HandleTensorArrayType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    size_t all_s...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `alias_`

```
    if (result) {
        result->alias_ = alias_name;
    }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `alias_name`

```
    if (result) {
        result->alias_ = alias_name;
    }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `all_column_vectors`

```

void HandleColumnDef(WrapQueryResult &wrap_query_result, size_t column_count, std::shared_ptr<TableDef> table_def, std::vector<ColumnField> &all_colu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `all_size`

```
void HandleVarcharType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    size_t all_size =...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `are`

```
                for (const auto &value_2 : vv) {
                    auto parsed_expr_2 = std::make_shared<ConstantExpr>(basic_type);
                ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `arguments`

```
    function_expr->distinct_ = distinct;
    std::vector<ParsedExpr *> *func_arguments = new std::vector<ParsedExpr *>();
    func_arguments->reserve(...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `arguments_`

```
    func_arguments->reserve(arguments.size());
    function_expr->arguments_ = func_arguments;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `array_data`

```
    size_t all_size = 0;
    std::vector<std::vector<Pair<const char *, size_t>>> tensor_array_data;
    for (size_t index = 0; index < row_count; ++i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `array_data_ptr`

```
    }
    auto *array_data_ptr = reinterpret_cast<const ArrayT *>(column_vector->data());
    String dst;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `array_info`

```
import type_info;
import array_info;
import logical_type;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `array_type`

```
        case LogicalType::kArray: {
            auto &array_type = warp_data_type.array_type;
            auto element_data_type = GetDataTypeFromWrap...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `asc`

```
    order_by_expr->expr_ = expr.GetParsedExpr(status);
    if (asc) {
        order_by_expr->type_ = OrderType::kAsc;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `assert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `auto`

```

    auto constant_expr = std::make_unique<ConstantExpr>(literal_type);
    switch (literal_type) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## B

### `BFloat16T`

```
        auto ptr_double = (double *)(embedding_data.bf16_array_value.data());
        auto ptr_bfloat16 = (BFloat16T *)(embedding_data.bf16_array_valu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `BetweenExpr`

```

ParsedExpr *WrapBetweenExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `BlockID`

```
WrapQueryResult
WrapShowBlock(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id, const BlockID &block_i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `basic_type`

```
                static_assert(std::is_same_v<T, int64_t> || std::is_same_v<T, double>);
                constexpr auto basic_type = [] {
             ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `begin`

```
    std::vector<std::shared_ptr<ColumnDef>> column_defs(column_defs_ptr.size());
    std::transform(column_defs_ptr.begin(), column_defs_ptr.end(), co...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `between_expr`

```
import function_expr;
import between_expr;
import parsed_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `bf16_array_value`

```
        return {(void *)embedding_data.f16_array_value.data(), embedding_data.f16_array_value.size()};
    } else if (embedding_data.bf16_array_value....
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `big_int`

```
            Value value = data_block->GetValue(1, 0);
            deleted_rows = value.value_.big_int;
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `block_id`

```
WrapQueryResult
WrapShowBlock(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id, const BlockID &block_i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `block_idx`

```
    size_t blocks_count = query_result.result_table_->DataBlockCount();
    for (size_t block_idx = 0; block_idx < blocks_count; ++block_idx) {
      ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `blocks_count`

```
void ProcessDataBlocks(QueryResult &query_result, WrapQueryResult &wrap_query_result, std::vector<ColumnField> &columns) {
    size_t blocks_count = q...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `bool`

```
        case LiteralType::kBoolean: {
            constant_expr->bool_value_ = bool_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `bool_value`

```
        case LiteralType::kBoolean: {
            constant_expr->bool_value_ = bool_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `bool_value_`

```
        case LiteralType::kBoolean: {
            constant_expr->bool_value_ = bool_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `break`

```
            constant_expr->bool_value_ = bool_value;
            break;
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `buffer_`

```
    for (size_t index = 0; index < row_count; ++index) {
        const char c = column_vector->buffer_->GetCompactBit(index) ? 1 : 0;
        dst.push...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## C

### `ColumnCount`

```
        auto data_block = query_result.result_table_->GetDataBlockById(block_idx);
        ProcessColumns(data_block, query_result.result_table_->Colu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ColumnDef`

```

Optional<WrapQueryResult> UnwrapColumnDefs(std::vector<WrapColumnDef> &column_defs, std::vector<ColumnDef *> &column_defs_ptr) {
    for (size_t i = ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ColumnExpr`

```

ParsedExpr *WrapColumnExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ColumnField`

```
// WrapSearch related function
void HandleBoolType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vec...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ColumnVector`

```
// WrapSearch related function
void HandleBoolType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vec...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ConstantExpr`

```

ParsedExpr *WrapConstantExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `CreateDatabase`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `CreateDatabaseOptions`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `CreateIndex`

```

WrapQueryResult WrapCreateIndex(Infinity &instance,
                                const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `CreateIndexOptions`

```
                                WrapIndexInfo &wrap_index_info,
                                const CreateIndexOptions &create_index_options,
      ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `CreateTable`

```

WrapQueryResult WrapCreateTable(Infinity &instance,
                                const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `CreateTableOptions`

```
                                std::vector<WrapColumnDef> column_defs,
                                WrapCreateTableOptions create_table_options) {...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `c_str`

```
        case LiteralType::kString: {
            constant_expr->str_value_ = strdup(str_value.c_str());
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `case`

```
    switch (literal_type) {
        case LiteralType::kBoolean: {
            constant_expr->bool_value_ = bool_value;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `cassert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `char`

```
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_tensor_expr->dimension_);
    match_tensor_expr->...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `code_`

```
ParsedExpr *WrapConstantExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `col_index`

```
    auto row_count = data_block->row_count();
    for (size_t col_index = 0; col_index < column_count; ++col_index) {
        auto &result_column_vect...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column`

```
import search_expr;
import column_def;
import create_index_info;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_count`

```

void ProcessColumns(const std::shared_ptr<DataBlock> &data_block, size_t column_count, std::vector<ColumnField> &columns) {
    auto row_count = data...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_data_type`

```
void HandleArrayType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    const auto &column_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_def`

```
import search_expr;
import column_def;
import create_index_info;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_defs`

```

Optional<WrapQueryResult> UnwrapColumnDefs(std::vector<WrapColumnDef> &column_defs, std::vector<ColumnDef *> &column_defs_ptr) {
    for (size_t i = ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_defs_ptr`

```

Optional<WrapQueryResult> UnwrapColumnDefs(std::vector<WrapColumnDef> &column_defs, std::vector<ColumnDef *> &column_defs_ptr) {
    for (size_t i = ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_expr`

```
import constant_expr;
import column_expr;
import function_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_expr_`

```

    knn_expr->column_expr_ = column_expr.GetParsedExpr(status);
    if (status.code_ != ErrorCode::kOk) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_expr_ptr`

```

    auto *column_expr_ptr = column_expr.GetParsedExpr(status);
    if (status.code_ != ErrorCode::kOk) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_fields`

```
    auto wrap_query_result = WrapQueryResult(query_result.ErrorCode(), query_result.ErrorMsg());
    auto &columns = wrap_query_result.column_fields;
...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_id`

```
                                    const BlockID &block_id,
                                    const size_t &column_id) {
    auto query_result = in...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_name`

```
    auto update_expr = new UpdateExpr();
    update_expr->column_name = column_name;
    update_expr->value = value.GetParsedExpr(status);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_name_`

```
    index_info->index_type_ = wrap_index_info.index_type;
    index_info->column_name_ = wrap_index_info.column_name;
    {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_names`

```

WrapQueryResult WrapDropColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<String> column_names) {
    auto que...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_type`

```
        auto &wrap_column_def = column_defs[i];
        auto column_type = std::make_shared<DataType>(GetDataTypeFromWrapDataType(wrap_column_def.colu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import internal_types;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `column_vectors`

```
    }
    output_column_field.column_vectors.emplace_back(dst.c_str(), dst.size());
}
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `columns`

```
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
    insert_row_expr->columns_ = std::move(columns);
    insert_row_expr->values_.reserve...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `columns_`

```
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
    insert_row_expr->columns_ = std::move(columns);
    insert_row_expr->values_.reserve...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `command_statement`

```
import explain_statement;
import command_statement;
import :infinity;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `comment`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `config`

```

import :config;
import :resource_manager;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `config_name`

```

WrapQueryResult WrapShowConfig(Infinity &instance, const String &config_name) {
    auto query_result = instance.ShowConfig(config_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `conflict_type_`

```
    CreateTableOptions options;
    options.conflict_type_ = create_table_options.conflict_type_;
    for (auto &property : create_table_options.prope...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `const`

```
import in_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `constant_expr`

```
import in_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `constexpr`

```
                static_assert(std::is_same_v<T, int64_t> || std::is_same_v<T, double>);
                constexpr auto basic_type = [] {
             ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `constraints`

```
                                        wrap_column_def.column_name,
                                        wrap_column_def.constraints,
            ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `continue`

```
            match_sparse_expr->index_name_ = param.param_value_;
            continue;
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `copy_bytes`

```
    match_tensor_expr->dimension_ = dimension;
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_te...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `count`

```
    auto &names = result.names;
    names.resize(data_block->row_count());
    for (size_t i = 0; i < names.size(); ++i) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `create_index_info`

```
import column_def;
import create_index_info;
import update_statement;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `create_index_options`

```
                                WrapIndexInfo &wrap_index_info,
                                const CreateIndexOptions &create_index_options,
      ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `create_table_options`

```
                                std::vector<WrapColumnDef> column_defs,
                                WrapCreateTableOptions create_table_options) {...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `create_timestamp`

```
            export_columns->emplace_back(expr);
        } else if (column_name == "_create_timestamp") {
            FunctionExpr *expr = new Function...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `create_vv`

```
        case LiteralType::kSubArrayArray: {
            auto create_vv = []<typename T>(const std::vector<std::vector<T>> &vv, ConstantExpr *output_co...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `create_vvv`

```
            };
            auto create_vvv = [&constant_expr, &create_vv](const auto &vvv) {
                constant_expr->sub_array_array_.reserve(v...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `cstring`

```
#include <cassert>
#include <cstring>
#include <nanobind/nanobind.h>
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `curly_brackets_array`

```
        case LiteralType::kCurlyBracketsArray: {
            for (size_t i = 0; i < curly_brackets_array.size(); ++i) {
                std::unique_pt...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `curly_brackets_array_`

```
                }
                constant_expr->curly_brackets_array_.emplace_back(element_constant_expr);
                element_expr.release();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `current_offset`

```
    dst.resize(all_size);
    size_t current_offset = 0;
    for (const auto [data_ptr, data_size] : raw_data) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## D

### `DataBlock`

```

    std::shared_ptr<DataBlock> data_block = query_result.result_table_->GetDataBlockById(0);
    auto &names = result.names;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DataBlockCount`

```
void ProcessDataBlocks(QueryResult &query_result, WrapQueryResult &wrap_query_result, std::vector<ColumnField> &columns) {
    size_t blocks_count = q...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DataType`

```

Tuple<void *, i64> GetEmbeddingDataTypeDataPtrFromProto(const EmbeddingData &embedding_data, Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DataTypeToWrapDataType`

```

void DataTypeToWrapDataType(WrapDataType &proto_data_type, const DataType &data_type) {
    switch (data_type.type()) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DeferFn`

```
    auto insert_rows_ptr = new std::vector<InsertRowExpr *>();
    DeferFn delete_insert_rows([&insert_rows_ptr] {
        if (insert_rows_ptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Delete`

```

WrapQueryResult WrapDelete(Infinity &instance, const String &db_name, const String &table_name, WrapParsedExpr *wrap_filter) {
    ParsedExpr *filter...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Dimension`

```
            auto embedding_info = static_cast<EmbeddingInfo *>(data_type.type_info().get());
            embedding_type.dimension = embedding_info->Di...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DropColumns`

```

WrapQueryResult WrapDropColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<String> column_names) {
    auto que...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DropDatabase`

```

WrapQueryResult WrapDropDatabase(Infinity &instance, const String &db_name, const DropDatabaseOptions &options) {
    auto query_result = instance.Dr...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DropDatabaseOptions`

```

WrapQueryResult WrapDropDatabase(Infinity &instance, const String &db_name, const DropDatabaseOptions &options) {
    auto query_result = instance.Dr...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DropIndex`

```

WrapQueryResult WrapDropIndex(Infinity &instance,
                              const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DropIndexOptions`

```
                              const String &index_name,
                              const DropIndexOptions &drop_index_option) {
    auto query_resu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DropTable`

```

WrapQueryResult WrapDropTable(Infinity &instance, const String &db_name, const String &table_name, const DropTableOptions &drop_table_options) {
    ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `DropTableOptions`

```

WrapQueryResult WrapDropTable(Infinity &instance, const String &db_name, const String &table_name, const DropTableOptions &drop_table_options) {
    ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `data`

```
import :infinity;
import :data_block;
import :value;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `data_block`

```
import :infinity;
import :data_block;
import :value;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `data_ptr`

```
    }
    auto [embedding_data_ptr, dimension] = GetEmbeddingDataTypeDataPtrFromProto(embedding_data, status);
    if (status.code_ != ErrorCode::kOk)...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `data_size`

```
    size_t current_offset = 0;
    for (const auto [data_ptr, data_size] : raw_data) {
        i32 length = data_size;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `data_span`

```
    for (size_t index = 0; index < row_count; ++index) {
        auto [data_span, index_span, nnz_size_t] = column_vector->GetSparseRaw(index);
      ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `data_type`

```
import :value;
import data_type;
import type_info;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `data_value`

```

extern template void InfinityThriftService::HandleArrayTypeRecursively<ArrayT>(String &output_str, const DataType &data_type, const ArrayT &data_valu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `database_name`

```
            Value value = data_block->GetValue(1, 0);
            result.database_name = value.GetVarchar();
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `date_value_`

```
        case LiteralType::kDate: {
            constant_expr->date_value_ = strdup(str_value.c_str());
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `db_name`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `default`

```
        }
        default: {
            status = Status::InvalidConstantType();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `default_expr`

```
        Status status;
        std::shared_ptr<ParsedExpr> default_expr(wrap_column_def.constant_expr.GetParsedExpr(status));
        if (status.code_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn1`

```
    SearchExpr *search_expr = nullptr;
    DeferFn defer_fn1([&]() {
        if (search_expr != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn10`

```
    ParsedExpr *offset = nullptr;
    DeferFn defer_fn10([&]() {
        if (offset != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn11`

```
    std::vector<ParsedExpr *> *highlight = nullptr;
    DeferFn defer_fn11([&]() {
        if (highlight != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn13`

```
    ParsedExpr *having = nullptr;
    DeferFn defer_fn13([&]() {
        if (having != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn2`

```
    ParsedExpr *filter = nullptr;
    DeferFn defer_fn2([&]() {
        if (filter != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn3`

```
    std::vector<ParsedExpr *> *output_columns = nullptr;
    DeferFn defer_fn3([&]() {
        if (output_columns != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn4`

```
    ParsedExpr *limit = nullptr;
    DeferFn defer_fn4([&]() {
        if (limit != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn5`

```
    ParsedExpr *offset = nullptr;
    DeferFn defer_fn5([&]() {
        if (offset != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn6`

```
    std::vector<OrderByExpr *> *order_by_exprs = nullptr;
    DeferFn defer_fn6([&]() {
        if (order_by_exprs != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn7`

```
    std::vector<ParsedExpr *> *highlight = nullptr;
    DeferFn defer_fn7([&]() {
        if (highlight != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn8`

```
    std::vector<ParsedExpr *> *group_by_exprs = nullptr;
    DeferFn defer_fn8([&]() {
        if (group_by_exprs != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_fn9`

```
    ParsedExpr *having = nullptr;
    DeferFn defer_fn9([&]() {
        if (having != nullptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `defer_op`

```
import search_options;
import :defer_op;
import :infinity_thrift_service;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `definition_ptr_`

```

    HandleColumnDef(wrap_query_result, query_result.result_table_->ColumnCount(), query_result.result_table_->definition_ptr_, columns);
}
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `delete`

```
        if (status.code_ != ErrorCode::kOk) {
            delete function_expr;
            function_expr = nullptr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `delete_insert_rows`

```
    auto insert_rows_ptr = new std::vector<InsertRowExpr *>();
    DeferFn delete_insert_rows([&insert_rows_ptr] {
        if (insert_rows_ptr) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `delete_timestamp`

```
            export_columns->emplace_back(expr);
        } else if (column_name == "_delete_timestamp") {
            FunctionExpr *expr = new Function...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `deleted_rows`

```
    auto query_result = instance.Delete(db_name, table_name, filter);
    i64 deleted_rows = 0;
    if (query_result.IsOk()) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `dimension`

```
    }
    auto [embedding_data_ptr, dimension] = GetEmbeddingDataTypeDataPtrFromProto(embedding_data, status);
    if (status.code_ != ErrorCode::kOk)...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `dimension_`

```
    if (knn_expr->embedding_data_type_ == EmbeddingDataType::kElemBit) {
        knn_expr->dimension_ = dimension * 8;
    } else {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `distance_type`

```

    knn_expr->distance_type_ = distance_type;
    if (knn_expr->distance_type_ == KnnDistanceType::kInvalid) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `distance_type_`

```

    knn_expr->distance_type_ = distance_type;
    if (knn_expr->distance_type_ == KnnDistanceType::kInvalid) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `distinct`

```
    function_expr->func_name_ = func_name;
    function_expr->distinct_ = distinct;
    std::vector<ParsedExpr *> *func_arguments = new std::vector<Pa...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `distinct_`

```
    function_expr->func_name_ = func_name;
    function_expr->distinct_ = distinct;
    std::vector<ParsedExpr *> *func_arguments = new std::vector<Pa...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `double`

```
        case LiteralType::kDouble: {
            constant_expr->double_value_ = f64_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `double_array_`

```
        case LiteralType::kDoubleArray: {
            constant_expr->double_array_ = f64_array_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `double_sparse_array_`

```
        case LiteralType::kDoubleSparseArray: {
            constant_expr->double_sparse_array_.first.reserve(i64_array_idx.size());
            const...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `double_value_`

```
        case LiteralType::kDouble: {
            constant_expr->double_value_ = f64_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `drop_index_option`

```
                              const String &index_name,
                              const DropIndexOptions &drop_index_option) {
    auto query_resu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `drop_table_options`

```

WrapQueryResult WrapDropTable(Infinity &instance, const String &db_name, const String &table_name, const DropTableOptions &drop_table_options) {
    ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `dst`

```
void HandleBoolType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    String dst;
    dst....
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `dump`

```
        json_response["total_hits_count"] = query_result.result_table_->total_hits_count_;
        wrap_query_result.extra_result = json_response.dump...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `dynamic_cast`

```
                }
                const auto element_constant_expr = dynamic_cast<ConstantExpr *>(element_expr.get());
                if (!element_co...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## E

### `ElemType`

```
            const auto array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            const auto &element_data_type = array_inf...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `EmbeddingData`

```

Tuple<void *, i64> GetEmbeddingDataTypeDataPtrFromProto(const EmbeddingData &embedding_data, Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `EmbeddingDataType`

```

Tuple<void *, i64> GetEmbeddingDataTypeDataPtrFromProto(const EmbeddingData &embedding_data, Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `EmbeddingInfo`

```
            auto &embedding_type = warp_data_type.embedding_type;
            type_info_ptr = std::make_shared<EmbeddingInfo>(embedding_type.element_t...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `EmbeddingSize`

```
    match_tensor_expr->dimension_ = dimension;
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_te...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `EmbeddingT`

```
    match_tensor_expr->dimension_ = dimension;
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_te...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ErrorCode`

```
ParsedExpr *WrapConstantExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ErrorMsg`

```
    auto query_result = instance.CreateDatabase(db_name, options, comment);
    WrapQueryResult result(query_result.ErrorCode(), query_result.ErrorMsg...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Explain`

```

WrapQueryResult WrapExplain(Infinity &instance,
                            const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ExplainType`

```
                            const String &table_name,
                            ExplainType explain_type,
                            std::vector<Wr...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Export`

```

WrapQueryResult WrapExport(Infinity &instance,
                           const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ExportOptions`

```
                           const String &path,
                           ExportOptions export_options) {
    std::vector<ParsedExpr *> *export_column...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `element_constant_expr`

```
                }
                const auto element_constant_expr = dynamic_cast<ConstantExpr *>(element_expr.get());
                if (!element_co...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `element_data_type`

```
            auto &array_type = warp_data_type.array_type;
            auto element_data_type = GetDataTypeFromWrapDataType(*array_type);
            t...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `element_expr`

```
            for (size_t i = 0; i < curly_brackets_array.size(); ++i) {
                std::unique_ptr<ParsedExpr> element_expr{curly_brackets_array[i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `element_type`

```
            auto &embedding_type = warp_data_type.embedding_type;
            type_info_ptr = std::make_shared<EmbeddingInfo>(embedding_type.element_t...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `else`

```
                        return LiteralType::kIntegerArray;
                    } else if constexpr (std::is_same_v<T, double>) {
                     ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_data`

```

Tuple<void *, i64> GetEmbeddingDataTypeDataPtrFromProto(const EmbeddingData &embedding_data, Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_data_ptr`

```
    }
    auto [embedding_data_ptr, dimension] = GetEmbeddingDataTypeDataPtrFromProto(embedding_data, status);
    if (status.code_ != ErrorCode::kOk)...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_data_ptr_`

```
    }
    knn_expr->embedding_data_ptr_ = embedding_data_ptr;
    if (knn_expr->embedding_data_type_ == EmbeddingDataType::kElemBit) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_data_type`

```
    }
    knn_expr->embedding_data_type_ = embedding_data_type;
    if (knn_expr->embedding_data_type_ == EmbeddingDataType::kElemInvalid) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_data_type_`

```
    }
    knn_expr->embedding_data_type_ = embedding_data_type;
    if (knn_expr->embedding_data_type_ == EmbeddingDataType::kElemInvalid) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_info`

```

            auto embedding_info = static_cast<EmbeddingInfo *>(data_type.type_info().get());
            embedding_type.dimension = embedding_info->D...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_num`

```
        std::vector<Pair<Span<const char>, size_t>> array_data = column_vector->GetTensorArrayRaw(index);
        for (const auto [raw_data, embedding...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `embedding_type`

```
        case LogicalType::kTensorArray: {
            auto &embedding_type = warp_data_type.embedding_type;
            type_info_ptr = std::make_shar...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `emplace_back`

```
            for (size_t i = 0; i < i64_array_idx.size(); ++i) {
                constant_expr->long_sparse_array_.first.emplace_back(i64_array_idx[i])...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `empty`

```
            };
            const auto total_have_val = static_cast<int>(!i64_tensor_value.empty()) + static_cast<int>(!f64_tensor_value.empty()) +
   ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `end`

```
    SearchOptions options(match_expr->options_text_);
    if (options.options_.find("index_names") != options.options_.end()) {
        match_expr->in...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `error`

```
    if (select_list.empty()) {
        return WrapQueryResult(ErrorCode::kEmptySelectFields, "[error] Select fields are empty");
    } else {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `expect`

```
                    } else {
                        static_assert(false, "unexpected type");
                        return LiteralType::kEmptyArray;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `explain_statement`

```
import update_statement;
import explain_statement;
import command_statement;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `explain_type`

```
                            const String &table_name,
                            ExplainType explain_type,
                            std::vector<Wr...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `export_columns`

```
                           ExportOptions export_options) {
    std::vector<ParsedExpr *> *export_columns = new std::vector<ParsedExpr *>();
    export...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `export_options`

```
                           const String &path,
                           ExportOptions export_options) {
    std::vector<ParsedExpr *> *export_column...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `expr`

```
import :session;
import parsed_expr;
import search_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `expr_`

```
                for (const auto &value_2 : vv) {
                    auto parsed_expr_2 = std::make_shared<ConstantExpr>(basic_type);
                ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `extern`

```

extern template void InfinityThriftService::HandleArrayTypeRecursively<ArrayT>(String &output_str, const DataType &data_type, const ArrayT &data_valu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `extra_result`

```
        json_response["total_hits_count"] = query_result.result_table_->total_hits_count_;
        wrap_query_result.extra_result = json_response.dump...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## F

### `Float16T`

```
        auto ptr_double = (double *)(embedding_data.f16_array_value.data());
        auto ptr_float16 = (Float16T *)(embedding_data.f16_array_value.da...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Flush`

```

WrapQueryResult WrapFlush(Infinity &instance) {
    auto query_result = instance.Flush();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `FunctionExpr`

```

ParsedExpr *WrapFunctionExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `FusionExpr`

```

ParsedExpr *WrapFusionExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `f16_array_value`

```
        return {(void *)embedding_data.f64_array_value.data(), embedding_data.f64_array_value.size()};
    } else if (embedding_data.f16_array_value.s...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `f32_array_value`

```
        return {(void *)embedding_data.i64_array_value.data(), embedding_data.i64_array_value.size()};
    } else if (embedding_data.f32_array_value.s...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `f64_array_value`

```
        case LiteralType::kDoubleArray: {
            constant_expr->double_array_ = f64_array_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `f64_tensor_array_value`

```
            const auto total_have_val = static_cast<int>(!i64_tensor_value.empty()) + static_cast<int>(!f64_tensor_value.empty()) +
                  ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `f64_tensor_value`

```
            };
            const auto total_have_val = static_cast<int>(!i64_tensor_value.empty()) + static_cast<int>(!f64_tensor_value.empty()) +
   ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `f64_value`

```
        case LiteralType::kDouble: {
            constant_expr->double_value_ = f64_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `false`

```
                    } else {
                        static_assert(false, "unexpected type");
                        return LiteralType::kEmptyArray;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `fields`

```
    auto match_expr = std::make_unique<MatchExpr>();
    match_expr->fields_ = fields;
    match_expr->matching_text_ = matching_text;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `fields_`

```
    auto match_expr = std::make_unique<MatchExpr>();
    match_expr->fields_ = fields;
    match_expr->matching_text_ = matching_text;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `filter`

```

    if (filter_expr) {
        knn_expr->filter_expr_.reset(filter_expr->GetParsedExpr(status));
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `filter_expr`

```

    if (filter_expr) {
        knn_expr->filter_expr_.reset(filter_expr->GetParsedExpr(status));
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `filter_expr_`

```
    if (filter_expr) {
        knn_expr->filter_expr_.reset(filter_expr->GetParsedExpr(status));
    }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `find`

```
    SearchOptions options(match_expr->options_text_);
    if (options.options_.find("index_names") != options.options_.end()) {
        match_expr->in...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `first`

```
        case LiteralType::kLongSparseArray: {
            constant_expr->long_sparse_array_.first.reserve(i64_array_idx.size());
            constant_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `float`

```
        auto ptr_double = (double *)(embedding_data.f32_array_value.data());
        auto ptr_float = (float *)(embedding_data.f32_array_value.data())...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `fmt`

```
    if (column_data_type.type() != LogicalType::kArray) {
        UnrecoverableError(fmt::format("{}: Unexpected data type: {}, expect Array!", __func...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `for`

```
            constant_expr->long_sparse_array_.second.reserve(i64_array_value.size());
            for (size_t i = 0; i < i64_array_idx.size(); ++i) {
...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `format`

```
    if (column_data_type.type() != LogicalType::kArray) {
        UnrecoverableError(fmt::format("{}: Unexpected data type: {}, expect Array!", __func...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `func_arguments`

```
    function_expr->distinct_ = distinct;
    std::vector<ParsedExpr *> *func_arguments = new std::vector<ParsedExpr *>();
    func_arguments->reserve(...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `func_name`

```
    auto function_expr = new FunctionExpr();
    function_expr->func_name_ = func_name;
    function_expr->distinct_ = distinct;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `func_name_`

```
    auto function_expr = new FunctionExpr();
    function_expr->func_name_ = func_name;
    function_expr->distinct_ = distinct;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `function`

```
import column_expr;
import function_expr;
import between_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import between_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `fusion_expr`

```

    auto fusion_expr = std::make_unique<FusionExpr>();
    fusion_expr->method_ = method;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `fusion_exprs`

```
    }
    search_expr->fusion_exprs_.reserve(fusion_exprs.size());
    for (size_t i = 0; i < fusion_exprs.size(); ++i) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `fusion_exprs_`

```
    }
    search_expr->fusion_exprs_.reserve(fusion_exprs.size());
    for (size_t i = 0; i < fusion_exprs.size(); ++i) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## G

### `GetCompactBit`

```
    for (size_t index = 0; index < row_count; ++index) {
        const char c = column_vector->buffer_->GetCompactBit(index) ? 1 : 0;
        dst.push...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetDataBlockById`

```

    std::shared_ptr<DataBlock> data_block = query_result.result_table_->GetDataBlockById(0);
    auto &names = result.names;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetDataTypeFromWrapDataType`

```

DataType GetDataTypeFromWrapDataType(const WrapDataType &warp_data_type) {
    std::shared_ptr<TypeInfo> type_info_ptr = nullptr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetDatabase`

```

WrapQueryResult WrapGetDatabase(Infinity &instance, const String &db_name) {
    auto query_result = instance.GetDatabase(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetEmbeddingDataTypeDataPtrFromProto`

```

Tuple<void *, i64> GetEmbeddingDataTypeDataPtrFromProto(const EmbeddingData &embedding_data, Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetInsertRowExpr`

```

InsertRowExpr *WrapInsertRowExpr::GetInsertRowExpr(Status &status) {
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetMultiVectorRaw`

```
    for (size_t index = 0; index < row_count; ++index) {
        Span<const char> raw_data = column_vector->GetMultiVectorRaw(index).first;
        al...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetOrderByExpr`

```

OrderByExpr *WrapOrderByExpr::GetOrderByExpr(Status &status) {
    auto order_by_expr = new OrderByExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetParsedExpr`

```

ParsedExpr *WrapConstantExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetSparseRaw`

```
    for (size_t index = 0; index < row_count; ++index) {
        auto [data_span, index_span, nnz_size_t] = column_vector->GetSparseRaw(index);
      ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetTable`

```

WrapQueryResult WrapGetTable(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.GetTable(db_name...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetTensorArrayRaw`

```
        std::vector<Pair<const char *, size_t>> tensor_data;
        std::vector<Pair<Span<const char>, size_t>> array_data = column_vector->GetTensor...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetTensorRaw`

```
    for (size_t index = 0; index < row_count; ++index) {
        Span<const char> raw_data = column_vector->GetTensorRaw(index).first;
        all_siz...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetUpdateExpr`

```

UpdateExpr *WrapUpdateExpr::GetUpdateExpr(Status &status) {
    auto update_expr = new UpdateExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetValue`

```
    for (size_t i = 0; i < names.size(); ++i) {
        Value value = data_block->GetValue(0, i);
        names[i] = value.GetVarchar();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `GetVarchar`

```
        Value value = data_block->GetValue(0, i);
        names[i] = value.GetVarchar();
    }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `generated`

```
    column_expr->star_ = star;
    column_expr->generated_ = generated;
    return column_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `generated_`

```
    column_expr->star_ = star;
    column_expr->generated_ = generated;
    return column_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `get`

```
                    auto parsed_expr_1 = std::make_shared<ConstantExpr>(LiteralType::kSubArrayArray);
                    create_vv(value_1, parsed_ex...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `greater`

```
    if (knn_expr->topn_ <= 0) {
        status = Status::InvalidParameterValue("topn", std::to_string(topn), "topn should be greater than 0");
       ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `group_by_column_len`

```
        if (group_by_exprs != nullptr) {
            size_t group_by_column_len = group_by_exprs->size();
            for (size_t i = 0; i < group_by_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `group_by_exprs`

```

    std::vector<ParsedExpr *> *group_by_exprs = nullptr;
    DeferFn defer_fn8([&]() {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `group_by_list`

```
                           std::vector<WrapOrderByExpr> order_by_list,
                           std::vector<WrapParsedExpr> group_by_list,
         ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## H

### `HandleArrayType`

```

extern template void InfinityThriftService::HandleArrayTypeRecursively<ArrayT>(String &output_str, const DataType &data_type, const ArrayT &data_valu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleArrayTypeRecursively`

```

extern template void InfinityThriftService::HandleArrayTypeRecursively<ArrayT>(String &output_str, const DataType &data_type, const ArrayT &data_valu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleBoolType`

```
// WrapSearch related function
void HandleBoolType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vec...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleColumnDef`

```

void HandleColumnDef(WrapQueryResult &wrap_query_result, size_t column_count, std::shared_ptr<TableDef> table_def, std::vector<ColumnField> &all_colu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleEmbeddingType`

```

void HandleEmbeddingType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    auto size = co...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleMultiVectorType`

```

void HandleMultiVectorType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    size_t all_s...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandlePodType`

```

void HandlePodType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    auto size = column_v...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleRowIDType`

```

void HandleRowIDType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    auto size = column...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleSparseType`

```

void HandleSparseType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    size_t all_size =...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleTensorArrayType`

```

void HandleTensorArrayType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    size_t all_s...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleTensorType`

```

void HandleTensorType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    size_t all_size =...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleTimeRelatedTypes`

```

void HandleTimeRelatedTypes(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    auto size =...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `HandleVarcharType`

```

void HandleVarcharType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    size_t all_size ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `has_match_tensor_expr`

```
    fusion_expr->options_ = std::make_shared<SearchOptions>(options_text);
    if (has_match_tensor_expr) {
        fusion_expr->match_tensor_expr_.re...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `has_value`

```
    auto res = UnwrapColumnDefs(column_defs, column_defs_ptr);
    if (res.has_value()) {
        return res.value();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `having`

```
                           std::vector<WrapParsedExpr> group_by_list,
                           WrapParsedExpr *having_expr,
                        ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `having_expr`

```
                           std::vector<WrapParsedExpr> group_by_list,
                           WrapParsedExpr *having_expr,
                        ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `highlight`

```
                           std::vector<WrapParsedExpr> select_list,
                           std::vector<WrapParsedExpr> highlight_list,
           ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `highlight_column_len`

```
        if (highlight != nullptr) {
            size_t highlight_column_len = highlight->size();
            for (size_t i = 0; i < highlight_column_l...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `highlight_list`

```
                           std::vector<WrapParsedExpr> select_list,
                           std::vector<WrapParsedExpr> highlight_list,
           ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## I

### `Import`

```

WrapQueryResult WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_options) {
 ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ImportOptions`

```

WrapQueryResult WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_options) {
 ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InExpr`

```

ParsedExpr *WrapInExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `IndexInfo`

```
                                const String &index_name,
                                WrapIndexInfo &wrap_index_info,
                            ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `IndexType`

```
            sparse_type.element_type = sparse_info->DataType();
            sparse_type.index_type = sparse_info->IndexType();
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Infinity`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InfinityThriftService`

```

extern template void InfinityThriftService::HandleArrayTypeRecursively<ArrayT>(String &output_str, const DataType &data_type, const ArrayT &data_valu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InitParameter`

```

    knn_expr->opt_params_ = new std::vector<InitParameter *>();
    for (auto &param : opt_params) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Insert`

```

InsertRowExpr *WrapInsertRowExpr::GetInsertRowExpr(Status &status) {
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InsertRowExpr`

```

InsertRowExpr *WrapInsertRowExpr::GetInsertRowExpr(Status &status) {
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Invalid`

```
            if (total_have_val != 1) {
                status = Status::InvalidConstantType();
                return nullptr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InvalidConstantType`

```
            if (total_have_val != 1) {
                status = Status::InvalidConstantType();
                return nullptr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InvalidEmbeddingDataType`

```
    } else {
        status = Status::InvalidEmbeddingDataType("unknown type");
        return {nullptr, 0};
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InvalidKnnDistanceType`

```
    if (knn_expr->distance_type_ == KnnDistanceType::kInvalid) {
        status = Status::InvalidKnnDistanceType();
        return nullptr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InvalidParameterValue`

```
    if (knn_expr->topn_ <= 0) {
        status = Status::InvalidParameterValue("topn", std::to_string(topn), "topn should be greater than 0");
       ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `InvalidParsedExprType`

```
        default:
            status = Status::InvalidParsedExprType();
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `IsOk`

```
    WrapQueryResult result(query_result.ErrorCode(), query_result.ErrorMsg());
    if (query_result.IsOk()) {
        std::shared_ptr<DataBlock> data_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i16_array_value`

```
        return {(void *)embedding_data.i8_array_value.data(), embedding_data.i8_array_value.size()};
    } else if (embedding_data.i16_array_value.siz...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i32`

```
        return {(void *)embedding_data.i16_array_value.data(), embedding_data.i16_array_value.size()};
    } else if (embedding_data.i32_array_value.s...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i32_array_value`

```
        return {(void *)embedding_data.i16_array_value.data(), embedding_data.i16_array_value.size()};
    } else if (embedding_data.i32_array_value.s...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i64`

```
        case LiteralType::kInteger: {
            constant_expr->integer_value_ = i64_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i64_array_idx`

```
        case LiteralType::kLongSparseArray: {
            constant_expr->long_sparse_array_.first.reserve(i64_array_idx.size());
            constant_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i64_array_value`

```
        case LiteralType::kIntegerArray: {
            constant_expr->long_array_ = i64_array_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i64_tensor_array_value`

```
            const auto total_have_val = static_cast<int>(!i64_tensor_value.empty()) + static_cast<int>(!f64_tensor_value.empty()) +
                  ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i64_tensor_value`

```
            };
            const auto total_have_val = static_cast<int>(!i64_tensor_value.empty()) + static_cast<int>(!f64_tensor_value.empty()) +
   ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i64_value`

```
        case LiteralType::kInteger: {
            constant_expr->integer_value_ = i64_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `i8_array_value`

```
        return {(void *)embedding_data.u8_array_value.data(), embedding_data.u8_array_value.size()};
    } else if (embedding_data.i8_array_value.size...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ignore_index`

```
        }
        if (param.param_name_ == "ignore_index" && param.param_value_ == "true") {
            knn_expr->ignore_index_ = true;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ignore_index_`

```
        if (param.param_name_ == "ignore_index" && param.param_value_ == "true") {
            knn_expr->ignore_index_ = true;
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `import`

```

import :config;
import :resource_manager;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `import_options`

```

WrapQueryResult WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_options) {
 ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `in_`

```
import update_statement;
import explain_statement;
import command_statement;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `in_expr`

```
import logical_type;
import in_expr;
import constant_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `include`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index`

```
import column_def;
import create_index_info;
import update_statement;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_comment`

```
                                const CreateIndexOptions &create_index_options,
                                const String &index_comment = "") {
  ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_info`

```
import column_def;
import create_index_info;
import update_statement;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_name`

```
    for (auto &param : opt_params) {
        if (param.param_name_ == "index_name") {
            knn_expr->index_name_ = param.param_value_;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_name_`

```
        if (param.param_name_ == "index_name") {
            knn_expr->index_name_ = param.param_value_;
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_names`

```
    SearchOptions options(match_expr->options_text_);
    if (options.options_.find("index_names") != options.options_.end()) {
        match_expr->in...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_names_`

```
    if (options.options_.find("index_names") != options.options_.end()) {
        match_expr->index_names_ = options.options_["index_names"];
    }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_param_list`

```
    {
        auto index_param_list = new std::vector<InitParameter *>();
        for (size_t j = 0; j < wrap_index_info.index_param_list.size(); ++j)...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_param_list_`

```
        }
        index_info->index_param_list_ = index_param_list;
    }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_span`

```
    for (size_t index = 0; index < row_count; ++index) {
        auto [data_span, index_span, nnz_size_t] = column_vector->GetSparseRaw(index);
      ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_type`

```
            auto &sparse_type = warp_data_type.sparse_type;
            type_info_ptr = SparseInfo::Make(sparse_type.element_type, sparse_type.index_t...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `index_type_`

```
    auto index_info = new IndexInfo();
    index_info->index_type_ = wrap_index_info.index_type;
    index_info->column_name_ = wrap_index_info.column...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `infinity`

```

module infinity_core;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `infinity_context`

```
import :query_options;
import :infinity_context;
import :session;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `infinity_core`

```

module infinity_core;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `infinity_exception`

```
import search_expr;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `infinity_thrift_service`

```
import :defer_op;
import :infinity_thrift_service;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `info_name`

```

WrapQueryResult WrapShowInfo(Infinity &instance, const String &info_name) {
    auto query_result = instance.ShowFunction(info_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `init_parameter`

```

        auto init_parameter = std::make_unique<InitParameter>();
        init_parameter->param_name_ = param.param_name_;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `insert`

```
InsertRowExpr *WrapInsertRowExpr::GetInsertRowExpr(Status &status) {
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
    insert_row_expr...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `insert_row_expr`

```
InsertRowExpr *WrapInsertRowExpr::GetInsertRowExpr(Status &status) {
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
    insert_row_expr...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `insert_rows`

```

WrapQueryResult WrapInsert(Infinity &instance, const String &db_name, const String &table_name, std::vector<WrapInsertRowExpr> &insert_rows) {
    if...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `insert_rows_ptr`

```
    }
    auto insert_rows_ptr = new std::vector<InsertRowExpr *>();
    DeferFn delete_insert_rows([&insert_rows_ptr] {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `instance`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `int`

```
import :column_vector;
import internal_types;
import :table_def;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `int16_t`

```
    if (embedding_data.u8_array_value.size() != 0) {
        auto ptr_i16 = (int16_t *)(embedding_data.u8_array_value.data());
        auto ptr_u8 = (...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `int64_t`

```
            auto create_vv = []<typename T>(const std::vector<std::vector<T>> &vv, ConstantExpr *output_constant_expr) {
                static_assert...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `int8_t`

```
        auto ptr_i16 = (int16_t *)(embedding_data.u8_array_value.data());
        auto ptr_u8 = (uint8_t *)(embedding_data.u8_array_value.data());
   ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `integer_value_`

```
        case LiteralType::kInteger: {
            constant_expr->integer_value_ = i64_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `internal_types`

```
import :column_vector;
import internal_types;
import :table_def;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `invalid`

```
        if (row_count != 4) {
            UnrecoverableError("ShowDatabase: query result is invalid.");
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `is_same_v`

```
            auto create_vv = []<typename T>(const std::vector<std::vector<T>> &vv, ConstantExpr *output_constant_expr) {
                static_assert...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## J

### `json`

```
    if (query_result.result_table_->total_hits_count_flag_) {
        nlohmann::json json_response;
        json_response["total_hits_count"] = query_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `json_response`

```
    if (query_result.result_table_->total_hits_count_flag_) {
        nlohmann::json json_response;
        json_response["total_hits_count"] = query_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## K

### `KnnDistanceType`

```
    knn_expr->distance_type_ = distance_type;
    if (knn_expr->distance_type_ == KnnDistanceType::kInvalid) {
        status = Status::InvalidKnnDist...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `KnnExpr`

```

ParsedExpr *WrapKnnExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `knn_expr`

```

    auto knn_expr = std::make_unique<KnnExpr>(false);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## L

### `ListDatabases`

```

WrapQueryResult WrapListDatabases(Infinity &instance) {
    auto query_result = instance.ListDatabases();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ListTableIndexes`

```

WrapQueryResult WrapListTableIndexes(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ListTabl...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ListTables`

```

WrapQueryResult WrapListTables(Infinity &instance, const String &db_name) {
    auto query_result = instance.ListTables(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `LiteralType`

```
    switch (literal_type) {
        case LiteralType::kBoolean: {
            constant_expr->bool_value_ = bool_value;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `LogicalType`

```
    switch (warp_data_type.logical_type) {
        case LogicalType::kEmbedding:
        case LogicalType::kMultiVector:
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `left`

```
    }
    in_expr->left_ = left->GetParsedExpr(status);
    in_expr->in_ = in;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `left_`

```
    }
    in_expr->left_ = left->GetParsedExpr(status);
    in_expr->in_ = in;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `length`

```
    for (const auto [data_ptr, data_size] : raw_data) {
        i32 length = data_size;
        std::memcpy(dst.data() + current_offset, &length, size...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `limit`

```
                           WrapParsedExpr *filter_expr,
                           WrapParsedExpr *limit_expr,
                           WrapParsedEx...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `limit_expr`

```
                           WrapParsedExpr *filter_expr,
                           WrapParsedExpr *limit_expr,
                           WrapParsedEx...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `literal_type`

```

    auto constant_expr = std::make_unique<ConstantExpr>(literal_type);
    switch (literal_type) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `logger`

```
import third_party;
import :logger;
import :query_options;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `logical`

```
import array_info;
import logical_type;
import in_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `logical_type`

```
import array_info;
import logical_type;
import in_expr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `long_array_`

```
        case LiteralType::kIntegerArray: {
            constant_expr->long_array_ = i64_array_value;
            break;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `long_sparse_array_`

```
        case LiteralType::kLongSparseArray: {
            constant_expr->long_sparse_array_.first.reserve(i64_array_idx.size());
            constant_...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `lower_bound`

```
    }
    between_expr->lower_bound_ = lower_bound->GetParsedExpr(status);
    if (status.code_ != ErrorCode::kOk) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `lower_bound_`

```
    }
    between_expr->lower_bound_ = lower_bound->GetParsedExpr(status);
    if (status.code_ != ErrorCode::kOk) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## M

### `Make`

```
            auto &sparse_type = warp_data_type.sparse_type;
            type_info_ptr = SparseInfo::Make(sparse_type.element_type, sparse_type.index_t...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `MatchExpr`

```

ParsedExpr *WrapMatchExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `MatchSparseExpr`

```

ParsedExpr *WrapMatchSparseExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `MatchTensorExpr`

```
    if (has_match_tensor_expr) {
        fusion_expr->match_tensor_expr_.reset(dynamic_cast<MatchTensorExpr *>(match_tensor_expr.GetParsedExpr(status)...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `make_shared`

```
                for (const auto &value_2 : vv) {
                    auto parsed_expr_2 = std::make_shared<ConstantExpr>(basic_type);
                ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `make_unique`

```

    auto constant_expr = std::make_unique<ConstantExpr>(literal_type);
    switch (literal_type) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `make_unique_for_overwrite`

```
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_tensor_expr->dimension_);
    match_tensor_expr->...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `match_expr`

```

    auto match_expr = std::make_unique<MatchExpr>();
    match_expr->fields_ = fields;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `match_exprs`

```
    auto search_expr = new SearchExpr();
    search_expr->match_exprs_.reserve(match_exprs.size());
    for (size_t i = 0; i < match_exprs.size(); ++i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `match_exprs_`

```
    auto search_expr = new SearchExpr();
    search_expr->match_exprs_.reserve(match_exprs.size());
    for (size_t i = 0; i < match_exprs.size(); ++i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `match_sparse_expr`

```

    auto match_sparse_expr = std::make_unique<MatchSparseExpr>(own_memory);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `match_tensor_expr`

```
    fusion_expr->options_ = std::make_shared<SearchOptions>(options_text);
    if (has_match_tensor_expr) {
        fusion_expr->match_tensor_expr_.re...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `match_tensor_expr_`

```
    if (has_match_tensor_expr) {
        fusion_expr->match_tensor_expr_.reset(dynamic_cast<MatchTensorExpr *>(match_tensor_expr.GetParsedExpr(status)...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `matching_text`

```
    match_expr->fields_ = fields;
    match_expr->matching_text_ = matching_text;
    match_expr->options_text_ = options_text;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `matching_text_`

```
    match_expr->fields_ = fields;
    match_expr->matching_text_ = matching_text;
    match_expr->options_text_ = options_text;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `memcpy`

```
    match_tensor_expr->query_tensor_data_ptr_ = std::make_unique_for_overwrite<char[]>(copy_bytes);
    std::memcpy(match_tensor_expr->query_tensor_da...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `method`

```
    auto fusion_expr = std::make_unique<FusionExpr>();
    fusion_expr->method_ = method;
    fusion_expr->options_ = std::make_shared<SearchOptions>(...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `method_`

```
    auto fusion_expr = std::make_unique<FusionExpr>();
    fusion_expr->method_ = method;
    fusion_expr->options_ = std::make_shared<SearchOptions>(...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `metric_type`

```

    match_sparse_expr->SetMetricType(metric_type);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## N

### `None`

```
    }
    return None;
}
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## O

### `Optimize`

```

WrapQueryResult WrapOptimize(Infinity &instance, const String &db_name, const String &table_name, WrapOptimizeOptions optimize_options) {
    Optimiz...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `OptimizeOptions`

```

WrapQueryResult WrapOptimize(Infinity &instance, const String &db_name, const String &table_name, WrapOptimizeOptions optimize_options) {
    Optimiz...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Optional`

```

Optional<WrapQueryResult> UnwrapColumnDefs(std::vector<WrapColumnDef> &column_defs, std::vector<ColumnDef *> &column_defs_ptr) {
    for (size_t i = ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `OrderByExpr`

```

OrderByExpr *WrapOrderByExpr::GetOrderByExpr(Status &status) {
    auto order_by_expr = new OrderByExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `OrderType`

```
    if (asc) {
        order_by_expr->type_ = OrderType::kAsc;
    } else {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## P

### `Pair`

```
    size_t all_size = 0;
    std::vector<Pair<const char *, size_t>> raw_data;
    for (size_t index = 0; index < row_count; ++index) {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ParsedExpr`

```

ParsedExpr *WrapConstantExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ParsedExprType`

```
    switch (type) {
        case ParsedExprType::kConstant:
            result = constant_expr.GetParsedExpr(status);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ProcessColumnFieldType`

```

void ProcessColumnFieldType(ColumnField &output_column_field, size_t row_count, const std::shared_ptr<ColumnVector> &column_vector) {
    switch (col...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ProcessColumns`

```

void ProcessColumns(const std::shared_ptr<DataBlock> &data_block, size_t column_count, std::vector<ColumnField> &columns) {
    auto row_count = data...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ProcessDataBlocks`

```

void ProcessDataBlocks(QueryResult &query_result, WrapQueryResult &wrap_query_result, std::vector<ColumnField> &columns) {
    size_t blocks_count = ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## Q

### `Query`

```
    }
    match_sparse_expr->SetQuerySparse(query_sparse_ptr);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `QueryResult`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## S

### `Search`

```
    match_expr->options_text_ = options_text;
    SearchOptions options(match_expr->options_text_);
    if (options.options_.find("index_names") != op...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SearchExpr`

```

ParsedExpr *WrapSearchExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SearchOptions`

```
    match_expr->options_text_ = options_text;
    SearchOptions options(match_expr->options_text_);
    if (options.options_.find("index_names") != op...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SegmentID`

```

WrapQueryResult WrapShowSegment(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id) {
    auto query_re...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Select`

```
    if (select_list.empty()) {
        return WrapQueryResult(ErrorCode::kEmptySelectFields, "[error] Select fields are empty");
    } else {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SetMetricType`

```

    match_sparse_expr->SetMetricType(metric_type);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SetOptParams`

```
    }
    match_sparse_expr->SetOptParams(topn, opt_params_ptr);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SetQuerySparse`

```
    }
    match_sparse_expr->SetQuerySparse(query_sparse_ptr);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SetScope`

```

WrapQueryResult WrapSetVariableOrConfig(Infinity &instance, const String &name, bool value, SetScope scope) {
    auto query_result = instance.SetVar...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SetSearchColumn`

```
    }
    match_sparse_expr->SetSearchColumn(column_expr_ptr);

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SetSearchMethodStr`

```
    auto match_tensor_expr = std::make_unique<MatchTensorExpr>(own_memory);
    match_tensor_expr->SetSearchMethodStr(search_method);
    match_tensor...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SetVariableOrConfig`

```

WrapQueryResult WrapSetVariableOrConfig(Infinity &instance, const String &name, bool value, SetScope scope) {
    auto query_result = instance.SetVar...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowBlock`

```
WrapQueryResult
WrapShowBlock(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id, const BlockID &block_i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowBlockColumn`

```

WrapQueryResult WrapShowBlockColumn(Infinity &instance,
                                    const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowBlocks`

```

WrapQueryResult WrapShowBlocks(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id) {
    auto query_res...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowColumns`

```

WrapQueryResult WrapShowColumns(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ShowColumns(d...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowConfig`

```

WrapQueryResult WrapShowConfig(Infinity &instance, const String &config_name) {
    auto query_result = instance.ShowConfig(config_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowConfigs`

```

WrapQueryResult WrapShowConfigs(Infinity &instance) {
    auto query_result = instance.ShowConfigs();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowDatabase`

```

WrapQueryResult WrapShowDatabase(Infinity &instance, const String &db_name) {
    auto query_result = instance.ShowDatabase(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowFunction`

```
WrapQueryResult WrapShowInfo(Infinity &instance, const String &info_name) {
    auto query_result = instance.ShowFunction(info_name);
    return WrapQ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowIndex`

```

WrapQueryResult WrapShowIndex(Infinity &instance, const String &db_name, const String &table_name, const String &index_name) {
    auto query_result ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowSegment`

```

WrapQueryResult WrapShowSegment(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id) {
    auto query_re...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowSegments`

```

WrapQueryResult WrapShowSegments(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ShowSegments...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowTable`

```

WrapQueryResult WrapShowTable(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ShowTable(db_na...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowTables`

```

WrapQueryResult WrapShowTables(Infinity &instance, const String &db_name) {
    auto query_result = instance.ShowTables(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowVariable`

```

WrapQueryResult WrapShowVariable(Infinity &instance, const String &variable_name, SetScope scope) {
    auto query_result = instance.ShowVariable(var...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ShowVariables`

```

WrapQueryResult WrapShowVariables(Infinity &instance, SetScope scope) {
    auto query_result = instance.ShowVariables(scope);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Size`

```
    match_tensor_expr->dimension_ = dimension;
    const auto copy_bytes = EmbeddingT::EmbeddingSize(match_tensor_expr->embedding_data_type_, match_te...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Span`

```
    for (size_t index = 0; index < row_count; ++index) {
        Span<const char> data = column_vector->GetVarchar(index);
        all_size += sizeof(...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SparseInfo`

```
            auto &sparse_type = warp_data_type.sparse_type;
            type_info_ptr = SparseInfo::Make(sparse_type.element_type, sparse_type.index_t...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `SparseStoreType`

```
            auto &sparse_type = warp_data_type.sparse_type;
            type_info_ptr = SparseInfo::Make(sparse_type.element_type, sparse_type.index_t...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Status`

```

ParsedExpr *WrapConstantExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `String`

```
        }
        case LiteralType::kString: {
            constant_expr->str_value_ = strdup(str_value.c_str());
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## T

### `TableConstraint`

```
                                WrapCreateTableOptions create_table_options) {
    std::vector<TableConstraint *> constraints;
    std::vector<ColumnD...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `TableDef`

```

void HandleColumnDef(WrapQueryResult &wrap_query_result, size_t column_count, std::shared_ptr<TableDef> table_def, std::vector<ColumnField> &all_colu...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ToLower`

```
        auto &column_name = columns[i];
        ToLower(column_name);
        if (column_name == "_row_id") {
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `ToString`

```
    if (column_data_type.type() != LogicalType::kArray) {
        UnrecoverableError(fmt::format("{}: Unexpected data type: {}, expect Array!", __func...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Tuple`

```

Tuple<void *, i64> GetEmbeddingDataTypeDataPtrFromProto(const EmbeddingData &embedding_data, Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Type`

```
    switch (literal_type) {
        case LiteralType::kBoolean: {
            constant_expr->bool_value_ = bool_value;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `TypeInfo`

```
DataType GetDataTypeFromWrapDataType(const WrapDataType &warp_data_type) {
    std::shared_ptr<TypeInfo> type_info_ptr = nullptr;
    switch (warp_dat...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## U

### `Unexpected`

```
    if (column_data_type.type() != LogicalType::kArray) {
        UnrecoverableError(fmt::format("{}: Unexpected data type: {}, expect Array!", __func...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `UnrecoverableError`

```
        if (row_count != 4) {
            UnrecoverableError("ShowDatabase: query result is invalid.");
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `UnrecoverableException`

```
        default: {
            throw UnrecoverableException("Unsupported column type");
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Unsupported`

```
        default: {
            throw UnrecoverableException("Unsupported column type");
        }
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `UnwrapColumnDefs`

```

Optional<WrapQueryResult> UnwrapColumnDefs(std::vector<WrapColumnDef> &column_defs, std::vector<ColumnDef *> &column_defs_ptr) {
    for (size_t i = ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `Update`

```

UpdateExpr *WrapUpdateExpr::GetUpdateExpr(Status &status) {
    auto update_expr = new UpdateExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `UpdateExpr`

```

UpdateExpr *WrapUpdateExpr::GetUpdateExpr(Status &status) {
    auto update_expr = new UpdateExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## V

### `Value`

```
    if (knn_expr->topn_ <= 0) {
        status = Status::InvalidParameterValue("topn", std::to_string(topn), "topn should be greater than 0");
       ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## W

### `WrapAddColumns`

```

WrapQueryResult WrapAddColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<WrapColumnDef> wrapped_column_defs) {...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapBetweenExpr`

```

ParsedExpr *WrapBetweenExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapColumnDef`

```

Optional<WrapQueryResult> UnwrapColumnDefs(std::vector<WrapColumnDef> &column_defs, std::vector<ColumnDef *> &column_defs_ptr) {
    for (size_t i = ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapColumnExpr`

```

ParsedExpr *WrapColumnExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapConstantExpr`

```

ParsedExpr *WrapConstantExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapCreateDatabase`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapCreateIndex`

```

WrapQueryResult WrapCreateIndex(Infinity &instance,
                                const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapCreateTable`

```

WrapQueryResult WrapCreateTable(Infinity &instance,
                                const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapCreateTableOptions`

```
                                std::vector<WrapColumnDef> column_defs,
                                WrapCreateTableOptions create_table_options) {...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapDataType`

```

DataType GetDataTypeFromWrapDataType(const WrapDataType &warp_data_type) {
    std::shared_ptr<TypeInfo> type_info_ptr = nullptr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapDelete`

```

WrapQueryResult WrapDelete(Infinity &instance, const String &db_name, const String &table_name, WrapParsedExpr *wrap_filter) {
    ParsedExpr *filter...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapDropColumns`

```

WrapQueryResult WrapDropColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<String> column_names) {
    auto que...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapDropDatabase`

```

WrapQueryResult WrapDropDatabase(Infinity &instance, const String &db_name, const DropDatabaseOptions &options) {
    auto query_result = instance.Dr...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapDropIndex`

```

WrapQueryResult WrapDropIndex(Infinity &instance,
                              const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapDropTable`

```

WrapQueryResult WrapDropTable(Infinity &instance, const String &db_name, const String &table_name, const DropTableOptions &drop_table_options) {
    ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapEmbeddingType`

```
            proto_data_type.logical_type = data_type.type();
            WrapEmbeddingType &embedding_type = proto_data_type.embedding_type;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapExplain`

```

WrapQueryResult WrapExplain(Infinity &instance,
                            const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapExport`

```

WrapQueryResult WrapExport(Infinity &instance,
                           const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapFlush`

```

WrapQueryResult WrapFlush(Infinity &instance) {
    auto query_result = instance.Flush();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapFunctionExpr`

```

ParsedExpr *WrapFunctionExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapFusionExpr`

```

ParsedExpr *WrapFusionExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapGetDatabase`

```

WrapQueryResult WrapGetDatabase(Infinity &instance, const String &db_name) {
    auto query_result = instance.GetDatabase(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapGetTable`

```

WrapQueryResult WrapGetTable(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.GetTable(db_name...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapImport`

```

WrapQueryResult WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_options) {
 ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapInExpr`

```

ParsedExpr *WrapInExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapIndexInfo`

```
                                const String &index_name,
                                WrapIndexInfo &wrap_index_info,
                            ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapInsert`

```

InsertRowExpr *WrapInsertRowExpr::GetInsertRowExpr(Status &status) {
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapInsertRowExpr`

```

InsertRowExpr *WrapInsertRowExpr::GetInsertRowExpr(Status &status) {
    auto insert_row_expr = std::make_unique<InsertRowExpr>();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapKnnExpr`

```

ParsedExpr *WrapKnnExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapListDatabases`

```

WrapQueryResult WrapListDatabases(Infinity &instance) {
    auto query_result = instance.ListDatabases();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapListTableIndexes`

```

WrapQueryResult WrapListTableIndexes(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ListTabl...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapListTables`

```

WrapQueryResult WrapListTables(Infinity &instance, const String &db_name) {
    auto query_result = instance.ListTables(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapMatchExpr`

```

ParsedExpr *WrapMatchExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapMatchSparseExpr`

```

ParsedExpr *WrapMatchSparseExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapMatchTensorExpr`

```

ParsedExpr *WrapMatchTensorExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapOptimize`

```

WrapQueryResult WrapOptimize(Infinity &instance, const String &db_name, const String &table_name, WrapOptimizeOptions optimize_options) {
    Optimiz...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapOptimizeOptions`

```

WrapQueryResult WrapOptimize(Infinity &instance, const String &db_name, const String &table_name, WrapOptimizeOptions optimize_options) {
    Optimiz...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapOrderByExpr`

```

OrderByExpr *WrapOrderByExpr::GetOrderByExpr(Status &status) {
    auto order_by_expr = new OrderByExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapParsedExpr`

```

ParsedExpr *WrapParsedExpr::GetParsedExpr(Status &status) {
    ParsedExpr *result = nullptr;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapQuery`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapQueryResult`

```

WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment) {
    auto...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapSearch`

```

ParsedExpr *WrapSearchExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapSearchExpr`

```

ParsedExpr *WrapSearchExpr::GetParsedExpr(Status &status) {
    status.code_ = ErrorCode::kOk;
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapSetVariableOrConfig`

```

WrapQueryResult WrapSetVariableOrConfig(Infinity &instance, const String &name, bool value, SetScope scope) {
    auto query_result = instance.SetVar...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowBlock`

```
WrapQueryResult
WrapShowBlock(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id, const BlockID &block_i...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowBlockColumn`

```

WrapQueryResult WrapShowBlockColumn(Infinity &instance,
                                    const String &db_name,
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowBlocks`

```

WrapQueryResult WrapShowBlocks(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id) {
    auto query_res...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowColumns`

```

WrapQueryResult WrapShowColumns(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ShowColumns(d...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowConfig`

```

WrapQueryResult WrapShowConfig(Infinity &instance, const String &config_name) {
    auto query_result = instance.ShowConfig(config_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowConfigs`

```

WrapQueryResult WrapShowConfigs(Infinity &instance) {
    auto query_result = instance.ShowConfigs();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowCurrentNode`

```

WrapQueryResult WrapShowCurrentNode(Infinity &instance) {
    auto query_result = instance.AdminShowCurrentNode();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowDatabase`

```

WrapQueryResult WrapShowDatabase(Infinity &instance, const String &db_name) {
    auto query_result = instance.ShowDatabase(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowIndex`

```

WrapQueryResult WrapShowIndex(Infinity &instance, const String &db_name, const String &table_name, const String &index_name) {
    auto query_result ...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowInfo`

```

WrapQueryResult WrapShowInfo(Infinity &instance, const String &info_name) {
    auto query_result = instance.ShowFunction(info_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowSegment`

```

WrapQueryResult WrapShowSegment(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id) {
    auto query_re...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowSegments`

```

WrapQueryResult WrapShowSegments(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ShowSegments...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowTable`

```

WrapQueryResult WrapShowTable(Infinity &instance, const String &db_name, const String &table_name) {
    auto query_result = instance.ShowTable(db_na...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowTables`

```

WrapQueryResult WrapShowTables(Infinity &instance, const String &db_name) {
    auto query_result = instance.ShowTables(db_name);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowVariable`

```

WrapQueryResult WrapShowVariable(Infinity &instance, const String &variable_name, SetScope scope) {
    auto query_result = instance.ShowVariable(var...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapShowVariables`

```

WrapQueryResult WrapShowVariables(Infinity &instance, SetScope scope) {
    auto query_result = instance.ShowVariables(scope);
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapSparseType`

```
            proto_data_type.logical_type = data_type.type();
            WrapSparseType &sparse_type = proto_data_type.sparse_type;

```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapUpdate`

```

UpdateExpr *WrapUpdateExpr::GetUpdateExpr(Status &status) {
    auto update_expr = new UpdateExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `WrapUpdateExpr`

```

UpdateExpr *WrapUpdateExpr::GetUpdateExpr(Status &status) {
    auto update_expr = new UpdateExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


## _

### `_create_timestamp`

```
            export_columns->emplace_back(expr);
        } else if (column_name == "_create_timestamp") {
            FunctionExpr *expr = new Function...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `_delete_timestamp`

```
            export_columns->emplace_back(expr);
        } else if (column_name == "_delete_timestamp") {
            FunctionExpr *expr = new Function...
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)

### `_row_id`

```
        ToLower(column_name);
        if (column_name == "_row_id") {
            FunctionExpr *expr = new FunctionExpr();
```

[↑ Back to docs](wrap_infinity_cpp_deprecate_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
