# Keywords Index: KeywordExtractor.hpp

**Source:** `third_party/cppjieba/include/cppjieba/KeywordExtractor.hpp`
**Total Keywords:** 98

---


## A

### `assert`

```

    assert(lineno);
    idfAverage_ = idfSum / lineno;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `atof`

```
      }
      idf = atof(buf[1].c_str());
      idfMap_[buf[0]] = idf;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## B

### `begin`

```
    keywords.reserve(wordmap.size());
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
      unordered_map<s...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `bool`

```

  static bool Compare(const Word& lhs, const Word& rhs) {
    return lhs.weight > rhs.weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `buf`

```
    string line ;
    vector<string> buf;
    double idf = 0.0;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## C

### `CPPJIEBA_KEYWORD_EXTRACTOR_H`

```
#ifndef CPPJIEBA_KEYWORD_EXTRACTOR_H
#define CPPJIEBA_KEYWORD_EXTRACTOR_H
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `Compare`

```
    topN = min(topN, keywords.size());
    partial_sort(keywords.begin(), keywords.begin() + topN, keywords.end(), Compare);
    keywords.resize(topN)...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `Cut`

```
    vector<string> words;
    segment_.Cut(sentence, words);

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `c_str`

```
  void LoadIdfDict(const string& idfPath) {
    ifstream ifs(idfPath.c_str());
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `cit`

```
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
      unordered_map<string, double>::const_iterator cit = i...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `class`

```
/*utf8*/
class KeywordExtractor {
 public:
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `clear`

```

    keywords.clear();
    keywords.reserve(wordmap.size());
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `cmath`

```

#include <cmath>
#include <set>
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `const`

```

  KeywordExtractor(const string& dictPath, 
        const string& hmmFilePath, 
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `const_iterator`

```
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
      unordered_map<string, double>::const_iterator cit = i...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `continue`

```
      if (IsSingleWord(words[i]) || stopWords_.find(words[i]) != stopWords_.end()) {
        continue;
      }
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## D

### `DictTrie`

```
  }
  KeywordExtractor(const DictTrie* dictTrie, 
        const HMMModel* model,
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_KEYWORD_EXTRACTOR_H
#define CPPJIEBA_KEYWORD_EXTRACTOR_H

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `double`

```
    vector<size_t> offsets;
    double weight;
  }; // struct Word
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## E

### `ERROR`

```
    if (offset != sentence.size()) {
      XLOG(ERROR) << "words illegal";
      return;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `Extract`

```
/*utf8*/
class KeywordExtractor {
 public:
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `else`

```
        itr->second.weight *= cit->second;
      } else {
        itr->second.weight *= idfAverage_;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `empty`

```
      buf.clear();
      if (line.empty()) {
        XLOG(ERROR) << "lineno: " << lineno << " empty. skipped.";
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `end`

```
      offset += words[i].size();
      if (IsSingleWord(words[i]) || stopWords_.find(words[i]) != stopWords_.end()) {
        continue;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## F

### `failed`

```
    ifstream ifs(idfPath.c_str());
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
    string line ;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `find`

```
      offset += words[i].size();
      if (IsSingleWord(words[i]) || stopWords_.find(words[i]) != stopWords_.end()) {
        continue;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `first`

```
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
      unordered_map<string, double>::const_iterator cit = i...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `for`

```
    Extract(sentence, topWords, topN);
    for (size_t i = 0; i < topWords.size(); i++) {
      keywords.push_back(topWords[i].word);
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## G

### `getline`

```
    size_t lineno = 0;
    for (; getline(ifs, line); lineno++) {
      buf.clear();
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## H

### `HMMModel`

```
  KeywordExtractor(const DictTrie* dictTrie, 
        const HMMModel* model,
        const string& idfPath, 
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `hpp`

```
#include <set>
#include "MixSegment.hpp"

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## I

### `IsSingleWord`

```
      offset += words[i].size();
      if (IsSingleWord(words[i]) || stopWords_.find(words[i]) != stopWords_.end()) {
        continue;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `idf`

```
        const string& hmmFilePath, 
        const string& idfPath, 
        const string& stopWordPath, 
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_KEYWORD_EXTRACTOR_H
#define CPPJIEBA_KEYWORD_EXTRACTOR_H
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `ifs`

```
  void LoadIdfDict(const string& idfPath) {
    ifstream ifs(idfPath.c_str());
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `ifstream`

```
  void LoadIdfDict(const string& idfPath) {
    ifstream ifs(idfPath.c_str());
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `illegal`

```
    if (offset != sentence.size()) {
      XLOG(ERROR) << "words illegal";
      return;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `include`

```

#include <cmath>
#include <set>
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `inline`

```

inline ostream& operator << (ostream& os, const KeywordExtractor::Word& word) {
  return os << "{\"word\": \"" << word.word << "\", \"offset\": " << ...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `insert`

```
    while (getline(ifs, line)) {
      stopWords_.insert(line);
    }
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `is_open`

```
    ifstream ifs(idfPath.c_str());
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
    string line ;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `iterator`

```
    keywords.reserve(wordmap.size());
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
      unordered_map<s...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `itr`

```
    keywords.reserve(wordmap.size());
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
      unordered_map<s...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## K

### `KeywordExtractor`

```
/*utf8*/
class KeywordExtractor {
 public:
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `keywords`

```

  void Extract(const string& sentence, vector<string>& keywords, size_t topN) const {
    vector<Word> topWords;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## L

### `LoadIdfDict`

```
    : segment_(dictPath, hmmFilePath, userDict) {
    LoadIdfDict(idfPath);
    LoadStopWordDict(stopWordPath);
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `LoadStopWordDict`

```
    LoadIdfDict(idfPath);
    LoadStopWordDict(stopWordPath);
  }
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `lhs`

```

  static bool Compare(const Word& lhs, const Word& rhs) {
    return lhs.weight > rhs.weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `limonp`

```

using namespace limonp;
using namespace std;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `line`

```
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
    string line ;
    vector<string> buf;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `lineno`

```
    double idfSum = 0.0;
    size_t lineno = 0;
    for (; getline(ifs, line); lineno++) {
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## M

### `MixSegment`

```
#include <set>
#include "MixSegment.hpp"

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `map`

```

    map<string, Word> wordmap;
    size_t offset = 0;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `min`

```
    }
    topN = min(topN, keywords.size());
    partial_sort(keywords.begin(), keywords.begin() + topN, keywords.end(), Compare);
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `model`

```
  KeywordExtractor(const DictTrie* dictTrie, 
        const HMMModel* model,
        const string& idfPath, 
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## N

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## O

### `offset`

```
    string word;
    vector<size_t> offsets;
    double weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `offsets`

```
    string word;
    vector<size_t> offsets;
    double weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `open`

```
    ifstream ifs(idfPath.c_str());
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
    string line ;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `operator`

```

inline ostream& operator << (ostream& os, const KeywordExtractor::Word& word) {
  return os << "{\"word\": \"" << word.word << "\", \"offset\": " << ...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `ostream`

```

inline ostream& operator << (ostream& os, const KeywordExtractor::Word& word) {
  return os << "{\"word\": \"" << word.word << "\", \"offset\": " << ...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## P

### `pair`

```

  void Extract(const string& sentence, vector<pair<string, double> >& keywords, size_t topN) const {
    vector<Word> topWords;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `partial_sort`

```
    topN = min(topN, keywords.size());
    partial_sort(keywords.begin(), keywords.begin() + topN, keywords.end(), Compare);
    keywords.resize(topN)...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `private`

```
  }
 private:
  void LoadIdfDict(const string& idfPath) {
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `public`

```
class KeywordExtractor {
 public:
  struct Word {
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `push_back`

```
    for (size_t i = 0; i < topWords.size(); i++) {
      keywords.push_back(topWords[i].word);
    }
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## R

### `reserve`

```
    keywords.clear();
    keywords.reserve(wordmap.size());
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `resize`

```
    partial_sort(keywords.begin(), keywords.begin() + topN, keywords.end(), Compare);
    keywords.resize(topN);
  }
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `return`

```
      XLOG(ERROR) << "words illegal";
      return;
    }
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `rhs`

```

  static bool Compare(const Word& lhs, const Word& rhs) {
    return lhs.weight > rhs.weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## S

### `Split`

```
      }
      Split(line, buf, " ");
      if (buf.size() != 2) {
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `second`

```
      if (cit != idfMap_.end()) {
        itr->second.weight *= cit->second;
      } else {
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `segment_`

```
        const string& userDict = "") 
    : segment_(dictPath, hmmFilePath, userDict) {
    LoadIdfDict(idfPath);
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `sentence`

```

  void Extract(const string& sentence, vector<string>& keywords, size_t topN) const {
    vector<Word> topWords;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `set`

```
#include <cmath>
#include <set>
#include "MixSegment.hpp"
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `size`

```
    string word;
    vector<size_t> offsets;
    double weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `size_t`

```
    string word;
    vector<size_t> offsets;
    double weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `skipped`

```
      if (line.empty()) {
        XLOG(ERROR) << "lineno: " << lineno << " empty. skipped.";
        continue;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `static`

```

  static bool Compare(const Word& lhs, const Word& rhs) {
    return lhs.weight > rhs.weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `std`

```
using namespace limonp;
using namespace std;

```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `string`

```
  struct Word {
    string word;
    vector<size_t> offsets;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `struct`

```
 public:
  struct Word {
    string word;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## U

### `unordered_map`

```
    for (map<string, Word>::iterator itr = wordmap.begin(); itr != wordmap.end(); ++itr) {
      unordered_map<string, double>::const_iterator cit = i...
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `unordered_set`

```

  unordered_set<string> stopWords_;
}; // class KeywordExtractor
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `using`

```

using namespace limonp;
using namespace std;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `utf8`

```

/*utf8*/
class KeywordExtractor {
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## V

### `vector`

```
    string word;
    vector<size_t> offsets;
    double weight;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `void`

```

  void Extract(const string& sentence, vector<string>& keywords, size_t topN) const {
    vector<Word> topWords;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## W

### `Word`

```
 public:
  struct Word {
    string word;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `weight`

```
    vector<size_t> offsets;
    double weight;
  }; // struct Word
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `while`

```
    string line ;
    while (getline(ifs, line)) {
      stopWords_.insert(line);
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `word`

```
/*utf8*/
class KeywordExtractor {
 public:
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `wordmap`

```

    map<string, Word> wordmap;
    size_t offset = 0;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `words`

```

  void Extract(const string& sentence, vector<string>& keywords, size_t topN) const {
    vector<Word> topWords;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


## X

### `XCHECK`

```
    ifstream ifs(idfPath.c_str());
    XCHECK(ifs.is_open()) << "open " << idfPath << " failed";
    string line ;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)

### `XLOG`

```
    if (offset != sentence.size()) {
      XLOG(ERROR) << "words illegal";
      return;
```

[↑ Back to docs](KeywordExtractor_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
