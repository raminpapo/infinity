# Keywords Index: PreFilter.hpp

**Source:** `third_party/cppjieba/include/cppjieba/PreFilter.hpp`
**Total Keywords:** 47

---


## B

### `begin`

```
  struct Range {
    RuneStrArray::const_iterator begin;
    RuneStrArray::const_iterator end;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `bool`

```
  }
  bool HasNext() const {
    return cursor_ != sentence_.end();
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## C

### `CPPJIEBA_PRE_FILTER_H`

```
#ifndef CPPJIEBA_PRE_FILTER_H
#define CPPJIEBA_PRE_FILTER_H
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `class`

```

class PreFilter {
 public:
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `const`

```
  struct Range {
    RuneStrArray::const_iterator begin;
    RuneStrArray::const_iterator end;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `const_iterator`

```
  struct Range {
    RuneStrArray::const_iterator begin;
    RuneStrArray::const_iterator end;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `cursor_`

```
    }
    cursor_ = sentence_.begin();
  }
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## D

### `DecodeRunesInString`

```
    : symbols_(symbols) {
    if (!DecodeRunesInString(sentence, sentence_)) {
      XLOG(ERROR) << "decode failed. "; 
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `decode`

```
    if (!DecodeRunesInString(sentence, sentence_)) {
      XLOG(ERROR) << "decode failed. "; 
    }
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_PRE_FILTER_H
#define CPPJIEBA_PRE_FILTER_H

```

[↑ Back to docs](PreFilter_hpp_docs.md)


## E

### `ERROR`

```
    if (!DecodeRunesInString(sentence, sentence_)) {
      XLOG(ERROR) << "decode failed. "; 
    }
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `end`

```
    RuneStrArray::const_iterator begin;
    RuneStrArray::const_iterator end;
  }; // struct Range
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `endif`

```

#endif // CPPJIEBA_PRE_FILTER_H

```

[↑ Back to docs](PreFilter_hpp_docs.md)


## F

### `failed`

```
    if (!DecodeRunesInString(sentence, sentence_)) {
      XLOG(ERROR) << "decode failed. "; 
    }
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## H

### `HasNext`

```
  }
  bool HasNext() const {
    return cursor_ != sentence_.end();
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `hpp`

```

#include "Trie.hpp"
#include "limonp/Logging.hpp"
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## I

### `IsIn`

```
  Range Next() {
    while (IsIn(symbols_, cursor_->rune) && cursor_ != sentence_.end()) {
      cursor_++;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_PRE_FILTER_H
#define CPPJIEBA_PRE_FILTER_H
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `include`

```

#include "Trie.hpp"
#include "limonp/Logging.hpp"
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `instead`

```
 public:
  //TODO use WordRange instead of Range
  struct Range {
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## L

### `Logging`

```
#include "Trie.hpp"
#include "limonp/Logging.hpp"

```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `limonp`

```
#include "Trie.hpp"
#include "limonp/Logging.hpp"

```

[↑ Back to docs](PreFilter_hpp_docs.md)


## N

### `Next`

```
  }
  bool HasNext() const {
    return cursor_ != sentence_.end();
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](PreFilter_hpp_docs.md)


## P

### `PreFilter`

```

class PreFilter {
 public:
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `private`

```
  }
 private:
  RuneStrArray::const_iterator cursor_;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `public`

```
class PreFilter {
 public:
  //TODO use WordRange instead of Range
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## R

### `Range`

```
 public:
  //TODO use WordRange instead of Range
  struct Range {
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `Rune`

```
  struct Range {
    RuneStrArray::const_iterator begin;
    RuneStrArray::const_iterator end;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `RuneStrArray`

```
  struct Range {
    RuneStrArray::const_iterator begin;
    RuneStrArray::const_iterator end;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `range`

```
    }
    Range range;
    range.begin = cursor_;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `return`

```
  bool HasNext() const {
    return cursor_ != sentence_.end();
  }
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `rune`

```
  Range Next() {
    while (IsIn(symbols_, cursor_->rune) && cursor_ != sentence_.end()) {
      cursor_++;
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## S

### `sentence`

```
  PreFilter(const unordered_set<Rune>& symbols, 
        const string& sentence)
    : symbols_(symbols) {
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `sentence_`

```
    : symbols_(symbols) {
    if (!DecodeRunesInString(sentence, sentence_)) {
      XLOG(ERROR) << "decode failed. "; 
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `string`

```
  PreFilter(const unordered_set<Rune>& symbols, 
        const string& sentence)
    : symbols_(symbols) {
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `struct`

```
  //TODO use WordRange instead of Range
  struct Range {
    RuneStrArray::const_iterator begin;
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `symbols`

```

  PreFilter(const unordered_set<Rune>& symbols, 
        const string& sentence)
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `symbols_`

```
        const string& sentence)
    : symbols_(symbols) {
    if (!DecodeRunesInString(sentence, sentence_)) {
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## T

### `TODO`

```
 public:
  //TODO use WordRange instead of Range
  struct Range {
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `Trie`

```

#include "Trie.hpp"
#include "limonp/Logging.hpp"
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## U

### `unordered_set`

```

  PreFilter(const unordered_set<Rune>& symbols, 
        const string& sentence)
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `use`

```
 public:
  //TODO use WordRange instead of Range
  struct Range {
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## W

### `WordRange`

```
 public:
  //TODO use WordRange instead of Range
  struct Range {
```

[↑ Back to docs](PreFilter_hpp_docs.md)

### `while`

```
  Range Next() {
    while (IsIn(symbols_, cursor_->rune) && cursor_ != sentence_.end()) {
      cursor_++;
```

[↑ Back to docs](PreFilter_hpp_docs.md)


## X

### `XLOG`

```
    if (!DecodeRunesInString(sentence, sentence_)) {
      XLOG(ERROR) << "decode failed. "; 
    }
```

[↑ Back to docs](PreFilter_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
