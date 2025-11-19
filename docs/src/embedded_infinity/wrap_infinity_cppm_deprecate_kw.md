# Keywords Index: wrap_infinity.cppm.deprecate

**Source:** `src/embedded_infinity/wrap_infinity.cppm.deprecate`
**Total Keywords:** 304

---


## A

### `alias_name`

```
    WrapInExpr in_expr;
    String alias_name;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `arguments`

```
    std::shared_ptr<WrapParsedExpr> left;
    std::vector<std::shared_ptr<WrapParsedExpr>> arguments;
    bool in{true};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `array_type`

```
    WrapSparseType sparse_type;
    std::shared_ptr<WrapDataType> array_type;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `asc`

```
export struct WrapOrderByExpr {
    WrapOrderByExpr(WrapParsedExpr expr, bool asc) : expr(expr), asc(asc) {}
    WrapParsedExpr expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## B

### `BigIntT`

```
    String store_dir;
    BigIntT table_count;
    String comment;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `BlockID`

```
export WrapQueryResult
WrapShowBlock(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id, const BlockID &...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `between_expr`

```
import function_expr;
import between_expr;
import parsed_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `bf16_array_value`

```
    std::vector<double> f16_array_value;
    std::vector<double> bf16_array_value;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `block_id`

```
export WrapQueryResult
WrapShowBlock(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id, const BlockID &...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `bool`

```
    LiteralType literal_type;
    bool bool_value;
    i64 i64_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `bool_array_value`

```
export struct EmbeddingData {
    std::vector<bool> bool_array_value;
    std::vector<int16_t> u8_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `bool_value`

```
    LiteralType literal_type;
    bool bool_value;
    i64 i64_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `bytes`

```
    LogicalType column_type;
    std::vector<nb::bytes> column_vectors;
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## C

### `ColumnField`

```

export struct ColumnField {
    LogicalType column_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `ConflictType`

```
export struct WrapCreateTableOptions {
    ConflictType conflict_type_{ConflictType::kError};
    std::vector<InitParameter> properties_;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `ConstraintType`

```
    String column_name;
    Set<ConstraintType> constraints;
    WrapConstantExpr constant_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `CreateDatabaseOptions`

```

export WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `CreateIndexOptions`

```
                                       WrapIndexInfo &wrap_index_info,
                                       const CreateIndexOptions &create_index_o...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `char`

```
    WrapQueryResult() = default;
    WrapQueryResult(ErrorCode error_code, const char *error_msg) : error_code(error_code) {
        if (error_msg != ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_data`

```
    WrapColumnField() = default;
    WrapColumnField(const String &column_name, const String &column_data) : column_name(column_name), column_data(col...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_def`

```
import insert_row_expr;
import column_def;
import create_index_info;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_defs`

```
    std::vector<String> names;
    std::vector<WrapColumnDef> column_defs;
    std::vector<ColumnField> column_fields;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_expr`

```
import match_sparse_expr;
import column_expr;
import function_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_fields`

```
    std::vector<WrapColumnDef> column_defs;
    std::vector<ColumnField> column_fields;
    String extra_result;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_id`

```
                                           const BlockID &block_id,
                                           const size_t &column_id);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_name`

```
    std::vector<nb::bytes> column_vectors;
    String column_name;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_names`

```

export WrapQueryResult WrapDropColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<String> column_names);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_type`

```
export struct ColumnField {
    LogicalType column_type;
    std::vector<nb::bytes> column_vectors;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `column_vectors`

```
    LogicalType column_type;
    std::vector<nb::bytes> column_vectors;
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `columns`

```
export struct WrapInsertRowExpr {
    std::vector<String> columns;
    std::vector<WrapConstantExpr> values;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `command_statement`

```
import explain_statement;
import command_statement;
import select_statement;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `comment`

```
    WrapConstantExpr constant_expr;
    String comment;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `config`

```

import :config;
import :resource_manager;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `config_name`

```

export WrapQueryResult WrapShowConfig(Infinity &instance, const String &config_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `conflict_type_`

```
export struct WrapCreateTableOptions {
    ConflictType conflict_type_{ConflictType::kError};
    std::vector<InitParameter> properties_;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import knn_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import knn_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `constraints`

```
    String column_name;
    Set<ConstraintType> constraints;
    WrapConstantExpr constant_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `create_index_info`

```
import column_def;
import create_index_info;
import update_statement;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `create_index_options`

```
                                       WrapIndexInfo &wrap_index_info,
                                       const CreateIndexOptions &create_index_o...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `create_table_options`

```
                                       std::vector<WrapColumnDef> column_defs,
                                       WrapCreateTableOptions create_ta...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `cstring`

```

#include <cstring>
#include <nanobind/nanobind.h>
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `curly_brackets_array`

```
    std::vector<i64> i64_array_idx;
    std::vector<std::shared_ptr<WrapConstantExpr>> curly_brackets_array;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## D

### `Database`

```

export WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `DropDatabaseOptions`

```

export WrapQueryResult WrapDropDatabase(Infinity &instance, const String &db_name, const DropDatabaseOptions &options);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `DropIndexOptions`

```
                                     const String &index_name,
                                     const DropIndexOptions &drop_index_option);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `DropTableOptions`

```

export WrapQueryResult WrapDropTable(Infinity &instance, const String &db_name, const String &table_name, const DropTableOptions &drop_table_options)...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `data_type`

```
import :infinity;
import data_type;
import type_info;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `database`

```
    String extra_result;
    // show database
    String database_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `database_name`

```
    // show database
    String database_name;
    String store_dir;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `db_name`

```

export WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `default`

```
export struct WrapColumnField {
    WrapColumnField() = default;
    WrapColumnField(const String &column_name, const String &column_data) : column_na...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `deleted_rows`

```
    String index_type;
    BigIntT deleted_rows;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `dimension`

```
    EmbeddingDataType element_type;
    size_t dimension;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `distance_type`

```
    EmbeddingDataType embedding_data_type{EmbeddingDataType::kElemInvalid};
    KnnDistanceType distance_type{KnnDistanceType::kInvalid};
    i64 topn...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `distinct`

```
    std::vector<std::shared_ptr<WrapParsedExpr>> arguments;
    bool distinct{false};

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `double`

```
    std::vector<int64_t> i64_array_value;
    std::vector<double> f32_array_value;
    std::vector<double> f64_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `drop_index_option`

```
                                     const String &index_name,
                                     const DropIndexOptions &drop_index_option);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `drop_table_options`

```

export WrapQueryResult WrapDropTable(Infinity &instance, const String &db_name, const String &table_name, const DropTableOptions &drop_table_options)...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## E

### `EmbeddingData`

```
export struct WrapEmbeddingType {
    EmbeddingDataType element_type;
    size_t dimension;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `EmbeddingDataType`

```
export struct WrapEmbeddingType {
    EmbeddingDataType element_type;
    size_t dimension;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `ErrorCode`

```
export struct WrapQueryResult {
    ErrorCode error_code;
    String error_msg;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `ExplainType`

```
                                   const String &table_name,
                                   ExplainType explain_type,
                            ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `ExportOptions`

```
                                  const String &path,
                                  ExportOptions export_options);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `element_type`

```
export struct WrapEmbeddingType {
    EmbeddingDataType element_type;
    size_t dimension;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `else`

```
            this->error_msg = String(error_msg);
        } else {
            this->error_msg = "";
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `embedded`

```

// For embedded sqllogictest
export WrapQueryResult WrapQuery(Infinity &instance, const String &query_text);
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `embedding_data`

```
    WrapColumnExpr column_expr;
    EmbeddingData embedding_data;
    EmbeddingDataType embedding_data_type{EmbeddingDataType::kElemInvalid};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `embedding_data_type`

```
    EmbeddingData embedding_data;
    EmbeddingDataType embedding_data_type{EmbeddingDataType::kElemInvalid};
    KnnDistanceType distance_type{KnnDis...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `embedding_info`

```
import knn_expr;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `embedding_type`

```
import extra_ddl_info;
import embedding_type;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `error_code`

```
export struct WrapQueryResult {
    ErrorCode error_code;
    String error_msg;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `error_msg`

```
    ErrorCode error_code;
    String error_msg;
    std::vector<String> names;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `explain_statement`

```
import update_statement;
import explain_statement;
import command_statement;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `explain_type`

```
                                   const String &table_name,
                                   ExplainType explain_type,
                            ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `export`

```

export module infinity_core:wrap_infinity;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `export_options`

```
                                  const String &path,
                                  ExportOptions export_options);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `expr`

```
import :session;
import parsed_expr;
import search_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `expr_type`

```
    WrapParsedExpr() = default;
    WrapParsedExpr(ParsedExprType expr_type) : type(expr_type) {};
    ParsedExprType type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `extra_ddl_info`

```
import internal_types;
import extra_ddl_info;
import embedding_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `extra_result`

```
    std::vector<ColumnField> column_fields;
    String extra_result;
    // show database
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## F

### `For`

```

// For embedded sqllogictest
export WrapQueryResult WrapQuery(Infinity &instance, const String &query_text);
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `f16_array_value`

```
    std::vector<double> f64_array_value;
    std::vector<double> f16_array_value;
    std::vector<double> bf16_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `f32_array_value`

```
    std::vector<int64_t> i64_array_value;
    std::vector<double> f32_array_value;
    std::vector<double> f64_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `f64`

```
    i64 i64_value;
    f64 f64_value;
    String str_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `f64_array_value`

```
    std::vector<i64> i64_array_value;
    std::vector<f64> f64_array_value;
    std::vector<std::vector<i64>> i64_tensor_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `f64_tensor_array_value`

```
    std::vector<std::vector<std::vector<i64>>> i64_tensor_array_value;
    std::vector<std::vector<std::vector<f64>>> f64_tensor_array_value;
    std:...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `f64_tensor_value`

```
    std::vector<std::vector<i64>> i64_tensor_value;
    std::vector<std::vector<f64>> f64_tensor_value;
    std::vector<std::vector<std::vector<i64>>>...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `f64_value`

```
    i64 i64_value;
    f64 f64_value;
    String str_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `false`

```
    WrapColumnExpr() = default;
    bool star{false};
    std::vector<String> names{};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `fields`

```
    std::vector<WrapColumnDef> column_defs;
    std::vector<ColumnField> column_fields;
    String extra_result;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `filter`

```
    std::vector<InitParameter> opt_params{};
    std::shared_ptr<WrapParsedExpr> filter_expr{};

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `filter_expr`

```
    std::vector<InitParameter> opt_params{};
    std::shared_ptr<WrapParsedExpr> filter_expr{};

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `for`

```

// wrap Infinity function for nanobind infinity
namespace infinity {
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `func_name`

```
    WrapFunctionExpr() = default;
    String func_name{};
    std::vector<std::shared_ptr<WrapParsedExpr>> arguments;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `function`

```
import column_expr;
import function_expr;
import between_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import between_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `functions`

```

// Database related functions
export WrapQueryResult WrapCreateTable(Infinity &instance,
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `fusion_expr`

```
import match_expr;
import fusion_expr;
import match_tensor_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `fusion_exprs`

```
    std::vector<WrapParsedExpr> match_exprs;
    std::vector<WrapFusionExpr> fusion_exprs;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## G

### `GetInsertRowExpr`

```

    InsertRowExpr *GetInsertRowExpr(Status &status);
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `GetOrderByExpr`

```

    OrderByExpr *GetOrderByExpr(Status &status);
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `GetParsedExpr`

```

    ParsedExpr *GetParsedExpr(Status &status);
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `GetUpdateExpr`

```
    WrapParsedExpr value;
    UpdateExpr *GetUpdateExpr(Status &status);
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `generated`

```
    std::vector<String> names{};
    bool generated{false};

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `group_by_list`

```
                                   std::vector<WrapOrderByExpr> order_by_list,
                                   std::vector<WrapParsedExpr> group_by...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## H

### `has_match_tensor_expr`

```
    WrapMatchTensorExpr match_tensor_expr;
    bool has_match_tensor_expr{false};

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `having_expr`

```
                                   std::vector<WrapParsedExpr> group_by_list,
                                   WrapParsedExpr *having_expr,
        ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `highlight_list`

```
                                   std::vector<WrapParsedExpr> select_list,
                                   std::vector<WrapParsedExpr> highlight_l...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## I

### `ImportOptions`

```
export WrapQueryResult
WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_option...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `IndexType`

```
export struct WrapIndexInfo {
    IndexType index_type;
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `Infinity`

```

// wrap Infinity function for nanobind infinity
namespace infinity {
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `InitParameter`

```
    ConflictType conflict_type_{ConflictType::kError};
    std::vector<InitParameter> properties_;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `InsertRowExpr`

```

export struct WrapInsertRowExpr {
    std::vector<String> columns;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i16_array_value`

```
    std::vector<int16_t> i8_array_value;
    std::vector<int16_t> i16_array_value;
    std::vector<int32_t> i32_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i32_array_value`

```
    std::vector<int16_t> i16_array_value;
    std::vector<int32_t> i32_array_value;
    std::vector<int64_t> i64_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i64`

```
    bool bool_value;
    i64 i64_value;
    f64 f64_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i64_array_idx`

```
    std::vector<std::vector<std::vector<f64>>> f64_tensor_array_value;
    std::vector<i64> i64_array_idx;
    std::vector<std::shared_ptr<WrapConstan...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i64_array_value`

```
    String str_value;
    std::vector<i64> i64_array_value;
    std::vector<f64> f64_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i64_tensor_array_value`

```
    std::vector<std::vector<f64>> f64_tensor_value;
    std::vector<std::vector<std::vector<i64>>> i64_tensor_array_value;
    std::vector<std::vector...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i64_tensor_value`

```
    std::vector<f64> f64_array_value;
    std::vector<std::vector<i64>> i64_tensor_value;
    std::vector<std::vector<f64>> f64_tensor_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i64_value`

```
    bool bool_value;
    i64 i64_value;
    f64 f64_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `i8_array_value`

```
    std::vector<int16_t> u8_array_value;
    std::vector<int16_t> i8_array_value;
    std::vector<int16_t> i16_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `import`

```

import :config;
import :resource_manager;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `import_options`

```
export WrapQueryResult
WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_option...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `in_expr`

```
    WrapSearchExpr search_expr;
    WrapInExpr in_expr;
    String alias_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `include`

```

#include <cstring>
#include <nanobind/nanobind.h>
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `index`

```
import column_def;
import create_index_info;
import update_statement;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `index_comment`

```
                                       const CreateIndexOptions &create_index_options,
                                       const String &index_comm...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `index_name`

```
export struct WrapOptimizeOptions {
    String index_name_;
    std::vector<InitParameter> opt_params_;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `index_name_`

```
export struct WrapOptimizeOptions {
    String index_name_;
    std::vector<InitParameter> opt_params_;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `index_param_list`

```
    String column_name;
    std::vector<InitParameter> index_param_list;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `index_type`

```
    EmbeddingDataType element_type;
    EmbeddingDataType index_type;
    size_t dimension;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `infinity`

```

export module infinity_core:wrap_infinity;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `infinity_context`

```
import :query_options;
import :infinity_context;
import :session;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `infinity_core`

```

export module infinity_core:wrap_infinity;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `info_name`

```

export WrapQueryResult WrapShowInfo(Infinity &instance, const String &info_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `insert_row_expr`

```
import search_expr;
import insert_row_expr;
import column_def;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `insert_rows`

```

export WrapQueryResult WrapInsert(Infinity &instance, const String &db_name, const String &table_name, std::vector<WrapInsertRowExpr> &insert_rows);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `instance`

```

export WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `int16_t`

```
    std::vector<bool> bool_array_value;
    std::vector<int16_t> u8_array_value;
    std::vector<int16_t> i8_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `int32_t`

```
    std::vector<int16_t> i16_array_value;
    std::vector<int32_t> i32_array_value;
    std::vector<int64_t> i64_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `int64_t`

```
    std::vector<int32_t> i32_array_value;
    std::vector<int64_t> i64_array_value;
    std::vector<double> f32_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `internal_types`

```
import search_expr;
import internal_types;
import extra_ddl_info;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## K

### `KnnDistanceType`

```
    EmbeddingDataType embedding_data_type{EmbeddingDataType::kElemInvalid};
    KnnDistanceType distance_type{KnnDistanceType::kInvalid};
    i64 topn...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `knn_expr`

```
import constant_expr;
import knn_expr;
import embedding_info;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## L

### `LiteralType`

```
export struct WrapConstantExpr {
    LiteralType literal_type;
    bool bool_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `LogicalType`

```
export struct ColumnField {
    LogicalType column_type;
    std::vector<nb::bytes> column_vectors;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `left`

```
    WrapInExpr() = default;
    std::shared_ptr<WrapParsedExpr> left;
    std::vector<std::shared_ptr<WrapParsedExpr>> arguments;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `limit_expr`

```
                                   WrapParsedExpr *filter_expr,
                                   WrapParsedExpr *limit_expr,
                       ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `literal_type`

```
export struct WrapConstantExpr {
    LiteralType literal_type;
    bool bool_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `logical_type`

```
import type_info;
import logical_type;
import constant_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `lower_bound`

```
    std::shared_ptr<WrapParsedExpr> upper_bound{nullptr};
    std::shared_ptr<WrapParsedExpr> lower_bound{nullptr};
    ParsedExpr *GetParsedExpr(Stat...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## M

### `match_expr`

```
import search_options;
import match_expr;
import fusion_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `match_exprs`

```
export struct WrapSearchExpr {
    std::vector<WrapParsedExpr> match_exprs;
    std::vector<WrapFusionExpr> fusion_exprs;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `match_sparse_expr`

```
import match_tensor_expr;
import match_sparse_expr;
import column_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `match_tensor_expr`

```
import fusion_expr;
import match_tensor_expr;
import match_sparse_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `matching_text`

```
    String fields;
    String matching_text;
    String options_text;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `method`

```
    bool own_memory;
    String search_method{};
    WrapColumnExpr column_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `metric_type`

```
    WrapConstantExpr sparse_expr;
    String metric_type;
    i64 topn;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `module`

```
module;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## N

### `name`

```

namespace nb = nanobind;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `names`

```

namespace nb = nanobind;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `namespace`

```

namespace nb = nanobind;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `nanobind`

```
#include <cstring>
#include <nanobind/nanobind.h>
#include <string>
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `nb`

```

namespace nb = nanobind;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `nullptr`

```
    WrapQueryResult(ErrorCode error_code, const char *error_msg) : error_code(error_code) {
        if (error_msg != nullptr) {
            this->erro...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## O

### `OrderByExpr`

```

export struct WrapOrderByExpr;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `offset_expr`

```
                                   WrapParsedExpr *limit_expr,
                                   WrapParsedExpr *offset_expr);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `opt_params`

```
    String index_name_;
    std::vector<InitParameter> opt_params_;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `opt_params_`

```
    String index_name_;
    std::vector<InitParameter> opt_params_;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `optimize_options`

```

export WrapQueryResult WrapOptimize(Infinity &instance, const String &db_name, const String &table_name, WrapOptimizeOptions optimize_options);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `options`

```
import :query_result;
import :query_options;
import :infinity_context;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `options_text`

```
    String matching_text;
    String options_text;
    std::shared_ptr<WrapParsedExpr> filter_expr{};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `order_by_list`

```
                                   std::vector<WrapParsedExpr> highlight_list,
                                   std::vector<WrapOrderByExpr> order_b...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `own_memory`

```
export struct WrapMatchTensorExpr {
    bool own_memory;
    String search_method{};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## P

### `ParsedExpr`

```

    ParsedExpr *GetParsedExpr(Status &status);
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `ParsedExprType`

```
    WrapParsedExpr() = default;
    WrapParsedExpr(ParsedExprType expr_type) : type(expr_type) {};
    ParsedExprType type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `parsed_expr`

```
import :session;
import parsed_expr;
import search_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `path`

```
export WrapQueryResult
WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_option...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `properties_`

```
    ConflictType conflict_type_{ConflictType::kError};
    std::vector<InitParameter> properties_;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## Q

### `query_options`

```
import :query_result;
import :query_options;
import :infinity_context;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `query_result`

```
import :status;
import :query_result;
import :query_options;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `query_text`

```
// For embedded sqllogictest
export WrapQueryResult WrapQuery(Infinity &instance, const String &query_text);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## R

### `related`

```

// Database related functions
export WrapQueryResult WrapCreateTable(Infinity &instance,
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `resource_manager`

```
import :config;
import :resource_manager;
import :task_scheduler;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## S

### `SegmentID`

```

export WrapQueryResult WrapShowSegment(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `Set`

```
    String column_name;
    Set<ConstraintType> constraints;
    WrapConstantExpr constant_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `SetScope`

```

export WrapQueryResult WrapSetVariableOrConfig(Infinity &instance, const String &name, bool value, SetScope scope);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `Status`

```

    ParsedExpr *GetParsedExpr(Status &status);
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `String`

```
    std::vector<nb::bytes> column_vectors;
    String column_name;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `scope`

```

export WrapQueryResult WrapSetVariableOrConfig(Infinity &instance, const String &name, bool value, SetScope scope);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `search_expr`

```
import parsed_expr;
import search_expr;
import insert_row_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `search_method`

```
    bool own_memory;
    String search_method{};
    WrapColumnExpr column_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `search_options`

```
import statement_common;
import search_options;
import match_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `segment_id`

```

export WrapQueryResult WrapShowSegment(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `select_list`

```
                                   ExplainType explain_type,
                                   std::vector<WrapParsedExpr> select_list,
             ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `select_statement`

```
import command_statement;
import select_statement;
import :infinity;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `session`

```
import :infinity_context;
import :session;
import parsed_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `shared_ptr`

```
    WrapSparseType sparse_type;
    std::shared_ptr<WrapDataType> array_type;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `show`

```
    String extra_result;
    // show database
    String database_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `size_t`

```
    EmbeddingDataType element_type;
    size_t dimension;
};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `sparse_expr`

```
import match_tensor_expr;
import match_sparse_expr;
import column_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import statement_common;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `sparse_type`

```
    WrapEmbeddingType embedding_type;
    WrapSparseType sparse_type;
    std::shared_ptr<WrapDataType> array_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `sqllogictest`

```

// For embedded sqllogictest
export WrapQueryResult WrapQuery(Infinity &instance, const String &query_text);
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `star`

```
    WrapColumnExpr() = default;
    bool star{false};
    std::vector<String> names{};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `statement_common`

```
import sparse_info;
import statement_common;
import search_options;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `status`

```
import :storage;
import :status;
import :query_result;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `std`

```
    LogicalType column_type;
    std::vector<nb::bytes> column_vectors;
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `storage`

```
import :task_scheduler;
import :storage;
import :status;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `store_dir`

```
    String database_name;
    String store_dir;
    BigIntT table_count;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `str_value`

```
    f64 f64_value;
    String str_value;
    std::vector<i64> i64_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `string`

```

#include <cstring>
#include <nanobind/nanobind.h>
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `struct`

```

export struct ColumnField {
    LogicalType column_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## T

### `Table`

```

export struct WrapCreateTableOptions {
    ConflictType conflict_type_{ConflictType::kError};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `table_count`

```
    String store_dir;
    BigIntT table_count;
    String comment;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `table_name`

```
    // show index
    String table_name;
    String index_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `task_scheduler`

```
import :resource_manager;
import :task_scheduler;
import :storage;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `this`

```
        if (error_msg != nullptr) {
            this->error_msg = String(error_msg);
        } else {
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `topn`

```
    KnnDistanceType distance_type{KnnDistanceType::kInvalid};
    i64 topn{};
    std::vector<InitParameter> opt_params{};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `total_hits_count_flag`

```
                                  WrapParsedExpr *having_expr,
                                  bool total_hits_count_flag,
                         ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `true`

```
    std::vector<std::shared_ptr<WrapParsedExpr>> arguments;
    bool in{true};

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `type`

```
import :infinity;
import data_type;
import type_info;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `type_info`

```
import data_type;
import type_info;
import logical_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## U

### `UpdateExpr`

```

export struct WrapUpdateExpr {
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `u8_array_value`

```
    std::vector<bool> bool_array_value;
    std::vector<int16_t> u8_array_value;
    std::vector<int16_t> i8_array_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `update_statement`

```
import create_index_info;
import update_statement;
import explain_statement;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `upper_bound`

```
    std::shared_ptr<WrapParsedExpr> value{nullptr};
    std::shared_ptr<WrapParsedExpr> upper_bound{nullptr};
    std::shared_ptr<WrapParsedExpr> lowe...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## V

### `value`

```
    LiteralType literal_type;
    bool bool_value;
    i64 i64_value;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `values`

```
    std::vector<String> columns;
    std::vector<WrapConstantExpr> values;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `variable_name`

```

export WrapQueryResult WrapShowVariable(Infinity &instance, const String &variable_name, SetScope scope);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `vector`

```
    LogicalType column_type;
    std::vector<nb::bytes> column_vectors;
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


## W

### `WrapAddColumns`

```

export WrapQueryResult WrapAddColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<WrapColumnDef> column_defs);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapBetweenExpr`

```

export struct WrapBetweenExpr {
    std::shared_ptr<WrapParsedExpr> value{nullptr};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapColumnDef`

```

export struct WrapColumnDef {
    i64 id;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapColumnExpr`

```

export struct WrapColumnExpr {
    WrapColumnExpr() = default;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapColumnField`

```

export struct WrapColumnField {
    WrapColumnField() = default;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapConstantExpr`

```

export struct WrapConstantExpr {
    LiteralType literal_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapCreateDatabase`

```

export WrapQueryResult WrapCreateDatabase(Infinity &instance, const String &db_name, const CreateDatabaseOptions &options, const String &comment);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapCreateIndex`

```
// Table related functions
export WrapQueryResult WrapCreateIndex(Infinity &instance,
                                       const String &db_name,
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapCreateTable`

```

export struct WrapCreateTableOptions {
    ConflictType conflict_type_{ConflictType::kError};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapCreateTableOptions`

```

export struct WrapCreateTableOptions {
    ConflictType conflict_type_{ConflictType::kError};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapDataType`

```

export struct WrapDataType {
    LogicalType logical_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapDelete`

```

export WrapQueryResult WrapDelete(Infinity &instance, const String &db_name, const String &table_name, WrapParsedExpr *filter);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapDropColumns`

```

export WrapQueryResult WrapDropColumns(Infinity &instance, const String &db_name, const String &table_name, std::vector<String> column_names);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapDropDatabase`

```

export WrapQueryResult WrapDropDatabase(Infinity &instance, const String &db_name, const DropDatabaseOptions &options);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapDropIndex`

```

export WrapQueryResult WrapDropIndex(Infinity &instance,
                                     const String &db_name,
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapDropTable`

```

export WrapQueryResult WrapDropTable(Infinity &instance, const String &db_name, const String &table_name, const DropTableOptions &drop_table_options)...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapEmbeddingType`

```

export struct WrapEmbeddingType {
    EmbeddingDataType element_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapExplain`

```

export WrapQueryResult WrapExplain(Infinity &instance,
                                   const String &db_name,
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapExport`

```

export WrapQueryResult WrapExport(Infinity &instance,
                                  const String &db_name,
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapFlush`

```

export WrapQueryResult WrapFlush(Infinity &instance);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapFunctionExpr`

```

export struct WrapFunctionExpr {
    WrapFunctionExpr() = default;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapFusionExpr`

```

export struct WrapFusionExpr {
    String method{};
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapGetDatabase`

```

export WrapQueryResult WrapGetDatabase(Infinity &instance, const String &db_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapGetTable`

```

export WrapQueryResult WrapGetTable(Infinity &instance, const String &db_name, const String &table_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapImport`

```
export WrapQueryResult
WrapImport(Infinity &instance, const String &db_name, const String &table_name, const String &path, ImportOptions import_option...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapInExpr`

```

export struct WrapInExpr {
    WrapInExpr() = default;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapIndexInfo`

```

export struct WrapIndexInfo {
    IndexType index_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapInsert`

```

export struct WrapInsertRowExpr {
    std::vector<String> columns;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapInsertRowExpr`

```

export struct WrapInsertRowExpr {
    std::vector<String> columns;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapKnnExpr`

```

export struct WrapKnnExpr {
    WrapColumnExpr column_expr;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapListDatabases`

```

export WrapQueryResult WrapListDatabases(Infinity &instance);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapListTableIndexes`

```

export WrapQueryResult WrapListTableIndexes(Infinity &instance, const String &db_name, const String &table_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapListTables`

```

export WrapQueryResult WrapListTables(Infinity &instance, const String &db_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapMatchExpr`

```

export struct WrapMatchExpr {
    String fields;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapMatchSparseExpr`

```

export struct WrapMatchSparseExpr {
    bool own_memory;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapMatchTensorExpr`

```

export struct WrapMatchTensorExpr {
    bool own_memory;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapOptimize`

```

export struct WrapOptimizeOptions {
    String index_name_;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapOptimizeOptions`

```

export struct WrapOptimizeOptions {
    String index_name_;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapOrderByExpr`

```

export struct WrapOrderByExpr;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapParsedExpr`

```

export struct WrapParsedExpr;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapQuery`

```

export struct WrapQueryResult {
    ErrorCode error_code;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapQueryResult`

```

export struct WrapQueryResult {
    ErrorCode error_code;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapSearch`

```

export struct WrapSearchExpr {
    std::vector<WrapParsedExpr> match_exprs;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapSearchExpr`

```

export struct WrapSearchExpr {
    std::vector<WrapParsedExpr> match_exprs;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapSetVariableOrConfig`

```

export WrapQueryResult WrapSetVariableOrConfig(Infinity &instance, const String &name, bool value, SetScope scope);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowBlock`

```
export WrapQueryResult
WrapShowBlock(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id, const BlockID &...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowBlockColumn`

```

export WrapQueryResult WrapShowBlockColumn(Infinity &instance,
                                           const String &db_name,
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowBlocks`

```

export WrapQueryResult WrapShowBlocks(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowColumns`

```

export WrapQueryResult WrapShowColumns(Infinity &instance, const String &db_name, const String &table_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowConfig`

```

export WrapQueryResult WrapShowConfig(Infinity &instance, const String &config_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowConfigs`

```

export WrapQueryResult WrapShowConfigs(Infinity &instance);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowCurrentNode`

```

export WrapQueryResult WrapShowCurrentNode(Infinity &instance);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowDatabase`

```

export WrapQueryResult WrapShowDatabase(Infinity &instance, const String &db_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowIndex`

```

export WrapQueryResult WrapShowIndex(Infinity &instance, const String &db_name, const String &table_name, const String &index_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowInfo`

```

export WrapQueryResult WrapShowInfo(Infinity &instance, const String &info_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowSegment`

```

export WrapQueryResult WrapShowSegment(Infinity &instance, const String &db_name, const String &table_name, const SegmentID &segment_id);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowSegments`

```

export WrapQueryResult WrapShowSegments(Infinity &instance, const String &db_name, const String &table_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowTable`

```

export WrapQueryResult WrapShowTable(Infinity &instance, const String &db_name, const String &table_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowTables`

```

export WrapQueryResult WrapShowTables(Infinity &instance, const String &db_name);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowVariable`

```

export WrapQueryResult WrapShowVariable(Infinity &instance, const String &variable_name, SetScope scope);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapShowVariables`

```

export WrapQueryResult WrapShowVariables(Infinity &instance, SetScope scope);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapSparseType`

```

export struct WrapSparseType {
    EmbeddingDataType element_type;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapUpdate`

```

export struct WrapUpdateExpr {
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `WrapUpdateExpr`

```

export struct WrapUpdateExpr {
    String column_name;
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `where_expr`

```
                                  WrapSearchExpr *wrap_search_expr = nullptr,
                                  WrapParsedExpr *where_expr = nullptr,
...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `wrap`

```

export module infinity_core:wrap_infinity;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `wrap_filter`

```
                                  const String &table_name,
                                  WrapParsedExpr *wrap_filter,
                           ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `wrap_index_info`

```
                                       const String &index_name,
                                       WrapIndexInfo &wrap_index_info,
              ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `wrap_infinity`

```

export module infinity_core:wrap_infinity;

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `wrap_search_expr`

```
                                   WrapParsedExpr *having_expr,
                                   WrapSearchExpr *wrap_search_expr,
                 ...
```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)

### `wrap_update_list`

```
                                  WrapParsedExpr *wrap_filter,
                                  std::vector<WrapUpdateExpr> *wrap_update_list);

```

[↑ Back to docs](wrap_infinity_cppm_deprecate_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
