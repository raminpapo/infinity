# Keywords Index: embedded_infinity_ext.cpp.deprecate

**Source:** `src/embedded_infinity_ext.cpp.deprecate`
**Total Keywords:** 343

---


## A

### `AddColumns`

```
        .def("Optimize", &WrapOptimize, nb::arg("db_name"), nb::arg("table_name"), nb::arg("optimize_options"))
        .def("AddColumns", &WrapAddCol...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `alias_name`

```
        .def_rw("in_expr", &WrapParsedExpr::in_expr)
        .def_rw("alias_name", &WrapParsedExpr::alias_name);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `arg`

```
        .def_rw("func_name", &WrapFunctionExpr::func_name)
        .def_rw("arguments", &WrapFunctionExpr::arguments)
        .def_rw("distinct", &Wra...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `arguments`

```
        .def_rw("func_name", &WrapFunctionExpr::func_name)
        .def_rw("arguments", &WrapFunctionExpr::arguments)
        .def_rw("distinct", &Wra...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `array_type`

```
        .def_rw("sparse_type", &WrapDataType::sparse_type)
        .def_rw("array_type", &WrapDataType::array_type);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `asc`

```
        .def_rw("expr", &WrapOrderByExpr::expr)
        .def_rw("asc", &WrapOrderByExpr::asc);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `auto`

```
        char buffer[30];
        auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), x);
        std::string result(buffer, ptr);
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## B

### `Bind`

```

    // Bind WrapColumnExpr
    nb::class_<WrapColumnExpr>(m, "WrapColumnExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `base_table`

```
import :status;
import :base_table;
import :data_table;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `between_expr`

```
        .def_rw("function_expr", &WrapParsedExpr::function_expr)
        .def_rw("between_expr", &WrapParsedExpr::between_expr)
        .def_rw("knn_e...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `bf16_array_value`

```
        .def_rw("f16_array_value", &EmbeddingData::f16_array_value)
        .def_rw("bf16_array_value", &EmbeddingData::bf16_array_value)
        .def...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `bind`

```
#include <nanobind/nanobind.h>
#include <nanobind/stl/set.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `bool`

```
        .def_rw("literal_type", &WrapConstantExpr::literal_type)
        .def_rw("bool_value", &WrapConstantExpr::bool_value)
        .def_rw("i64_val...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `bool_array_value`

```
        .def(nb::init<>())
        .def_rw("bool_array_value", &EmbeddingData::bool_array_value)
        .def_rw("u8_array_value", &EmbeddingData::u8_...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `bool_value`

```
        .def_rw("literal_type", &WrapConstantExpr::literal_type)
        .def_rw("bool_value", &WrapConstantExpr::bool_value)
        .def_rw("i64_val...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `buffer`

```
    m.def("test_helper_float32_to_chars", [](float x) -> std::string {
        char buffer[30];
        auto [ptr, ec] = std::to_chars(buffer, buffer ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## C

### `ColumnField`

```

    nb::class_<WrapColumnField>(m, "WrapColumnField")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ConflictType`

```
    // extra_ddl_info
    nb::enum_<ConflictType>(m, "ConflictType")
        .value("kInvalid", ConflictType::kInvalid)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ConstraintType`

```

    nb::enum_<ConstraintType>(m, "ConstraintType")
        .value("kNull", ConstraintType::kNull)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `CopyFileType`

```
    // statement_common
    nb::enum_<CopyFileType>(m, "CopyFileType")
        .value("kCSV", CopyFileType::kCSV)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `CreateDatabase`

```

        .def("CreateDatabase", &WrapCreateDatabase)
        .def("DropDatabase", &WrapDropDatabase)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `CreateDatabaseOptions`

```
    // query_options
    nb::class_<CreateDatabaseOptions>(m, "CreateDatabaseOptions").def(nb::init<>()).def_rw("conflict_type", &CreateDatabaseOption...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `CreateIndex`

```

        .def("CreateIndex", &WrapCreateIndex)
        .def("DropIndex", &WrapDropIndex)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `CreateIndexOptions`

```

    nb::class_<CreateIndexOptions>(m, "CreateIndexOptions").def(nb::init<>()).def_rw("conflict_type", &CreateIndexOptions::conflict_type_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `CreateTable`

```

        .def("CreateTable", &WrapCreateTable)
        .def("DropTable", &WrapDropTable)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `char`

```
        .value("kBFloat16", LogicalType::kBFloat16)
        .value("kVarchar", LogicalType::kVarchar)
        .value("kDate", LogicalType::kDate)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `class_`

```
NB_MODULE(embedded_infinity_ext, m) {
    nb::class_<WrapUpdateExpr>(m, "WrapUpdateExpr")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_data`

```
        .def_rw("column_name", &WrapColumnField::column_name)
        .def_rw("column_data", &WrapColumnField::column_data);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_def`

```

#include "parser/definition/column_def.h"
#include "parser/expr/parsed_expr.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_defs`

```
        .def_rw("names", &WrapQueryResult::names)
        .def_rw("column_defs", &WrapQueryResult::column_defs)
        .def_rw("column_fields", &Wrap...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_expr`

```
        .def(nb::init<>())
        .def_rw("column_expr", &WrapKnnExpr::column_expr)
        .def_rw("embedding_data", &WrapKnnExpr::embedding_data)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_fields`

```
        .def_rw("column_defs", &WrapQueryResult::column_defs)
        .def_rw("column_fields", &WrapQueryResult::column_fields)
        .def_rw("extra...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_name`

```
        .def(nb::init<>())
        .def_rw("column_name", &WrapUpdateExpr::column_name)
        .def_rw("value", &WrapUpdateExpr::value);
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_names`

```
        .def("AddColumns", &WrapAddColumns, nb::arg("db_name"), nb::arg("table_name"), nb::arg("column_defs"))
        .def("DropColumns", &WrapDropCo...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_type`

```
        .def(nb::init<>())
        .def_rw("column_type", &ColumnField::column_type)
        .def_rw("column_vectors", &ColumnField::column_vectors)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `column_vectors`

```
        .def_rw("column_type", &ColumnField::column_type)
        .def_rw("column_vectors", &ColumnField::column_vectors)
        .def_rw("column_name...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `columns`

```
        .def(nb::init<>())
        .def_rw("columns", &WrapInsertRowExpr::columns)
        .def_rw("values", &WrapInsertRowExpr::values);
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `command_statement`

```
#include "parser/expr/parsed_expr.h"
#include "parser/statement/command_statement.h"
#include "parser/statement/extra/create_index_info.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `comment`

```
        .def_rw("table_count", &WrapQueryResult::table_count)
        .def_rw("comment", &WrapQueryResult::comment)
        .def_rw("table_name", &Wra...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `conflict_type`

```
    // query_options
    nb::class_<CreateDatabaseOptions>(m, "CreateDatabaseOptions").def(nb::init<>()).def_rw("conflict_type", &CreateDatabaseOption...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `conflict_type_`

```
    // query_options
    nb::class_<CreateDatabaseOptions>(m, "CreateDatabaseOptions").def(nb::init<>()).def_rw("conflict_type", &CreateDatabaseOption...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import embedding_info;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import embedding_info;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `constraint`

```
        .def_rw("column_name", &WrapColumnDef::column_name)
        .def_rw("constraints", &WrapColumnDef::constraints)
        .def_rw("constant_expr...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `constraint_`

```
        .def_rw("names_ptr", &TableConstraint::names_ptr_)
        .def_rw("constraint", &TableConstraint::constraint_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `constraints`

```
        .def_rw("column_name", &WrapColumnDef::column_name)
        .def_rw("constraints", &WrapColumnDef::constraints)
        .def_rw("constant_expr...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `constructor`

```
    nb::class_<Infinity>(m, "Infinity")
        .def(nb::init<>()) // bind constructor

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `copy_file_type`

```
        .def_rw("header", &ImportOptions::header_)
        .def_rw("copy_file_type", &ImportOptions::copy_file_type_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `copy_file_type_`

```
        .def_rw("header", &ImportOptions::header_)
        .def_rw("copy_file_type", &ImportOptions::copy_file_type_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `create_index_info`

```
#include "parser/statement/command_statement.h"
#include "parser/statement/extra/create_index_info.h"
#include "parser/statement/extra/extra_ddl_info....
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `curly_brackets_array`

```
        .def_rw("i64_array_idx", &WrapConstantExpr::i64_array_idx)
        .def_rw("curly_brackets_array", &WrapConstantExpr::curly_brackets_array);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## D

### `Delete`

```
        .def("Export", &WrapExport)
        .def("Delete", &WrapDelete, nb::arg("db_name"), nb::arg("table_name"), nb::arg("filter") = nullptr)
      ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `DropColumns`

```
        .def("AddColumns", &WrapAddColumns, nb::arg("db_name"), nb::arg("table_name"), nb::arg("column_defs"))
        .def("DropColumns", &WrapDropCo...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `DropDatabase`

```
        .def("CreateDatabase", &WrapCreateDatabase)
        .def("DropDatabase", &WrapDropDatabase)
        .def("ListDatabases", &WrapListDatabases)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `DropDatabaseOptions`

```

    nb::class_<DropDatabaseOptions>(m, "DropDatabaseOptions").def(nb::init<>()).def_rw("conflict_type", &DropDatabaseOptions::conflict_type_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `DropIndex`

```
        .def("CreateIndex", &WrapCreateIndex)
        .def("DropIndex", &WrapDropIndex)
        .def("ShowIndex", &WrapShowIndex)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `DropIndexOptions`

```

    nb::class_<DropIndexOptions>(m, "DropIndexOptions").def(nb::init<>()).def_rw("conflict_type", &DropIndexOptions::conflict_type_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `DropTable`

```
        .def("CreateTable", &WrapCreateTable)
        .def("DropTable", &WrapDropTable)
        .def("ListTables", &WrapListTables)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `DropTableOptions`

```

    nb::class_<DropTableOptions>(m, "DropTableOptions").def(nb::init<>()).def_rw("conflict_type", &DropTableOptions::conflict_type_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `data_table`

```
import :base_table;
import :data_table;
import :table_entry_type;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `database_name`

```
        .def_rw("extra_result", &WrapQueryResult::extra_result)
        .def_rw("database_name", &WrapQueryResult::database_name)
        .def_rw("sto...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `db_name`

```
        .def("Export", &WrapExport)
        .def("Delete", &WrapDelete, nb::arg("db_name"), nb::arg("table_name"), nb::arg("filter") = nullptr)
      ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `def`

```

#include "parser/definition/column_def.h"
#include "parser/expr/parsed_expr.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `def_rw`

```
        .def(nb::init<>())
        .def_rw("column_name", &WrapUpdateExpr::column_name)
        .def_rw("value", &WrapUpdateExpr::value);
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `def_static`

```

        .def_static("LocalInit", &Infinity::LocalInit)
        .def_static("LocalUnInit", &Infinity::LocalUnInit)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `definition`

```

#include "parser/definition/column_def.h"
#include "parser/expr/parsed_expr.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `deleted_rows`

```
        .def_rw("index_type", &WrapQueryResult::index_type)
        .def_rw("deleted_rows", &WrapQueryResult::deleted_rows);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `delimiter`

```
        .def(nb::init<>())
        .def_rw("delimiter", &ImportOptions::delimiter_)
        .def_rw("header", &ImportOptions::header_)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `delimiter_`

```
        .def(nb::init<>())
        .def_rw("delimiter", &ImportOptions::delimiter_)
        .def_rw("header", &ImportOptions::header_)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `dimension`

```
        .def_rw("element_type", &WrapEmbeddingType::element_type)
        .def_rw("dimension", &WrapEmbeddingType::dimension);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `distance_type`

```
        .def_rw("embedding_data_type", &WrapKnnExpr::embedding_data_type)
        .def_rw("distance_type", &WrapKnnExpr::distance_type)
        .def_r...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `distinct`

```
        .def_rw("arguments", &WrapFunctionExpr::arguments)
        .def_rw("distinct", &WrapFunctionExpr::distinct);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `double`

```
        .def("SetVariableOrConfig", nb::overload_cast<Infinity &, const String &, i64, SetScope>(&WrapSetVariableOrConfig))
        .def("SetVariableO...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## E

### `EmbeddingData`

```

    nb::class_<EmbeddingData>(m, "EmbeddingData")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `EmbeddingDataType`

```
        .value("kInvalidKnnDistanceType", ErrorCode::kInvalidKnnDistanceType)
        .value("kInvalidEmbeddingDataType", ErrorCode::kInvalidEmbedding...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ErrorCode`

```
    // status
    nb::enum_<ErrorCode>(m, "ErrorCode")
        .value("kOk", ErrorCode::kOk)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `Explain`

```
             nb::arg("wrap_update_list") = nullptr)
        .def("Explain",
             &WrapExplain,
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ExplainType`

```
    // explain_statement
    nb::enum_<ExplainType>(m, "ExplainType")
        .value("kAnalyze", ExplainType::kAnalyze)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `Export`

```
        .def("Import", &WrapImport)
        .def("Export", &WrapExport)
        .def("Delete", &WrapDelete, nb::arg("db_name"), nb::arg("table_name"),...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ExportOptions`

```

    nb::class_<ExportOptions>(m, "ExportOptions")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `element_type`

```
        .def(nb::init<>())
        .def_rw("element_type", &WrapEmbeddingType::element_type)
        .def_rw("dimension", &WrapEmbeddingType::dimensio...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `embedded_infinity_ext`

```

NB_MODULE(embedded_infinity_ext, m) {
    nb::class_<WrapUpdateExpr>(m, "WrapUpdateExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `embedding_data`

```
        .def_rw("column_expr", &WrapKnnExpr::column_expr)
        .def_rw("embedding_data", &WrapKnnExpr::embedding_data)
        .def_rw("embedding_d...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `embedding_data_type`

```
        .def_rw("embedding_data", &WrapKnnExpr::embedding_data)
        .def_rw("embedding_data_type", &WrapKnnExpr::embedding_data_type)
        .def...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `embedding_info`

```
import constant_expr;
import embedding_info;
import statement_common;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `embedding_type`

```
        .def_rw("logical_type", &WrapDataType::logical_type)
        .def_rw("embedding_type", &WrapDataType::embedding_type)
        .def_rw("sparse_...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `enum_`

```
    // extra_ddl_info
    nb::enum_<ConflictType>(m, "ConflictType")
        .value("kInvalid", ConflictType::kInvalid)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `error_code`

```
        .def(nb::init<>())
        .def_rw("error_code", &WrapQueryResult::error_code)
        .def_rw("error_msg", &WrapQueryResult::error_msg)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `error_msg`

```
        .def_rw("error_code", &WrapQueryResult::error_code)
        .def_rw("error_msg", &WrapQueryResult::error_msg)
        .def_rw("names", &WrapQu...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `explain_statement`

```
import statement_common;
import explain_statement;
import search_options;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `explain_type`

```
             nb::arg("table_name"),
             nb::arg("explain_type"),
             nb::arg("select_list"),
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `export_values`

```
        .value("kSearch", ParsedExprType::kSearch)
        .export_values();

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `expr`

```
#include "parser/definition/column_def.h"
#include "parser/expr/parsed_expr.h"
#include "parser/statement/command_statement.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `extra`

```
#include "parser/statement/command_statement.h"
#include "parser/statement/extra/create_index_info.h"
#include "parser/statement/extra/extra_ddl_info....
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `extra_ddl_info`

```
#include "parser/statement/extra/create_index_info.h"
#include "parser/statement/extra/extra_ddl_info.h"
#include "parser/statement/statement_common.h...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `extra_result`

```
        .def_rw("column_fields", &WrapQueryResult::column_fields)
        .def_rw("extra_result", &WrapQueryResult::extra_result)
        .def_rw("dat...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## F

### `Flush`

```
        .def("ShowDatabase", &WrapShowDatabase)
        .def("Flush", &WrapFlush)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `f16_array_value`

```
        .def_rw("i64_array_value", &EmbeddingData::i64_array_value)
        .def_rw("f16_array_value", &EmbeddingData::f16_array_value)
        .def_r...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `f32_array_value`

```
        .def_rw("bf16_array_value", &EmbeddingData::bf16_array_value)
        .def_rw("f32_array_value", &EmbeddingData::f32_array_value)
        .def...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `f64_array_value`

```
        .def_rw("i64_array_value", &WrapConstantExpr::i64_array_value)
        .def_rw("f64_array_value", &WrapConstantExpr::f64_array_value)
        ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `f64_tensor_array_value`

```
        .def_rw("i64_tensor_array_value", &WrapConstantExpr::i64_tensor_array_value)
        .def_rw("f64_tensor_array_value", &WrapConstantExpr::f64_...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `f64_tensor_value`

```
        .def_rw("i64_tensor_value", &WrapConstantExpr::i64_tensor_value)
        .def_rw("f64_tensor_value", &WrapConstantExpr::f64_tensor_value)
    ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `f64_value`

```
        .def_rw("i64_value", &WrapConstantExpr::i64_value)
        .def_rw("f64_value", &WrapConstantExpr::f64_value)
        .def_rw("str_value", &Wr...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `fields`

```
        .def_rw("column_defs", &WrapQueryResult::column_defs)
        .def_rw("column_fields", &WrapQueryResult::column_fields)
        .def_rw("extra...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `filter`

```
        .def_rw("opt_params", &WrapKnnExpr::opt_params)
        .def_rw("filter_expr", &WrapKnnExpr::filter_expr);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `filter_expr`

```
        .def_rw("opt_params", &WrapKnnExpr::opt_params)
        .def_rw("filter_expr", &WrapKnnExpr::filter_expr);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `float`

```

    m.def("test_helper_float32_to_chars", [](float x) -> std::string {
        char buffer[30];
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `func_name`

```
        .def(nb::init<>())
        .def_rw("func_name", &WrapFunctionExpr::func_name)
        .def_rw("arguments", &WrapFunctionExpr::arguments)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `function_expr`

```
        .def_rw("column_expr", &WrapParsedExpr::column_expr)
        .def_rw("function_expr", &WrapParsedExpr::function_expr)
        .def_rw("between...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `fusion_expr`

```
        .def_rw("match_exprs", &WrapSearchExpr::match_exprs)
        .def_rw("fusion_exprs", &WrapSearchExpr::fusion_exprs);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `fusion_exprs`

```
        .def_rw("match_exprs", &WrapSearchExpr::match_exprs)
        .def_rw("fusion_exprs", &WrapSearchExpr::fusion_exprs);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## G

### `GetDatabase`

```
        .def("ListDatabases", &WrapListDatabases)
        .def("GetDatabase", &WrapGetDatabase)
        .def("ShowDatabase", &WrapShowDatabase)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `GetSessionId`

```

        .def("GetSessionId", &Infinity::GetSessionId)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `GetTable`

```
        .def("ShowTables", &WrapShowTables)
        .def("GetTable", &WrapGetTable)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `generated`

```
        .def_rw("star", &WrapColumnExpr::star)
        .def_rw("generated", &WrapColumnExpr::generated);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `group_by_list`

```
             nb::arg("order_by_list"),
             nb::arg("group_by_list"),
             nb::arg("having_expr") = nullptr,
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## H

### `Hello`

```
        .def_static("LocalUnInit", &Infinity::LocalUnInit)
        .def_static("Hello", &Infinity::Hello)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `has_match_tensor_expr`

```
        .def_rw("options_text", &WrapFusionExpr::options_text)
        .def_rw("has_match_tensor_expr", &WrapFusionExpr::has_match_tensor_expr)
      ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `having_expr`

```
             nb::arg("group_by_list"),
             nb::arg("having_expr") = nullptr,
             nb::arg("wrap_search_expr") = nullptr,
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `header`

```
        .def_rw("delimiter", &ImportOptions::delimiter_)
        .def_rw("header", &ImportOptions::header_)
        .def_rw("copy_file_type", &ImportO...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `header_`

```
        .def_rw("delimiter", &ImportOptions::delimiter_)
        .def_rw("header", &ImportOptions::header_)
        .def_rw("copy_file_type", &ImportO...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `highlight_list`

```
             nb::arg("select_list"),
             nb::arg("highlight_list"),
             nb::arg("order_by_list"),
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## I

### `Import`

```
        .def("Insert", &WrapInsert)
        .def("Import", &WrapImport)
        .def("Export", &WrapExport)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ImportOptions`

```

    nb::class_<ImportOptions>(m, "ImportOptions")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `IndexType`

```
    // create_index_info
    nb::enum_<IndexType>(m, "IndexType")
        .value("kIVF", IndexType::kIVF)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `Infinity`

```
    // infinity
    nb::class_<Infinity>(m, "Infinity")
        .def(nb::init<>()) // bind constructor
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `InitParameter`

```

    nb::class_<InitParameter>(m, "InitParameter")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `Insert`

```

    // Bind WrapInsertRowExpr
    nb::class_<WrapInsertRowExpr>(m, "WrapInsertRowExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i16_array_value`

```
        .def_rw("i8_array_value", &EmbeddingData::i8_array_value)
        .def_rw("i16_array_value", &EmbeddingData::i16_array_value)
        .def_rw(...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i32_array_value`

```
        .def_rw("i16_array_value", &EmbeddingData::i16_array_value)
        .def_rw("i32_array_value", &EmbeddingData::i32_array_value)
        .def_r...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i64`

```
        .def_rw("bool_value", &WrapConstantExpr::bool_value)
        .def_rw("i64_value", &WrapConstantExpr::i64_value)
        .def_rw("f64_value", &...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i64_array_idx`

```
        .def_rw("f64_tensor_array_value", &WrapConstantExpr::f64_tensor_array_value)
        .def_rw("i64_array_idx", &WrapConstantExpr::i64_array_idx...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i64_array_value`

```
        .def_rw("str_value", &WrapConstantExpr::str_value)
        .def_rw("i64_array_value", &WrapConstantExpr::i64_array_value)
        .def_rw("f64...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i64_tensor_array_value`

```
        .def_rw("f64_tensor_value", &WrapConstantExpr::f64_tensor_value)
        .def_rw("i64_tensor_array_value", &WrapConstantExpr::i64_tensor_array...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i64_tensor_value`

```
        .def_rw("f64_array_value", &WrapConstantExpr::f64_array_value)
        .def_rw("i64_tensor_value", &WrapConstantExpr::i64_tensor_value)
      ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i64_value`

```
        .def_rw("bool_value", &WrapConstantExpr::bool_value)
        .def_rw("i64_value", &WrapConstantExpr::i64_value)
        .def_rw("f64_value", &...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `i8_array_value`

```
        .def_rw("u8_array_value", &EmbeddingData::u8_array_value)
        .def_rw("i8_array_value", &EmbeddingData::i8_array_value)
        .def_rw("i...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `import`

```

import :infinity;
import :query_options;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `in_expr`

```
        .def_rw("search_expr", &WrapParsedExpr::search_expr)
        .def_rw("in_expr", &WrapParsedExpr::in_expr)
        .def_rw("alias_name", &WrapP...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `in_type`

```
        .def_rw("arguments", &WrapInExpr::arguments)
        .def_rw("in_type", &WrapInExpr::in);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `include`

```
#include <nanobind/nanobind.h>
#include <nanobind/stl/set.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `index_name`

```
        .def_rw("table_name", &WrapQueryResult::table_name)
        .def_rw("index_name", &WrapQueryResult::index_name)
        .def_rw("index_type", ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `index_name_`

```
        .def(nb::init<>())
        .def_rw("index_name", &WrapOptimizeOptions::index_name_)
        .def_rw("opt_params", &WrapOptimizeOptions::opt_pa...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `index_param_list`

```
        .def_rw("column_name", &WrapIndexInfo::column_name)
        .def_rw("index_param_list", &WrapIndexInfo::index_param_list);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `index_type`

```
        .def_rw("index_name", &WrapQueryResult::index_name)
        .def_rw("index_type", &WrapQueryResult::index_type)
        .def_rw("deleted_rows"...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `infinity`

```

import :infinity;
import :query_options;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `info_name`

```
        .def("ShowConfigs", &WrapShowConfigs)
        .def("ShowInfo", &WrapShowInfo, nb::arg("info_name"))

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `init`

```

#include "parser/definition/column_def.h"
#include "parser/expr/parsed_expr.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## K

### `KnnDistanceType`

```
    // knn_expr
    nb::enum_<KnnDistanceType>(m, "KnnDistanceType")
        .value("kInvalid", KnnDistanceType::kInvalid)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `knn_expr`

```
import search_options;
import knn_expr;
import match_sparse_expr;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## L

### `ListDatabases`

```
        .def("DropDatabase", &WrapDropDatabase)
        .def("ListDatabases", &WrapListDatabases)
        .def("GetDatabase", &WrapGetDatabase)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ListTableIndexes`

```
        .def("ShowColumns", &WrapShowColumns)
        .def("ListTableIndexes", &WrapListTableIndexes)
        .def("ShowTables", &WrapShowTables)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ListTables`

```
        .def("DropTable", &WrapDropTable)
        .def("ListTables", &WrapListTables)
        .def("ShowTable", &WrapShowTable)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `LiteralType`

```
    // constant_expr
    nb::enum_<LiteralType>(m, "LiteralType")
        .value("kBoolean", LiteralType::kBoolean)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `LocalConnect`

```
        .def("RemoteDisconnect", &Infinity::RemoteDisconnect)
        .def_static("LocalConnect", &Infinity::LocalConnect)
        .def("LocalDisconne...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `LocalDisconnect`

```
        .def_static("LocalConnect", &Infinity::LocalConnect)
        .def("LocalDisconnect", &Infinity::LocalDisconnect)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `LocalInit`

```

        .def_static("LocalInit", &Infinity::LocalInit)
        .def_static("LocalUnInit", &Infinity::LocalUnInit)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `LocalUnInit`

```
        .def_static("LocalInit", &Infinity::LocalInit)
        .def_static("LocalUnInit", &Infinity::LocalUnInit)
        .def_static("Hello", &Infini...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `LogicalNodeType`

```
    // logical_node_type
    nb::enum_<LogicalNodeType>(m, "LogicalNodeType")
        .value("kInvalid", LogicalNodeType::kInvalid)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `LogicalType`

```
    // logical_type
    nb::enum_<LogicalType>(m, "LogicalType")
        .value("kBoolean", LogicalType::kBoolean)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `left`

```
        .def(nb::init<>())
        .def_rw("left", &WrapInExpr::left)
        .def_rw("arguments", &WrapInExpr::arguments)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `limit`

```
             nb::arg("where_expr") = nullptr,
             nb::arg("limit_expr") = nullptr,
             nb::arg("offset_expr") = nullptr)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `limit_`

```
             nb::arg("where_expr") = nullptr,
             nb::arg("limit_expr") = nullptr,
             nb::arg("offset_expr") = nullptr)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `limit_expr`

```
             nb::arg("where_expr") = nullptr,
             nb::arg("limit_expr") = nullptr,
             nb::arg("offset_expr") = nullptr)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `literal_type`

```
        .def(nb::init<>())
        .def_rw("literal_type", &WrapConstantExpr::literal_type)
        .def_rw("bool_value", &WrapConstantExpr::bool_valu...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `logical_node_type`

```
import :query_result;
import :logical_node_type;
import :status;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `logical_type`

```
import :wrap_infinity;
import logical_type;
import constant_expr;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `lower_bound`

```
        .def_rw("upper_bound", &WrapBetweenExpr::upper_bound)
        .def_rw("lower_bound", &WrapBetweenExpr::lower_bound);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## M

### `match_expr`

```
        .def(nb::init<>())
        .def_rw("match_exprs", &WrapSearchExpr::match_exprs)
        .def_rw("fusion_exprs", &WrapSearchExpr::fusion_exprs)...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `match_exprs`

```
        .def(nb::init<>())
        .def_rw("match_exprs", &WrapSearchExpr::match_exprs)
        .def_rw("fusion_exprs", &WrapSearchExpr::fusion_exprs)...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `match_sparse_expr`

```
import knn_expr;
import match_sparse_expr;

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `match_tensor_expr`

```
        .def_rw("options_text", &WrapFusionExpr::options_text)
        .def_rw("has_match_tensor_expr", &WrapFusionExpr::has_match_tensor_expr)
      ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `matching_text`

```
        .def_rw("fields", &WrapMatchExpr::fields)
        .def_rw("matching_text", &WrapMatchExpr::matching_text)
        .def_rw("options_text", &Wra...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `method`

```
        .def(nb::init<>())
        .def_rw("method", &WrapFusionExpr::method)
        .def_rw("options_text", &WrapFusionExpr::options_text)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `metric_type`

```
        .def_rw("sparse_expr", &WrapMatchSparseExpr::sparse_expr)
        .def_rw("metric_type", &WrapMatchSparseExpr::metric_type)
        .def_rw("t...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## N

### `NB_MODULE`

```

NB_MODULE(embedded_infinity_ext, m) {
    nb::class_<WrapUpdateExpr>(m, "WrapUpdateExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `names`

```

namespace nb = nanobind;

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `names_ptr`

```
        .def("ToString", &TableConstraint::ToString)
        .def_rw("names_ptr", &TableConstraint::names_ptr_)
        .def_rw("constraint", &TableCo...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `names_ptr_`

```
        .def("ToString", &TableConstraint::ToString)
        .def_rw("names_ptr", &TableConstraint::names_ptr_)
        .def_rw("constraint", &TableCo...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `namespace`

```

namespace nb = nanobind;

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `nanobind`

```
#include <nanobind/nanobind.h>
#include <nanobind/stl/set.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `nb`

```

namespace nb = nanobind;

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `nullptr`

```
        .def("Export", &WrapExport)
        .def("Delete", &WrapDelete, nb::arg("db_name"), nb::arg("table_name"), nb::arg("filter") = nullptr)
      ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## O

### `Optimize`

```
             nb::arg("offset_expr") = nullptr)
        .def("Optimize", &WrapOptimize, nb::arg("db_name"), nb::arg("table_name"), nb::arg("optimize_op...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `offset`

```
             nb::arg("limit_expr") = nullptr,
             nb::arg("offset_expr") = nullptr)
        .def("Search",
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `offset_`

```
             nb::arg("limit_expr") = nullptr,
             nb::arg("offset_expr") = nullptr)
        .def("Search",
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `offset_expr`

```
             nb::arg("limit_expr") = nullptr,
             nb::arg("offset_expr") = nullptr)
        .def("Search",
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `opt_params`

```
        .def_rw("topn", &WrapKnnExpr::topn)
        .def_rw("opt_params", &WrapKnnExpr::opt_params)
        .def_rw("filter_expr", &WrapKnnExpr::filte...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `opt_params_`

```
        .def_rw("index_name", &WrapOptimizeOptions::index_name_)
        .def_rw("opt_params", &WrapOptimizeOptions::opt_params_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `optimize_options`

```
             nb::arg("offset_expr") = nullptr)
        .def("Optimize", &WrapOptimize, nb::arg("db_name"), nb::arg("table_name"), nb::arg("optimize_op...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `options_text`

```
        .def_rw("matching_text", &WrapMatchExpr::matching_text)
        .def_rw("options_text", &WrapMatchExpr::options_text)
        .def_rw("filter_...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `order_by_list`

```
             nb::arg("highlight_list"),
             nb::arg("order_by_list"),
             nb::arg("group_by_list"),
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `overload_cast`

```

        .def("SetVariableOrConfig", nb::overload_cast<Infinity &, const String &, bool, SetScope>(&WrapSetVariableOrConfig))
        .def("SetVariabl...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `own_memory`

```
        .def(nb::init<>())
        .def_rw("own_memory", &WrapMatchTensorExpr::own_memory)
        .def_rw("search_method", &WrapMatchTensorExpr::sear...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## P

### `ParsedExprType`

```
        .def(nb::init<>())
        .def(nb::init<ParsedExprType>())
        .def_rw("type", &WrapParsedExpr::type)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `param_name`

```
        .def(nb::init<>())
        .def_rw("param_name", &InitParameter::param_name_)
        .def_rw("param_value", &InitParameter::param_value_);
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `param_name_`

```
        .def(nb::init<>())
        .def_rw("param_name", &InitParameter::param_name_)
        .def_rw("param_value", &InitParameter::param_value_);
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `param_value`

```
        .def_rw("param_name", &InitParameter::param_name_)
        .def_rw("param_value", &InitParameter::param_value_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `param_value_`

```
        .def_rw("param_name", &InitParameter::param_name_)
        .def_rw("param_value", &InitParameter::param_value_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `parsed_expr`

```
#include "parser/definition/column_def.h"
#include "parser/expr/parsed_expr.h"
#include "parser/statement/command_statement.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `parser`

```

#include "parser/definition/column_def.h"
#include "parser/expr/parsed_expr.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `properties`

```
        .def_rw("conflict_type", &WrapCreateTableOptions::conflict_type_)
        .def_rw("properties", &WrapCreateTableOptions::properties_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `properties_`

```
        .def_rw("conflict_type", &WrapCreateTableOptions::conflict_type_)
        .def_rw("properties", &WrapCreateTableOptions::properties_);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ptr`

```
#include <nanobind/stl/set.h>
#include <nanobind/stl/shared_ptr.h>
#include <nanobind/stl/string.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## Q

### `Query`

```

    nb::class_<WrapQueryResult>(m, "WrapQueryResult")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `query_options`

```
import :infinity;
import :query_options;
import :query_result;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `query_result`

```
import :query_options;
import :query_result;
import :logical_node_type;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## R

### `RemoteConnect`

```

        .def_static("RemoteConnect", &Infinity::RemoteConnect)
        .def("RemoteDisconnect", &Infinity::RemoteDisconnect)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `RemoteDisconnect`

```
        .def_static("RemoteConnect", &Infinity::RemoteConnect)
        .def("RemoteDisconnect", &Infinity::RemoteDisconnect)
        .def_static("Loca...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `result`

```
import :query_options;
import :query_result;
import :logical_node_type;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `return`

```
        std::string result(buffer, ptr);
        return result;
    });
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `row_limit`

```
        .def_rw("limit", &ExportOptions::limit_)
        .def_rw("row_limit", &ExportOptions::row_limit_)
        .def_rw("copy_file_type", &ExportOpt...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `row_limit_`

```
        .def_rw("limit", &ExportOptions::limit_)
        .def_rw("row_limit", &ExportOptions::row_limit_)
        .def_rw("copy_file_type", &ExportOpt...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## S

### `Search`

```

    // Bind WrapSearchExpr
    nb::class_<WrapSearchExpr>(m, "WrapSearchExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `SetScope`

```

        .def("SetVariableOrConfig", nb::overload_cast<Infinity &, const String &, bool, SetScope>(&WrapSetVariableOrConfig))
        .def("SetVariabl...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `SetVariableOrConfig`

```

        .def("SetVariableOrConfig", nb::overload_cast<Infinity &, const String &, bool, SetScope>(&WrapSetVariableOrConfig))
        .def("SetVariabl...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowBlock`

```
        .def("ShowSegments", &WrapShowSegments)
        .def("ShowBlock", &WrapShowBlock)
        .def("ShowBlocks", &WrapShowBlocks)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowBlockColumn`

```
        .def("ShowBlocks", &WrapShowBlocks)
        .def("ShowBlockColumn", &WrapShowBlockColumn)
        .def("ShowCurrentNode", &WrapShowCurrentNode...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowBlocks`

```
        .def("ShowBlock", &WrapShowBlock)
        .def("ShowBlocks", &WrapShowBlocks)
        .def("ShowBlockColumn", &WrapShowBlockColumn)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowColumns`

```
        .def("ShowTable", &WrapShowTable)
        .def("ShowColumns", &WrapShowColumns)
        .def("ListTableIndexes", &WrapListTableIndexes)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowConfig`

```
        .def("ShowVariables", &WrapShowVariables)
        .def("ShowConfig", &WrapShowConfig)
        .def("ShowConfigs", &WrapShowConfigs)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowConfigs`

```
        .def("ShowConfig", &WrapShowConfig)
        .def("ShowConfigs", &WrapShowConfigs)
        .def("ShowInfo", &WrapShowInfo, nb::arg("info_name")...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowCurrentNode`

```
        .def("ShowBlockColumn", &WrapShowBlockColumn)
        .def("ShowCurrentNode", &WrapShowCurrentNode)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowDatabase`

```
        .def("GetDatabase", &WrapGetDatabase)
        .def("ShowDatabase", &WrapShowDatabase)
        .def("Flush", &WrapFlush)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowIndex`

```
        .def("DropIndex", &WrapDropIndex)
        .def("ShowIndex", &WrapShowIndex)
        .def("ShowSegment", &WrapShowSegment)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowInfo`

```
        .def("ShowConfigs", &WrapShowConfigs)
        .def("ShowInfo", &WrapShowInfo, nb::arg("info_name"))

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowSegment`

```
        .def("ShowIndex", &WrapShowIndex)
        .def("ShowSegment", &WrapShowSegment)
        .def("ShowSegments", &WrapShowSegments)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowSegments`

```
        .def("ShowSegment", &WrapShowSegment)
        .def("ShowSegments", &WrapShowSegments)
        .def("ShowBlock", &WrapShowBlock)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowTable`

```
        .def("ListTables", &WrapListTables)
        .def("ShowTable", &WrapShowTable)
        .def("ShowColumns", &WrapShowColumns)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowTables`

```
        .def("ListTableIndexes", &WrapListTableIndexes)
        .def("ShowTables", &WrapShowTables)
        .def("GetTable", &WrapGetTable)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowVariable`

```

        .def("ShowVariable", &WrapShowVariable)
        .def("ShowVariables", &WrapShowVariables)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ShowVariables`

```
        .def("ShowVariable", &WrapShowVariable)
        .def("ShowVariables", &WrapShowVariables)
        .def("ShowConfig", &WrapShowConfig)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `SparseMetricType`

```

    nb::enum_<SparseMetricType>(m, "SparseMetricType")
        .value("kInnerProduct", SparseMetricType::kInnerProduct)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `String`

```

        .def("SetVariableOrConfig", nb::overload_cast<Infinity &, const String &, bool, SetScope>(&WrapSetVariableOrConfig))
        .def("SetVariabl...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `search_expr`

```
        .def_rw("fusion_expr", &WrapParsedExpr::fusion_expr)
        .def_rw("search_expr", &WrapParsedExpr::search_expr)
        .def_rw("in_expr", &...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `search_method`

```
        .def_rw("own_memory", &WrapMatchTensorExpr::own_memory)
        .def_rw("search_method", &WrapMatchTensorExpr::search_method)
        .def_rw(...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `search_options`

```
import explain_statement;
import search_options;
import knn_expr;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `select_list`

```
             nb::arg("explain_type"),
             nb::arg("select_list"),
             nb::arg("highlight_list"),
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `set`

```
#include <nanobind/nanobind.h>
#include <nanobind/stl/set.h>
#include <nanobind/stl/shared_ptr.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `shared_ptr`

```
#include <nanobind/stl/set.h>
#include <nanobind/stl/shared_ptr.h>
#include <nanobind/stl/string.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `sizeof`

```
        char buffer[30];
        auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), x);
        std::string result(buffer, ptr);
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `sparse_expr`

```
import knn_expr;
import match_sparse_expr;

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `sparse_type`

```
        .def_rw("embedding_type", &WrapDataType::embedding_type)
        .def_rw("sparse_type", &WrapDataType::sparse_type)
        .def_rw("array_typ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `star`

```
        .def_rw("names", &WrapColumnExpr::names)
        .def_rw("star", &WrapColumnExpr::star)
        .def_rw("generated", &WrapColumnExpr::generate...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `statement`

```
#include "parser/expr/parsed_expr.h"
#include "parser/statement/command_statement.h"
#include "parser/statement/extra/create_index_info.h"
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `statement_common`

```
#include "parser/statement/extra/extra_ddl_info.h"
#include "parser/statement/statement_common.h"

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `status`

```
import :logical_node_type;
import :status;
import :base_table;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `std`

```

    m.def("test_helper_float32_to_chars", [](float x) -> std::string {
        char buffer[30];
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `stl`

```
#include <nanobind/nanobind.h>
#include <nanobind/stl/set.h>
#include <nanobind/stl/shared_ptr.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `store_dir`

```
        .def_rw("database_name", &WrapQueryResult::database_name)
        .def_rw("store_dir", &WrapQueryResult::store_dir)
        .def_rw("table_cou...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `str_value`

```
        .def_rw("f64_value", &WrapConstantExpr::f64_value)
        .def_rw("str_value", &WrapConstantExpr::str_value)
        .def_rw("i64_array_value...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `string`

```
#include <nanobind/stl/shared_ptr.h>
#include <nanobind/stl/string.h>
#include <nanobind/stl/vector.h>
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## T

### `TableConstraint`

```

    nb::class_<TableConstraint, TableElement>(m, "TableConstraint")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `TableElement`

```
    // column_def
    nb::enum_<TableElementType>(m, "TableElementType")
        .value("kConstraint", TableElementType::kConstraint)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `TableElementType`

```
    // column_def
    nb::enum_<TableElementType>(m, "TableElementType")
        .value("kConstraint", TableElementType::kConstraint)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `TableEntryType`

```
    // table_entry_type
    nb::enum_<TableEntryType>(m, "TableEntryType")
        .value("kTableEntry", TableEntryType::kTableEntry)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `ToString`

```
        .def(nb::init<>())
        .def("ToString", &TableConstraint::ToString)
        .def_rw("names_ptr", &TableConstraint::names_ptr_)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `table_count`

```
        .def_rw("store_dir", &WrapQueryResult::store_dir)
        .def_rw("table_count", &WrapQueryResult::table_count)
        .def_rw("comment", &Wr...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `table_def`

```
import :table_entry_type;
import :table_def;
import :wrap_infinity;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `table_entry_type`

```
import :data_table;
import :table_entry_type;
import :table_def;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `table_name`

```
        .def_rw("comment", &WrapQueryResult::comment)
        .def_rw("table_name", &WrapQueryResult::table_name)
        .def_rw("index_name", &WrapQ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `test_helper_float32_to_chars`

```

    m.def("test_helper_float32_to_chars", [](float x) -> std::string {
        char buffer[30];
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `to_chars`

```

    m.def("test_helper_float32_to_chars", [](float x) -> std::string {
        char buffer[30];
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `topn`

```
        .def_rw("distance_type", &WrapKnnExpr::distance_type)
        .def_rw("topn", &WrapKnnExpr::topn)
        .def_rw("opt_params", &WrapKnnExpr::...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `total_hits_count_flag`

```
             nb::arg("having_expr") = nullptr,
             nb::arg("total_hits_count_flag"),
             nb::arg("wrap_search_expr") = nullptr,
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `type`

```
import :query_result;
import :logical_node_type;
import :status;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `type_`

```
    // query_options
    nb::class_<CreateDatabaseOptions>(m, "CreateDatabaseOptions").def(nb::init<>()).def_rw("conflict_type", &CreateDatabaseOption...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## U

### `Update`

```
NB_MODULE(embedded_infinity_ext, m) {
    nb::class_<WrapUpdateExpr>(m, "WrapUpdateExpr")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `u8_array_value`

```
        .def_rw("bool_array_value", &EmbeddingData::bool_array_value)
        .def_rw("u8_array_value", &EmbeddingData::u8_array_value)
        .def_r...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `upper_bound`

```
        .def_rw("value", &WrapBetweenExpr::value)
        .def_rw("upper_bound", &WrapBetweenExpr::upper_bound)
        .def_rw("lower_bound", &WrapBe...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## V

### `value`

```
        .def_rw("column_name", &WrapUpdateExpr::column_name)
        .def_rw("value", &WrapUpdateExpr::value);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `values`

```
        .def_rw("columns", &WrapInsertRowExpr::columns)
        .def_rw("values", &WrapInsertRowExpr::values);

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `vector`

```
#include <nanobind/stl/string.h>
#include <nanobind/stl/vector.h>

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


## W

### `WrapAddColumns`

```
        .def("Optimize", &WrapOptimize, nb::arg("db_name"), nb::arg("table_name"), nb::arg("optimize_options"))
        .def("AddColumns", &WrapAddCol...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapBetweenExpr`

```

    // Bind WrapBetweenExpr
    nb::class_<WrapBetweenExpr>(m, "WrapBetweenExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapColumnDef`

```

    nb::class_<WrapColumnDef>(m, "WrapColumnDef")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapColumnExpr`

```

    // Bind WrapColumnExpr
    nb::class_<WrapColumnExpr>(m, "WrapColumnExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapColumnField`

```

    nb::class_<WrapColumnField>(m, "WrapColumnField")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapConstantExpr`

```

    nb::class_<WrapConstantExpr>(m, "WrapConstantExpr")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapCreateDatabase`

```

        .def("CreateDatabase", &WrapCreateDatabase)
        .def("DropDatabase", &WrapDropDatabase)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapCreateIndex`

```

        .def("CreateIndex", &WrapCreateIndex)
        .def("DropIndex", &WrapDropIndex)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapCreateTable`

```

        .def("CreateTable", &WrapCreateTable)
        .def("DropTable", &WrapDropTable)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapCreateTableOptions`

```

    nb::class_<WrapCreateTableOptions>(m, "WrapCreateTableOptions")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapDataType`

```

    nb::class_<WrapDataType>(m, "WrapDataType")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapDelete`

```
        .def("Export", &WrapExport)
        .def("Delete", &WrapDelete, nb::arg("db_name"), nb::arg("table_name"), nb::arg("filter") = nullptr)
      ...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapDropColumns`

```
        .def("AddColumns", &WrapAddColumns, nb::arg("db_name"), nb::arg("table_name"), nb::arg("column_defs"))
        .def("DropColumns", &WrapDropCo...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapDropDatabase`

```
        .def("CreateDatabase", &WrapCreateDatabase)
        .def("DropDatabase", &WrapDropDatabase)
        .def("ListDatabases", &WrapListDatabases)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapDropIndex`

```
        .def("CreateIndex", &WrapCreateIndex)
        .def("DropIndex", &WrapDropIndex)
        .def("ShowIndex", &WrapShowIndex)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapDropTable`

```
        .def("CreateTable", &WrapCreateTable)
        .def("DropTable", &WrapDropTable)
        .def("ListTables", &WrapListTables)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapEmbeddingType`

```

    nb::class_<WrapEmbeddingType>(m, "WrapEmbeddingType")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapExplain`

```
        .def("Explain",
             &WrapExplain,
             nb::arg("db_name"),
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapExport`

```
        .def("Import", &WrapImport)
        .def("Export", &WrapExport)
        .def("Delete", &WrapDelete, nb::arg("db_name"), nb::arg("table_name"),...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapFlush`

```
        .def("ShowDatabase", &WrapShowDatabase)
        .def("Flush", &WrapFlush)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapFunctionExpr`

```

    // Bind WrapFunctionExpr
    nb::class_<WrapFunctionExpr>(m, "WrapFunctionExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapFusionExpr`

```

    // Bind WrapFusionExpr
    nb::class_<WrapFusionExpr>(m, "WrapFusionExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapGetDatabase`

```
        .def("ListDatabases", &WrapListDatabases)
        .def("GetDatabase", &WrapGetDatabase)
        .def("ShowDatabase", &WrapShowDatabase)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapGetTable`

```
        .def("ShowTables", &WrapShowTables)
        .def("GetTable", &WrapGetTable)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapImport`

```
        .def("Insert", &WrapInsert)
        .def("Import", &WrapImport)
        .def("Export", &WrapExport)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapInExpr`

```

    // Bind WrapInExpr
    nb::class_<WrapInExpr>(m, "WrapInExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapIndexInfo`

```

    nb::class_<WrapIndexInfo>(m, "WrapIndexInfo")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapInsert`

```

    // Bind WrapInsertRowExpr
    nb::class_<WrapInsertRowExpr>(m, "WrapInsertRowExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapInsertRowExpr`

```

    // Bind WrapInsertRowExpr
    nb::class_<WrapInsertRowExpr>(m, "WrapInsertRowExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapKnnExpr`

```

    // Bind WrapKnnExpr
    nb::class_<WrapKnnExpr>(m, "WrapKnnExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapListDatabases`

```
        .def("DropDatabase", &WrapDropDatabase)
        .def("ListDatabases", &WrapListDatabases)
        .def("GetDatabase", &WrapGetDatabase)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapListTableIndexes`

```
        .def("ShowColumns", &WrapShowColumns)
        .def("ListTableIndexes", &WrapListTableIndexes)
        .def("ShowTables", &WrapShowTables)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapListTables`

```
        .def("DropTable", &WrapDropTable)
        .def("ListTables", &WrapListTables)
        .def("ShowTable", &WrapShowTable)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapMatchExpr`

```

    // Bind WrapMatchExpr
    nb::class_<WrapMatchExpr>(m, "WrapMatchExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapMatchSparseExpr`

```

    // Bind WrapMatchSparseExpr
    nb::class_<WrapMatchSparseExpr>(m, "WrapMatchSparseExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapMatchTensorExpr`

```

    // Bind WrapMatchTensorExpr
    nb::class_<WrapMatchTensorExpr>(m, "WrapMatchTensorExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapOptimize`

```
             nb::arg("offset_expr") = nullptr)
        .def("Optimize", &WrapOptimize, nb::arg("db_name"), nb::arg("table_name"), nb::arg("optimize_op...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapOptimizeOptions`

```

    nb::class_<WrapOptimizeOptions>(m, "WrapOptimizeOptions")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapOrderByExpr`

```

    // Bind WrapOrderByExpr
    nb::class_<WrapOrderByExpr>(m, "WrapOrderByExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapParsedExpr`

```

    // Bind WrapParsedExpr
    nb::class_<WrapParsedExpr>(m, "WrapParsedExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapQuery`

```

    nb::class_<WrapQueryResult>(m, "WrapQueryResult")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapQueryResult`

```

    nb::class_<WrapQueryResult>(m, "WrapQueryResult")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapSearch`

```

    // Bind WrapSearchExpr
    nb::class_<WrapSearchExpr>(m, "WrapSearchExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapSearchExpr`

```

    // Bind WrapSearchExpr
    nb::class_<WrapSearchExpr>(m, "WrapSearchExpr")
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapSetVariableOrConfig`

```

        .def("SetVariableOrConfig", nb::overload_cast<Infinity &, const String &, bool, SetScope>(&WrapSetVariableOrConfig))
        .def("SetVariabl...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowBlock`

```
        .def("ShowSegments", &WrapShowSegments)
        .def("ShowBlock", &WrapShowBlock)
        .def("ShowBlocks", &WrapShowBlocks)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowBlockColumn`

```
        .def("ShowBlocks", &WrapShowBlocks)
        .def("ShowBlockColumn", &WrapShowBlockColumn)
        .def("ShowCurrentNode", &WrapShowCurrentNode...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowBlocks`

```
        .def("ShowBlock", &WrapShowBlock)
        .def("ShowBlocks", &WrapShowBlocks)
        .def("ShowBlockColumn", &WrapShowBlockColumn)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowColumns`

```
        .def("ShowTable", &WrapShowTable)
        .def("ShowColumns", &WrapShowColumns)
        .def("ListTableIndexes", &WrapListTableIndexes)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowConfig`

```
        .def("ShowVariables", &WrapShowVariables)
        .def("ShowConfig", &WrapShowConfig)
        .def("ShowConfigs", &WrapShowConfigs)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowConfigs`

```
        .def("ShowConfig", &WrapShowConfig)
        .def("ShowConfigs", &WrapShowConfigs)
        .def("ShowInfo", &WrapShowInfo, nb::arg("info_name")...
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowCurrentNode`

```
        .def("ShowBlockColumn", &WrapShowBlockColumn)
        .def("ShowCurrentNode", &WrapShowCurrentNode)

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowDatabase`

```
        .def("GetDatabase", &WrapGetDatabase)
        .def("ShowDatabase", &WrapShowDatabase)
        .def("Flush", &WrapFlush)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowIndex`

```
        .def("DropIndex", &WrapDropIndex)
        .def("ShowIndex", &WrapShowIndex)
        .def("ShowSegment", &WrapShowSegment)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowInfo`

```
        .def("ShowConfigs", &WrapShowConfigs)
        .def("ShowInfo", &WrapShowInfo, nb::arg("info_name"))

```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowSegment`

```
        .def("ShowIndex", &WrapShowIndex)
        .def("ShowSegment", &WrapShowSegment)
        .def("ShowSegments", &WrapShowSegments)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowSegments`

```
        .def("ShowSegment", &WrapShowSegment)
        .def("ShowSegments", &WrapShowSegments)
        .def("ShowBlock", &WrapShowBlock)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowTable`

```
        .def("ListTables", &WrapListTables)
        .def("ShowTable", &WrapShowTable)
        .def("ShowColumns", &WrapShowColumns)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowTables`

```
        .def("ListTableIndexes", &WrapListTableIndexes)
        .def("ShowTables", &WrapShowTables)
        .def("GetTable", &WrapGetTable)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowVariable`

```

        .def("ShowVariable", &WrapShowVariable)
        .def("ShowVariables", &WrapShowVariables)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapShowVariables`

```
        .def("ShowVariable", &WrapShowVariable)
        .def("ShowVariables", &WrapShowVariables)
        .def("ShowConfig", &WrapShowConfig)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapSparseType`

```

    nb::class_<WrapSparseType>(m, "WrapSparseType")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapUpdate`

```
NB_MODULE(embedded_infinity_ext, m) {
    nb::class_<WrapUpdateExpr>(m, "WrapUpdateExpr")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `WrapUpdateExpr`

```
NB_MODULE(embedded_infinity_ext, m) {
    nb::class_<WrapUpdateExpr>(m, "WrapUpdateExpr")
        .def(nb::init<>())
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `where_expr`

```
             nb::arg("wrap_search_expr") = nullptr,
             nb::arg("where_expr") = nullptr,
             nb::arg("limit_expr") = nullptr,
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `wrap_filter`

```
             nb::arg("table_name"),
             nb::arg("wrap_filter") = nullptr,
             nb::arg("wrap_update_list") = nullptr)
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `wrap_infinity`

```
import :table_def;
import :wrap_infinity;
import logical_type;
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `wrap_search_expr`

```
             nb::arg("having_expr") = nullptr,
             nb::arg("wrap_search_expr") = nullptr,
             nb::arg("where_expr") = nullptr,
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)

### `wrap_update_list`

```
             nb::arg("wrap_filter") = nullptr,
             nb::arg("wrap_update_list") = nullptr)
        .def("Explain",
```

[↑ Back to docs](embedded_infinity_ext_cpp_deprecate_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
