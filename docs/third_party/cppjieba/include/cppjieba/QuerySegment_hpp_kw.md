# Keywords Index: QuerySegment.hpp

**Source:** `third_party/cppjieba/include/cppjieba/QuerySegment.hpp`
**Total Keywords:** 86

---


## A

### `algorithm`

```

#include <algorithm>
#include <set>
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## B

### `begin`

```
      range = pre_filter.Next();
      Cut(sentence, range.begin, range.end, wrs, hmm);
    }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `bool`

```
  }
  void Cut(const string& sentence, vector<string>& words, bool hmm) const {
    vector<Word> tmp;
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## C

### `CPPJIEBA_QUERYSEGMENT_H`

```
#ifndef CPPJIEBA_QUERYSEGMENT_H
#define CPPJIEBA_QUERYSEGMENT_H
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `Cut`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `cassert`

```
#include <set>
#include <cassert>
#include "limonp/Logging.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `class`

```
namespace cppjieba {
class QuerySegment: public SegmentBase {
 public:
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `clear`

```
    }
    words.clear();
    words.reserve(wrs.size());
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `const`

```
 public:
  QuerySegment(const string& dict, const string& model, const string& userDict = "")
    : mixSeg_(dict, model, userDict),
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `const_iterator`

```

  void Cut(const string &sentence, RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange> &res, bool hmm) const {
  ...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `continue`

```
          res.push_back(*mixResItr);
	  continue;
	}
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {
class QuerySegment: public SegmentBase {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## D

### `DictTrie`

```
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
#include "SegmentBase.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_QUERYSEGMENT_H
#define CPPJIEBA_QUERYSEGMENT_H

```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `dict`

```
 public:
  QuerySegment(const string& dict, const string& model, const string& userDict = "")
    : mixSeg_(dict, model, userDict),
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## E

### `else`

```
        }
      } else {
        res.push_back(*mixResItr);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `end`

```
      range = pre_filter.Next();
      Cut(sentence, range.begin, range.end, wrs, hmm);
    }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## F

### `Find`

```
          WordRange wr(mixResItr->left + i, mixResItr->left + i + 1);
          if (trie_->Find(wr.left, wr.right + 1) != NULL) {
            res.push...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `FullSegment`

```
#include "SegmentBase.hpp"
#include "FullSegment.hpp"
#include "MixSegment.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `false`

```
     if (s[i] >= 0x80) {
       return false;
     }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `first`

```
  void Cut(const string &sentence, RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange> &res, bool hmm) const {
   ...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `for`

```
    bool ret = true;
    for(unsigned i = 0; i < str.size(); i++) {
      ret &= (std::isalpha(str[i])||std::isdigit(str[i]));
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## G

### `GetDictTrie`

```
    : mixSeg_(dict, model, userDict),
      trie_(mixSeg_.GetDictTrie()) {
  }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `GetStringsFromWords`

```
    Cut(sentence, tmp, hmm);
    GetStringsFromWords(tmp, words);
  }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `GetWordsFromWordRanges`

```
    words.reserve(wrs.size());
    GetWordsFromWordRanges(sentence, wrs, words);
  }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## H

### `HMMModel`

```
  }
  QuerySegment(const DictTrie* dictTrie, const HMMModel* model)
    : mixSeg_(dictTrie, model), trie_(dictTrie) {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `HasNext`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `hmm`

```
  }
  void Cut(const string& sentence, vector<string>& words, bool hmm) const {
    vector<Word> tmp;
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `hpp`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## I

### `IsAllAscii`

```
 private:
  bool IsAllAscii(const Unicode& s) const {
   for(size_t i = 0; i < s.size(); i++) {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `IsAlphaDigit`

```

  bool IsAlphaDigit(const string& str) const {
    bool ret = true;
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_QUERYSEGMENT_H
#define CPPJIEBA_QUERYSEGMENT_H
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `include`

```

#include <algorithm>
#include <set>
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `isalpha`

```
    for(unsigned i = 0; i < str.size(); i++) {
      ret &= (std::isalpha(str[i])||std::isdigit(str[i]));
    }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `isdigit`

```
    for(unsigned i = 0; i < str.size(); i++) {
      ret &= (std::isalpha(str[i])||std::isdigit(str[i]));
    }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## L

### `Length`

```
    for (vector<WordRange>::const_iterator mixResItr = mixRes.begin(); mixResItr != mixRes.end(); mixResItr++) {
      if (mixResItr->Length() > 2) {
...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `Logging`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `left`

```
      if (mixResItr->Length() > 2) {
        RuneStrArray::const_iterator left = mixResItr->left;
        RuneStrArray::const_iterator right = mixResI...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `len`

```
        RuneStrArray::const_iterator right = mixResItr->right;
        uint32_t len = right->offset - left->offset + right->len;
        string str = ...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `limonp`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## M

### `MixSegment`

```
#include "FullSegment.hpp"
#include "MixSegment.hpp"
#include "Unicode.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `mix`

```
  QuerySegment(const string& dict, const string& model, const string& userDict = "")
    : mixSeg_(dict, model, userDict),
      trie_(mixSeg_.GetDict...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `model`

```
 public:
  QuerySegment(const string& dict, const string& model, const string& userDict = "")
    : mixSeg_(dict, model, userDict),
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## N

### `NULL`

```
          WordRange wr(mixResItr->left + i, mixResItr->left + i + 1);
          if (trie_->Find(wr.left, wr.right + 1) != NULL) {
            res.push...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `Next`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `namespace`

```

namespace cppjieba {
class QuerySegment: public SegmentBase {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## O

### `offset`

```
        RuneStrArray::const_iterator right = mixResItr->right;
        uint32_t len = right->offset - left->offset + right->len;
        string str = ...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## P

### `PreFilter`

```
  void Cut(const string& sentence, vector<Word>& words, bool hmm = true) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range ra...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `pre_filter`

```
  void Cut(const string& sentence, vector<Word>& words, bool hmm = true) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range ra...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `private`

```

 private:
  bool IsAllAscii(const Unicode& s) const {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `public`

```
namespace cppjieba {
class QuerySegment: public SegmentBase {
 public:
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `push_back`

```
        if(IsAlphaDigit(str)) {
          res.push_back(*mixResItr);
	  continue;
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## Q

### `QuerySegment`

```
namespace cppjieba {
class QuerySegment: public SegmentBase {
 public:
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## R

### `Range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `RuneStrArray`

```

  void Cut(const string &sentence, RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange> &res, bool hmm) const {
  ...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `res`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `reserve`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `ret`

```
  bool IsAlphaDigit(const string& str) const {
    bool ret = true;
    for(unsigned i = 0; i < str.size(); i++) {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `return`

```
    }
    return ret;
  }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `right`

```
        RuneStrArray::const_iterator left = mixResItr->left;
        RuneStrArray::const_iterator right = mixResItr->right;
        uint32_t len = rig...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## S

### `SegmentBase`

```
#include "DictTrie.hpp"
#include "SegmentBase.hpp"
#include "FullSegment.hpp"
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `sentence`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `set`

```
#include <algorithm>
#include <set>
#include <cassert>
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `size`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `size_t`

```
	}
        for (size_t i = 0; i + 1 < mixResItr->Length(); i++) {
          WordRange wr(mixResItr->left + i, mixResItr->left + i + 1);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `std`

```
    for(unsigned i = 0; i < str.size(); i++) {
      ret &= (std::isalpha(str[i])||std::isdigit(str[i]));
    }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `str`

```
 public:
  QuerySegment(const string& dict, const string& model, const string& userDict = "")
    : mixSeg_(dict, model, userDict),
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `string`

```
 public:
  QuerySegment(const string& dict, const string& model, const string& userDict = "")
    : mixSeg_(dict, model, userDict),
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `substr`

```
        uint32_t len = right->offset - left->offset + right->len;
        string str = sentence.substr(left->offset, len);
        if(IsAlphaDigit(str...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `symbols_`

```
  void Cut(const string& sentence, vector<Word>& words, bool hmm = true) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range ra...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## T

### `tmp`

```
  void Cut(const string& sentence, vector<string>& words, bool hmm) const {
    vector<Word> tmp;
    Cut(sentence, tmp, hmm);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `trie_`

```
    : mixSeg_(dict, model, userDict),
      trie_(mixSeg_.GetDictTrie()) {
  }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `true`

```
  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
  }
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## U

### `Unicode`

```
#include "MixSegment.hpp"
#include "Unicode.hpp"

```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `uint32_t`

```
        RuneStrArray::const_iterator right = mixResItr->right;
        uint32_t len = right->offset - left->offset + right->len;
        string str = ...
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `unsigned`

```
    bool ret = true;
    for(unsigned i = 0; i < str.size(); i++) {
      ret &= (std::isalpha(str[i])||std::isdigit(str[i]));
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `use`

```
 public:
  QuerySegment(const string& dict, const string& model, const string& userDict = "")
    : mixSeg_(dict, model, userDict),
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## V

### `vector`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `void`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


## W

### `Word`

```
  void Cut(const string& sentence, vector<string>& words, bool hmm) const {
    vector<Word> tmp;
    Cut(sentence, tmp, hmm);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `WordRange`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `while`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `words`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)

### `wrs`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](QuerySegment_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
