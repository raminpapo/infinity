# Keywords Index: parser.cpp

**Source:** `src/parser/parser.cpp`
**Total Keywords:** 500

---


## A

### `ADD`

```
    COMPACT = 278,
    ADD = 279,
    RENAME = 280,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ADMIN`

```
    ROWLIMIT = 440,
    ADMIN = 441,
    LEADER = 442,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ALL`

```
    UNION = 275,
    ALL = 276,
    INTERSECT = 277,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ALLOCATION`

```
    MEMORY = 460,
    ALLOCATION = 461,
    HISTORY = 462,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ALTER`

```
    SHOW = 271,
    ALTER = 272,
    EXECUTE = 273,
```

[↑ Back to docs](parser_cpp_docs.md)

### `AND`

```
    BETWEEN = 410,
    AND = 411,
    OR = 412,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ANY`

```
   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILIT...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ARRAY`

```
    BITMAP = 372,
    ARRAY = 373,
    TUPLE = 374,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ASC`

```
    OFFSET = 324,
    ASC = 325,
    DESC = 326,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Actual`

```
  char const *yyarg[YYERROR_VERBOSE_ARGS_MAXIMUM];
  /* Actual size of YYARG. */
  int yycount = 0;
```

[↑ Back to docs](parser_cpp_docs.md)

### `AddColumnsStatement`

```
                                                             {
    auto *ret = new infinity::AddColumnsStatement((yyvsp[-5].table_name_t)->schema_name...
```

[↑ Back to docs](parser_cpp_docs.md)

### `AdminStatement`

```
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `AdminStmtType`

```
     (yyval.admin_stmt) = new infinity::AdminStatement();
     (yyval.admin_stmt)->admin_type_ = infinity::AdminStmtType::kListDatabases;
     (yyval....
```

[↑ Back to docs](parser_cpp_docs.md)

### `Advance`

```
   elements in the stack, and YYPTR gives the new location of the
   stack.  Advance YYPTR to a properly aligned location for the next
   stack.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `All`

```

/* All symbols defined below should begin with yy or YY, to avoid
   infringing on user name space.  This should be done even for local
```

[↑ Back to docs](parser_cpp_docs.md)

### `AlterIndexStatement`

```
                                                      {
    auto *ret = new infinity::AlterIndexStatement((yyvsp[-1].table_name_t)->schema_name_ptr_, ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `AlterStatement`

```
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Alternatively`

```
   parser generator using the skeleton or a modified version thereof
   as a parser skeleton.  Alternatively, if you modify or redistribute
   the par...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Args`

```

# define YYDPRINTF(Args)                        \
do {                                            \
```

[↑ Back to docs](parser_cpp_docs.md)

### `Arguments`

```
  const char *yyformat = YY_NULLPTR;
  /* Arguments of yyformat: reported tokens (one for the "unexpected",
     one per "expected"). */
```

[↑ Back to docs](parser_cpp_docs.md)

### `Assigning`

```
     This behavior is undocumented and Bison
     users should not rely upon it.  Assigning to YYVAL
     unconditionally makes the parser a bit small...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Avoid`

```

// Avoid warnings with the error counter.
#if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](parser_cpp_docs.md)


## B

### `BETWEEN`

```
    GREATER_EQ = 409,
    BETWEEN = 410,
    AND = 411,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BFLOAT16`

```
    FLOAT16 = 359,
    BFLOAT16 = 360,
    UNSIGNED = 361,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BIGINT`

```
    SMALLINT = 348,
    BIGINT = 349,
    HUGEINT = 350,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BIT`

```
    BLOB = 371,
    BITMAP = 372,
    ARRAY = 373,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BITMAP`

```
    BLOB = 371,
    BITMAP = 372,
    ARRAY = 373,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BLOB`

```
    CIRCLE = 370,
    BLOB = 371,
    BITMAP = 372,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BLOCK`

```
    SEGMENTS = 298,
    BLOCK = 299,
    BLOCKS = 300,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BLOCKS`

```
    BLOCK = 299,
    BLOCKS = 300,
    COLUMN = 301,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BOOLEAN`

```
    WHEN = 343,
    BOOLEAN = 344,
    INTEGER = 345,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BOTTOM`

```
/*------------------------------------------------------------------.
| yy_stack_print -- Print the state stack from its BOTTOM up to its |
| TOP (inc...
```

[↑ Back to docs](parser_cpp_docs.md)

### `BOX`

```
    LSEG = 366,
    BOX = 367,
    PATH = 368,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BUFFER`

```
    LOG = 416,
    BUFFER = 417,
    TRANSACTIONS = 418,
```

[↑ Back to docs](parser_cpp_docs.md)

### `BaseStatement`

```

    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `BaseTableReference`

```

    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `BetweenExpr`

```
                                                  {
    infinity::BetweenExpr* between_expr = new infinity::BetweenExpr();
    between_expr->value_ = ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Bison`

```
/* A Bison parser, made by GNU Bison 3.5.1.  */

```

[↑ Back to docs](parser_cpp_docs.md)

### `Bottom`

```

# define YY_STACK_PRINT(Bottom, Top)                            \
do {                                                            \
```

[↑ Back to docs](parser_cpp_docs.md)

### `Buffer`

```
#if YYERROR_VERBOSE
  /* Buffer for error messages, and its allocated size.  */
  char yymsgbuf[128];
```

[↑ Back to docs](parser_cpp_docs.md)


## C

### `CACHE`

```
    RESTORE = 453,
    CACHES = 454,
    CACHE = 455,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CACHES`

```
    RESTORE = 453,
    CACHES = 454,
    CACHE = 455,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CASE`

```
    END = 339,
    CASE = 340,
    ELSE = 341,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CAST`

```

# ifndef YY_CAST
#  ifdef __cplusplus
```

[↑ Back to docs](parser_cpp_docs.md)

### `CATALOG`

```
    LOGS = 431,
    CATALOGS = 432,
    CATALOG = 433,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CATALOGS`

```
    LOGS = 431,
    CATALOGS = 432,
    CATALOG = 433,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CHECK`

```
    HISTORY = 462,
    CHECK = 463,
    CLEAN = 464,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CHECKPOINT`

```
    CLEAN = 464,
    CHECKPOINT = 465,
    IMPORT = 466,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CHUNK`

```
    INDEXES = 303,
    CHUNK = 304,
    CHUNKS = 305,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CHUNKS`

```
    CHUNK = 304,
    CHUNKS = 305,
    SYSTEM = 306,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CIRCLE`

```
    POLYGON = 369,
    CIRCLE = 370,
    BLOB = 371,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CLEAN`

```
    CHECK = 463,
    CLEAN = 464,
    CHECKPOINT = 465,
```

[↑ Back to docs](parser_cpp_docs.md)

### `COLLECTION`

```
    TABLE = 288,
    COLLECTION = 289,
    TABLES = 290,
```

[↑ Back to docs](parser_cpp_docs.md)

### `COLUMN`

```
    BLOCKS = 300,
    COLUMN = 301,
    COLUMNS = 302,
```

[↑ Back to docs](parser_cpp_docs.md)

### `COLUMNS`

```
    COLUMN = 301,
    COLUMNS = 302,
    INDEXES = 303,
```

[↑ Back to docs](parser_cpp_docs.md)

### `COMMENT`

```
    DEFAULT = 388,
    COMMENT = 389,
    IGNORE = 390,
```

[↑ Back to docs](parser_cpp_docs.md)

### `COMPACT`

```
    INTERSECT = 277,
    COMPACT = 278,
    ADD = 279,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CONFIG`

```
    EXPORT = 425,
    CONFIGS = 426,
    CONFIG = 427,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CONFIGS`

```
    EXPORT = 425,
    CONFIGS = 426,
    CONFIG = 427,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CONNECT`

```
    LEARNER = 444,
    CONNECT = 445,
    STANDALONE = 446,
```

[↑ Back to docs](parser_cpp_docs.md)

### `COPY`

```
    DELETE = 267,
    COPY = 268,
    SET = 269,
```

[↑ Back to docs](parser_cpp_docs.md)

### `COUNT`

```
#if defined YYCOPY_NEEDED && YYCOPY_NEEDED
/* Copy COUNT objects from SRC to DST.  The source and destination do
   not overlap.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `CREATE`

```
    LONG_VALUE = 261,
    CREATE = 262,
    SELECT = 263,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CROSS`

```
    INNER = 318,
    CROSS = 319,
    DISTINCT = 320,
```

[↑ Back to docs](parser_cpp_docs.md)

### `CURRENT`

```

/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the empty location which ends
```

[↑ Back to docs](parser_cpp_docs.md)

### `CaseExpr`

```
                                          {
    infinity::CaseExpr* case_expr = new infinity::CaseExpr();
    case_expr->expr_ = (yyvsp[-2].expr_t);
```

[↑ Back to docs](parser_cpp_docs.md)

### `CastExpr`

```
    }
    infinity::CastExpr* cast_expr = new infinity::CastExpr(std::move(*data_type_result));
    cast_expr->expr_ = (yyvsp[-3].expr_t);
```

[↑ Back to docs](parser_cpp_docs.md)

### `Cause`

```
  yynerrs = 0;
  yychar = YYEMPTY; /* Cause a token to be read.  */

```

[↑ Back to docs](parser_cpp_docs.md)

### `CheckStatement`

```
    infinity::AdminStatement* admin_stmt;
    infinity::CheckStatement* check_stmt;

```

[↑ Back to docs](parser_cpp_docs.md)

### `CheckStmtType`

```
    (yyval.check_stmt) = new infinity::CheckStatement();
    (yyval.check_stmt)->check_type_ = infinity::CheckStmtType::kSystem;
}
```

[↑ Back to docs](parser_cpp_docs.md)

### `Cleanup`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::CleanupCmd>();
}
```

[↑ Back to docs](parser_cpp_docs.md)

### `CleanupCmd`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::CleanupCmd>();
}
```

[↑ Back to docs](parser_cpp_docs.md)

### `ColumnDef`

```
    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
    infinity::TableEl...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ColumnExpr`

```
                         {
    infinity::ColumnExpr* column_expr = new infinity::ColumnExpr();
    ParserHelper::ToLower((yyvsp[0].str_value));
```

[↑ Back to docs](parser_cpp_docs.md)

### `ColumnType`

```
    infinity::ColumnDef*              table_column_t;
    infinity::ColumnType*              column_type_t;
    std::vector<std::unique_ptr<infinity::...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CommandStatement`

```
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `CompactStatement`

```
    infinity::CommandStatement* command_stmt;
    infinity::CompactStatement* compact_stmt;
    infinity::AdminStatement* admin_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `ConflictType`

```
    (yyval.create_stmt)->create_info_ = create_schema_info;
    (yyval.create_stmt)->create_info_->conflict_type_ = (yyvsp[-3].bool_value) ? infinity:...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Conflicting`

```
    if (!$$->trySetNullableExplicit()) {
        yyerror(&yyloc, result, scanner, ("Conflicting nullability constraints for " + std::string{$1}).c_str...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ConstantExpr`

```
    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
    std::vector<infinity::ParsedExpr*>*    expr_arra...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ConstraintType`

```
    std::vector<std::unique_ptr<infinity::ColumnType>>*     column_type_array_t;
    infinity::ConstraintType          column_constraint_t;
    std::s...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Copy`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_cpp_docs.md)

### `CopyFileType`

```
    if (strcasecmp((yyvsp[0].str_value), "csv") == 0) {
        (yyval.copy_option_t)->file_type_ = infinity::CopyFileType::kCSV;
        free((yyvsp[...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CopyOption`

```
    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
    std::vector<infinity::CopyOption*>* copy_option_array;
```

[↑ Back to docs](parser_cpp_docs.md)

### `CopyOptionType`

```
        switch(option_ptr->option_type_) {
            case infinity::CopyOptionType::kFormat: {
                (yyval.copy_stmt)->copy_file_type_ = ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CopyStatement`

```
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Copyright`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_cpp_docs.md)

### `Count`

```
#  if defined __GNUC__ && 1 < __GNUC__
#   define YYCOPY(Dst, Src, Count) \
      __builtin_memcpy (Dst, Src, YY_CAST (YYSIZE_T, (Count)) * sizeof (*(...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CreateCollectionInfo`

```
    (yyval.create_stmt) = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateCollectionInfo> create_collection_info = std::make_shar...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CreateIndexInfo`

```
                                                           {
    std::shared_ptr<infinity::CreateIndexInfo> create_index_info = std::make_shared<infin...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CreateSchemaInfo`

```
    (yyval.create_stmt) = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateSchemaInfo> create_schema_info = std::make_shared<infin...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CreateStatement`

```
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `CreateTableInfo`

```
    (yyval.create_stmt) = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateTableInfo> create_table_info = std::make_shared<infinit...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CreateViewInfo`

```
    (yyval.create_stmt) = new infinity::CreateStatement();
    std::shared_ptr<infinity::CreateViewInfo> create_view_info = std::make_shared<infinity:...
```

[↑ Back to docs](parser_cpp_docs.md)

### `CrossProductReference`

```
                                           {
    infinity::CrossProductReference* cross_product_ref = nullptr;
    if((yyvsp[-2].table_reference_t)->t...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Cumulated`

```
  int yycount = 0;
  /* Cumulated lengths of YYARG.  */
  YYPTRDIFF_T yysize = 0;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Current`

```
#ifndef YYLLOC_DEFAULT
# define YYLLOC_DEFAULT(Current, Rhs, N)                                \
    do                                               ...
```

[↑ Back to docs](parser_cpp_docs.md)


## D

### `DATA`

```
    PROPERTIES = 286,
    DATABASE = 287,
    TABLE = 288,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DATABASE`

```
    PROPERTIES = 286,
    DATABASE = 287,
    TABLE = 288,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DATABASES`

```
    TASKS = 295,
    DATABASES = 296,
    SEGMENT = 297,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DATE`

```
    DROP = 265,
    UPDATE = 266,
    DELETE = 267,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DATETIME`

```
    TIME = 357,
    DATETIME = 358,
    FLOAT16 = 359,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DAY`

```
    HOURS = 399,
    DAY = 400,
    DAYS = 401,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DAYS`

```
    DAY = 400,
    DAYS = 401,
    MONTH = 402,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DECIMAL`

```
    REAL = 354,
    DECIMAL = 355,
    DATE = 356,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DEFAULT`

```
    IS = 387,
    DEFAULT = 388,
    COMMENT = 389,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DEFAULT_MATCH_SPARSE_TOP_N`

```
    // topn and options
    match_sparse_expr->SetOptParams(infinity::DEFAULT_MATCH_SPARSE_TOP_N, (yyvsp[0].with_index_param_list_t));
}
```

[↑ Back to docs](parser_cpp_docs.md)

### `DEFAULT_MATCH_VECTOR_TOP_N`

```

    match_vector_expr->topn_ = infinity::DEFAULT_MATCH_VECTOR_TOP_N;
    match_vector_expr->filter_expr_.reset((yyvsp[-2].expr_t));
```

[↑ Back to docs](parser_cpp_docs.md)

### `DELETE`

```
    UPDATE = 266,
    DELETE = 267,
    COPY = 268,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DELIMITER`

```
    WITH = 333,
    DELIMITER = 334,
    FORMAT = 335,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DESC`

```
    ASC = 325,
    DESC = 326,
    IF = 327,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DISTINCT`

```
    CROSS = 319,
    DISTINCT = 320,
    WHERE = 321,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DOUBLE`

```
    STRING = 259,
    DOUBLE_VALUE = 260,
    LONG_VALUE = 261,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DOUBLE_VALUE`

```
    STRING = 259,
    DOUBLE_VALUE = 260,
    LONG_VALUE = 261,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DROP`

```
    INSERT = 264,
    DROP = 265,
    UPDATE = 266,
```

[↑ Back to docs](parser_cpp_docs.md)

### `DST`

```
#if defined YYCOPY_NEEDED && YYCOPY_NEEDED
/* Copy COUNT objects from SRC to DST.  The source and destination do
   not overlap.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `DUMP`

```
    RENAME = 280,
    DUMP = 281,
    EXCEPT = 282,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Debug`

```
# define YY_SQL_PARSER_H_INCLUDED
/* Debug traces.  */
#ifndef SQLDEBUG
```

[↑ Back to docs](parser_cpp_docs.md)

### `Default`

```

  /* YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
     Performed when YYTABLE does not specify something else to do.  Zero
```

[↑ Back to docs](parser_cpp_docs.md)

### `DeleteStatement`

```
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
    infinity::CreateStatement* create_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Deleting`

```
  if (!yymsg)
    yymsg = "Deleting";
  YY_SYMBOL_PRINT (yymsg, yytype, yyvaluep, yylocationp);
```

[↑ Back to docs](parser_cpp_docs.md)

### `Determine`

```

  /* Now 'shift' the result of the reduction.  Determine what state
     that goes to, based on the state we popped back to and the rule
```

[↑ Back to docs](parser_cpp_docs.md)

### `Discard`

```

  /* Discard the shifted token.  */
  yychar = YYEMPTY;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Don`

```
       case, just report a simple "syntax error".
     - Don't assume there isn't a lookahead just because this state is a
       consistent state wit...
```

[↑ Back to docs](parser_cpp_docs.md)

### `DropCollectionInfo`

```
    (yyval.drop_stmt) = new infinity::DropStatement();
    std::shared_ptr<infinity::DropCollectionInfo> drop_collection_info = std::make_unique<infin...
```

[↑ Back to docs](parser_cpp_docs.md)

### `DropColumnsStatement`

```
                                                              {
    auto *ret = new infinity::DropColumnsStatement((yyvsp[-5].table_name_t)->schema_na...
```

[↑ Back to docs](parser_cpp_docs.md)

### `DropIndexInfo`

```
    (yyval.drop_stmt) = new infinity::DropStatement();
    std::shared_ptr<infinity::DropIndexInfo> drop_index_info = std::make_shared<infinity::DropI...
```

[↑ Back to docs](parser_cpp_docs.md)

### `DropSchemaInfo`

```
    (yyval.drop_stmt) = new infinity::DropStatement();
    std::shared_ptr<infinity::DropSchemaInfo> drop_schema_info = std::make_shared<infinity::Dro...
```

[↑ Back to docs](parser_cpp_docs.md)

### `DropStatement`

```
    infinity::CreateStatement* create_stmt;
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `DropTableInfo`

```
    (yyval.drop_stmt) = new infinity::DropStatement();
    std::shared_ptr<infinity::DropTableInfo> drop_table_info = std::make_unique<infinity::DropT...
```

[↑ Back to docs](parser_cpp_docs.md)

### `DropViewInfo`

```
    (yyval.drop_stmt) = new infinity::DropStatement();
    std::shared_ptr<infinity::DropViewInfo> drop_view_info = std::make_unique<infinity::DropVie...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Dst`

```
#  if defined __GNUC__ && 1 < __GNUC__
#   define YYCOPY(Dst, Src, Count) \
      __builtin_memcpy (Dst, Src, YY_CAST (YYSIZE_T, (Count)) * sizeof (*(...
```

[↑ Back to docs](parser_cpp_docs.md)

### `DumpIndexCmd`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::DumpIndexCmd>((yyvsp...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Duplicate`

```
    if((yyvsp[-1].column_constraints_t)->contains((yyvsp[0].column_constraint_t))) {
        yyerror(&yyloc, scanner, result, "Duplicate column constr...
```

[↑ Back to docs](parser_cpp_docs.md)


## E

### `ELSE`

```
    CASE = 340,
    ELSE = 341,
    THEN = 342,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EMBEDDING`

```
    TUPLE = 374,
    EMBEDDING = 375,
    VECTOR = 376,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ENABLE_NLS`

```
#ifndef YY_
# if defined YYENABLE_NLS && YYENABLE_NLS
#  if ENABLE_NLS
```

[↑ Back to docs](parser_cpp_docs.md)

### `END`

```
    CAST = 338,
    END = 339,
    CASE = 340,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EQUAL`

```
    YEARS = 405,
    EQUAL = 406,
    NOT_EQ = 407,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EXCEPT`

```
    DUMP = 281,
    EXCEPT = 282,
    FLUSH = 283,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EXECUTE`

```
    ALTER = 272,
    EXECUTE = 273,
    PREPARE = 274,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EXISTS`

```
    NOT = 328,
    EXISTS = 329,
    IN = 330,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EXIT_SUCCESS`

```
#    define YYSTACK_ALLOC alloca
#    if ! defined _ALLOCA_H && ! defined EXIT_SUCCESS
#     include <stdlib.h> /* INFRINGES ON USER NAME SPACE */
```

[↑ Back to docs](parser_cpp_docs.md)

### `EXPLAIN`

```
    SET = 269,
    EXPLAIN = 270,
    SHOW = 271,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EXPORT`

```
    OFF = 424,
    EXPORT = 425,
    CONFIGS = 426,
```

[↑ Back to docs](parser_cpp_docs.md)

### `EXTRACT`

```
    OR = 412,
    EXTRACT = 413,
    LIKE = 414,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Each`

```

        /* Each stack pointer address is followed by the size of the
           data in use in that stack, in bytes.  This used to be a
```

[↑ Back to docs](parser_cpp_docs.md)

### `Else`

```

  /* Else will try to reuse lookahead token after shifting the error
     token.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `EmbeddingDataType`

```
#line 919 "parser.y"
        { (yyval.column_type_t) = new infinity::ColumnType{infinity::LogicalType::kBoolean, 0, 0, 0, infinity::EmbeddingDataType:...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Empty`

```
    if(create_schema_info->schema_name_.empty()) {
        yyerror(&yyloc, scanner, result, "Empty database name is given.");
        YYERROR;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Enable`

```

/* Enable debugging if requested.  */
#if SQLDEBUG
```

[↑ Back to docs](parser_cpp_docs.md)

### `Enabling`

```

/* Enabling verbose error messages.  */
#ifdef YYERROR_VERBOSE
```

[↑ Back to docs](parser_cpp_docs.md)

### `Entering`

```
yysetstate:
  YYDPRINTF ((stderr, "Entering state %d\n", yystate));
  YY_ASSERT (0 <= yystate && yystate < YYNSTATES);
```

[↑ Back to docs](parser_cpp_docs.md)

### `Error`

```

/* Error token number */
#define YYTERROR        1
```

[↑ Back to docs](parser_cpp_docs.md)

### `Error1`

```
    if (!check) {
        goto Error1;
    }
```

[↑ Back to docs](parser_cpp_docs.md)

### `Error2`

```
    if (!check) {
        goto Error2;
    }
```

[↑ Back to docs](parser_cpp_docs.md)

### `Error3`

```
    if (!check) {
        goto Error3;
    }
```

[↑ Back to docs](parser_cpp_docs.md)

### `Error4`

```
    if (!check) {
        goto Error4;
    }
```

[↑ Back to docs](parser_cpp_docs.md)

### `ExecuteStatement`

```
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
    infinity::AlterStatement*   alter_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `ExplainStatement`

```
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `ExplainType`

```

    infinity::ExplainType             explain_type_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `ExportCmd`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::ExportCmd>((yyvsp[0]...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ExportType`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::ExportCmd>((yyvsp[0]...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Extend`

```
# else /* defined YYSTACK_RELOCATE */
      /* Extend the stack our own way.  */
      if (YYMAXDEPTH <= yystacksize)
```

[↑ Back to docs](parser_cpp_docs.md)

### `External`

```
# ifdef YYPRINT
/* YYTOKNUM[NUM] -- (External) token number corresponding to the
   (internal) symbol number NUM (which must be that of a token).  */
```

[↑ Back to docs](parser_cpp_docs.md)


## F

### `FALSE`

```
    TRUE = 391,
    FALSE = 392,
    INTERVAL = 393,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FILE`

```
    CONFIG = 427,
    PROFILES = 428,
    VARIABLES = 429,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FILES`

```
    CONFIG = 427,
    PROFILES = 428,
    VARIABLES = 429,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FITNESS`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `FLOAT`

```
    VARCHAR = 351,
    FLOAT = 352,
    DOUBLE = 353,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FLOAT16`

```
    DATETIME = 358,
    FLOAT16 = 359,
    BFLOAT16 = 360,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FLUSH`

```
    EXCEPT = 282,
    FLUSH = 283,
    USE = 284,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FOLLOWER`

```
    LEADER = 442,
    FOLLOWER = 443,
    LEARNER = 444,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FOR`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `FORMAT`

```
    DELIMITER = 334,
    FORMAT = 335,
    HEADER = 336,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FROM`

```
    IN = 330,
    FROM = 331,
    TO = 332,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FULL`

```
    OUTER = 315,
    FULL = 316,
    ON = 317,
```

[↑ Back to docs](parser_cpp_docs.md)

### `FUSION`

```
    QUERIES = 438,
    FUSION = 439,
    ROWLIMIT = 440,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Fall`

```
  yyresult = 2;
  /* Fall through.  */
#endif
```

[↑ Back to docs](parser_cpp_docs.md)

### `File`

```

#  define YY_LOCATION_PRINT(File, Loc)          \
  yy_location_print_ (File, &(Loc))
```

[↑ Back to docs](parser_cpp_docs.md)

### `First`

```

/* First part of user prologue.  */
#line 2 "parser.y"
```

[↑ Back to docs](parser_cpp_docs.md)

### `FlushStatement`

```
    infinity::ExplainStatement* explain_stmt;
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `FlushType`

```
    (yyval.flush_stmt) = new infinity::FlushStatement();
    (yyval.flush_stmt)->type_ = infinity::FlushType::kData;
}
```

[↑ Back to docs](parser_cpp_docs.md)

### `For`

```
        switch(option_ptr->option_type_) {
            case infinity::CopyOptionType::kFormat: {
                (yyval.copy_stmt)->copy_file_type_ = ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Foundation`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_cpp_docs.md)

### `Free`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_cpp_docs.md)

### `From`

```
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param_list = infinity::InitParameter::MakeInitParameterList((yyvsp[-1].with_index_para...
```

[↑ Back to docs](parser_cpp_docs.md)

### `FunctionExpr`

```
                                   {
    infinity::FunctionExpr* func_expr = new infinity::FunctionExpr();
    ParserHelper::ToLower((yyvsp[-2].str_va...
```

[↑ Back to docs](parser_cpp_docs.md)

### `FusionExpr`

```
                                    {
    infinity::FusionExpr* fusion_expr = new infinity::FusionExpr();
    fusion_expr->method_ = std::string((yyvs...
```

[↑ Back to docs](parser_cpp_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__) || defined(__clang__)
#pragma GCC diagnostic ignored "-Wunused-but-set-variable"
#endif
```

[↑ Back to docs](parser_cpp_docs.md)

### `GCCs`

```
/* The semantic value of the lookahead symbol.  */
/* Default value used for initialization, for pacifying older GCCs
   or non-GCC compilers.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `GLOBAL`

```
    SESSION = 422,
    GLOBAL = 423,
    OFF = 424,
```

[↑ Back to docs](parser_cpp_docs.md)

### `GNU`

```
/* A Bison parser, made by GNU Bison 3.5.1.  */

```

[↑ Back to docs](parser_cpp_docs.md)

### `GREATER_EQ`

```
    LESS_EQ = 408,
    GREATER_EQ = 409,
    BETWEEN = 410,
```

[↑ Back to docs](parser_cpp_docs.md)

### `GROUP`

```
    SYSTEM = 306,
    GROUP = 307,
    BY = 308,
```

[↑ Back to docs](parser_cpp_docs.md)

### `General`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Get`

```
    {
      /* Get the current used size of the three stacks, in elements.  */
      YYPTRDIFF_T yysize = yyssp - yyss + 1;
```

[↑ Back to docs](parser_cpp_docs.md)

### `GetDataTypeFromColumnType`

```
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param_list = infinity::InitParameter::MakeInitParameterList((yyvsp[-1].with_index_para...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Give`

```
      {
        /* Give user a chance to reallocate the stack.  Use copies of
           these so that the &'s don't force the real ones into
```

[↑ Back to docs](parser_cpp_docs.md)


## H

### `HAVING`

```
    BY = 308,
    HAVING = 309,
    AS = 310,
```

[↑ Back to docs](parser_cpp_docs.md)

### `HEADER`

```
    FORMAT = 335,
    HEADER = 336,
    HIGHLIGHT = 337,
```

[↑ Back to docs](parser_cpp_docs.md)

### `HIGHLIGHT`

```
    HEADER = 336,
    HIGHLIGHT = 337,
    CAST = 338,
```

[↑ Back to docs](parser_cpp_docs.md)

### `HISTORY`

```
    ALLOCATION = 461,
    HISTORY = 462,
    CHECK = 463,
```

[↑ Back to docs](parser_cpp_docs.md)

### `HOUR`

```
    MINUTES = 397,
    HOUR = 398,
    HOURS = 399,
```

[↑ Back to docs](parser_cpp_docs.md)

### `HOURS`

```
    HOUR = 398,
    HOURS = 399,
    DAY = 400,
```

[↑ Back to docs](parser_cpp_docs.md)

### `HUGEINT`

```
    BIGINT = 349,
    HUGEINT = 350,
    VARCHAR = 351,
```

[↑ Back to docs](parser_cpp_docs.md)

### `However`

```
       (from LALR or IELR) and default reductions corrupt the expected
       token list.  However, the list is correct for canonical LR with
       o...
```

[↑ Back to docs](parser_cpp_docs.md)


## I

### `IDENTIFIER`

```
  {
    IDENTIFIER = 258,
    STRING = 259,
```

[↑ Back to docs](parser_cpp_docs.md)

### `IELR`

```
       scanner and before detecting a syntax error.  Thus, state merging
       (from LALR or IELR) and default reductions corrupt the expected
      ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `IGNORE`

```
    COMMENT = 389,
    IGNORE = 390,
    TRUE = 391,
```

[↑ Back to docs](parser_cpp_docs.md)

### `IMPORT`

```
    CHECKPOINT = 465,
    IMPORT = 466,
    NUMBER = 467
```

[↑ Back to docs](parser_cpp_docs.md)

### `INDEX`

```
    VIEW = 293,
    INDEX = 294,
    TASKS = 295,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INDEXES`

```
    COLUMNS = 302,
    INDEXES = 303,
    CHUNK = 304,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INFRINGES`

```
   There are some unavoidable exceptions within include files to
   define necessary library symbols; they are noted "INFRINGES ON
   USER NAME SPACE"...
```

[↑ Back to docs](parser_cpp_docs.md)

### `INNER`

```
    ON = 317,
    INNER = 318,
    CROSS = 319,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INSERT`

```
    SELECT = 263,
    INSERT = 264,
    DROP = 265,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INT`

```
#   define YY_CAST(Type, Val) static_cast<Type> (Val)
#   define YY_REINTERPRET_CAST(Type, Val) reinterpret_cast<Type> (Val)
#  else
```

[↑ Back to docs](parser_cpp_docs.md)

### `INTEGER`

```
    BOOLEAN = 344,
    INTEGER = 345,
    INT = 346,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INTERSECT`

```
    ALL = 276,
    INTERSECT = 277,
    COMPACT = 278,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INTERVAL`

```
    FALSE = 392,
    INTERVAL = 393,
    SECOND = 394,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INTO`

```
    TABLES = 290,
    INTO = 291,
    VALUES = 292,
```

[↑ Back to docs](parser_cpp_docs.md)

### `INT_MAX`

```

#if defined __UINT_LEAST8_MAX__ && __UINT_LEAST8_MAX__ <= __INT_MAX__
typedef __UINT_LEAST8_TYPE__ yytype_uint8;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Identify`

```

/* Identify Bison output.  */
#define YYBISON 1
```

[↑ Back to docs](parser_cpp_docs.md)

### `IfExistsInfo`

```

    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `IfNotExistsInfo`

```
    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `InExpr`

```
                                       {
    infinity::InExpr* in_expr = new infinity::InExpr(true);
    in_expr->left_ = (yyvsp[-4].expr_t);
```

[↑ Back to docs](parser_cpp_docs.md)

### `Inc`

```
   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.

```

[↑ Back to docs](parser_cpp_docs.md)

### `Index`

```

    infinity::IndexInfo* index_info_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `IndexInfo`

```

    infinity::IndexInfo* index_info_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `IndexType`

```
    ParserHelper::ToLower((yyvsp[-1].str_value));
    infinity::IndexType index_type = infinity::IndexType::kInvalid;
    if(strcmp((yyvsp[-1].str_val...
```

[↑ Back to docs](parser_cpp_docs.md)

### `InitDistanceType`

```
    ParserHelper::ToLower((yyvsp[-10].str_value));
    bool check = match_vector_expr->InitDistanceType((yyvsp[-10].str_value));
    if (!check) {
```

[↑ Back to docs](parser_cpp_docs.md)

### `InitEmbedding`

```
    if (auto* const_expr = dynamic_cast<infinity::ConstantExpr*>((yyvsp[-14].expr_t))) {
        check = match_vector_expr->InitEmbedding((yyvsp[-12]....
```

[↑ Back to docs](parser_cpp_docs.md)

### `InitParameter`

```

    infinity::InitParameter*        index_param_t;
    std::vector<infinity::InitParameter*>* index_param_list_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Initialize`

```
{
  // Initialize
  yylloc.first_column = 0;
```

[↑ Back to docs](parser_cpp_docs.md)

### `InsertRowExpr`

```
    std::vector<infinity::ParsedExpr*>*    expr_array_t;
    std::vector<infinity::InsertRowExpr*>*    insert_row_list_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `InsertStatement`

```
    infinity::CopyStatement*   copy_stmt;
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Internationalized`

```
  enum { YYERROR_VERBOSE_ARGS_MAXIMUM = 5 };
  /* Internationalized format string. */
  const char *yyformat = YY_NULLPTR;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Invalid`

```
#line 919 "parser.y"
        { (yyval.column_type_t) = new infinity::ColumnType{infinity::LogicalType::kBoolean, 0, 0, 0, infinity::EmbeddingDataType:...
```

[↑ Back to docs](parser_cpp_docs.md)

### `IsError`

```
yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg) {
    if(result->IsError()) return ;

```

[↑ Back to docs](parser_cpp_docs.md)


## J

### `JOIN`

```
    NATURAL = 311,
    JOIN = 312,
    LEFT = 313,
```

[↑ Back to docs](parser_cpp_docs.md)

### `JobAfterParser`

```
    (yyvsp[-1].str_value) = nullptr;
    fusion_expr->JobAfterParser();
    (yyval.expr_t) = fusion_expr.release();
```

[↑ Back to docs](parser_cpp_docs.md)

### `JoinReference`

```
                                                                    {
    infinity::JoinReference* join_reference = new infinity::JoinReference();
   ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `JoinType`

```
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                join_type_t;

```

[↑ Back to docs](parser_cpp_docs.md)


## K

### `KEY`

```
    PRIMARY = 383,
    KEY = 384,
    UNIQUE = 385,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Keep`

```
  /* The number of symbols on the RHS of the reduced rule.
     Keep to zero when no symbol should be popped.  */
  int yylen = 0;
```

[↑ Back to docs](parser_cpp_docs.md)

### `KnnExpr`

```
                                                                                                                                                      ...
```

[↑ Back to docs](parser_cpp_docs.md)


## L

### `LALR`

```

/* C LALR(1) parser skeleton written by Richard Stallman, by
   simplifying the original so-called "semantic" parser.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `LEADER`

```
    ADMIN = 441,
    LEADER = 442,
    FOLLOWER = 443,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LEARNER`

```
    FOLLOWER = 443,
    LEARNER = 444,
    CONNECT = 445,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LEFT`

```
    JOIN = 312,
    LEFT = 313,
    RIGHT = 314,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LESS_EQ`

```
    NOT_EQ = 407,
    LESS_EQ = 408,
    GREATER_EQ = 409,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LIKE`

```
    EXTRACT = 413,
    LIKE = 414,
    DATA = 415,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LIMIT`

```
    ORDER = 322,
    LIMIT = 323,
    OFFSET = 324,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LINE`

```
    POINT = 364,
    LINE = 365,
    LSEG = 366,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LOG`

```
    DATA = 415,
    LOG = 416,
    BUFFER = 417,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LOGS`

```
    VARIABLE = 430,
    LOGS = 431,
    CATALOGS = 432,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LONG_MAX`

```
#  define YYPTRDIFF_T long
#  define YYPTRDIFF_MAXIMUM LONG_MAX
# endif
```

[↑ Back to docs](parser_cpp_docs.md)

### `LONG_VALUE`

```
    DOUBLE_VALUE = 260,
    LONG_VALUE = 261,
    CREATE = 262,
```

[↑ Back to docs](parser_cpp_docs.md)

### `LSEG`

```
    LINE = 365,
    LSEG = 366,
    BOX = 367,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Last`

```
#define YYFINAL  138
/* YYLAST -- Last index in YYTABLE.  */
#define YYLAST   1570
```

[↑ Back to docs](parser_cpp_docs.md)

### `License`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Limit`

```
            }
            case infinity::CopyOptionType::kLimit: {
                (yyval.copy_stmt)->limit_ = option_ptr->limit_;
```

[↑ Back to docs](parser_cpp_docs.md)

### `LiteralType`

```
                      {
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kString);
    const_expr->str_value...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Loc`

```

/* Location type.  */
#if ! defined SQLLTYPE && ! defined SQLLTYPE_IS_DECLARED
```

[↑ Back to docs](parser_cpp_docs.md)

### `Location`

```

/* Location type.  */
#if ! defined SQLLTYPE && ! defined SQLLTYPE_IS_DECLARED
```

[↑ Back to docs](parser_cpp_docs.md)

### `LogicalType`

```
#line 919 "parser.y"
        { (yyval.column_type_t) = new infinity::ColumnType{infinity::LogicalType::kBoolean, 0, 0, 0, infinity::EmbeddingDataType:...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Lookahead`

```
  int yyresult;
  /* Lookahead token as an internal (translated) token number.  */
  int yytoken = 0;
```

[↑ Back to docs](parser_cpp_docs.md)


## M

### `MATCH`

```
    SEARCH = 434,
    MATCH = 435,
    MAXSIM = 436,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MAXSIM`

```
    MATCH = 435,
    MAXSIM = 436,
    QUERY = 437,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MEMINDEX`

```
    TRANSACTION = 419,
    MEMINDEX = 420,
    USING = 421,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MEMORY`

```
    FILES = 459,
    MEMORY = 460,
    ALLOCATION = 461,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MERCHANTABILITY`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `MINUTE`

```
    SECONDS = 395,
    MINUTE = 396,
    MINUTES = 397,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MINUTES`

```
    MINUTE = 396,
    MINUTES = 397,
    HOUR = 398,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MONTH`

```
    DAYS = 401,
    MONTH = 402,
    MONTHS = 403,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MONTHS`

```
    MONTH = 402,
    MONTHS = 403,
    YEAR = 404,
```

[↑ Back to docs](parser_cpp_docs.md)

### `MULTIVECTOR`

```
    VECTOR = 376,
    MULTIVECTOR = 377,
    TENSOR = 378,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Make`

```
    std::shared_ptr<infinity::ParsedExpr> default_expr((yyvsp[0].const_expr_t));
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param...
```

[↑ Back to docs](parser_cpp_docs.md)

### `MakeInitParameterList`

```
    std::shared_ptr<infinity::ParsedExpr> default_expr((yyvsp[0].const_expr_t));
    std::vector<std::unique_ptr<infinity::InitParameter>> index_param...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ManualCompactStatement`

```

    (yyval.compact_stmt) = new infinity::ManualCompactStatement(std::move(schema_name), std::move(table_name));
    delete (yyvsp[0].table_name_t);
```

[↑ Back to docs](parser_cpp_docs.md)

### `MatchExpr`

```
                                                                                   {
    infinity::MatchExpr* match_text_expr = new infinity::MatchExp...
```

[↑ Back to docs](parser_cpp_docs.md)

### `MatchSparseExpr`

```
                                                                                                                                                      ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `MatchTensorExpr`

```
                                                                                                                                        {
    auto mat...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Msgid`

```
#   include <libintl.h> /* INFRINGES ON USER NAME SPACE */
#   define YY_(Msgid) dgettext ("bison-runtime", Msgid)
#  endif
```

[↑ Back to docs](parser_cpp_docs.md)


## N

### `NAME`

```
   define necessary library symbols; they are noted "INFRINGES ON
   USER NAME SPACE" below.  */

```

[↑ Back to docs](parser_cpp_docs.md)

### `NATURAL`

```
    AS = 310,
    NATURAL = 311,
    JOIN = 312,
```

[↑ Back to docs](parser_cpp_docs.md)

### `NODE`

```
    STANDALONE = 446,
    NODES = 447,
    NODE = 448,
```

[↑ Back to docs](parser_cpp_docs.md)

### `NODES`

```
    STANDALONE = 446,
    NODES = 447,
    NODE = 448,
```

[↑ Back to docs](parser_cpp_docs.md)

### `NOT`

```
    IF = 327,
    NOT = 328,
    EXISTS = 329,
```

[↑ Back to docs](parser_cpp_docs.md)

### `NOT_EQ`

```
    EQUAL = 406,
    NOT_EQ = 407,
    LESS_EQ = 408,
```

[↑ Back to docs](parser_cpp_docs.md)

### `NTERM`

```

  /* YYPGOTO[NTERM-NUM].  */
static const yytype_int16 yypgoto[] =
```

[↑ Back to docs](parser_cpp_docs.md)

### `NULLABLE`

```
    UNIQUE = 385,
    NULLABLE = 386,
    IS = 387,
```

[↑ Back to docs](parser_cpp_docs.md)

### `NUM`

```
    IMPORT = 466,
    NUMBER = 467
  };
```

[↑ Back to docs](parser_cpp_docs.md)

### `NUMBER`

```
    IMPORT = 466,
    NUMBER = 467
  };
```

[↑ Back to docs](parser_cpp_docs.md)

### `Narrow`

```

/* Narrow types that promote to a signed type and that can represent a
   signed or unsigned integer of at least N bits.  In tables they can
```

[↑ Back to docs](parser_cpp_docs.md)

### `Next`

```
      yytoken = YYTRANSLATE (yychar);
      YY_SYMBOL_PRINT ("Next token is", yytoken, &yylval, &yylloc);
    }
```

[↑ Back to docs](parser_cpp_docs.md)

### `NodeRole`

```
     (yyval.admin_stmt)->admin_type_ = infinity::AdminStmtType::kSetRole;
     (yyval.admin_stmt)->node_role_ = infinity::NodeRole::kAdmin;
}
```

[↑ Back to docs](parser_cpp_docs.md)

### `Nonzero`

```

/* Nonzero means print parse trace.  It is left uninitialized so that
   multiple parsers can coexist.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `Not`

```
    // infinity::IfExistsInfo*        if_exists_info_t;
    infinity::IfNotExistsInfo*     if_not_exists_info_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `Nothing`

```
#ifndef YY_INITIAL_VALUE
# define YY_INITIAL_VALUE(Value) /* Nothing. */
#endif
```

[↑ Back to docs](parser_cpp_docs.md)

### `Now`

```
      yychar = yytoken = YYEOF;
      YYDPRINTF ((stderr, "Now at end of input.\n"));
    }
```

[↑ Back to docs](parser_cpp_docs.md)

### `Number`

```

/* YYNTOKENS -- Number of terminals.  */
#define YYNTOKENS  231
```

[↑ Back to docs](parser_cpp_docs.md)


## O

### `OBJECT`

```
    PERSISTENCE = 456,
    OBJECT = 457,
    OBJECTS = 458,
```

[↑ Back to docs](parser_cpp_docs.md)

### `OBJECTS`

```
    OBJECT = 457,
    OBJECTS = 458,
    FILES = 459,
```

[↑ Back to docs](parser_cpp_docs.md)

### `OFF`

```
    LIMIT = 323,
    OFFSET = 324,
    ASC = 325,
```

[↑ Back to docs](parser_cpp_docs.md)

### `OFFSET`

```
    LIMIT = 323,
    OFFSET = 324,
    ASC = 325,
```

[↑ Back to docs](parser_cpp_docs.md)

### `OPTIMIZE`

```
    USE = 284,
    OPTIMIZE = 285,
    PROPERTIES = 286,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ORDER`

```
    WHERE = 321,
    ORDER = 322,
    LIMIT = 323,
```

[↑ Back to docs](parser_cpp_docs.md)

### `OUTER`

```
    RIGHT = 314,
    OUTER = 315,
    FULL = 316,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Offset`

```
            }
            case infinity::CopyOptionType::kOffset: {
                (yyval.copy_stmt)->offset_ = option_ptr->offset_;
```

[↑ Back to docs](parser_cpp_docs.md)

### `One`

```
     approach of translating immediately before every use of yytoken.
     One alternative is translating here after every semantic action,
     but t...
```

[↑ Back to docs](parser_cpp_docs.md)

### `OptimizeStatement`

```
    infinity::FlushStatement*  flush_stmt;
    infinity::OptimizeStatement*  optimize_stmt;
    infinity::CommandStatement* command_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `OrderByExpr`

```

    infinity::OrderByExpr*            order_by_expr_t;
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `OrderType`

```
    std::vector<infinity::OrderByExpr*>*   order_by_expr_list_t;
    infinity::OrderType               order_by_type_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `Otherwise`

```

     Otherwise, the following line sets YYVAL to garbage.
     This behavior is undocumented and Bison
```

[↑ Back to docs](parser_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](parser_cpp_docs.md)

### `PARTICULAR`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `PATH`

```
    BOX = 367,
    PATH = 368,
    POLYGON = 369,
```

[↑ Back to docs](parser_cpp_docs.md)

### `PERSISTENCE`

```
    CACHE = 455,
    PERSISTENCE = 456,
    OBJECT = 457,
```

[↑ Back to docs](parser_cpp_docs.md)

### `POINT`

```
    UUID = 363,
    POINT = 364,
    LINE = 365,
```

[↑ Back to docs](parser_cpp_docs.md)

### `POLYGON`

```
    PATH = 368,
    POLYGON = 369,
    CIRCLE = 370,
```

[↑ Back to docs](parser_cpp_docs.md)

### `PREPARE`

```
    EXECUTE = 273,
    PREPARE = 274,
    UNION = 275,
```

[↑ Back to docs](parser_cpp_docs.md)

### `PRIMARY`

```
    TEXT = 382,
    PRIMARY = 383,
    KEY = 384,
```

[↑ Back to docs](parser_cpp_docs.md)

### `PROFILES`

```
    CONFIG = 427,
    PROFILES = 428,
    VARIABLES = 429,
```

[↑ Back to docs](parser_cpp_docs.md)

### `PROPERTIES`

```
    OPTIMIZE = 285,
    PROPERTIES = 286,
    DATABASE = 287,
```

[↑ Back to docs](parser_cpp_docs.md)

### `PTRDIFF_MAX`

```

/* On compilers that do not define __PTRDIFF_MAX__ etc., make sure
   <limits.h> and (if available) <stdint.h> are included
```

[↑ Back to docs](parser_cpp_docs.md)

### `PURPOSE`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Pacify`

```
# ifdef YYSTACK_ALLOC
   /* Pacify GCC's 'empty if-body' warning.  */
#  define YYSTACK_FREE(Ptr) do { /* empty */; } while (0)
```

[↑ Back to docs](parser_cpp_docs.md)

### `ParsedExpr`

```

    infinity::ParsedExpr*             expr_t;
    infinity::ConstantExpr*           const_expr_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `ParsedExprType`

```
        for (const auto &expr : expr_array->values_) {
            if(expr->type_ != infinity::ParsedExprType::kConstant) {
                yyerror(&y...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ParserHelper`

```

    ParserHelper::ToLower((yyvsp[-2].str_value));
    create_schema_info->schema_name_ = (yyvsp[-2].str_value);
```

[↑ Back to docs](parser_cpp_docs.md)

### `ParserResult`

```

void yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg);

```

[↑ Back to docs](parser_cpp_docs.md)

### `Performed`

```
  /* YYDEFACT[STATE-NUM] -- Default reduction number in state STATE-NUM.
     Performed when YYTABLE does not specify something else to do.  Zero
    ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Pop`

```

      /* Pop the current state because it cannot handle the error token.  */
      if (yyssp == yyss)
```

[↑ Back to docs](parser_cpp_docs.md)

### `PrepareStatement`

```
    infinity::DropStatement*   drop_stmt;
    infinity::PrepareStatement* prepare_stmt;
    infinity::ExecuteStatement* execute_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Print`

```

/* YY_LOCATION_PRINT -- Print the location on the stream.
   This macro was not mandated originally: define only if we know
```

[↑ Back to docs](parser_cpp_docs.md)

### `Private`

```

/* Print *YYLOCP on YYO.  Private, do not rely on its existence. */

```

[↑ Back to docs](parser_cpp_docs.md)

### `Promoting`

```
   signed or unsigned integer of at least N bits.  In tables they can
   save space and decrease cache pressure.  Promoting to a signed type
   helps ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Ptr`

```
   /* Pacify GCC's 'empty if-body' warning.  */
#  define YYSTACK_FREE(Ptr) do { /* empty */; } while (0)
#  ifndef YYSTACK_ALLOC_MAXIMUM
```

[↑ Back to docs](parser_cpp_docs.md)

### `Public`

```
   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Pull`

```

/* Pull parsers.  */
#define YYPULL 1
```

[↑ Back to docs](parser_cpp_docs.md)

### `Pure`

```

/* Pure parsers.  */
#define YYPURE 2
```

[↑ Back to docs](parser_cpp_docs.md)

### `Push`

```

/* Push parsers.  */
#define YYPUSH 0
```

[↑ Back to docs](parser_cpp_docs.md)


## Q

### `QUERIES`

```
    QUERY = 437,
    QUERIES = 438,
    FUSION = 439,
```

[↑ Back to docs](parser_cpp_docs.md)

### `QUERY`

```
    MAXSIM = 436,
    QUERY = 437,
    QUERIES = 438,
```

[↑ Back to docs](parser_cpp_docs.md)


## R

### `REAL`

```
    DOUBLE = 353,
    REAL = 354,
    DECIMAL = 355,
```

[↑ Back to docs](parser_cpp_docs.md)

### `RECOVER`

```
    SNAPSHOTS = 451,
    RECOVER = 452,
    RESTORE = 453,
```

[↑ Back to docs](parser_cpp_docs.md)

### `REMOVE`

```
    NODE = 448,
    REMOVE = 449,
    SNAPSHOT = 450,
```

[↑ Back to docs](parser_cpp_docs.md)

### `RENAME`

```
    ADD = 279,
    RENAME = 280,
    DUMP = 281,
```

[↑ Back to docs](parser_cpp_docs.md)

### `RESTORE`

```
    RECOVER = 452,
    RESTORE = 453,
    CACHES = 454,
```

[↑ Back to docs](parser_cpp_docs.md)

### `RHS`

```

/* YYLLOC_DEFAULT -- Set CURRENT to span from RHS[1] to RHS[N].
   If N is 0, then set CURRENT to the empty location which ends
```

[↑ Back to docs](parser_cpp_docs.md)

### `RIGHT`

```
    LEFT = 313,
    RIGHT = 314,
    OUTER = 315,
```

[↑ Back to docs](parser_cpp_docs.md)

### `ROWLIMIT`

```
    FUSION = 439,
    ROWLIMIT = 440,
    ADMIN = 441,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Read`

```
yybackup:
  /* Do appropriate processing given the current state.  Read a
     lookahead token if we need one and don't already have one.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `Reading`

```
    {
      YYDPRINTF ((stderr, "Reading a token: "));
      yychar = yylex (&yylval, &yylloc, scanner);
```

[↑ Back to docs](parser_cpp_docs.md)

### `Reducing`

```
  int yyi;
  YYFPRINTF (stderr, "Reducing stack by rule %d (line %d):\n",
             yyrule - 1, yylno);
```

[↑ Back to docs](parser_cpp_docs.md)

### `Refer`

```

    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Release`

```
/*-----------------------------------------------.
| Release the memory associated to this symbol.  |
`-----------------------------------------------...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Relocate`

```

/* Relocate STACK from its old location to the new one.  The
   local variables YYSIZE and YYSTACKSIZE give the old and new number of
```

[↑ Back to docs](parser_cpp_docs.md)

### `RenameTableStatement`

```
                                                              {
    auto *ret = new infinity::RenameTableStatement((yyvsp[-3].table_name_t)->schema_na...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Report`

```
/*------------------------------------------------.
| Report that the YYRULE is going to be reduced.  |
`---------------------------------------------...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Result`

```

void yyerror(YYLTYPE * llocp, void* lexer, infinity::ParserResult* result, const char* msg);

```

[↑ Back to docs](parser_cpp_docs.md)

### `Return`

```
#  else
/* Return the length of YYSTR.  */
static YYPTRDIFF_T
```

[↑ Back to docs](parser_cpp_docs.md)

### `Return1`

```
    match_vector_expr->opt_params_ = (yyvsp[0].with_index_param_list_t);
    goto Return1;
Error1:
```

[↑ Back to docs](parser_cpp_docs.md)

### `Return2`

```
    match_vector_expr->ignore_index_ = true;
    goto Return2;
Error2:
```

[↑ Back to docs](parser_cpp_docs.md)

### `Return3`

```
    match_vector_expr->opt_params_ = (yyvsp[0].with_index_param_list_t);
    goto Return3;
Error3:
```

[↑ Back to docs](parser_cpp_docs.md)

### `Return4`

```
    match_vector_expr->opt_params_ = (yyvsp[0].with_index_param_list_t);
    goto Return4;

```

[↑ Back to docs](parser_cpp_docs.md)

### `Rhs`

```
#ifndef YYLLOC_DEFAULT
# define YYLLOC_DEFAULT(Current, Rhs, N)                                \
    do                                               ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Richard`

```

/* C LALR(1) parser skeleton written by Richard Stallman, by
   simplifying the original so-called "semantic" parser.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `Rule`

```

# define YY_REDUCE_PRINT(Rule)          \
do {                                    \
```

[↑ Back to docs](parser_cpp_docs.md)


## S

### `SEARCH`

```
    CATALOG = 433,
    SEARCH = 434,
    MATCH = 435,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SECOND`

```
    INTERVAL = 393,
    SECOND = 394,
    SECONDS = 395,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SECONDS`

```
    SECOND = 394,
    SECONDS = 395,
    MINUTE = 396,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SEGMENT`

```
    DATABASES = 296,
    SEGMENT = 297,
    SEGMENTS = 298,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SEGMENTS`

```
    SEGMENT = 297,
    SEGMENTS = 298,
    BLOCK = 299,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SELECT`

```
    CREATE = 262,
    SELECT = 263,
    INSERT = 264,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SESSION`

```
    USING = 421,
    SESSION = 422,
    GLOBAL = 423,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SET`

```
    COPY = 268,
    SET = 269,
    EXPLAIN = 270,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SHOW`

```
    EXPLAIN = 270,
    SHOW = 271,
    ALTER = 272,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SMALLINT`

```
    TINYINT = 347,
    SMALLINT = 348,
    BIGINT = 349,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SNAPSHOT`

```
    REMOVE = 449,
    SNAPSHOT = 450,
    SNAPSHOTS = 451,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SNAPSHOTS`

```
    SNAPSHOT = 450,
    SNAPSHOTS = 451,
    RECOVER = 452,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SPACE`

```
   define necessary library symbols; they are noted "INFRINGES ON
   USER NAME SPACE" below.  */

```

[↑ Back to docs](parser_cpp_docs.md)

### `SPARSE`

```
    TENSOR = 378,
    SPARSE = 379,
    TENSORARRAY = 380,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLDEBUG`

```
/* Debug traces.  */
#ifndef SQLDEBUG
# if defined YYDEBUG
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLLTYPE`

```
#define YYSTYPE         SQLSTYPE
#define YYLTYPE         SQLLTYPE
/* Substitute the variable and function names.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLLTYPE_IS_DECLARED`

```
#define SQLLTYPE SQL_LTYPE
#define SQLLTYPE_IS_DECLARED 1

```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLLTYPE_IS_TRIVIAL`

```
# define SQLLTYPE_IS_DECLARED 1
# define SQLLTYPE_IS_TRIVIAL 1
#endif
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLSTYPE`

```
/* Substitute the type names.  */
#define YYSTYPE         SQLSTYPE
#define YYLTYPE         SQLLTYPE
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLSTYPE_IS_DECLARED`

```
/* Value type.  */
#if ! defined SQLSTYPE && ! defined SQLSTYPE_IS_DECLARED
union SQLSTYPE
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLSTYPE_IS_TRIVIAL`

```
typedef union SQLSTYPE SQLSTYPE;
# define SQLSTYPE_IS_TRIVIAL 1
# define SQLSTYPE_IS_DECLARED 1
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQLTOKENTYPE`

```
/* Token type.  */
#ifndef SQLTOKENTYPE
# define SQLTOKENTYPE
```

[↑ Back to docs](parser_cpp_docs.md)

### `SQL_LTYPE`

```

struct SQL_LTYPE {
    int first_line;
```

[↑ Back to docs](parser_cpp_docs.md)

### `SRC`

```
#if defined YYCOPY_NEEDED && YYCOPY_NEEDED
/* Copy COUNT objects from SRC to DST.  The source and destination do
   not overlap.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `STACK`

```

# ifdef YYSTACK_USE_ALLOCA
#  if YYSTACK_USE_ALLOCA
```

[↑ Back to docs](parser_cpp_docs.md)

### `STANDALONE`

```
    CONNECT = 445,
    STANDALONE = 446,
    NODES = 447,
```

[↑ Back to docs](parser_cpp_docs.md)

### `STATE`

```
#define YYNRULES  563
/* YYNSTATES -- Number of states.  */
#define YYNSTATES  1263
```

[↑ Back to docs](parser_cpp_docs.md)

### `STRING`

```
    IDENTIFIER = 258,
    STRING = 259,
    DOUBLE_VALUE = 260,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SYMBOL`

```
#if SQLDEBUG || YYERROR_VERBOSE || 1
/* YYTNAME[SYMBOL-NUM] -- String name of the symbol SYMBOL-NUM.
   First, the terminals, then, starting at YYNTOK...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SYSTEM`

```
    CHUNKS = 305,
    SYSTEM = 306,
    GROUP = 307,
```

[↑ Back to docs](parser_cpp_docs.md)

### `SearchExpr`

```
                                       {
    infinity::SearchExpr* search_expr = new infinity::SearchExpr();
    search_expr->SetExprs((yyvsp[0].expr_...
```

[↑ Back to docs](parser_cpp_docs.md)

### `See`

```
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Publ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SelectStatement`

```
    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
    infinity::CopyStatement*   copy_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Set`

```

    infinity::SetOperatorType         set_operator_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `SetCmd`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::SetCmd>(infinity::Se...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetExprs`

```
    infinity::SearchExpr* search_expr = new infinity::SearchExpr();
    search_expr->SetExprs((yyvsp[0].expr_array_t));
    (yyval.expr_t) = search_ex...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetExtraOptions`

```
    // search options
    match_tensor_expr->SetExtraOptions((yyvsp[-2].str_value));
    match_tensor_expr->SetOptionalFilter((yyvsp[-1].expr_t));
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetMetricType`

```
    ParserHelper::ToLower((yyvsp[-10].str_value));
    match_sparse_expr->SetMetricType((yyvsp[-10].str_value));

```

[↑ Back to docs](parser_cpp_docs.md)

### `SetOperatorType`

```

    infinity::SetOperatorType         set_operator_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `SetOptParams`

```
    // topn and options
    match_sparse_expr->SetOptParams((yyvsp[-8].long_value), (yyvsp[0].with_index_param_list_t));

```

[↑ Back to docs](parser_cpp_docs.md)

### `SetOptionalFilter`

```
    match_tensor_expr->SetExtraOptions((yyvsp[-2].str_value));
    match_tensor_expr->SetOptionalFilter((yyvsp[-1].expr_t));
    (yyval.expr_t) = matc...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetOptions`

```
    (yyvsp[-3].str_value) = nullptr;
    fusion_expr->SetOptions((yyvsp[-1].str_value));
    free((yyvsp[-1].str_value));
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetQuerySparse`

```
    // search sparse and data type
    match_sparse_expr->SetQuerySparse((yyvsp[-12].const_expr_t));

```

[↑ Back to docs](parser_cpp_docs.md)

### `SetQueryTensor`

```
    ParserHelper::ToLower((yyvsp[-6].str_value));
    match_tensor_expr->SetQueryTensor((yyvsp[-6].str_value), (yyvsp[-8].const_expr_t));
    // searc...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetScope`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::SetCmd>(infinity::Se...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetSearchColumn`

```
    // search column
    match_tensor_expr->SetSearchColumn((yyvsp[-10].expr_t));
    // search tensor
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetSearchMethod`

```
    ParserHelper::ToLower((yyvsp[-4].str_value));
    match_tensor_expr->SetSearchMethod((yyvsp[-4].str_value));
    // search options
```

[↑ Back to docs](parser_cpp_docs.md)

### `SetVarType`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::SetCmd>(infinity::Se...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Shift`

```

  /* Shift the lookahead token.  */
  YY_SYMBOL_PRINT ("Shifting", yytoken, &yylval, &yylloc);
```

[↑ Back to docs](parser_cpp_docs.md)

### `Shifting`

```
  /* Shift the lookahead token.  */
  YY_SYMBOL_PRINT ("Shifting", yytoken, &yylval, &yylloc);
  yystate = yyn;
```

[↑ Back to docs](parser_cpp_docs.md)

### `ShowStatement`

```
    infinity::AlterStatement*   alter_stmt;
    infinity::ShowStatement*    show_stmt;
    infinity::ExplainStatement* explain_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `ShowStmtType`

```
    (yyval.show_stmt) = new infinity::ShowStatement();
    (yyval.show_stmt)->show_type_ = infinity::ShowStmtType::kDatabases;
}
```

[↑ Back to docs](parser_cpp_docs.md)

### `Skeleton`

```

/* Skeleton name.  */
#define YYSKELETON_NAME "yacc.c"
```

[↑ Back to docs](parser_cpp_docs.md)

### `SnapshotCmd`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::SnapshotCmd>((yyvsp[...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SnapshotOp`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::SnapshotCmd>((yyvsp[...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SnapshotScope`

```
    (yyval.command_stmt) = new infinity::CommandStatement();
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::SnapshotCmd>((yyvsp[...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Software`

```

   Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2020 Free Software Foundation,
   Inc.
```

[↑ Back to docs](parser_cpp_docs.md)

### `Source`

```
#if SQLDEBUG
  /* YYRLINE[YYN] -- Source line where rule number YYN was defined.  */
static const yytype_int16 yyrline[] =
```

[↑ Back to docs](parser_cpp_docs.md)

### `Src`

```
#  if defined __GNUC__ && 1 < __GNUC__
#   define YYCOPY(Dst, Src, Count) \
      __builtin_memcpy (Dst, Src, YY_CAST (YYSIZE_T, (Count)) * sizeof (*(...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Stack`

```
   stack.  */
# define YYSTACK_RELOCATE(Stack_alloc, Stack)                           \
    do                                                        ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Stack_alloc`

```
   stack.  */
# define YYSTACK_RELOCATE(Stack_alloc, Stack)                           \
    do                                                        ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Stallman`

```

/* C LALR(1) parser skeleton written by Richard Stallman, by
   simplifying the original so-called "semantic" parser.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `Start`

```
        {
          /* Start YYX at -YYN if negative to avoid negative indexes in
             YYCHECK.  In other words, skip the first -YYN actions f...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Starting`

```

  YYDPRINTF ((stderr, "Starting parse\n"));

```

[↑ Back to docs](parser_cpp_docs.md)

### `State`

```

    infinity::BaseStatement*   base_stmt;
    infinity::SelectStatement* select_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Stay`

```
          int yyxbegin = yyn < 0 ? -yyn : 0;
          /* Stay within bounds of both yycheck and yytname.  */
          int yychecklim = YYLAST - yyn ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Store`

```

/* Stored state numbers (used for stacks). */
typedef yytype_int16 yy_state_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Stored`

```

/* Stored state numbers (used for stacks). */
typedef yytype_int16 yy_state_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `String`

```
#if SQLDEBUG || YYERROR_VERBOSE || 1
/* YYTNAME[SYMBOL-NUM] -- String name of the symbol SYMBOL-NUM.
   First, the terminals, then, starting at YYNTOK...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SubqueryExpr`

```
                               {
    infinity::SubqueryExpr* subquery_expr = new infinity::SubqueryExpr();
    subquery_expr->subquery_type_ = infinit...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SubqueryReference`

```
                                       {
    infinity::SubqueryReference* subquery_reference = new infinity::SubqueryReference();
    subquery_referen...
```

[↑ Back to docs](parser_cpp_docs.md)

### `SubqueryType`

```
    infinity::SubqueryExpr* subquery_expr = new infinity::SubqueryExpr();
    subquery_expr->subquery_type_ = infinity::SubqueryType::kScalar;
    sub...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Substitute`

```

/* Substitute the type names.  */
#define YYSTYPE         SQLSTYPE
```

[↑ Back to docs](parser_cpp_docs.md)

### `Suppress`

```

/* Suppress unused-variable warnings by "using" E.  */
#if ! defined lint || defined __GNUC__
```

[↑ Back to docs](parser_cpp_docs.md)

### `Symbol`

```

/* YYTRANSLATE(TOKEN-NUM) -- Symbol number corresponding to TOKEN-NUM
   as returned by yylex, with out-of-bounds checking.  */
```

[↑ Back to docs](parser_cpp_docs.md)


## T

### `TABLE`

```
    DATABASE = 287,
    TABLE = 288,
    COLLECTION = 289,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TABLES`

```
    COLLECTION = 289,
    TABLES = 290,
    INTO = 291,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TASKS`

```
    INDEX = 294,
    TASKS = 295,
    DATABASES = 296,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TENSOR`

```
    MULTIVECTOR = 377,
    TENSOR = 378,
    SPARSE = 379,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TENSORARRAY`

```
    SPARSE = 379,
    TENSORARRAY = 380,
    BIT = 381,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TEXT`

```
    BIT = 381,
    TEXT = 382,
    PRIMARY = 383,
```

[↑ Back to docs](parser_cpp_docs.md)

### `THEN`

```
    ELSE = 341,
    THEN = 342,
    WHEN = 343,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TIME`

```
    DATE = 356,
    TIME = 357,
    DATETIME = 358,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TIMESTAMP`

```
    UNSIGNED = 361,
    TIMESTAMP = 362,
    UUID = 363,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TINYINT`

```
    INT = 346,
    TINYINT = 347,
    SMALLINT = 348,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TOKEN`

```
/* Token type.  */
#ifndef SQLTOKENTYPE
# define SQLTOKENTYPE
```

[↑ Back to docs](parser_cpp_docs.md)

### `TOP`

```
| yy_stack_print -- Print the state stack from its BOTTOM up to its |
| TOP (included).                                                   |
`---------...
```

[↑ Back to docs](parser_cpp_docs.md)

### `TRANSACTION`

```
    BUFFER = 417,
    TRANSACTIONS = 418,
    TRANSACTION = 419,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TRANSACTIONS`

```
    BUFFER = 417,
    TRANSACTIONS = 418,
    TRANSACTION = 419,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TRUE`

```
    IGNORE = 390,
    TRUE = 391,
    FALSE = 392,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TUPLE`

```
    ARRAY = 373,
    TUPLE = 374,
    EMBEDDING = 375,
```

[↑ Back to docs](parser_cpp_docs.md)

### `TableAlias`

```
    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
    infinity::JoinType                jo...
```

[↑ Back to docs](parser_cpp_docs.md)

### `TableConstraint`

```
    std::vector<std::string>*         identifier_array_t;
    infinity::TableConstraint*        table_constraint_t;

```

[↑ Back to docs](parser_cpp_docs.md)

### `TableElement`

```

    std::vector<infinity::TableElement*>*  table_element_array_t;
    std::vector<infinity::ColumnDef*>*     column_def_array_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `TableElementType`

```
    for (infinity::TableElement*& element : *(yyvsp[-2].table_element_array_t)) {
        if(element->type_ == infinity::TableElementType::kColumn) {
...
```

[↑ Back to docs](parser_cpp_docs.md)

### `TableName`

```

    infinity::TableName* table_name_t;
    infinity::CopyOption* copy_option_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `TableRefType`

```
    infinity::CrossProductReference* cross_product_ref = nullptr;
    if((yyvsp[-2].table_reference_t)->type_ == infinity::TableRefType::kCrossProduct...
```

[↑ Back to docs](parser_cpp_docs.md)

### `TableReference`

```

    infinity::BaseTableReference*     table_reference_t;
    infinity::TableAlias *            table_alias_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `The`

```
   variables, as they might otherwise be expanded by user macros.
   There are some unavoidable exceptions within include files to
   define necessary...
```

[↑ Back to docs](parser_cpp_docs.md)

### `There`

```
   variables, as they might otherwise be expanded by user macros.
   There are some unavoidable exceptions within include files to
   define necessary...
```

[↑ Back to docs](parser_cpp_docs.md)

### `This`

```

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
```

[↑ Back to docs](parser_cpp_docs.md)

### `Thus`

```
     - The only way there can be no lookahead present (in yychar) is if
       this state is a consistent state with a default action.  Thus,
       d...
```

[↑ Back to docs](parser_cpp_docs.md)

### `TimeUnit`

```
    infinity::ConstantExpr* const_expr = new infinity::ConstantExpr(infinity::LiteralType::kInterval);
    const_expr->interval_type_ = infinity::Time...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Title`

```

# define YY_SYMBOL_PRINT(Title, Type, Value, Location)                    \
do {                                                                     ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `ToLower`

```

    ParserHelper::ToLower((yyvsp[-2].str_value));
    create_schema_info->schema_name_ = (yyvsp[-2].str_value);
```

[↑ Back to docs](parser_cpp_docs.md)

### `ToString`

```
            if(expr->type_ != infinity::ParsedExprType::kConstant) {
                yyerror(&yyloc, scanner, result, ("Value list has non-constant ex...
```

[↑ Back to docs](parser_cpp_docs.md)

### `Token`

```

/* Token type.  */
#ifndef SQLTOKENTYPE
```

[↑ Back to docs](parser_cpp_docs.md)

### `Top`

```

# define YY_STACK_PRINT(Bottom, Top)                            \
do {                                                            \
```

[↑ Back to docs](parser_cpp_docs.md)

### `Type`

```
#  ifdef __cplusplus
#   define YY_CAST(Type, Val) static_cast<Type> (Val)
#   define YY_REINTERPRET_CAST(Type, Val) reinterpret_cast<Type> (Val)
```

[↑ Back to docs](parser_cpp_docs.md)


## U

### `UCHAR_MAX`

```
typedef uint_least8_t yytype_uint8;
#elif !defined __UINT_LEAST8_MAX__ && UCHAR_MAX <= INT_MAX
typedef unsigned char yytype_uint8;
```

[↑ Back to docs](parser_cpp_docs.md)

### `UINT_LEAST16_MAX`

```

#if defined __UINT_LEAST16_MAX__ && __UINT_LEAST16_MAX__ <= __INT_MAX__
typedef __UINT_LEAST16_TYPE__ yytype_uint16;
```

[↑ Back to docs](parser_cpp_docs.md)

### `UINT_LEAST8_MAX`

```

#if defined __UINT_LEAST8_MAX__ && __UINT_LEAST8_MAX__ <= __INT_MAX__
typedef __UINT_LEAST8_TYPE__ yytype_uint8;
```

[↑ Back to docs](parser_cpp_docs.md)

### `UNION`

```
    PREPARE = 274,
    UNION = 275,
    ALL = 276,
```

[↑ Back to docs](parser_cpp_docs.md)

### `UNIQUE`

```
    KEY = 384,
    UNIQUE = 385,
    NULLABLE = 386,
```

[↑ Back to docs](parser_cpp_docs.md)

### `UNSIGNED`

```
    BFLOAT16 = 360,
    UNSIGNED = 361,
    TIMESTAMP = 362,
```

[↑ Back to docs](parser_cpp_docs.md)

### `UPDATE`

```
    DROP = 265,
    UPDATE = 266,
    DELETE = 267,
```

[↑ Back to docs](parser_cpp_docs.md)

### `USE`

```
   define necessary library symbols; they are noted "INFRINGES ON
   USER NAME SPACE" below.  */

```

[↑ Back to docs](parser_cpp_docs.md)

### `USER`

```
   define necessary library symbols; they are noted "INFRINGES ON
   USER NAME SPACE" below.  */

```

[↑ Back to docs](parser_cpp_docs.md)

### `USHRT_MAX`

```
typedef uint_least16_t yytype_uint16;
#elif !defined __UINT_LEAST16_MAX__ && USHRT_MAX <= INT_MAX
typedef unsigned short yytype_uint16;
```

[↑ Back to docs](parser_cpp_docs.md)

### `USING`

```
    MEMINDEX = 420,
    USING = 421,
    SESSION = 422,
```

[↑ Back to docs](parser_cpp_docs.md)

### `UUID`

```
    TIMESTAMP = 362,
    UUID = 363,
    POINT = 364,
```

[↑ Back to docs](parser_cpp_docs.md)

### `Undocumented`

```

/* Undocumented macros, especially those whose name start with YY_,
   are private implementation details.  Do not rely on them.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `Unknown`

```
        delete (yyval.copy_option_t);
        yyerror(&yyloc, scanner, result, "Unknown file format");
        YYERROR;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Unqualified`

```

/* Unqualified %code blocks.  */
#line 98 "parser.y"
```

[↑ Back to docs](parser_cpp_docs.md)

### `UpdateExpr`

```

    infinity::UpdateExpr*             update_expr_t;
    std::vector<infinity::UpdateExpr*>*    update_expr_array_t;
```

[↑ Back to docs](parser_cpp_docs.md)

### `UpdateStatement`

```
    infinity::InsertStatement* insert_stmt;
    infinity::UpdateStatement* update_stmt;
    infinity::DeleteStatement* delete_stmt;
```

[↑ Back to docs](parser_cpp_docs.md)

### `Use`

```

/* Use api.header.include to #include this header
   instead of duplicating it here.  */
```

[↑ Back to docs](parser_cpp_docs.md)

### `UseCmd`

```
    ParserHelper::ToLower((yyvsp[0].str_value));
    (yyval.command_stmt)->command_info_ = std::make_shared<infinity::UseCmd>((yyvsp[0].str_value));
 ...
```

[↑ Back to docs](parser_cpp_docs.md)

### `User`

```

/* User initialization code.  */
#line 88 "parser.y"
```

[↑ Back to docs](parser_cpp_docs.md)

### `Using`

```
  yyerror_range[2] = yylloc;
  /* Using YYLLOC is tempting, but would change the location of
     the lookahead.  YYLOC is available though.  */
```

[↑ Back to docs](parser_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
