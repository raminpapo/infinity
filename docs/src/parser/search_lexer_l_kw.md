# Keywords Index: search_lexer.l

**Source:** `src/parser/search_lexer.l`
**Total Keywords:** 148

---


## A

### `AND`

```

AND     { return token::AND; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `ASC`

```

ASC     [\x00-\x7f]
ASCN    [\x00-\t\v-\x7f]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `ASCN`

```
ASC     [\x00-\x7f]
ASCN    [\x00-\t\v-\x7f]
U       [\x80-\xbf]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `and`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](search_lexer_l_docs.md)


## B

### `BEGIN`

```

\'                                      { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see ...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `backslash`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `batch`

```
%option yyclass="infinity::SearchScannerInfinitySyntax"
%option noyywrap nounput batch debug noinput
%option prefix="SearchScannerInfinitySyntax"
```

[↑ Back to docs](search_lexer_l_docs.md)

### `beginning`

```
%%
%{          /** Code executed at the beginning of yylex **/
            yylval = lval;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `build`

```
"^"[0-9]+("."[0-9]*)? |
"^."[0-9]+         { yylval->build(std::strtof(yytext+1, NULL)); return token::CARAT; }

```

[↑ Back to docs](search_lexer_l_docs.md)


## C

### `CARAT`

```
"^"[0-9]+("."[0-9]*)? |
"^."[0-9]+         { yylval->build(std::strtof(yytext+1, NULL)); return token::CARAT; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `Clear`

```

\'                                      { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see ...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `Code`

```
%%
%{          /** Code executed at the beginning of yylex **/
            yylval = lval;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `cerr`

```
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>(InfString(std::move(string_buffer).str(), true)); return token::STRI...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `characters`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `clear`

```

\'                                      { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see ...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `columns`

```
/* update location on matching */
#define YY_USER_ACTION loc->step(); loc->columns(yyleng);

```

[↑ Back to docs](search_lexer_l_docs.md)

### `com`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `const`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `cstdlib`

```
#include <iostream>
#include <cstdlib>

```

[↑ Back to docs](search_lexer_l_docs.md)


## D

### `DOUBLE_QUOTED_STRING`

```
%x SINGLE_QUOTED_STRING
%x DOUBLE_QUOTED_STRING

```

[↑ Back to docs](search_lexer_l_docs.md)

### `DQNOESCAPE`

```
SQNOESCAPE  [\x00-\xff]{-}['\\]
DQNOESCAPE  [\x00-\xff]{-}["\\]

```

[↑ Back to docs](search_lexer_l_docs.md)

### `debug`

```
%option yyclass="infinity::SearchScannerInfinitySyntax"
%option noyywrap nounput batch debug noinput
%option prefix="SearchScannerInfinitySyntax"
```

[↑ Back to docs](search_lexer_l_docs.md)

### `define`

```
/* Implementation of yyFlexScanner */
#define SearchScannerDerived SearchScannerInfinitySyntax
#include "search_scanner_derived.h"
```

[↑ Back to docs](search_lexer_l_docs.md)

### `double`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)


## E

### `END`

```
/* define yyterminate as this instead of NULL */
#define yyterminate() return( token::END )

```

[↑ Back to docs](search_lexer_l_docs.md)

### `EOF`

```
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>(InfString(std::move(string_buffer).str(), true)); return token::STRI...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `ESCAPABLE`

```

ESCAPABLE   [\x20()^"'~*?:\\]
ESCAPED     \\{ESCAPABLE}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `ESCAPED`

```
ESCAPABLE   [\x20()^"'~*?:\\]
ESCAPED     \\{ESCAPABLE}
NOESCAPE    [[:graph:]]{-}[\x20()^"'~*?:\\]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `Error`

```
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>(InfString(std::move(string_buffer).str(), true)); return token::STRI...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `endl`

```
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>(InfString(std::move(string_buffer).str(), true)); return token::STRI...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `escaped`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `exclude`

```

/* msvc2010 requires that we exclude this header file. */
#define YY_NO_UNISTD_H
```

[↑ Back to docs](search_lexer_l_docs.md)

### `executed`

```
%%
%{          /** Code executed at the beginning of yylex **/
            yylval = lval;
```

[↑ Back to docs](search_lexer_l_docs.md)


## F

### `false`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `file`

```

/* msvc2010 requires that we exclude this header file. */
#define YY_NO_UNISTD_H
```

[↑ Back to docs](search_lexer_l_docs.md)

### `flexlexer`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `for`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)


## G

### `graph`

```
ESCAPED     \\{ESCAPABLE}
NOESCAPE    [[:graph:]]{-}[\x20()^"'~*?:\\]
SQNOESCAPE  [\x00-\xff]{-}['\\]
```

[↑ Back to docs](search_lexer_l_docs.md)


## H

### `header`

```

/* msvc2010 requires that we exclude this header file. */
#define YY_NO_UNISTD_H
```

[↑ Back to docs](search_lexer_l_docs.md)

### `https`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)


## I

### `INITIAL`

```
<SINGLE_QUOTED_STRING>\\([\x00-\xff]?)  { string_buffer << yytext; }
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `Implementation`

```

/* Implementation of yyFlexScanner */
#define SearchScannerDerived SearchScannerInfinitySyntax
```

[↑ Back to docs](search_lexer_l_docs.md)

### `InfString`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `ignore`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](search_lexer_l_docs.md)

### `include`

```
%{
#include <string>
#include <sstream>
```

[↑ Back to docs](search_lexer_l_docs.md)

### `infinity`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `instead`

```

/* define yyterminate as this instead of NULL */
#define yyterminate() return( token::END )
```

[↑ Back to docs](search_lexer_l_docs.md)

### `int`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `interactive`

```
%option warn
%option never-interactive

```

[↑ Back to docs](search_lexer_l_docs.md)

### `iostream`

```
#include <sstream>
#include <iostream>
#include <cstdlib>
```

[↑ Back to docs](search_lexer_l_docs.md)


## L

### `LPAREN`

```

"("     { return token::LPAREN; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `Lexer`

```
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>(InfString(std::move(string_buffer).str(), true)); return token::STRI...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `Lucene`

```
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>(InfString(std::move(string_buffer).str(), true)); return token::STRI...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `loc`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `location`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `location_type`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `lval`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)


## M

### `make`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `manually`

```

\'                                      { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see ...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `matching`

```

/* update location on matching */
#define YY_USER_ACTION loc->step(); loc->columns(yyleng);
```

[↑ Back to docs](search_lexer_l_docs.md)

### `move`

```
<SINGLE_QUOTED_STRING>\\([\x00-\xff]?)  { string_buffer << yytext; }
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `msvc2010`

```

/* msvc2010 requires that we exclude this header file. */
#define YY_NO_UNISTD_H
```

[↑ Back to docs](search_lexer_l_docs.md)


## N

### `NOESCAPE`

```
ESCAPED     \\{ESCAPABLE}
NOESCAPE    [[:graph:]]{-}[\x20()^"'~*?:\\]
SQNOESCAPE  [\x00-\xff]{-}['\\]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `NOT`

```

NOT     { return token::NOT; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `NULL`

```

/* define yyterminate as this instead of NULL */
#define yyterminate() return( token::END )
```

[↑ Back to docs](search_lexer_l_docs.md)

### `Note`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `never`

```
%option warn
%option never-interactive

```

[↑ Back to docs](search_lexer_l_docs.md)

### `noinput`

```
%option yyclass="infinity::SearchScannerInfinitySyntax"
%option noyywrap nounput batch debug noinput
%option prefix="SearchScannerInfinitySyntax"
```

[↑ Back to docs](search_lexer_l_docs.md)

### `nounput`

```
%option yyclass="infinity::SearchScannerInfinitySyntax"
%option noyywrap nounput batch debug noinput
%option prefix="SearchScannerInfinitySyntax"
```

[↑ Back to docs](search_lexer_l_docs.md)

### `noyywrap`

```
%option yyclass="infinity::SearchScannerInfinitySyntax"
%option noyywrap nounput batch debug noinput
%option prefix="SearchScannerInfinitySyntax"
```

[↑ Back to docs](search_lexer_l_docs.md)


## O

### `OP_COLON`

```

:       { return token::OP_COLON; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `option`

```

%option c++
%option yyclass="infinity::SearchScannerInfinitySyntax"
```

[↑ Back to docs](search_lexer_l_docs.md)


## P

### `pattern`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `prefix`

```
%option noyywrap nounput batch debug noinput
%option prefix="SearchScannerInfinitySyntax"
%option warn
```

[↑ Back to docs](search_lexer_l_docs.md)


## Q

### `questions`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `quoted`

```

/* for temporary storage of quoted string */
static thread_local std::stringstream string_buffer;
```

[↑ Back to docs](search_lexer_l_docs.md)


## R

### `RPAREN`

```

")"     { return token::RPAREN; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `requires`

```

/* msvc2010 requires that we exclude this header file. */
#define YY_NO_UNISTD_H
```

[↑ Back to docs](search_lexer_l_docs.md)

### `return`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `returns`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)


## S

### `SINGLE_QUOTED_STRING`

```

%x SINGLE_QUOTED_STRING
%x DOUBLE_QUOTED_STRING
```

[↑ Back to docs](search_lexer_l_docs.md)

### `SQNOESCAPE`

```
NOESCAPE    [[:graph:]]{-}[\x20()^"'~*?:\\]
SQNOESCAPE  [\x00-\xff]{-}['\\]
DQNOESCAPE  [\x00-\xff]{-}["\\]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `STRING`

```

%x SINGLE_QUOTED_STRING
%x DOUBLE_QUOTED_STRING
```

[↑ Back to docs](search_lexer_l_docs.md)

### `SearchParser`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `SearchScannerDerived`

```
/* Implementation of yyFlexScanner */
#define SearchScannerDerived SearchScannerInfinitySyntax
#include "search_scanner_derived.h"
```

[↑ Back to docs](search_lexer_l_docs.md)

### `SearchScannerInfinitySyntax`

```
/* Implementation of yyFlexScanner */
#define SearchScannerDerived SearchScannerInfinitySyntax
#include "search_scanner_derived.h"
```

[↑ Back to docs](search_lexer_l_docs.md)

### `search_scanner_derived`

```
#define SearchScannerDerived SearchScannerInfinitySyntax
#include "search_scanner_derived.h"
#undef SearchScannerDerived
```

[↑ Back to docs](search_lexer_l_docs.md)

### `see`

```

\'                                      { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see ...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `semantic_type`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `shall`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `shorter`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `space`

```

[ \t\n]+        /* ignore \t\n and space */;

```

[↑ Back to docs](search_lexer_l_docs.md)

### `special`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `sstream`

```
#include <string>
#include <sstream>
#include <iostream>
```

[↑ Back to docs](search_lexer_l_docs.md)

### `stackoverflow`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `static`

```
/* for temporary storage of quoted string */
static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](search_lexer_l_docs.md)

### `std`

```
#include <iostream>
#include <cstdlib>

```

[↑ Back to docs](search_lexer_l_docs.md)

### `step`

```
/* update location on matching */
#define YY_USER_ACTION loc->step(); loc->columns(yyleng);

```

[↑ Back to docs](search_lexer_l_docs.md)

### `storage`

```

/* for temporary storage of quoted string */
static thread_local std::stringstream string_buffer;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `str`

```
%{
#include <string>
#include <sstream>
```

[↑ Back to docs](search_lexer_l_docs.md)

### `strbuf`

```

\'                                      { BEGIN SINGLE_QUOTED_STRING; string_buffer.clear(); string_buffer.str(""); }  // Clear strbuf manually, see ...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `string`

```
%{
#include <string>
#include <sstream>
```

[↑ Back to docs](search_lexer_l_docs.md)

### `string_buffer`

```
/* for temporary storage of quoted string */
static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](search_lexer_l_docs.md)

### `stringstream`

```
/* for temporary storage of quoted string */
static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](search_lexer_l_docs.md)

### `strtof`

```
"^"[0-9]+("."[0-9]*)? |
"^."[0-9]+         { yylval->build(std::strtof(yytext+1, NULL)); return token::CARAT; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `strtoul`

```

"~"[0-9]+          { yylval->build(std::strtoul(yytext+1, NULL, 10)); return token::TILDE; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `support`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)


## T

### `TILDE`

```

"~"[0-9]+          { yylval->build(std::strtoul(yytext+1, NULL, 10)); return token::TILDE; }

```

[↑ Back to docs](search_lexer_l_docs.md)

### `temporary`

```

/* for temporary storage of quoted string */
static thread_local std::stringstream string_buffer;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `that`

```

/* msvc2010 requires that we exclude this header file. */
#define YY_NO_UNISTD_H
```

[↑ Back to docs](search_lexer_l_docs.md)

### `the`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `this`

```

/* define yyterminate as this instead of NULL */
#define yyterminate() return( token::END )
```

[↑ Back to docs](search_lexer_l_docs.md)

### `thread_local`

```
/* for temporary storage of quoted string */
static thread_local std::stringstream string_buffer;

```

[↑ Back to docs](search_lexer_l_docs.md)

### `token`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `tokens`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)

### `true`

```
<SINGLE_QUOTED_STRING>\\([\x00-\xff]?)  { string_buffer << yytext; }
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `typedef`

```

/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;
```

[↑ Back to docs](search_lexer_l_docs.md)


## U

### `UANY`

```
U4      [\xf0-\xf4]
UANY    {ASC}|{U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
UANYN   {ASCN}|{U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `UANYN`

```
UANY    {ASC}|{U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
UANYN   {ASCN}|{U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
UONLY   {U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `UONLY`

```
UANYN   {ASCN}|{U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
UONLY   {U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}

```

[↑ Back to docs](search_lexer_l_docs.md)

### `Unterminated`

```
<SINGLE_QUOTED_STRING>\'                { BEGIN INITIAL; yylval->build<InfString>(InfString(std::move(string_buffer).str(), true)); return token::STRI...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `undef`

```
#include "search_scanner_derived.h"
#undef SearchScannerDerived
#undef  YY_DECL
```

[↑ Back to docs](search_lexer_l_docs.md)

### `unicode`

```

({UONLY}|{ESCAPED}|{NOESCAPE})+ { yylval->build<InfString>(InfString(yytext, false)); return token::STRING; }  // https://stackoverflow.com/questions...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `update`

```

/* update location on matching */
#define YY_USER_ACTION loc->step(); loc->columns(yyleng);
```

[↑ Back to docs](search_lexer_l_docs.md)

### `using`

```
/* typedef to make the returns for the tokens shorter */
using token = infinity::SearchParser::token;

```

[↑ Back to docs](search_lexer_l_docs.md)


## W

### `warn`

```
%option prefix="SearchScannerInfinitySyntax"
%option warn
%option never-interactive
```

[↑ Back to docs](search_lexer_l_docs.md)

### `with`

```

            /* Note: special characters in pattern shall be double-quoted or escaped with backslash: ' ()^"~*?:\\' */
%}
```

[↑ Back to docs](search_lexer_l_docs.md)


## X

### `x00`

```

ASC     [\x00-\x7f]
ASCN    [\x00-\t\v-\x7f]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `x20`

```

ESCAPABLE   [\x20()^"'~*?:\\]
ESCAPED     \\{ESCAPABLE}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `x7f`

```

ASC     [\x00-\x7f]
ASCN    [\x00-\t\v-\x7f]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `x80`

```
ASCN    [\x00-\t\v-\x7f]
U       [\x80-\xbf]
U2      [\xc2-\xdf]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xbf`

```
ASCN    [\x00-\t\v-\x7f]
U       [\x80-\xbf]
U2      [\xc2-\xdf]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xc2`

```
U       [\x80-\xbf]
U2      [\xc2-\xdf]
U3      [\xe0-\xef]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xdf`

```
U       [\x80-\xbf]
U2      [\xc2-\xdf]
U3      [\xe0-\xef]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xe0`

```
U2      [\xc2-\xdf]
U3      [\xe0-\xef]
U4      [\xf0-\xf4]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xef`

```
U2      [\xc2-\xdf]
U3      [\xe0-\xef]
U4      [\xf0-\xf4]
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xf0`

```
U3      [\xe0-\xef]
U4      [\xf0-\xf4]
UANY    {ASC}|{U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xf4`

```
U3      [\xe0-\xef]
U4      [\xf0-\xf4]
UANY    {ASC}|{U2}{U}|{U3}{U}{U}|{U4}{U}{U}{U}
```

[↑ Back to docs](search_lexer_l_docs.md)

### `xff`

```
NOESCAPE    [[:graph:]]{-}[\x20()^"'~*?:\\]
SQNOESCAPE  [\x00-\xff]{-}['\\]
DQNOESCAPE  [\x00-\xff]{-}["\\]
```

[↑ Back to docs](search_lexer_l_docs.md)


## Y

### `YY_DECL`

```
#undef SearchScannerDerived
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * c...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `YY_NO_UNISTD_H`

```
/* msvc2010 requires that we exclude this header file. */
#define YY_NO_UNISTD_H

```

[↑ Back to docs](search_lexer_l_docs.md)

### `YY_USER_ACTION`

```
/* update location on matching */
#define YY_USER_ACTION loc->step(); loc->columns(yyleng);

```

[↑ Back to docs](search_lexer_l_docs.md)

### `yyclass`

```
%option c++
%option yyclass="infinity::SearchScannerInfinitySyntax"
%option noyywrap nounput batch debug noinput
```

[↑ Back to docs](search_lexer_l_docs.md)

### `yyleng`

```
/* update location on matching */
#define YY_USER_ACTION loc->step(); loc->columns(yyleng);

```

[↑ Back to docs](search_lexer_l_docs.md)

### `yylex`

```
#undef  YY_DECL
#define YY_DECL int infinity::SearchScannerInfinitySyntax::yylex(infinity::SearchParser::semantic_type * const lval, infinity::SearchP...
```

[↑ Back to docs](search_lexer_l_docs.md)

### `yylval`

```
%{          /** Code executed at the beginning of yylex **/
            yylval = lval;

```

[↑ Back to docs](search_lexer_l_docs.md)

### `yyterminate`

```

/* define yyterminate as this instead of NULL */
#define yyterminate() return( token::END )
```

[↑ Back to docs](search_lexer_l_docs.md)

### `yytext`

```
"^"[0-9]+("."[0-9]*)? |
"^."[0-9]+         { yylval->build(std::strtof(yytext+1, NULL)); return token::CARAT; }

```

[↑ Back to docs](search_lexer_l_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
