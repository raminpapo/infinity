# Keywords Index: search_parser.y

**Source:** `src/parser/search_parser.y`
**Total Keywords:** 169

---


## A

### `AND`

```
%token                 END    0     "end of file"
%token                 AND
%token                 OR
```

[↑ Back to docs](search_parser_y_docs.md)

### `Add`

```
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move($1));
        q->Add(std::move($2));
```

[↑ Back to docs](search_parser_y_docs.md)

### `AnalyzeAndBuildQueryNode`

```
    std::string text = SearchDriver::Unescape($1.text_);
    $$ = driver.AnalyzeAndBuildQueryNode(field, text, $1.from_quoted_);
}
```

[↑ Back to docs](search_parser_y_docs.md)

### `AndQueryNode`

```
    } else {
        auto query = std::make_unique<AndQueryNode>();
        query->Add(std::move($1));
```

[↑ Back to docs](search_parser_y_docs.md)

### `Avoid`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_y_docs.md)

### `apache`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `api`

```
%defines
%define api.namespace {infinity}
%define api.parser.class {SearchParser}
```

[↑ Back to docs](search_parser_y_docs.md)

### `assert`

```
%define api.token.raw
%define parse.assert
%define parse.error verbose
```

[↑ Back to docs](search_parser_y_docs.md)

### `auto`

```
    } else {
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move($1));
```

[↑ Back to docs](search_parser_y_docs.md)


## B

### `Bison`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `basic_filter`

```
/* nonterminal symbol */
%type <std::unique_ptr<QueryNode>>  topLevelQuery query clause term basic_filter_boost basic_filter

```

[↑ Back to docs](search_parser_y_docs.md)

### `basic_filter_boost`

```
/* nonterminal symbol */
%type <std::unique_ptr<QueryNode>>  topLevelQuery query clause term basic_filter_boost basic_filter

```

[↑ Back to docs](search_parser_y_docs.md)

### `blob`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `bool`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `but`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)


## C

### `CARAT`

```
%token <unsigned long> TILDE
%token <float>         CARAT
%token <InfString>     STRING
```

[↑ Back to docs](search_parser_y_docs.md)

### `Clause`

```
// DisjQuery ::= ConjQuery ( OR ConjQuery )*
// ConjQuery ::= Clause ( AND Clause )*
topLevelQuery
```

[↑ Back to docs](search_parser_y_docs.md)

### `ConjQuery`

```
// Query ::= DisjQuery ( DisjQuery )*
// DisjQuery ::= ConjQuery ( OR ConjQuery )*
// ConjQuery ::= Clause ( AND Clause )*
```

[↑ Back to docs](search_parser_y_docs.md)

### `cerr`

```
void SearchParser::error(const location_type &l, const std::string &err_message) {
    std::cerr << "Error: " << err_message << " at " << l << "\n";
}
```

[↑ Back to docs](search_parser_y_docs.md)

### `class`

```
%define api.namespace {infinity}
%define api.parser.class {SearchParser}
%define api.value.type variant
```

[↑ Back to docs](search_parser_y_docs.md)

### `clause`

```
/* nonterminal symbol */
%type <std::unique_ptr<QueryNode>>  topLevelQuery query clause term basic_filter_boost basic_filter

```

[↑ Back to docs](search_parser_y_docs.md)

### `code`

```

/* code snippet copied to generated search_parser.tab.hh */
%code requires{
```

[↑ Back to docs](search_parser_y_docs.md)

### `com`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `complete`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_y_docs.md)

### `const`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_y_docs.md)

### `constructor`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_y_docs.md)

### `copied`

```

/* code snippet copied to generated search_parser.tab.hh */
%code requires{
```

[↑ Back to docs](search_parser_y_docs.md)

### `counter`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_y_docs.md)

### `cpp`

```
// ElasticSearch query string examples: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Infinity ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `current`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## D

### `DisjQuery`

```
// TopLevelQuery ::= Query <EOF>
// Query ::= DisjQuery ( DisjQuery )*
// DisjQuery ::= ConjQuery ( OR ConjQuery )*
```

[↑ Back to docs](search_parser_y_docs.md)

### `debug`

```
%require "3.5"
%debug
%defines
```

[↑ Back to docs](search_parser_y_docs.md)

### `declaration`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_y_docs.md)

### `default`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_y_docs.md)

### `default_field`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `define`

```
%debug
%defines
%define api.namespace {infinity}
```

[↑ Back to docs](search_parser_y_docs.md)

### `defined`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_y_docs.md)

### `defines`

```
%debug
%defines
%define api.namespace {infinity}
```

[↑ Back to docs](search_parser_y_docs.md)

### `definitions`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_y_docs.md)

### `diagnostic`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)

### `driver`

```
// ElasticSearch query string examples: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Infinity ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `dsl`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## E

### `END`

```
/* terminal symbol */
%token                 END    0     "end of file"
%token                 AND
```

[↑ Back to docs](search_parser_y_docs.md)

### `EOF`

```

// TopLevelQuery ::= Query <EOF>
// Query ::= DisjQuery ( DisjQuery )*
```

[↑ Back to docs](search_parser_y_docs.md)

### `ElasticSearch`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `Error`

```
void SearchParser::error(const location_type &l, const std::string &err_message) {
    std::cerr << "Error: " << err_message << " at " << l << "\n";
}
```

[↑ Back to docs](search_parser_y_docs.md)

### `elastic`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `elasticsearch`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `else`

```
        $$ = std::move($2);
    } else if (!($2)) {
        $$ = std::move($1);
```

[↑ Back to docs](search_parser_y_docs.md)

### `empty`

```
    const std::string &field = default_field;
    if(field.empty()){
        error(@1, "default_field is empty");
```

[↑ Back to docs](search_parser_y_docs.md)

### `end`

```
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
}
```

[↑ Back to docs](search_parser_y_docs.md)

### `endif`

```
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
}
```

[↑ Back to docs](search_parser_y_docs.md)

### `err_message`

```
namespace infinity{
void SearchParser::error(const location_type &l, const std::string &err_message) {
    std::cerr << "Error: " << err_message << " ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `error`

```
%define parse.assert
%define parse.error verbose

```

[↑ Back to docs](search_parser_y_docs.md)

### `examples`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## F

### `Forward`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_y_docs.md)

### `FulltextQueryOperatorOption`

```
| query clause {
    assert(driver.operator_option_ == FulltextQueryOperatorOption::kInfinitySyntax);
    if (!($1)) {
```

[↑ Back to docs](search_parser_y_docs.md)

### `field`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `file`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_y_docs.md)

### `flexible`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `float`

```
%token <unsigned long> TILDE
%token <float>         CARAT
%token <InfString>     STRING
```

[↑ Back to docs](search_parser_y_docs.md)

### `for`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_y_docs.md)

### `from_quoted`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `from_quoted_`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_y_docs.md)


## G

### `GCC`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)

### `generated`

```

/* code snippet copied to generated search_parser.tab.hh */
%code requires{
```

[↑ Back to docs](search_parser_y_docs.md)

### `get`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_y_docs.md)

### `github`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `guide`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## H

### `html`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `https`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## I

### `Import`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_y_docs.md)

### `InfString`

```

        class InfString {
        public:
```

[↑ Back to docs](search_parser_y_docs.md)

### `Infinity`

```
// ElasticSearch query string examples: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Infinity ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `ignored`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)

### `implementation`

```

    // Import modules for implementation
    import infinity_core;
```

[↑ Back to docs](search_parser_y_docs.md)

### `import`

```
    // Import modules to get complete type definitions
    import infinity_core;

```

[↑ Back to docs](search_parser_y_docs.md)

### `include`

```
%code requires{
    #include <memory>
    #include <string>
```

[↑ Back to docs](search_parser_y_docs.md)

### `infiniflow`

```
// ElasticSearch query string examples: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Infinity ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `infinity`

```
// ElasticSearch query string examples: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Infinity ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `infinity_core`

```
    // Import modules to get complete type definitions
    import infinity_core;

```

[↑ Back to docs](search_parser_y_docs.md)

### `inplace`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_y_docs.md)

### `iostream`

```
%code{
    #include <iostream>
    #include <sstream>
```

[↑ Back to docs](search_parser_y_docs.md)


## J

### `java`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## L

### `LPAREN`

```
%token                 NOT
%token                 LPAREN
%token                 RPAREN
```

[↑ Back to docs](search_parser_y_docs.md)

### `Lucene`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `lalr1`

```
%language "c++"
%skeleton "lalr1.cc"
%require "3.5"
```

[↑ Back to docs](search_parser_y_docs.md)

### `language`

```

%language "c++"
%skeleton "lalr1.cc"
```

[↑ Back to docs](search_parser_y_docs.md)

### `location_type`

```
namespace infinity{
void SearchParser::error(const location_type &l, const std::string &err_message) {
    std::cerr << "Error: " << err_message << " ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `locations`

```

%locations

```

[↑ Back to docs](search_parser_y_docs.md)

### `long`

```
%token                 OP_COLON
%token <unsigned long> TILDE
%token <float>         CARAT
```

[↑ Back to docs](search_parser_y_docs.md)

### `lucene`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## M

### `MultiplyWeight`

```
    if ($$) {
        $$->MultiplyWeight($4);
    }
```

[↑ Back to docs](search_parser_y_docs.md)

### `main`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `make_unique`

```
    } else {
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move($1));
```

[↑ Back to docs](search_parser_y_docs.md)

### `memory`

```
%code requires{
    #include <memory>
    #include <string>
```

[↑ Back to docs](search_parser_y_docs.md)

### `modules`

```

    // Import modules to get complete type definitions
    import infinity_core;
```

[↑ Back to docs](search_parser_y_docs.md)

### `move`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_y_docs.md)


## N

### `NOT`

```
%token                 OR
%token                 NOT
%token                 LPAREN
```

[↑ Back to docs](search_parser_y_docs.md)

### `NotQueryNode`

```
    } else {
        auto query = std::make_unique<NotQueryNode>();
        query->Add(std::move($2));
```

[↑ Back to docs](search_parser_y_docs.md)

### `namespace`

```
%defines
%define api.namespace {infinity}
%define api.parser.class {SearchParser}
```

[↑ Back to docs](search_parser_y_docs.md)

### `new`

```
        public:
            // Bison requires default constructor for inplace new
            InfString() = default;
```

[↑ Back to docs](search_parser_y_docs.md)

### `nonterminal`

```

/* nonterminal symbol */
%type <std::unique_ptr<QueryNode>>  topLevelQuery query clause term basic_filter_boost basic_filter
```

[↑ Back to docs](search_parser_y_docs.md)

### `nullptr`

```
    if (!($2)) {
        $$ = nullptr;
    } else {
```

[↑ Back to docs](search_parser_y_docs.md)


## O

### `OP_COLON`

```
%token                 RPAREN
%token                 OP_COLON
%token <unsigned long> TILDE
```

[↑ Back to docs](search_parser_y_docs.md)

### `OrQueryNode`

```
    } else {
        auto q = std::make_unique<OrQueryNode>();
        q->Add(std::move($1));
```

[↑ Back to docs](search_parser_y_docs.md)

### `operator_option_`

```
| query clause {
    assert(driver.operator_option_ == FulltextQueryOperatorOption::kInfinitySyntax);
    if (!($1)) {
```

[↑ Back to docs](search_parser_y_docs.md)

### `org`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## P

### `param`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `parse`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `parse_result`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `parser`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `pragma`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)

### `public`

```
        class InfString {
        public:
            // Bison requires default constructor for inplace new
```

[↑ Back to docs](search_parser_y_docs.md)


## Q

### `Query`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `QueryNode`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `query`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `queryparser`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## R

### `RPAREN`

```
%token                 LPAREN
%token                 RPAREN
%token                 OP_COLON
```

[↑ Back to docs](search_parser_y_docs.md)

### `raw`

```
%define api.value.type variant
%define api.token.raw
%define parse.assert
```

[↑ Back to docs](search_parser_y_docs.md)

### `reference`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `require`

```
%skeleton "lalr1.cc"
%require "3.5"
%debug
```

[↑ Back to docs](search_parser_y_docs.md)

### `requires`

```
/* code snippet copied to generated search_parser.tab.hh */
%code requires{
    #include <memory>
```

[↑ Back to docs](search_parser_y_docs.md)


## S

### `STRING`

```
%token <float>         CARAT
%token <InfString>     STRING

```

[↑ Back to docs](search_parser_y_docs.md)

### `SearchDriver`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `SearchParser`

```
%define api.namespace {infinity}
%define api.parser.class {SearchParser}
%define api.value.type variant
```

[↑ Back to docs](search_parser_y_docs.md)

### `SearchScanner`

```
    namespace infinity {
        // Forward declaration for SearchScanner (defined in .h file)
        class SearchScanner;
```

[↑ Back to docs](search_parser_y_docs.md)

### `StandardSyntaxParser`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `scanner`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `search_driver`

```
// ElasticSearch query string examples: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Infinity ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `search_parser`

```

/* code snippet copied to generated search_parser.tab.hh */
%code requires{
```

[↑ Back to docs](search_parser_y_docs.md)

### `search_scanner`

```
    import infinity_core;
    import search_scanner;

```

[↑ Back to docs](search_parser_y_docs.md)

### `set`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)

### `skeleton`

```
%language "c++"
%skeleton "lalr1.cc"
%require "3.5"
```

[↑ Back to docs](search_parser_y_docs.md)

### `snippet`

```

/* code snippet copied to generated search_parser.tab.hh */
%code requires{
```

[↑ Back to docs](search_parser_y_docs.md)

### `src`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `sstream`

```
    #include <iostream>
    #include <sstream>
    #include <string>
```

[↑ Back to docs](search_parser_y_docs.md)

### `standard`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `std`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `string`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `symbol`

```

/* terminal symbol */
%token                 END    0     "end of file"
```

[↑ Back to docs](search_parser_y_docs.md)

### `syntax`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## T

### `TILDE`

```
%token                 OP_COLON
%token <unsigned long> TILDE
%token <float>         CARAT
```

[↑ Back to docs](search_parser_y_docs.md)

### `TopLevelQuery`

```

// TopLevelQuery ::= Query <EOF>
// Query ::= DisjQuery ( DisjQuery )*
```

[↑ Back to docs](search_parser_y_docs.md)

### `tab`

```

/* code snippet copied to generated search_parser.tab.hh */
%code requires{
```

[↑ Back to docs](search_parser_y_docs.md)

### `term`

```

/* terminal symbol */
%token                 END    0     "end of file"
```

[↑ Back to docs](search_parser_y_docs.md)

### `terminal`

```

/* terminal symbol */
%token                 END    0     "end of file"
```

[↑ Back to docs](search_parser_y_docs.md)

### `text`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `text_`

```
            InfString() = default;
            InfString(std::string text, bool from_quoted) : text_{std::move(text)}, from_quoted_{from_quoted} {}
  ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `the`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_y_docs.md)

### `token`

```
%define api.value.type variant
%define api.token.raw
%define parse.assert
```

[↑ Back to docs](search_parser_y_docs.md)

### `type`

```
%define api.parser.class {SearchParser}
%define api.value.type variant
%define api.token.raw
```

[↑ Back to docs](search_parser_y_docs.md)


## U

### `Unescape`

```
    }
    std::string text = SearchDriver::Unescape($1.text_);
    $$ = driver.AnalyzeAndBuildQueryNode(field, text, $1.from_quoted_);
```

[↑ Back to docs](search_parser_y_docs.md)

### `undef`

```

    #undef yylex
    #define yylex scanner.yylex
```

[↑ Back to docs](search_parser_y_docs.md)

### `unique_ptr`

```

%parse-param {SearchScanner &scanner} {const SearchDriver &driver} {const std::string &default_field} {std::unique_ptr<QueryNode> &parse_result}

```

[↑ Back to docs](search_parser_y_docs.md)

### `unit_test`

```
// ElasticSearch query string examples: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Infinity ...
```

[↑ Back to docs](search_parser_y_docs.md)

### `unsigned`

```
%token                 OP_COLON
%token <unsigned long> TILDE
%token <float>         CARAT
```

[↑ Back to docs](search_parser_y_docs.md)


## V

### `value`

```
%define api.parser.class {SearchParser}
%define api.value.type variant
%define api.token.raw
```

[↑ Back to docs](search_parser_y_docs.md)

### `variable`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)

### `variant`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)

### `vector`

```
    #include <string>
    #include <vector>

```

[↑ Back to docs](search_parser_y_docs.md)

### `verbose`

```
%define parse.assert
%define parse.error verbose

```

[↑ Back to docs](search_parser_y_docs.md)

### `void`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_y_docs.md)


## W

### `Wunused`

```
    #if defined(__GNUC__) || defined(__clang__)
    #pragma GCC diagnostic ignored "-Wunused-but-set-variable"
    #endif
```

[↑ Back to docs](search_parser_y_docs.md)

### `warnings`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_y_docs.md)

### `with`

```

    // Avoid warnings with the error counter.
    #if defined(__GNUC__) || defined(__clang__)
```

[↑ Back to docs](search_parser_y_docs.md)

### `www`

```
// Bison variant of [Lucene syntax](https://github.com/apache/lucene/blob/main/lucene/queryparser/src/java/org/apache/lucene/queryparser/flexible/stan...
```

[↑ Back to docs](search_parser_y_docs.md)


## Y

### `YYERROR`

```
        error(@1, "default_field is empty");
        YYERROR;
    }
```

[↑ Back to docs](search_parser_y_docs.md)

### `yylex`

```

    #undef yylex
    #define yylex scanner.yylex
```

[↑ Back to docs](search_parser_y_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
