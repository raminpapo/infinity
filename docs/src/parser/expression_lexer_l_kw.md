# Keywords Index: expression_lexer.l

**Source:** `src/parser/expression_lexer.l`
**Total Keywords:** 99

---


## A

### `AND`

```

AND             { return AND; }
AS              { return AS; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `and`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `atof`

```
"."[0-9]*  {
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## B

### `BEGIN`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `BETWEEN`

```
AS              { return AS; }
BETWEEN         { return BETWEEN; }
FALSE           { return FALSE; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `batch`

```
%option never-interactive
%option batch
%option case-insensitive
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `bison`

```
%option reentrant
%option bison-bridge

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `bridge`

```
%option reentrant
%option bison-bridge

```

[↑ Back to docs](expression_lexer_l_docs.md)


## C

### `Character`

```

. { fprintf(stderr, "[EXPRESSION-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `Clear`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `c_str`

```
<SINGLE_QUOTED_STRING>[^']*   { string_buffer << yytext; }
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `cannot`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `case`

```
%option batch
%option case-insensitive
%option bison-locations
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `char`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `clear`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `const`

```

int expressionerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## D

### `DOUBLE_VALUE`

```
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
}
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `debug`

```
%option verbose
%option debug

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `double_value`

```
"."[0-9]*  {
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## E

### `EOF`

```
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str().c_str()); return STRING; }
<SINGLE_QUOTED_STRING><<EOF>>...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `EQUAL`

```

"=="            { return EQUAL; }
"!="            { return NOT_EQ; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `EXPRESSION`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `Error`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `errno`

```
-?[0-9]+ {
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `expression`

```

#include "expression_parser.h"
#include "expression_parser_result.h"
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `expression_parser`

```

#include "expression_parser.h"
#include "expression_parser_result.h"
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `expression_parser_result`

```
#include "expression_parser.h"
#include "expression_parser_result.h"
import std;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `expressionerror`

```

int expressionerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## F

### `FALSE`

```
BETWEEN         { return BETWEEN; }
FALSE           { return FALSE; }
IN              { return IN; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `fprintf`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## G

### `GREATER_EQ`

```
"<="            { return LESS_EQ; }
">="            { return GREATER_EQ; }

```

[↑ Back to docs](expression_lexer_l_docs.md)


## H

### `here`

```
int expressionerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
}
```

[↑ Back to docs](expression_lexer_l_docs.md)


## I

### `IDENTIFIER`

```
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len - 1);
    return IDENTIFIER;
}
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `INITIAL`

```
<SINGLE_QUOTED_STRING>[^']*   { string_buffer << yytext; }
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `Integer`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `ignore`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `import`

```
#include "expression_parser_result.h"
import std;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `include`

```

#include "expression_parser.h"
#include "expression_parser_result.h"
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `insensitive`

```
%option batch
%option case-insensitive
%option bison-locations
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `int`

```
%option warn
%option never-interactive
%option batch
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `interactive`

```
%option warn
%option never-interactive
%option batch
```

[↑ Back to docs](expression_lexer_l_docs.md)


## L

### `LESS_EQ`

```
"<>"            { return NOT_EQ; }
"<="            { return LESS_EQ; }
">="            { return GREATER_EQ; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `LIKE`

```
IS              { return IS; }
LIKE            { return LIKE; }
NOT             { return NOT; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `LONG_VALUE`

```
    }
    return LONG_VALUE;
}
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `Lexer`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `length`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `locations`

```
%option case-insensitive
%option bison-locations
%option verbose
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `long`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `long_value`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](expression_lexer_l_docs.md)


## M

### `malloc`

```
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
    memset(yylval->str_value, 0, str_len);
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `manually`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `memcpy`

```
    memset(yylval->str_value, 0, str_len);
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len - 1);
    return IDENTIFIER;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `memset`

```
    yylval->str_value = (char*)malloc(str_len);
    memset(yylval->str_value, 0, str_len);
    memcpy(yylval->str_value, (char*)(yytext + 1), str_len ...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `msg`

```

int expressionerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## N

### `NOT`

```
LIKE            { return LIKE; }
NOT             { return NOT; }
NULL            { return NULLABLE; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `NOT_EQ`

```
"=="            { return EQUAL; }
"!="            { return NOT_EQ; }
"<>"            { return NOT_EQ; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `NULL`

```
NOT             { return NOT; }
NULL            { return NULLABLE; }
OR              { return OR; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `NULLABLE`

```
NOT             { return NOT; }
NULL            { return NULLABLE; }
OR              { return OR; }
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `never`

```
%option warn
%option never-interactive
%option batch
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `noinput`

```

%option noyywrap nounput noinput
%option warn
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `nounput`

```

%option noyywrap nounput noinput
%option warn
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `noyywrap`

```

%option noyywrap nounput noinput
%option warn
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `null`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `nullptr`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](expression_lexer_l_docs.md)


## O

### `option`

```

%option reentrant
%option bison-bridge
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `out`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## P

### `parsed`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `prefix`

```

%option prefix="expression"

```

[↑ Back to docs](expression_lexer_l_docs.md)


## Q

### `quota`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## R

### `range`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `reentrant`

```

%option reentrant
%option bison-bridge
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `return`

```

AND             { return AND; }
AS              { return AS; }
```

[↑ Back to docs](expression_lexer_l_docs.md)


## S

### `SINGLE_QUOTED_STRING`

```

%x SINGLE_QUOTED_STRING

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `STRING`

```

%x SINGLE_QUOTED_STRING

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `see`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `space`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `static`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `std`

```
#include "expression_parser_result.h"
import std;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `stderr`

```
    if (errno) {
        return fprintf(stderr, "[EXPRESSION-Lexer-Error] Integer cannot be parsed - is it out of range?");
        return 0;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `str`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `str_len`

```
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `str_value`

```
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
    memset(yylval->str_value, 0, str_len);
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `strbuf`

```

\'                            { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see #170
<SING...
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `strdup`

```
[A-Za-z][A-Za-z0-9_]* {
    yylval->str_value = strdup(yytext);
    return IDENTIFIER;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `string`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `string_buffer`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `stringstream`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `strlen`

```
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
    yylval->str_value = (char*)malloc(str_len);
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `strtoll`

```
    errno = 0;
    yylval->long_value = strtoll(yytext, nullptr, 0);
    if (errno) {
```

[↑ Back to docs](expression_lexer_l_docs.md)


## T

### `TRUE`

```
OR              { return OR; }
TRUE            { return TRUE; }

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `thread_local`

```

static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `total`

```
\"[^\"\n]+\" {
    // total length - 2 of quota + 1 null char
    long str_len = strlen(yytext) - 1;
```

[↑ Back to docs](expression_lexer_l_docs.md)


## U

### `Unknown`

```

. { fprintf(stderr, "[EXPRESSION-Lexer-Error] Unknown Character: %c\n", yytext[0]); return 0; }

```

[↑ Back to docs](expression_lexer_l_docs.md)

### `Unterminated`

```
<SINGLE_QUOTED_STRING>\'      { BEGIN INITIAL; yylval->str_value = strdup(string_buffer.str().c_str()); return STRING; }
<SINGLE_QUOTED_STRING><<EOF>>...
```

[↑ Back to docs](expression_lexer_l_docs.md)


## V

### `verbose`

```
%option bison-locations
%option verbose
%option debug
```

[↑ Back to docs](expression_lexer_l_docs.md)


## W

### `Why`

```
int expressionerror(const char *msg) {
    fprintf(stderr, "[Why here?] %s\n",msg); return 0;
}
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `warn`

```
%option noyywrap nounput noinput
%option warn
%option never-interactive
```

[↑ Back to docs](expression_lexer_l_docs.md)


## Y

### `yylval`

```
"."[0-9]*  {
    yylval->double_value = atof(yytext);
    return DOUBLE_VALUE;
```

[↑ Back to docs](expression_lexer_l_docs.md)

### `yytext`

```

[-+*/(){},.;<>=^%:?[\]|]    { return yytext[0]; }

```

[↑ Back to docs](expression_lexer_l_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
