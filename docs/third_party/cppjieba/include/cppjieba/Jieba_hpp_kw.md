# Keywords Index: Jieba.hpp

**Source:** `third_party/cppjieba/include/cppjieba/Jieba.hpp`
**Total Keywords:** 86

---


## A

### `and`

```
  
  // They share the same dict trie and model
  MPSegment mp_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)


## B

### `begin`

```
    string word;
    size_t begin;
    size_t end;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `bool`

```

  void Cut(const string& sentence, vector<string>& words, bool hmm = true) const {
    mix_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `buf`

```

  void LoadUserDict(const vector<string>& buf)  {
    dict_trie_.LoadUserDict(buf);
```

[↑ Back to docs](Jieba_hpp_docs.md)


## C

### `CPPJIEAB_JIEBA_H`

```
#ifndef CPPJIEAB_JIEBA_H
#define CPPJIEAB_JIEBA_H
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `Cut`

```

  void Cut(const string& sentence, vector<string>& words, bool hmm = true) const {
    mix_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `CutAll`

```
  }
  void CutAll(const string& sentence, vector<string>& words) const {
    full_seg_.Cut(sentence, words);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `CutForSearch`

```
  }
  void CutForSearch(const string& sentence, vector<string>& words, bool hmm = true) const {
    query_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `CutHMM`

```
  }
  void CutHMM(const string& sentence, vector<string>& words) const {
    hmm_seg_.Cut(sentence, words);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `CutSmall`

```
  }
  void CutSmall(const string& sentence, vector<string>& words, size_t max_word_len) const {
    mp_seg_.Cut(sentence, words, max_word_len);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `class`

```

class Jieba {
 public:
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `const`

```
 public:
  Jieba(const string& dict_path, 
        const string& model_path,
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](Jieba_hpp_docs.md)


## D

### `DeleteUserWord`

```

  bool DeleteUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    return dict_trie_.DeleteUserWord(word, tag);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `DictTrie`

```

  const DictTrie* GetDictTrie() const {
    return &dict_trie_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `define`

```
#ifndef CPPJIEAB_JIEBA_H
#define CPPJIEAB_JIEBA_H

```

[↑ Back to docs](Jieba_hpp_docs.md)

### `dict`

```
 public:
  Jieba(const string& dict_path, 
        const string& model_path,
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `dict_path`

```
 public:
  Jieba(const string& dict_path, 
        const string& model_path,
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `dict_trie_`

```
        const string& stopWordPath) 
    : dict_trie_(dict_path, user_dict_path),
      model_(model_path),
```

[↑ Back to docs](Jieba_hpp_docs.md)


## E

### `end`

```
    size_t begin;
    size_t end;
  }; // struct LocWord
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `endif`

```

#endif // CPPJIEAB_JIEBA_H

```

[↑ Back to docs](Jieba_hpp_docs.md)

### `extractor`

```
      query_seg_(&dict_trie_, &model_),
      extractor(&dict_trie_, &model_, idfPath, stopWordPath) {
  }
```

[↑ Back to docs](Jieba_hpp_docs.md)


## F

### `Find`

```
  
  bool Find(const string& word)
  {
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `FullSegment`

```
  MixSegment mix_seg_;
  FullSegment full_seg_;
  QuerySegment query_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `freq`

```

  bool InsertUserWord(const string& word,int freq, const string& tag = UNKNOWN_TAG) {
    return dict_trie_.InsertUserWord(word,freq, tag);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `full_seg_`

```
      mix_seg_(&dict_trie_, &model_),
      full_seg_(&dict_trie_),
      query_seg_(&dict_trie_, &model_),
```

[↑ Back to docs](Jieba_hpp_docs.md)


## G

### `GetDictTrie`

```

  const DictTrie* GetDictTrie() const {
    return &dict_trie_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `GetHMMModel`

```
  
  const HMMModel* GetHMMModel() const {
    return &model_;
```

[↑ Back to docs](Jieba_hpp_docs.md)


## H

### `HMMModel`

```
  
  const HMMModel* GetHMMModel() const {
    return &model_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `HMMSegment`

```
  MPSegment mp_seg_;
  HMMSegment hmm_seg_;
  MixSegment mix_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `hmm`

```
      mp_seg_(&dict_trie_),
      hmm_seg_(&model_),
      mix_seg_(&dict_trie_, &model_),
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `hmm_seg_`

```
      mp_seg_(&dict_trie_),
      hmm_seg_(&model_),
      mix_seg_(&dict_trie_, &model_),
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `hpp`

```

#include "QuerySegment.hpp"
#include "KeywordExtractor.hpp"
```

[↑ Back to docs](Jieba_hpp_docs.md)


## I

### `InsertUserWord`

```

  bool InsertUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    return dict_trie_.InsertUserWord(word, tag);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `IsAlpha`

```

  bool IsAlpha(const string &str) const {
      string tag = mix_seg_.LookupTag(str);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `IsPunch`

```

  bool IsPunch(const string &str) const { return mix_seg_.LookupTag(str) == POS_X; }

```

[↑ Back to docs](Jieba_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEAB_JIEBA_H
#define CPPJIEAB_JIEBA_H
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `include`

```

#include "QuerySegment.hpp"
#include "KeywordExtractor.hpp"
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `int`

```

  bool InsertUserWord(const string& word,int freq, const string& tag = UNKNOWN_TAG) {
    return dict_trie_.InsertUserWord(word,freq, tag);
```

[↑ Back to docs](Jieba_hpp_docs.md)


## J

### `Jieba`

```

class Jieba {
 public:
```

[↑ Back to docs](Jieba_hpp_docs.md)


## K

### `KeywordExtractor`

```
#include "QuerySegment.hpp"
#include "KeywordExtractor.hpp"

```

[↑ Back to docs](Jieba_hpp_docs.md)


## L

### `LoadUserDict`

```

  void LoadUserDict(const vector<string>& buf)  {
    dict_trie_.LoadUserDict(buf);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `LocWord`

```

  struct LocWord {
    string word;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `LookupTag`

```
  }
  string LookupTag(const string &str) const {
    return mix_seg_.LookupTag(str);
```

[↑ Back to docs](Jieba_hpp_docs.md)


## M

### `MPSegment`

```
  // They share the same dict trie and model
  MPSegment mp_seg_;
  HMMSegment hmm_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `MixSegment`

```
  HMMSegment hmm_seg_;
  MixSegment mix_seg_;
  FullSegment full_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `max_word_len`

```
  }
  void CutSmall(const string& sentence, vector<string>& words, size_t max_word_len) const {
    mp_seg_.Cut(sentence, words, max_word_len);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `mix_seg_`

```
      hmm_seg_(&model_),
      mix_seg_(&dict_trie_, &model_),
      full_seg_(&dict_trie_),
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `model`

```
  Jieba(const string& dict_path, 
        const string& model_path,
        const string& user_dict_path, 
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `model_`

```
  Jieba(const string& dict_path, 
        const string& model_path,
        const string& user_dict_path, 
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `model_path`

```
  Jieba(const string& dict_path, 
        const string& model_path,
        const string& user_dict_path, 
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `mp_seg_`

```
      model_(model_path),
      mp_seg_(&dict_trie_),
      hmm_seg_(&model_),
```

[↑ Back to docs](Jieba_hpp_docs.md)


## N

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](Jieba_hpp_docs.md)


## P

### `POS_ENG`

```
      string tag = mix_seg_.LookupTag(str);
      return tag == POS_ENG || tag == POS_M;
  }
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `POS_M`

```
      string tag = mix_seg_.LookupTag(str);
      return tag == POS_ENG || tag == POS_M;
  }
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `POS_X`

```

  bool IsPunch(const string &str) const { return mix_seg_.LookupTag(str) == POS_X; }

```

[↑ Back to docs](Jieba_hpp_docs.md)

### `pair`

```
  
  void Tag(const string& sentence, vector<pair<string, string> >& words) const {
    mix_seg_.Tag(sentence, words);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `path`

```
 public:
  Jieba(const string& dict_path, 
        const string& model_path,
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `private`

```

 private:
  DictTrie dict_trie_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `public`

```
class Jieba {
 public:
  Jieba(const string& dict_path, 
```

[↑ Back to docs](Jieba_hpp_docs.md)


## Q

### `QuerySegment`

```

#include "QuerySegment.hpp"
#include "KeywordExtractor.hpp"
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `query_seg_`

```
      full_seg_(&dict_trie_),
      query_seg_(&dict_trie_, &model_),
      extractor(&dict_trie_, &model_, idfPath, stopWordPath) {
```

[↑ Back to docs](Jieba_hpp_docs.md)


## R

### `ResetSeparators`

```

  void ResetSeparators(const string& s) {
    //TODO
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `return`

```
  string LookupTag(const string &str) const {
    return mix_seg_.LookupTag(str);
  }
```

[↑ Back to docs](Jieba_hpp_docs.md)


## S

### `same`

```
  
  // They share the same dict trie and model
  MPSegment mp_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `sentence`

```

  void Cut(const string& sentence, vector<string>& words, bool hmm = true) const {
    mix_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `set`

```

  void ResetSeparators(const string& s) {
    //TODO
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `share`

```
  
  // They share the same dict trie and model
  MPSegment mp_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `size_t`

```
    string word;
    size_t begin;
    size_t end;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `str`

```
 public:
  Jieba(const string& dict_path, 
        const string& model_path,
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `string`

```
 public:
  Jieba(const string& dict_path, 
        const string& model_path,
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `struct`

```

  struct LocWord {
    string word;
```

[↑ Back to docs](Jieba_hpp_docs.md)


## T

### `TODO`

```
  void ResetSeparators(const string& s) {
    //TODO
    mp_seg_.ResetSeparators(s);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `Tag`

```
  
  void Tag(const string& sentence, vector<pair<string, string> >& words) const {
    mix_seg_.Tag(sentence, words);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `They`

```
  
  // They share the same dict trie and model
  MPSegment mp_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `tag`

```
  bool IsAlpha(const string &str) const {
      string tag = mix_seg_.LookupTag(str);
      return tag == POS_ENG || tag == POS_M;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `the`

```
  
  // They share the same dict trie and model
  MPSegment mp_seg_;
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `trie`

```
        const string& stopWordPath) 
    : dict_trie_(dict_path, user_dict_path),
      model_(model_path),
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `true`

```

  void Cut(const string& sentence, vector<string>& words, bool hmm = true) const {
    mix_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)


## U

### `UNKNOWN_TAG`

```

  bool InsertUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    return dict_trie_.InsertUserWord(word, tag);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `user_dict_path`

```
        const string& model_path,
        const string& user_dict_path, 
        const string& idfPath, 
```

[↑ Back to docs](Jieba_hpp_docs.md)


## V

### `vector`

```

  void Cut(const string& sentence, vector<string>& words, bool hmm = true) const {
    mix_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `void`

```

  void Cut(const string& sentence, vector<string>& words, bool hmm = true) const {
    mix_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)


## W

### `Word`

```
        const string& idfPath, 
        const string& stopWordPath) 
    : dict_trie_(dict_path, user_dict_path),
```

[↑ Back to docs](Jieba_hpp_docs.md)

### `word`

```
#include "QuerySegment.hpp"
#include "KeywordExtractor.hpp"

```

[↑ Back to docs](Jieba_hpp_docs.md)

### `words`

```

  void Cut(const string& sentence, vector<string>& words, bool hmm = true) const {
    mix_seg_.Cut(sentence, words, hmm);
```

[↑ Back to docs](Jieba_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
