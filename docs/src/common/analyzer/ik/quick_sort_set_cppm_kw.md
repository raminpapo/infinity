# Keywords Index: quick_sort_set.cppm

**Source:** `src/common/analyzer/ik/quick_sort_set.cppm`
**Total Keywords:** 50

---


## A

### `AddLexeme`

```

    bool AddLexeme(Lexeme *lexeme);

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## B

### `bool`

```

    bool AddLexeme(Lexeme *lexeme);

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## C

### `Cell`

```
public:
    class Cell {
    public:
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `CompareTo`

```

        int CompareTo(Cell *other) { return lexeme_->CompareTo(*(other->lexeme_)); }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `class`

```

export class QuickSortSet {
public:
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `const`

```

    int Size() const { return size_; }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## D

### `delete`

```
            Lexeme *first = head_->lexeme_;
            delete head_;
            head_ = nullptr;
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## E

### `else`

```
            return first;
        } else if (size_ > 1) {
            Lexeme *first = head_->lexeme_;
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `export`

```

export module infinity_core:quick_sort_set;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## F

### `first`

```
        if (size_ == 1) {
            Lexeme *first = head_->lexeme_;
            delete head_;
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## G

### `GetHead`

```

    Cell *GetHead() const { return head_; }
};
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `GetLexeme`

```

        Lexeme *GetLexeme() { return lexeme_; }
    };
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `GetNext`

```

        Cell *GetNext() { return next_; }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `GetPrev`

```

        Cell *GetPrev() { return prev_; }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## H

### `head_`

```

    Cell *head_{nullptr};
    Cell *tail_{nullptr};
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## I

### `IsEmpty`

```

    bool IsEmpty() const { return size_ == 0; }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `import`

```

import :lexeme;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `include`

```

#include <stdexcept>

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `infinity`

```

export module infinity_core:quick_sort_set;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:quick_sort_set;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `int`

```

        int CompareTo(Cell *other) { return lexeme_->CompareTo(*(other->lexeme_)); }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `invalid_argument`

```
            if (lexeme == nullptr) {
                throw std::invalid_argument("lexeme must not be null");
            }
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## L

### `Lexeme`

```
        Cell *next_{nullptr};
        Lexeme *lexeme_;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `last`

```
        if (size_ == 1) {
            Lexeme *last = head_->lexeme_;
            delete head_;
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `lexeme`

```

import :lexeme;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `lexeme_`

```
        Cell *next_{nullptr};
        Lexeme *lexeme_;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `must`

```
            if (lexeme == nullptr) {
                throw std::invalid_argument("lexeme must not be null");
            }
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `next_`

```
        Cell *prev_{nullptr};
        Cell *next_{nullptr};
        Lexeme *lexeme_;
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `not`

```
            if (lexeme == nullptr) {
                throw std::invalid_argument("lexeme must not be null");
            }
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `null`

```
    public:
        Cell *prev_{nullptr};
        Cell *next_{nullptr};
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `nullptr`

```
    public:
        Cell *prev_{nullptr};
        Cell *next_{nullptr};
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## O

### `other`

```

        int CompareTo(Cell *other) { return lexeme_->CompareTo(*(other->lexeme_)); }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## P

### `PeekFirst`

```

    Lexeme *PeekFirst() {
        if (head_ != nullptr) {
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `PeekLast`

```

    Lexeme *PeekLast() {
        if (tail_ != nullptr) {
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `PollFirst`

```

    Lexeme *PollFirst() {
        if (size_ == 1) {
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `PollLast`

```

    Lexeme *PollLast() {
        if (size_ == 1) {
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `prev_`

```
    public:
        Cell *prev_{nullptr};
        Cell *next_{nullptr};
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `public`

```
export class QuickSortSet {
public:
    class Cell {
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## Q

### `QuickSortSet`

```

export class QuickSortSet {
public:
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `quick_sort_set`

```

export module infinity_core:quick_sort_set;

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## R

### `return`

```

        int CompareTo(Cell *other) { return lexeme_->CompareTo(*(other->lexeme_)); }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## S

### `Size`

```

    int Size() const { return size_; }

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `size_`

```
    Cell *tail_{nullptr};
    int size_{0};

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `std`

```

#include <stdexcept>

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `stdexcept`

```

#include <stdexcept>

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## T

### `tail_`

```
    Cell *head_{nullptr};
    Cell *tail_{nullptr};
    int size_{0};
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)

### `throw`

```
            if (lexeme == nullptr) {
                throw std::invalid_argument("lexeme must not be null");
            }
```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


## V

### `virtual`

```

    virtual ~QuickSortSet();

```

[↑ Back to docs](quick_sort_set_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
