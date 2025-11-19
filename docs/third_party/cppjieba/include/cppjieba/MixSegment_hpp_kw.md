# Keywords Index: MixSegment.hpp

**Source:** `third_party/cppjieba/include/cppjieba/MixSegment.hpp`
**Total Keywords:** 93

---


## A

### `and`

```

      // if mp Get a single one and it is not in userdict, collect it in sequence
      size_t j = i;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `assert`

```

#include <cassert>
#include "MPSegment.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## B

### `begin`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs, hmm);
    }
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `bool`

```
  }
  void Cut(const string& sentence, vector<string>& words, bool hmm) const {
    vector<Word> tmp;
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## C

### `CPPJIEBA_MIXSEGMENT_H`

```
#ifndef CPPJIEBA_MIXSEGMENT_H
#define CPPJIEBA_MIXSEGMENT_H
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `Cut`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `cassert`

```

#include <cassert>
#include "MPSegment.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `class`

```
namespace cppjieba {
class MixSegment: public SegmentTagged {
 public:
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `clear`

```
    }
    words.clear();
    words.reserve(wrs.size());
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `collect`

```

      // if mp Get a single one and it is not in userdict, collect it in sequence
      size_t j = i;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `const`

```
 public:
  MixSegment(const string& mpSegDict, const string& hmmSegDict, 
        const string& userDict = "") 
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `const_iterator`

```

  void Cut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res, bool hmm) const {
    if (!hmm) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `continue`

```
        res.push_back(words[i]);
        continue;
      }
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {
class MixSegment: public SegmentTagged {
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## D

### `DictTrie`

```
  }
  MixSegment(const DictTrie* dictTrie, const HMMModel* model) 
    : mpSeg_(dictTrie), hmmSeg_(model) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_MIXSEGMENT_H
#define CPPJIEBA_MIXSEGMENT_H

```

[↑ Back to docs](MixSegment_hpp_docs.md)


## E

### `end`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs, hmm);
    }
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](MixSegment_hpp_docs.md)


## F

### `for`

```
    hmmRes.reserve(end - begin);
    for (size_t i = 0; i < words.size(); i++) {
      //if mp Get a word, it's ok, put it into result
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## G

### `Get`

```
    Cut(sentence, tmp, hmm);
    GetStringsFromWords(tmp, words);
  }
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `GetDictTrie`

```

  const DictTrie* GetDictTrie() const {
    return mpSeg_.GetDictTrie();
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `GetStringsFromWords`

```
    Cut(sentence, tmp, hmm);
    GetStringsFromWords(tmp, words);
  }
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `GetWordsFromWordRanges`

```
    words.reserve(wrs.size());
    GetWordsFromWordRanges(sentence, wrs, words);
  }
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## H

### `HMMModel`

```
  }
  MixSegment(const DictTrie* dictTrie, const HMMModel* model) 
    : mpSeg_(dictTrie), hmmSeg_(model) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `HMMSegment`

```
#include "MPSegment.hpp"
#include "HMMSegment.hpp"
#include "limonp/StringUtil.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `HasNext`

```
    wrs.reserve(sentence.size() / 2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `hmm`

```
 public:
  MixSegment(const string& mpSegDict, const string& hmmSegDict, 
        const string& userDict = "") 
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `hpp`

```
#include <cassert>
#include "MPSegment.hpp"
#include "HMMSegment.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## I

### `IsUserDictSingleChineseWord`

```
      //if mp Get a word, it's ok, put it into result
      if (words[i].left != words[i].right || (words[i].left == words[i].right && mpSeg_.IsUserDi...
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `i`

```
#ifndef CPPJIEBA_MIXSEGMENT_H
#define CPPJIEBA_MIXSEGMENT_H
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_MIXSEGMENT_H
#define CPPJIEBA_MIXSEGMENT_H
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `include`

```

#include <cassert>
#include "MPSegment.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `into`

```
    for (size_t i = 0; i < words.size(); i++) {
      //if mp Get a word, it's ok, put it into result
      if (words[i].left != words[i].right || (wo...
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## J

### `jump`

```

      //let i jump over this piece
      i = j - 1;
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## L

### `LookupTag`

```

  string LookupTag(const string &str) const {
    return tagger_.LookupTag(str, *this);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `left`

```
      //if mp Get a word, it's ok, put it into result
      if (words[i].left != words[i].right || (words[i].left == words[i].right && mpSeg_.IsUserDi...
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `let`

```

      //let i jump over this piece
      i = j - 1;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `limonp`

```
#include "HMMSegment.hpp"
#include "limonp/StringUtil.hpp"
#include "PosTagger.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## M

### `MPSegment`

```
#include <cassert>
#include "MPSegment.hpp"
#include "HMMSegment.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `MixSegment`

```
namespace cppjieba {
class MixSegment: public SegmentTagged {
 public:
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `model`

```
  }
  MixSegment(const DictTrie* dictTrie, const HMMModel* model) 
    : mpSeg_(dictTrie), hmmSeg_(model) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## N

### `Next`

```
    wrs.reserve(sentence.size() / 2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `namespace`

```

namespace cppjieba {
class MixSegment: public SegmentTagged {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `not`

```

      // if mp Get a single one and it is not in userdict, collect it in sequence
      size_t j = i;
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## O

### `one`

```

      // if mp Get a single one and it is not in userdict, collect it in sequence
      size_t j = i;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `over`

```

      //let i jump over this piece
      i = j - 1;
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## P

### `PosTagger`

```
#include "limonp/StringUtil.hpp"
#include "PosTagger.hpp"

```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `PreFilter`

```
  void Cut(const string& sentence, vector<Word>& words, bool hmm = true) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range ra...
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `pair`

```

  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `piece`

```

      //let i jump over this piece
      i = j - 1;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `pre_filter`

```
  void Cut(const string& sentence, vector<Word>& words, bool hmm = true) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range ra...
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `private`

```

 private:
  MPSegment mpSeg_;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `public`

```
namespace cppjieba {
class MixSegment: public SegmentTagged {
 public:
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `push_back`

```
      if (words[i].left != words[i].right || (words[i].left == words[i].right && mpSeg_.IsUserDictSingleChineseWord(words[i].left->rune))) {
        r...
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `put`

```
    for (size_t i = 0; i < words.size(); i++) {
      //if mp Get a word, it's ok, put it into result
      if (words[i].left != words[i].right || (wo...
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## R

### `Range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `RuneStrArray`

```

  void Cut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res, bool hmm) const {
    if (!hmm) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `res`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size() / 2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `reserve`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size() / 2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `result`

```
    for (size_t i = 0; i < words.size(); i++) {
      //if mp Get a word, it's ok, put it into result
      if (words[i].left != words[i].right || (wo...
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `return`

```
      mpSeg_.Cut(begin, end, res);
      return;
    }
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `right`

```
      //if mp Get a word, it's ok, put it into result
      if (words[i].left != words[i].right || (words[i].left == words[i].right && mpSeg_.IsUserDi...
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `rune`

```
      //if mp Get a word, it's ok, put it into result
      if (words[i].left != words[i].right || (words[i].left == words[i].right && mpSeg_.IsUserDi...
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## S

### `SegmentTagged`

```
namespace cppjieba {
class MixSegment: public SegmentTagged {
 public:
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `StringUtil`

```
#include "HMMSegment.hpp"
#include "limonp/StringUtil.hpp"
#include "PosTagger.hpp"
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `sentence`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `sequence`

```

      // if mp Get a single one and it is not in userdict, collect it in sequence
      size_t j = i;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `single`

```

      // if mp Get a single one and it is not in userdict, collect it in sequence
      size_t j = i;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `size`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size() / 2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `size_t`

```
    hmmRes.reserve(end - begin);
    for (size_t i = 0; i < words.size(); i++) {
      //if mp Get a word, it's ok, put it into result
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `src`

```

  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `str`

```
 public:
  MixSegment(const string& mpSegDict, const string& hmmSegDict, 
        const string& userDict = "") 
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `string`

```
 public:
  MixSegment(const string& mpSegDict, const string& hmmSegDict, 
        const string& userDict = "") 
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `symbols_`

```
  void Cut(const string& sentence, vector<Word>& words, bool hmm = true) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range ra...
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## T

### `TODO`

```
      assert(j - 1 >= i);
      // TODO
      hmmSeg_.Cut(words[i].left, words[j - 1].left + 1, hmmRes);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `Tag`

```
#include "limonp/StringUtil.hpp"
#include "PosTagger.hpp"

```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `tagger_`

```
  bool Tag(const string& src, vector<pair<string, string> >& res) const {
    return tagger_.Tag(src, res, *this);
  }
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `the`

```

      // Cut the sequence with hmm
      assert(j - 1 >= i);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `this`

```

      //let i jump over this piece
      i = j - 1;
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `tmp`

```
  void Cut(const string& sentence, vector<string>& words, bool hmm) const {
    vector<Word> tmp;
    Cut(sentence, tmp, hmm);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `true`

```
  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
  }
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## U

### `userdict`

```

      // if mp Get a single one and it is not in userdict, collect it in sequence
      size_t j = i;
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## V

### `vars`

```

      //clear tmp vars
      hmmRes.clear();
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `vector`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `void`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](MixSegment_hpp_docs.md)


## W

### `Word`

```
  void Cut(const string& sentence, vector<string>& words, bool hmm) const {
    vector<Word> tmp;
    Cut(sentence, tmp, hmm);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `WordRange`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size() / 2);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `while`

```
    wrs.reserve(sentence.size() / 2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `with`

```

      // Cut the sequence with hmm
      assert(j - 1 >= i);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `word`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `words`

```

  void Cut(const string& sentence, vector<string>& words) const {
    Cut(sentence, words, true);
```

[↑ Back to docs](MixSegment_hpp_docs.md)

### `wrs`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size() / 2);
```

[↑ Back to docs](MixSegment_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
