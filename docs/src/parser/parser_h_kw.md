# Keywords Index: parser.h

**Source:** `src/parser/parser.h`
**Total Keywords:** 500

---


## A

### `ADD`

```
    COMPACT = 278,
    ADD = 279,
    RENAME = 280,
```

[↑ Back to docs](parser_h_docs.md)

### `ADMIN`

```
    ROWLIMIT = 440,
    ADMIN = 441,
    LEADER = 442,
```

[↑ Back to docs](parser_h_docs.md)

### `ALL`

```
    UNION = 275,
    ALL = 276,
    INTERSECT = 277,
```

[↑ Back to docs](parser_h_docs.md)

### `ALLOCATION`

```
    MEMORY = 460,
    ALLOCATION = 461,
    HISTORY = 462,
```

[↑ Back to docs](parser_h_docs.md)

### `ALTER`

```
    SHOW = 271,
    ALTER = 272,
    EXECUTE = 273,
```

[↑ Back to docs](parser_h_docs.md)

### `AND`

```
    BETWEEN = 410,
    AND = 411,
    OR = 412,
```

[↑ Back to docs](parser_h_docs.md)

### `ANY`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_h_docs.md)

### `ARRAY`

```
    BITMAP = 372,
    ARRAY = 373,
    TUPLE = 374,
```

[↑ Back to docs](parser_h_docs.md)

### `ASC`

```
    OFFSET = 324,
    ASC = 325,
    DESC = 326,
```

[↑ Back to docs](parser_h_docs.md)

### `AdminStatement`

```
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `AlterStatement`

```
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `Alternatively`

```
   parser generator using the skeleton or a modified version thereof
   as a parser skeleton.  Alternatively, if you modify or redistribute
   the par...
```

[↑ Back to docs](parser_h_docs.md)

### `added`

```

   This special exception was added by the Free Software Foundation in
   version 2.2 of Bison.  */
```

[↑ Back to docs](parser_h_docs.md)

### `admin_statement`

```
#include "statement/compact_statement.h"
#include "statement/admin_statement.h"
#include "statement/check_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `admin_stmt`

```
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `all`

```
/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
   under te...
```

[↑ Back to docs](parser_h_docs.md)

### `along`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)

### `alter_statement`

```
#include "parser_result.h"
#include "statement/alter_statement.h"
#include "statement/copy_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `alter_stmt`

```
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `and`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `any`

```
   the Free Software Foundation, either version 3 of the License, or
   (at your option) any later version.

```

[↑ Back to docs](parser_h_docs.md)

### `are`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_h_docs.md)


## B

### `BETWEEN`

```
    GREATER_EQ = 409,
    BETWEEN = 410,
    AND = 411,
```

[↑ Back to docs](parser_h_docs.md)

### `BFLOAT16`

```
    FLOAT16 = 359,
    BFLOAT16 = 360,
    UNSIGNED = 361,
```

[↑ Back to docs](parser_h_docs.md)

### `BIGINT`

```
    SMALLINT = 348,
    BIGINT = 349,
    HUGEINT = 350,
```

[↑ Back to docs](parser_h_docs.md)

### `BIT`

```
    BLOB = 371,
    BITMAP = 372,
    ARRAY = 373,
```

[↑ Back to docs](parser_h_docs.md)

### `BITMAP`

```
    BLOB = 371,
    BITMAP = 372,
    ARRAY = 373,
```

[↑ Back to docs](parser_h_docs.md)

### `BLOB`

```
    CIRCLE = 370,
    BLOB = 371,
    BITMAP = 372,
```

[↑ Back to docs](parser_h_docs.md)

### `BLOCK`

```
    SEGMENTS = 298,
    BLOCK = 299,
    BLOCKS = 300,
```

[↑ Back to docs](parser_h_docs.md)

### `BLOCKS`

```
    BLOCK = 299,
    BLOCKS = 300,
    COLUMN = 301,
```

[↑ Back to docs](parser_h_docs.md)

### `BOOLEAN`

```
    WHEN = 343,
    BOOLEAN = 344,
    INTEGER = 345,
```

[↑ Back to docs](parser_h_docs.md)

### `BOX`

```
    LSEG = 366,
    BOX = 367,
    PATH = 368,
```

[↑ Back to docs](parser_h_docs.md)

### `BUFFER`

```
    LOG = 416,
    BUFFER = 417,
    TRANSACTIONS = 418,
```

[↑ Back to docs](parser_h_docs.md)

### `BaseStatement`

```

    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `BaseTableReference`

```

    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
```

[↑ Back to docs](parser_h_docs.md)

### `Bison`

```
/* A Bison parser, made by GNU Bison 3.5.1.  */

```

[↑ Back to docs](parser_h_docs.md)

### `base_stmt`

```

    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `base_table_reference`

```
#include "statement/check_statement.h"
#include "table_reference/base_table_reference.h"
#include "table_reference/join_reference.h"
```

[↑ Back to docs](parser_h_docs.md)

### `blocks`

```
#endif
/* "%code requires" blocks.  */
#line 9 "parser.y"
```

[↑ Back to docs](parser_h_docs.md)

### `bool`

```

    bool    bool_value;
    char*   str_value;
```

[↑ Back to docs](parser_h_docs.md)

### `bool_value`

```

    bool    bool_value;
    char*   str_value;
```

[↑ Back to docs](parser_h_docs.md)

### `but`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)


## C

### `CACHE`

```
    RESTORE = 453,
    CACHES = 454,
    CACHE = 455,
```

[↑ Back to docs](parser_h_docs.md)

### `CACHES`

```
    RESTORE = 453,
    CACHES = 454,
    CACHE = 455,
```

[↑ Back to docs](parser_h_docs.md)

### `CASE`

```
    END = 339,
    CASE = 340,
    ELSE = 341,
```

[↑ Back to docs](parser_h_docs.md)

### `CAST`

```
    HIGHLIGHT = 337,
    CAST = 338,
    END = 339,
```

[↑ Back to docs](parser_h_docs.md)

### `CATALOG`

```
    LOGS = 431,
    CATALOGS = 432,
    CATALOG = 433,
```

[↑ Back to docs](parser_h_docs.md)

### `CATALOGS`

```
    LOGS = 431,
    CATALOGS = 432,
    CATALOG = 433,
```

[↑ Back to docs](parser_h_docs.md)

### `CHECK`

```
    HISTORY = 462,
    CHECK = 463,
    CLEAN = 464,
```

[↑ Back to docs](parser_h_docs.md)

### `CHECKPOINT`

```
    CLEAN = 464,
    CHECKPOINT = 465,
    IMPORT = 466,
```

[↑ Back to docs](parser_h_docs.md)

### `CHUNK`

```
    INDEXES = 303,
    CHUNK = 304,
    CHUNKS = 305,
```

[↑ Back to docs](parser_h_docs.md)

### `CHUNKS`

```
    CHUNK = 304,
    CHUNKS = 305,
    SYSTEM = 306,
```

[↑ Back to docs](parser_h_docs.md)

### `CIRCLE`

```
    POLYGON = 369,
    CIRCLE = 370,
    BLOB = 371,
```

[↑ Back to docs](parser_h_docs.md)

### `CLEAN`

```
    CHECK = 463,
    CLEAN = 464,
    CHECKPOINT = 465,
```

[↑ Back to docs](parser_h_docs.md)

### `COLLECTION`

```
    TABLE = 288,
    COLLECTION = 289,
    TABLES = 290,
```

[↑ Back to docs](parser_h_docs.md)

### `COLUMN`

```
    BLOCKS = 300,
    COLUMN = 301,
    COLUMNS = 302,
```

[↑ Back to docs](parser_h_docs.md)

### `COLUMNS`

```
    COLUMN = 301,
    COLUMNS = 302,
    INDEXES = 303,
```

[↑ Back to docs](parser_h_docs.md)

### `COMMENT`

```
    DEFAULT = 388,
    COMMENT = 389,
    IGNORE = 390,
```

[↑ Back to docs](parser_h_docs.md)

### `COMPACT`

```
    INTERSECT = 277,
    COMPACT = 278,
    ADD = 279,
```

[↑ Back to docs](parser_h_docs.md)

### `CONFIG`

```
    EXPORT = 425,
    CONFIGS = 426,
    CONFIG = 427,
```

[↑ Back to docs](parser_h_docs.md)

### `CONFIGS`

```
    EXPORT = 425,
    CONFIGS = 426,
    CONFIG = 427,
```

[↑ Back to docs](parser_h_docs.md)

### `CONNECT`

```
    LEARNER = 444,
    CONNECT = 445,
    STANDALONE = 446,
```

[↑ Back to docs](parser_h_docs.md)

### `COPY`

```
    DELETE = 267,
    COPY = 268,
    SET = 269,
```

[↑ Back to docs](parser_h_docs.md)

### `CREATE`

```
    LONG_VALUE = 261,
    CREATE = 262,
    SELECT = 263,
```

[↑ Back to docs](parser_h_docs.md)

### `CROSS`

```
    INNER = 318,
    CROSS = 319,
    DISTINCT = 320,
```

[↑ Back to docs](parser_h_docs.md)

### `CheckStatement`

```
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;

```

[↑ Back to docs](parser_h_docs.md)

### `ColumnDef`

```
    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableEl...
```

[↑ Back to docs](parser_h_docs.md)

### `ColumnType`

```
    infinity::ColumnDef*              table_column_t;
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::...
```

[↑ Back to docs](parser_h_docs.md)

### `CommandStatement`

```
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `CompactStatement`

```
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `ConstantExpr`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](parser_h_docs.md)

### `ConstraintType`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_h_docs.md)

### `CopyOption`

```
    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;
```

[↑ Back to docs](parser_h_docs.md)

### `CopyStatement`

```
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `Copyright`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_h_docs.md)

### `CreateStatement`

```
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `can`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `case_check_array_t`

```

    std::vector<infinity::WhenThen*>*     case_check_array_t;

```

[↑ Back to docs](parser_h_docs.md)

### `cause`

```
   the parser skeleton itself, you may (at your option) remove this
   special exception, which will cause the skeleton and the resulting
   Bison out...
```

[↑ Back to docs](parser_h_docs.md)

### `char`

```
    bool    bool_value;
    char*   str_value;
    double  double_value;
```

[↑ Back to docs](parser_h_docs.md)

### `check_statement`

```
#include "statement/admin_statement.h"
#include "statement/check_statement.h"
#include "table_reference/base_table_reference.h"
```

[↑ Back to docs](parser_h_docs.md)

### `check_stmt`

```
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;

```

[↑ Back to docs](parser_h_docs.md)

### `choice`

```
   part or all of the Bison parser skeleton and distribute that work
   under terms of your choice, so long as that work isn't itself a
   parser gene...
```

[↑ Back to docs](parser_h_docs.md)

### `code`

```
#endif
/* "%code requires" blocks.  */
#line 9 "parser.y"
```

[↑ Back to docs](parser_h_docs.md)

### `column_constraint_t`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_h_docs.md)

### `column_constraints_t`

```
    infinity::ConstraintType          column_constraint_t;
    std::set<infinity::ConstraintType>* column_constraints_t;
    std::vector<std::string>*...
```

[↑ Back to docs](parser_h_docs.md)

### `column_def_array_t`

```
    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableEl...
```

[↑ Back to docs](parser_h_docs.md)

### `column_type_array_t`

```
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::C...
```

[↑ Back to docs](parser_h_docs.md)

### `column_type_t`

```
    infinity::ColumnDef*              table_column_t;
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::...
```

[↑ Back to docs](parser_h_docs.md)

### `command_statement`

```
#include "statement/update_statement.h"
#include "statement/command_statement.h"
#include "statement/compact_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `command_stmt`

```
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `compact_statement`

```
#include "statement/command_statement.h"
#include "statement/compact_statement.h"
#include "statement/admin_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `compact_stmt`

```
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](parser_h_docs.md)

### `const_expr_t`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](parser_h_docs.md)

### `contains`

```

/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](parser_h_docs.md)

### `copy`

```

   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */
```

[↑ Back to docs](parser_h_docs.md)

### `copy_option_array`

```
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;

```

[↑ Back to docs](parser_h_docs.md)

### `copy_option_t`

```
    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;
```

[↑ Back to docs](parser_h_docs.md)

### `copy_statement`

```
#include "statement/alter_statement.h"
#include "statement/copy_statement.h"
#include "statement/create_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `copy_stmt`

```
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `create`

```

/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](parser_h_docs.md)

### `create_statement`

```
#include "statement/copy_statement.h"
#include "statement/create_statement.h"
#include "statement/delete_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `create_stmt`

```
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `cross_product_reference`

```
#include "table_reference/join_reference.h"
#include "table_reference/cross_product_reference.h"
#include "table_reference/table_reference.h"
```

[↑ Back to docs](parser_h_docs.md)


## D

### `DATA`

```
    PROPERTIES = 286,
    DATABASE = 287,
    TABLE = 288,
```

[↑ Back to docs](parser_h_docs.md)

### `DATABASE`

```
    PROPERTIES = 286,
    DATABASE = 287,
    TABLE = 288,
```

[↑ Back to docs](parser_h_docs.md)

### `DATABASES`

```
    TASKS = 295,
    DATABASES = 296,
    SEGMENT = 297,
```

[↑ Back to docs](parser_h_docs.md)

### `DATE`

```
    DROP = 265,
    UPDATE = 266,
    DELETE = 267,
```

[↑ Back to docs](parser_h_docs.md)

### `DATETIME`

```
    TIME = 357,
    DATETIME = 358,
    FLOAT16 = 359,
```

[↑ Back to docs](parser_h_docs.md)

### `DAY`

```
    HOURS = 399,
    DAY = 400,
    DAYS = 401,
```

[↑ Back to docs](parser_h_docs.md)

### `DAYS`

```
    DAY = 400,
    DAYS = 401,
    MONTH = 402,
```

[↑ Back to docs](parser_h_docs.md)

### `DECIMAL`

```
    REAL = 354,
    DECIMAL = 355,
    DATE = 356,
```

[↑ Back to docs](parser_h_docs.md)

### `DEFAULT`

```
    IS = 387,
    DEFAULT = 388,
    COMMENT = 389,
```

[↑ Back to docs](parser_h_docs.md)

### `DELETE`

```
    UPDATE = 266,
    DELETE = 267,
    COPY = 268,
```

[↑ Back to docs](parser_h_docs.md)

### `DELIMITER`

```
    WITH = 333,
    DELIMITER = 334,
    FORMAT = 335,
```

[↑ Back to docs](parser_h_docs.md)

### `DESC`

```
    ASC = 325,
    DESC = 326,
    IF = 327,
```

[↑ Back to docs](parser_h_docs.md)

### `DISTINCT`

```
    CROSS = 319,
    DISTINCT = 320,
    WHERE = 321,
```

[↑ Back to docs](parser_h_docs.md)

### `DOUBLE`

```
    STRING = 259,
    DOUBLE_VALUE = 260,
    LONG_VALUE = 261,
```

[↑ Back to docs](parser_h_docs.md)

### `DOUBLE_VALUE`

```
    STRING = 259,
    DOUBLE_VALUE = 260,
    LONG_VALUE = 261,
```

[↑ Back to docs](parser_h_docs.md)

### `DROP`

```
    INSERT = 264,
    DROP = 265,
    UPDATE = 266,
```

[↑ Back to docs](parser_h_docs.md)

### `DUMP`

```
    RENAME = 280,
    DUMP = 281,
    EXCEPT = 282,
```

[↑ Back to docs](parser_h_docs.md)

### `Debug`

```
# define YY_SQL_PARSER_H_INCLUDED
/* Debug traces.  */
#ifndef SQLDEBUG
```

[↑ Back to docs](parser_h_docs.md)

### `DeleteStatement`

```
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `DropStatement`

```
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `define`

```
#ifndef YY_SQL_PARSER_H_INCLUDED
# define YY_SQL_PARSER_H_INCLUDED
/* Debug traces.  */
```

[↑ Back to docs](parser_h_docs.md)

### `defined`

```
#ifndef SQLDEBUG
# if defined YYDEBUG
#if YYDEBUG
```

[↑ Back to docs](parser_h_docs.md)

### `delete_statement`

```
#include "statement/create_statement.h"
#include "statement/delete_statement.h"
#include "statement/drop_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `delete_stmt`

```
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `details`

```
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

```

[↑ Back to docs](parser_h_docs.md)

### `distribute`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `distributed`

```

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](parser_h_docs.md)

### `double`

```
    char*   str_value;
    double  double_value;
    int64_t long_value;
```

[↑ Back to docs](parser_h_docs.md)

### `double_value`

```
    char*   str_value;
    double  double_value;
    int64_t long_value;
```

[↑ Back to docs](parser_h_docs.md)

### `drop_statement`

```
#include "statement/delete_statement.h"
#include "statement/drop_statement.h"
#include "statement/execute_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `drop_stmt`

```
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
```

[↑ Back to docs](parser_h_docs.md)


## E

### `ELSE`

```
    CASE = 340,
    ELSE = 341,
    THEN = 342,
```

[↑ Back to docs](parser_h_docs.md)

### `EMBEDDING`

```
    TUPLE = 374,
    EMBEDDING = 375,
    VECTOR = 376,
```

[↑ Back to docs](parser_h_docs.md)

### `END`

```
    CAST = 338,
    END = 339,
    CASE = 340,
```

[↑ Back to docs](parser_h_docs.md)

### `EQUAL`

```
    YEARS = 405,
    EQUAL = 406,
    NOT_EQ = 407,
```

[↑ Back to docs](parser_h_docs.md)

### `EXCEPT`

```
    DUMP = 281,
    EXCEPT = 282,
    FLUSH = 283,
```

[↑ Back to docs](parser_h_docs.md)

### `EXECUTE`

```
    ALTER = 272,
    EXECUTE = 273,
    PREPARE = 274,
```

[↑ Back to docs](parser_h_docs.md)

### `EXISTS`

```
    NOT = 328,
    EXISTS = 329,
    IN = 330,
```

[↑ Back to docs](parser_h_docs.md)

### `EXPLAIN`

```
    SET = 269,
    EXPLAIN = 270,
    SHOW = 271,
```

[↑ Back to docs](parser_h_docs.md)

### `EXPORT`

```
    OFF = 424,
    EXPORT = 425,
    CONFIGS = 426,
```

[↑ Back to docs](parser_h_docs.md)

### `EXTRACT`

```
    OR = 412,
    EXTRACT = 413,
    LIKE = 414,
```

[↑ Back to docs](parser_h_docs.md)

### `ExecuteStatement`

```
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `ExplainStatement`

```
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `ExplainType`

```

    infinity::ExplainType             explain_type_t;

```

[↑ Back to docs](parser_h_docs.md)

### `either`

```
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation, either version 3 of the License, or
   (at yo...
```

[↑ Back to docs](parser_h_docs.md)

### `else`

```
#   define SQLDEBUG 1
#  else
#   define SQLDEBUG 0
```

[↑ Back to docs](parser_h_docs.md)

### `endif`

```
#   define SQLDEBUG 0
#  endif
# else /* ! defined YYDEBUG */
```

[↑ Back to docs](parser_h_docs.md)

### `enum`

```
# define SQLTOKENTYPE
  enum sqltokentype
  {
```

[↑ Back to docs](parser_h_docs.md)

### `especially`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_h_docs.md)

### `even`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_h_docs.md)

### `exception`

```

/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](parser_h_docs.md)

### `execute_statement`

```
#include "statement/drop_statement.h"
#include "statement/execute_statement.h"
#include "statement/explain_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `execute_stmt`

```
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `explain_statement`

```
#include "statement/execute_statement.h"
#include "statement/explain_statement.h"
#include "statement/flush_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `explain_stmt`

```
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `explain_type_t`

```

    infinity::ExplainType             explain_type_t;

```

[↑ Back to docs](parser_h_docs.md)

### `expr_array_t`

```
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
    std::vector<infinity::InsertRowExpr*>...
```

[↑ Back to docs](parser_h_docs.md)

### `expr_t`

```

    infinity::OrderByExpr*            order_by_expr_t;
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
```

[↑ Back to docs](parser_h_docs.md)

### `expression`

```

#include "expression.h"
#include "parser_result.h"
```

[↑ Back to docs](parser_h_docs.md)

### `extern`

```
#if SQLDEBUG
extern int sqldebug;
#endif
```

[↑ Back to docs](parser_h_docs.md)


## F

### `FALSE`

```
    TRUE = 391,
    FALSE = 392,
    INTERVAL = 393,
```

[↑ Back to docs](parser_h_docs.md)

### `FILES`

```
    CONFIG = 427,
    PROFILES = 428,
    VARIABLES = 429,
```

[↑ Back to docs](parser_h_docs.md)

### `FITNESS`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_h_docs.md)

### `FLOAT`

```
    VARCHAR = 351,
    FLOAT = 352,
    DOUBLE = 353,
```

[↑ Back to docs](parser_h_docs.md)

### `FLOAT16`

```
    DATETIME = 358,
    FLOAT16 = 359,
    BFLOAT16 = 360,
```

[↑ Back to docs](parser_h_docs.md)

### `FLUSH`

```
    EXCEPT = 282,
    FLUSH = 283,
    USE = 284,
```

[↑ Back to docs](parser_h_docs.md)

### `FOLLOWER`

```
    LEADER = 442,
    FOLLOWER = 443,
    LEARNER = 444,
```

[↑ Back to docs](parser_h_docs.md)

### `FOR`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_h_docs.md)

### `FORMAT`

```
    DELIMITER = 334,
    FORMAT = 335,
    HEADER = 336,
```

[↑ Back to docs](parser_h_docs.md)

### `FROM`

```
    IN = 330,
    FROM = 331,
    TO = 332,
```

[↑ Back to docs](parser_h_docs.md)

### `FULL`

```
    OUTER = 315,
    FULL = 316,
    ON = 317,
```

[↑ Back to docs](parser_h_docs.md)

### `FUSION`

```
    QUERIES = 438,
    FUSION = 439,
    ROWLIMIT = 440,
```

[↑ Back to docs](parser_h_docs.md)

### `FlushStatement`

```
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `Foundation`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_h_docs.md)

### `Free`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_h_docs.md)

### `files`

```
   special exception, which will cause the skeleton and the resulting
   Bison output files to be licensed under the GNU General Public
   License wit...
```

[↑ Back to docs](parser_h_docs.md)

### `first_column`

```
    int first_line;
    int first_column;
    int last_line;
```

[↑ Back to docs](parser_h_docs.md)

### `first_line`

```
struct SQL_LTYPE {
    int first_line;
    int first_column;
```

[↑ Back to docs](parser_h_docs.md)

### `float_sparse_ele_t`

```
    std::pair<int64_t, int64_t>*    int_sparse_ele_t;
    std::pair<int64_t, double>*     float_sparse_ele_t;

```

[↑ Back to docs](parser_h_docs.md)

### `flush_statement`

```
#include "statement/explain_statement.h"
#include "statement/flush_statement.h"
#include "statement/optimize_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `flush_stmt`

```
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `for`

```

/* Bison interface for Yacc-like parsers in C

```

[↑ Back to docs](parser_h_docs.md)

### `free`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)


## G

### `GLOBAL`

```
    SESSION = 422,
    GLOBAL = 423,
    OFF = 424,
```

[↑ Back to docs](parser_h_docs.md)

### `GNU`

```
/* A Bison parser, made by GNU Bison 3.5.1.  */

```

[↑ Back to docs](parser_h_docs.md)

### `GREATER_EQ`

```
    LESS_EQ = 408,
    GREATER_EQ = 409,
    BETWEEN = 410,
```

[↑ Back to docs](parser_h_docs.md)

### `GROUP`

```
    SYSTEM = 306,
    GROUP = 307,
    BY = 308,
```

[↑ Back to docs](parser_h_docs.md)

### `General`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_h_docs.md)

### `generator`

```
   under terms of your choice, so long as that work isn't itself a
   parser generator using the skeleton or a modified version thereof
   as a parser...
```

[↑ Back to docs](parser_h_docs.md)

### `gnu`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)


## H

### `HAVING`

```
    BY = 308,
    HAVING = 309,
    AS = 310,
```

[↑ Back to docs](parser_h_docs.md)

### `HEADER`

```
    FORMAT = 335,
    HEADER = 336,
    HIGHLIGHT = 337,
```

[↑ Back to docs](parser_h_docs.md)

### `HIGHLIGHT`

```
    HEADER = 336,
    HIGHLIGHT = 337,
    CAST = 338,
```

[↑ Back to docs](parser_h_docs.md)

### `HISTORY`

```
    ALLOCATION = 461,
    HISTORY = 462,
    CHECK = 463,
```

[↑ Back to docs](parser_h_docs.md)

### `HOUR`

```
    MINUTES = 397,
    HOUR = 398,
    HOURS = 399,
```

[↑ Back to docs](parser_h_docs.md)

### `HOURS`

```
    HOUR = 398,
    HOURS = 399,
    DAY = 400,
```

[↑ Back to docs](parser_h_docs.md)

### `HUGEINT`

```
    BIGINT = 349,
    HUGEINT = 350,
    VARCHAR = 351,
```

[↑ Back to docs](parser_h_docs.md)

### `have`

```

   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */
```

[↑ Back to docs](parser_h_docs.md)

### `hope`

```

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](parser_h_docs.md)

### `http`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)


## I

### `IDENTIFIER`

```
  {
    IDENTIFIER = 258,
    STRING = 259,
```

[↑ Back to docs](parser_h_docs.md)

### `IGNORE`

```
    COMMENT = 389,
    IGNORE = 390,
    TRUE = 391,
```

[↑ Back to docs](parser_h_docs.md)

### `IMPORT`

```
    CHECKPOINT = 465,
    IMPORT = 466,
    NUMBER = 467
```

[↑ Back to docs](parser_h_docs.md)

### `INDEX`

```
    VIEW = 293,
    INDEX = 294,
    TASKS = 295,
```

[↑ Back to docs](parser_h_docs.md)

### `INDEXES`

```
    COLUMNS = 302,
    INDEXES = 303,
    CHUNK = 304,
```

[↑ Back to docs](parser_h_docs.md)

### `INNER`

```
    ON = 317,
    INNER = 318,
    CROSS = 319,
```

[↑ Back to docs](parser_h_docs.md)

### `INSERT`

```
    SELECT = 263,
    INSERT = 264,
    DROP = 265,
```

[↑ Back to docs](parser_h_docs.md)

### `INT`

```
    ALL = 276,
    INTERSECT = 277,
    COMPACT = 278,
```

[↑ Back to docs](parser_h_docs.md)

### `INTEGER`

```
    BOOLEAN = 344,
    INTEGER = 345,
    INT = 346,
```

[↑ Back to docs](parser_h_docs.md)

### `INTERSECT`

```
    ALL = 276,
    INTERSECT = 277,
    COMPACT = 278,
```

[↑ Back to docs](parser_h_docs.md)

### `INTERVAL`

```
    FALSE = 392,
    INTERVAL = 393,
    SECOND = 394,
```

[↑ Back to docs](parser_h_docs.md)

### `INTO`

```
    TABLES = 290,
    INTO = 291,
    VALUES = 292,
```

[↑ Back to docs](parser_h_docs.md)

### `IfExistsInfo`

```

    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;
```

[↑ Back to docs](parser_h_docs.md)

### `IfNotExistsInfo`

```
    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;

```

[↑ Back to docs](parser_h_docs.md)

### `Inc`

```
   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.

```

[↑ Back to docs](parser_h_docs.md)

### `IndexInfo`

```

    infinity::IndexInfo* index_info_t;

```

[↑ Back to docs](parser_h_docs.md)

### `InitParameter`

```

    infinity::InitParameter*        index_param_t;
    std::vector<infinity::InitParameter*>* index_param_list_t;
```

[↑ Back to docs](parser_h_docs.md)

### `InsertRowExpr`

```
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
    std::vector<infinity::InsertRowExpr*>*    insert_row_list_t;

```

[↑ Back to docs](parser_h_docs.md)

### `InsertStatement`

```
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `identifier_array_t`

```
    std::set<infinity::ConstraintType>* column_constraints_t;
    std::vector<std::string>*         identifier_array_t;
    infinity::TableConstraint*...
```

[↑ Back to docs](parser_h_docs.md)

### `if_exists_info_t`

```

    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;
```

[↑ Back to docs](parser_h_docs.md)

### `if_not_exists_info_t`

```
    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;

```

[↑ Back to docs](parser_h_docs.md)

### `ifndef`

```

#ifndef YY_SQL_PARSER_H_INCLUDED
# define YY_SQL_PARSER_H_INCLUDED
```

[↑ Back to docs](parser_h_docs.md)

### `implementation`

```
/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */

```

[↑ Back to docs](parser_h_docs.md)

### `implied`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](parser_h_docs.md)

### `include`

```

#include "expression.h"
#include "parser_result.h"
```

[↑ Back to docs](parser_h_docs.md)

### `index_info_t`

```

    infinity::IndexInfo* index_info_t;

```

[↑ Back to docs](parser_h_docs.md)

### `index_param_list_t`

```
    infinity::InitParameter*        index_param_t;
    std::vector<infinity::InitParameter*>* index_param_list_t;
    std::vector<infinity::InitParame...
```

[↑ Back to docs](parser_h_docs.md)

### `index_param_t`

```

    infinity::InitParameter*        index_param_t;
    std::vector<infinity::InitParameter*>* index_param_list_t;
```

[↑ Back to docs](parser_h_docs.md)

### `infinity`

```

    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `insert_row_list_t`

```
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
    std::vector<infinity::InsertRowExpr*>*    insert_row_list_t;

```

[↑ Back to docs](parser_h_docs.md)

### `insert_statement`

```
#include "statement/optimize_statement.h"
#include "statement/insert_statement.h"
#include "statement/prepare_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `insert_stmt`

```
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `int`

```

/* Bison interface for Yacc-like parsers in C

```

[↑ Back to docs](parser_h_docs.md)

### `int64_t`

```
    double  double_value;
    int64_t long_value;

```

[↑ Back to docs](parser_h_docs.md)

### `int_sparse_ele_t`

```

    std::pair<int64_t, int64_t>*    int_sparse_ele_t;
    std::pair<int64_t, double>*     float_sparse_ele_t;
```

[↑ Back to docs](parser_h_docs.md)

### `interface`

```

/* Bison interface for Yacc-like parsers in C

```

[↑ Back to docs](parser_h_docs.md)

### `isn`

```
   part or all of the Bison parser skeleton and distribute that work
   under terms of your choice, so long as that work isn't itself a
   parser gene...
```

[↑ Back to docs](parser_h_docs.md)

### `itself`

```
   part or all of the Bison parser skeleton and distribute that work
   under terms of your choice, so long as that work isn't itself a
   parser gene...
```

[↑ Back to docs](parser_h_docs.md)


## J

### `JOIN`

```
    NATURAL = 311,
    JOIN = 312,
    LEFT = 313,
```

[↑ Back to docs](parser_h_docs.md)

### `JoinType`

```
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                join_type_t;

```

[↑ Back to docs](parser_h_docs.md)

### `join_reference`

```
#include "table_reference/base_table_reference.h"
#include "table_reference/join_reference.h"
#include "table_reference/cross_product_reference.h"
```

[↑ Back to docs](parser_h_docs.md)

### `join_type_t`

```
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                join_type_t;

```

[↑ Back to docs](parser_h_docs.md)


## K

### `KEY`

```
    PRIMARY = 383,
    KEY = 384,
    UNIQUE = 385,
```

[↑ Back to docs](parser_h_docs.md)


## L

### `LEADER`

```
    ADMIN = 441,
    LEADER = 442,
    FOLLOWER = 443,
```

[↑ Back to docs](parser_h_docs.md)

### `LEARNER`

```
    FOLLOWER = 443,
    LEARNER = 444,
    CONNECT = 445,
```

[↑ Back to docs](parser_h_docs.md)

### `LEFT`

```
    JOIN = 312,
    LEFT = 313,
    RIGHT = 314,
```

[↑ Back to docs](parser_h_docs.md)

### `LESS_EQ`

```
    NOT_EQ = 407,
    LESS_EQ = 408,
    GREATER_EQ = 409,
```

[↑ Back to docs](parser_h_docs.md)

### `LIKE`

```
    EXTRACT = 413,
    LIKE = 414,
    DATA = 415,
```

[↑ Back to docs](parser_h_docs.md)

### `LIMIT`

```
    ORDER = 322,
    LIMIT = 323,
    OFFSET = 324,
```

[↑ Back to docs](parser_h_docs.md)

### `LINE`

```
    POINT = 364,
    LINE = 365,
    LSEG = 366,
```

[↑ Back to docs](parser_h_docs.md)

### `LOG`

```
    DATA = 415,
    LOG = 416,
    BUFFER = 417,
```

[↑ Back to docs](parser_h_docs.md)

### `LOGS`

```
    VARIABLE = 430,
    LOGS = 431,
    CATALOGS = 432,
```

[↑ Back to docs](parser_h_docs.md)

### `LONG_VALUE`

```
    DOUBLE_VALUE = 260,
    LONG_VALUE = 261,
    CREATE = 262,
```

[↑ Back to docs](parser_h_docs.md)

### `LSEG`

```
    LINE = 365,
    LSEG = 366,
    BOX = 367,
```

[↑ Back to docs](parser_h_docs.md)

### `License`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_h_docs.md)

### `Location`

```

/* Location type.  */
#if ! defined SQLLTYPE && ! defined SQLLTYPE_IS_DECLARED
```

[↑ Back to docs](parser_h_docs.md)

### `larger`

```

/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](parser_h_docs.md)

### `last_column`

```
    int last_line;
    int last_column;

```

[↑ Back to docs](parser_h_docs.md)

### `last_line`

```
    int first_column;
    int last_line;
    int last_column;
```

[↑ Back to docs](parser_h_docs.md)

### `later`

```
   the Free Software Foundation, either version 3 of the License, or
   (at your option) any later version.

```

[↑ Back to docs](parser_h_docs.md)

### `licensed`

```
   special exception, which will cause the skeleton and the resulting
   Bison output files to be licensed under the GNU General Public
   License wit...
```

[↑ Back to docs](parser_h_docs.md)

### `licenses`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)

### `like`

```

/* Bison interface for Yacc-like parsers in C

```

[↑ Back to docs](parser_h_docs.md)

### `line`

```
/* "%code requires" blocks.  */
#line 9 "parser.y"

```

[↑ Back to docs](parser_h_docs.md)

### `long`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)

### `long_value`

```
    double  double_value;
    int64_t long_value;

```

[↑ Back to docs](parser_h_docs.md)


## M

### `MATCH`

```
    SEARCH = 434,
    MATCH = 435,
    MAXSIM = 436,
```

[↑ Back to docs](parser_h_docs.md)

### `MAXSIM`

```
    MATCH = 435,
    MAXSIM = 436,
    QUERY = 437,
```

[↑ Back to docs](parser_h_docs.md)

### `MEMINDEX`

```
    TRANSACTION = 419,
    MEMINDEX = 420,
    USING = 421,
```

[↑ Back to docs](parser_h_docs.md)

### `MEMORY`

```
    FILES = 459,
    MEMORY = 460,
    ALLOCATION = 461,
```

[↑ Back to docs](parser_h_docs.md)

### `MERCHANTABILITY`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_h_docs.md)

### `MINUTE`

```
    SECONDS = 395,
    MINUTE = 396,
    MINUTES = 397,
```

[↑ Back to docs](parser_h_docs.md)

### `MINUTES`

```
    MINUTE = 396,
    MINUTES = 397,
    HOUR = 398,
```

[↑ Back to docs](parser_h_docs.md)

### `MONTH`

```
    DAYS = 401,
    MONTH = 402,
    MONTHS = 403,
```

[↑ Back to docs](parser_h_docs.md)

### `MONTHS`

```
    MONTH = 402,
    MONTHS = 403,
    YEAR = 404,
```

[↑ Back to docs](parser_h_docs.md)

### `MULTIVECTOR`

```
    VECTOR = 376,
    MULTIVECTOR = 377,
    TENSOR = 378,
```

[↑ Back to docs](parser_h_docs.md)

### `macros`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_h_docs.md)

### `made`

```
/* A Bison parser, made by GNU Bison 3.5.1.  */

```

[↑ Back to docs](parser_h_docs.md)

### `may`

```

/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](parser_h_docs.md)

### `modified`

```
   under terms of your choice, so long as that work isn't itself a
   parser generator using the skeleton or a modified version thereof
   as a parser...
```

[↑ Back to docs](parser_h_docs.md)

### `modify`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `more`

```
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

```

[↑ Back to docs](parser_h_docs.md)


## N

### `NATURAL`

```
    AS = 310,
    NATURAL = 311,
    JOIN = 312,
```

[↑ Back to docs](parser_h_docs.md)

### `NODE`

```
    STANDALONE = 446,
    NODES = 447,
    NODE = 448,
```

[↑ Back to docs](parser_h_docs.md)

### `NODES`

```
    STANDALONE = 446,
    NODES = 447,
    NODE = 448,
```

[↑ Back to docs](parser_h_docs.md)

### `NOT`

```
    IF = 327,
    NOT = 328,
    EXISTS = 329,
```

[↑ Back to docs](parser_h_docs.md)

### `NOT_EQ`

```
    EQUAL = 406,
    NOT_EQ = 407,
    LESS_EQ = 408,
```

[↑ Back to docs](parser_h_docs.md)

### `NULLABLE`

```
    UNIQUE = 385,
    NULLABLE = 386,
    IS = 387,
```

[↑ Back to docs](parser_h_docs.md)

### `NUMBER`

```
    IMPORT = 466,
    NUMBER = 467
  };
```

[↑ Back to docs](parser_h_docs.md)

### `name`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_h_docs.md)

### `not`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)


## O

### `OBJECT`

```
    PERSISTENCE = 456,
    OBJECT = 457,
    OBJECTS = 458,
```

[↑ Back to docs](parser_h_docs.md)

### `OBJECTS`

```
    OBJECT = 457,
    OBJECTS = 458,
    FILES = 459,
```

[↑ Back to docs](parser_h_docs.md)

### `OFF`

```
    LIMIT = 323,
    OFFSET = 324,
    ASC = 325,
```

[↑ Back to docs](parser_h_docs.md)

### `OFFSET`

```
    LIMIT = 323,
    OFFSET = 324,
    ASC = 325,
```

[↑ Back to docs](parser_h_docs.md)

### `OPTIMIZE`

```
    USE = 284,
    OPTIMIZE = 285,
    PROPERTIES = 286,
```

[↑ Back to docs](parser_h_docs.md)

### `ORDER`

```
    WHERE = 321,
    ORDER = 322,
    LIMIT = 323,
```

[↑ Back to docs](parser_h_docs.md)

### `OUTER`

```
    RIGHT = 314,
    OUTER = 315,
    FULL = 316,
```

[↑ Back to docs](parser_h_docs.md)

### `OptimizeStatement`

```
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `OrderByExpr`

```

    infinity::OrderByExpr*            order_by_expr_t;
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
```

[↑ Back to docs](parser_h_docs.md)

### `OrderType`

```
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
    infinity::OrderType               order_by_type_t;

```

[↑ Back to docs](parser_h_docs.md)

### `optimize_statement`

```
#include "statement/flush_statement.h"
#include "statement/optimize_statement.h"
#include "statement/insert_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `optimize_stmt`

```
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `option`

```
   the Free Software Foundation, either version 3 of the License, or
   (at your option) any later version.

```

[↑ Back to docs](parser_h_docs.md)

### `order_by_expr_list_t`

```
    infinity::OrderByExpr*            order_by_expr_t;
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
    infinity::OrderType       ...
```

[↑ Back to docs](parser_h_docs.md)

### `order_by_expr_t`

```

    infinity::OrderByExpr*            order_by_expr_t;
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
```

[↑ Back to docs](parser_h_docs.md)

### `order_by_type_t`

```
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
    infinity::OrderType               order_by_type_t;

```

[↑ Back to docs](parser_h_docs.md)

### `org`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)

### `output`

```
   special exception, which will cause the skeleton and the resulting
   Bison output files to be licensed under the GNU General Public
   License wit...
```

[↑ Back to docs](parser_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](parser_h_docs.md)

### `PARTICULAR`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_h_docs.md)

### `PATH`

```
    BOX = 367,
    PATH = 368,
    POLYGON = 369,
```

[↑ Back to docs](parser_h_docs.md)

### `PERSISTENCE`

```
    CACHE = 455,
    PERSISTENCE = 456,
    OBJECT = 457,
```

[↑ Back to docs](parser_h_docs.md)

### `POINT`

```
    UUID = 363,
    POINT = 364,
    LINE = 365,
```

[↑ Back to docs](parser_h_docs.md)

### `POLYGON`

```
    PATH = 368,
    POLYGON = 369,
    CIRCLE = 370,
```

[↑ Back to docs](parser_h_docs.md)

### `PREPARE`

```
    EXECUTE = 273,
    PREPARE = 274,
    UNION = 275,
```

[↑ Back to docs](parser_h_docs.md)

### `PRIMARY`

```
    TEXT = 382,
    PRIMARY = 383,
    KEY = 384,
```

[↑ Back to docs](parser_h_docs.md)

### `PROFILES`

```
    CONFIG = 427,
    PROFILES = 428,
    VARIABLES = 429,
```

[↑ Back to docs](parser_h_docs.md)

### `PROPERTIES`

```
    OPTIMIZE = 285,
    PROPERTIES = 286,
    DATABASE = 287,
```

[↑ Back to docs](parser_h_docs.md)

### `PURPOSE`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_h_docs.md)

### `ParsedExpr`

```

    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
```

[↑ Back to docs](parser_h_docs.md)

### `ParserResult`

```

int sqlparse (void *scanner, infinity::ParserResult* result);

```

[↑ Back to docs](parser_h_docs.md)

### `PrepareStatement`

```
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `Public`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_h_docs.md)

### `pair`

```

    std::pair<int64_t, int64_t>*    int_sparse_ele_t;
    std::pair<int64_t, double>*     float_sparse_ele_t;
```

[↑ Back to docs](parser_h_docs.md)

### `parameters`

```

    std::vector<void*> parameters;
};
```

[↑ Back to docs](parser_h_docs.md)

### `parser`

```
/* A Bison parser, made by GNU Bison 3.5.1.  */

```

[↑ Back to docs](parser_h_docs.md)

### `parser_helper`

```
#include "table_reference/subquery_reference.h"
#include "parser_helper.h"

```

[↑ Back to docs](parser_h_docs.md)

### `parser_result`

```
#include "expression.h"
#include "parser_result.h"
#include "statement/alter_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `parsers`

```

/* Bison interface for Yacc-like parsers in C

```

[↑ Back to docs](parser_h_docs.md)

### `part`

```
/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
   under te...
```

[↑ Back to docs](parser_h_docs.md)

### `prepare_statement`

```
#include "statement/insert_statement.h"
#include "statement/prepare_statement.h"
#include "statement/select_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `prepare_stmt`

```
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `private`

```
/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */

```

[↑ Back to docs](parser_h_docs.md)

### `program`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `published`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_h_docs.md)


## Q

### `QUERIES`

```
    QUERY = 437,
    QUERIES = 438,
    FUSION = 439,
```

[↑ Back to docs](parser_h_docs.md)

### `QUERY`

```
    MAXSIM = 436,
    QUERY = 437,
    QUERIES = 438,
```

[↑ Back to docs](parser_h_docs.md)


## R

### `REAL`

```
    DOUBLE = 353,
    REAL = 354,
    DECIMAL = 355,
```

[↑ Back to docs](parser_h_docs.md)

### `RECOVER`

```
    SNAPSHOTS = 451,
    RECOVER = 452,
    RESTORE = 453,
```

[↑ Back to docs](parser_h_docs.md)

### `REMOVE`

```
    NODE = 448,
    REMOVE = 449,
    SNAPSHOT = 450,
```

[↑ Back to docs](parser_h_docs.md)

### `RENAME`

```
    ADD = 279,
    RENAME = 280,
    DUMP = 281,
```

[↑ Back to docs](parser_h_docs.md)

### `RESTORE`

```
    RECOVER = 452,
    RESTORE = 453,
    CACHES = 454,
```

[↑ Back to docs](parser_h_docs.md)

### `RIGHT`

```
    LEFT = 313,
    RIGHT = 314,
    OUTER = 315,
```

[↑ Back to docs](parser_h_docs.md)

### `ROWLIMIT`

```
    FUSION = 439,
    ROWLIMIT = 440,
    ADMIN = 441,
```

[↑ Back to docs](parser_h_docs.md)

### `received`

```

   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */
```

[↑ Back to docs](parser_h_docs.md)

### `redistribute`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `rely`

```
/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */

```

[↑ Back to docs](parser_h_docs.md)

### `remove`

```
   as a parser skeleton.  Alternatively, if you modify or redistribute
   the parser skeleton itself, you may (at your option) remove this
   special ...
```

[↑ Back to docs](parser_h_docs.md)

### `requires`

```
#endif
/* "%code requires" blocks.  */
#line 9 "parser.y"
```

[↑ Back to docs](parser_h_docs.md)

### `result`

```
   the parser skeleton itself, you may (at your option) remove this
   special exception, which will cause the skeleton and the resulting
   Bison out...
```

[↑ Back to docs](parser_h_docs.md)

### `resulting`

```
   the parser skeleton itself, you may (at your option) remove this
   special exception, which will cause the skeleton and the resulting
   Bison out...
```

[↑ Back to docs](parser_h_docs.md)


## S

### `SEARCH`

```
    CATALOG = 433,
    SEARCH = 434,
    MATCH = 435,
```

[↑ Back to docs](parser_h_docs.md)

### `SECOND`

```
    INTERVAL = 393,
    SECOND = 394,
    SECONDS = 395,
```

[↑ Back to docs](parser_h_docs.md)

### `SECONDS`

```
    SECOND = 394,
    SECONDS = 395,
    MINUTE = 396,
```

[↑ Back to docs](parser_h_docs.md)

### `SEGMENT`

```
    DATABASES = 296,
    SEGMENT = 297,
    SEGMENTS = 298,
```

[↑ Back to docs](parser_h_docs.md)

### `SEGMENTS`

```
    SEGMENT = 297,
    SEGMENTS = 298,
    BLOCK = 299,
```

[↑ Back to docs](parser_h_docs.md)

### `SELECT`

```
    CREATE = 262,
    SELECT = 263,
    INSERT = 264,
```

[↑ Back to docs](parser_h_docs.md)

### `SESSION`

```
    USING = 421,
    SESSION = 422,
    GLOBAL = 423,
```

[↑ Back to docs](parser_h_docs.md)

### `SET`

```
    COPY = 268,
    SET = 269,
    EXPLAIN = 270,
```

[↑ Back to docs](parser_h_docs.md)

### `SHOW`

```
    EXPLAIN = 270,
    SHOW = 271,
    ALTER = 272,
```

[↑ Back to docs](parser_h_docs.md)

### `SMALLINT`

```
    TINYINT = 347,
    SMALLINT = 348,
    BIGINT = 349,
```

[↑ Back to docs](parser_h_docs.md)

### `SNAPSHOT`

```
    REMOVE = 449,
    SNAPSHOT = 450,
    SNAPSHOTS = 451,
```

[↑ Back to docs](parser_h_docs.md)

### `SNAPSHOTS`

```
    SNAPSHOT = 450,
    SNAPSHOTS = 451,
    RECOVER = 452,
```

[↑ Back to docs](parser_h_docs.md)

### `SPARSE`

```
    TENSOR = 378,
    SPARSE = 379,
    TENSORARRAY = 380,
```

[↑ Back to docs](parser_h_docs.md)

### `SQLDEBUG`

```
/* Debug traces.  */
#ifndef SQLDEBUG
# if defined YYDEBUG
```

[↑ Back to docs](parser_h_docs.md)

### `SQLLTYPE`

```
#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE

```

[↑ Back to docs](parser_h_docs.md)

### `SQLLTYPE_IS_DECLARED`

```
#define SQLLTYPE SQL_LTYPE
#define SQLLTYPE_IS_DECLARED 1

```

[↑ Back to docs](parser_h_docs.md)

### `SQLLTYPE_IS_TRIVIAL`

```
# define SQLLTYPE_IS_DECLARED 1
# define SQLLTYPE_IS_TRIVIAL 1
#endif
```

[↑ Back to docs](parser_h_docs.md)

### `SQLSTYPE`

```

#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE
```

[↑ Back to docs](parser_h_docs.md)

### `SQLSTYPE_IS_DECLARED`

```
/* Value type.  */
#if ! defined SQLSTYPE && ! defined SQLSTYPE_IS_DECLARED
union SQLSTYPE
```

[↑ Back to docs](parser_h_docs.md)

### `SQLSTYPE_IS_TRIVIAL`

```
typedef union SQLSTYPE SQLSTYPE;
# define SQLSTYPE_IS_TRIVIAL 1
# define SQLSTYPE_IS_DECLARED 1
```

[↑ Back to docs](parser_h_docs.md)

### `SQLTOKENTYPE`

```
/* Token type.  */
#ifndef SQLTOKENTYPE
# define SQLTOKENTYPE
```

[↑ Back to docs](parser_h_docs.md)

### `SQL_LTYPE`

```

struct SQL_LTYPE {
    int first_line;
```

[↑ Back to docs](parser_h_docs.md)

### `STANDALONE`

```
    CONNECT = 445,
    STANDALONE = 446,
    NODES = 447,
```

[↑ Back to docs](parser_h_docs.md)

### `STRING`

```
    IDENTIFIER = 258,
    STRING = 259,
    DOUBLE_VALUE = 260,
```

[↑ Back to docs](parser_h_docs.md)

### `SYSTEM`

```
    CHUNKS = 305,
    SYSTEM = 306,
    GROUP = 307,
```

[↑ Back to docs](parser_h_docs.md)

### `See`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_h_docs.md)

### `SelectStatement`

```
    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `SetOperatorType`

```

    infinity::SetOperatorType         set_operator_t;

```

[↑ Back to docs](parser_h_docs.md)

### `ShowStatement`

```
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `Software`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_h_docs.md)

### `scanner`

```

int sqlparse (void *scanner, infinity::ParserResult* result);

```

[↑ Back to docs](parser_h_docs.md)

### `see`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)

### `select_statement`

```
#include "statement/prepare_statement.h"
#include "statement/select_statement.h"
#include "statement/show_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `select_stmt`

```
    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `set`

```
    infinity::ConstraintType          column_constraint_t;
    std::set<infinity::ConstraintType>* column_constraints_t;
    std::vector<std::string>*...
```

[↑ Back to docs](parser_h_docs.md)

### `set_operator_t`

```

    infinity::SetOperatorType         set_operator_t;

```

[↑ Back to docs](parser_h_docs.md)

### `should`

```

   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */
```

[↑ Back to docs](parser_h_docs.md)

### `show_statement`

```
#include "statement/select_statement.h"
#include "statement/show_statement.h"
#include "statement/update_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `show_stmt`

```
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `skeleton`

```
/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
   under te...
```

[↑ Back to docs](parser_h_docs.md)

### `software`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `special`

```

/* As a special exception, you may create a larger work that contains
   part or all of the Bison parser skeleton and distribute that work
```

[↑ Back to docs](parser_h_docs.md)

### `sqldebug`

```
#if SQLDEBUG
extern int sqldebug;
#endif
```

[↑ Back to docs](parser_h_docs.md)

### `sqlparse`

```

int sqlparse (void *scanner, infinity::ParserResult* result);

```

[↑ Back to docs](parser_h_docs.md)

### `sqltokentype`

```
# define SQLTOKENTYPE
  enum sqltokentype
  {
```

[↑ Back to docs](parser_h_docs.md)

### `start`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_h_docs.md)

### `statement`

```
#include "parser_result.h"
#include "statement/alter_statement.h"
#include "statement/copy_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](parser_h_docs.md)

### `stmt_array`

```

    std::vector<infinity::BaseStatement*>* stmt_array;

```

[↑ Back to docs](parser_h_docs.md)

### `str_value`

```
    bool    bool_value;
    char*   str_value;
    double  double_value;
```

[↑ Back to docs](parser_h_docs.md)

### `string`

```
    int total_column;
    int string_length;

```

[↑ Back to docs](parser_h_docs.md)

### `string_length`

```
    int total_column;
    int string_length;

```

[↑ Back to docs](parser_h_docs.md)

### `struct`

```

struct SQL_LTYPE {
    int first_line;
```

[↑ Back to docs](parser_h_docs.md)

### `subquery_reference`

```
#include "table_reference/table_reference.h"
#include "table_reference/subquery_reference.h"
#include "parser_helper.h"
```

[↑ Back to docs](parser_h_docs.md)


## T

### `TABLE`

```
    DATABASE = 287,
    TABLE = 288,
    COLLECTION = 289,
```

[↑ Back to docs](parser_h_docs.md)

### `TABLES`

```
    COLLECTION = 289,
    TABLES = 290,
    INTO = 291,
```

[↑ Back to docs](parser_h_docs.md)

### `TASKS`

```
    INDEX = 294,
    TASKS = 295,
    DATABASES = 296,
```

[↑ Back to docs](parser_h_docs.md)

### `TENSOR`

```
    MULTIVECTOR = 377,
    TENSOR = 378,
    SPARSE = 379,
```

[↑ Back to docs](parser_h_docs.md)

### `TENSORARRAY`

```
    SPARSE = 379,
    TENSORARRAY = 380,
    BIT = 381,
```

[↑ Back to docs](parser_h_docs.md)

### `TEXT`

```
    BIT = 381,
    TEXT = 382,
    PRIMARY = 383,
```

[↑ Back to docs](parser_h_docs.md)

### `THEN`

```
    ELSE = 341,
    THEN = 342,
    WHEN = 343,
```

[↑ Back to docs](parser_h_docs.md)

### `TIME`

```
    DATE = 356,
    TIME = 357,
    DATETIME = 358,
```

[↑ Back to docs](parser_h_docs.md)

### `TIMESTAMP`

```
    UNSIGNED = 361,
    TIMESTAMP = 362,
    UUID = 363,
```

[↑ Back to docs](parser_h_docs.md)

### `TINYINT`

```
    INT = 346,
    TINYINT = 347,
    SMALLINT = 348,
```

[↑ Back to docs](parser_h_docs.md)

### `TRANSACTION`

```
    BUFFER = 417,
    TRANSACTIONS = 418,
    TRANSACTION = 419,
```

[↑ Back to docs](parser_h_docs.md)

### `TRANSACTIONS`

```
    BUFFER = 417,
    TRANSACTIONS = 418,
    TRANSACTION = 419,
```

[↑ Back to docs](parser_h_docs.md)

### `TRUE`

```
    IGNORE = 390,
    TRUE = 391,
    FALSE = 392,
```

[↑ Back to docs](parser_h_docs.md)

### `TUPLE`

```
    ARRAY = 373,
    TUPLE = 374,
    EMBEDDING = 375,
```

[↑ Back to docs](parser_h_docs.md)

### `TableAlias`

```
    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                jo...
```

[↑ Back to docs](parser_h_docs.md)

### `TableConstraint`

```
    std::vector<std::string>*         identifier_array_t;
    infinity::TableConstraint*        table_constraint_t;

```

[↑ Back to docs](parser_h_docs.md)

### `TableElement`

```

    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
```

[↑ Back to docs](parser_h_docs.md)

### `TableName`

```

    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
```

[↑ Back to docs](parser_h_docs.md)

### `This`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_h_docs.md)

### `Token`

```

/* Token type.  */
#ifndef SQLTOKENTYPE
```

[↑ Back to docs](parser_h_docs.md)

### `table_alias_t`

```
    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                jo...
```

[↑ Back to docs](parser_h_docs.md)

### `table_column_t`

```
    infinity::TableElement*           table_element_t;
    infinity::ColumnDef*              table_column_t;
    infinity::ColumnType*              co...
```

[↑ Back to docs](parser_h_docs.md)

### `table_constraint_t`

```
    std::vector<std::string>*         identifier_array_t;
    infinity::TableConstraint*        table_constraint_t;

```

[↑ Back to docs](parser_h_docs.md)

### `table_element_array_t`

```

    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
```

[↑ Back to docs](parser_h_docs.md)

### `table_element_t`

```
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableElement*           table_element_t;
    infinity::ColumnDef*        ...
```

[↑ Back to docs](parser_h_docs.md)

### `table_name_t`

```

    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
```

[↑ Back to docs](parser_h_docs.md)

### `table_reference`

```
#include "statement/check_statement.h"
#include "table_reference/base_table_reference.h"
#include "table_reference/join_reference.h"
```

[↑ Back to docs](parser_h_docs.md)

### `table_reference_t`

```

    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
```

[↑ Back to docs](parser_h_docs.md)

### `terms`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_h_docs.md)

### `that`

```

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](parser_h_docs.md)

### `the`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_h_docs.md)

### `them`

```
/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */

```

[↑ Back to docs](parser_h_docs.md)

### `thereof`

```
   under terms of your choice, so long as that work isn't itself a
   parser generator using the skeleton or a modified version thereof
   as a parser...
```

[↑ Back to docs](parser_h_docs.md)

### `this`

```
   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */

```

[↑ Back to docs](parser_h_docs.md)

### `those`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_h_docs.md)

### `total_column`

```

    int total_column;
    int string_length;
```

[↑ Back to docs](parser_h_docs.md)

### `traces`

```
# define YY_SQL_PARSER_H_INCLUDED
/* Debug traces.  */
#ifndef SQLDEBUG
```

[↑ Back to docs](parser_h_docs.md)

### `type`

```

/* Token type.  */
#ifndef SQLTOKENTYPE
```

[↑ Back to docs](parser_h_docs.md)

### `typedef`

```
};
typedef union SQLSTYPE SQLSTYPE;
# define SQLSTYPE_IS_TRIVIAL 1
```

[↑ Back to docs](parser_h_docs.md)


## U

### `UNION`

```
    PREPARE = 274,
    UNION = 275,
    ALL = 276,
```

[↑ Back to docs](parser_h_docs.md)

### `UNIQUE`

```
    KEY = 384,
    UNIQUE = 385,
    NULLABLE = 386,
```

[↑ Back to docs](parser_h_docs.md)

### `UNSIGNED`

```
    BFLOAT16 = 360,
    UNSIGNED = 361,
    TIMESTAMP = 362,
```

[↑ Back to docs](parser_h_docs.md)

### `UPDATE`

```
    DROP = 265,
    UPDATE = 266,
    DELETE = 267,
```

[↑ Back to docs](parser_h_docs.md)

### `USE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](parser_h_docs.md)

### `USING`

```
    MEMINDEX = 420,
    USING = 421,
    SESSION = 422,
```

[↑ Back to docs](parser_h_docs.md)

### `UUID`

```
    TIMESTAMP = 362,
    UUID = 363,
    POINT = 364,
```

[↑ Back to docs](parser_h_docs.md)

### `Undocumented`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_h_docs.md)

### `UpdateExpr`

```

    infinity::UpdateExpr*             update_expr_t;
    std::vector<infinity::UpdateExpr*>*    update_expr_array_t;
```

[↑ Back to docs](parser_h_docs.md)

### `UpdateStatement`

```
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `under`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_h_docs.md)

### `union`

```
#if ! defined SQLSTYPE && ! defined SQLSTYPE_IS_DECLARED
union SQLSTYPE
{
```

[↑ Back to docs](parser_h_docs.md)

### `unique_ptr`

```
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::C...
```

[↑ Back to docs](parser_h_docs.md)

### `update_expr_array_t`

```
    infinity::UpdateExpr*             update_expr_t;
    std::vector<infinity::UpdateExpr*>*    update_expr_array_t;

```

[↑ Back to docs](parser_h_docs.md)

### `update_expr_t`

```

    infinity::UpdateExpr*             update_expr_t;
    std::vector<infinity::UpdateExpr*>*    update_expr_array_t;
```

[↑ Back to docs](parser_h_docs.md)

### `update_statement`

```
#include "statement/show_statement.h"
#include "statement/update_statement.h"
#include "statement/command_statement.h"
```

[↑ Back to docs](parser_h_docs.md)

### `update_stmt`

```
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
```

[↑ Back to docs](parser_h_docs.md)

### `useful`

```

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
```

[↑ Back to docs](parser_h_docs.md)

### `using`

```
   under terms of your choice, so long as that work isn't itself a
   parser generator using the skeleton or a modified version thereof
   as a parser...
```

[↑ Back to docs](parser_h_docs.md)


## V

### `VALUES`

```
    INTO = 291,
    VALUES = 292,
    VIEW = 293,
```

[↑ Back to docs](parser_h_docs.md)

### `VARCHAR`

```
    HUGEINT = 350,
    VARCHAR = 351,
    FLOAT = 352,
```

[↑ Back to docs](parser_h_docs.md)

### `VARIABLE`

```
    PROFILES = 428,
    VARIABLES = 429,
    VARIABLE = 430,
```

[↑ Back to docs](parser_h_docs.md)

### `VARIABLES`

```
    PROFILES = 428,
    VARIABLES = 429,
    VARIABLE = 430,
```

[↑ Back to docs](parser_h_docs.md)

### `VECTOR`

```
    EMBEDDING = 375,
    VECTOR = 376,
    MULTIVECTOR = 377,
```

[↑ Back to docs](parser_h_docs.md)

### `VIEW`

```
    VALUES = 292,
    VIEW = 293,
    INDEX = 294,
```

[↑ Back to docs](parser_h_docs.md)

### `Value`

```

/* Value type.  */
#if ! defined SQLSTYPE && ! defined SQLSTYPE_IS_DECLARED
```

[↑ Back to docs](parser_h_docs.md)

### `vector`

```

    std::vector<void*> parameters;
};
```

[↑ Back to docs](parser_h_docs.md)

### `version`

```
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation, either version 3 of the License, or
   (at yo...
```

[↑ Back to docs](parser_h_docs.md)

### `void`

```

    std::vector<void*> parameters;
};
```

[↑ Back to docs](parser_h_docs.md)


## W

### `WARRANTY`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_h_docs.md)

### `WHEN`

```
    THEN = 342,
    WHEN = 343,
    BOOLEAN = 344,
```

[↑ Back to docs](parser_h_docs.md)

### `WHERE`

```
    DISTINCT = 320,
    WHERE = 321,
    ORDER = 322,
```

[↑ Back to docs](parser_h_docs.md)

### `WITH`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_h_docs.md)

### `WITHOUT`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_h_docs.md)

### `WhenThen`

```

    std::vector<infinity::WhenThen*>*     case_check_array_t;

```

[↑ Back to docs](parser_h_docs.md)

### `WithExpr`

```

    infinity::WithExpr*               with_expr_t;
    std::vector<infinity::WithExpr*>*      with_expr_list_t;
```

[↑ Back to docs](parser_h_docs.md)

### `warranty`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_h_docs.md)

### `was`

```

   This special exception was added by the Free Software Foundation in
   version 2.2 of Bison.  */
```

[↑ Back to docs](parser_h_docs.md)


## Y

### `YEAR`

```
    MONTHS = 403,
    YEAR = 404,
    YEARS = 405,
```

[↑ Back to docs](parser_h_docs.md)

### `YEARS`

```
    YEAR = 404,
    YEARS = 405,
    EQUAL = 406,
```

[↑ Back to docs](parser_h_docs.md)

### `YYDEBUG`

```
#ifndef SQLDEBUG
# if defined YYDEBUG
#if YYDEBUG
```

[↑ Back to docs](parser_h_docs.md)

### `YYLTYPE`

```
#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE

```

[↑ Back to docs](parser_h_docs.md)

### `YYSTYPE`

```

#define YYSTYPE SQLSTYPE
#define YYLTYPE SQLLTYPE
```

[↑ Back to docs](parser_h_docs.md)

### `YY_`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_h_docs.md)

### `YY_SQL_PARSER_H_INCLUDED`

```

#ifndef YY_SQL_PARSER_H_INCLUDED
# define YY_SQL_PARSER_H_INCLUDED
```

[↑ Back to docs](parser_h_docs.md)

### `YY_USER_ACTION`

```

#define YY_USER_ACTION \
    yylloc->first_line = yylloc->last_line;      \
```

[↑ Back to docs](parser_h_docs.md)

### `Yacc`

```

/* Bison interface for Yacc-like parsers in C

```

[↑ Back to docs](parser_h_docs.md)

### `You`

```

   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <http://www.gnu.org/licenses/>.  */
```

[↑ Back to docs](parser_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
