# Keywords Index: search_expr.cpp

**Source:** `src/parser/expr/search_expr.cpp`
**Total Keywords:** 80

---


## A

### `AddExpr`

```
    for (ParsedExpr *expr : *exprs) {
        AddExpr(expr);
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `alias_`

```
std::string SearchExpr::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `are`

```
        if (fusion_exprs_.empty()) {
            ParserError("Need FUSION expr since there are multiple MATCH VECTOR / MATCH TENSOR / MATCH TEXT / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `auto`

```
    if (exprs_ != nullptr) {
        for (auto &expr : *exprs_) {
            delete expr;
```

[↑ Back to docs](search_expr_cpp_docs.md)


## B

### `bool`

```
    oss << "SEARCH ";
    bool is_first = true;
    for (auto &expr : match_exprs_) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `break`

```
            match_exprs_.push_back(expr);
            break;
        case ParsedExprType::kFusion:
```

[↑ Back to docs](search_expr_cpp_docs.md)


## C

### `case`

```
    switch (expr->type_) {
        case ParsedExprType::kKnn:
        case ParsedExprType::kMatch:
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `const`

```

std::string SearchExpr::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](search_expr_cpp_docs.md)


## D

### `default`

```
            break;
        default:
            ParserError("Invalid expr type for SEARCH");
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `delete`

```
        for (auto &expr : *exprs_) {
            delete expr;
            expr = nullptr;
```

[↑ Back to docs](search_expr_cpp_docs.md)


## E

### `else`

```
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MATCH TEXT / MATCH SPARSE expression");
    } else if (num_sub_expr >= 2) {
     ...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `empty`

```
std::string SearchExpr::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](search_expr_cpp_docs.md)

### `expr`

```
#include "search_expr.h"
#include "fusion_expr.h"
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `expression`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `expressions`

```
        if (fusion_exprs_.empty()) {
            ParserError("Need FUSION expr since there are multiple MATCH VECTOR / MATCH TENSOR / MATCH TEXT / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `exprs`

```
SearchExpr::~SearchExpr() {
    if (exprs_ != nullptr) {
        for (auto &expr : *exprs_) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `exprs_`

```
SearchExpr::~SearchExpr() {
    if (exprs_ != nullptr) {
        for (auto &expr : *exprs_) {
```

[↑ Back to docs](search_expr_cpp_docs.md)


## F

### `FUSION`

```
        if (fusion_exprs_.empty()) {
            ParserError("Need FUSION expr since there are multiple MATCH VECTOR / MATCH TENSOR / MATCH TEXT / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `FusionExpr`

```
        case ParsedExprType::kFusion:
            fusion_exprs_.push_back(static_cast<FusionExpr *>(expr));
            break;
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `false`

```
        oss << expr->ToString();
        is_first = false;
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `for`

```
    if (exprs_ != nullptr) {
        for (auto &expr : *exprs_) {
            delete expr;
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `fusion_expr`

```
#include "search_expr.h"
#include "fusion_expr.h"
#include "knn_expr.h"
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `fusion_exprs_`

```
    }
    for (auto &expr : fusion_exprs_) {
        if (!is_first)
```

[↑ Back to docs](search_expr_cpp_docs.md)


## I

### `Invalid`

```
        default:
            ParserError("Invalid expr type for SEARCH");
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `include`

```
#include "search_expr.h"
#include "fusion_expr.h"
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](search_expr_cpp_docs.md)

### `is_first`

```
    oss << "SEARCH ";
    bool is_first = true;
    for (auto &expr : match_exprs_) {
```

[↑ Back to docs](search_expr_cpp_docs.md)


## K

### `knn_expr`

```
#include "fusion_expr.h"
#include "knn_expr.h"
#include "match_sparse_expr.h"
```

[↑ Back to docs](search_expr_cpp_docs.md)


## L

### `least`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)


## M

### `MATCH`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `match_exprs_`

```
    bool is_first = true;
    for (auto &expr : match_exprs_) {
        if (!is_first)
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `match_sparse_expr`

```
#include "knn_expr.h"
#include "match_sparse_expr.h"

```

[↑ Back to docs](search_expr_cpp_docs.md)

### `member`

```
    if (exprs_ != nullptr) {
        ParserError("SearchExpr::SetExprs member exprs_ is not nullptr");
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `multiple`

```
        if (fusion_exprs_.empty()) {
            ParserError("Need FUSION expr since there are multiple MATCH VECTOR / MATCH TENSOR / MATCH TEXT / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)


## N

### `Need`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_expr_cpp_docs.md)

### `not`

```
    if (exprs_ != nullptr) {
        ParserError("SearchExpr::SetExprs member exprs_ is not nullptr");
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `nullptr`

```
SearchExpr::~SearchExpr() {
    if (exprs_ != nullptr) {
        for (auto &expr : *exprs_) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `num_sub_expr`

```
void SearchExpr::Validate() const {
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least o...
```

[↑ Back to docs](search_expr_cpp_docs.md)


## O

### `one`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `oss`

```
    }
    std::ostringstream oss;
    oss << "SEARCH ";
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `ostringstream`

```
    }
    std::ostringstream oss;
    oss << "SEARCH ";
```

[↑ Back to docs](search_expr_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `ParsedExpr`

```

void SearchExpr::SetExprs(std::vector<infinity::ParsedExpr *> *exprs) {
    if (exprs == nullptr) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `ParsedExprType`

```
    switch (expr->type_) {
        case ParsedExprType::kKnn:
        case ParsedExprType::kMatch:
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `ParserError`

```
    if (exprs == nullptr) {
        ParserError("SearchExpr::SetExprs parameter is nullptr");
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `parameter`

```
    if (exprs == nullptr) {
        ParserError("SearchExpr::SetExprs parameter is nullptr");
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `push_back`

```
        case ParsedExprType::kMatchSparse:
            match_exprs_.push_back(expr);
            break;
```

[↑ Back to docs](search_expr_cpp_docs.md)


## R

### `return`

```
    if (!alias_.empty()) {
        return alias_;
    }
```

[↑ Back to docs](search_expr_cpp_docs.md)


## S

### `SEARCH`

```
    std::ostringstream oss;
    oss << "SEARCH ";
    bool is_first = true;
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `SPARSE`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `SearchExpr`

```

SearchExpr::~SearchExpr() {
    if (exprs_ != nullptr) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `SetExprs`

```

void SearchExpr::SetExprs(std::vector<infinity::ParsedExpr *> *exprs) {
    if (exprs == nullptr) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `search_expr`

```
#include "search_expr.h"
#include "fusion_expr.h"
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `since`

```
        if (fusion_exprs_.empty()) {
            ParserError("Need FUSION expr since there are multiple MATCH VECTOR / MATCH TENSOR / MATCH TEXT / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `size`

```
void SearchExpr::Validate() const {
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least o...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `size_t`

```
void SearchExpr::Validate() const {
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least o...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `static_cast`

```
        case ParsedExprType::kFusion:
            fusion_exprs_.push_back(static_cast<FusionExpr *>(expr));
            break;
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `str`

```

std::string SearchExpr::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `string`

```

std::string SearchExpr::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `switch`

```
void SearchExpr::AddExpr(infinity::ParsedExpr *expr) {
    switch (expr->type_) {
        case ParsedExprType::kKnn:
```

[↑ Back to docs](search_expr_cpp_docs.md)


## T

### `TENSOR`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `TEXT`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `ToString`

```

std::string SearchExpr::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `there`

```
        if (fusion_exprs_.empty()) {
            ParserError("Need FUSION expr since there are multiple MATCH VECTOR / MATCH TENSOR / MATCH TEXT / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `true`

```
    oss << "SEARCH ";
    bool is_first = true;
    for (auto &expr : match_exprs_) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `type`

```
void SearchExpr::AddExpr(infinity::ParsedExpr *expr) {
    switch (expr->type_) {
        case ParsedExprType::kKnn:
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `type_`

```
void SearchExpr::AddExpr(infinity::ParsedExpr *expr) {
    switch (expr->type_) {
        case ParsedExprType::kKnn:
```

[↑ Back to docs](search_expr_cpp_docs.md)


## V

### `VECTOR`

```
    if (const size_t num_sub_expr = match_exprs_.size(); num_sub_expr <= 0) {
        ParserError("Need at least one MATCH VECTOR / MATCH TENSOR / MAT...
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `Validate`

```
    }
    Validate();
}
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `vector`

```

void SearchExpr::SetExprs(std::vector<infinity::ParsedExpr *> *exprs) {
    if (exprs == nullptr) {
```

[↑ Back to docs](search_expr_cpp_docs.md)

### `void`

```

void SearchExpr::SetExprs(std::vector<infinity::ParsedExpr *> *exprs) {
    if (exprs == nullptr) {
```

[↑ Back to docs](search_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
