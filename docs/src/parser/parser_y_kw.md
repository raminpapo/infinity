# Keywords Index: parser.y

**Source:** `src/parser/parser.y`
**Total Keywords:** 500

---


## A

### `ADD`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `ADMIN`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `ALL`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `ALLOCATION`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `ALTER`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `AND`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `ARRAY`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `ASC`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `AddColumnsStatement`

```
| ALTER TABLE table_name ADD COLUMN '(' column_def_array ')' {
    auto *ret = new infinity::AddColumnsStatement($3->schema_name_ptr_, $3->table_name_...
```

[↑ Back to docs](parser_y_docs.md)

### `AdminStatement`

```
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `AdminStmtType`

```
     $$ = new infinity::AdminStatement();
     $$->admin_type_ = infinity::AdminStmtType::kListDatabases;
     $$->catalog_file_start_index_ = $4;
```

[↑ Back to docs](parser_y_docs.md)

### `AlterIndexStatement`

```
| ALTER IDENTIFIER ON table_name with_index_param_list{
    auto *ret = new infinity::AlterIndexStatement($4->schema_name_ptr_, $4->table_name_ptr_);
...
```

[↑ Back to docs](parser_y_docs.md)

### `AlterStatement`

```
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `Avoid`

```
%code{
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](parser_y_docs.md)

### `action`

```
%locations
%initial-action {
  // Initialize
```

[↑ Back to docs](parser_y_docs.md)

### `admin_statement`

```
#include "statement/compact_statement.h"
#include "statement/admin_statement.h"
#include "statement/check_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `admin_stmt`

```
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `admin_type_`

```
     $$ = new infinity::AdminStatement();
     $$->admin_type_ = infinity::AdminStmtType::kListDatabases;
     $$->catalog_file_start_index_ = $4;
```

[↑ Back to docs](parser_y_docs.md)

### `after`

```
    if($$->group_by_list_ == nullptr && $$->having_expr_ != nullptr) {
        yyerror(&yyloc, scanner, result, "HAVING clause should follow after GRO...
```

[↑ Back to docs](parser_y_docs.md)

### `alias`

```
    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                jo...
```

[↑ Back to docs](parser_y_docs.md)

### `alias_`

```
    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                jo...
```

[↑ Back to docs](parser_y_docs.md)

### `alter_statement`

```
#include "parser_result.h"
#include "statement/alter_statement.h"
#include "statement/copy_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `alter_stmt`

```
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `analyze`

```
    ParserHelper::ToLower($2);
    if(!strcmp($2, "analyze")) $$->type_ = infinity::ExplainType::kAnalyze;
    else if(!strcmp($2, "ast")) $$->type_ =...
```

[↑ Back to docs](parser_y_docs.md)

### `and`

```
#include "statement/update_statement.h"
#include "statement/command_statement.h"
#include "statement/compact_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `api`

```

%define api.pure full

```

[↑ Back to docs](parser_y_docs.md)

### `arguments_`

```
    free($1);
    func_expr->arguments_ = nullptr;
    $$ = func_expr;
```

[↑ Back to docs](parser_y_docs.md)

### `array`

```

    std::vector<infinity::BaseStatement*>* stmt_array;

```

[↑ Back to docs](parser_y_docs.md)

### `array_expr`

```
%type <const_expr_t>            constant_expr interval_expr default_expr
%type <const_expr_t>            array_expr long_array_expr unclosed_long_arra...
```

[↑ Back to docs](parser_y_docs.md)

### `ast`

```
    int first_column;
    int last_line;
    int last_column;
```

[↑ Back to docs](parser_y_docs.md)

### `auto`

```
    if (($$) != nullptr) {
        for (auto ptr : *($$)) {
            delete ptr;
```

[↑ Back to docs](parser_y_docs.md)


## B

### `BETWEEN`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `BFLOAT16`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `BIGINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `BIT`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `BITMAP`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `BLOB`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `BLOCK`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `BLOCKS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `BOOLEAN`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `BOX`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `BUFFER`

```
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AND OR EXTRACT LIKE
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBA...
```

[↑ Back to docs](parser_y_docs.md)

### `BaseStatement`

```

    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `BaseTableReference`

```

    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
```

[↑ Back to docs](parser_y_docs.md)

### `BetweenExpr`

```
between_expr: operand BETWEEN operand AND operand {
    infinity::BetweenExpr* between_expr = new infinity::BetweenExpr();
    between_expr->value_ = ...
```

[↑ Back to docs](parser_y_docs.md)

### `backward`

```
    ParserHelper::ToLower($8);
    // For backward compatibility, try to handle as array_expr first, then as general expr
    if (auto* const_expr = d...
```

[↑ Back to docs](parser_y_docs.md)

### `base_stmt`

```

    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `base_table_reference`

```
#include "statement/check_statement.h"
#include "table_reference/base_table_reference.h"
#include "table_reference/join_reference.h"
```

[↑ Back to docs](parser_y_docs.md)

### `between_expr`

```
%type <expr_t>                  expr expr_alias column_expr function_expr subquery_expr match_vector_expr match_tensor_expr match_sparse_expr sub_sear...
```

[↑ Back to docs](parser_y_docs.md)

### `block_id_`

```
    $$->segment_id_ = $5;
    $$->block_id_ = $7;
    delete $3;
```

[↑ Back to docs](parser_y_docs.md)

### `block_index_`

```
     $$->segment_index_ = $13;
     $$->block_index_ = $15;
}
```

[↑ Back to docs](parser_y_docs.md)

### `bmp`

```
        index_type = infinity::IndexType::kHnsw;
    } else if (strcmp($5, "bmp") == 0) {
        index_type = infinity::IndexType::kBMP;
```

[↑ Back to docs](parser_y_docs.md)

### `bool`

```
%union {
    bool    bool_value;
    char*   str_value;
```

[↑ Back to docs](parser_y_docs.md)

### `bool_value`

```
%union {
    bool    bool_value;
    char*   str_value;
```

[↑ Back to docs](parser_y_docs.md)

### `bool_value_`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kBoolean);
    const_expr->bool_value_ = true;
    $$ = con...
```

[↑ Back to docs](parser_y_docs.md)

### `break`

```
                $$->copy_file_type_ = option_ptr->file_type_;
                break;
            }
```

[↑ Back to docs](parser_y_docs.md)

### `but`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](parser_y_docs.md)

### `bvecs`

```
        free($2);
    } else if (strcasecmp($2, "bvecs") == 0) {
        $$->file_type_ = infinity::CopyFileType::kBVECS;
```

[↑ Back to docs](parser_y_docs.md)


## C

### `CACHE`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `CACHES`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `CASE`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `CAST`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `CATALOG`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `CATALOGS`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `CHECK`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `CHECKPOINT`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `CHUNK`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `CHUNKS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `CIRCLE`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `CLAUSE`

```
/*
 * WITH CLAUSE
 */
```

[↑ Back to docs](parser_y_docs.md)

### `CLEAN`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `COLLECTION`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `COLUMN`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `COLUMNS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `COMMENT`

```
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BIT TEXT
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token...
```

[↑ Back to docs](parser_y_docs.md)

### `COMPACT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `CONFIG`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `CONFIGS`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `CONNECT`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `COPY`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `CREATE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `CROSS`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `CaseExpr`

```
case_expr: CASE expr case_check_array END {
    infinity::CaseExpr* case_expr = new infinity::CaseExpr();
    case_expr->expr_ = $2;
```

[↑ Back to docs](parser_y_docs.md)

### `CastExpr`

```
    }
    infinity::CastExpr* cast_expr = new infinity::CastExpr(std::move(*data_type_result));
    cast_expr->expr_ = $3;
```

[↑ Back to docs](parser_y_docs.md)

### `CheckStatement`

```
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;

```

[↑ Back to docs](parser_y_docs.md)

### `CheckStmtType`

```
    $$ = new infinity::CheckStatement();
    $$->check_type_ = infinity::CheckStmtType::kSystem;
}
```

[↑ Back to docs](parser_y_docs.md)

### `CleanupCmd`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::CleanupCmd>();
}
```

[↑ Back to docs](parser_y_docs.md)

### `ColumnDef`

```
    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableEl...
```

[↑ Back to docs](parser_y_docs.md)

### `ColumnExpr`

```
column_expr : IDENTIFIER {
    infinity::ColumnExpr* column_expr = new infinity::ColumnExpr();
    ParserHelper::ToLower($1);
```

[↑ Back to docs](parser_y_docs.md)

### `ColumnType`

```
    infinity::ColumnDef*              table_column_t;
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::...
```

[↑ Back to docs](parser_y_docs.md)

### `Command`

```
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `CommandStatement`

```
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `CompactStatement`

```
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `ConflictType`

```
    $$->create_info_ = create_schema_info;
    $$->create_info_->conflict_type_ = $3 ? infinity::ConflictType::kIgnore : infinity::ConflictType::kErro...
```

[↑ Back to docs](parser_y_docs.md)

### `Conflicting`

```
    if (!$$->trySetNullableExplicit()) {
        yyerror(&yyloc, result, scanner, ("Conflicting nullability constraints for " + std::string{$1}).c_str...
```

[↑ Back to docs](parser_y_docs.md)

### `ConstantExpr`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](parser_y_docs.md)

### `ConstraintType`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_y_docs.md)

### `Copy`

```
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `CopyFileType`

```
    if (strcasecmp($2, "csv") == 0) {
        $$->file_type_ = infinity::CopyFileType::kCSV;
        free($2);
```

[↑ Back to docs](parser_y_docs.md)

### `CopyOption`

```
    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;
```

[↑ Back to docs](parser_y_docs.md)

### `CopyOptionType`

```
        switch(option_ptr->option_type_) {
            case infinity::CopyOptionType::kFormat: {
                $$->copy_file_type_ = option_ptr->fil...
```

[↑ Back to docs](parser_y_docs.md)

### `CopyStatement`

```
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `CreateCollectionInfo`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateCollectionInfo> create_collection_info = std::make_shared<infinity::Crea...
```

[↑ Back to docs](parser_y_docs.md)

### `CreateIndexInfo`

```
| CREATE INDEX if_not_exists_info ON table_name index_info {
    std::shared_ptr<infinity::CreateIndexInfo> create_index_info = std::make_shared<infin...
```

[↑ Back to docs](parser_y_docs.md)

### `CreateSchemaInfo`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateSchemaInfo> create_schema_info = std::make_shared<infinity::CreateSchema...
```

[↑ Back to docs](parser_y_docs.md)

### `CreateStatement`

```
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `CreateTableInfo`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateTableInfo> create_table_info = std::make_shared<infinity::CreateTableInf...
```

[↑ Back to docs](parser_y_docs.md)

### `CreateViewInfo`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateViewInfo> create_view_info = std::make_shared<infinity::CreateViewInfo>(...
```

[↑ Back to docs](parser_y_docs.md)

### `CrossProductReference`

```
| table_reference ',' table_reference_unit {
    infinity::CrossProductReference* cross_product_ref = nullptr;
    if($1->type_ == infinity::TableRefT...
```

[↑ Back to docs](parser_y_docs.md)

### `c_str`

```
    if (!data_type_result) {
        yyerror(&yyloc, scanner, result, fail_reason.c_str());
        free($1);
```

[↑ Back to docs](parser_y_docs.md)

### `case`

```

    std::vector<infinity::WhenThen*>*     case_check_array_t;

```

[↑ Back to docs](parser_y_docs.md)

### `case_check_array`

```

    std::vector<infinity::WhenThen*>*     case_check_array_t;

```

[↑ Back to docs](parser_y_docs.md)

### `case_check_array_`

```

    std::vector<infinity::WhenThen*>*     case_check_array_t;

```

[↑ Back to docs](parser_y_docs.md)

### `case_check_array_t`

```

    std::vector<infinity::WhenThen*>*     case_check_array_t;

```

[↑ Back to docs](parser_y_docs.md)

### `case_expr`

```
%type <expr_t>                  having_clause where_clause limit_expr offset_expr operand in_expr between_expr
%type <expr_t>                  conjunc...
```

[↑ Back to docs](parser_y_docs.md)

### `cast_expr`

```
%type <expr_t>                  having_clause where_clause limit_expr offset_expr operand in_expr between_expr
%type <expr_t>                  conjunc...
```

[↑ Back to docs](parser_y_docs.md)

### `catalog_file_end_index_`

```
     $$->catalog_file_start_index_ = $4;
     $$->catalog_file_end_index_ = $5;
}
```

[↑ Back to docs](parser_y_docs.md)

### `catalog_file_start_index_`

```
     $$->admin_type_ = infinity::AdminStmtType::kListDatabases;
     $$->catalog_file_start_index_ = $4;
     $$->catalog_file_end_index_ = $5;
```

[↑ Back to docs](parser_y_docs.md)

### `char`

```

void yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg);
%}
```

[↑ Back to docs](parser_y_docs.md)

### `check`

```
#include "statement/admin_statement.h"
#include "statement/check_statement.h"
#include "table_reference/base_table_reference.h"
```

[↑ Back to docs](parser_y_docs.md)

### `check_statement`

```
#include "statement/admin_statement.h"
#include "statement/check_statement.h"
#include "table_reference/base_table_reference.h"
```

[↑ Back to docs](parser_y_docs.md)

### `check_stmt`

```
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;

```

[↑ Back to docs](parser_y_docs.md)

### `check_type_`

```
    $$ = new infinity::CheckStatement();
    $$->check_type_ = infinity::CheckStmtType::kSystem;
}
```

[↑ Back to docs](parser_y_docs.md)

### `chunk_id_`

```
      $$->segment_id_ = $7;
      $$->chunk_id_ = $9;
}
```

[↑ Back to docs](parser_y_docs.md)

### `clause`

```
%type <show_stmt>         show_statement
%type <select_stmt>       select_clause_without_modifier select_without_paren select_with_paren select_statem...
```

[↑ Back to docs](parser_y_docs.md)

### `code`

```

%code requires {

```

[↑ Back to docs](parser_y_docs.md)

### `col1_alias`

```

/* AS 'table_alias' or AS 'table_alias(col1_alias, col2_alias ... )' */
table_alias : AS IDENTIFIER {
```

[↑ Back to docs](parser_y_docs.md)

### `col2_alias`

```

/* AS 'table_alias' or AS 'table_alias(col1_alias, col2_alias ... )' */
table_alias : AS IDENTIFIER {
```

[↑ Back to docs](parser_y_docs.md)

### `collection_name`

```

/* CREATE COLLECTION collection_name; */
| CREATE COLLECTION if_not_exists table_name {
```

[↑ Back to docs](parser_y_docs.md)

### `collection_name_`

```
    }
    create_collection_info->collection_name_ = $4->table_name_ptr_;
    free($4->table_name_ptr_);
```

[↑ Back to docs](parser_y_docs.md)

### `column`

```
    int first_line;
    int first_column;
    int last_line;
```

[↑ Back to docs](parser_y_docs.md)

### `column1`

```
// TODO shenyushi 4: should support default index name if the name does not exist
/* CREATE INDEX [[IF NOT EXISTS] index_name] ON table_name (column1[...
```

[↑ Back to docs](parser_y_docs.md)

### `column2`

```
// TODO shenyushi 4: should support default index name if the name does not exist
/* CREATE INDEX [[IF NOT EXISTS] index_name] ON table_name (column1[...
```

[↑ Back to docs](parser_y_docs.md)

### `column_alias_array_`

```
    $$->alias_ = $2;
    $$->column_alias_array_ = $4;
}
```

[↑ Back to docs](parser_y_docs.md)

### `column_constraint`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_y_docs.md)

### `column_constraint_t`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_y_docs.md)

### `column_constraints`

```
    infinity::ConstraintType          column_constraint_t;
    std::set<infinity::ConstraintType>* column_constraints_t;
    std::vector<std::string>*...
```

[↑ Back to docs](parser_y_docs.md)

### `column_constraints_t`

```
    infinity::ConstraintType          column_constraint_t;
    std::set<infinity::ConstraintType>* column_constraints_t;
    std::vector<std::string>*...
```

[↑ Back to docs](parser_y_docs.md)

### `column_def`

```
    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableEl...
```

[↑ Back to docs](parser_y_docs.md)

### `column_def_array`

```
    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableEl...
```

[↑ Back to docs](parser_y_docs.md)

### `column_def_array_t`

```
    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableEl...
```

[↑ Back to docs](parser_y_docs.md)

### `column_defs_`

```
        if(element->type_ == infinity::TableElementType::kColumn) {
            create_table_info->column_defs_.emplace_back((infinity::ColumnDef*)ele...
```

[↑ Back to docs](parser_y_docs.md)

### `column_expr`

```

%type <expr_t>                  expr expr_alias column_expr function_expr subquery_expr match_vector_expr match_tensor_expr match_sparse_expr sub_sea...
```

[↑ Back to docs](parser_y_docs.md)

### `column_expr_`

```
    // vector search column
    match_vector_expr->column_expr_ = $4;

```

[↑ Back to docs](parser_y_docs.md)

### `column_id_`

```
    $$->block_id_ = $7;
    $$->column_id_ = $9;
    delete $3;
```

[↑ Back to docs](parser_y_docs.md)

### `column_name`

```
    ParserHelper::ToLower($1);
    $$->column_name = $1;
    free($1);
```

[↑ Back to docs](parser_y_docs.md)

### `column_name_`

```
    ParserHelper::ToLower($2);
    $$->column_name_ = $2;
    $$->index_param_list_ = $6;
```

[↑ Back to docs](parser_y_docs.md)

### `column_names_`

```
    for (std::string &column_name : *$7) {
        ret->column_names_.emplace_back(std::move(column_name));
    }
```

[↑ Back to docs](parser_y_docs.md)

### `column_type`

```
    infinity::ColumnDef*              table_column_t;
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::...
```

[↑ Back to docs](parser_y_docs.md)

### `column_type_array`

```
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::C...
```

[↑ Back to docs](parser_y_docs.md)

### `column_type_array_t`

```
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::C...
```

[↑ Back to docs](parser_y_docs.md)

### `column_type_t`

```
    infinity::ColumnDef*              table_column_t;
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::...
```

[↑ Back to docs](parser_y_docs.md)

### `columns_`

```

    create_view_info->view_columns_ = $5;
    create_view_info->select_ = $7;
```

[↑ Back to docs](parser_y_docs.md)

### `columns_for_select_`

```
    if ($4) {
        $$->columns_for_select_ = std::move(*($4));
        delete $4;
```

[↑ Back to docs](parser_y_docs.md)

### `command_info_`

```
    ParserHelper::ToLower($2);
    $$->command_info_ = std::make_shared<infinity::UseCmd>($2);
    free($2);
```

[↑ Back to docs](parser_y_docs.md)

### `command_statement`

```
#include "statement/update_statement.h"
#include "statement/command_statement.h"
#include "statement/compact_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `command_stmt`

```
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `comment_`

```
    $$->create_info_->conflict_type_ = $3 ? infinity::ConflictType::kIgnore : infinity::ConflictType::kError;
    $$->create_info_->comment_ = $6;
   ...
```

[↑ Back to docs](parser_y_docs.md)

### `common_array_expr`

```
%type <const_expr_t>            curly_brackets_expr unclosed_curly_brackets_expr
%type <const_expr_t>            common_array_expr subarray_array_expr...
```

[↑ Back to docs](parser_y_docs.md)

### `common_sparse_array_expr`

```
%type <const_expr_t>            sparse_array_expr long_sparse_array_expr unclosed_long_sparse_array_expr double_sparse_array_expr unclosed_double_spar...
```

[↑ Back to docs](parser_y_docs.md)

### `compact_statement`

```
#include "statement/command_statement.h"
#include "statement/compact_statement.h"
#include "statement/admin_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `compact_stmt`

```
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](parser_y_docs.md)

### `compatibility`

```
    ParserHelper::ToLower($8);
    // For backward compatibility, try to handle as array_expr first, then as general expr
    if (auto* const_expr = d...
```

[↑ Back to docs](parser_y_docs.md)

### `condition_`

```
    join_reference->join_type_ = $2;
    join_reference->condition_ = $6;
    $$ = join_reference;
```

[↑ Back to docs](parser_y_docs.md)

### `conflict`

```
    $$->create_info_ = create_schema_info;
    $$->create_info_->conflict_type_ = $3 ? infinity::ConflictType::kIgnore : infinity::ConflictType::kErro...
```

[↑ Back to docs](parser_y_docs.md)

### `conflict_type_`

```
    $$->create_info_ = create_schema_info;
    $$->create_info_->conflict_type_ = $3 ? infinity::ConflictType::kIgnore : infinity::ConflictType::kErro...
```

[↑ Back to docs](parser_y_docs.md)

### `conjunction_expr`

```
%type <expr_t>                  having_clause where_clause limit_expr offset_expr operand in_expr between_expr
%type <expr_t>                  conjunc...
```

[↑ Back to docs](parser_y_docs.md)

### `const`

```

void yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg);
%}
```

[↑ Back to docs](parser_y_docs.md)

### `const_expr`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](parser_y_docs.md)

### `const_expr_t`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](parser_y_docs.md)

### `constant`

```
%type <expr_t>                  match_text_expr query_expr fusion_expr search_clause optional_search_filter_expr
%type <const_expr_t>            const...
```

[↑ Back to docs](parser_y_docs.md)

### `constant_expr`

```
%type <expr_t>                  match_text_expr query_expr fusion_expr search_clause optional_search_filter_expr
%type <const_expr_t>            const...
```

[↑ Back to docs](parser_y_docs.md)

### `constant_expr_array`

```
/*
constant_expr_array: constant_expr {
    $$ = new std::vector<infinity::ParsedExpr*>();
```

[↑ Back to docs](parser_y_docs.md)

### `constraint`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_y_docs.md)

### `constraint_`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_y_docs.md)

### `constraints`

```
    infinity::ConstraintType          column_constraint_t;
    std::set<infinity::ConstraintType>* column_constraints_t;
    std::vector<std::string>*...
```

[↑ Back to docs](parser_y_docs.md)

### `constraints_`

```
    infinity::ConstraintType          column_constraint_t;
    std::set<infinity::ConstraintType>* column_constraints_t;
    std::vector<std::string>*...
```

[↑ Back to docs](parser_y_docs.md)

### `contains`

```
| column_constraints column_constraint {
    if($1->contains($2)) {
        yyerror(&yyloc, scanner, result, "Duplicate column constraint.");
```

[↑ Back to docs](parser_y_docs.md)

### `copy`

```
#include "statement/alter_statement.h"
#include "statement/copy_statement.h"
#include "statement/create_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `copy_file_type_`

```
            case infinity::CopyOptionType::kFormat: {
                $$->copy_file_type_ = option_ptr->file_type_;
                break;
```

[↑ Back to docs](parser_y_docs.md)

### `copy_from_`

```
    // Copy To
    $$->copy_from_ = false;

```

[↑ Back to docs](parser_y_docs.md)

### `copy_option`

```
    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;
```

[↑ Back to docs](parser_y_docs.md)

### `copy_option_array`

```
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;

```

[↑ Back to docs](parser_y_docs.md)

### `copy_option_list`

```
%type <table_name_t>      table_name
%type <copy_option_array> copy_option_list
%type <copy_option_t>     copy_option
```

[↑ Back to docs](parser_y_docs.md)

### `copy_option_t`

```
    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;
```

[↑ Back to docs](parser_y_docs.md)

### `copy_statement`

```
#include "statement/alter_statement.h"
#include "statement/copy_statement.h"
#include "statement/create_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `copy_stmt`

```
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `counter`

```
%code{
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](parser_y_docs.md)

### `create`

```
#include "statement/copy_statement.h"
#include "statement/create_statement.h"
#include "statement/delete_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `create_collection_info`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateCollectionInfo> create_collection_info = std::make_shared<infinity::Crea...
```

[↑ Back to docs](parser_y_docs.md)

### `create_index_info`

```
| CREATE INDEX if_not_exists_info ON table_name index_info {
    std::shared_ptr<infinity::CreateIndexInfo> create_index_info = std::make_shared<infin...
```

[↑ Back to docs](parser_y_docs.md)

### `create_info_`

```

    $$->create_info_ = create_schema_info;
    $$->create_info_->conflict_type_ = $3 ? infinity::ConflictType::kIgnore : infinity::ConflictType::kErr...
```

[↑ Back to docs](parser_y_docs.md)

### `create_schema_info`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateSchemaInfo> create_schema_info = std::make_shared<infinity::CreateSchema...
```

[↑ Back to docs](parser_y_docs.md)

### `create_statement`

```
#include "statement/copy_statement.h"
#include "statement/create_statement.h"
#include "statement/delete_statement.h"
```

[↑ Back to docs](parser_y_docs.md)

### `create_stmt`

```
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `create_table_info`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateTableInfo> create_table_info = std::make_shared<infinity::CreateTableInf...
```

[↑ Back to docs](parser_y_docs.md)

### `create_view_info`

```
    $$ = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateViewInfo> create_view_info = std::make_shared<infinity::CreateViewInfo>(...
```

[↑ Back to docs](parser_y_docs.md)

### `cross_product_ref`

```
#include "table_reference/join_reference.h"
#include "table_reference/cross_product_reference.h"
#include "table_reference/table_reference.h"
```

[↑ Back to docs](parser_y_docs.md)

### `cross_product_reference`

```
#include "table_reference/join_reference.h"
#include "table_reference/cross_product_reference.h"
#include "table_reference/table_reference.h"
```

[↑ Back to docs](parser_y_docs.md)

### `csr`

```
        free($2);
    } else if (strcasecmp($2, "csr") == 0) {
        $$->file_type_ = infinity::CopyFileType::kCSR;
```

[↑ Back to docs](parser_y_docs.md)

### `csv`

```
 */
// COPY database.table TO file_path WITH (FORMAT csv, DELIMITER ',', HEADER)
copy_statement: COPY table_name TO file_path WITH '(' copy_option_lis...
```

[↑ Back to docs](parser_y_docs.md)

### `curly_brackets_array_`

```
    $$ = new infinity::ConstantExpr(infinity::LiteralType::kCurlyBracketsArray);
    $$->curly_brackets_array_.emplace_back($2);
}
```

[↑ Back to docs](parser_y_docs.md)

### `curly_brackets_expr`

```
%type <const_expr_t>            array_expr long_array_expr unclosed_long_array_expr double_array_expr unclosed_double_array_expr
%type <const_expr_t> ...
```

[↑ Back to docs](parser_y_docs.md)


## D

### `DATA`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `DATABASE`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `DATABASES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `DATE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `DATETIME`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `DAY`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `DAYS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `DECIMAL`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `DEFAULT`

```
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BIT TEXT
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token...
```

[↑ Back to docs](parser_y_docs.md)

### `DEFAULT_MATCH_SPARSE_TOP_N`

```
    // topn and options
    match_sparse_expr->SetOptParams(infinity::DEFAULT_MATCH_SPARSE_TOP_N, $11);
}
```

[↑ Back to docs](parser_y_docs.md)

### `DEFAULT_MATCH_VECTOR_TOP_N`

```

    match_vector_expr->topn_ = infinity::DEFAULT_MATCH_VECTOR_TOP_N;
    match_vector_expr->filter_expr_.reset($11);
```

[↑ Back to docs](parser_y_docs.md)

### `DELETE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `DELIMITER`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `DESC`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `DISTINCT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `DOUBLE`

```
%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
%token <long_value>             LONG_VALUE
```

[↑ Back to docs](parser_y_docs.md)

### `DOUBLE_VALUE`

```
%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
%token <long_value>             LONG_VALUE
```

[↑ Back to docs](parser_y_docs.md)

### `DROP`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `DUMP`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `DataType`

```
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param_list = infinity::InitParameter::MakeInitParameterList($3);
    auto [data_type_r...
```

[↑ Back to docs](parser_y_docs.md)

### `DeleteStatement`

```
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `DropCollectionInfo`

```
    $$ = new infinity::DropStatement();
    std::shared_ptr<infinity::DropCollectionInfo> drop_collection_info = std::make_unique<infinity::DropCollec...
```

[↑ Back to docs](parser_y_docs.md)

### `DropColumnsStatement`

```
| ALTER TABLE table_name DROP COLUMN '(' identifier_array ')' {
    auto *ret = new infinity::DropColumnsStatement($3->schema_name_ptr_, $3->table_nam...
```

[↑ Back to docs](parser_y_docs.md)

### `DropIndexInfo`

```
    $$ = new infinity::DropStatement();
    std::shared_ptr<infinity::DropIndexInfo> drop_index_info = std::make_shared<infinity::DropIndexInfo>();

```

[↑ Back to docs](parser_y_docs.md)

### `DropSchemaInfo`

```
    $$ = new infinity::DropStatement();
    std::shared_ptr<infinity::DropSchemaInfo> drop_schema_info = std::make_shared<infinity::DropSchemaInfo>();...
```

[↑ Back to docs](parser_y_docs.md)

### `DropStatement`

```
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `DropTableInfo`

```
    $$ = new infinity::DropStatement();
    std::shared_ptr<infinity::DropTableInfo> drop_table_info = std::make_unique<infinity::DropTableInfo>();
  ...
```

[↑ Back to docs](parser_y_docs.md)

### `DropViewInfo`

```
    $$ = new infinity::DropStatement();
    std::shared_ptr<infinity::DropViewInfo> drop_view_info = std::make_unique<infinity::DropViewInfo>();
    i...
```

[↑ Back to docs](parser_y_docs.md)

### `DumpIndexCmd`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::DumpIndexCmd>($5->schema_name_ptr_, $5->table_name_ptr_,...
```

[↑ Back to docs](parser_y_docs.md)

### `Duplicate`

```
    if($1->contains($2)) {
        yyerror(&yyloc, scanner, result, "Duplicate column constraint.");
        delete $1;
```

[↑ Back to docs](parser_y_docs.md)


## E

### `ELSE`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `EMBEDDING`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `END`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `EQUAL`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `EXCEPT`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT F...
```

[↑ Back to docs](parser_y_docs.md)

### `EXECUTE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `EXISTS`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `EXPLAIN`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `EXPORT`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `EXPRESSION`

```
/*
 * EXPRESSION
 */
```

[↑ Back to docs](parser_y_docs.md)

### `EXTRACT`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `EmbeddingDataType`

```
column_type :
BOOLEAN { $$ = new infinity::ColumnType{infinity::LogicalType::kBoolean, 0, 0, 0, infinity::EmbeddingDataType::kElemInvalid}; }
| TINYIN...
```

[↑ Back to docs](parser_y_docs.md)

### `Empty`

```
    if(create_schema_info->schema_name_.empty()) {
        yyerror(&yyloc, scanner, result, "Empty database name is given.");
        YYERROR;
```

[↑ Back to docs](parser_y_docs.md)

### `Error`

```
    $$->create_info_ = create_schema_info;
    $$->create_info_->conflict_type_ = $3 ? infinity::ConflictType::kIgnore : infinity::ConflictType::kErro...
```

[↑ Back to docs](parser_y_docs.md)

### `Error1`

```
    if (!check) {
        goto Error1;
    }
```

[↑ Back to docs](parser_y_docs.md)

### `Error2`

```
    if (!check) {
        goto Error2;
    }
```

[↑ Back to docs](parser_y_docs.md)

### `Error3`

```
    if (!check) {
        goto Error3;
    }
```

[↑ Back to docs](parser_y_docs.md)

### `Error4`

```
    if (!check) {
        goto Error4;
    }
```

[↑ Back to docs](parser_y_docs.md)

### `ExecuteStatement`

```
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `ExplainStatement`

```
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `ExplainType`

```

    infinity::ExplainType             explain_type_t;

```

[↑ Back to docs](parser_y_docs.md)

### `ExportCmd`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::ExportCmd>($4, infinity::ExportType::kProfileRecord, $3)...
```

[↑ Back to docs](parser_y_docs.md)

### `ExportType`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::ExportCmd>($4, infinity::ExportType::kProfileRecord, $3)...
```

[↑ Back to docs](parser_y_docs.md)


## F

### `FALSE`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `FILES`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `FLOAT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `FLOAT16`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `FLUSH`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT F...
```

[↑ Back to docs](parser_y_docs.md)

### `FOLLOWER`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `FORMAT`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `FROM`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `FULL`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `FUSION`

```
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALOGS CATALOG
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSIO...
```

[↑ Back to docs](parser_y_docs.md)

### `FlushStatement`

```
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `FlushType`

```
    $$ = new infinity::FlushStatement();
    $$->type_ = infinity::FlushType::kData;
}
```

[↑ Back to docs](parser_y_docs.md)

### `For`

```
        switch(option_ptr->option_type_) {
            case infinity::CopyOptionType::kFormat: {
                $$->copy_file_type_ = option_ptr->fil...
```

[↑ Back to docs](parser_y_docs.md)

### `From`

```
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param_list = infinity::InitParameter::MakeInitParameterList($3);
    auto [data_type_r...
```

[↑ Back to docs](parser_y_docs.md)

### `FunctionExpr`

```
function_expr : IDENTIFIER '(' ')' {
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    ParserHelper::ToLower($1);
```

[↑ Back to docs](parser_y_docs.md)

### `FusionExpr`

```
fusion_expr : FUSION '(' STRING ')' {
    infinity::FusionExpr* fusion_expr = new infinity::FusionExpr();
    fusion_expr->method_ = std::string($3);
```

[↑ Back to docs](parser_y_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](parser_y_docs.md)

### `GLOBAL`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `GREATER_EQ`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `GROUP`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `GetDataTypeFromColumnType`

```
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param_list = infinity::InitParameter::MakeInitParameterList($3);
    auto [data_type_r...
```

[↑ Back to docs](parser_y_docs.md)


## H

### `HAVING`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `HEADER`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `HIGHLIGHT`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `HISTORY`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `HOUR`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `HOURS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `HUGEINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)


## I

### `IDENTIFIER`

```

%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
```

[↑ Back to docs](parser_y_docs.md)

### `IGNORE`

```
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BIT TEXT
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token...
```

[↑ Back to docs](parser_y_docs.md)

### `IMPORT`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `INDEX`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `INDEXES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `INNER`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `INSERT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `INT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `INTEGER`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `INTERSECT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `INTERVAL`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `INTO`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `INTVAL`

```
| TIMESTAMP { $$ = infinity::ColumnType{DataType::DATETIME}; }
| VARCHAR '(' INTVAL ')' { $$ = infinity::ColumnType{DataType::VARCHAR, $3}; }

```

[↑ Back to docs](parser_y_docs.md)

### `IfExistsInfo`

```

    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;
```

[↑ Back to docs](parser_y_docs.md)

### `IfNotExistsInfo`

```
    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;

```

[↑ Back to docs](parser_y_docs.md)

### `InExpr`

```
in_expr: operand IN '(' expr_array ')' {
    infinity::InExpr* in_expr = new infinity::InExpr(true);
    in_expr->left_ = $1;
```

[↑ Back to docs](parser_y_docs.md)

### `IndexInfo`

```

    infinity::IndexInfo* index_info_t;

```

[↑ Back to docs](parser_y_docs.md)

### `IndexType`

```
    ParserHelper::ToLower($5);
    infinity::IndexType index_type = infinity::IndexType::kInvalid;
    if(strcmp($5, "fulltext") == 0) {
```

[↑ Back to docs](parser_y_docs.md)

### `InitDistanceType`

```
    ParserHelper::ToLower($10);
    bool check = match_vector_expr->InitDistanceType($10);
    if (!check) {
```

[↑ Back to docs](parser_y_docs.md)

### `InitEmbedding`

```
    if (auto* const_expr = dynamic_cast<infinity::ConstantExpr*>($6)) {
        check = match_vector_expr->InitEmbedding($8, const_expr);
        if (...
```

[↑ Back to docs](parser_y_docs.md)

### `InitParameter`

```

    infinity::InitParameter*        index_param_t;
    std::vector<infinity::InitParameter*>* index_param_list_t;
```

[↑ Back to docs](parser_y_docs.md)

### `Initialize`

```
%initial-action {
  // Initialize
  @$.first_column = 0;
```

[↑ Back to docs](parser_y_docs.md)

### `InsertRowExpr`

```
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
    std::vector<infinity::InsertRowExpr*>*    insert_row_list_t;

```

[↑ Back to docs](parser_y_docs.md)

### `InsertStatement`

```
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `Invalid`

```
column_type :
BOOLEAN { $$ = new infinity::ColumnType{infinity::LogicalType::kBoolean, 0, 0, 0, infinity::EmbeddingDataType::kElemInvalid}; }
| TINYIN...
```

[↑ Back to docs](parser_y_docs.md)

### `IsError`

```
yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg) {
    if(result->IsError()) return ;

```

[↑ Back to docs](parser_y_docs.md)


## J

### `JOIN`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `JobAfterParser`

```
    $5 = nullptr;
    fusion_expr->JobAfterParser();
    $$ = fusion_expr.release();
```

[↑ Back to docs](parser_y_docs.md)

### `JoinReference`

```
join_clause: table_reference_unit NATURAL JOIN table_reference_name {
    infinity::JoinReference* join_reference = new infinity::JoinReference();
   ...
```

[↑ Back to docs](parser_y_docs.md)

### `JoinType`

```
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                join_type_t;

```

[↑ Back to docs](parser_y_docs.md)


## K

### `KEY`

```
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BIT TEXT
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token...
```

[↑ Back to docs](parser_y_docs.md)

### `KnnExpr`

```
match_vector_expr : MATCH VECTOR '(' expr ',' expr ',' STRING ',' STRING ',' LONG_VALUE optional_search_filter_expr ')' USING INDEX '(' IDENTIFIER ')'...
```

[↑ Back to docs](parser_y_docs.md)


## L

### `LEADER`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `LEARNER`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `LEFT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `LESS_EQ`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `LIKE`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `LIMIT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `LINE`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `LOG`

```
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AND OR EXTRACT LIKE
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBA...
```

[↑ Back to docs](parser_y_docs.md)

### `LOGS`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `LONG_VALUE`

```
%token <double_value>           DOUBLE_VALUE
%token <long_value>             LONG_VALUE

```

[↑ Back to docs](parser_y_docs.md)

### `LSEG`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `Limit`

```
            }
            case infinity::CopyOptionType::kLimit: {
                $$->limit_ = option_ptr->limit_;
```

[↑ Back to docs](parser_y_docs.md)

### `LiteralType`

```
constant_expr: STRING {
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kString);
    const_expr->str_value...
```

[↑ Back to docs](parser_y_docs.md)

### `LogicalType`

```
column_type :
BOOLEAN { $$ = new infinity::ColumnType{infinity::LogicalType::kBoolean, 0, 0, 0, infinity::EmbeddingDataType::kElemInvalid}; }
| TINYIN...
```

[↑ Back to docs](parser_y_docs.md)


## M

### `MATCH`

```
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALOGS CATALOG
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSIO...
```

[↑ Back to docs](parser_y_docs.md)

### `MAXSIM`

```
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALOGS CATALOG
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSIO...
```

[↑ Back to docs](parser_y_docs.md)

### `MEMINDEX`

```
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AND OR EXTRACT LIKE
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBA...
```

[↑ Back to docs](parser_y_docs.md)

### `MEMORY`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `MINUTE`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `MINUTES`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `MONTH`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `MONTHS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `MULTIVECTOR`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `MakeInitParameterList`

```
    std::shared_ptr<infinity::ParsedExpr> default_expr($4);
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param_list = infinity::Ini...
```

[↑ Back to docs](parser_y_docs.md)

### `ManualCompactStatement`

```

    $$ = new infinity::ManualCompactStatement(std::move(schema_name), std::move(table_name));
    delete $3;
```

[↑ Back to docs](parser_y_docs.md)

### `MatchExpr`

```
match_text_expr : MATCH TEXT '(' STRING ',' STRING optional_search_filter_expr ')' {
    infinity::MatchExpr* match_text_expr = new infinity::MatchExp...
```

[↑ Back to docs](parser_y_docs.md)

### `MatchSparseExpr`

```
match_sparse_expr: MATCH SPARSE '(' expr ',' common_sparse_array_expr ',' STRING ',' LONG_VALUE optional_search_filter_expr ')' USING INDEX '(' IDENTI...
```

[↑ Back to docs](parser_y_docs.md)

### `MatchTensorExpr`

```
match_tensor_expr : MATCH TENSOR '(' column_expr ',' common_array_expr ',' STRING ',' STRING ',' STRING optional_search_filter_expr ')' {
    auto mat...
```

[↑ Back to docs](parser_y_docs.md)

### `Misc`

```
/*
 * Misc.
 */
```

[↑ Back to docs](parser_y_docs.md)


## N

### `NATURAL`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `NODE`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `NODES`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `NOT`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `NOT_EQ`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](parser_y_docs.md)

### `NULLABLE`

```
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BIT TEXT
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token...
```

[↑ Back to docs](parser_y_docs.md)

### `NUMBER`

```

%token NUMBER

```

[↑ Back to docs](parser_y_docs.md)

### `NodeRole`

```
     $$->admin_type_ = infinity::AdminStmtType::kSetRole;
     $$->node_role_ = infinity::NodeRole::kAdmin;
}
```

[↑ Back to docs](parser_y_docs.md)


## O

### `OBJECT`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `OBJECTS`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `OFF`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `OFFSET`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `OPTIMIZE`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT F...
```

[↑ Back to docs](parser_y_docs.md)

### `ORDER`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `OUTER`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `Offset`

```
            }
            case infinity::CopyOptionType::kOffset: {
                $$->offset_ = option_ptr->offset_;
```

[↑ Back to docs](parser_y_docs.md)

### `Operator`

```

    infinity::SetOperatorType         set_operator_t;

```

[↑ Back to docs](parser_y_docs.md)

### `OptimizeStatement`

```
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `OrderByExpr`

```

    infinity::OrderByExpr*            order_by_expr_t;
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
```

[↑ Back to docs](parser_y_docs.md)

### `OrderType`

```
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
    infinity::OrderType               order_by_type_t;

```

[↑ Back to docs](parser_y_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](parser_y_docs.md)

### `PATH`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `PERSISTENCE`

```
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS RECOVER RESTORE CACHES CACHE
%token PERSISTENCE OBJECT OB...
```

[↑ Back to docs](parser_y_docs.md)

### `POINT`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `POLYGON`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `PREPARE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `PRIMARY`

```
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BIT TEXT
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token...
```

[↑ Back to docs](parser_y_docs.md)

### `PROFILES`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `PROPERTIES`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT F...
```

[↑ Back to docs](parser_y_docs.md)

### `ParsedExpr`

```

    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
```

[↑ Back to docs](parser_y_docs.md)

### `ParsedExprType`

```
        for (const auto &expr : expr_array->values_) {
            if(expr->type_ != infinity::ParsedExprType::kConstant) {
                yyerror(&y...
```

[↑ Back to docs](parser_y_docs.md)

### `ParserHelper`

```

    ParserHelper::ToLower($4);
    create_schema_info->schema_name_ = $4;
```

[↑ Back to docs](parser_y_docs.md)

### `ParserResult`

```

void yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg);
%}
```

[↑ Back to docs](parser_y_docs.md)

### `PrepareStatement`

```
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
```

[↑ Back to docs](parser_y_docs.md)


## Q

### `QUERIES`

```
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALOGS CATALOG
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSIO...
```

[↑ Back to docs](parser_y_docs.md)

### `QUERY`

```
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALOGS CATALOG
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSIO...
```

[↑ Back to docs](parser_y_docs.md)


## R

### `REAL`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `RECOVER`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `REFERENCE`

```
/*
 * TABLE REFERENCE
 */
```

[↑ Back to docs](parser_y_docs.md)

### `REMOVE`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `RENAME`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `RESTORE`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `RIGHT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `ROWLIMIT`

```
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALOGS CATALOG
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSIO...
```

[↑ Back to docs](parser_y_docs.md)

### `RenameTableStatement`

```
alter_statement : ALTER TABLE table_name RENAME TO IDENTIFIER {
    auto *ret = new infinity::RenameTableStatement($3->schema_name_ptr_, $3->table_nam...
```

[↑ Back to docs](parser_y_docs.md)

### `Result`

```

void yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg);
%}
```

[↑ Back to docs](parser_y_docs.md)

### `Return1`

```
    match_vector_expr->opt_params_ = $20;
    goto Return1;
Error1:
```

[↑ Back to docs](parser_y_docs.md)

### `Return2`

```
    match_vector_expr->ignore_index_ = true;
    goto Return2;
Error2:
```

[↑ Back to docs](parser_y_docs.md)

### `Return3`

```
    match_vector_expr->opt_params_ = $15;
    goto Return3;
Error3:
```

[↑ Back to docs](parser_y_docs.md)

### `Return4`

```
    match_vector_expr->opt_params_ = $13;
    goto Return4;

```

[↑ Back to docs](parser_y_docs.md)


## S

### `SEARCH`

```
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALOGS CATALOG
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSIO...
```

[↑ Back to docs](parser_y_docs.md)

### `SECOND`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `SECONDS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `SEGMENT`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `SEGMENTS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `SELECT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `SESSION`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `SET`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `SHOW`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `SMALLINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `SNAPSHOT`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `SNAPSHOTS`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `SPARSE`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `SQL`

```

#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE
```

[↑ Back to docs](parser_y_docs.md)

### `SQLLTYPE`

```
#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE

```

[↑ Back to docs](parser_y_docs.md)

### `SQLLTYPE_IS_DECLARED`

```
#define SQLLTYPE SQL_LTYPE
#define SQLLTYPE_IS_DECLARED 1

```

[↑ Back to docs](parser_y_docs.md)

### `SQLSTYPE`

```

#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE
```

[↑ Back to docs](parser_y_docs.md)

### `SQL_LTYPE`

```

struct SQL_LTYPE {
    int first_line;
```

[↑ Back to docs](parser_y_docs.md)

### `STANDALONE`

```
%token SEARCH MATCH MAXSIM QUERY QUERIES FUSION ROWLIMIT
%token ADMIN LEADER FOLLOWER LEARNER CONNECT STANDALONE NODES NODE REMOVE SNAPSHOT SNAPSHOTS ...
```

[↑ Back to docs](parser_y_docs.md)

### `STATEMENT`

```
/*
 * CREATE STATEMENT
 */
```

[↑ Back to docs](parser_y_docs.md)

### `STRING`

```

%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
```

[↑ Back to docs](parser_y_docs.md)

### `SYSTEM`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `SearchExpr`

```
search_clause: SEARCH sub_search_array {
    infinity::SearchExpr* search_expr = new infinity::SearchExpr();
    search_expr->SetExprs($2);
```

[↑ Back to docs](parser_y_docs.md)

### `SelectStatement`

```
    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `SetCmd`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::SetCmd>(infinity::SetScope::kSession, infinity::SetVarTy...
```

[↑ Back to docs](parser_y_docs.md)

### `SetExprs`

```
    infinity::SearchExpr* search_expr = new infinity::SearchExpr();
    search_expr->SetExprs($2);
    $$ = search_expr;
```

[↑ Back to docs](parser_y_docs.md)

### `SetExtraOptions`

```
    // search options
    match_tensor_expr->SetExtraOptions($12);
    match_tensor_expr->SetOptionalFilter($13);
```

[↑ Back to docs](parser_y_docs.md)

### `SetMetricType`

```
    ParserHelper::ToLower($8);
    match_sparse_expr->SetMetricType($8);

```

[↑ Back to docs](parser_y_docs.md)

### `SetOperatorType`

```

    infinity::SetOperatorType         set_operator_t;

```

[↑ Back to docs](parser_y_docs.md)

### `SetOptParams`

```
    // topn and options
    match_sparse_expr->SetOptParams($10, $18);

```

[↑ Back to docs](parser_y_docs.md)

### `SetOptionalFilter`

```
    match_tensor_expr->SetExtraOptions($12);
    match_tensor_expr->SetOptionalFilter($13);
    $$ = match_tensor_expr.release();
```

[↑ Back to docs](parser_y_docs.md)

### `SetOptions`

```
    $3 = nullptr;
    fusion_expr->SetOptions($5);
    free($5);
```

[↑ Back to docs](parser_y_docs.md)

### `SetQuerySparse`

```
    // search sparse and data type
    match_sparse_expr->SetQuerySparse($6);

```

[↑ Back to docs](parser_y_docs.md)

### `SetQueryTensor`

```
    ParserHelper::ToLower($8);
    match_tensor_expr->SetQueryTensor($8, $6);
    // search method
```

[↑ Back to docs](parser_y_docs.md)

### `SetScope`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::SetCmd>(infinity::SetScope::kSession, infinity::SetVarTy...
```

[↑ Back to docs](parser_y_docs.md)

### `SetSearchColumn`

```
    // search column
    match_tensor_expr->SetSearchColumn($4);
    // search tensor
```

[↑ Back to docs](parser_y_docs.md)

### `SetSearchMethod`

```
    ParserHelper::ToLower($10);
    match_tensor_expr->SetSearchMethod($10);
    // search options
```

[↑ Back to docs](parser_y_docs.md)

### `SetVarType`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::SetCmd>(infinity::SetScope::kSession, infinity::SetVarTy...
```

[↑ Back to docs](parser_y_docs.md)

### `ShowStatement`

```
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `ShowStmtType`

```
    $$ = new infinity::ShowStatement();
    $$->show_type_ = infinity::ShowStmtType::kDatabases;
}
```

[↑ Back to docs](parser_y_docs.md)

### `SnapshotCmd`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::SnapshotCmd>($3, infinity::SnapshotOp::kCreate, infinity...
```

[↑ Back to docs](parser_y_docs.md)

### `SnapshotOp`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::SnapshotCmd>($3, infinity::SnapshotOp::kCreate, infinity...
```

[↑ Back to docs](parser_y_docs.md)

### `SnapshotScope`

```
    $$ = new infinity::CommandStatement();
    $$->command_info_ = std::make_shared<infinity::SnapshotCmd>($3, infinity::SnapshotOp::kCreate, infinity...
```

[↑ Back to docs](parser_y_docs.md)

### `Store`

```
    } else {
        // Store the expression for later evaluation during execution
        match_vector_expr->query_embedding_expr_.reset($6);
```

[↑ Back to docs](parser_y_docs.md)

### `SubqueryExpr`

```
| '(' select_without_paren ')' {
    infinity::SubqueryExpr* subquery_expr = new infinity::SubqueryExpr();
    subquery_expr->subquery_type_ = infinit...
```

[↑ Back to docs](parser_y_docs.md)

### `SubqueryReference`

```
| '(' select_statement ')' table_alias {
    infinity::SubqueryReference* subquery_reference = new infinity::SubqueryReference();
    subquery_referen...
```

[↑ Back to docs](parser_y_docs.md)

### `SubqueryType`

```
    infinity::SubqueryExpr* subquery_expr = new infinity::SubqueryExpr();
    subquery_expr->subquery_type_ = infinity::SubqueryType::kScalar;
    sub...
```

[↑ Back to docs](parser_y_docs.md)


## T

### `TABLE`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `TABLES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `TASKS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `TENSOR`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `TENSORARRAY`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `TEXT`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `THEN`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `TIME`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `TIMESTAMP`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `TINYINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `TODO`

```
}
// TODO shenyushi 4: should support default index name if the name does not exist
/* CREATE INDEX [[IF NOT EXISTS] index_name] ON table_name (column...
```

[↑ Back to docs](parser_y_docs.md)

### `TRANSACTION`

```
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AND OR EXTRACT LIKE
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBA...
```

[↑ Back to docs](parser_y_docs.md)

### `TRANSACTIONS`

```
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AND OR EXTRACT LIKE
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBA...
```

[↑ Back to docs](parser_y_docs.md)

### `TRUE`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `TUPLE`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `TableAlias`

```
    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                jo...
```

[↑ Back to docs](parser_y_docs.md)

### `TableConstraint`

```
    std::vector<std::string>*         identifier_array_t;
    infinity::TableConstraint*        table_constraint_t;

```

[↑ Back to docs](parser_y_docs.md)

### `TableElement`

```

    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
```

[↑ Back to docs](parser_y_docs.md)

### `TableElementType`

```
    for (infinity::TableElement*& element : *$6) {
        if(element->type_ == infinity::TableElementType::kColumn) {
            create_table_info->...
```

[↑ Back to docs](parser_y_docs.md)

### `TableName`

```

    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
```

[↑ Back to docs](parser_y_docs.md)

### `TableRefType`

```
    infinity::CrossProductReference* cross_product_ref = nullptr;
    if($1->type_ == infinity::TableRefType::kCrossProduct) {
        cross_product_r...
```

[↑ Back to docs](parser_y_docs.md)

### `TableReference`

```

    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
```

[↑ Back to docs](parser_y_docs.md)

### `TimeUnit`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kInterval);
    const_expr->interval_type_ = infinity::Time...
```

[↑ Back to docs](parser_y_docs.md)

### `ToLower`

```

    ParserHelper::ToLower($4);
    create_schema_info->schema_name_ = $4;
```

[↑ Back to docs](parser_y_docs.md)

### `ToString`

```
            if(expr->type_ != infinity::ParsedExprType::kConstant) {
                yyerror(&yyloc, scanner, result, ("Value list has non-constant ex...
```

[↑ Back to docs](parser_y_docs.md)


## U

### `UNION`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `UNIQUE`

```
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BIT TEXT
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token...
```

[↑ Back to docs](parser_y_docs.md)

### `UNSIGNED`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `UPDATE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT ADD RENAME DUMP
%token EXCEPT ...
```

[↑ Back to docs](parser_y_docs.md)

### `USE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](parser_y_docs.md)

### `USING`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `UUID`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME FLOAT16 BFLOAT16 UNSIGNED
%token TIMES...
```

[↑ Back to docs](parser_y_docs.md)

### `Unknown`

```
        delete $$;
        yyerror(&yyloc, scanner, result, "Unknown file format");
        YYERROR;
```

[↑ Back to docs](parser_y_docs.md)

### `UpdateExpr`

```

    infinity::UpdateExpr*             update_expr_t;
    std::vector<infinity::UpdateExpr*>*    update_expr_array_t;
```

[↑ Back to docs](parser_y_docs.md)

### `UpdateStatement`

```
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
```

[↑ Back to docs](parser_y_docs.md)

### `UseCmd`

```
    ParserHelper::ToLower($2);
    $$->command_info_ = std::make_shared<infinity::UseCmd>($2);
    free($2);
```

[↑ Back to docs](parser_y_docs.md)

### `Using`

```
};
/* Using column name to JOIN
| table_reference_unit join_type JOIN table_reference_name USING '(' column_name ')' {
```

[↑ Back to docs](parser_y_docs.md)


## V

### `VALUES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `VARCHAR`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER HIGHLIGHT CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT...
```

[↑ Back to docs](parser_y_docs.md)

### `VARIABLE`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `VARIABLES`

```
%token DATA LOG BUFFER TRANSACTIONS TRANSACTION MEMINDEX
%token USING SESSION GLOBAL OFF EXPORT CONFIGS CONFIG PROFILES VARIABLES VARIABLE LOGS CATALO...
```

[↑ Back to docs](parser_y_docs.md)

### `VECTOR`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP
%token ARRAY TUPLE EMBEDDING VECTOR MULTIVECTOR TENSOR SPARSE TENSORARRAY BI...
```

[↑ Back to docs](parser_y_docs.md)

### `VIEW`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOC...
```

[↑ Back to docs](parser_y_docs.md)

### `Value`

```
            if(expr->type_ != infinity::ParsedExprType::kConstant) {
                yyerror(&yyloc, scanner, result, ("Value list has non-constant ex...
```

[↑ Back to docs](parser_y_docs.md)

### `Variable`

```
| CIRCLE { $$ = new infinity::ColumnType{infinity::LogicalType::kCircle, 0, 0, 0, infinity::EmbeddingDataType::kElemInvalid}; }
// Variable types
| VA...
```

[↑ Back to docs](parser_y_docs.md)


## W

### `WHEN`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `WHERE`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES VIEW INDEX TASKS DATABASES SEGMENT SEGMENTS BLOCK BLOCKS COLUMN COLUMNS INDEXES CHUNK CHUNKS SYSTE...
```

[↑ Back to docs](parser_y_docs.md)

### `WITH`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](parser_y_docs.md)

### `WhenThen`

```

    std::vector<infinity::WhenThen*>*     case_check_array_t;

```

[↑ Back to docs](parser_y_docs.md)

### `WithExpr`

```

    infinity::WithExpr*               with_expr_t;
    std::vector<infinity::WithExpr*>*      with_expr_list_t;
```

[↑ Back to docs](parser_y_docs.md)

### `Wunused`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](parser_y_docs.md)


## Y

### `YEAR`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `YEARS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS DEFAULT COMMENT IGNORE
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS...
```

[↑ Back to docs](parser_y_docs.md)

### `YYERROR`

```
        yyerror(&yyloc, scanner, result, "Empty database name is given.");
        YYERROR;
    }
```

[↑ Back to docs](parser_y_docs.md)

### `YYLTYPE`

```

void yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg);
%}
```

[↑ Back to docs](parser_y_docs.md)

### `YYSTYPE`

```

#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE
```

[↑ Back to docs](parser_y_docs.md)

### `YY_USER_ACTION`

```

#define YY_USER_ACTION \
    yylloc->first_line = yylloc->last_line;      \
```

[↑ Back to docs](parser_y_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
