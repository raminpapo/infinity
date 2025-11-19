# Keywords Index: SegmentBase.hpp

**Source:** `third_party/cppjieba/include/cppjieba/SegmentBase.hpp`
**Total Keywords:** 57

---


## A

### `already`

```
      if (!symbols_.insert(runes[i].rune).second) {
        XLOG(ERROR) << s.substr(runes[i].offset, runes[i].len) << " already exists";
        retur...
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## B

### `bool`

```

  bool ResetSeparators(const string& s) {
    symbols_.clear();
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## C

### `CPPJIEBA_SEGMENTBASE_H`

```
#ifndef CPPJIEBA_SEGMENTBASE_H
#define CPPJIEBA_SEGMENTBASE_H
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `Cut`

```

  virtual void Cut(const string& sentence, vector<string>& words) const = 0;

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `cassert`

```
#include "PreFilter.hpp"
#include <cassert>

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `char`

```

const char* const SPECIAL_SEPARATORS = " \t\n\xEF\xBC\x8C\xE3\x80\x82";

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `class`

```

class SegmentBase {
 public:
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `clear`

```
  bool ResetSeparators(const string& s) {
    symbols_.clear();
    RuneStrArray runes;
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `const`

```

const char* const SPECIAL_SEPARATORS = " \t\n\xEF\xBC\x8C\xE3\x80\x82";

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## D

### `DecodeRunesInString`

```
    RuneStrArray runes;
    if (!DecodeRunesInString(s, runes)) {
      XLOG(ERROR) << "decode " << s << " failed";
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `decode`

```
    if (!DecodeRunesInString(s, runes)) {
      XLOG(ERROR) << "decode " << s << " failed";
      return false;
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_SEGMENTBASE_H
#define CPPJIEBA_SEGMENTBASE_H

```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## E

### `ERROR`

```
    if (!DecodeRunesInString(s, runes)) {
      XLOG(ERROR) << "decode " << s << " failed";
      return false;
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `exists`

```
      if (!symbols_.insert(runes[i].rune).second) {
        XLOG(ERROR) << s.substr(runes[i].offset, runes[i].len) << " already exists";
        retur...
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## F

### `failed`

```
    if (!DecodeRunesInString(s, runes)) {
      XLOG(ERROR) << "decode " << s << " failed";
      return false;
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `false`

```
      XLOG(ERROR) << "decode " << s << " failed";
      return false;
    }
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `for`

```
    }
    for (size_t i = 0; i < runes.size(); i++) {
      if (!symbols_.insert(runes[i].rune).second) {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## H

### `hpp`

```

#include "limonp/Logging.hpp"
#include "PreFilter.hpp"
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## I

### `ifndef`

```
#ifndef CPPJIEBA_SEGMENTBASE_H
#define CPPJIEBA_SEGMENTBASE_H
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `include`

```

#include "limonp/Logging.hpp"
#include "PreFilter.hpp"
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `insert`

```
    for (size_t i = 0; i < runes.size(); i++) {
      if (!symbols_.insert(runes[i].rune).second) {
        XLOG(ERROR) << s.substr(runes[i].offset, r...
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## L

### `Logging`

```

#include "limonp/Logging.hpp"
#include "PreFilter.hpp"
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `len`

```
      if (!symbols_.insert(runes[i].rune).second) {
        XLOG(ERROR) << s.substr(runes[i].offset, runes[i].len) << " already exists";
        retur...
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `limonp`

```

#include "limonp/Logging.hpp"
#include "PreFilter.hpp"
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## N

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## O

### `offset`

```
      if (!symbols_.insert(runes[i].rune).second) {
        XLOG(ERROR) << s.substr(runes[i].offset, runes[i].len) << " already exists";
        retur...
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## P

### `PreFilter`

```
#include "limonp/Logging.hpp"
#include "PreFilter.hpp"
#include <cassert>
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `protected`

```
  }
 protected:
  unordered_set<Rune> symbols_;
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `public`

```
class SegmentBase {
 public:
  SegmentBase() {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## R

### `ResetSeparators`

```
  SegmentBase() {
    XCHECK(ResetSeparators(SPECIAL_SEPARATORS));
  }
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `Rune`

```
    symbols_.clear();
    RuneStrArray runes;
    if (!DecodeRunesInString(s, runes)) {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `RuneStrArray`

```
    symbols_.clear();
    RuneStrArray runes;
    if (!DecodeRunesInString(s, runes)) {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `return`

```
      XLOG(ERROR) << "decode " << s << " failed";
      return false;
    }
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `rune`

```
    symbols_.clear();
    RuneStrArray runes;
    if (!DecodeRunesInString(s, runes)) {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `runes`

```
    symbols_.clear();
    RuneStrArray runes;
    if (!DecodeRunesInString(s, runes)) {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## S

### `SPECIAL_SEPARATORS`

```

const char* const SPECIAL_SEPARATORS = " \t\n\xEF\xBC\x8C\xE3\x80\x82";

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `SegmentBase`

```

class SegmentBase {
 public:
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `second`

```
    for (size_t i = 0; i < runes.size(); i++) {
      if (!symbols_.insert(runes[i].rune).second) {
        XLOG(ERROR) << s.substr(runes[i].offset, r...
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `sentence`

```

  virtual void Cut(const string& sentence, vector<string>& words) const = 0;

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `size`

```
    }
    for (size_t i = 0; i < runes.size(); i++) {
      if (!symbols_.insert(runes[i].rune).second) {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `size_t`

```
    }
    for (size_t i = 0; i < runes.size(); i++) {
      if (!symbols_.insert(runes[i].rune).second) {
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `string`

```

  virtual void Cut(const string& sentence, vector<string>& words) const = 0;

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `substr`

```
      if (!symbols_.insert(runes[i].rune).second) {
        XLOG(ERROR) << s.substr(runes[i].offset, runes[i].len) << " already exists";
        retur...
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `symbols_`

```
  bool ResetSeparators(const string& s) {
    symbols_.clear();
    RuneStrArray runes;
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## T

### `true`

```
    }
    return true;
  }
```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## U

### `unordered_set`

```
 protected:
  unordered_set<Rune> symbols_;
}; // class SegmentBase
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `using`

```

using namespace limonp;

```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## V

### `vector`

```

  virtual void Cut(const string& sentence, vector<string>& words) const = 0;

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `virtual`

```
  }
  virtual ~SegmentBase() {
  }
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `void`

```

  virtual void Cut(const string& sentence, vector<string>& words) const = 0;

```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## W

### `words`

```

  virtual void Cut(const string& sentence, vector<string>& words) const = 0;

```

[↑ Back to docs](SegmentBase_hpp_docs.md)


## X

### `XCHECK`

```
  SegmentBase() {
    XCHECK(ResetSeparators(SPECIAL_SEPARATORS));
  }
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `XLOG`

```
    if (!DecodeRunesInString(s, runes)) {
      XLOG(ERROR) << "decode " << s << " failed";
      return false;
```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `x80`

```

const char* const SPECIAL_SEPARATORS = " \t\n\xEF\xBC\x8C\xE3\x80\x82";

```

[↑ Back to docs](SegmentBase_hpp_docs.md)

### `x82`

```

const char* const SPECIAL_SEPARATORS = " \t\n\xEF\xBC\x8C\xE3\x80\x82";

```

[↑ Back to docs](SegmentBase_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
