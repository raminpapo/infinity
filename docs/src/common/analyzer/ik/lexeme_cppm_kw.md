# Keywords Index: lexeme.cppm

**Source:** `src/common/analyzer/ik/lexeme.cppm`
**Total Keywords:** 77

---


## A

### `ARABIC`

```
    static constexpr int TYPE_ENGLISH = 1;
    static constexpr int TYPE_ARABIC = 2;
    static constexpr int TYPE_LETTER = 3;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `Append`

```

    bool Append(const Lexeme &l, int lexeme_type);

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `abs_begin`

```
    int Hash() const {
        int abs_begin = GetBeginPosition();
        int abs_end = GetEndPosition();
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `abs_end`

```
        int abs_begin = GetBeginPosition();
        int abs_end = GetEndPosition();
        return (abs_begin * 37) + (abs_end * 31) + ((abs_begin * a...
```

[↑ Back to docs](lexeme_cppm_docs.md)


## B

### `begin`

```

    int begin_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `begin_`

```

    int begin_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `bool`

```

    bool Equals(const Lexeme &other) const { return offset_ == other.offset_ && begin_ == other.begin_ && length_ == other.length_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)


## C

### `CN_CHAR`

```
            case TYPE_CNCHAR:
                return "CN_CHAR";
            case TYPE_OTHER_CJK:
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `CN_WORD`

```
            case TYPE_CNWORD:
                return "CN_WORD";
            case TYPE_CNCHAR:
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `COUNT`

```
    static constexpr int TYPE_CNUM = 16;
    static constexpr int TYPE_COUNT = 32;
    static constexpr int TYPE_CQUAN = 48;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `CompareTo`

```

    int CompareTo(const Lexeme &other) const {
        if (begin_ < other.begin_) {
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `Copy`

```

    Lexeme *Copy();

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `case`

```
        switch (lexeme_type_) {
            case TYPE_ENGLISH:
                return "ENGLISH";
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `class`

```
namespace infinity {
export class Lexeme {
public:
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `const`

```
public:
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `constexpr`

```
public:
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
```

[↑ Back to docs](lexeme_cppm_docs.md)


## D

### `default`

```
                return "TYPE_CQUAN";
            default:
                return "UNKNOWN";
```

[↑ Back to docs](lexeme_cppm_docs.md)


## E

### `ENGLISH`

```
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
    static constexpr int TYPE_ARABIC = 2;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `Equals`

```

    bool Equals(const Lexeme &other) const { return offset_ == other.offset_ && begin_ == other.begin_ && length_ == other.length_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `else`

```
            return -1;
        } else if (begin_ == other.begin_) {
            if (length_ > other.length_) {
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `empty`

```
    void SetLexemeText(const std::wstring &lexeme_text) {
        if (lexeme_text.empty()) {
            lexeme_text_ = L"";
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `export`

```
export module infinity_core:lexeme;

```

[↑ Back to docs](lexeme_cppm_docs.md)


## G

### `GetBegin`

```
    int Hash() const {
        int abs_begin = GetBeginPosition();
        int abs_end = GetEndPosition();
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `GetBeginPosition`

```
    int Hash() const {
        int abs_begin = GetBeginPosition();
        int abs_end = GetEndPosition();
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `GetEndPosition`

```
        int abs_begin = GetBeginPosition();
        int abs_end = GetEndPosition();
        return (abs_begin * 37) + (abs_end * 31) + ((abs_begin * a...
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `GetLength`

```

    int GetLength() const { return length_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `GetLexemeText`

```

    std::wstring GetLexemeText() const { return lexeme_text_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `GetLexemeType`

```

    int GetLexemeType() const { return lexeme_type_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `GetLexemeTypeString`

```

    std::string GetLexemeTypeString() const {
        switch (lexeme_type_) {
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `GetOffset`

```

    int GetOffset() const { return offset_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)


## H

### `Hash`

```

    int Hash() const {
        int abs_begin = GetBeginPosition();
```

[↑ Back to docs](lexeme_cppm_docs.md)


## I

### `import`

```

import std;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `infinity`

```
export module infinity_core:lexeme;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:lexeme;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `int`

```
public:
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `invalid_argument`

```
        if (length < 0) {
            throw std::invalid_argument("length_ < 0");
        }
```

[↑ Back to docs](lexeme_cppm_docs.md)


## L

### `LETTER`

```
    static constexpr int TYPE_ARABIC = 2;
    static constexpr int TYPE_LETTER = 3;
    static constexpr int TYPE_CNWORD = 4;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `Lexeme`

```
namespace infinity {
export class Lexeme {
public:
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `length`

```

    int length_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `length_`

```

    int length_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `lexeme`

```
export module infinity_core:lexeme;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `lexeme_text`

```

    std::wstring lexeme_text_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `lexeme_text_`

```

    std::wstring lexeme_text_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `lexeme_type`

```

    int lexeme_type_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `lexeme_type_`

```

    int lexeme_type_;

```

[↑ Back to docs](lexeme_cppm_docs.md)


## M

### `module`

```
export module infinity_core:lexeme;

```

[↑ Back to docs](lexeme_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class Lexeme {
```

[↑ Back to docs](lexeme_cppm_docs.md)


## O

### `OTHER_CJK`

```
    static constexpr int TYPE_CNCHAR = 64;
    static constexpr int TYPE_OTHER_CJK = 8;
    static constexpr int TYPE_CNUM = 16;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `offset`

```

    int offset_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `offset_`

```

    int offset_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `other`

```

    bool Equals(const Lexeme &other) const { return offset_ == other.offset_ && begin_ == other.begin_ && length_ == other.length_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)


## P

### `public`

```
export class Lexeme {
public:
    static constexpr int TYPE_UNKNOWN = 0;
```

[↑ Back to docs](lexeme_cppm_docs.md)


## R

### `return`

```

    bool Equals(const Lexeme &other) const { return offset_ == other.offset_ && begin_ == other.begin_ && length_ == other.length_; }

```

[↑ Back to docs](lexeme_cppm_docs.md)


## S

### `SetBegin`

```

    void SetBegin(int begin) { begin_ = begin; }

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `SetLength`

```

    void SetLength(int length) {
        if (length < 0) {
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `SetLexemeText`

```

    void SetLexemeText(const std::wstring &lexeme_text) {
        if (lexeme_text.empty()) {
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `SetLexemeType`

```

    void SetLexemeType(int lexeme_type) { lexeme_type_ = lexeme_type; }

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `SetOffset`

```

    void SetOffset(int offset) { offset_ = offset; }

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `static`

```
public:
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `string`

```

    std::wstring lexeme_text_;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `switch`

```
    std::string GetLexemeTypeString() const {
        switch (lexeme_type_) {
            case TYPE_ENGLISH:
```

[↑ Back to docs](lexeme_cppm_docs.md)


## T

### `TYPE_ARABIC`

```
    static constexpr int TYPE_ENGLISH = 1;
    static constexpr int TYPE_ARABIC = 2;
    static constexpr int TYPE_LETTER = 3;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_CNCHAR`

```
    static constexpr int TYPE_CNWORD = 4;
    static constexpr int TYPE_CNCHAR = 64;
    static constexpr int TYPE_OTHER_CJK = 8;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_CNUM`

```
    static constexpr int TYPE_OTHER_CJK = 8;
    static constexpr int TYPE_CNUM = 16;
    static constexpr int TYPE_COUNT = 32;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_CNWORD`

```
    static constexpr int TYPE_LETTER = 3;
    static constexpr int TYPE_CNWORD = 4;
    static constexpr int TYPE_CNCHAR = 64;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_COUNT`

```
    static constexpr int TYPE_CNUM = 16;
    static constexpr int TYPE_COUNT = 32;
    static constexpr int TYPE_CQUAN = 48;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_CQUAN`

```
    static constexpr int TYPE_COUNT = 32;
    static constexpr int TYPE_CQUAN = 48;

```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_ENGLISH`

```
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
    static constexpr int TYPE_ARABIC = 2;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_LETTER`

```
    static constexpr int TYPE_ARABIC = 2;
    static constexpr int TYPE_LETTER = 3;
    static constexpr int TYPE_CNWORD = 4;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_OTHER_CJK`

```
    static constexpr int TYPE_CNCHAR = 64;
    static constexpr int TYPE_OTHER_CJK = 8;
    static constexpr int TYPE_CNUM = 16;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `TYPE_UNKNOWN`

```
public:
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `ToString`

```

    std::string ToString() const;
};
```

[↑ Back to docs](lexeme_cppm_docs.md)

### `throw`

```
        if (length < 0) {
            throw std::invalid_argument("length_ < 0");
        }
```

[↑ Back to docs](lexeme_cppm_docs.md)


## U

### `UNKNOWN`

```
public:
    static constexpr int TYPE_UNKNOWN = 0;
    static constexpr int TYPE_ENGLISH = 1;
```

[↑ Back to docs](lexeme_cppm_docs.md)


## V

### `void`

```

    void SetOffset(int offset) { offset_ = offset; }

```

[↑ Back to docs](lexeme_cppm_docs.md)


## W

### `wstring`

```

    std::wstring lexeme_text_;

```

[↑ Back to docs](lexeme_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
