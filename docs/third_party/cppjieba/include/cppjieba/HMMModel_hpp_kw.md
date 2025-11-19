# Keywords Index: HMMModel.hpp

**Source:** `third_party/cppjieba/include/cppjieba/HMMModel.hpp`
**Total Keywords:** 73

---


## A

### `atof`

```
    for (size_t j = 0; j< tmp.size(); j++) {
      startProb[j] = atof(tmp[j].c_str());
    }
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## B

### `bool`

```
  }
  bool GetLine(ifstream& ifile, string& line) {
    while (getline(ifile, line)) {
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## C

### `CPPJIEBA_HMMMODEL_H`

```
#ifndef CPPJIEBA_HMMMODEL_H
#define CPPJIEBA_HMMMODEL_H
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `c_str`

```
  void LoadModel(const string& filePath) {
    ifstream ifile(filePath.c_str());
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `char`

```

  char statMap[STATUS_SUM];
  double startProb[STATUS_SUM];
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `cit`

```
        double defVal)const {
    EmitProbMap::const_iterator cit = ptMp->find(key);
    if (cit == ptMp->end()) {
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `const`

```

  HMMModel(const string& modelPath) {
    memset(startProb, 0, sizeof(startProb));
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `const_iterator`

```
        double defVal)const {
    EmitProbMap::const_iterator cit = ptMp->find(key);
    if (cit == ptMp->end()) {
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `continue`

```
      if (line.empty()) {
        continue;
      }
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](HMMModel_hpp_docs.md)


## D

### `DecodeRunesInString`

```
      }
      if (!DecodeRunesInString(tmp2[0], unicode) || unicode.size() != 1) {
        XLOG(ERROR) << "TransCode failed.";
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_HMMMODEL_H
#define CPPJIEBA_HMMMODEL_H

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `double`

```
using namespace limonp;
typedef unordered_map<Rune, double> EmitProbMap;

```

[↑ Back to docs](HMMModel_hpp_docs.md)


## E

### `ERROR`

```
      if (2 != tmp2.size()) {
        XLOG(ERROR) << "emitProb illegal.";
        return false;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `EmitProbMap`

```
using namespace limonp;
typedef unordered_map<Rune, double> EmitProbMap;

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `empty`

```
      Trim(line);
      if (line.empty()) {
        continue;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `end`

```
    EmitProbMap::const_iterator cit = ptMp->find(key);
    if (cit == ptMp->end()) {
      return defVal;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `enum`

```
   * */
  enum {B = 0, E = 1, M = 2, S = 3, STATUS_SUM = 4};

```

[↑ Back to docs](HMMModel_hpp_docs.md)


## F

### `failed`

```
    ifstream ifile(filePath.c_str());
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
    string line;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `false`

```
    }
    return false;
  }
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `find`

```
        double defVal)const {
    EmitProbMap::const_iterator cit = ptMp->find(key);
    if (cit == ptMp->end()) {
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `for`

```
    XCHECK(tmp.size() == STATUS_SUM);
    for (size_t j = 0; j< tmp.size(); j++) {
      startProb[j] = atof(tmp[j].c_str());
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## G

### `GetEmitProb`

```
  }
  double GetEmitProb(const EmitProbMap* ptMp, Rune key, 
        double defVal)const {
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `GetLine`

```
    //Load startProb
    XCHECK(GetLine(ifile, line));
    Split(line, tmp, " ");
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `getline`

```
  bool GetLine(ifstream& ifile, string& line) {
    while (getline(ifile, line)) {
      Trim(line);
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## H

### `HMMModel`

```

struct HMMModel {
  /*
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `hpp`

```

#include "limonp/StringUtil.hpp"
#include "Trie.hpp"
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## I

### `ifile`

```
  void LoadModel(const string& filePath) {
    ifstream ifile(filePath.c_str());
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_HMMMODEL_H
#define CPPJIEBA_HMMMODEL_H
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `ifstream`

```
  void LoadModel(const string& filePath) {
    ifstream ifile(filePath.c_str());
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `illegal`

```
      if (2 != tmp2.size()) {
        XLOG(ERROR) << "emitProb illegal.";
        return false;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `include`

```

#include "limonp/StringUtil.hpp"
#include "Trie.hpp"
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `is_open`

```
    ifstream ifile(filePath.c_str());
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
    string line;
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## K

### `key`

```
  }
  double GetEmitProb(const EmitProbMap* ptMp, Rune key, 
        double defVal)const {
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## L

### `Load`

```
    emitProbVec.push_back(&emitProbS);
    LoadModel(modelPath);
  }
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `LoadEmitProb`

```
    XCHECK(GetLine(ifile, line));
    XCHECK(LoadEmitProb(line, emitProbB));

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `LoadModel`

```
    emitProbVec.push_back(&emitProbS);
    LoadModel(modelPath);
  }
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `limonp`

```

#include "limonp/StringUtil.hpp"
#include "Trie.hpp"
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `line`

```
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
    string line;
    vector<string> tmp;
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## M

### `memset`

```
  HMMModel(const string& modelPath) {
    memset(startProb, 0, sizeof(startProb));
    memset(transProb, 0, sizeof(transProb));
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## N

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](HMMModel_hpp_docs.md)


## O

### `open`

```
    ifstream ifile(filePath.c_str());
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
    string line;
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## P

### `push_back`

```
    statMap[3] = 'S';
    emitProbVec.push_back(&emitProbB);
    emitProbVec.push_back(&emitProbE);
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## R

### `Rune`

```
using namespace limonp;
typedef unordered_map<Rune, double> EmitProbMap;

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `return`

```
    if (cit == ptMp->end()) {
      return defVal;
    }
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## S

### `STATUS`

```
  /*
   * STATUS:
   * 0: HMMModel::B, 1: HMMModel::E, 2: HMMModel::M, 3:HMMModel::S
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `STATUS_SUM`

```
   * */
  enum {B = 0, E = 1, M = 2, S = 3, STATUS_SUM = 4};

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `Split`

```
    XCHECK(GetLine(ifile, line));
    Split(line, tmp, " ");
    XCHECK(tmp.size() == STATUS_SUM);
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `StartsWith`

```
      }
      if (StartsWith(line, "#")) {
        continue;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `StringUtil`

```

#include "limonp/StringUtil.hpp"
#include "Trie.hpp"
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `second`

```
    }
    return cit->second;
  }
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `size`

```
  HMMModel(const string& modelPath) {
    memset(startProb, 0, sizeof(startProb));
    memset(transProb, 0, sizeof(transProb));
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `size_t`

```
    XCHECK(tmp.size() == STATUS_SUM);
    for (size_t j = 0; j< tmp.size(); j++) {
      startProb[j] = atof(tmp[j].c_str());
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `sizeof`

```
  HMMModel(const string& modelPath) {
    memset(startProb, 0, sizeof(startProb));
    memset(transProb, 0, sizeof(transProb));
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `string`

```

  HMMModel(const string& modelPath) {
    memset(startProb, 0, sizeof(startProb));
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `struct`

```

struct HMMModel {
  /*
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## T

### `TransCode`

```
      if (!DecodeRunesInString(tmp2[0], unicode) || unicode.size() != 1) {
        XLOG(ERROR) << "TransCode failed.";
        return false;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `Trie`

```
#include "limonp/StringUtil.hpp"
#include "Trie.hpp"

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `Trim`

```
    while (getline(ifile, line)) {
      Trim(line);
      if (line.empty()) {
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `tmp`

```
    string line;
    vector<string> tmp;
    vector<string> tmp2;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `tmp2`

```
    vector<string> tmp;
    vector<string> tmp2;
    //Load startProb
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `true`

```
      }
      return true;
    }
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `typedef`

```
using namespace limonp;
typedef unordered_map<Rune, double> EmitProbMap;

```

[↑ Back to docs](HMMModel_hpp_docs.md)


## U

### `Unicode`

```
    vector<string> tmp, tmp2;
    Unicode unicode;
    Split(line, tmp, ",");
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `unicode`

```
    vector<string> tmp, tmp2;
    Unicode unicode;
    Split(line, tmp, ",");
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `unordered_map`

```
using namespace limonp;
typedef unordered_map<Rune, double> EmitProbMap;

```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `using`

```

using namespace limonp;
typedef unordered_map<Rune, double> EmitProbMap;
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## V

### `vector`

```
    string line;
    vector<string> tmp;
    vector<string> tmp2;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `void`

```
  }
  void LoadModel(const string& filePath) {
    ifstream ifile(filePath.c_str());
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## W

### `while`

```
  bool GetLine(ifstream& ifile, string& line) {
    while (getline(ifile, line)) {
      Trim(line);
```

[↑ Back to docs](HMMModel_hpp_docs.md)


## X

### `XCHECK`

```
    ifstream ifile(filePath.c_str());
    XCHECK(ifile.is_open()) << "open " << filePath << " failed";
    string line;
```

[↑ Back to docs](HMMModel_hpp_docs.md)

### `XLOG`

```
      if (2 != tmp2.size()) {
        XLOG(ERROR) << "emitProb illegal.";
        return false;
```

[↑ Back to docs](HMMModel_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
