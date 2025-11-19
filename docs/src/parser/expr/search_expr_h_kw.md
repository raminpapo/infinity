# Keywords Index: search_expr.h

**Source:** `src/parser/expr/search_expr.h`
**Total Keywords:** 82

---


## A

### `AddExpr`

```
    void SetExprs(std::vector<infinity::ParsedExpr *> *exprs);
    void AddExpr(infinity::ParsedExpr *expr);
    void Validate() const;
```

[↑ Back to docs](search_expr_h_docs.md)

### `and`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `array`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)


## C

### `class`

```

class MatchExpr;
class QueryExpr;
```

[↑ Back to docs](search_expr_h_docs.md)

### `combination`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `combining`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_expr_h_docs.md)

### `const`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](search_expr_h_docs.md)

### `current`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)


## D

### `DSL`

```
 * knn  - (Optional, object or array of objects) Defines the kNN query to run.
 * query - (Optional, query object) Defines the search definition using...
```

[↑ Back to docs](search_expr_h_docs.md)

### `Defines`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](search_expr_h_docs.md)

### `definition`

```
 * knn  - (Optional, object or array of objects) Defines the kNN query to run.
 * query - (Optional, query object) Defines the search definition using...
```

[↑ Back to docs](search_expr_h_docs.md)


## E

### `elastic`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)

### `elasticsearch`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](search_expr_h_docs.md)

### `explicit`

```
public:
    explicit SearchExpr() : ParsedExpr(ParsedExprType::kSearch) {}

```

[↑ Back to docs](search_expr_h_docs.md)

### `expr`

```
 */
#include "parsed_expr.h"

```

[↑ Back to docs](search_expr_h_docs.md)

### `exprs`

```

    void SetExprs(std::vector<infinity::ParsedExpr *> *exprs);
    void AddExpr(infinity::ParsedExpr *expr);
```

[↑ Back to docs](search_expr_h_docs.md)

### `exprs_`

```
public:
    std::vector<ParsedExpr *> match_exprs_{};
    std::vector<FusionExpr *> fusion_exprs_{};
```

[↑ Back to docs](search_expr_h_docs.md)


## F

### `FusionExpr`

```
class MatchSparseExpr;
class FusionExpr;

```

[↑ Back to docs](search_expr_h_docs.md)

### `for`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `from`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `fusion_exprs_`

```
    std::vector<ParsedExpr *> match_exprs_{};
    std::vector<FusionExpr *> fusion_exprs_{};

```

[↑ Back to docs](search_expr_h_docs.md)


## G

### `guide`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)


## H

### `html`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)

### `https`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)


## I

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](search_expr_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_expr_h_docs.md)

### `include`

```
 */
#include "parsed_expr.h"

```

[↑ Back to docs](search_expr_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](search_expr_h_docs.md)


## K

### `KnnExpr`

```
class QueryExpr;
class KnnExpr;
class MatchTensorExpr;
```

[↑ Back to docs](search_expr_h_docs.md)

### `knn`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)


## M

### `MatchExpr`

```

class MatchExpr;
class QueryExpr;
```

[↑ Back to docs](search_expr_h_docs.md)

### `MatchSparseExpr`

```
class MatchTensorExpr;
class MatchSparseExpr;
class FusionExpr;
```

[↑ Back to docs](search_expr_h_docs.md)

### `MatchTensorExpr`

```
class KnnExpr;
class MatchTensorExpr;
class MatchSparseExpr;
```

[↑ Back to docs](search_expr_h_docs.md)

### `match_exprs_`

```
public:
    std::vector<ParsedExpr *> match_exprs_{};
    std::vector<FusionExpr *> fusion_exprs_{};
```

[↑ Back to docs](search_expr_h_docs.md)

### `method`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `minimum`

```
 * rank - [preview] (Optional, object) Defines a method for combining and ranking result sets from a combination of query,
 * sub searches, and/or knn...
```

[↑ Back to docs](search_expr_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_expr_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](search_expr_h_docs.md)


## O

### `Optional`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)

### `object`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)

### `objects`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)

### `once`

```
#pragma once

```

[↑ Back to docs](search_expr_h_docs.md)

### `override`

```

    ~SearchExpr() override;

```

[↑ Back to docs](search_expr_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](search_expr_h_docs.md)

### `ParsedExpr`

```

class SearchExpr : public ParsedExpr {
public:
```

[↑ Back to docs](search_expr_h_docs.md)

### `ParsedExprType`

```
public:
    explicit SearchExpr() : ParsedExpr(ParsedExprType::kSearch) {}

```

[↑ Back to docs](search_expr_h_docs.md)

### `parsed_expr`

```
 */
#include "parsed_expr.h"

```

[↑ Back to docs](search_expr_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](search_expr_h_docs.md)

### `preview`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `private`

```

private:
    std::vector<infinity::ParsedExpr *> *exprs_{};
```

[↑ Back to docs](search_expr_h_docs.md)

### `public`

```

class SearchExpr : public ParsedExpr {
public:
```

[↑ Back to docs](search_expr_h_docs.md)


## Q

### `Query`

```
 * knn  - (Optional, object or array of objects) Defines the kNN query to run.
 * query - (Optional, query object) Defines the search definition using...
```

[↑ Back to docs](search_expr_h_docs.md)

### `QueryExpr`

```
class MatchExpr;
class QueryExpr;
class KnnExpr;
```

[↑ Back to docs](search_expr_h_docs.md)

### `query`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)


## R

### `Refers`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)

### `Requires`

```
 * rank - [preview] (Optional, object) Defines a method for combining and ranking result sets from a combination of query,
 * sub searches, and/or knn...
```

[↑ Back to docs](search_expr_h_docs.md)

### `rank`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `ranking`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `reference`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)

### `result`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `results`

```
 * rank - [preview] (Optional, object) Defines a method for combining and ranking result sets from a combination of query,
 * sub searches, and/or knn...
```

[↑ Back to docs](search_expr_h_docs.md)

### `run`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)


## S

### `SearchExpr`

```

class SearchExpr : public ParsedExpr {
public:
```

[↑ Back to docs](search_expr_h_docs.md)

### `SetExprs`

```

    void SetExprs(std::vector<infinity::ParsedExpr *> *exprs);
    void AddExpr(infinity::ParsedExpr *expr);
```

[↑ Back to docs](search_expr_h_docs.md)

### `search`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)

### `searches`

```
 * rank - [preview] (Optional, object) Defines a method for combining and ranking result sets from a combination of query,
 * sub searches, and/or knn...
```

[↑ Back to docs](search_expr_h_docs.md)

### `sets`

```
 * query - (Optional, query object) Defines the search definition using the Query DSL.
 * rank - [preview] (Optional, object) Defines a method for com...
```

[↑ Back to docs](search_expr_h_docs.md)

### `sources`

```
 * rank - [preview] (Optional, object) Defines a method for combining and ranking result sets from a combination of query,
 * sub searches, and/or knn...
```

[↑ Back to docs](search_expr_h_docs.md)

### `specified`

```
 * rank - [preview] (Optional, object) Defines a method for combining and ranking result sets from a combination of query,
 * sub searches, and/or knn...
```

[↑ Back to docs](search_expr_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_expr_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](search_expr_h_docs.md)

### `sub`

```
 * rank - [preview] (Optional, object) Defines a method for combining and ranking result sets from a combination of query,
 * sub searches, and/or knn...
```

[↑ Back to docs](search_expr_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](search_expr_h_docs.md)

### `the`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) Defin...
```

[↑ Back to docs](search_expr_h_docs.md)


## U

### `using`

```
 * knn  - (Optional, object or array of objects) Defines the kNN query to run.
 * query - (Optional, query object) Defines the search definition using...
```

[↑ Back to docs](search_expr_h_docs.md)


## V

### `Validate`

```
    void AddExpr(infinity::ParsedExpr *expr);
    void Validate() const;

```

[↑ Back to docs](search_expr_h_docs.md)

### `vector`

```

    void SetExprs(std::vector<infinity::ParsedExpr *> *exprs);
    void AddExpr(infinity::ParsedExpr *expr);
```

[↑ Back to docs](search_expr_h_docs.md)

### `void`

```

    void SetExprs(std::vector<infinity::ParsedExpr *> *exprs);
    void AddExpr(infinity::ParsedExpr *expr);
```

[↑ Back to docs](search_expr_h_docs.md)


## W

### `www`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html
 * knn  - (Optional, object or array of objects) D...
```

[↑ Back to docs](search_expr_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
