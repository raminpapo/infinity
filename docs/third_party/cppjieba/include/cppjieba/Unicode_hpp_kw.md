# Keywords Index: Unicode.hpp

**Source:** `third_party/cppjieba/include/cppjieba/Unicode.hpp`
**Total Keywords:** 76

---


## A

### `assert`

```
inline Word GetWordFromRunes(const string& s, RuneStrArray::const_iterator left, RuneStrArray::const_iterator right) {
  assert(right->offset >= left-...
```

[↑ Back to docs](Unicode_hpp_docs.md)


## B

### `bool`

```
  }
  bool IsAllAscii() const {
    for (RuneStrArray::const_iterator iter = left; iter <= right; ++iter) {
```

[↑ Back to docs](Unicode_hpp_docs.md)


## C

### `CPPJIEBA_UNICODE_H`

```
#ifndef CPPJIEBA_UNICODE_H
#define CPPJIEBA_UNICODE_H
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `c_str`

```
inline bool DecodeRunesInString(const string& s, RuneStrArray& runes) {
  return DecodeRunesInString(s.c_str(), s.size(), runes);
}
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `char`

```

inline RuneStrLite DecodeRuneInString(const char* str, size_t len) {
  RuneStrLite rp(0, 0);
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `clear`

```
inline bool DecodeRunesInString(const char* s, size_t len, RuneStrArray& runes) {
  runes.clear();
  runes.reserve(len / 2);
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `const`

```
  uint32_t unicode_length;
  Word(const string& w, uint32_t o)
   : word(w), offset(o) {
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `const_iterator`

```
struct WordRange {
  RuneStrArray::const_iterator left;
  RuneStrArray::const_iterator right;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](Unicode_hpp_docs.md)


## D

### `DecodeRuneInString`

```

inline RuneStrLite DecodeRuneInString(const char* str, size_t len) {
  RuneStrLite rp(0, 0);
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `DecodeRunesInString`

```

inline bool DecodeRunesInString(const char* s, size_t len, RuneStrArray& runes) {
  runes.clear();
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_UNICODE_H
#define CPPJIEBA_UNICODE_H

```

[↑ Back to docs](Unicode_hpp_docs.md)


## E

### `else`

```
    rp.len = 1;
  } else if ((uint8_t)str[0] <= 0xdf &&  1 < len) { 
    // 110xxxxxx
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `endif`

```

#endif // CPPJIEBA_UNICODE_H

```

[↑ Back to docs](Unicode_hpp_docs.md)


## F

### `false`

```
      if (iter->rune >= 0x80) {
        return false;
      }
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `for`

```
  bool IsAllAscii() const {
    for (RuneStrArray::const_iterator iter = left; iter <= right; ++iter) {
      if (iter->rune >= 0x80) {
```

[↑ Back to docs](Unicode_hpp_docs.md)


## G

### `GetStringFromRunes`

```

inline string GetStringFromRunes(const string& s, RuneStrArray::const_iterator left, RuneStrArray::const_iterator right) {
  assert(right->offset >= ...
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `GetStringsFromWords`

```

inline void GetStringsFromWords(const vector<Word>& words, vector<string>& strs) {
  strs.resize(words.size());
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `GetWordFromRunes`

```
// [left, right]
inline Word GetWordFromRunes(const string& s, RuneStrArray::const_iterator left, RuneStrArray::const_iterator right) {
  assert(right...
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `GetWordsFromWordRanges`

```

inline void GetWordsFromWordRanges(const string& s, const vector<WordRange>& wrs, vector<Word>& words) {
  for (size_t i = 0; i < wrs.size(); i++) {
```

[↑ Back to docs](Unicode_hpp_docs.md)


## H

### `hpp`

```
#include <ostream>
#include "limonp/LocalVector.hpp"

```

[↑ Back to docs](Unicode_hpp_docs.md)


## I

### `IsAllAscii`

```
  }
  bool IsAllAscii() const {
    for (RuneStrArray::const_iterator iter = left; iter <= right; ++iter) {
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `IsSingleWord`

```

inline bool IsSingleWord(const string& str) {
  RuneStrLite rp = DecodeRuneInString(str.c_str(), str.size());
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_UNICODE_H
#define CPPJIEBA_UNICODE_H
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `include`

```

#include <stdint.h>
#include <stdlib.h>
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `inline`

```

inline std::ostream& operator << (std::ostream& os, const Word& w) {
  return os << "{\"word\": \"" << w.word << "\", \"offset\": " << w.offset << "}...
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `iter`

```
struct WordRange {
  RuneStrArray::const_iterator left;
  RuneStrArray::const_iterator right;
```

[↑ Back to docs](Unicode_hpp_docs.md)


## L

### `Length`

```
  }
  size_t Length() const {
    return right - left + 1;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `LocalVector`

```
#include <ostream>
#include "limonp/LocalVector.hpp"

```

[↑ Back to docs](Unicode_hpp_docs.md)

### `left`

```

// [left, right]
struct WordRange {
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `len`

```
  uint32_t unicode_offset;
  uint32_t unicode_length;
  Word(const string& w, uint32_t o)
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `limonp`

```
#include <ostream>
#include "limonp/LocalVector.hpp"

```

[↑ Back to docs](Unicode_hpp_docs.md)


## N

### `NULL`

```
  RuneStrLite rp(0, 0);
  if (str == NULL || len == 0) {
    return rp;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](Unicode_hpp_docs.md)


## O

### `offset`

```
  string word;
  uint32_t offset;
  uint32_t unicode_offset;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `operator`

```

inline std::ostream& operator << (std::ostream& os, const Word& w) {
  return os << "{\"word\": \"" << w.word << "\", \"offset\": " << w.offset << "}...
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `ostream`

```
#include <vector>
#include <ostream>
#include "limonp/LocalVector.hpp"
```

[↑ Back to docs](Unicode_hpp_docs.md)


## P

### `push_back`

```
    RuneStr x(rp.rune, i, rp.len, j, 1);
    runes.push_back(x);
    i += rp.len;
```

[↑ Back to docs](Unicode_hpp_docs.md)


## R

### `Rune`

```

typedef uint32_t Rune;

```

[↑ Back to docs](Unicode_hpp_docs.md)

### `RuneStr`

```

struct RuneStr {
  Rune rune;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `RuneStrArray`

```
typedef limonp::LocalVector<Rune> Unicode;
typedef limonp::LocalVector<struct RuneStr> RuneStrArray;

```

[↑ Back to docs](Unicode_hpp_docs.md)

### `RuneStrLite`

```

struct RuneStrLite {
  uint32_t rune;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `reserve`

```
  runes.clear();
  runes.reserve(len / 2);
  for (uint32_t i = 0, j = 0; i < len;) {
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `resize`

```
inline void GetStringsFromWords(const vector<Word>& words, vector<string>& strs) {
  strs.resize(words.size());
  for (size_t i = 0; i < words.size();...
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `result`

```
inline Unicode DecodeRunesInString(const string& s) {
  Unicode result;
  DecodeRunesInString(s, result);
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `return`

```
inline std::ostream& operator << (std::ostream& os, const Word& w) {
  return os << "{\"word\": \"" << w.word << "\", \"offset\": " << w.offset << "}"...
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `right`

```

// [left, right]
struct WordRange {
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `rune`

```
struct RuneStr {
  Rune rune;
  uint32_t offset;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `runes`

```

inline bool DecodeRunesInString(const char* s, size_t len, RuneStrArray& runes) {
  runes.clear();
```

[↑ Back to docs](Unicode_hpp_docs.md)


## S

### `size`

```
  }
  size_t Length() const {
    return right - left + 1;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `size_t`

```
  }
  size_t Length() const {
    return right - left + 1;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `std`

```

#include <stdint.h>
#include <stdlib.h>
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `stdint`

```

#include <stdint.h>
#include <stdlib.h>
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `stdlib`

```
#include <stdint.h>
#include <stdlib.h>
#include <string>
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `str`

```
#include <stdlib.h>
#include <string>
#include <vector>
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `string`

```
#include <stdlib.h>
#include <string>
#include <vector>
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `strs`

```

inline void GetStringsFromWords(const vector<Word>& words, vector<string>& strs) {
  strs.resize(words.size());
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `struct`

```

struct Word {
  string word;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `substr`

```
  uint32_t unicode_length = right->unicode_offset - left->unicode_offset + right->unicode_length;
  return Word(s.substr(left->offset, len), left->off...
```

[↑ Back to docs](Unicode_hpp_docs.md)


## T

### `total`

```
  if (!(str[0] & 0x80)) { // 0xxxxxxx
    // 7bit, total 7bit
    rp.rune = (uint8_t)(str[0]) & 0x7f;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `true`

```
    }
    return true;
  }
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `typedef`

```

typedef uint32_t Rune;

```

[↑ Back to docs](Unicode_hpp_docs.md)


## U

### `Unicode`

```

typedef limonp::LocalVector<Rune> Unicode;
typedef limonp::LocalVector<struct RuneStr> RuneStrArray;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `uint32_t`

```

typedef uint32_t Rune;

```

[↑ Back to docs](Unicode_hpp_docs.md)

### `uint8_t`

```
    // 7bit, total 7bit
    rp.rune = (uint8_t)(str[0]) & 0x7f;
    rp.len = 1;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `unicode`

```
  uint32_t offset;
  uint32_t unicode_offset;
  uint32_t unicode_length;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `unicode_length`

```
  uint32_t unicode_offset;
  uint32_t unicode_length;
  Word(const string& w, uint32_t o)
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `unicode_offset`

```
  uint32_t offset;
  uint32_t unicode_offset;
  uint32_t unicode_length;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `using`

```

using std::string;
using std::vector;
```

[↑ Back to docs](Unicode_hpp_docs.md)


## V

### `vector`

```
#include <string>
#include <vector>
#include <ostream>
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `void`

```

inline void GetWordsFromWordRanges(const string& s, const vector<WordRange>& wrs, vector<Word>& words) {
  for (size_t i = 0; i < wrs.size(); i++) {
```

[↑ Back to docs](Unicode_hpp_docs.md)


## W

### `Word`

```

struct Word {
  string word;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `WordRange`

```
// [left, right]
struct WordRange {
  RuneStrArray::const_iterator left;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `word`

```
struct Word {
  string word;
  uint32_t offset;
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `words`

```

inline void GetWordsFromWordRanges(const string& s, const vector<WordRange>& wrs, vector<Word>& words) {
  for (size_t i = 0; i < wrs.size(); i++) {
```

[↑ Back to docs](Unicode_hpp_docs.md)

### `wrs`

```

inline void GetWordsFromWordRanges(const string& s, const vector<WordRange>& wrs, vector<Word>& words) {
  for (size_t i = 0; i < wrs.size(); i++) {
```

[↑ Back to docs](Unicode_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
