# Keywords Index: arbitrator_impl.cpp

**Source:** `src/common/analyzer/ik/arbitrator_impl.cpp`
**Total Keywords:** 79

---


## A

### `AddCrossLexeme`

```
    while (org_lexeme != nullptr) {
        if (!cross_path->AddCrossLexeme(org_lexeme)) {
            if (cross_path->Size() == 1 || !use_smart) {
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `AddLexemePath`

```
            if (cross_path->Size() == 1 || !use_smart) {
                context->AddLexemePath(cross_path.release());
            } else {
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `AddNotCrossLexeme`

```
        Lexeme *lexeme = c->GetLexeme()->Copy();
        if (!option->AddNotCrossLexeme(lexeme)) {
            delete lexeme;
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `AnalyzeContext`

```

void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `analyze_context`

```
import :arbitrator;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `arbitrator`

```
module infinity_core:arbitrator.impl;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## B

### `BackPath`

```
        lexeme_stack.pop();
        BackPath(c->GetLexeme(), option.get());
        ForwardPath(c, option.get());
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `begin`

```
    }
    std::unique_ptr<LexemePath> ret = std::move(path_options.extract(path_options.begin()).value());
    return ret.release();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `bool`

```

void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## C

### `Cell`

```
            } else {
                QuickSortSet::Cell *head_cell = cross_path->GetHead();
                LexemePath *judge_result = Judge(head_cell...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `CheckCross`

```
void IKArbitrator::BackPath(Lexeme *l, LexemePath *option) {
    while (option->CheckCross(l)) {
        Lexeme *lexeme = option->RemoveTail();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `CompareLexemePath`

```

struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Co...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `CompareTo`

```
struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Com...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `Copy`

```

    path_options.insert(std::unique_ptr<LexemePath>(option->Copy()));

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `conflict_stack`

```
std::stack<QuickSortSet::Cell *> IKArbitrator::ForwardPath(QuickSortSet::Cell *lexeme_cell, LexemePath *option) {
    std::stack<QuickSortSet::Cell *>...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `const`

```
struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Com...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `context`

```
import :arbitrator;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `cross_path`

```

    std::unique_ptr<LexemePath> cross_path = std::make_unique<LexemePath>();
    while (org_lexeme != nullptr) {
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## D

### `delete`

```
        if (!option->AddNotCrossLexeme(lexeme)) {
            delete lexeme;
            conflict_stack.push(c);
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## E

### `else`

```
                context->AddLexemePath(cross_path.release());
            } else {
                QuickSortSet::Cell *head_cell = cross_path->GetHead...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `empty`

```
    QuickSortSet::Cell *c = nullptr;
    while (!lexeme_stack.empty()) {
        c = lexeme_stack.top();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `extract`

```
    }
    std::unique_ptr<LexemePath> ret = std::move(path_options.extract(path_options.begin()).value());
    return ret.release();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## F

### `ForwardPath`

```

    std::stack<QuickSortSet::Cell *> lexeme_stack = ForwardPath(lexeme_cell, option.get());

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `fulltext_length`

```

LexemePath *IKArbitrator::Judge(QuickSortSet::Cell *lexeme_cell, int fulltext_length) {
    std::set<std::unique_ptr<LexemePath>, CompareLexemePath> ...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## G

### `GetHead`

```
            } else {
                QuickSortSet::Cell *head_cell = cross_path->GetHead();
                LexemePath *judge_result = Judge(head_cell...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `GetLexeme`

```
        lexeme_stack.pop();
        BackPath(c->GetLexeme(), option.get());
        ForwardPath(c, option.get());
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `GetNext`

```
        }
        c = c->GetNext();
    }
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `GetOrgLexemes`

```
void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
    Lexeme *org_lexeme...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `GetPathLength`

```
                QuickSortSet::Cell *head_cell = cross_path->GetHead();
                LexemePath *judge_result = Judge(head_cell, cross_path->GetPath...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `get`

```

    std::stack<QuickSortSet::Cell *> lexeme_stack = ForwardPath(lexeme_cell, option.get());

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## H

### `head_cell`

```
            } else {
                QuickSortSet::Cell *head_cell = cross_path->GetHead();
                LexemePath *judge_result = Judge(head_cell...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## I

### `IKArbitrator`

```

void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `impl`

```
module infinity_core:arbitrator.impl;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `import`

```

import :arbitrator;
import :analyze_context;
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:arbitrator.impl;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:arbitrator.impl;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `insert`

```

    path_options.insert(std::unique_ptr<LexemePath>(option->Copy()));

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `int`

```

LexemePath *IKArbitrator::Judge(QuickSortSet::Cell *lexeme_cell, int fulltext_length) {
    std::set<std::unique_ptr<LexemePath>, CompareLexemePath> ...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## J

### `Judge`

```
                QuickSortSet::Cell *head_cell = cross_path->GetHead();
                LexemePath *judge_result = Judge(head_cell, cross_path->GetPath...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `judge_result`

```
                QuickSortSet::Cell *head_cell = cross_path->GetHead();
                LexemePath *judge_result = Judge(head_cell, cross_path->GetPath...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## L

### `Lexeme`

```
void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
    Lexeme *org_lexeme...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `LexemePath`

```

    std::unique_ptr<LexemePath> cross_path = std::make_unique<LexemePath>();
    while (org_lexeme != nullptr) {
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `lexeme`

```
import :analyze_context;
import :lexeme;
import :lexeme_path;
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `lexeme_cell`

```

LexemePath *IKArbitrator::Judge(QuickSortSet::Cell *lexeme_cell, int fulltext_length) {
    std::set<std::unique_ptr<LexemePath>, CompareLexemePath> ...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `lexeme_path`

```
import :lexeme;
import :lexeme_path;
import :quick_sort_set;
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `lexeme_stack`

```

    std::stack<QuickSortSet::Cell *> lexeme_stack = ForwardPath(lexeme_cell, option.get());

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `lhs`

```
struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Com...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## M

### `make_unique`

```

    std::unique_ptr<LexemePath> cross_path = std::make_unique<LexemePath>();
    while (org_lexeme != nullptr) {
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `module`

```
module infinity_core:arbitrator.impl;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `move`

```
    }
    std::unique_ptr<LexemePath> ret = std::move(path_options.extract(path_options.begin()).value());
    return ret.release();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `nullptr`

```
    std::unique_ptr<LexemePath> cross_path = std::make_unique<LexemePath>();
    while (org_lexeme != nullptr) {
        if (!cross_path->AddCrossLexe...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## O

### `operator`

```
struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Com...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `option`

```
LexemePath *IKArbitrator::Judge(QuickSortSet::Cell *lexeme_cell, int fulltext_length) {
    std::set<std::unique_ptr<LexemePath>, CompareLexemePath> p...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `org_lexeme`

```
void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
    Lexeme *org_lexeme...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `org_lexemes`

```
void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
    Lexeme *org_lexeme...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## P

### `PollFirst`

```
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
    Lexeme *org_lexeme = org_lexemes->PollFirst();

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `Process`

```

void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `path_options`

```
LexemePath *IKArbitrator::Judge(QuickSortSet::Cell *lexeme_cell, int fulltext_length) {
    std::set<std::unique_ptr<LexemePath>, CompareLexemePath> p...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `pop`

```
        c = lexeme_stack.top();
        lexeme_stack.pop();
        BackPath(c->GetLexeme(), option.get());
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `push`

```
            delete lexeme;
            conflict_stack.push(c);
        }
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## Q

### `QuickSortSet`

```
void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
    Lexeme *org_lexeme...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `quick_sort_set`

```
import :lexeme_path;
import :quick_sort_set;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## R

### `RemoveTail`

```
    while (option->CheckCross(l)) {
        Lexeme *lexeme = option->RemoveTail();
        delete lexeme;
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `release`

```
            if (cross_path->Size() == 1 || !use_smart) {
                context->AddLexemePath(cross_path.release());
            } else {
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `ret`

```
struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Com...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `return`

```
struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Com...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `rhs`

```
struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Com...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## S

### `Size`

```
        if (!cross_path->AddCrossLexeme(org_lexeme)) {
            if (cross_path->Size() == 1 || !use_smart) {
                context->AddLexemePath...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `set`

```
import :lexeme_path;
import :quick_sort_set;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `stack`

```

    std::stack<QuickSortSet::Cell *> lexeme_stack = ForwardPath(lexeme_cell, option.get());

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `struct`

```

struct CompareLexemePath {
    bool operator()(const std::unique_ptr<LexemePath> &lhs, const std::unique_ptr<LexemePath> &rhs) const { return lhs->Co...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## T

### `top`

```
    while (!lexeme_stack.empty()) {
        c = lexeme_stack.top();
        lexeme_stack.pop();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## U

### `unique_ptr`

```

    std::unique_ptr<LexemePath> cross_path = std::make_unique<LexemePath>();
    while (org_lexeme != nullptr) {
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `use_smart`

```

void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## V

### `value`

```
    }
    std::unique_ptr<LexemePath> ret = std::move(path_options.extract(path_options.begin()).value());
    return ret.release();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)

### `void`

```

void IKArbitrator::Process(AnalyzeContext *context, bool use_smart) {
    QuickSortSet *org_lexemes = context->GetOrgLexemes();
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


## W

### `while`

```
    std::unique_ptr<LexemePath> cross_path = std::make_unique<LexemePath>();
    while (org_lexeme != nullptr) {
        if (!cross_path->AddCrossLexe...
```

[↑ Back to docs](arbitrator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
