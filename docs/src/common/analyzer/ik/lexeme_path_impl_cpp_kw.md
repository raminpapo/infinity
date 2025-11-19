# Keywords Index: lexeme_path_impl.cpp

**Source:** `src/common/analyzer/ik/lexeme_path_impl.cpp`
**Total Keywords:** 57

---


## A

### `AddCrossLexeme`

```

bool LexemePath::AddCrossLexeme(Lexeme *lexeme) {
    if (IsEmpty()) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `AddLexeme`

```
    if (IsEmpty()) {
        AddLexeme(lexeme);
        path_begin_ = lexeme->GetBegin();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `AddNotCrossLexeme`

```

bool LexemePath::AddNotCrossLexeme(Lexeme *lexeme) {
    if (IsEmpty()) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## B

### `bool`

```

bool LexemePath::AddCrossLexeme(Lexeme *lexeme) {
    if (IsEmpty()) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## C

### `Cell`

```
    int product = 1;
    Cell *c = GetHead();
    while (c != nullptr && c->GetLexeme() != nullptr) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `CheckCross`

```
        return true;
    } else if (CheckCross(lexeme)) {
        AddLexeme(lexeme);
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `CompareTo`

```

int LexemePath::CompareTo(const LexemePath &o) const {
    if (payload_length_ > o.payload_length_) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `Copy`

```

LexemePath *LexemePath::Copy() const {
    LexemePath *the_copy = new LexemePath();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `const`

```

int LexemePath::GetXWeight() const {
    int product = 1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## D

### `delete`

```
        if (!(the_copy->AddLexeme(lexeme)))
            delete lexeme;
        c = c->GetNext();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## E

### `else`

```
        return true;
    } else if (CheckCross(lexeme)) {
        AddLexeme(lexeme);
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## F

### `false`

```
    } else {
        return false;
    }
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## G

### `GetBegin`

```
        AddLexeme(lexeme);
        path_begin_ = lexeme->GetBegin();
        path_end_ = lexeme->GetBegin() + lexeme->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `GetHead`

```
    int product = 1;
    Cell *c = GetHead();
    while (c != nullptr && c->GetLexeme() != nullptr) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `GetLength`

```
        path_begin_ = lexeme->GetBegin();
        path_end_ = lexeme->GetBegin() + lexeme->GetLength();
        payload_length_ += lexeme->GetLength()...
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `GetLexeme`

```
    Cell *c = GetHead();
    while (c != nullptr && c->GetLexeme() != nullptr) {
        product *= c->GetLexeme()->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `GetNext`

```
        product *= c->GetLexeme()->GetLength();
        c = c->GetNext();
    }
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `GetPWeight`

```

int LexemePath::GetPWeight() const {
    int p_weight = 0;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `GetPathLength`

```
        } else {
            if (GetPathLength() > o.GetPathLength()) {
                return -1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `GetXWeight`

```

int LexemePath::GetXWeight() const {
    int product = 1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## H

### `head`

```
        payload_length_ += lexeme->GetLength();
        Lexeme *head = PeekFirst();
        path_begin_ = head->GetBegin();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## I

### `IsEmpty`

```
bool LexemePath::AddCrossLexeme(Lexeme *lexeme) {
    if (IsEmpty()) {
        AddLexeme(lexeme);
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `impl`

```

module infinity_core:lexeme_path.impl;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `import`

```

import :lexeme_path;
import :lexeme;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:lexeme_path.impl;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:lexeme_path.impl;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `int`

```

int LexemePath::GetXWeight() const {
    int product = 1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## L

### `Lexeme`

```

LexemePath::LexemePath() {
    path_begin_ = -1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `LexemePath`

```

LexemePath::LexemePath() {
    path_begin_ = -1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `lexeme`

```

module infinity_core:lexeme_path.impl;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `lexeme_path`

```

module infinity_core:lexeme_path.impl;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `new`

```
        payload_length_ -= tail->GetLength();
        Lexeme *new_tail = PeekLast();
        path_end_ = new_tail->GetBegin() + new_tail->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `new_tail`

```
        payload_length_ -= tail->GetLength();
        Lexeme *new_tail = PeekLast();
        path_end_ = new_tail->GetBegin() + new_tail->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `nullptr`

```
    Cell *c = GetHead();
    while (c != nullptr && c->GetLexeme() != nullptr) {
        product *= c->GetLexeme()->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## O

### `ostringstream`

```
std::string LexemePath::ToString() const {
    std::ostringstream sb;
    sb << "path_begin_  : " << path_begin_ << "\r\n";
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## P

### `PeekFirst`

```
        payload_length_ += lexeme->GetLength();
        Lexeme *head = PeekFirst();
        path_begin_ = head->GetBegin();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `PeekLast`

```
        path_begin_ = head->GetBegin();
        Lexeme *tail = PeekLast();
        path_end_ = tail->GetBegin() + tail->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `PollLast`

```
Lexeme *LexemePath::RemoveTail() {
    Lexeme *tail = PollLast();
    if (IsEmpty()) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `p_weight`

```
int LexemePath::GetPWeight() const {
    int p_weight = 0;
    int p = 0;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `path_begin_`

```
LexemePath::LexemePath() {
    path_begin_ = -1;
    path_end_ = -1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `path_end_`

```
    path_begin_ = -1;
    path_end_ = -1;
    payload_length_ = 0;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `payload_length_`

```
    path_end_ = -1;
    payload_length_ = 0;
}
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `product`

```
int LexemePath::GetXWeight() const {
    int product = 1;
    Cell *c = GetHead();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## Q

### `quick_sort_set`

```
import :lexeme;
import :quick_sort_set;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## R

### `RemoveTail`

```

Lexeme *LexemePath::RemoveTail() {
    Lexeme *tail = PollLast();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `return`

```
        payload_length_ += lexeme->GetLength();
        return true;
    } else if (CheckCross(lexeme)) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## S

### `Size`

```
    } else {
        if (Size() < o.Size()) {
            return -1;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `str`

```

std::string LexemePath::ToString() const {
    std::ostringstream sb;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `string`

```

std::string LexemePath::ToString() const {
    std::ostringstream sb;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LexemePath::ToString() const {
    std::ostringstream sb;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `tail`

```
        path_begin_ = head->GetBegin();
        Lexeme *tail = PeekLast();
        path_end_ = tail->GetBegin() + tail->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `the_copy`

```
LexemePath *LexemePath::Copy() const {
    LexemePath *the_copy = new LexemePath();
    the_copy->path_begin_ = path_begin_;
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)

### `true`

```
        payload_length_ += lexeme->GetLength();
        return true;
    } else if (CheckCross(lexeme)) {
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


## W

### `while`

```
    Cell *c = GetHead();
    while (c != nullptr && c->GetLexeme() != nullptr) {
        product *= c->GetLexeme()->GetLength();
```

[↑ Back to docs](lexeme_path_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
