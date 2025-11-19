# Keywords Index: expression_parser.y

**Source:** `src/parser/expression_parser.y`
**Total Keywords:** 360

---


## A

### `ALL`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ALTER`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ANALYZE`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `AND`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ASC`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `AST`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `Avoid`

```
%code{
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](expression_parser_y_docs.md)

### `action`

```
%locations
%initial-action {
  // Initialize
```

[↑ Back to docs](expression_parser_y_docs.md)

### `alias_`

```
    ParserHelper::ToLower($3);
    $$->alias_ = $3;
    free($3);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `and`

```

%type <expr_t>                  expr expr_alias column_expr function_expr operand
%type <expr_t>                  in_expr between_expr
```

[↑ Back to docs](expression_parser_y_docs.md)

### `api`

```

%define api.pure full

```

[↑ Back to docs](expression_parser_y_docs.md)

### `arguments_`

```
    free($1);
    func_expr->arguments_ = nullptr;
    $$ = func_expr;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `array`

```
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `auto`

```
    if (($$) != nullptr) {
        for (auto ptr : *($$)) {
            delete ptr;
```

[↑ Back to docs](expression_parser_y_docs.md)


## B

### `BETWEEN`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BIGINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BIT`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BITMAP`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BLOB`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BLOCK`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BLOCKS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BOOLEAN`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BOX`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BUFFER`

```
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AND OR EXTRACT LIKE
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS P...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `BetweenExpr`

```
between_expr: operand BETWEEN operand AND operand {
    infinity::BetweenExpr* between_expr = new infinity::BetweenExpr();
    between_expr->value_ = ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `between_expr`

```
%type <expr_t>                  expr expr_alias column_expr function_expr operand
%type <expr_t>                  in_expr between_expr
%type <expr_t> ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `bool`

```
%union {
    bool    bool_value;
    char*   str_value;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `bool_value`

```
%union {
    bool    bool_value;
    char*   str_value;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `bool_value_`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kBoolean);
    const_expr->bool_value_ = true;
    $$ = con...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `but`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)


## C

### `CASE`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `CAST`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `CIRCLE`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `COLLECTION`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `COLUMNS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `COMPACT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `CONFIGS`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `COPY`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `CREATE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `CROSS`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ColumnExpr`

```
column_expr : IDENTIFIER {
    infinity::ColumnExpr* column_expr = new infinity::ColumnExpr();
    ParserHelper::ToLower($1);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ConstantExpr`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `char`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `code`

```

%code requires {

```

[↑ Back to docs](expression_parser_y_docs.md)

### `column`

```
#include "expression_parser_result.h"
#include "definition/column_def.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `column_def`

```
#include "expression_parser_result.h"
#include "definition/column_def.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `column_expr`

```

%type <expr_t>                  expr expr_alias column_expr function_expr operand
%type <expr_t>                  in_expr between_expr
```

[↑ Back to docs](expression_parser_y_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `conjunction_expr`

```
%type <expr_t>                  in_expr between_expr
%type <expr_t>                  conjunction_expr
%type <expr_t>                  match_expr query...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `const`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `const_expr`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `const_expr_t`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `constant_expr`

```
%type <expr_t>                  match_expr query_expr fusion_expr
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>    ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `counter`

```
%code{
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](expression_parser_y_docs.md)


## D

### `DATA`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DATABASE`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DATABASES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DATE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DATETIME`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DAY`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DAYS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DECIMAL`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DELETE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DELIMITER`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DESC`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DISTINCT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DOUBLE`

```
%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
%token <long_value>             LONG_VALUE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DOUBLE_VALUE`

```
%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
%token <long_value>             LONG_VALUE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `DROP`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `date_value_`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kDate);
    const_expr->date_value_ = $2;
    $$ = const_ex...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `day`

```
        func_expr->arguments_ = new std::vector<infinity::ParsedExpr*>();
    } else if(strcmp($3, "day") == 0) {
        func_expr->func_name_ = "ext...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `decimal_info`

```
#include "definition/column_def.h"
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `defined`

```
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `definition`

```
#include "expression_parser_result.h"
#include "definition/column_def.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `delete`

```
        for (auto ptr : *($$)) {
            delete ptr;
        }
```

[↑ Back to docs](expression_parser_y_docs.md)

### `destroy`

```
%destructor {
    fprintf(stderr, "destroy expression array\n");
    if (($$) != nullptr) {
```

[↑ Back to docs](expression_parser_y_docs.md)

### `destructor`

```

%destructor {
    fprintf(stderr, "destroy expression array\n");
```

[↑ Back to docs](expression_parser_y_docs.md)

### `diagnostic`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `distinct_`

```
    func_expr->arguments_ = $4;
    func_expr->distinct_ = true;
    $$ = func_expr;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `double`

```
    char*   str_value;
    double  double_value;
    int64_t long_value;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `double_array_`

```
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>            long_array_expr unclosed_long_array_expr double_array_expr...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `double_array_expr`

```
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>            long_array_expr unclosed_long_array_expr double_array_expr...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `double_value`

```
    char*   str_value;
    double  double_value;
    int64_t long_value;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `double_value_`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kDouble);
    const_expr->double_value_ = $1;
    $$ = cons...
```

[↑ Back to docs](expression_parser_y_docs.md)


## E

### `ELSE`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EMBEDDING`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `END`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EQUAL`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXCEPT`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMIZ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXECUTE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXISTS`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXPLAIN`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXPORT`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXPRESSION`

```

#define YYSTYPE EXPRESSIONSTYPE
#define YYLTYPE EXPRESSIONLTYPE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXPRESSIONLTYPE`

```
#define YYSTYPE EXPRESSIONSTYPE
#define YYLTYPE EXPRESSIONLTYPE

```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXPRESSIONLTYPE_IS_DECLARED`

```
#define EXPRESSIONLTYPE EXPRESSION_LTYPE
#define EXPRESSIONLTYPE_IS_DECLARED 1

```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXPRESSIONSTYPE`

```

#define YYSTYPE EXPRESSIONSTYPE
#define YYLTYPE EXPRESSIONLTYPE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXPRESSION_LTYPE`

```

struct EXPRESSION_LTYPE {
    int first_line;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `EXTRACT`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `Error`

```
expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg) {
    if(result->IsError()) return ;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `ExpressionParserResult`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `else`

```
            yylloc->last_column = 0;                \
        } else {                                  \
            yylloc->last_column++;          ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `embedding_info`

```
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"

```

[↑ Back to docs](expression_parser_y_docs.md)

### `emplace_back`

```
    $$ = new std::vector<infinity::ParsedExpr*>();
    $$->emplace_back($1);
}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](expression_parser_y_docs.md)

### `error`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `error_message_`

```

    result->error_message_ = std::string(msg) + ", " + std::to_string(llocp->first_column);
	fprintf(stderr, "Error: %s, %d:%d\n", msg, llocp->first_...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expr`

```
%{
#include "expression_parser.h"
#include "expression_lexer.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expr_alias`

```

%type <expr_t>                  expr expr_alias column_expr function_expr operand
%type <expr_t>                  in_expr between_expr
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expr_array`

```
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expr_array_t`

```
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expr_t`

```

    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expression`

```
%{
#include "expression_parser.h"
#include "expression_lexer.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expression_lexer`

```
#include "expression_parser.h"
#include "expression_lexer.h"
#include "parser_helper.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expression_parser`

```
%{
#include "expression_parser.h"
#include "expression_lexer.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expression_parser_result`

```
#include "expression.h"
#include "expression_parser_result.h"
#include "definition/column_def.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `expressionerror`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `exprs_ptr_`

```
input_pattern : expr_array {
    result->exprs_ptr_ = $1;
};
```

[↑ Back to docs](expression_parser_y_docs.md)

### `extract_day`

```
    } else if(strcmp($3, "day") == 0) {
        func_expr->func_name_ = "extract_day";
        func_expr->arguments_ = new std::vector<infinity::Parse...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `extract_hour`

```
    } else if(strcmp($3, "hour") == 0) {
        func_expr->func_name_ = "extract_hour";
        func_expr->arguments_ = new std::vector<infinity::Par...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `extract_minute`

```
    } else if(strcmp($3, "minute") == 0) {
        func_expr->func_name_ = "extract_minute";
        func_expr->arguments_ = new std::vector<infinity:...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `extract_month`

```
    } else if(strcmp($3, "month") == 0) {
        func_expr->func_name_ = "extract_month";
        func_expr->arguments_ = new std::vector<infinity::P...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `extract_second`

```
    } else if(strcmp($3, "second") == 0) {
        func_expr->func_name_ = "extract_second";
        func_expr->arguments_ = new std::vector<infinity:...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `extract_year`

```
    if(strcmp($3, "year") == 0) {
        func_expr->func_name_ = "extract_year";
        func_expr->arguments_ = new std::vector<infinity::ParsedExpr...
```

[↑ Back to docs](expression_parser_y_docs.md)


## F

### `FALSE`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FLOAT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FLUSH`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMIZ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FORMAT`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FRAGMENT`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FROM`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FULL`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FUSION`

```
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION

```

[↑ Back to docs](expression_parser_y_docs.md)

### `FunctionExpr`

```
function_expr : IDENTIFIER '(' ')' {
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    ParserHelper::ToLower($1);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `FusionExpr`

```
fusion_expr : FUSION '(' STRING ')' {
    infinity::FusionExpr* fusion_expr = new infinity::FusionExpr();
    fusion_expr->method_ = std::string($3);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `false`

```
| operand NOT IN '(' expr_array ')' {
    infinity::InExpr* in_expr = new infinity::InExpr(false);
    in_expr->left_ = $1;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `fields_`

```
    infinity::MatchExpr* match_expr = new infinity::MatchExpr();
    match_expr->fields_ = std::string($3);
    match_expr->matching_text_ = std::stri...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `first_column`

```
    int first_line;
    int first_column;
    int last_line;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `first_line`

```
struct EXPRESSION_LTYPE {
    int first_line;
    int first_column;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `for`

```
    yylloc->first_column = yylloc->last_column;  \
    for(int i = 0; yytext[i] != '\0'; ++ i) {   \
        yylloc->total_column++;                  ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `format`

```
        delete func_expr;
        expressionerror(&yyloc, scanner, result, "Invalid column expression format");
        YYERROR;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `fprintf`

```
%destructor {
    fprintf(stderr, "destroy expression array\n");
    if (($$) != nullptr) {
```

[↑ Back to docs](expression_parser_y_docs.md)

### `free`

```
    $$->alias_ = $3;
    free($3);
}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `full`

```

%define api.pure full

```

[↑ Back to docs](expression_parser_y_docs.md)

### `func_expr`

```
function_expr : IDENTIFIER '(' ')' {
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    ParserHelper::ToLower($1);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `func_name_`

```
    ParserHelper::ToLower($1);
    func_expr->func_name_ = $1;
    free($1);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `function_expr`

```

%type <expr_t>                  expr expr_alias column_expr function_expr operand
%type <expr_t>                  in_expr between_expr
```

[↑ Back to docs](expression_parser_y_docs.md)

### `fusion_expr`

```
%type <expr_t>                  conjunction_expr
%type <expr_t>                  match_expr query_expr fusion_expr
%type <const_expr_t>            con...
```

[↑ Back to docs](expression_parser_y_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `GLOBAL`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `GREATER_EQ`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `GROUP`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)


## H

### `HAVING`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `HEADER`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `HOUR`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `HOURS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `HUGEINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `high`

```
/*
 * Operator precedence, low to high
 */
```

[↑ Back to docs](expression_parser_y_docs.md)

### `hour`

```
        func_expr->arguments_ = new std::vector<infinity::ParsedExpr*>();
    } else if(strcmp($3, "hour") == 0) {
        func_expr->func_name_ = "ex...
```

[↑ Back to docs](expression_parser_y_docs.md)


## I

### `IDENTIFIER`

```

%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INDEX`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INDEXES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INNER`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INSERT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INTEGER`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INTERSECT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INTERVAL`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `INTO`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `InExpr`

```
in_expr: operand IN '(' expr_array ')' {
    infinity::InExpr* in_expr = new infinity::InExpr(true);
    in_expr->left_ = $1;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `Initialize`

```
%initial-action {
  // Initialize
  @$.first_column = 0;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `Invalid`

```
        delete func_expr;
        expressionerror(&yyloc, scanner, result, "Invalid column expression format");
        YYERROR;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `IsError`

```
expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg) {
    if(result->IsError()) return ;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ignored`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `in_expr`

```
%type <expr_t>                  expr expr_alias column_expr function_expr operand
%type <expr_t>                  in_expr between_expr
%type <expr_t> ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `include`

```
%{
#include "expression_parser.h"
#include "expression_lexer.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `infinity`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `info`

```
#include "definition/column_def.h"
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `initial`

```
%locations
%initial-action {
  // Initialize
```

[↑ Back to docs](expression_parser_y_docs.md)

### `input_pattern`

```

input_pattern : expr_array {
    result->exprs_ptr_ = $1;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `int`

```
struct EXPRESSION_LTYPE {
    int first_line;
    int first_column;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `int64_t`

```
    double  double_value;
    int64_t long_value;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `integer_value_`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kInteger);
    const_expr->integer_value_ = $1;
    $$ = co...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `interval_expr`

```
%type <expr_t>                  match_expr query_expr fusion_expr
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>    ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `interval_type_`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kInterval);
    const_expr->interval_type_ = infinity::Time...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `is_not_null`

```
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    func_expr->func_name_ = "is_not_null";
    func_expr->arguments_ = new std::...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `is_null`

```
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    func_expr->func_name_ = "is_null";
    func_expr->arguments_ = new std::vect...
```

[↑ Back to docs](expression_parser_y_docs.md)


## J

### `JOIN`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)


## K

### `KEY`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP EMBEDDING VECTOR BIT SPARSE
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRU...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `KNN`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `keywords`

```

/* EXPRESSION keywords */

```

[↑ Back to docs](expression_parser_y_docs.md)


## L

### `LEFT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LESS_EQ`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LIKE`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LIMIT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LINE`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LOG`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LOGICAL`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LONG_VALUE`

```
%token <double_value>           DOUBLE_VALUE
%token <long_value>             LONG_VALUE

```

[↑ Back to docs](expression_parser_y_docs.md)

### `LSEG`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `LiteralType`

```
constant_expr: STRING {
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kString);
    const_expr->str_value...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `last_column`

```
    int last_line;
    int last_column;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `last_line`

```
    int first_column;
    int last_line;
    int last_column;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `left`

```

%left       OR
%left       AND
```

[↑ Back to docs](expression_parser_y_docs.md)

### `left_`

```
    infinity::InExpr* in_expr = new infinity::InExpr(true);
    in_expr->left_ = $1;
    in_expr->arguments_ = $4;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `lex`

```
#include "expression_parser.h"
#include "expression_lexer.h"
#include "parser_helper.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `lexer`

```
#include "expression_parser.h"
#include "expression_lexer.h"
#include "parser_helper.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `like`

```
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    func_expr->func_name_ = "like";
    func_expr->arguments_ = new std::vector<...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `llocp`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `locations`

```

%locations
%initial-action {
```

[↑ Back to docs](expression_parser_y_docs.md)

### `long_array_`

```
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>            long_array_expr unclosed_long_array_expr double_array_expr...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `long_array_expr`

```
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>            long_array_expr unclosed_long_array_expr double_array_expr...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `long_value`

```
    double  double_value;
    int64_t long_value;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `low`

```
/*
 * Operator precedence, low to high
 */
```

[↑ Back to docs](expression_parser_y_docs.md)

### `lower_bound_`

```
    between_expr->value_ = $1;
    between_expr->lower_bound_ = $3;
    between_expr->upper_bound_ = $5;
```

[↑ Back to docs](expression_parser_y_docs.md)


## M

### `MATCH`

```
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION

```

[↑ Back to docs](expression_parser_y_docs.md)

### `MINUTE`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `MINUTES`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `MONTH`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `MONTHS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `MatchExpr`

```
match_expr : MATCH '(' STRING ',' STRING ')' {
    infinity::MatchExpr* match_expr = new infinity::MatchExpr();
    match_expr->fields_ = std::string(...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `match_expr`

```
%type <expr_t>                  conjunction_expr
%type <expr_t>                  match_expr query_expr fusion_expr
%type <const_expr_t>            con...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `matching_text_`

```
    match_expr->fields_ = std::string($3);
    match_expr->matching_text_ = std::string($5);
    free($3);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `method_`

```
    infinity::FusionExpr* fusion_expr = new infinity::FusionExpr();
    fusion_expr->method_ = std::string($3);
    free($3);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `minute`

```
        func_expr->arguments_ = new std::vector<infinity::ParsedExpr*>();
    } else if(strcmp($3, "minute") == 0) {
        func_expr->func_name_ = "...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `month`

```
        func_expr->arguments_ = new std::vector<infinity::ParsedExpr*>();
    } else if(strcmp($3, "month") == 0) {
        func_expr->func_name_ = "e...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `msg`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)


## N

### `NATURAL`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `NOT`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `NOT_EQ`

```
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUAL NOT_EQ LESS_EQ GREATER_EQ BETWEEN AN...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `NULLABLE`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP EMBEDDING VECTOR BIT SPARSE
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRU...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `NUMBER`

```

%token NUMBER

```

[↑ Back to docs](expression_parser_y_docs.md)

### `names_`

```
    ParserHelper::ToLower($1);
    column_expr->names_.emplace_back($1);
    free($1);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `new`

```
expr_array : expr_alias {
    $$ = new std::vector<infinity::ParsedExpr*>();
    $$->emplace_back($1);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `nonassoc`

```

%nonassoc   '=' EQUAL NOT_EQ LIKE
%nonassoc   '<' '>' LESS_EQ GREATER_EQ
```

[↑ Back to docs](expression_parser_y_docs.md)

### `nonterminal`

```

/* nonterminal symbol */

```

[↑ Back to docs](expression_parser_y_docs.md)

### `not`

```
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    func_expr->func_name_ = "is_not_null";
    func_expr->arguments_ = new std::...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `not_like`

```
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    func_expr->func_name_ = "not_like";
    func_expr->arguments_ = new std::vec...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `nullptr`

```
    fprintf(stderr, "destroy expression array\n");
    if (($$) != nullptr) {
        for (auto ptr : *($$)) {
```

[↑ Back to docs](expression_parser_y_docs.md)


## O

### `OFF`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `OFFSET`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `OPTIMIZE`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMIZ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ORDER`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `OUTER`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `Operator`

```
/*
 * Operator precedence, low to high
 */
```

[↑ Back to docs](expression_parser_y_docs.md)

### `operand`

```

%type <expr_t>                  expr expr_alias column_expr function_expr operand
%type <expr_t>                  in_expr between_expr
```

[↑ Back to docs](expression_parser_y_docs.md)

### `options_text_`

```
    match_expr->matching_text_ = std::string($5);
    match_expr->options_text_ = std::string($7);
    free($3);
```

[↑ Back to docs](expression_parser_y_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PATH`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PHYSICAL`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PIPELINE`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `POINT`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `POLYGON`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PREPARE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PRIMARY`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP EMBEDDING VECTOR BIT SPARSE
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRU...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PROFILE`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PROFILES`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `PROPERTIES`

```
%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMIZ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ParsedExpr`

```

    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ParserHelper`

```
    $$ = $1;
    ParserHelper::ToLower($3);
    $$->alias_ = $3;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `param`

```

    std::vector<void*> parameters;
};
```

[↑ Back to docs](expression_parser_y_docs.md)

### `parameters`

```

    std::vector<void*> parameters;
};
```

[↑ Back to docs](expression_parser_y_docs.md)

### `parse`

```
%{
#include "expression_parser.h"
#include "expression_lexer.h"
```

[↑ Back to docs](expression_parser_y_docs.md)

### `parser_helper`

```
#include "expression_lexer.h"
#include "parser_helper.h"

```

[↑ Back to docs](expression_parser_y_docs.md)

### `pragma`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `precedence`

```
/*
 * Operator precedence, low to high
 */
```

[↑ Back to docs](expression_parser_y_docs.md)

### `prefix`

```

%define api.prefix {expression}

```

[↑ Back to docs](expression_parser_y_docs.md)

### `ptr`

```
    fprintf(stderr, "destroy expression array\n");
    if (($$) != nullptr) {
        for (auto ptr : *($$)) {
```

[↑ Back to docs](expression_parser_y_docs.md)

### `pure`

```

%define api.pure full

```

[↑ Back to docs](expression_parser_y_docs.md)


## Q

### `QUERY`

```
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION

```

[↑ Back to docs](expression_parser_y_docs.md)

### `query_expr`

```
%type <expr_t>                  conjunction_expr
%type <expr_t>                  match_expr query_expr fusion_expr
%type <const_expr_t>            con...
```

[↑ Back to docs](expression_parser_y_docs.md)


## R

### `RAW`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `REAL`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `RIGHT`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `requires`

```

%code requires {

```

[↑ Back to docs](expression_parser_y_docs.md)

### `result`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `return`

```
expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg) {
    if(result->IsError()) return ;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `right`

```
%left       AND
%right      NOT

```

[↑ Back to docs](expression_parser_y_docs.md)


## S

### `SEARCH`

```
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION

```

[↑ Back to docs](expression_parser_y_docs.md)

### `SECOND`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SECONDS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SEGMENT`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SEGMENTS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SELECT`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SESSION`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SET`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SHOW`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SMALLINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SPARSE`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `STATUS`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `STRING`

```

%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `SetOptions`

```
    free($3);
    fusion_expr->SetOptions($5);
    free($5);
```

[↑ Back to docs](expression_parser_y_docs.md)

### `scanner`

```

%lex-param {void *scanner}
%parse-param {void *scanner} {infinity::ExpressionParserResult* result}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `second`

```
        func_expr->arguments_ = new std::vector<infinity::ParsedExpr*>();
    } else if(strcmp($3, "second") == 0) {
        func_expr->func_name_ = "...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `set`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `star_`

```
    infinity::ColumnExpr* column_expr = new infinity::ColumnExpr();
    column_expr->star_ = true;
    $$ = column_expr;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `stderr`

```
%destructor {
    fprintf(stderr, "destroy expression array\n");
    if (($$) != nullptr) {
```

[↑ Back to docs](expression_parser_y_docs.md)

### `str_value`

```
    bool    bool_value;
    char*   str_value;
    double  double_value;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `str_value_`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kString);
    const_expr->str_value_ = $1;
    $$ = const_e...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `strcmp`

```
    ParserHelper::ToLower($3);
    if(strcmp($3, "year") == 0) {
        func_expr->func_name_ = "extract_year";
```

[↑ Back to docs](expression_parser_y_docs.md)

### `string`

```
    int total_column;
    int string_length;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `string_length`

```
    int total_column;
    int string_length;

```

[↑ Back to docs](expression_parser_y_docs.md)

### `struct`

```

struct EXPRESSION_LTYPE {
    int first_line;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `symbol`

```

/* nonterminal symbol */

```

[↑ Back to docs](expression_parser_y_docs.md)


## T

### `TABLE`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `TABLES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `THEN`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `TIME`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `TIMESTAMP`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `TINYINT`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `TRUE`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `TimeUnit`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kInterval);
    const_expr->interval_type_ = infinity::Time...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `ToLower`

```
    $$ = $1;
    ParserHelper::ToLower($3);
    $$->alias_ = $3;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `the`

```
%code{
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](expression_parser_y_docs.md)

### `to_string`

```

    result->error_message_ = std::string(msg) + ", " + std::to_string(llocp->first_column);
	fprintf(stderr, "Error: %s, %d:%d\n", msg, llocp->first_...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `token`

```

%token <str_value>              IDENTIFIER STRING
%token <double_value>           DOUBLE_VALUE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `total_column`

```

    int total_column;
    int string_length;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `trace`

```

%define parse.trace
%define parse.error verbose
```

[↑ Back to docs](expression_parser_y_docs.md)

### `true`

```
    func_expr->arguments_ = $4;
    func_expr->distinct_ = true;
    $$ = func_expr;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `type`

```
#include "definition/column_def.h"
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
```

[↑ Back to docs](expression_parser_y_docs.md)


## U

### `UNION`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `UNIQUE`

```
%token TIMESTAMP UUID POINT LINE LSEG BOX PATH POLYGON CIRCLE BLOB BITMAP EMBEDDING VECTOR BIT SPARSE
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRU...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `UPDATE`

```

%token CREATE SELECT INSERT DROP UPDATE DELETE COPY SET EXPLAIN SHOW ALTER EXECUTE PREPARE UNION ALL INTERSECT COMPACT
%token EXCEPT FLUSH USE OPTIMI...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `USE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](expression_parser_y_docs.md)

### `USING`

```
%token DATA LOG BUFFER
%token KNN USING SESSION GLOBAL OFF EXPORT PROFILE CONFIGS PROFILES STATUS VAR
%token SEARCH MATCH QUERY FUSION
```

[↑ Back to docs](expression_parser_y_docs.md)

### `UUID`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `unclosed_double_array_expr`

```
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>            long_array_expr unclosed_long_array_expr double_array_expr...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `unclosed_long_array_expr`

```
%type <const_expr_t>            constant_expr interval_expr
%type <const_expr_t>            long_array_expr unclosed_long_array_expr double_array_expr...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `union`

```

%union {
    bool    bool_value;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `upper_bound_`

```
    between_expr->lower_bound_ = $3;
    between_expr->upper_bound_ = $5;
    $$ = between_expr;
```

[↑ Back to docs](expression_parser_y_docs.md)


## V

### `VALUES`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `VAR`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `VARCHAR`

```
%token IF NOT EXISTS IN FROM TO WITH DELIMITER FORMAT HEADER CAST END CASE ELSE THEN WHEN
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT V...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `VECTOR`

```
%token BOOLEAN INTEGER INT TINYINT SMALLINT BIGINT HUGEINT VARCHAR FLOAT DOUBLE REAL DECIMAL DATE TIME DATETIME
%token TIMESTAMP UUID POINT LINE LSEG ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `VIEW`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `VIEWS`

```
%token EXCEPT FLUSH USE OPTIMIZE PROPERTIES
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `value_`

```
    infinity::BetweenExpr* between_expr = new infinity::BetweenExpr();
    between_expr->value_ = $1;
    between_expr->lower_bound_ = $3;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `variable`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `vector`

```

    std::vector<void*> parameters;
};
```

[↑ Back to docs](expression_parser_y_docs.md)

### `verbose`

```
%define parse.trace
%define parse.error verbose

```

[↑ Back to docs](expression_parser_y_docs.md)

### `void`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)


## W

### `WHEN`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `WHERE`

```
%token DATABASE TABLE COLLECTION TABLES INTO VALUES AST PIPELINE RAW LOGICAL PHYSICAL FRAGMENT VIEW INDEX ANALYZE VIEWS DATABASES SEGMENT SEGMENTS BLO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `WITH`

```
%token GROUP BY HAVING AS NATURAL JOIN LEFT RIGHT OUTER FULL ON INNER CROSS DISTINCT WHERE ORDER LIMIT OFFSET ASC DESC
%token IF NOT EXISTS IN FROM TO...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `Wunused`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](expression_parser_y_docs.md)

### `warnings`

```
%code{
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](expression_parser_y_docs.md)

### `with`

```
%code{
// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](expression_parser_y_docs.md)


## Y

### `YEAR`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `YEARS`

```
%token PRIMARY KEY UNIQUE NULLABLE IS
%token TRUE FALSE INTERVAL SECOND SECONDS MINUTE MINUTES HOUR HOURS DAY DAYS MONTH MONTHS YEAR YEARS
%token EQUA...
```

[↑ Back to docs](expression_parser_y_docs.md)

### `YYERROR`

```
        expressionerror(&yyloc, scanner, result, "Invalid column expression format");
        YYERROR;
    }
```

[↑ Back to docs](expression_parser_y_docs.md)

### `YYLTYPE`

```

void expressionerror(YYLTYPE * llocp, void* lexer, infinity::ExpressionParserResult* result, const char* msg);
%}
```

[↑ Back to docs](expression_parser_y_docs.md)

### `YYSTYPE`

```

#define YYSTYPE EXPRESSIONSTYPE
#define YYLTYPE EXPRESSIONLTYPE
```

[↑ Back to docs](expression_parser_y_docs.md)

### `YY_USER_ACTION`

```

#define YY_USER_ACTION \
    yylloc->first_line = yylloc->last_line;      \
```

[↑ Back to docs](expression_parser_y_docs.md)

### `year`

```
    ParserHelper::ToLower($3);
    if(strcmp($3, "year") == 0) {
        func_expr->func_name_ = "extract_year";
```

[↑ Back to docs](expression_parser_y_docs.md)

### `yylloc`

```
#define YY_USER_ACTION \
    yylloc->first_line = yylloc->last_line;      \
    yylloc->first_column = yylloc->last_column;  \
```

[↑ Back to docs](expression_parser_y_docs.md)

### `yyloc`

```
        delete func_expr;
        expressionerror(&yyloc, scanner, result, "Invalid column expression format");
        YYERROR;
```

[↑ Back to docs](expression_parser_y_docs.md)

### `yytext`

```
    yylloc->first_column = yylloc->last_column;  \
    for(int i = 0; yytext[i] != '\0'; ++ i) {   \
        yylloc->total_column++;                  ...
```

[↑ Back to docs](expression_parser_y_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
