# Keywords Index: lexeme_impl.cpp

**Source:** `src/common/analyzer/ik/lexeme_impl.cpp`
**Total Keywords:** 38

---


## A

### `Append`

```

bool Lexeme::Append(const Lexeme &l, int lexeme_type) {
    if (!l.lexeme_text_.empty() && GetEndPosition() == l.GetBeginPosition()) {
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## B

### `begin`

```

Lexeme::Lexeme(int offset, int begin, int length, int lexeme_type) {
    offset_ = offset;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `begin_`

```
    offset_ = offset;
    begin_ = begin;
    length_ = length;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `bool`

```

bool Lexeme::Append(const Lexeme &l, int lexeme_type) {
    if (!l.lexeme_text_.empty() && GetEndPosition() == l.GetBeginPosition()) {
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## C

### `Copy`

```

Lexeme *Lexeme::Copy() {
    Lexeme *copy = new Lexeme(offset_, begin_, length_, lexeme_type_);
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `const`

```

bool Lexeme::Append(const Lexeme &l, int lexeme_type) {
    if (!l.lexeme_text_.empty() && GetEndPosition() == l.GetBeginPosition()) {
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `copy`

```
Lexeme *Lexeme::Copy() {
    Lexeme *copy = new Lexeme(offset_, begin_, length_, lexeme_type_);
    return copy;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## E

### `else`

```
        return true;
    } else {
        return false;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `empty`

```
bool Lexeme::Append(const Lexeme &l, int lexeme_type) {
    if (!l.lexeme_text_.empty() && GetEndPosition() == l.GetBeginPosition()) {
        length_...
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## F

### `false`

```
    } else {
        return false;
    }
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## G

### `GetBeginPosition`

```
bool Lexeme::Append(const Lexeme &l, int lexeme_type) {
    if (!l.lexeme_text_.empty() && GetEndPosition() == l.GetBeginPosition()) {
        length_...
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `GetEndPosition`

```
bool Lexeme::Append(const Lexeme &l, int lexeme_type) {
    if (!l.lexeme_text_.empty() && GetEndPosition() == l.GetBeginPosition()) {
        length_...
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `GetLexemeTypeString`

```
    // strbuf << " : " << lexeme_text_ << " : \t";
    strbuf << GetLexemeTypeString();
    return strbuf.str();
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## I

### `impl`

```

module infinity_core:lexeme.impl;

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `import`

```

import :lexeme;

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:lexeme.impl;

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:lexeme.impl;

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `int`

```

Lexeme::Lexeme(int offset, int begin, int length, int lexeme_type) {
    offset_ = offset;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## L

### `Lexeme`

```

Lexeme::Lexeme(int offset, int begin, int length, int lexeme_type) {
    offset_ = offset;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `length`

```

Lexeme::Lexeme(int offset, int begin, int length, int lexeme_type) {
    offset_ = offset;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `length_`

```
    begin_ = begin;
    length_ = length;
    lexeme_type_ = lexeme_type;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `lexeme`

```

module infinity_core:lexeme.impl;

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `lexeme_text_`

```
bool Lexeme::Append(const Lexeme &l, int lexeme_type) {
    if (!l.lexeme_text_.empty() && GetEndPosition() == l.GetBeginPosition()) {
        length_...
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `lexeme_type`

```

Lexeme::Lexeme(int offset, int begin, int length, int lexeme_type) {
    offset_ = offset;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `lexeme_type_`

```
    length_ = length;
    lexeme_type_ = lexeme_type;
}
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `new`

```
Lexeme *Lexeme::Copy() {
    Lexeme *copy = new Lexeme(offset_, begin_, length_, lexeme_type_);
    return copy;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## O

### `offset`

```

Lexeme::Lexeme(int offset, int begin, int length, int lexeme_type) {
    offset_ = offset;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `offset_`

```
Lexeme::Lexeme(int offset, int begin, int length, int lexeme_type) {
    offset_ = offset;
    begin_ = begin;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `ostringstream`

```
std::string Lexeme::ToString() const {
    std::ostringstream strbuf;
    strbuf << GetBeginPosition() << "-" << GetEndPosition();
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## R

### `return`

```
    Lexeme *copy = new Lexeme(offset_, begin_, length_, lexeme_type_);
    return copy;
}
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## S

### `std`

```

import std;

```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `str`

```

std::string Lexeme::ToString() const {
    std::ostringstream strbuf;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `strbuf`

```
std::string Lexeme::ToString() const {
    std::ostringstream strbuf;
    strbuf << GetBeginPosition() << "-" << GetEndPosition();
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `string`

```

std::string Lexeme::ToString() const {
    std::ostringstream strbuf;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


## T

### `ToString`

```

std::string Lexeme::ToString() const {
    std::ostringstream strbuf;
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)

### `true`

```
        lexeme_type_ = lexeme_type;
        return true;
    } else {
```

[↑ Back to docs](lexeme_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
