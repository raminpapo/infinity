# Keywords Index: lexer.l

**Source:** `src/parser/lexer.l`
**Total Keywords:** 285

---


## A

### `ADD`

```

ADD             { return ADD; }
ADMIN           { return ADMIN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ADMIN`

```
ADD             { return ADD; }
ADMIN           { return ADMIN; }
ALL             { return ALL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ALL`

```
ADMIN           { return ADMIN; }
ALL             { return ALL; }
ALLOCATION      { return ALLOCATION; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ALLOCATION`

```
ALL             { return ALL; }
ALLOCATION      { return ALLOCATION; }
ALTER           { return ALTER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ALTER`

```
ALLOCATION      { return ALLOCATION; }
ALTER           { return ALTER; }
AND             { return AND; }
```

[↑ Back to docs](lexer_l_docs.md)

### `AND`

```
ALTER           { return ALTER; }
AND             { return AND; }
ARRAY           { return ARRAY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ARRAY`

```
AND             { return AND; }
ARRAY           { return ARRAY; }
AS              { return AS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ASC`

```
AS              { return AS; }
ASC             { return ASC; }
BETWEEN         { return BETWEEN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `and`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](lexer_l_docs.md)

### `atof`

```
"."[0-9]*  {
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](lexer_l_docs.md)


## B

### `BEGIN`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](lexer_l_docs.md)

### `BETWEEN`

```
ASC             { return ASC; }
BETWEEN         { return BETWEEN; }
BFLOAT16        { return BFLOAT16; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BFLOAT16`

```
BETWEEN         { return BETWEEN; }
BFLOAT16        { return BFLOAT16; }
BIGINT          { return BIGINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BIGINT`

```
BFLOAT16        { return BFLOAT16; }
BIGINT          { return BIGINT; }
BIT             { return BIT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BIT`

```
BIGINT          { return BIGINT; }
BIT             { return BIT; }
BITMAP          { return BITMAP; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BITMAP`

```
BIT             { return BIT; }
BITMAP          { return BITMAP; }
BOOLEAN         { return BOOLEAN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BLOB`

```
BOX             { return BOX; }
BLOB            { return BLOB; }
BLOCK           { return BLOCK; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BLOCK`

```
BLOB            { return BLOB; }
BLOCK           { return BLOCK; }
BLOCKS          { return BLOCKS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BLOCKS`

```
BLOCK           { return BLOCK; }
BLOCKS          { return BLOCKS; }
BUFFER          { return BUFFER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BOOLEAN`

```
BITMAP          { return BITMAP; }
BOOLEAN         { return BOOLEAN; }
BOX             { return BOX; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BOX`

```
BOOLEAN         { return BOOLEAN; }
BOX             { return BOX; }
BLOB            { return BLOB; }
```

[↑ Back to docs](lexer_l_docs.md)

### `BUFFER`

```
BLOCKS          { return BLOCKS; }
BUFFER          { return BUFFER; }
BY              { return BY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `batch`

```
%option never-interactive
%option batch
%option case-insensitive
```

[↑ Back to docs](lexer_l_docs.md)

### `bison`

```
%option reentrant
%option bison-bridge

```

[↑ Back to docs](lexer_l_docs.md)

### `bridge`

```
%option reentrant
%option bison-bridge

```

[↑ Back to docs](lexer_l_docs.md)


## C

### `CACHE`

```
BY              { return BY; }
CACHE           { return CACHE; }
CACHES          { return CACHES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CACHES`

```
CACHE           { return CACHE; }
CACHES          { return CACHES; }
CASE            { return CASE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CASE`

```
CACHES          { return CACHES; }
CASE            { return CASE; }
CAST            { return CAST; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CAST`

```
CASE            { return CASE; }
CAST            { return CAST; }
CATALOG         { return CATALOG; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CATALOG`

```
CAST            { return CAST; }
CATALOG         { return CATALOG; }
CATALOGS        { return CATALOGS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CATALOGS`

```
CATALOG         { return CATALOG; }
CATALOGS        { return CATALOGS; }
CHECK           { return CHECK; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CHECK`

```
CATALOGS        { return CATALOGS; }
CHECK           { return CHECK; }
CHECKPOINT      { return CHECKPOINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CHECKPOINT`

```
CHECK           { return CHECK; }
CHECKPOINT      { return CHECKPOINT; }
CHUNK           { return CHUNK; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CHUNK`

```
CHECKPOINT      { return CHECKPOINT; }
CHUNK           { return CHUNK; }
CHUNKS          { return CHUNKS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CHUNKS`

```
CHUNK           { return CHUNK; }
CHUNKS          { return CHUNKS; }
CIRCLE          { return CIRCLE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CIRCLE`

```
CHUNKS          { return CHUNKS; }
CIRCLE          { return CIRCLE; }
CLEAN           { return CLEAN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CLEAN`

```
CIRCLE          { return CIRCLE; }
CLEAN           { return CLEAN; }
DUMP            { return DUMP; }
```

[↑ Back to docs](lexer_l_docs.md)

### `COLLECTION`

```
DUMP            { return DUMP; }
COLLECTION      { return COLLECTION; }
COLUMN          { return COLUMN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `COLUMN`

```
COLLECTION      { return COLLECTION; }
COLUMN          { return COLUMN; }
COLUMNS         { return COLUMNS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `COLUMNS`

```
COLUMN          { return COLUMN; }
COLUMNS         { return COLUMNS; }
COMMENT         { return COMMENT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `COMMENT`

```
COLUMNS         { return COLUMNS; }
COMMENT         { return COMMENT; }
COMPACT         { return COMPACT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `COMPACT`

```
COMMENT         { return COMMENT; }
COMPACT         { return COMPACT; }
CONFIGS         { return CONFIGS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CONFIG`

```
COMPACT         { return COMPACT; }
CONFIGS         { return CONFIGS; }
CONFIG          { return CONFIG; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CONFIGS`

```
COMPACT         { return COMPACT; }
CONFIGS         { return CONFIGS; }
CONFIG          { return CONFIG; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CONNECT`

```
CONFIG          { return CONFIG; }
CONNECT         { return CONNECT; }
COPY            { return COPY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `COPY`

```
CONNECT         { return CONNECT; }
COPY            { return COPY; }
CREATE          { return CREATE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CREATE`

```
COPY            { return COPY; }
CREATE          { return CREATE; }
CROSS           { return CROSS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `CROSS`

```
CREATE          { return CREATE; }
CROSS           { return CROSS; }
DATA            { return DATA; }
```

[↑ Back to docs](lexer_l_docs.md)

### `Character`

```

. { fprintf(stderr, "[SQL-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }

```

[↑ Back to docs](lexer_l_docs.md)

### `Clear`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](lexer_l_docs.md)

### `c_str`

```
<SINGLE_QUOTED_STRING>[^']*   { string_buffer << yytext; }
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str...
```

[↑ Back to docs](lexer_l_docs.md)

### `cannot`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `case`

```
%option batch
%option case-insensitive
%option bison-locations
```

[↑ Back to docs](lexer_l_docs.md)

### `char`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](lexer_l_docs.md)

### `clear`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](lexer_l_docs.md)

### `const`

```

int yyerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
```

[↑ Back to docs](lexer_l_docs.md)


## D

### `DATA`

```
CROSS           { return CROSS; }
DATA            { return DATA; }
DATABASE        { return DATABASE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DATABASE`

```
DATA            { return DATA; }
DATABASE        { return DATABASE; }
DATABASES       { return DATABASES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DATABASES`

```
DATABASE        { return DATABASE; }
DATABASES       { return DATABASES; }
DATE            { return DATE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DATE`

```
DATABASES       { return DATABASES; }
DATE            { return DATE; }
DATETIME        { return DATETIME; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DATETIME`

```
DATE            { return DATE; }
DATETIME        { return DATETIME; }
DAY             { return DAY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DAY`

```
DATETIME        { return DATETIME; }
DAY             { return DAY; }
DAYS            { return DAYS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DAYS`

```
DAY             { return DAY; }
DAYS            { return DAYS; }
DISTINCT        { return DISTINCT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DECIMAL`

```
DOUBLE          { return DOUBLE; }
DECIMAL         { return DECIMAL; }
DEFAULT         { return DEFAULT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DEFAULT`

```
DECIMAL         { return DECIMAL; }
DEFAULT         { return DEFAULT; }
DELETE          { return DELETE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DELETE`

```
DEFAULT         { return DEFAULT; }
DELETE          { return DELETE; }
DELIMITER       { return DELIMITER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DELIMITER`

```
DELETE          { return DELETE; }
DELIMITER       { return DELIMITER; }
DESC            { return DESC; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DESC`

```
DELIMITER       { return DELIMITER; }
DESC            { return DESC; }
DROP            { return DROP; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DISTINCT`

```
DAYS            { return DAYS; }
DISTINCT        { return DISTINCT; }
DOUBLE          { return DOUBLE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DOUBLE`

```
DISTINCT        { return DISTINCT; }
DOUBLE          { return DOUBLE; }
DECIMAL         { return DECIMAL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DOUBLE_VALUE`

```
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
}
```

[↑ Back to docs](lexer_l_docs.md)

### `DROP`

```
DESC            { return DESC; }
DROP            { return DROP; }
ELSE            { return ELSE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `DUMP`

```
CLEAN           { return CLEAN; }
DUMP            { return DUMP; }
COLLECTION      { return COLLECTION; }
```

[↑ Back to docs](lexer_l_docs.md)

### `debug`

```
%option verbose
%option debug

```

[↑ Back to docs](lexer_l_docs.md)

### `double_value`

```
"."[0-9]*  {
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](lexer_l_docs.md)


## E

### `ELSE`

```
DROP            { return DROP; }
ELSE            { return ELSE; }
EMBEDDING       { return EMBEDDING; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EMBEDDING`

```
ELSE            { return ELSE; }
EMBEDDING       { return EMBEDDING; }
END             { return END; }
```

[↑ Back to docs](lexer_l_docs.md)

### `END`

```
EMBEDDING       { return EMBEDDING; }
END             { return END; }
EXCEPT          { return EXCEPT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EOF`

```
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str().c_str()); return STRING; }
<SINGLE_QUOTED_STRING><<EOF>>...
```

[↑ Back to docs](lexer_l_docs.md)

### `EQUAL`

```

"=="            { return EQUAL; }
"!="            { return NOT_EQ; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EXCEPT`

```
END             { return END; }
EXCEPT          { return EXCEPT; }
EXTRACT         { return EXTRACT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EXECUTE`

```
EXTRACT         { return EXTRACT; }
EXECUTE         { return EXECUTE; }
EXISTS          { return EXISTS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EXISTS`

```
EXECUTE         { return EXECUTE; }
EXISTS          { return EXISTS; }
EXPLAIN         { return EXPLAIN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EXPLAIN`

```
EXISTS          { return EXISTS; }
EXPLAIN         { return EXPLAIN; }
EXPORT          { return EXPORT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EXPORT`

```
EXPLAIN         { return EXPLAIN; }
EXPORT          { return EXPORT; }
FALSE           { return FALSE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `EXTRACT`

```
EXCEPT          { return EXCEPT; }
EXTRACT         { return EXTRACT; }
EXECUTE         { return EXECUTE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `Error`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `errno`

```
-?[0-9]+ {
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
```

[↑ Back to docs](lexer_l_docs.md)


## F

### `FALSE`

```
EXPORT          { return EXPORT; }
FALSE           { return FALSE; }
FILES           { return FILES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FILES`

```
FALSE           { return FALSE; }
FILES           { return FILES; }
FLOAT           { return FLOAT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FLOAT`

```
BETWEEN         { return BETWEEN; }
BFLOAT16        { return BFLOAT16; }
BIGINT          { return BIGINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FLOAT16`

```
BETWEEN         { return BETWEEN; }
BFLOAT16        { return BFLOAT16; }
BIGINT          { return BIGINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FLUSH`

```
FLOAT16         { return FLOAT16; }
FLUSH           { return FLUSH; }
FOLLOWER        { return FOLLOWER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FOLLOWER`

```
FLUSH           { return FLUSH; }
FOLLOWER        { return FOLLOWER; }
FORMAT          { return FORMAT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FORMAT`

```
FOLLOWER        { return FOLLOWER; }
FORMAT          { return FORMAT; }
FROM            { return FROM; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FROM`

```
FORMAT          { return FORMAT; }
FROM            { return FROM; }
FULL            { return FULL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FULL`

```
FROM            { return FROM; }
FULL            { return FULL; }
FUSION          { return FUSION; }
```

[↑ Back to docs](lexer_l_docs.md)

### `FUSION`

```
FULL            { return FULL; }
FUSION          { return FUSION; }
GLOBAL          { return GLOBAL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `fprintf`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)


## G

### `GLOBAL`

```
FUSION          { return FUSION; }
GLOBAL          { return GLOBAL; }
GROUP           { return GROUP; }
```

[↑ Back to docs](lexer_l_docs.md)

### `GREATER_EQ`

```
"<="            { return LESS_EQ; }
">="            { return GREATER_EQ; }

```

[↑ Back to docs](lexer_l_docs.md)

### `GROUP`

```
GLOBAL          { return GLOBAL; }
GROUP           { return GROUP; }
HAVING          { return HAVING; }
```

[↑ Back to docs](lexer_l_docs.md)


## H

### `HAVING`

```
GROUP           { return GROUP; }
HAVING          { return HAVING; }
HEADER          { return HEADER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `HEADER`

```
HAVING          { return HAVING; }
HEADER          { return HEADER; }
HIGHLIGHT       { return HIGHLIGHT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `HIGHLIGHT`

```
HEADER          { return HEADER; }
HIGHLIGHT       { return HIGHLIGHT; }
HISTORY         { return HISTORY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `HISTORY`

```
HIGHLIGHT       { return HIGHLIGHT; }
HISTORY         { return HISTORY; }
HOUR            { return HOUR; }
```

[↑ Back to docs](lexer_l_docs.md)

### `HOUR`

```
HISTORY         { return HISTORY; }
HOUR            { return HOUR; }
HOURS           { return HOURS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `HOURS`

```
HOUR            { return HOUR; }
HOURS           { return HOURS; }
HUGEINT         { return HUGEINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `HUGEINT`

```
HOURS           { return HOURS; }
HUGEINT         { return HUGEINT; }
IF              { return IF; }
```

[↑ Back to docs](lexer_l_docs.md)

### `here`

```
int yyerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
}
```

[↑ Back to docs](lexer_l_docs.md)


## I

### `IDENTIFIER`

```
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len - 1);
    return IDENTIFIER;
}
```

[↑ Back to docs](lexer_l_docs.md)

### `IGNORE`

```
IF              { return IF; }
IGNORE          { return IGNORE; }
IMPORT          { return IMPORT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `IMPORT`

```
IGNORE          { return IGNORE; }
IMPORT          { return IMPORT; }
IN              { return IN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INDEX`

```
IN              { return IN; }
INDEX           { return INDEX; }
INDEXES         { return INDEXES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INDEXES`

```
INDEX           { return INDEX; }
INDEXES         { return INDEXES; }
INNER           { return INNER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INITIAL`

```
<SINGLE_QUOTED_STRING>[^']*   { string_buffer << yytext; }
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str...
```

[↑ Back to docs](lexer_l_docs.md)

### `INNER`

```
INDEXES         { return INDEXES; }
INNER           { return INNER; }
INSERT          { return INSERT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INSERT`

```
INNER           { return INNER; }
INSERT          { return INSERT; }
INTEGER         { return INTEGER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INT`

```
BFLOAT16        { return BFLOAT16; }
BIGINT          { return BIGINT; }
BIT             { return BIT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INTEGER`

```
INSERT          { return INSERT; }
INTEGER         { return INTEGER; }
INT             { return INT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INTERSECT`

```
INT             { return INT; }
INTERSECT       { return INTERSECT; }
INTERVAL        { return INTERVAL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INTERVAL`

```
INTERSECT       { return INTERSECT; }
INTERVAL        { return INTERVAL; }
INTO            { return INTO; }
```

[↑ Back to docs](lexer_l_docs.md)

### `INTO`

```
INTERVAL        { return INTERVAL; }
INTO            { return INTO; }
IS              { return IS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `Integer`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `ignore`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](lexer_l_docs.md)

### `import`

```
#include "parser_result.h"
import std;

```

[↑ Back to docs](lexer_l_docs.md)

### `include`

```

#include "parser.h"
#include "parser_result.h"
```

[↑ Back to docs](lexer_l_docs.md)

### `insensitive`

```
%option batch
%option case-insensitive
%option bison-locations
```

[↑ Back to docs](lexer_l_docs.md)

### `int`

```
%option warn
%option never-interactive
%option batch
```

[↑ Back to docs](lexer_l_docs.md)

### `interactive`

```
%option warn
%option never-interactive
%option batch
```

[↑ Back to docs](lexer_l_docs.md)


## J

### `JOIN`

```
IS              { return IS; }
JOIN            { return JOIN; }
KEY             { return KEY; }
```

[↑ Back to docs](lexer_l_docs.md)


## K

### `KEY`

```
JOIN            { return JOIN; }
KEY             { return KEY; }
LEADER          { return LEADER; }
```

[↑ Back to docs](lexer_l_docs.md)


## L

### `LEADER`

```
KEY             { return KEY; }
LEADER          { return LEADER; }
LEARNER         { return LEARNER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LEARNER`

```
LEADER          { return LEADER; }
LEARNER         { return LEARNER; }
LEFT            { return LEFT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LEFT`

```
LEARNER         { return LEARNER; }
LEFT            { return LEFT; }
LIKE            { return LIKE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LESS_EQ`

```
"<>"            { return NOT_EQ; }
"<="            { return LESS_EQ; }
">="            { return GREATER_EQ; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LIKE`

```
LEFT            { return LEFT; }
LIKE            { return LIKE; }
LIMIT           { return LIMIT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LIMIT`

```
DELETE          { return DELETE; }
DELIMITER       { return DELIMITER; }
DESC            { return DESC; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LINE`

```
LIMIT           { return LIMIT; }
LINE            { return LINE; }
LOG             { return LOG; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LOG`

```
CAST            { return CAST; }
CATALOG         { return CATALOG; }
CATALOGS        { return CATALOGS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LOGS`

```
CATALOG         { return CATALOG; }
CATALOGS        { return CATALOGS; }
CHECK           { return CHECK; }
```

[↑ Back to docs](lexer_l_docs.md)

### `LONG_VALUE`

```
    }
    return LONG_VALUE;
}
```

[↑ Back to docs](lexer_l_docs.md)

### `LSEG`

```
LOGS            { return LOGS; }
LSEG            { return LSEG; }
MATCH           { return MATCH; }
```

[↑ Back to docs](lexer_l_docs.md)

### `Lexer`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `length`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](lexer_l_docs.md)

### `locations`

```
%option case-insensitive
%option bison-locations
%option verbose
```

[↑ Back to docs](lexer_l_docs.md)

### `long`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](lexer_l_docs.md)

### `long_value`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](lexer_l_docs.md)


## M

### `MATCH`

```
LSEG            { return LSEG; }
MATCH           { return MATCH; }
MAXSIM          { return MAXSIM; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MAXSIM`

```
MATCH           { return MATCH; }
MAXSIM          { return MAXSIM; }
MEMORY          { return MEMORY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MEMINDEX`

```
MEMORY          { return MEMORY; }
MEMINDEX        { return MEMINDEX; }
MINUTE          { return MINUTE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MEMORY`

```
MAXSIM          { return MAXSIM; }
MEMORY          { return MEMORY; }
MEMINDEX        { return MEMINDEX; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MINUTE`

```
MEMINDEX        { return MEMINDEX; }
MINUTE          { return MINUTE; }
MINUTES         { return MINUTES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MINUTES`

```
MINUTE          { return MINUTE; }
MINUTES         { return MINUTES; }
MONTH           { return MONTH; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MONTH`

```
MINUTES         { return MINUTES; }
MONTH           { return MONTH; }
MONTHS          { return MONTHS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MONTHS`

```
MONTH           { return MONTH; }
MONTHS          { return MONTHS; }
MULTIVECTOR     { return MULTIVECTOR; }
```

[↑ Back to docs](lexer_l_docs.md)

### `MULTIVECTOR`

```
MONTHS          { return MONTHS; }
MULTIVECTOR     { return MULTIVECTOR; }
NATURAL         { return NATURAL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `malloc`

```
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
    memset(yylval->str_value, 0, str_len);
```

[↑ Back to docs](lexer_l_docs.md)

### `manually`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](lexer_l_docs.md)

### `memcpy`

```
    memset(yylval->str_value, 0, str_len);
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len - 1);
    return IDENTIFIER;
```

[↑ Back to docs](lexer_l_docs.md)

### `memset`

```
    yylval->str_value = (char*)malloc(str_len);
    memset(yylval->str_value, 0, str_len);
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len ...
```

[↑ Back to docs](lexer_l_docs.md)

### `msg`

```

int yyerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
```

[↑ Back to docs](lexer_l_docs.md)


## N

### `NATURAL`

```
MULTIVECTOR     { return MULTIVECTOR; }
NATURAL         { return NATURAL; }
NULL            { return NULLABLE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `NODE`

```
NULL            { return NULLABLE; }
NODE            { return NODE; }
NODES           { return NODES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `NODES`

```
NODE            { return NODE; }
NODES           { return NODES; }
NOT             { return NOT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `NOT`

```
NODES           { return NODES; }
NOT             { return NOT; }
OBJECT          { return OBJECT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `NOT_EQ`

```
"=="            { return EQUAL; }
"!="            { return NOT_EQ; }
"<>"            { return NOT_EQ; }
```

[↑ Back to docs](lexer_l_docs.md)

### `NULL`

```
NATURAL         { return NATURAL; }
NULL            { return NULLABLE; }
NODE            { return NODE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `NULLABLE`

```
NATURAL         { return NATURAL; }
NULL            { return NULLABLE; }
NODE            { return NODE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `never`

```
%option warn
%option never-interactive
%option batch
```

[↑ Back to docs](lexer_l_docs.md)

### `noinput`

```

%option noyywrap nounput noinput
%option warn
```

[↑ Back to docs](lexer_l_docs.md)

### `nounput`

```

%option noyywrap nounput noinput
%option warn
```

[↑ Back to docs](lexer_l_docs.md)

### `noyywrap`

```

%option noyywrap nounput noinput
%option warn
```

[↑ Back to docs](lexer_l_docs.md)

### `null`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](lexer_l_docs.md)

### `nullptr`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](lexer_l_docs.md)


## O

### `OBJECT`

```
NOT             { return NOT; }
OBJECT          { return OBJECT; }
OBJECTS         { return OBJECTS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `OBJECTS`

```
OBJECT          { return OBJECT; }
OBJECTS         { return OBJECTS; }
OFF             { return OFF; }
```

[↑ Back to docs](lexer_l_docs.md)

### `OFF`

```
OBJECTS         { return OBJECTS; }
OFF             { return OFF; }
OFFSET          { return OFFSET; }
```

[↑ Back to docs](lexer_l_docs.md)

### `OFFSET`

```
OFF             { return OFF; }
OFFSET          { return OFFSET; }
ON              { return ON; }
```

[↑ Back to docs](lexer_l_docs.md)

### `OPTIMIZE`

```
ON              { return ON; }
OPTIMIZE        { return OPTIMIZE; }
OR              { return OR; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ORDER`

```
OR              { return OR; }
ORDER           { return ORDER; }
OUTER           { return OUTER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `OUTER`

```
ORDER           { return ORDER; }
OUTER           { return OUTER; }
PATH            { return PATH; }
```

[↑ Back to docs](lexer_l_docs.md)

### `option`

```

%option reentrant
%option bison-bridge
```

[↑ Back to docs](lexer_l_docs.md)

### `out`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)


## P

### `PATH`

```
OUTER           { return OUTER; }
PATH            { return PATH; }
PERSISTENCE     { return PERSISTENCE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `PERSISTENCE`

```
PATH            { return PATH; }
PERSISTENCE     { return PERSISTENCE; }
POINT           { return POINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `POINT`

```
CHECK           { return CHECK; }
CHECKPOINT      { return CHECKPOINT; }
CHUNK           { return CHUNK; }
```

[↑ Back to docs](lexer_l_docs.md)

### `POLYGON`

```
POINT           { return POINT; }
POLYGON         { return POLYGON; }
PREPARE         { return PREPARE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `PREPARE`

```
POLYGON         { return POLYGON; }
PREPARE         { return PREPARE; }
PRIMARY         { return PRIMARY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `PRIMARY`

```
PREPARE         { return PREPARE; }
PRIMARY         { return PRIMARY; }
PROFILES        { return PROFILES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `PROFILES`

```
PRIMARY         { return PRIMARY; }
PROFILES        { return PROFILES; }
PROPERTIES      { return PROPERTIES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `PROPERTIES`

```
PROFILES        { return PROFILES; }
PROPERTIES      { return PROPERTIES; }
QUERIES         { return QUERIES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `parsed`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `parser`

```

#include "parser.h"
#include "parser_result.h"
```

[↑ Back to docs](lexer_l_docs.md)

### `parser_result`

```
#include "parser.h"
#include "parser_result.h"
import std;
```

[↑ Back to docs](lexer_l_docs.md)

### `prefix`

```

%option prefix="sql"

```

[↑ Back to docs](lexer_l_docs.md)


## Q

### `QUERIES`

```
PROPERTIES      { return PROPERTIES; }
QUERIES         { return QUERIES; }
QUERY           { return QUERY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `QUERY`

```
QUERIES         { return QUERIES; }
QUERY           { return QUERY; }
REAL            { return REAL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `quota`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](lexer_l_docs.md)


## R

### `REAL`

```
QUERY           { return QUERY; }
REAL            { return REAL; }
RECOVER         { return RECOVER; }
```

[↑ Back to docs](lexer_l_docs.md)

### `RECOVER`

```
REAL            { return REAL; }
RECOVER         { return RECOVER; }
RESTORE         { return RESTORE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `REMOVE`

```
RENAME          { return RENAME; }
REMOVE          { return REMOVE; }
RIGHT           { return RIGHT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `RENAME`

```
RESTORE         { return RESTORE; }
RENAME          { return RENAME; }
REMOVE          { return REMOVE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `RESTORE`

```
RECOVER         { return RECOVER; }
RESTORE         { return RESTORE; }
RENAME          { return RENAME; }
```

[↑ Back to docs](lexer_l_docs.md)

### `RIGHT`

```
REMOVE          { return REMOVE; }
RIGHT           { return RIGHT; }
ROWLIMIT        { return ROWLIMIT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `ROWLIMIT`

```
RIGHT           { return RIGHT; }
ROWLIMIT        { return ROWLIMIT; }
SEARCH          { return SEARCH; }
```

[↑ Back to docs](lexer_l_docs.md)

### `range`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `reentrant`

```

%option reentrant
%option bison-bridge
```

[↑ Back to docs](lexer_l_docs.md)

### `return`

```

ADD             { return ADD; }
ADMIN           { return ADMIN; }
```

[↑ Back to docs](lexer_l_docs.md)


## S

### `SEARCH`

```
ROWLIMIT        { return ROWLIMIT; }
SEARCH          { return SEARCH; }
SECOND          { return SECOND; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SECOND`

```
SEARCH          { return SEARCH; }
SECOND          { return SECOND; }
SECONDS         { return SECONDS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SECONDS`

```
SECOND          { return SECOND; }
SECONDS         { return SECONDS; }
SELECT          { return SELECT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SEGMENT`

```
SET             { return SET; }
SEGMENT         { return SEGMENT; }
SEGMENTS        { return SEGMENTS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SEGMENTS`

```
SEGMENT         { return SEGMENT; }
SEGMENTS        { return SEGMENTS; }
SHOW            { return SHOW; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SELECT`

```
SECONDS         { return SECONDS; }
SELECT          { return SELECT; }
SESSION         { return SESSION; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SESSION`

```
SELECT          { return SELECT; }
SESSION         { return SESSION; }
SET             { return SET; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SET`

```
OFF             { return OFF; }
OFFSET          { return OFFSET; }
ON              { return ON; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SHOW`

```
SEGMENTS        { return SEGMENTS; }
SHOW            { return SHOW; }
SMALLINT        { return SMALLINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SINGLE_QUOTED_STRING`

```

%x SINGLE_QUOTED_STRING

```

[↑ Back to docs](lexer_l_docs.md)

### `SMALLINT`

```
SHOW            { return SHOW; }
SMALLINT        { return SMALLINT; }
SNAPSHOT        { return SNAPSHOT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SNAPSHOT`

```
SMALLINT        { return SMALLINT; }
SNAPSHOT        { return SNAPSHOT; }
SNAPSHOTS       { return SNAPSHOTS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SNAPSHOTS`

```
SNAPSHOT        { return SNAPSHOT; }
SNAPSHOTS       { return SNAPSHOTS; }
SPARSE          { return SPARSE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SPARSE`

```
SNAPSHOTS       { return SNAPSHOTS; }
SPARSE          { return SPARSE; }
STANDALONE      { return STANDALONE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `SQL`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `STANDALONE`

```
SPARSE          { return SPARSE; }
STANDALONE      { return STANDALONE; }
SYSTEM          { return SYSTEM; }
```

[↑ Back to docs](lexer_l_docs.md)

### `STRING`

```

%x SINGLE_QUOTED_STRING

```

[↑ Back to docs](lexer_l_docs.md)

### `SYSTEM`

```
STANDALONE      { return STANDALONE; }
SYSTEM          { return SYSTEM; }
TABLE           { return TABLE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `see`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](lexer_l_docs.md)

### `space`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](lexer_l_docs.md)

### `sql`

```

%option prefix="sql"

```

[↑ Back to docs](lexer_l_docs.md)

### `static`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](lexer_l_docs.md)

### `std`

```
#include "parser_result.h"
import std;

```

[↑ Back to docs](lexer_l_docs.md)

### `stderr`

```
    if (errno) {
        return fprintf(stderr, "[SQL-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `str`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](lexer_l_docs.md)

### `str_len`

```
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
```

[↑ Back to docs](lexer_l_docs.md)

### `str_value`

```
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
    memset(yylval->str_value, 0, str_len);
```

[↑ Back to docs](lexer_l_docs.md)

### `strbuf`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](lexer_l_docs.md)

### `strdup`

```
[A-Za-z][A-Za-z0-9_]* {
    yylval->str_value = strdup(yytext);
    return IDENTIFIER;
```

[↑ Back to docs](lexer_l_docs.md)

### `string`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](lexer_l_docs.md)

### `string_buffer`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](lexer_l_docs.md)

### `stringstream`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](lexer_l_docs.md)

### `strlen`

```
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
```

[↑ Back to docs](lexer_l_docs.md)

### `strtoll`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](lexer_l_docs.md)


## T

### `TABLE`

```
SYSTEM          { return SYSTEM; }
TABLE           { return TABLE; }
TABLES          { return TABLES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TABLES`

```
TABLE           { return TABLE; }
TABLES          { return TABLES; }
TASKS           { return TASKS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TASKS`

```
TABLES          { return TABLES; }
TASKS           { return TASKS; }
TENSOR          { return TENSOR; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TENSOR`

```
TASKS           { return TASKS; }
TENSOR          { return TENSOR; }
TENSORARRAY     { return TENSORARRAY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TENSORARRAY`

```
TENSOR          { return TENSOR; }
TENSORARRAY     { return TENSORARRAY; }
TEXT            { return TEXT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TEXT`

```
TENSORARRAY     { return TENSORARRAY; }
TEXT            { return TEXT; }
THEN            { return THEN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `THEN`

```
TEXT            { return TEXT; }
THEN            { return THEN; }
TIME            { return TIME; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TIME`

```
DATE            { return DATE; }
DATETIME        { return DATETIME; }
DAY             { return DAY; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TIMESTAMP`

```
TIME            { return TIME; }
TIMESTAMP       { return TIMESTAMP; }
TINYINT         { return TINYINT; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TINYINT`

```
TIMESTAMP       { return TIMESTAMP; }
TINYINT         { return TINYINT; }
TO              { return TO; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TRANSACTION`

```
TO              { return TO; }
TRANSACTION     { return TRANSACTION; }
TRANSACTIONS    { return TRANSACTIONS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TRANSACTIONS`

```
TRANSACTION     { return TRANSACTION; }
TRANSACTIONS    { return TRANSACTIONS; }
TRUE            { return TRUE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TRUE`

```
TRANSACTIONS    { return TRANSACTIONS; }
TRUE            { return TRUE; }
TUPLE           { return TUPLE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `TUPLE`

```
TRUE            { return TRUE; }
TUPLE           { return TUPLE; }
UNION           { return UNION; }
```

[↑ Back to docs](lexer_l_docs.md)

### `thread_local`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](lexer_l_docs.md)

### `total`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](lexer_l_docs.md)


## U

### `UNION`

```
TUPLE           { return TUPLE; }
UNION           { return UNION; }
UNIQUE          { return UNIQUE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `UNIQUE`

```
UNION           { return UNION; }
UNIQUE          { return UNIQUE; }
UNSIGNED        { return UNSIGNED; }
```

[↑ Back to docs](lexer_l_docs.md)

### `UNSIGNED`

```
UNIQUE          { return UNIQUE; }
UNSIGNED        { return UNSIGNED; }
USING           { return USING; }
```

[↑ Back to docs](lexer_l_docs.md)

### `UPDATE`

```
USING           { return USING; }
UPDATE          { return UPDATE; }
UUID            { return UUID; }
```

[↑ Back to docs](lexer_l_docs.md)

### `USE`

```
UUID            { return UUID; }
USE             { return USE; }
VALUES          { return VALUES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `USING`

```
UNSIGNED        { return UNSIGNED; }
USING           { return USING; }
UPDATE          { return UPDATE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `UUID`

```
UPDATE          { return UPDATE; }
UUID            { return UUID; }
USE             { return USE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `Unknown`

```

. { fprintf(stderr, "[SQL-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }

```

[↑ Back to docs](lexer_l_docs.md)

### `Unterminated`

```
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str().c_str()); return STRING; }
<SINGLE_QUOTED_STRING><<EOF>>...
```

[↑ Back to docs](lexer_l_docs.md)


## V

### `VALUES`

```
USE             { return USE; }
VALUES          { return VALUES; }
VARIABLE        { return VARIABLE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `VARCHAR`

```
VARIABLES       { return VARIABLES; }
VARCHAR         { return VARCHAR; }
VECTOR          { return VECTOR; }
```

[↑ Back to docs](lexer_l_docs.md)

### `VARIABLE`

```
VALUES          { return VALUES; }
VARIABLE        { return VARIABLE; }
VARIABLES       { return VARIABLES; }
```

[↑ Back to docs](lexer_l_docs.md)

### `VARIABLES`

```
VARIABLE        { return VARIABLE; }
VARIABLES       { return VARIABLES; }
VARCHAR         { return VARCHAR; }
```

[↑ Back to docs](lexer_l_docs.md)

### `VECTOR`

```
MONTHS          { return MONTHS; }
MULTIVECTOR     { return MULTIVECTOR; }
NATURAL         { return NATURAL; }
```

[↑ Back to docs](lexer_l_docs.md)

### `VIEW`

```
VECTOR          { return VECTOR; }
VIEW            { return VIEW; }
WHEN            { return WHEN; }
```

[↑ Back to docs](lexer_l_docs.md)

### `verbose`

```
%option bison-locations
%option verbose
%option debug
```

[↑ Back to docs](lexer_l_docs.md)


## W

### `WHEN`

```
VIEW            { return VIEW; }
WHEN            { return WHEN; }
WHERE           { return WHERE; }
```

[↑ Back to docs](lexer_l_docs.md)

### `WHERE`

```
WHEN            { return WHEN; }
WHERE           { return WHERE; }
WITH            { return WITH; }
```

[↑ Back to docs](lexer_l_docs.md)

### `WITH`

```
WHERE           { return WHERE; }
WITH            { return WITH; }
YEAR            { return YEAR; }
```

[↑ Back to docs](lexer_l_docs.md)

### `Why`

```
int yyerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
}
```

[↑ Back to docs](lexer_l_docs.md)

### `warn`

```
%option noyywrap nounput noinput
%option warn
%option never-interactive
```

[↑ Back to docs](lexer_l_docs.md)


## Y

### `YEAR`

```
WITH            { return WITH; }
YEAR            { return YEAR; }
YEARS           { return YEARS; }
```

[↑ Back to docs](lexer_l_docs.md)

### `YEARS`

```
YEAR            { return YEAR; }
YEARS           { return YEARS; }

```

[↑ Back to docs](lexer_l_docs.md)

### `yyerror`

```

int yyerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
```

[↑ Back to docs](lexer_l_docs.md)

### `yylval`

```
"."[0-9]*  {
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](lexer_l_docs.md)

### `yytext`

```

[-+*/(){},.;<>=^%:?[\]|]    { return yytext[0]; }

```

[↑ Back to docs](lexer_l_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
