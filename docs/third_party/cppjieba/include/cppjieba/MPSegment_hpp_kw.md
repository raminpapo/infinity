# Keywords Index: MPSegment.hpp

**Source:** `third_party/cppjieba/include/cppjieba/MPSegment.hpp`
**Total Keywords:** 95

---


## A

### `algorithm`

```

#include <algorithm>
#include <set>
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `assert`

```
#include <set>
#include <cassert>
#include "limonp/Logging.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## B

### `begin`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs, max_word_len);
    }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `bool`

```

  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## C

### `CPPJIEBA_MPSEGMENT_H`

```
#ifndef CPPJIEBA_MPSEGMENT_H
#define CPPJIEBA_MPSEGMENT_H
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `CalcDP`

```
          max_word_len);
    CalcDP(dags);
    CutByDag(begin, end, dags, words);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `Cut`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, MAX_WORD_LENGTH);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `CutByDag`

```
    CalcDP(dags);
    CutByDag(begin, end, dags, words);
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `cassert`

```
#include <set>
#include <cassert>
#include "limonp/Logging.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `chinese`

```
        i += p->word.size();
      } else { //single chinese word
        WordRange wr(begin + i, begin + i);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `class`

```

class MPSegment: public SegmentTagged {
 public:
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `clear`

```
    }
    words.clear();
    words.reserve(wrs.size());
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `const`

```
 public:
  MPSegment(const string& dictPath, const string& userDictPath = "")
    : dictTrie_(new DictTrie(dictPath, userDictPath)), isNeedDestroy_(tr...
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `const_iterator`

```
  }
  void Cut(RuneStrArray::const_iterator begin,
           RuneStrArray::const_iterator end,
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](MPSegment_hpp_docs.md)


## D

### `Dag`

```
           size_t max_word_len = MAX_WORD_LENGTH) const {
    vector<Dag> dags;
    dictTrie_->Find(begin, 
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `DictTrie`

```
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
#include "SegmentTagged.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `DictUnit`

```
    size_t nextPos;
    const DictUnit* p;
    double val;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `dags`

```
           size_t max_word_len = MAX_WORD_LENGTH) const {
    vector<Dag> dags;
    dictTrie_->Find(begin, 
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_MPSEGMENT_H
#define CPPJIEBA_MPSEGMENT_H

```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `delete`

```
    if (isNeedDestroy_) {
      delete dictTrie_;
    }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `double`

```
    const DictUnit* p;
    double val;

```

[↑ Back to docs](MPSegment_hpp_docs.md)


## E

### `else`

```
          val += p->weight;
        } else {
          val += dictTrie_->GetMinWeight();
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `empty`

```
      rit->weight = MIN_DOUBLE;
      assert(!rit->nexts.empty());
      for (LocalVector<pair<size_t, const DictUnit*> >::const_iterator it = rit->ne...
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `end`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs, max_word_len);
    }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](MPSegment_hpp_docs.md)


## F

### `Find`

```
    vector<Dag> dags;
    dictTrie_->Find(begin, 
          end, 
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `false`

```
  MPSegment(const DictTrie* dictTrie)
    : dictTrie_(dictTrie), isNeedDestroy_(false) {
    assert(dictTrie_);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `first`

```
      for (LocalVector<pair<size_t, const DictUnit*> >::const_iterator it = rit->nexts.begin(); it != rit->nexts.end(); it++) {
        nextPos = it->...
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `for`

```

    for (vector<Dag>::reverse_iterator rit = dags.rbegin(); rit != dags.rend(); rit++) {
      rit->pInfo = NULL;
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## G

### `GetDictTrie`

```

  const DictTrie* GetDictTrie() const {
    return dictTrie_;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `GetMinWeight`

```
        } else {
          val += dictTrie_->GetMinWeight();
        }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `GetStringsFromWords`

```
    Cut(sentence, tmp, max_word_len);
    GetStringsFromWords(tmp, words);
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `GetWordsFromWordRanges`

```
    words.reserve(wrs.size());
    GetWordsFromWordRanges(sentence, wrs, words);
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## H

### `HasNext`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `hpp`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## I

### `IsUserDictSingleChineseWord`

```

  bool IsUserDictSingleChineseWord(const Rune& value) const {
    return dictTrie_->IsUserDictSingleChineseWord(value);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_MPSEGMENT_H
#define CPPJIEBA_MPSEGMENT_H
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `include`

```

#include <algorithm>
#include <set>
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## L

### `LocalVector`

```
      assert(!rit->nexts.empty());
      for (LocalVector<pair<size_t, const DictUnit*> >::const_iterator it = rit->nexts.begin(); it != rit->nexts.en...
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `Logging`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `limonp`

```
#include <cassert>
#include "limonp/Logging.hpp"
#include "DictTrie.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## M

### `MAX_WORD_LENGTH`

```
  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, MAX_WORD_LENGTH);
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `MIN_DOUBLE`

```
      rit->pInfo = NULL;
      rit->weight = MIN_DOUBLE;
      assert(!rit->nexts.empty());
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `MPSegment`

```

class MPSegment: public SegmentTagged {
 public:
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `max_word_len`

```
        vector<string>& words,
        size_t max_word_len) const {
    vector<Word> tmp;
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## N

### `NULL`

```
    for (vector<Dag>::reverse_iterator rit = dags.rbegin(); rit != dags.rend(); rit++) {
      rit->pInfo = NULL;
      rit->weight = MIN_DOUBLE;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `Next`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `new`

```
  MPSegment(const string& dictPath, const string& userDictPath = "")
    : dictTrie_(new DictTrie(dictPath, userDictPath)), isNeedDestroy_(true) {
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `nexts`

```
      rit->weight = MIN_DOUBLE;
      assert(!rit->nexts.empty());
      for (LocalVector<pair<size_t, const DictUnit*> >::const_iterator it = rit->ne...
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## P

### `PosTagger`

```
#include "SegmentTagged.hpp"
#include "PosTagger.hpp"

```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `PreFilter`

```
        size_t max_word_len = MAX_WORD_LENGTH) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `pair`

```

  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `pre_filter`

```
        size_t max_word_len = MAX_WORD_LENGTH) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `private`

```
  }
 private:
  void CalcDP(vector<Dag>& dags) const {
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `public`

```

class MPSegment: public SegmentTagged {
 public:
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `push_back`

```
        WordRange wr(begin + i, begin + i + p->word.size() - 1);
        words.push_back(wr);
        i += p->word.size();
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## R

### `Range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `Rune`

```
  }
  void Cut(RuneStrArray::const_iterator begin,
           RuneStrArray::const_iterator end,
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `RuneStrArray`

```
  }
  void Cut(RuneStrArray::const_iterator begin,
           RuneStrArray::const_iterator end,
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `rbegin`

```

    for (vector<Dag>::reverse_iterator rit = dags.rbegin(); rit != dags.rend(); rit++) {
      rit->pInfo = NULL;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `rend`

```

    for (vector<Dag>::reverse_iterator rit = dags.rbegin(); rit != dags.rend(); rit++) {
      rit->pInfo = NULL;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `res`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `reserve`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `return`

```
  const DictTrie* GetDictTrie() const {
    return dictTrie_;
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `reverse_iterator`

```

    for (vector<Dag>::reverse_iterator rit = dags.rbegin(); rit != dags.rend(); rit++) {
      rit->pInfo = NULL;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `rit`

```

#include <algorithm>
#include <set>
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## S

### `SegmentTagged`

```
#include "DictTrie.hpp"
#include "SegmentTagged.hpp"
#include "PosTagger.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `second`

```
        nextPos = it->first;
        p = it->second;
        val = 0.0;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `sentence`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, MAX_WORD_LENGTH);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `set`

```
#include <algorithm>
#include <set>
#include <cassert>
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `single`

```
        i += p->word.size();
      } else { //single chinese word
        WordRange wr(begin + i, begin + i);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `size`

```
        vector<string>& words,
        size_t max_word_len) const {
    vector<Word> tmp;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `size_t`

```
        vector<string>& words,
        size_t max_word_len) const {
    vector<Word> tmp;
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `src`

```

  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `string`

```
 public:
  MPSegment(const string& dictPath, const string& userDictPath = "")
    : dictTrie_(new DictTrie(dictPath, userDictPath)), isNeedDestroy_(tr...
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `symbols_`

```
        size_t max_word_len = MAX_WORD_LENGTH) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## T

### `Tag`

```
#include "DictTrie.hpp"
#include "SegmentTagged.hpp"
#include "PosTagger.hpp"
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `tagger_`

```
  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `this`

```
  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `tmp`

```
        size_t max_word_len) const {
    vector<Word> tmp;
    Cut(sentence, tmp, max_word_len);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `true`

```
  MPSegment(const string& dictPath, const string& userDictPath = "")
    : dictTrie_(new DictTrie(dictPath, userDictPath)), isNeedDestroy_(true) {
  }
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## V

### `val`

```

  bool IsUserDictSingleChineseWord(const Rune& value) const {
    return dictTrie_->IsUserDictSingleChineseWord(value);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `value`

```

  bool IsUserDictSingleChineseWord(const Rune& value) const {
    return dictTrie_->IsUserDictSingleChineseWord(value);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `vector`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, MAX_WORD_LENGTH);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `void`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, MAX_WORD_LENGTH);
```

[↑ Back to docs](MPSegment_hpp_docs.md)


## W

### `Word`

```
        size_t max_word_len) const {
    vector<Word> tmp;
    Cut(sentence, tmp, max_word_len);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `WordRange`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `weight`

```
      rit->pInfo = NULL;
      rit->weight = MIN_DOUBLE;
      assert(!rit->nexts.empty());
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `while`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `word`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, MAX_WORD_LENGTH);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `words`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, MAX_WORD_LENGTH);
```

[↑ Back to docs](MPSegment_hpp_docs.md)

### `wrs`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](MPSegment_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
