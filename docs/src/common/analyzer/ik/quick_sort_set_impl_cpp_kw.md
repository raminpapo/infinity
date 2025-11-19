# Keywords Index: quick_sort_set_impl.cpp

**Source:** `src/common/analyzer/ik/quick_sort_set_impl.cpp`
**Total Keywords:** 36

---


## A

### `AddLexeme`

```

bool QuickSortSet::AddLexeme(Lexeme *lexeme) {
    std::unique_ptr<Cell> new_cell = std::make_unique<Cell>(lexeme);
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## B

### `bool`

```

bool QuickSortSet::AddLexeme(Lexeme *lexeme) {
    std::unique_ptr<Cell> new_cell = std::make_unique<Cell>(lexeme);
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## C

### `Cell`

```
bool QuickSortSet::AddLexeme(Lexeme *lexeme) {
    std::unique_ptr<Cell> new_cell = std::make_unique<Cell>(lexeme);
    if (size_ == 0) {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `CompareTo`

```
    } else {
        if (tail_->CompareTo(new_cell.get()) == 0) {
            return false;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `cell_ptr`

```
    if (size_ == 0) {
        Cell *cell_ptr = new_cell.release();
        head_ = cell_ptr;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## D

### `delete`

```
        Lexeme *tail = PollLast();
        delete tail;
    }
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## E

### `else`

```
        return true;
    } else {
        if (tail_->CompareTo(new_cell.get()) == 0) {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## F

### `false`

```
        if (tail_->CompareTo(new_cell.get()) == 0) {
            return false;
        } else if (tail_->CompareTo(new_cell.get()) < 0) {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## G

### `get`

```
    } else {
        if (tail_->CompareTo(new_cell.get()) == 0) {
            return false;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## H

### `head_`

```
        Cell *cell_ptr = new_cell.release();
        head_ = cell_ptr;
        tail_ = cell_ptr;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:quick_sort_set.impl;

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `import`

```

import :lexeme;
import :quick_sort_set;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `index`

```
        } else {
            Cell *index = tail_;
            while (index != nullptr && index->CompareTo(new_cell.get()) > 0) {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:quick_sort_set.impl;

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:quick_sort_set.impl;

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## L

### `Lexeme`

```
    while (size_ > 0) {
        Lexeme *tail = PollLast();
        delete tail;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `lexeme`

```

import :lexeme;
import :quick_sort_set;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## M

### `make_unique`

```
bool QuickSortSet::AddLexeme(Lexeme *lexeme) {
    std::unique_ptr<Cell> new_cell = std::make_unique<Cell>(lexeme);
    if (size_ == 0) {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `module`

```
module infinity_core:quick_sort_set.impl;

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `new_cell`

```
bool QuickSortSet::AddLexeme(Lexeme *lexeme) {
    std::unique_ptr<Cell> new_cell = std::make_unique<Cell>(lexeme);
    if (size_ == 0) {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `next_`

```
            Cell *cell_ptr = new_cell.release();
            tail_->next_ = cell_ptr;
            cell_ptr->prev_ = tail_;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `nullptr`

```
            Cell *index = tail_;
            while (index != nullptr && index->CompareTo(new_cell.get()) > 0) {
                index = index->prev_;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## P

### `PollLast`

```
    while (size_ > 0) {
        Lexeme *tail = PollLast();
        delete tail;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `prev_`

```
            tail_->next_ = cell_ptr;
            cell_ptr->prev_ = tail_;
            tail_ = cell_ptr;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## Q

### `QuickSortSet`

```

QuickSortSet::QuickSortSet() {}

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `quick_sort_set`

```
module infinity_core:quick_sort_set.impl;

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## R

### `release`

```
    if (size_ == 0) {
        Cell *cell_ptr = new_cell.release();
        head_ = cell_ptr;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `return`

```
        size_++;
        return true;
    } else {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## S

### `size_`

```
QuickSortSet::~QuickSortSet() {
    while (size_ > 0) {
        Lexeme *tail = PollLast();
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## T

### `tail`

```
    while (size_ > 0) {
        Lexeme *tail = PollLast();
        delete tail;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `tail_`

```
        head_ = cell_ptr;
        tail_ = cell_ptr;
        size_++;
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)

### `true`

```
        size_++;
        return true;
    } else {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## U

### `unique_ptr`

```
bool QuickSortSet::AddLexeme(Lexeme *lexeme) {
    std::unique_ptr<Cell> new_cell = std::make_unique<Cell>(lexeme);
    if (size_ == 0) {
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


## W

### `while`

```
QuickSortSet::~QuickSortSet() {
    while (size_ > 0) {
        Lexeme *tail = PollLast();
```

[↑ Back to docs](quick_sort_set_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
