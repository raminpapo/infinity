# Keywords Index: fusion_expr.h

**Source:** `src/parser/expr/fusion_expr.h`
**Total Keywords:** 69

---


## A

### `AND`

```
 * QUERY('name:dune')
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;de...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `AUTO`

```
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=1')
 *
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `and`

```
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;default_field=name');
 *...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `author`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
 * MATCH('author^2,na...
```

[↑ Back to docs](fusion_expr_h_docs.md)


## C

### `class`

```

class FusionExpr : public ParsedExpr {
public:
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `const`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `current`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)


## D

### `default_field`

```
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;default_field=name');
 *...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `default_operator`

```
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;default_field=name');
 *...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `duna`

```
 * QUERY('name:dune')
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;de...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `dune`

```
 * MATCH(author, 'frank')
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match...
```

[↑ Back to docs](fusion_expr_h_docs.md)


## E

### `elastic`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `elasticsearch`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `explicit`

```
public:
    explicit FusionExpr();

```

[↑ Back to docs](fusion_expr_h_docs.md)


## F

### `FusionExpr`

```

class FusionExpr : public ParsedExpr {
public:
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `frank`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
 * MATCH('author^2,na...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `functions`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `fuzziness`

```
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=1')
 *
```

[↑ Back to docs](fusion_expr_h_docs.md)


## G

### `god`

```
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;default_field=name');
 *...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `guide`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)


## H

### `html`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `https`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)


## I

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `include`

```
 */
#include "match_tensor_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](fusion_expr_h_docs.md)


## J

### `JobAfterParser`

```
    void SetOptions(const std::string &options);
    void JobAfterParser();

```

[↑ Back to docs](fusion_expr_h_docs.md)


## M

### `MATCH`

```
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
 * MATCH('author^2,na...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `MatchTensorExpr`

```
    std::shared_ptr<SearchOptions> options_;
    std::unique_ptr<MatchTensorExpr> match_tensor_expr_{nullptr};
};
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `match_tensor_expr`

```
 */
#include "match_tensor_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `match_tensor_expr_`

```
    std::shared_ptr<SearchOptions> options_;
    std::unique_ptr<MatchTensorExpr> match_tensor_expr_{nullptr};
};
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `method_`

```
public:
    std::string method_;
    std::shared_ptr<SearchOptions> options_;
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `minimum_should_match`

```
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=1')
 *
```

[↑ Back to docs](fusion_expr_h_docs.md)


## N

### `name`

```
 * MATCH(author, 'frank')
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `nullptr`

```
    std::shared_ptr<SearchOptions> options_;
    std::unique_ptr<MatchTensorExpr> match_tensor_expr_{nullptr};
};
```

[↑ Back to docs](fusion_expr_h_docs.md)


## O

### `once`

```
#pragma once

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `operator`

```
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=1')
 *
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `options`

```
#include "parsed_expr.h"
#include "search_options.h"

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `options_`

```
    std::string method_;
    std::shared_ptr<SearchOptions> options_;
    std::unique_ptr<MatchTensorExpr> match_tensor_expr_{nullptr};
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `override`

```

    ~FusionExpr() override;

```

[↑ Back to docs](fusion_expr_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `ParsedExpr`

```

class FusionExpr : public ParsedExpr {
public:
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `page_count`

```
 * QUERY('name:dune')
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;de...
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `parsed_expr`

```
#include "match_tensor_expr.h"
#include "parsed_expr.h"
#include "search_options.h"
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `public`

```

class FusionExpr : public ParsedExpr {
public:
```

[↑ Back to docs](fusion_expr_h_docs.md)


## Q

### `QUERY`

```
 *
 * QUERY('name:dune')
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
```

[↑ Back to docs](fusion_expr_h_docs.md)


## R

### `Refers`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `reference`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)


## S

### `SearchOptions`

```
    std::string method_;
    std::shared_ptr<SearchOptions> options_;
    std::unique_ptr<MatchTensorExpr> match_tensor_expr_{nullptr};
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `SetOptions`

```

    void SetOptions(const std::string &options);
    void JobAfterParser();
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `search`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `search_options`

```
#include "parsed_expr.h"
#include "search_options.h"

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `shared_ptr`

```
    std::string method_;
    std::shared_ptr<SearchOptions> options_;
    std::unique_ptr<MatchTensorExpr> match_tensor_expr_{nullptr};
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `sql`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `star`

```
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=1')
 *
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](fusion_expr_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](fusion_expr_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](fusion_expr_h_docs.md)

### `the`

```
 * MATCH('author^2,name^5', 'frank dune')
 * MATCH(name, 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=1')
 *
```

[↑ Back to docs](fusion_expr_h_docs.md)


## U

### `unique_ptr`

```
    std::shared_ptr<SearchOptions> options_;
    std::unique_ptr<MatchTensorExpr> match_tensor_expr_{nullptr};
};
```

[↑ Back to docs](fusion_expr_h_docs.md)


## V

### `void`

```

    void SetOptions(const std::string &options);
    void JobAfterParser();
```

[↑ Back to docs](fusion_expr_h_docs.md)


## W

### `www`

```
/**
 * Refers to https://www.elastic.co/guide/en/elasticsearch/reference/current/sql-functions-search.html
 * MATCH(author, 'frank')
```

[↑ Back to docs](fusion_expr_h_docs.md)


## _

### `_exists_`

```
 * QUERY('name:dune')
 * QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)')
 * QUERY('dune god', 'default_operator=and;de...
```

[↑ Back to docs](fusion_expr_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
