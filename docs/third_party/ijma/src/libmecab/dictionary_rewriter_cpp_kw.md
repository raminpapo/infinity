# Keywords Index: dictionary_rewriter.cpp

**Source:** `third_party/ijma/src/libmecab/dictionary_rewriter.cpp`
**Total Keywords:** 161

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `append_rewrite_rule`

```

void append_rewrite_rule(RewriteRules *r, char* str) {
  char *col[3];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `append_to`

```
  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  int append_to = 0;
  std::string line;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `atoi`

```
    return -1;
  return std::atoi(tmp.c_str());
}
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## B

### `BUF_SIZE`

```
  if (len >= 3 && pat[0] == '(' && pat[len-1] == ')') {
    char buf[BUF_SIZE];
    char *col[BUF_SIZE];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `back`

```
  }
  r->back().set_pattern(col[0], col[1]);
}
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `back_inserter`

```
  std::strncpy(buf, src, sizeof(buf));
  tokenizeCSV(buf, back_inserter(spat_), 512);

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `begin`

```
    std::string elm;
    const char *begin = dpat_[i].c_str();
    const char *end = begin + dpat_[i].size();
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `bool`

```

bool match_rewrite_pattern(const char *pat,
                           const char *str) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `break`

```
              n = 10 * n + (*p - '0');
              break;
            default:
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `buf`

```
  if (len >= 3 && pat[0] == '(' && pat[len-1] == ')') {
    char buf[BUF_SIZE];
    char *col[BUF_SIZE];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## C

### `CHECK_DIE`

```
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
  r->resize(r->size() + 1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `CSV`

```
  std::strncpy(buf, src, sizeof(buf));
  tokenizeCSV(buf, back_inserter(spat_), 512);

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `c_str`

```
    tmp += col[2];
    col[1] = const_cast<char *>(tmp.c_str());
  }
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `cache`

```

void DictionaryRewriter::clear() { cache_.clear(); }

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `cache_`

```

void DictionaryRewriter::clear() { cache_.clear(); }

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `case`

```
          switch (*p) {
            case '0': case '1': case '2': case '3': case '4':
            case '5': case '6': case '7': case '8': case '9':
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `cerr`

```
  if (!*p_ist) {
    std::cerr << filename
              << " is not found. minimum setting is used" << std::endl;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `char`

```

void append_rewrite_rule(RewriteRules *r, char* str) {
  char *col[3];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `clear`

```
  char buf[BUF_SIZE];
  spat_.clear();
  dpat_.clear();
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `col`

```
void append_rewrite_rule(RewriteRules *r, char* str) {
  char *col[3];
  const size_t n = tokenize2(str, " \t", col, 3);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `common`

```
#include "utils.h"
#include "common.h"
#include "dictionary_rewriter.h"
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `const`

```
  char *col[3];
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `const_cast`

```
    tmp += col[2];
    col[1] = const_cast<char *>(tmp.c_str());
  }
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `const_iterator`

```
                                  std::string *rfeature) {
  std::map<std::string, FeatureSet>::const_iterator it = cache_.find(feature);
  if (it == ...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `continue`

```
    if (iconv) iconv->convert(&line);
    if (line.empty() || line[0] == '#') continue;
    if (line == "[unigram rewrite]") {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `convert`

```
  while (std::getline(*p_ist, line)) {
    if (iconv) iconv->convert(&line);
    if (line.empty() || line[0] == '#') continue;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `cpp`

```
//
//  $Id: dictionary_rewriter.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `cstring`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <string>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## D

### `DictUnit`

```

  const jma::DictUnit* dict = jma::JMA_Dictionary::instance()->getDict(filename);
  if(dict)
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `DictionaryRewriter`

```

void DictionaryRewriter::clear() { cache_.clear(); }

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `default`

```
              break;
            default:
              goto NEXT;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `dict`

```
//
//  $Id: dictionary_rewriter.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `dictionary_rewriter`

```
//
//  $Id: dictionary_rewriter.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `directory`

```

  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  int append_to = 0;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `dpat_`

```
  spat_.clear();
  dpat_.clear();

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `dst`

```
bool RewritePattern::set_pattern(const char *src,
                                 const char *dst) {
  char buf[BUF_SIZE];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## E

### `elm`

```
  for (size_t i = 0; i < dpat_.size(); ++i) {
    std::string elm;
    const char *begin = dpat_[i].c_str();
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `else`

```
        if (p < end) elm += *p;
      } else {
        elm += *p;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `empty`

```
    if (iconv) iconv->convert(&line);
    if (line.empty() || line[0] == '#') continue;
    if (line == "[unigram rewrite]") {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `end`

```

void append_rewrite_rule(RewriteRules *r, char* str) {
  char *col[3];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `endl`

```
    std::cerr << filename
              << " is not found. minimum setting is used" << std::endl;
    rewrite_.resize(1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `entities`

```
  size_t n = tokenizeCSV(buf, col, sizeof(col));
  CHECK_DIE(n < sizeof(col)) << "too long CSV entities";
  return (unigram_rewrite_.rewrite(n, const_...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `error`

```
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
  r->resize(r->size() + 1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `escape_csv_element`

```
    }
    CHECK_DIE(escape_csv_element(&elm));
    *output += elm;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## F

### `FeatureSet`

```
                                  std::string *rfeature) {
  std::map<std::string, FeatureSet>::const_iterator it = cache_.find(feature);
  if (it == ...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `false`

```
  }
  return false;
}
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `feature`

```
// without cache
bool DictionaryRewriter::rewrite(const std::string &feature,
                                 std::string *ufeature,
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `file`

```

bool DictionaryRewriter::open(const char *filename,
                              Iconv *iconv) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `filename`

```

bool DictionaryRewriter::open(const char *filename,
                              Iconv *iconv) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `find`

```
                                  std::string *rfeature) {
  std::map<std::string, FeatureSet>::const_iterator it = cache_.find(feature);
  if (it == ...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `for`

```
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
  r->resize(r->size() + 1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `format`

```
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
  r->resize(r->size() + 1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `found`

```
    } else {
      CHECK_DIE(append_to != 0) << "no sections found";
      char *str = const_cast<char *>(line.c_str());
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `fstream`

```
#include <map>
#include <fstream>

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## G

### `getline`

```
  std::string line;
  while (std::getline(*p_ist, line)) {
    if (iconv) iconv->convert(&line);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `goto`

```
            default:
              goto NEXT;
          }
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## I

### `Iconv`

```
bool DictionaryRewriter::open(const char *filename,
                              Iconv *iconv) {
  scoped_ptr<std::istream> p_ist;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `iconv`

```
#include "dictionary_rewriter.h"
#include "iconv_utils.h"

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `iconv_utils`

```
#include "dictionary_rewriter.h"
#include "iconv_utils.h"

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `ifstream`

```
  else
    p_ist.reset(new std::ifstream(filename));

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <string>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `input`

```
bool RewritePattern::rewrite(size_t size,
                             const char **input,
                             std::string *output) const {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `insert`

```
  std::strncpy(buf, src, sizeof(buf));
  tokenizeCSV(buf, back_inserter(spat_), 512);

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `instance`

```

  const jma::DictUnit* dict = jma::JMA_Dictionary::instance()->getDict(filename);
  if(dict)
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `int`

```
  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  int append_to = 0;
  std::string line;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `istream`

```
                              Iconv *iconv) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `istringstream`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## J

### `JMA_Dictionary`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `jma`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `jma_dictionary`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## L

### `left`

```
      append_to = 1;
    } else if (line == "[left rewrite]") {
      append_to = 2;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `left_rewrite_`

```
        case 1: append_rewrite_rule(&unigram_rewrite_, str); break;
        case 2: append_rewrite_rule(&left_rewrite_,    str); break;
        case 3...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `len`

```

  size_t len = std::strlen(pat);
  if (len >= 3 && pat[0] == '(' && pat[len-1] == ')') {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `length_`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `lfeature`

```
                                 std::string *ufeature,
                                 std::string *lfeature,
                                 std::...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `line`

```
  int append_to = 0;
  std::string line;
  while (std::getline(*p_ist, line)) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `long`

```
    char *col[BUF_SIZE];
    CHECK_DIE(len < sizeof(buf) - 3) << "too long parameter";
    std::strncpy(buf, pat + 1, BUF_SIZE);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## M

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `map`

```
#include <vector>
#include <map>
#include <fstream>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `match_rewrite_pattern`

```

bool match_rewrite_pattern(const char *pat,
                           const char *str) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `minimum`

```
    std::cerr << filename
              << " is not found. minimum setting is used" << std::endl;
    rewrite_.resize(1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## N

### `NEXT`

```
            default:
              goto NEXT;
          }
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `namespace`

```

namespace {

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `new`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `nodes`

```
    const size_t n = tokenize(buf, "|", col, sizeof(col));
    CHECK_DIE(n < sizeof(col)) << "too long OR nodes";
    for (size_t i = 0; i < n; ++i) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `number`

```
    for (char *p = col[1]; *p; ++p) {
      CHECK_DIE(*p >= '0' && *p <= '9') << "not a number: " << col[1];
    }
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## O

### `open`

```

bool DictionaryRewriter::open(const char *filename,
                              Iconv *iconv) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `out`

```
                             const char **input,
                             std::string *output) const {
  if (spat_.size() > size) return false;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `output`

```
                             const char **input,
                             std::string *output) const {
  if (spat_.size() > size) return false;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## P

### `POSIDGenerator`

```

bool POSIDGenerator::open(const char *filename,
                          Iconv *iconv) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `p_ist`

```
                              Iconv *iconv) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `pair`

```
    f.rfeature = *rfeature;
    cache_.insert(std::pair<std::string, FeatureSet>(feature, f));
  } else {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `parameter`

```
    char *col[BUF_SIZE];
    CHECK_DIE(len < sizeof(buf) - 3) << "too long parameter";
    std::strncpy(buf, pat + 1, BUF_SIZE);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `pat`

```
  }
  r->back().set_pattern(col[0], col[1]);
}
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## R

### `RewritePattern`

```

bool RewritePattern::set_pattern(const char *src,
                                 const char *dst) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `RewriteRules`

```

void append_rewrite_rule(RewriteRules *r, char* str) {
  char *col[3];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `range`

```
        CHECK_DIE(n > 0 && (n - 1) < size)
            << " out of range: [" << dpat_[i] << "] " << n;
        elm += input[n - 1];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `reset`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `resize`

```
  CHECK_DIE(n >= 2) << "format error: " << str;
  r->resize(r->size() + 1);
  std::string tmp;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `return`

```
  if (pat[0] == '*' || std::strcmp(pat, str) == 0)
    return true;

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `rewrite`

```
//
//  $Id: dictionary_rewriter.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `rewrite2`

```
// with cache
bool DictionaryRewriter::rewrite2(const std::string &feature,
                                  std::string *ufeature,
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `rewrite_`

```

void append_rewrite_rule(RewriteRules *r, char* str) {
  char *col[3];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `rfeature`

```
                                 std::string *lfeature,
                                 std::string *rfeature) const {
  char buf[BUF_SIZE];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `right`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `right_rewrite_`

```
        case 2: append_rewrite_rule(&left_rewrite_,    str); break;
        case 3: append_rewrite_rule(&right_rewrite_,   str); break;
      }
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `scoped_ptr`

```
#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
#include <sstream>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `second`

```
  } else {
    *ufeature = it->second.ufeature;
    *lfeature = it->second.lfeature;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `sections`

```
    } else {
      CHECK_DIE(append_to != 0) << "no sections found";
      char *str = const_cast<char *>(line.c_str());
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `set_pattern`

```
  }
  r->back().set_pattern(col[0], col[1]);
}
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `setting`

```
    std::cerr << filename
              << " is not found. minimum setting is used" << std::endl;
    rewrite_.resize(1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `size`

```
  char *col[3];
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `size_t`

```
  char *col[3];
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `sizeof`

```
    char *col[BUF_SIZE];
    CHECK_DIE(len < sizeof(buf) - 3) << "too long parameter";
    std::strncpy(buf, pat + 1, BUF_SIZE);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `spat_`

```
  char buf[BUF_SIZE];
  spat_.clear();
  dpat_.clear();
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `src`

```

bool RewritePattern::set_pattern(const char *src,
                                 const char *dst) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `sstream`

```
#include "scoped_ptr.h"
#include <sstream>

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `std`

```
  r->resize(r->size() + 1);
  std::string tmp;
  if (n >= 3) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `str`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <string>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `strcmp`

```
                           const char *str) {
  if (pat[0] == '*' || std::strcmp(pat, str) == 0)
    return true;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `string`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <string>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `strlen`

```

  size_t len = std::strlen(pat);
  if (len >= 3 && pat[0] == '(' && pat[len-1] == ')') {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `strncpy`

```
    CHECK_DIE(len < sizeof(buf) - 3) << "too long parameter";
    std::strncpy(buf, pat + 1, BUF_SIZE);
    buf[len-2] = '\0';
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `such`

```

  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  int append_to = 0;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `switch`

```
        for (; p < end; ++p) {
          switch (*p) {
            case '0': case '1': case '2': case '3': case '4':
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `taku`

```
//
//  $Id: dictionary_rewriter.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `text_`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `this`

```
                           std::string *output) const {
  for (size_t i = 0; i < this->size(); ++i) {
    if ((*this)[i].rewrite(size, input, output))
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `tmp`

```
  r->resize(r->size() + 1);
  std::string tmp;
  if (n >= 3) {
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `tokenize`

```
  char *col[3];
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `tokenize2`

```
  char *col[3];
  const size_t n = tokenize2(str, " \t", col, 3);
  CHECK_DIE(n >= 2) << "format error: " << str;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `too`

```
    char *col[BUF_SIZE];
    CHECK_DIE(len < sizeof(buf) - 3) << "too long parameter";
    std::strncpy(buf, pat + 1, BUF_SIZE);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `true`

```
  if (pat[0] == '*' || std::strcmp(pat, str) == 0)
    return true;

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## U

### `ufeature`

```
bool DictionaryRewriter::rewrite(const std::string &feature,
                                 std::string *ufeature,
                                 ...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `unigram`

```
    if (line.empty() || line[0] == '#') continue;
    if (line == "[unigram rewrite]") {
      append_to = 1;
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `unigram_rewrite_`

```
      switch (append_to) {
        case 1: append_rewrite_rule(&unigram_rewrite_, str); break;
        case 2: append_rewrite_rule(&left_rewrite_,    ...
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `used`

```
    std::cerr << filename
              << " is not found. minimum setting is used" << std::endl;
    rewrite_.resize(1);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `using`

```

using namespace MeCab;

```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `utils`

```

#include "utils.h"
#include "common.h"
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## V

### `vector`

```
#include <string>
#include <vector>
#include <map>
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `void`

```

void append_rewrite_rule(RewriteRules *r, char* str) {
  char *col[3];
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## W

### `while`

```
  std::string line;
  while (std::getline(*p_ist, line)) {
    if (iconv) iconv->convert(&line);
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `with`

```

// without cache
bool DictionaryRewriter::rewrite(const std::string &feature,
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)

### `without`

```

// without cache
bool DictionaryRewriter::rewrite(const std::string &feature,
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
