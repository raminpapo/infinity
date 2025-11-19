# Keywords Index: DictTrie.hpp

**Source:** `third_party/cppjieba/include/cppjieba/DictTrie.hpp`
**Total Keywords:** 152

---


## A

### `active_node_infos_`

```
    }
    active_node_infos_.push_back(node_info);
    trie_->InsertNode(node_info.word, &active_node_infos_.back());
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `assert`

```
          int freq = atoi(buf[1].c_str());
          assert(freq_sum_ > 0.0);
          double weight = log(1.0 * freq / freq_sum_);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `atof`

```
            buf[0], 
            atof(buf[1].c_str()), 
            buf[2]);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `atoi`

```
        } else if (buf.size() == 3) {
          int freq = atoi(buf[1].c_str());
          assert(freq_sum_ > 0.0);
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## B

### `back`

```
    }
    active_node_infos_.push_back(node_info);
    trie_->InsertNode(node_info.word, &active_node_infos_.back());
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `begin`

```
  
  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    return trie_->Find(begin, end);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `bool`

```

  bool InsertUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    DictUnit node_info;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `break`

```
       user_word_default_weight_ = min_weight_;
       break;
     case WordWeightMedian:
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `buf`

```
  void InserUserDictNode(const string& line) {
    vector<string> buf;
    DictUnit node_info;
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## C

### `CPPJIEBA_DICT_TRIE_HPP`

```
#ifndef CPPJIEBA_DICT_TRIE_HPP
#define CPPJIEBA_DICT_TRIE_HPP
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `CalcFreqSum`

```
    LoadDict(dict_path);
    freq_sum_ = CalcFreqSum(static_node_infos_);
    CalculateWeight(static_node_infos_, freq_sum_);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `CalculateWeight`

```
    freq_sum_ = CalcFreqSum(static_node_infos_);
    CalculateWeight(static_node_infos_, freq_sum_);
    SetStaticWordWeights(user_word_weight_opt);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `CreateTrie`

```
    Shrink(static_node_infos_);
    CreateTrie(static_node_infos_);
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `c_str`

```
        } else if (buf.size() == 3) {
          int freq = atoi(buf[1].c_str());
          assert(freq_sum_ > 0.0);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `case`

```
    switch (option) {
     case WordWeightMin:
       user_word_default_weight_ = min_weight_;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `char`

```
const size_t DICT_COLUMN_NUM = 3;
const char* const UNKNOWN_TAG = "";

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `class`

```

class DictTrie {
 public:
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `cmath`

```
#include <stdint.h>
#include <cmath>
#include <limits>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `const`

```

const double MIN_DOUBLE = -3.14e+100;
const double MAX_DOUBLE = 3.14e+100;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `const_iterator`

```
  
  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    return trie_->Find(begin, end);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `continue`

```
        if (line.size() == 0) {
          continue;
        }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `cstdlib`

```
#include <cstring>
#include <cstdlib>
#include <stdint.h>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `cstring`

```
#include <string>
#include <cstring>
#include <cstdlib>
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## D

### `DICT_COLUMN_NUM`

```
const double MAX_DOUBLE = 3.14e+100;
const size_t DICT_COLUMN_NUM = 3;
const char* const UNKNOWN_TAG = "";
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `Dag`

```
        RuneStrArray::const_iterator end, 
        vector<struct Dag>&res,
        size_t max_word_len = MAX_WORD_LENGTH) const {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `Decode`

```
    RuneStrArray runes;
    if (!DecodeRunesInString(word, runes))
    {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `DecodeRunesInString`

```
    RuneStrArray runes;
    if (!DecodeRunesInString(word, runes))
    {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `DeleteNode`

```
    }
    trie_->DeleteNode(node_info.word, &node_info);
    return true;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `DeleteUserWord`

```

  bool DeleteUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    DictUnit node_info;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `DictTrie`

```

class DictTrie {
 public:
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `DictUnit`

```
  bool InsertUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    DictUnit node_info;
    if (!MakeNodeInfo(node_info, word, user_word_...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `default`

```
    DictUnit node_info;
    if (!MakeNodeInfo(node_info, word, user_word_default_weight_, tag)) {
      return false;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_DICT_TRIE_HPP
#define CPPJIEBA_DICT_TRIE_HPP

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `delete`

```
  ~DictTrie() {
    delete trie_;
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `deque`

```
  vector<DictUnit> static_node_infos_;
  deque<DictUnit> active_node_infos_; // must not be vector
  Trie * trie_;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `dict_path`

```

  DictTrie(const string& dict_path, const string& user_dict_paths = "", UserWordWeightOption user_word_weight_opt = WordWeightMedian) {
    Init(dict...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `double`

```

const double MIN_DOUBLE = -3.14e+100;
const double MAX_DOUBLE = 3.14e+100;
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## E

### `ERROR`

```
    {
      XLOG(ERROR) << "Decode failed.";
    }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `else`

```
    }
    else
    {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `empty`

```
  void SetStaticWordWeights(UserWordWeightOption option) {
    XCHECK(!static_node_infos_.empty());
    vector<DictUnit> x = static_node_infos_;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `end`

```
  
  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    return trie_->Find(begin, end);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `enum`

```
 public:
  enum UserWordWeightOption {
    WordWeightMin,
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## F

### `Find`

```
  
  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    return trie_->Find(begin, end);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `failed`

```
    {
      XLOG(ERROR) << "Decode failed.";
    }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `false`

```
    if (!MakeNodeInfo(node_info, word, user_word_default_weight_, tag)) {
      return false;
    }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `files`

```
  void LoadUserDict(const string& filePaths) {
    vector<string> files = limonp::Split(filePaths, "|;");
    size_t lineno = 0;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `for`

```
  void LoadUserDict(const vector<string>& buf) {
    for (size_t i = 0; i < buf.size(); i++) {
      InserUserDictNode(buf[i]);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `freq`

```

  bool InsertUserWord(const string& word,int freq, const string& tag = UNKNOWN_TAG) {
    DictUnit node_info;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `freq_sum_`

```
    DictUnit node_info;
    double weight = freq ? log(1.0 * freq / freq_sum_) : user_word_default_weight_ ;
    if (!MakeNodeInfo(node_info, word, we...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `fstream`

```
#include <iostream>
#include <fstream>
#include <map>
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## G

### `GetMinWeight`

```

  double GetMinWeight() const {
    return min_weight_;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `getline`

```
      
      for (; getline(ifs, line); lineno++) {
        if (line.size() == 0) {
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## H

### `hpp`

```
#include <limits>
#include "limonp/StringUtil.hpp"
#include "limonp/Logging.hpp"
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## I

### `Init`

```
  DictTrie(const string& dict_path, const string& user_dict_paths = "", UserWordWeightOption user_word_weight_opt = WordWeightMedian) {
    Init(dict_...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `InserUserDictNode`

```

  void InserUserDictNode(const string& line) {
    vector<string> buf;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `InsertNode`

```
    active_node_infos_.push_back(node_info);
    trie_->InsertNode(node_info.word, &active_node_infos_.back());
    return true;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `InsertUserWord`

```

  bool InsertUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    DictUnit node_info;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `IsIn`

```
  bool IsUserDictSingleChineseWord(const Rune& word) const {
    return IsIn(user_dict_single_chinese_word_, word);
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `IsUserDictSingleChineseWord`

```

  bool IsUserDictSingleChineseWord(const Rune& word) const {
    return IsIn(user_dict_single_chinese_word_, word);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_DICT_TRIE_HPP
#define CPPJIEBA_DICT_TRIE_HPP
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `ifs`

```
    for (size_t i = 0; i < files.size(); i++) {
      ifstream ifs(files[i].c_str());
      XCHECK(ifs.is_open()) << "open " << files[i] << " failed";...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `ifstream`

```
    for (size_t i = 0; i < files.size(); i++) {
      ifstream ifs(files[i].c_str());
      XCHECK(ifs.is_open()) << "open " << files[i] << " failed";...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `illegal`

```
      Split(line, buf, " ");
      XCHECK(buf.size() == DICT_COLUMN_NUM) << "split result illegal, line:" << line;
      MakeNodeInfo(node_info, 
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `include`

```

#include <iostream>
#include <fstream>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `insert`

```
        if (node_info.word.size() == 1) {
          user_dict_single_chinese_word_.insert(node_info.word[0]);
        }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `int`

```
#include <cstdlib>
#include <stdint.h>
#include <cmath>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `iostream`

```

#include <iostream>
#include <fstream>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `is_open`

```
      ifstream ifs(files[i].c_str());
      XCHECK(ifs.is_open()) << "open " << files[i] << " failed"; 
      string line;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `iter`

```
  
  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    return trie_->Find(begin, end);
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## L

### `LoadDict`

```
  void Init(const string& dict_path, const string& user_dict_paths, UserWordWeightOption user_word_weight_opt) {
    LoadDict(dict_path);
    freq_sum...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `LoadUserDict`

```
  
  void LoadUserDict(const vector<string>& buf) {
    for (size_t i = 0; i < buf.size(); i++) {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `Logging`

```
#include "limonp/StringUtil.hpp"
#include "limonp/Logging.hpp"
#include "Unicode.hpp"
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `lhs`

```

  static bool WeightCompare(const DictUnit& lhs, const DictUnit& rhs) {
    return lhs.weight < rhs.weight;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `limits`

```
#include <cmath>
#include <limits>
#include "limonp/StringUtil.hpp"
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `limonp`

```
#include <limits>
#include "limonp/StringUtil.hpp"
#include "limonp/Logging.hpp"
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `line`

```

  void InserUserDictNode(const string& line) {
    vector<string> buf;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `lineno`

```
    vector<string> files = limonp::Split(filePaths, "|;");
    size_t lineno = 0;
    for (size_t i = 0; i < files.size(); i++) {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `log`

```
    DictUnit node_info;
    double weight = freq ? log(1.0 * freq / freq_sum_) : user_word_default_weight_ ;
    if (!MakeNodeInfo(node_info, word, we...
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## M

### `MAX_DOUBLE`

```
const double MIN_DOUBLE = -3.14e+100;
const double MAX_DOUBLE = 3.14e+100;
const size_t DICT_COLUMN_NUM = 3;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `MAX_WORD_LENGTH`

```
        vector<struct Dag>&res,
        size_t max_word_len = MAX_WORD_LENGTH) const {
    trie_->Find(begin, end, res, max_word_len);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `MIN_DOUBLE`

```

const double MIN_DOUBLE = -3.14e+100;
const double MAX_DOUBLE = 3.14e+100;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `MakeNodeInfo`

```
    DictUnit node_info;
    if (!MakeNodeInfo(node_info, word, user_word_default_weight_, tag)) {
      return false;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `map`

```
#include <fstream>
#include <map>
#include <string>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `max_weight_`

```
    min_weight_ = x[0].weight;
    max_weight_ = x[x.size() - 1].weight;
    median_weight_ = x[x.size() / 2].weight;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `max_word_len`

```
        vector<struct Dag>&res,
        size_t max_word_len = MAX_WORD_LENGTH) const {
    trie_->Find(begin, end, res, max_word_len);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `median_weight_`

```
    max_weight_ = x[x.size() - 1].weight;
    median_weight_ = x[x.size() / 2].weight;
    switch (option) {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `min_weight_`

```
  double GetMinWeight() const {
    return min_weight_;
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `must`

```
  vector<DictUnit> static_node_infos_;
  deque<DictUnit> active_node_infos_; // must not be vector
  Trie * trie_;
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## N

### `NULL`

```
  {
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `new`

```

    trie_ = new Trie(words, valuePointers);
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `node_info`

```
  bool InsertUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    DictUnit node_info;
    if (!MakeNodeInfo(node_info, word, user_word_...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `node_infos`

```
    }
    active_node_infos_.push_back(node_info);
    trie_->InsertNode(node_info.word, &active_node_infos_.back());
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `not`

```
  vector<DictUnit> static_node_infos_;
  deque<DictUnit> active_node_infos_; // must not be vector
  Trie * trie_;
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## O

### `open`

```
      ifstream ifs(files[i].c_str());
      XCHECK(ifs.is_open()) << "open " << files[i] << " failed"; 
      string line;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `option`

```

  void SetStaticWordWeights(UserWordWeightOption option) {
    XCHECK(!static_node_infos_.empty());
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## P

### `private`

```

 private:
  void Init(const string& dict_path, const string& user_dict_paths, UserWordWeightOption user_word_weight_opt) {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `public`

```
class DictTrie {
 public:
  enum UserWordWeightOption {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `push_back`

```
    }
    active_node_infos_.push_back(node_info);
    trie_->InsertNode(node_info.word, &active_node_infos_.back());
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## R

### `Rune`

```
  
  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    return trie_->Find(begin, end);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `RuneStrArray`

```
  
  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    return trie_->Find(begin, end);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `res`

```
        RuneStrArray::const_iterator end, 
        vector<struct Dag>&res,
        size_t max_word_len = MAX_WORD_LENGTH) const {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `result`

```
      Split(line, buf, " ");
      XCHECK(buf.size() == DICT_COLUMN_NUM) << "split result illegal, line:" << line;
      MakeNodeInfo(node_info, 
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `return`

```
    if (!MakeNodeInfo(node_info, word, user_word_default_weight_, tag)) {
      return false;
    }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `rhs`

```

  static bool WeightCompare(const DictUnit& lhs, const DictUnit& rhs) {
    return lhs.weight < rhs.weight;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `runes`

```
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
    if (!DecodeRunesInString(word, runes))
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## S

### `SetStaticWordWeights`

```
    CalculateWeight(static_node_infos_, freq_sum_);
    SetStaticWordWeights(user_word_weight_opt);

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `Shrink`

```
    }
    Shrink(static_node_infos_);
    CreateTrie(static_node_infos_);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `Split`

```
    DictUnit node_info;
    Split(line, buf, " ");
    if(buf.size() == 1){
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `StringUtil`

```
#include <limits>
#include "limonp/StringUtil.hpp"
#include "limonp/Logging.hpp"
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `set`

```

   void LoadUserDict(const set<string>& buf) {
    std::set<string>::const_iterator iter;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `size`

```
const double MAX_DOUBLE = 3.14e+100;
const size_t DICT_COLUMN_NUM = 3;
const char* const UNKNOWN_TAG = "";
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `size_t`

```
const double MAX_DOUBLE = 3.14e+100;
const size_t DICT_COLUMN_NUM = 3;
const char* const UNKNOWN_TAG = "";
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `sort`

```
    vector<DictUnit> x = static_node_infos_;
    sort(x.begin(), x.end(), WeightCompare);
    min_weight_ = x[0].weight;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `split`

```
      Split(line, buf, " ");
      XCHECK(buf.size() == DICT_COLUMN_NUM) << "split result illegal, line:" << line;
      MakeNodeInfo(node_info, 
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `static`

```
        }
        static_node_infos_.push_back(node_info);
        if (node_info.word.size() == 1) {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `static_node_infos_`

```
        }
        static_node_infos_.push_back(node_info);
        if (node_info.word.size() == 1) {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `std`

```
#include <cstring>
#include <cstdlib>
#include <stdint.h>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `stdint`

```
#include <cstdlib>
#include <stdint.h>
#include <cmath>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `string`

```
#include <map>
#include <string>
#include <cstring>
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `struct`

```
        RuneStrArray::const_iterator end, 
        vector<struct Dag>&res,
        size_t max_word_len = MAX_WORD_LENGTH) const {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `sum`

```
    DictUnit node_info;
    double weight = freq ? log(1.0 * freq / freq_sum_) : user_word_default_weight_ ;
    if (!MakeNodeInfo(node_info, word, we...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `swap`

```
  void Shrink(vector<DictUnit>& units) const {
    vector<DictUnit>(units.begin(), units.end()).swap(units);
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `switch`

```
    median_weight_ = x[x.size() / 2].weight;
    switch (option) {
     case WordWeightMin:
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## T

### `Trie`

```
#include "Unicode.hpp"
#include "Trie.hpp"

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `tag`

```

  bool InsertUserWord(const string& word, const string& tag = UNKNOWN_TAG) {
    DictUnit node_info;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `tmp`

```
  {
    const DictUnit *tmp = NULL;
    RuneStrArray runes;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `trie_`

```
  ~DictTrie() {
    delete trie_;
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `true`

```
    trie_->InsertNode(node_info.word, &active_node_infos_.back());
    return true;
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## U

### `UNKNOWN_TAG`

```
const size_t DICT_COLUMN_NUM = 3;
const char* const UNKNOWN_TAG = "";

```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `Unicode`

```
#include "limonp/Logging.hpp"
#include "Unicode.hpp"
#include "Trie.hpp"
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `UserWordWeightOption`

```
 public:
  enum UserWordWeightOption {
    WordWeightMin,
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `units`

```

  void Shrink(vector<DictUnit>& units) const {
    vector<DictUnit>(units.begin(), units.end()).swap(units);
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `unordered_set`

```
  double user_word_default_weight_;
  unordered_set<Rune> user_dict_single_chinese_word_;
};
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `user_dict_paths`

```

  DictTrie(const string& dict_path, const string& user_dict_paths = "", UserWordWeightOption user_word_weight_opt = WordWeightMedian) {
    Init(dict...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `user_dict_single_chinese_word_`

```
  bool IsUserDictSingleChineseWord(const Rune& word) const {
    return IsIn(user_dict_single_chinese_word_, word);
  }
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `user_word_default_weight_`

```
    DictUnit node_info;
    if (!MakeNodeInfo(node_info, word, user_word_default_weight_, tag)) {
      return false;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `user_word_weight_opt`

```

  DictTrie(const string& dict_path, const string& user_dict_paths = "", UserWordWeightOption user_word_weight_opt = WordWeightMedian) {
    Init(dict...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `using`

```

using namespace limonp;

```

[↑ Back to docs](DictTrie_hpp_docs.md)


## V

### `vector`

```
        RuneStrArray::const_iterator end, 
        vector<struct Dag>&res,
        size_t max_word_len = MAX_WORD_LENGTH) const {
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `void`

```

  void Find(RuneStrArray::const_iterator begin, 
        RuneStrArray::const_iterator end, 
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## W

### `WeightCompare`

```

  static bool WeightCompare(const DictUnit& lhs, const DictUnit& rhs) {
    return lhs.weight < rhs.weight;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `WordWeightMax`

```
    WordWeightMedian,
    WordWeightMax,
  }; // enum UserWordWeightOption
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `WordWeightMedian`

```
    WordWeightMin,
    WordWeightMedian,
    WordWeightMax,
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `WordWeightMin`

```
  enum UserWordWeightOption {
    WordWeightMin,
    WordWeightMedian,
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `weight`

```

  DictTrie(const string& dict_path, const string& user_dict_paths = "", UserWordWeightOption user_word_weight_opt = WordWeightMedian) {
    Init(dict...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `word`

```

  DictTrie(const string& dict_path, const string& user_dict_paths = "", UserWordWeightOption user_word_weight_opt = WordWeightMedian) {
    Init(dict...
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `words`

```
    assert(dictUnits.size());
    vector<Unicode> words;
    vector<const DictUnit*> valuePointers;
```

[↑ Back to docs](DictTrie_hpp_docs.md)


## X

### `XCHECK`

```
      ifstream ifs(files[i].c_str());
      XCHECK(ifs.is_open()) << "open " << files[i] << " failed"; 
      string line;
```

[↑ Back to docs](DictTrie_hpp_docs.md)

### `XLOG`

```
    {
      XLOG(ERROR) << "Decode failed.";
    }
```

[↑ Back to docs](DictTrie_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
