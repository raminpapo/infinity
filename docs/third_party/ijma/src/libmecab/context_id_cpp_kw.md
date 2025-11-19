# Keywords Index: context_id.cpp

**Source:** `third_party/ijma/src/libmecab/context_id.cpp`
**Total Keywords:** 110

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `add`

```

void ContextID::add(const char *l, const char *r) {
  left_.insert(std::make_pair(std::string(l), 1));
```

[↑ Back to docs](context_id_cpp_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `atoi`

```
    cmap->insert(std::pair<std::string, int>
                 (pos, std::atoi(col[0])));
  }
```

[↑ Back to docs](context_id_cpp_docs.md)


## B

### `BOS`

```
           const std::string &bos) {
  int id = 1;  // for BOS/EOS
  for (std::map<std::string, int>::iterator it = cmap->begin();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `begin`

```
  int id = 1;  // for BOS/EOS
  for (std::map<std::string, int>::iterator it = cmap->begin();
       it != cmap->end();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `bool`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)

### `bos`

```
bool build(std::map<std::string, int> *cmap,
           const std::string &bos) {
  int id = 1;  // for BOS/EOS
```

[↑ Back to docs](context_id_cpp_docs.md)

### `build`

```

bool build(std::map<std::string, int> *cmap,
           const std::string &bos) {
```

[↑ Back to docs](context_id_cpp_docs.md)


## C

### `CHECK_DIE`

```

  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  cmap->clear();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `ContextID`

```

void ContextID::clear() {
  left_.clear();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](context_id_cpp_docs.md)

### `c_str`

```
  while (std::getline(*p_ist, line)) {
    CHECK_DIE(2 == tokenize2(const_cast<char *>(line.c_str()),
                             " \t", col, 2))
```

[↑ Back to docs](context_id_cpp_docs.md)

### `cannot`

```
  CHECK_DIE(it != left_.end())
      << "cannot find LEFT-ID for " << l;
  return it->second;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `char`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_cpp_docs.md)

### `clear`

```
  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  cmap->clear();
  char *col[2];
```

[↑ Back to docs](context_id_cpp_docs.md)

### `cmap`

```
bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
              Iconv *iconv) {
```

[↑ Back to docs](context_id_cpp_docs.md)

### `col`

```
  cmap->clear();
  char *col[2];
  std::string line;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `const`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)

### `const_cast`

```
  while (std::getline(*p_ist, line)) {
    CHECK_DIE(2 == tokenize2(const_cast<char *>(line.c_str()),
                             " \t", col, 2))
```

[↑ Back to docs](context_id_cpp_docs.md)

### `const_iterator`

```
  CHECK_DIE(ofs) << "permission denied: " << filename;
  for (std::map<std::string, int>::const_iterator it = cmap->begin();
       it != cmap->end();...
```

[↑ Back to docs](context_id_cpp_docs.md)

### `context_id`

```
//
//  $Id: context_id.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `convert`

```
    if (iconv) {
      iconv->convert(&pos);
    }
```

[↑ Back to docs](context_id_cpp_docs.md)

### `cpp`

```
//
//  $Id: context_id.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](context_id_cpp_docs.md)


## D

### `DictUnit`

```

  const jma::DictUnit* dict = jma::JMA_Dictionary::instance()->getDict(filename);
  if(dict)
```

[↑ Back to docs](context_id_cpp_docs.md)

### `denied`

```
  std::ofstream ofs(filename);
  CHECK_DIE(ofs) << "permission denied: " << filename;
  for (std::map<std::string, int>::const_iterator it = cmap->beg...
```

[↑ Back to docs](context_id_cpp_docs.md)

### `dict`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
```

[↑ Back to docs](context_id_cpp_docs.md)

### `directory`

```

  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  cmap->clear();
```

[↑ Back to docs](context_id_cpp_docs.md)


## E

### `EOS`

```
           const std::string &bos) {
  int id = 1;  // for BOS/EOS
  for (std::map<std::string, int>::iterator it = cmap->begin();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `else`

```
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
    p_ist.reset(new std::ifstream(filename));
```

[↑ Back to docs](context_id_cpp_docs.md)

### `end`

```
  for (std::map<std::string, int>::iterator it = cmap->begin();
       it != cmap->end();
       ++it) it->second = id++;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `endl`

```
       it != cmap->end(); ++it) {
    ofs << it->second << " " << it->first << std::endl;
  }
```

[↑ Back to docs](context_id_cpp_docs.md)

### `error`

```
                             " \t", col, 2))
        << "format error: " << line;
    std::string pos = col[1];
```

[↑ Back to docs](context_id_cpp_docs.md)


## F

### `file`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)

### `filename`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)

### `find`

```
int ContextID::lid(const char *l) const {
  std::map<std::string, int>::const_iterator it = left_.find(l);
  CHECK_DIE(it != left_.end())
```

[↑ Back to docs](context_id_cpp_docs.md)

### `first`

```
       it != cmap->end(); ++it) {
    ofs << it->second << " " << it->first << std::endl;
  }
```

[↑ Back to docs](context_id_cpp_docs.md)

### `for`

```
                             " \t", col, 2))
        << "format error: " << line;
    std::string pos = col[1];
```

[↑ Back to docs](context_id_cpp_docs.md)

### `format`

```
                             " \t", col, 2))
        << "format error: " << line;
    std::string pos = col[1];
```

[↑ Back to docs](context_id_cpp_docs.md)

### `fstream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include "context_id.h"
```

[↑ Back to docs](context_id_cpp_docs.md)


## G

### `getline`

```
  std::string line;
  while (std::getline(*p_ist, line)) {
    CHECK_DIE(2 == tokenize2(const_cast<char *>(line.c_str()),
```

[↑ Back to docs](context_id_cpp_docs.md)


## I

### `Iconv`

```
              std::map<std::string, int> *cmap,
              Iconv *iconv) {
  scoped_ptr<std::istream> p_ist;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `iconv`

```
#include "context_id.h"
#include "iconv_utils.h"
#include "utils.h"
```

[↑ Back to docs](context_id_cpp_docs.md)

### `iconv_utils`

```
#include "context_id.h"
#include "iconv_utils.h"
#include "utils.h"
```

[↑ Back to docs](context_id_cpp_docs.md)

### `ifstream`

```
  else
    p_ist.reset(new std::ifstream(filename));

```

[↑ Back to docs](context_id_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include "context_id.h"
```

[↑ Back to docs](context_id_cpp_docs.md)

### `insert`

```
    }
    cmap->insert(std::pair<std::string, int>
                 (pos, std::atoi(col[0])));
```

[↑ Back to docs](context_id_cpp_docs.md)

### `instance`

```

  const jma::DictUnit* dict = jma::JMA_Dictionary::instance()->getDict(filename);
  if(dict)
```

[↑ Back to docs](context_id_cpp_docs.md)

### `int`

```
bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
              Iconv *iconv) {
```

[↑ Back to docs](context_id_cpp_docs.md)

### `istream`

```
              Iconv *iconv) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](context_id_cpp_docs.md)

### `istringstream`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](context_id_cpp_docs.md)

### `iterator`

```
  int id = 1;  // for BOS/EOS
  for (std::map<std::string, int>::iterator it = cmap->begin();
       it != cmap->end();
```

[↑ Back to docs](context_id_cpp_docs.md)


## J

### `JMA_Dictionary`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
```

[↑ Back to docs](context_id_cpp_docs.md)

### `jma`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
```

[↑ Back to docs](context_id_cpp_docs.md)

### `jma_dictionary`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
```

[↑ Back to docs](context_id_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_cpp_docs.md)


## L

### `LEFT`

```
  CHECK_DIE(it != left_.end())
      << "cannot find LEFT-ID for " << l;
  return it->second;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `left_`

```
void ContextID::clear() {
  left_.clear();
  right_.clear();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `left_bos_`

```
  right_.clear();
  left_bos_.clear();
  right_bos_.clear();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `length_`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](context_id_cpp_docs.md)

### `lfile`

```

bool ContextID::save(const char* lfile,
                     const char* rfile) {
```

[↑ Back to docs](context_id_cpp_docs.md)

### `lid`

```

int ContextID::lid(const char *l) const {
  std::map<std::string, int>::const_iterator it = left_.find(l);
```

[↑ Back to docs](context_id_cpp_docs.md)

### `line`

```
  char *col[2];
  std::string line;
  while (std::getline(*p_ist, line)) {
```

[↑ Back to docs](context_id_cpp_docs.md)


## M

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `make_pair`

```
       ++it) it->second = id++;
  cmap->insert(std::make_pair(bos, 0));
  return true;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `map`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](context_id_cpp_docs.md)

### `namespace`

```

namespace {

```

[↑ Back to docs](context_id_cpp_docs.md)

### `new`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](context_id_cpp_docs.md)


## O

### `ofs`

```
          std::map<std::string, int> *cmap) {
  std::ofstream ofs(filename);
  CHECK_DIE(ofs) << "permission denied: " << filename;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `ofstream`

```
          std::map<std::string, int> *cmap) {
  std::ofstream ofs(filename);
  CHECK_DIE(ofs) << "permission denied: " << filename;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `open`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)

### `open_map`

```

bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
```

[↑ Back to docs](context_id_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_cpp_docs.md)


## P

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `p_ist`

```
              Iconv *iconv) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](context_id_cpp_docs.md)

### `pair`

```
    }
    cmap->insert(std::pair<std::string, int>
                 (pos, std::atoi(col[0])));
```

[↑ Back to docs](context_id_cpp_docs.md)

### `permission`

```
  std::ofstream ofs(filename);
  CHECK_DIE(ofs) << "permission denied: " << filename;
  for (std::map<std::string, int>::const_iterator it = cmap->beg...
```

[↑ Back to docs](context_id_cpp_docs.md)

### `pos`

```
        << "format error: " << line;
    std::string pos = col[1];
    if (iconv) {
```

[↑ Back to docs](context_id_cpp_docs.md)


## R

### `RIGHT`

```
  CHECK_DIE(it != right_.end())
      << "cannot find RIGHT-ID for " << r;
  return it->second;
```

[↑ Back to docs](context_id_cpp_docs.md)

### `reset`

```
  if(dict)
    p_ist.reset(new std::istringstream(std::string(dict->text_, dict->length_)));
  else
```

[↑ Back to docs](context_id_cpp_docs.md)

### `return`

```
  }
  return true;
}
```

[↑ Back to docs](context_id_cpp_docs.md)

### `rfile`

```
bool ContextID::save(const char* lfile,
                     const char* rfile) {
  return (::save(lfile, &left_) && ::save(rfile, &right_));
```

[↑ Back to docs](context_id_cpp_docs.md)

### `rid`

```

int ContextID::rid(const char *r) const {
  std::map<std::string, int>::const_iterator it = right_.find(r);
```

[↑ Back to docs](context_id_cpp_docs.md)

### `right_`

```
  left_.clear();
  right_.clear();
  left_bos_.clear();
```

[↑ Back to docs](context_id_cpp_docs.md)

### `right_bos_`

```
  left_bos_.clear();
  right_bos_.clear();
}
```

[↑ Back to docs](context_id_cpp_docs.md)


## S

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `save`

```

bool save(const char* filename,
          std::map<std::string, int> *cmap) {
```

[↑ Back to docs](context_id_cpp_docs.md)

### `scoped_ptr`

```
#include "jma_dictionary.h" // JMA_Dictionary
#include "scoped_ptr.h"
#include <sstream>
```

[↑ Back to docs](context_id_cpp_docs.md)

### `second`

```
       it != cmap->end();
       ++it) it->second = id++;
  cmap->insert(std::make_pair(bos, 0));
```

[↑ Back to docs](context_id_cpp_docs.md)

### `sstream`

```
#include "scoped_ptr.h"
#include <sstream>

```

[↑ Back to docs](context_id_cpp_docs.md)

### `std`

```
bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
              Iconv *iconv) {
```

[↑ Back to docs](context_id_cpp_docs.md)

### `string`

```
bool open_map(const char *filename,
              std::map<std::string, int> *cmap,
              Iconv *iconv) {
```

[↑ Back to docs](context_id_cpp_docs.md)

### `such`

```

  CHECK_DIE(*p_ist) << "no such file or directory: " << filename;
  cmap->clear();
```

[↑ Back to docs](context_id_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](context_id_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](context_id_cpp_docs.md)

### `taku`

```
//
//  $Id: context_id.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `text_`

```
//
//  $Id: context_id.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](context_id_cpp_docs.md)

### `tokenize2`

```
  while (std::getline(*p_ist, line)) {
    CHECK_DIE(2 == tokenize2(const_cast<char *>(line.c_str()),
                             " \t", col, 2))
```

[↑ Back to docs](context_id_cpp_docs.md)

### `true`

```
  }
  return true;
}
```

[↑ Back to docs](context_id_cpp_docs.md)


## U

### `using`

```

using namespace MeCab;

```

[↑ Back to docs](context_id_cpp_docs.md)

### `utils`

```
#include "context_id.h"
#include "iconv_utils.h"
#include "utils.h"
```

[↑ Back to docs](context_id_cpp_docs.md)


## V

### `void`

```

void ContextID::clear() {
  left_.clear();
```

[↑ Back to docs](context_id_cpp_docs.md)


## W

### `while`

```
  std::string line;
  while (std::getline(*p_ist, line)) {
    CHECK_DIE(2 == tokenize2(const_cast<char *>(line.c_str()),
```

[↑ Back to docs](context_id_cpp_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
