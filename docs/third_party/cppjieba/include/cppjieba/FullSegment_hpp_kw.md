# Keywords Index: FullSegment.hpp

**Source:** `third_party/cppjieba/include/cppjieba/FullSegment.hpp`
**Total Keywords:** 81

---


## A

### `algorithm`

```

#include <algorithm>
#include <set>
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `always`

```

    // always equals to (uItr - begin)
    size_t uIdx = 0;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `assert`

```
#include <set>
#include <cassert>
#include "limonp/Logging.hpp"
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## B

### `begin`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs);
    }
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `bool`

```
  const DictTrie* dictTrie_;
  bool isNeedDestroy_;
};
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## C

### `CPPJIEBA_FULLSEGMENT_H`

```
#ifndef CPPJIEBA_FULLSEGMENT_H
#define CPPJIEBA_FULLSEGMENT_H
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `Cut`

```
  }
  void Cut(const string& sentence, 
        vector<string>& words) const {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `cassert`

```
#include <set>
#include <cassert>
#include "limonp/Logging.hpp"
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `class`

```
namespace cppjieba {
class FullSegment: public SegmentBase {
 public:
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `clear`

```
    }
    words.clear();
    words.reserve(wrs.size());
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `const`

```
 public:
  FullSegment(const string& dictPath) {
    dictTrie_ = new DictTrie(dictPath);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `const_iterator`

```
  }
  void Cut(RuneStrArray::const_iterator begin, 
        RuneStrArray::const_iterator end, 
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {
class FullSegment: public SegmentBase {
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## D

### `Dag`

```
    assert(dictTrie_);
    vector<struct Dag> dags;
    dictTrie_->Find(begin, end, dags);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `DictTrie`

```
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
#include "SegmentBase.hpp"
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `DictUnit`

```
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;

```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `dags`

```
    assert(dictTrie_);
    vector<struct Dag> dags;
    dictTrie_->Find(begin, end, dags);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_FULLSEGMENT_H
#define CPPJIEBA_FULLSEGMENT_H

```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `delete`

```
    if (isNeedDestroy_) {
      delete dictTrie_;
    }
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## E

### `else`

```
          }
        } else {
          wordLen = du->word.size();
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `end`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs);
    }
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `equals`

```

    // always equals to (uItr - begin)
    size_t uIdx = 0;
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## F

### `Find`

```
    vector<struct Dag> dags;
    dictTrie_->Find(begin, end, dags);
    for (size_t i = 0; i < dags.size(); i++) {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `FullSegment`

```
namespace cppjieba {
class FullSegment: public SegmentBase {
 public:
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `false`

```
  FullSegment(const DictTrie* dictTrie)
    : dictTrie_(dictTrie), isNeedDestroy_(false) {
    assert(dictTrie_);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `first`

```
      for (size_t j = 0; j < dags[i].nexts.size(); j++) {
        size_t nextoffset = dags[i].nexts[j].first;
        assert(nextoffset < dags.size())...
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `for`

```
    dictTrie_->Find(begin, end, dags);
    for (size_t i = 0; i < dags.size(); i++) {
      for (size_t j = 0; j < dags[i].nexts.size(); j++) {
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## G

### `GetStringsFromWords`

```
    Cut(sentence, tmp);
    GetStringsFromWords(tmp, words);
  }
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `GetWordsFromWordRanges`

```
    words.reserve(wrs.size());
    GetWordsFromWordRanges(sentence, wrs, words);
  }
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## H

### `HasNext`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `hpp`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## I

### `ifndef`

```
#ifndef CPPJIEBA_FULLSEGMENT_H
#define CPPJIEBA_FULLSEGMENT_H
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `include`

```

#include <algorithm>
#include <set>
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `index`

```

    // max index of res's words
    size_t maxIdx = 0;
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## L

### `LocalVector`

```
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;

```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `Logging`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `limonp`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## M

### `max`

```

    // max index of res's words
    size_t maxIdx = 0;
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## N

### `NULL`

```
        const DictUnit* du = dags[i].nexts[j].second;
        if (du == NULL) {
          if (dags[i].nexts.size() == 1 && maxIdx <= uIdx) {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `Next`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `namespace`

```

namespace cppjieba {
class FullSegment: public SegmentBase {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `new`

```
  FullSegment(const string& dictPath) {
    dictTrie_ = new DictTrie(dictPath);
    isNeedDestroy_ = true;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `nextoffset`

```
      for (size_t j = 0; j < dags[i].nexts.size(); j++) {
        size_t nextoffset = dags[i].nexts[j].first;
        assert(nextoffset < dags.size())...
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `nexts`

```
    for (size_t i = 0; i < dags.size(); i++) {
      for (size_t j = 0; j < dags[i].nexts.size(); j++) {
        size_t nextoffset = dags[i].nexts[j]....
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## P

### `PreFilter`

```
        vector<Word>& words) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `pair`

```
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;

```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `pre_filter`

```
        vector<Word>& words) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `private`

```
  }
 private:
  const DictTrie* dictTrie_;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `public`

```
namespace cppjieba {
class FullSegment: public SegmentBase {
 public:
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `push_back`

```
            WordRange wr(begin + i, begin + nextoffset);
            res.push_back(wr);
          }
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## R

### `Range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `RuneStrArray`

```
  }
  void Cut(RuneStrArray::const_iterator begin, 
        RuneStrArray::const_iterator end, 
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `res`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `reserve`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `result`

```
        vector<WordRange>& res) const {
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## S

### `SegmentBase`

```
#include "DictTrie.hpp"
#include "SegmentBase.hpp"
#include "Unicode.hpp"
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `searching`

```
        vector<WordRange>& res) const {
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `second`

```
        assert(nextoffset < dags.size());
        const DictUnit* du = dags[i].nexts[j].second;
        if (du == NULL) {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `sentence`

```
  }
  void Cut(const string& sentence, 
        vector<string>& words) const {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `set`

```
#include <algorithm>
#include <set>
#include <cassert>
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `size`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `size_t`

```
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;

```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `string`

```
 public:
  FullSegment(const string& dictPath) {
    dictTrie_ = new DictTrie(dictPath);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `struct`

```
    assert(dictTrie_);
    vector<struct Dag> dags;
    dictTrie_->Find(begin, end, dags);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `symbols_`

```
        vector<Word>& words) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## T

### `tmp`

```
        vector<string>& words) const {
    vector<Word> tmp;
    Cut(sentence, tmp);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `tree`

```
        vector<WordRange>& res) const {
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `trie`

```
        vector<WordRange>& res) const {
    // result of searching in trie tree
    LocalVector<pair<size_t, const DictUnit*> > tRes;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `true`

```
    dictTrie_ = new DictTrie(dictPath);
    isNeedDestroy_ = true;
  }
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## U

### `Unicode`

```
#include "SegmentBase.hpp"
#include "Unicode.hpp"

```

[↑ Back to docs](FullSegment_hpp_docs.md)


## V

### `variables`

```

    // tmp variables
    size_t wordLen = 0;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `vector`

```
  void Cut(const string& sentence, 
        vector<string>& words) const {
    vector<Word> tmp;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `void`

```
  }
  void Cut(const string& sentence, 
        vector<string>& words) const {
```

[↑ Back to docs](FullSegment_hpp_docs.md)


## W

### `Word`

```
        vector<string>& words) const {
    vector<Word> tmp;
    Cut(sentence, tmp);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `WordRange`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `while`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `word`

```
  void Cut(const string& sentence, 
        vector<string>& words) const {
    vector<Word> tmp;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `words`

```
  void Cut(const string& sentence, 
        vector<string>& words) const {
    vector<Word> tmp;
```

[↑ Back to docs](FullSegment_hpp_docs.md)

### `wrs`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](FullSegment_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
