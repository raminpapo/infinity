# Keywords Index: PosTagger.hpp

**Source:** `third_party/cppjieba/include/cppjieba/PosTagger.hpp`
**Total Keywords:** 76

---


## A

### `all`

```
    }
    // all the ascii is number char
    if (m == eng) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `ascii`

```
    }
    // ascii char is not found
    if (eng == 0) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `assert`

```
    const DictTrie * dict = segment.GetDictTrie();
    assert(dict != NULL);
      if (!DecodeRunesInString(str, runes)) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## B

### `begin`

```

    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `bool`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## C

### `CPPJIEBA_POS_TAGGING_H`

```
#ifndef CPPJIEBA_POS_TAGGING_H
#define CPPJIEBA_POS_TAGGING_H
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `Cut`

```
  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
    segment.Cut(src...
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `CutRes`

```
  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
    segment.Cut(src...
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `char`

```

static const char* const POS_M = "m";
static const char* const POS_ENG = "eng";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `chars`

```
    }
    // the ascii chars contain english letter
    return POS_ENG;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `class`

```

class PosTagger {
 public:
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `const`

```

static const char* const POS_M = "m";
static const char* const POS_ENG = "eng";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `contain`

```
    }
    // the ascii chars contain english letter
    return POS_ENG;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {
using namespace limonp;
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## D

### `Decode`

```
    assert(dict != NULL);
      if (!DecodeRunesInString(str, runes)) {
        XLOG(ERROR) << "Decode failed.";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `DecodeRunesInString`

```
    assert(dict != NULL);
      if (!DecodeRunesInString(str, runes)) {
        XLOG(ERROR) << "Decode failed.";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `DictTrie`

```
#include "SegmentTagged.hpp"
#include "DictTrie.hpp"

```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `DictUnit`

```
  string LookupTag(const string &str, const SegmentTagged& segment) const {
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_POS_TAGGING_H
#define CPPJIEBA_POS_TAGGING_H

```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `dict`

```
    RuneStrArray runes;
    const DictTrie * dict = segment.GetDictTrie();
    assert(dict != NULL);
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## E

### `ERROR`

```
      if (!DecodeRunesInString(str, runes)) {
        XLOG(ERROR) << "Decode failed.";
        return POS_X;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `else`

```
        return SpecialRule(runes);
      } else {
        return tmp->tag;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `empty`

```
    }
    return !res.empty();
  }
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `end`

```

    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `eng`

```
static const char* const POS_M = "m";
static const char* const POS_ENG = "eng";
static const char* const POS_X = "x";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `english`

```
    }
    // the ascii chars contain english letter
    return POS_ENG;
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## F

### `Find`

```
      }
      tmp = dict->Find(runes.begin(), runes.end());
      if (tmp == NULL || tmp->tag.empty()) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `failed`

```
      if (!DecodeRunesInString(str, runes)) {
        XLOG(ERROR) << "Decode failed.";
        return POS_X;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `for`

```

    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `found`

```
    }
    // ascii char is not found
    if (eng == 0) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## G

### `GetDictTrie`

```
    RuneStrArray runes;
    const DictTrie * dict = segment.GetDictTrie();
    assert(dict != NULL);
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## H

### `hpp`

```

#include "limonp/StringUtil.hpp"
#include "SegmentTagged.hpp"
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## I

### `ifndef`

```
#ifndef CPPJIEBA_POS_TAGGING_H
#define CPPJIEBA_POS_TAGGING_H
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `include`

```

#include "limonp/StringUtil.hpp"
#include "SegmentTagged.hpp"
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `iterator`

```

    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `itr`

```

    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## L

### `LookupTag`

```
    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
...
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `letter`

```
    }
    // the ascii chars contain english letter
    return POS_ENG;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `limonp`

```

#include "limonp/StringUtil.hpp"
#include "SegmentTagged.hpp"
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## M

### `make_pair`

```
    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
...
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## N

### `NULL`

```
  string LookupTag(const string &str, const SegmentTagged& segment) const {
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `namespace`

```

namespace cppjieba {
using namespace limonp;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `not`

```
    }
    // ascii char is not found
    if (eng == 0) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `number`

```
    }
    // all the ascii is number char
    if (m == eng) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## P

### `POS_ENG`

```
static const char* const POS_M = "m";
static const char* const POS_ENG = "eng";
static const char* const POS_X = "x";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `POS_M`

```

static const char* const POS_M = "m";
static const char* const POS_ENG = "eng";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `POS_X`

```
static const char* const POS_ENG = "eng";
static const char* const POS_X = "x";

```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `PosTagger`

```

class PosTagger {
 public:
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `pair`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `private`

```

 private:
  const char* SpecialRule(const RuneStrArray& unicode) const {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `public`

```
class PosTagger {
 public:
  PosTagger() {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `push_back`

```
    for (vector<string>::iterator itr = CutRes.begin(); itr != CutRes.end(); ++itr) {
      res.push_back(make_pair(*itr, LookupTag(*itr, segment)));
...
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## R

### `RuneStrArray`

```
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
    const DictTrie * dict = segment.GetDictTrie();
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `res`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `return`

```
    }
    return !res.empty();
  }
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `rune`

```
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
    const DictTrie * dict = segment.GetDictTrie();
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `runes`

```
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
    const DictTrie * dict = segment.GetDictTrie();
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## S

### `SegmentTagged`

```
#include "limonp/StringUtil.hpp"
#include "SegmentTagged.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `SpecialRule`

```
      if (tmp == NULL || tmp->tag.empty()) {
        return SpecialRule(runes);
      } else {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `StringUtil`

```

#include "limonp/StringUtil.hpp"
#include "SegmentTagged.hpp"
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `segment`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `size`

```
  const char* SpecialRule(const RuneStrArray& unicode) const {
    size_t m = 0;
    size_t eng = 0;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `size_t`

```
  const char* SpecialRule(const RuneStrArray& unicode) const {
    size_t m = 0;
    size_t eng = 0;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `src`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `static`

```

static const char* const POS_M = "m";
static const char* const POS_ENG = "eng";
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `str`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `string`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## T

### `Tag`

```
#include "limonp/StringUtil.hpp"
#include "SegmentTagged.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `tag`

```
      tmp = dict->Find(runes.begin(), runes.end());
      if (tmp == NULL || tmp->tag.empty()) {
        return SpecialRule(runes);
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `the`

```
    }
    // all the ascii is number char
    if (m == eng) {
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `tmp`

```
  string LookupTag(const string &str, const SegmentTagged& segment) const {
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## U

### `unicode`

```
 private:
  const char* SpecialRule(const RuneStrArray& unicode) const {
    size_t m = 0;
```

[↑ Back to docs](PosTagger_hpp_docs.md)

### `using`

```
namespace cppjieba {
using namespace limonp;

```

[↑ Back to docs](PosTagger_hpp_docs.md)


## V

### `vector`

```

  bool Tag(const string& src, vector<pair<string, string> >& res, const SegmentTagged& segment) const {
    vector<string> CutRes;
```

[↑ Back to docs](PosTagger_hpp_docs.md)


## X

### `XLOG`

```
      if (!DecodeRunesInString(str, runes)) {
        XLOG(ERROR) << "Decode failed.";
        return POS_X;
```

[↑ Back to docs](PosTagger_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
