# Keywords Index: HMMSegment.hpp

**Source:** `third_party/cppjieba/include/cppjieba/HMMSegment.hpp`
**Total Keywords:** 86

---


## B

### `begin`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs);
    }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `bool`

```
  const HMMModel* model_;
  bool isNeedDestroy_;
}; // class HMMSegment
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `break`

```
          if (right != left) {
            break;
          }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## C

### `CPPJIBEA_HMMSEGMENT_H`

```
#ifndef CPPJIBEA_HMMSEGMENT_H
#define CPPJIBEA_HMMSEGMENT_H
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `Cut`

```

  void Cut(const string& sentence, 
        vector<string>& words) const {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `cassert`

```
#include <memory.h>
#include <cassert>
#include "HMMModel.hpp"
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `class`

```
namespace cppjieba {
class HMMSegment: public SegmentBase {
 public:
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `clear`

```
    }
    words.clear();
    words.reserve(wrs.size());
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `const`

```
 public:
  HMMSegment(const string& filePath)
  : model_(new HMMModel(filePath)), isNeedDestroy_(true) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `const_iterator`

```
  }
  void Cut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res) const {
    RuneStrArray::const_iterator ...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {
class HMMSegment: public SegmentBase {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## D

### `define`

```
#ifndef CPPJIBEA_HMMSEGMENT_H
#define CPPJIBEA_HMMSEGMENT_H

```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `delete`

```
    if (isNeedDestroy_) {
      delete model_;
    }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `double`

```
    size_t now, old, stat;
    double tmp, endE, endS;

```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## E

### `else`

```
        left = right;
      } else {
        right++;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `end`

```
      range = pre_filter.Next();
      Cut(range.begin, range.end, wrs);
    }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## F

### `false`

```
  HMMSegment(const HMMModel* model) 
  : model_(model), isNeedDestroy_(false) {
  }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `for`

```
    RuneStrArray::const_iterator right;
    for (size_t i = 0; i < status.size(); i++) {
      if (status[i] % 2) { //if (HMMModel::E == status[i] || ...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `fstream`

```
#include <iostream>
#include <fstream>
#include <memory.h>
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## G

### `GetEmitProb`

```
    for (size_t y = 0; y < Y; y++) {
      weight[0 + y * X] = model_->startProb[y] + model_->GetEmitProb(model_->emitProbVec[y], begin->rune, MIN_DOU...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `GetStringsFromWords`

```
    Cut(sentence, tmp);
    GetStringsFromWords(tmp, words);
  }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `GetWordsFromWordRanges`

```
    words.reserve(wrs.size());
    GetWordsFromWordRanges(sentence, wrs, words);
  }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## H

### `HMMModel`

```
#include <cassert>
#include "HMMModel.hpp"
#include "SegmentBase.hpp"
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `HMMSegment`

```
namespace cppjieba {
class HMMSegment: public SegmentBase {
 public:
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `HasNext`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `hpp`

```
#include <cassert>
#include "HMMModel.hpp"
#include "SegmentBase.hpp"
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## I

### `InternalCut`

```
        if (left != right) {
          InternalCut(left, right, res);
        }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIBEA_HMMSEGMENT_H
#define CPPJIBEA_HMMSEGMENT_H
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `include`

```

#include <iostream>
#include <fstream>
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `int`

```

    vector<int> path(XYSize);
    vector<double> weight(XYSize);
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `iostream`

```

#include <iostream>
#include <fstream>
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## L

### `left`

```
  void Cut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res) const {
    RuneStrArray::const_iterator left...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `letters`

```
 private:
  // sequential letters rule
  RuneStrArray::const_iterator SequentialLetterRule(RuneStrArray::const_iterator begin, RuneStrArray::const_ite...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## M

### `MIN_DOUBLE`

```
    for (size_t y = 0; y < Y; y++) {
      weight[0 + y * X] = model_->startProb[y] + model_->GetEmitProb(model_->emitProbVec[y], begin->rune, MIN_DOU...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `memory`

```
#include <fstream>
#include <memory.h>
#include <cassert>
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `model`

```
  HMMSegment(const string& filePath)
  : model_(new HMMModel(filePath)), isNeedDestroy_(true) {
  }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `model_`

```
  HMMSegment(const string& filePath)
  : model_(new HMMModel(filePath)), isNeedDestroy_(true) {
  }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## N

### `Next`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `NumbersRule`

```
          }
          right = NumbersRule(left, end);
          if (right != left) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `namespace`

```

namespace cppjieba {
class HMMSegment: public SegmentBase {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `new`

```
  HMMSegment(const string& filePath)
  : model_(new HMMModel(filePath)), isNeedDestroy_(true) {
  }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `now`

```
    size_t XYSize = X * Y;
    size_t now, old, stat;
    double tmp, endE, endS;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## O

### `old`

```
    size_t XYSize = X * Y;
    size_t now, old, stat;
    double tmp, endE, endS;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## P

### `PreFilter`

```
        vector<Word>& words) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `path`

```

    vector<int> path(XYSize);
    vector<double> weight(XYSize);
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `pre_filter`

```
        vector<Word>& words) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `private`

```
  }
 private:
  // sequential letters rule
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `public`

```
namespace cppjieba {
class HMMSegment: public SegmentBase {
 public:
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `push_back`

```
        WordRange wr(left, right - 1);
        res.push_back(wr);
        left = right;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## R

### `Range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `Rune`

```
  }
  void Cut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res) const {
    RuneStrArray::const_iterator ...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `RuneStrArray`

```
  }
  void Cut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res) const {
    RuneStrArray::const_iterator ...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `range`

```
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
    vector<WordRange> wrs;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `res`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `reserve`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `resize`

```

    status.resize(X);
    for (int x = X -1 ; x >= 0; x--) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `return`

```
    } else {
      return begin;
    }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `right`

```
    RuneStrArray::const_iterator left = begin;
    RuneStrArray::const_iterator right = begin;
    while (right != end) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `rule`

```
 private:
  // sequential letters rule
  RuneStrArray::const_iterator SequentialLetterRule(RuneStrArray::const_iterator begin, RuneStrArray::const_ite...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `rune`

```
    while (right != end) {
      if (right->rune < 0x80) {
        if (left != right) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## S

### `STATUS_SUM`

```
        vector<size_t>& status) const {
    size_t Y = HMMModel::STATUS_SUM;
    size_t X = end - begin;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `SegmentBase`

```
#include "HMMModel.hpp"
#include "SegmentBase.hpp"

```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `SequentialLetterRule`

```
        do {
          right = SequentialLetterRule(left, end);
          if (right != left) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `sentence`

```

  void Cut(const string& sentence, 
        vector<string>& words) const {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `sequential`

```
 private:
  // sequential letters rule
  RuneStrArray::const_iterator SequentialLetterRule(RuneStrArray::const_iterator begin, RuneStrArray::const_ite...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `size`

```
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `size_t`

```
  void InternalCut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res) const {
    vector<size_t> status;
  ...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `start`

```

    //start
    for (size_t y = 0; y < Y; y++) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `stat`

```
  void InternalCut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res) const {
    vector<size_t> status;
  ...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `status`

```
  void InternalCut(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end, vector<WordRange>& res) const {
    vector<size_t> status;
  ...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `string`

```
 public:
  HMMSegment(const string& filePath)
  : model_(new HMMModel(filePath)), isNeedDestroy_(true) {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `symbols_`

```
        vector<Word>& words) const {
    PreFilter pre_filter(symbols_, sentence);
    PreFilter::Range range;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## T

### `tmp`

```
        vector<string>& words) const {
    vector<Word> tmp;
    Cut(sentence, tmp);
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `true`

```
  HMMSegment(const string& filePath)
  : model_(new HMMModel(filePath)), isNeedDestroy_(true) {
  }
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## V

### `Viterbi`

```
    vector<size_t> status;
    Viterbi(begin, end, status);

```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `vector`

```
  void Cut(const string& sentence, 
        vector<string>& words) const {
    vector<Word> tmp;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `void`

```

  void Cut(const string& sentence, 
        vector<string>& words) const {
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## W

### `Word`

```
        vector<string>& words) const {
    vector<Word> tmp;
    Cut(sentence, tmp);
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `WordRange`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `warning`

```
        weight[now] = MIN_DOUBLE;
        path[now] = HMMModel::E; // warning
        emitProb = model_->GetEmitProb(model_->emitProbVec[y], (begin+x)...
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `weight`

```
    vector<int> path(XYSize);
    vector<double> weight(XYSize);

```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `while`

```
    wrs.reserve(sentence.size()/2);
    while (pre_filter.HasNext()) {
      range = pre_filter.Next();
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `words`

```
  void Cut(const string& sentence, 
        vector<string>& words) const {
    vector<Word> tmp;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)

### `wrs`

```
    PreFilter::Range range;
    vector<WordRange> wrs;
    wrs.reserve(sentence.size()/2);
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


## X

### `XYSize`

```

    size_t XYSize = X * Y;
    size_t now, old, stat;
```

[↑ Back to docs](HMMSegment_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
