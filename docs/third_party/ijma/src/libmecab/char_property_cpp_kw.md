# Keywords Index: char_property.cpp

**Source:** `third_party/ijma/src/libmecab/char_property.cpp`
**Total Keywords:** 181

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `already`

```
      CHECK_DIE(category.find(key) == category.end())
          << "category " << key << " is already defined";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `atohex`

```

int atohex(const char *s) {
  int n = 0;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `atoi`

```
      std::memset(&c, 0, sizeof(c));
      c.invoke  = std::atoi(col[1]);
      c.group   = std::atoi(col[2]);
```

[↑ Back to docs](char_property_cpp_docs.md)


## B

### `BUF_SIZE`

```
                           const char *ofile) {
  char line[BUF_SIZE];
  char *col[512];
```

[↑ Back to docs](char_property_cpp_docs.md)

### `base`

```

  CharInfo base = it->second;
  for (size_t i = 0; i < c.size(); ++i) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `begin`

```

  const char *ptr = cmmap_->begin();
  unsigned int csize;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `binary`

```

  // output binary table
  {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `bool`

```

bool CharProperty::open(const Param &param) {
  const std::string prefix   = param.get<std::string>("dicdir");
```

[↑ Back to docs](char_property_cpp_docs.md)

### `break`

```
      for (size_t i = 1; i < size; ++i) {
        if (col[i][0] == '#') break;  // skip comments
        CHECK_DIE(category.find(std::string(col[i])) ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `buf`

```
         ++it) {
      char buf[32];
      std::fill(buf, buf + sizeof(buf), '\0');
```

[↑ Back to docs](char_property_cpp_docs.md)


## C

### `CHAR_PROPERTY_DEF_DEFAULT`

```
  std::ifstream ifs(cfile);
  std::istringstream iss(CHAR_PROPERTY_DEF_DEFAULT);
  std::istream *is = &ifs;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `CHAR_PROPERTY_FILE`

```
  const std::string prefix   = param.get<std::string>("dicdir");
  const std::string filename = create_filename(prefix, CHAR_PROPERTY_FILE);
  return ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `CHECK_CLOSE_FALSE`

```

  CHECK_CLOSE_FALSE(fsize == cmmap_->size())
      << "invalid file size: " << filename;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `CHECK_DIE`

```

  CHECK_DIE(std::strlen(s) >= 3
            && s[0] == '0' && (s[1] == 'x' || s[1] == 'X'))
```

[↑ Back to docs](char_property_cpp_docs.md)

### `CharInfo`

```

CharInfo encode(const std::vector<std::string> &c,
                std::map<std::string, CharInfo> *category) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `CharProperty`

```

bool CharProperty::open(const Param &param) {
  const std::string prefix   = param.get<std::string>("dicdir");
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `c_str`

```
  const std::string filename = create_filename(prefix, CHAR_PROPERTY_FILE);
  return open(filename.c_str());
}
```

[↑ Back to docs](char_property_cpp_docs.md)

### `categories`

```

  CHECK_DIE(category.size() < 18) << "too many categories(>= 18)";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `category`

```
CharInfo encode(const std::vector<std::string> &c,
                std::map<std::string, CharInfo> *category) {
  CHECK_DIE(c.size()) << "category siz...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `category_ary`

```
  std::map<std::string, CharInfo> category;
  std::vector<std::string> category_ary;
  std::ifstream ifs(cfile);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `cerr`

```
  if (!ifs) {
    std::cerr << cfile
              << " is not found. minimum setting is used" << std::endl;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `cfile`

```

bool CharProperty::compile(const char *cfile,
                           const char *ufile,
```

[↑ Back to docs](char_property_cpp_docs.md)

### `char`

```
//
//  $Id: char_property.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `char_property`

```
//
//  $Id: char_property.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `charset_`

```
void CharProperty::set_charset(const char *ct) {
  charset_ = decode_charset(ct);
}
```

[↑ Back to docs](char_property_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_cpp_docs.md)

### `clear`

```

  clist_.clear();
  for (unsigned int i = 0; i < csize; ++i) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `clist_`

```

  clist_.clear();
  for (unsigned int i = 0; i < csize; ++i) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `close`

```

void CharProperty::close() {
  MMAP_CLOSE(char, cmmap_);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `cmmap_`

```
bool CharProperty::open(const char *filename) {
  MMAP_OPEN(char, cmmap_, std::string(filename), "r");

```

[↑ Back to docs](char_property_cpp_docs.md)

### `col`

```
  char line[BUF_SIZE];
  char *col[512];
  size_t id = 0;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `comments`

```
      for (size_t i = 1; i < size; ++i) {
        if (col[i][0] == '#') break;  // skip comments
        CHECK_DIE(category.find(std::string(col[i])) ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `common`

```
#include "mempool.h"
#include "common.h"
#include "char_property.h"
```

[↑ Back to docs](char_property_cpp_docs.md)

### `compile`

```

bool CharProperty::compile(const char *cfile,
                           const char *ufile,
```

[↑ Back to docs](char_property_cpp_docs.md)

### `const`

```

int atohex(const char *s) {
  int n = 0;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `const_cast`

```
const char *CharProperty::name(size_t i) const {
  return const_cast<const char*>(clist_[i]);
}
```

[↑ Back to docs](char_property_cpp_docs.md)

### `const_iterator`

```

  std::map<std::string, CharInfo>::const_iterator it = category->find(c[0]);
  CHECK_DIE(it != category->end())
```

[↑ Back to docs](char_property_cpp_docs.md)

### `continue`

```
  while (is->getline(line, sizeof(line))) {
    if (std::strlen(line) == 0 || line[0] == '#') continue;
    size_t size = tokenize2(line, "\t ", col, ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `cpp`

```
//
//  $Id: char_property.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `create_filename`

```
  const std::string prefix   = param.get<std::string>("dicdir");
  const std::string filename = create_filename(prefix, CHAR_PROPERTY_FILE);
  return ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `csize`

```
  const char *ptr = cmmap_->begin();
  unsigned int csize;
  read_static<unsigned int>(&ptr, csize);
```

[↑ Back to docs](char_property_cpp_docs.md)


## D

### `DEFAULT`

```
  std::ifstream ifs(cfile);
  std::istringstream iss(CHAR_PROPERTY_DEF_DEFAULT);
  std::istream *is = &ifs;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `decode_charset`

```
void CharProperty::set_charset(const char *ct) {
  charset_ = decode_charset(ct);
}
```

[↑ Back to docs](char_property_cpp_docs.md)

### `default_type`

```
        << "category [" << c[i] << "] is undefined";
    base.type += (1 << it->second.default_type);
  }
```

[↑ Back to docs](char_property_cpp_docs.md)

### `defined`

```
  CHECK_DIE(it != category->end())
      << "category [" << c[0] << "] is undefined";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `denied`

```
    std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
    CHECK_DIE(ofs) << "permission denied: " << ofile;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `dicdir`

```
bool CharProperty::open(const Param &param) {
  const std::string prefix   = param.get<std::string>("dicdir");
  const std::string filename = create_f...
```

[↑ Back to docs](char_property_cpp_docs.md)


## E

### `else`

```
      r = *s - '0';
    else if (*s >= 'A' && *s <= 'F')
      r = *s - 'A' + 10;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `empty`

```
                std::map<std::string, CharInfo> *category) {
  CHECK_DIE(c.size()) << "category size is empty";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `encode`

```

CharInfo encode(const std::vector<std::string> &c,
                std::map<std::string, CharInfo> *category) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `end`

```
  std::map<std::string, CharInfo>::const_iterator it = category->find(c[0]);
  CHECK_DIE(it != category->end())
      << "category [" << c[0] << "] is...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `endl`

```
    std::cerr << cfile
              << " is not found. minimum setting is used" << std::endl;
    is = &iss;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `error`

```
    size_t size = tokenize2(line, "\t ", col, sizeof(col));
    CHECK_DIE(size >= 2) << "format error: " << line;

```

[↑ Back to docs](char_property_cpp_docs.md)


## F

### `false`

```
    else
      CHECK_DIE(false) << "no hex value: " << p;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `file`

```
  const std::string prefix   = param.get<std::string>("dicdir");
  const std::string filename = create_filename(prefix, CHAR_PROPERTY_FILE);
  return ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `filename`

```
  const std::string prefix   = param.get<std::string>("dicdir");
  const std::string filename = create_filename(prefix, CHAR_PROPERTY_FILE);
  return ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `fill`

```
    CharInfo c = encode(tmp, &category);
    std::fill(table.begin(), table.end(), c);
  }
```

[↑ Back to docs](char_property_cpp_docs.md)

### `find`

```

  std::map<std::string, CharInfo>::const_iterator it = category->find(c[0]);
  CHECK_DIE(it != category->end())
```

[↑ Back to docs](char_property_cpp_docs.md)

### `first`

```
       ++it) {
    CHECK_DIE(unk.find(it->first) != unk.end())
        << "category [" << it->first << "] is undefined in " << ufile;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `for`

```
  CharInfo base = it->second;
  for (size_t i = 0; i < c.size(); ++i) {
    std::map<std::string, CharInfo>::const_iterator it =
```

[↑ Back to docs](char_property_cpp_docs.md)

### `format`

```
    size_t size = tokenize2(line, "\t ", col, sizeof(col));
    CHECK_DIE(size >= 2) << "format error: " << line;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `found`

```
    std::cerr << cfile
              << " is not found. minimum setting is used" << std::endl;
    is = &iss;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `fsize`

```

  size_t fsize = sizeof(unsigned int) +
      (32 * csize) + sizeof(unsigned int) * 0xffff;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `fstream`

```
#include <string>
#include <fstream>
#include <map>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `function`

```

// this function must be rewritten.
void CharProperty::set_charset(const char *ct) {
```

[↑ Back to docs](char_property_cpp_docs.md)


## G

### `get`

```
bool CharProperty::open(const Param &param) {
  const std::string prefix   = param.get<std::string>("dicdir");
  const std::string filename = create_f...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `getline`

```

  while (is->getline(line, sizeof(line))) {
    if (std::strlen(line) == 0 || line[0] == '#') continue;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `group`

```
      c.invoke  = std::atoi(col[1]);
      c.group   = std::atoi(col[2]);
      c.length  = std::atoi(col[3]);
```

[↑ Back to docs](char_property_cpp_docs.md)


## H

### `hex`

```

int atohex(const char *s) {
  int n = 0;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `hgoe`

```

    // 0xFFFF..0xFFFF hoge hoge hgoe #
    if (std::strncmp(col[0], "0x", 2) == 0) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `high`

```
  int low;
  int high;
  std::vector<std::string> c;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `hoge`

```

    // 0xFFFF..0xFFFF hoge hoge hgoe #
    if (std::strncmp(col[0], "0x", 2) == 0) {
```

[↑ Back to docs](char_property_cpp_docs.md)


## I

### `ifs`

```
  std::vector<std::string> category_ary;
  std::ifstream ifs(cfile);
  std::istringstream iss(CHAR_PROPERTY_DEF_DEFAULT);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `ifs2`

```
  std::istringstream iss2(UNK_DEF_DEFAULT);
  std::ifstream ifs2(ufile);
  std::istream *is2 = &ifs2;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `ifstream`

```
  std::vector<std::string> category_ary;
  std::ifstream ifs(cfile);
  std::istringstream iss(CHAR_PROPERTY_DEF_DEFAULT);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
#include <fstream>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `insert`

```

      category.insert(std::pair<std::string, CharInfo>(key, c));
      category_ary.push_back(key);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `int`

```
struct Range {
  int low;
  int high;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `invalid`

```
  CHECK_CLOSE_FALSE(fsize == cmmap_->size())
      << "invalid file size: " << filename;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `invoke`

```
      std::memset(&c, 0, sizeof(c));
      c.invoke  = std::atoi(col[1]);
      c.group   = std::atoi(col[2]);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `ios`

```
  {
    std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
    CHECK_DIE(ofs) << "permission denied: " << ofile;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `is2`

```
  std::ifstream ifs2(ufile);
  std::istream *is2 = &ifs2;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `iss`

```
  std::ifstream ifs(cfile);
  std::istringstream iss(CHAR_PROPERTY_DEF_DEFAULT);
  std::istream *is = &ifs;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `iss2`

```

  std::istringstream iss2(UNK_DEF_DEFAULT);
  std::ifstream ifs2(ufile);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `istream`

```
  std::istringstream iss(CHAR_PROPERTY_DEF_DEFAULT);
  std::istream *is = &ifs;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `istringstream`

```
  std::ifstream ifs(cfile);
  std::istringstream iss(CHAR_PROPERTY_DEF_DEFAULT);
  std::istream *is = &ifs;
```

[↑ Back to docs](char_property_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_cpp_docs.md)

### `key`

```

int CharProperty::id(const char *key) const {
  for (int i = 0; i < static_cast<long>(clist_.size()); ++i)
```

[↑ Back to docs](char_property_cpp_docs.md)


## L

### `length`

```
      c.group   = std::atoi(col[2]);
      c.length  = std::atoi(col[3]);
      c.default_type = id++;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `line`

```
                           const char *ofile) {
  char line[BUF_SIZE];
  char *col[512];
```

[↑ Back to docs](char_property_cpp_docs.md)

### `long`

```
int CharProperty::id(const char *key) const {
  for (int i = 0; i < static_cast<long>(clist_.size()); ++i)
    if (std::strcmp(key, clist_[i]) == 0) r...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `low`

```
struct Range {
  int low;
  int high;
```

[↑ Back to docs](char_property_cpp_docs.md)


## M

### `MMAP_CLOSE`

```
void CharProperty::close() {
  MMAP_CLOSE(char, cmmap_);
}
```

[↑ Back to docs](char_property_cpp_docs.md)

### `MMAP_OPEN`

```
bool CharProperty::open(const char *filename) {
  MMAP_OPEN(char, cmmap_, std::string(filename), "r");

```

[↑ Back to docs](char_property_cpp_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `many`

```

  CHECK_DIE(category.size() < 18) << "too many categories(>= 18)";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `map`

```
#include <fstream>
#include <map>
#include <vector>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `map_`

```
bool CharProperty::open(const char *filename) {
  MMAP_OPEN(char, cmmap_, std::string(filename), "r");

```

[↑ Back to docs](char_property_cpp_docs.md)

### `mempool`

```
#include "param.h"
#include "mempool.h"
#include "common.h"
```

[↑ Back to docs](char_property_cpp_docs.md)

### `memset`

```
      CharInfo c;
      std::memset(&c, 0, sizeof(c));
      c.invoke  = std::atoi(col[1]);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `minimum`

```
    std::cerr << cfile
              << " is not found. minimum setting is used" << std::endl;
    is = &iss;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `mmap`

```
#include "utils.h"
#include "mmap.h"

```

[↑ Back to docs](char_property_cpp_docs.md)

### `must`

```

// this function must be rewritten.
void CharProperty::set_charset(const char *ct) {
```

[↑ Back to docs](char_property_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `name`

```

namespace MeCab {

```

[↑ Back to docs](char_property_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](char_property_cpp_docs.md)

### `not`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `npos`

```

      if (pos != std::string::npos) {
        high = low.substr(pos + 2, low.size() - pos - 2);
```

[↑ Back to docs](char_property_cpp_docs.md)


## O

### `ofile`

```
                           const char *ufile,
                           const char *ofile) {
  char line[BUF_SIZE];
```

[↑ Back to docs](char_property_cpp_docs.md)

### `ofs`

```
  {
    std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
    CHECK_DIE(ofs) << "permission denied: " << ofile;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `ofstream`

```
  {
    std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
    CHECK_DIE(ofs) << "permission denied: " << ofile;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `open`

```

bool CharProperty::open(const Param &param) {
  const std::string prefix   = param.get<std::string>("dicdir");
```

[↑ Back to docs](char_property_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_cpp_docs.md)

### `out`

```

  // output binary table
  {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `output`

```

  // output binary table
  {
```

[↑ Back to docs](char_property_cpp_docs.md)


## P

### `Param`

```

bool CharProperty::open(const Param &param) {
  const std::string prefix   = param.get<std::string>("dicdir");
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `pair`

```

      category.insert(std::pair<std::string, CharInfo>(key, c));
      category_ary.push_back(key);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `param`

```
#include <sstream>
#include "param.h"
#include "mempool.h"
```

[↑ Back to docs](char_property_cpp_docs.md)

### `permission`

```
    std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
    CHECK_DIE(ofs) << "permission denied: " << ofile;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `pos`

```
      std::string high;
      size_t pos = low.find("..");

```

[↑ Back to docs](char_property_cpp_docs.md)

### `prefix`

```
bool CharProperty::open(const Param &param) {
  const std::string prefix   = param.get<std::string>("dicdir");
  const std::string filename = create_f...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `ptr`

```

  const char *ptr = cmmap_->begin();
  unsigned int csize;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `push_back`

```
    const char *s = read_ptr(&ptr, 32);
    clist_.push_back(s);
  }
```

[↑ Back to docs](char_property_cpp_docs.md)


## R

### `Range`

```
namespace {
struct Range {
  int low;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `range`

```
  size_t id = 0;
  std::vector<Range> range;
  std::map<std::string, CharInfo> category;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `read_ptr`

```
  for (unsigned int i = 0; i < csize; ++i) {
    const char *s = read_ptr(&ptr, 32);
    clist_.push_back(s);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `read_static`

```
  unsigned int csize;
  read_static<unsigned int>(&ptr, csize);

```

[↑ Back to docs](char_property_cpp_docs.md)

### `reinterpret_cast`

```

  map_ = reinterpret_cast<const CharInfo *>(ptr);

```

[↑ Back to docs](char_property_cpp_docs.md)

### `return`

```

  return n;
}
```

[↑ Back to docs](char_property_cpp_docs.md)

### `rewritten`

```

// this function must be rewritten.
void CharProperty::set_charset(const char *ct) {
```

[↑ Back to docs](char_property_cpp_docs.md)


## S

### `SPACE`

```

  CHECK_DIE(category.find("SPACE") != category.end())
      << "category [SPACE] is undefined";
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `second`

```

  CharInfo base = it->second;
  for (size_t i = 0; i < c.size(); ++i) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `set`

```
#include <vector>
#include <set>
#include <sstream>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `set_charset`

```
// this function must be rewritten.
void CharProperty::set_charset(const char *ct) {
  charset_ = decode_charset(ct);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `setting`

```
    std::cerr << cfile
              << " is not found. minimum setting is used" << std::endl;
    is = &iss;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `size`

```
                std::map<std::string, CharInfo> *category) {
  CHECK_DIE(c.size()) << "category size is empty";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `size_t`

```
  CharInfo base = it->second;
  for (size_t i = 0; i < c.size(); ++i) {
    std::map<std::string, CharInfo>::const_iterator it =
```

[↑ Back to docs](char_property_cpp_docs.md)

### `sizeof`

```

  size_t fsize = sizeof(unsigned int) +
      (32 * csize) + sizeof(unsigned int) * 0xffff;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `skip`

```
      for (size_t i = 1; i < size; ++i) {
        if (col[i][0] == '#') break;  // skip comments
        CHECK_DIE(category.find(std::string(col[i])) ...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `sstream`

```
#include <set>
#include <sstream>
#include "param.h"
```

[↑ Back to docs](char_property_cpp_docs.md)

### `static_cast`

```
int CharProperty::id(const char *key) const {
  for (int i = 0; i < static_cast<long>(clist_.size()); ++i)
    if (std::strcmp(key, clist_[i]) == 0) r...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `std`

```
  int high;
  std::vector<std::string> c;
};
```

[↑ Back to docs](char_property_cpp_docs.md)

### `strcmp`

```
  for (int i = 0; i < static_cast<long>(clist_.size()); ++i)
    if (std::strcmp(key, clist_[i]) == 0) return i;
  return -1;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `string`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
#include <fstream>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `strlen`

```

  CHECK_DIE(std::strlen(s) >= 3
            && s[0] == '0' && (s[1] == 'x' || s[1] == 'X'))
```

[↑ Back to docs](char_property_cpp_docs.md)

### `strncmp`

```
    // 0xFFFF..0xFFFF hoge hoge hgoe #
    if (std::strncmp(col[0], "0x", 2) == 0) {
      std::string low = col[0];
```

[↑ Back to docs](char_property_cpp_docs.md)

### `strncpy`

```
      std::fill(buf, buf + sizeof(buf), '\0');
      std::strncpy(buf, it->c_str(), sizeof(buf) - 1);
      ofs.write(reinterpret_cast<const char*>(bu...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `struct`

```
namespace {
struct Range {
  int low;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `substr`

```
      if (pos != std::string::npos) {
        high = low.substr(pos + 2, low.size() - pos - 2);
        low  = low.substr(0, pos);
```

[↑ Back to docs](char_property_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <string>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `table`

```

  std::vector<CharInfo> table(0xffff);
  {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `taku`

```
//
//  $Id: char_property.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](char_property_cpp_docs.md)

### `this`

```

// this function must be rewritten.
void CharProperty::set_charset(const char *ct) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `tmp`

```
  {
    std::vector<std::string> tmp;
    tmp.push_back("DEFAULT");
```

[↑ Back to docs](char_property_cpp_docs.md)

### `tokenize2`

```
    if (std::strlen(line) == 0 || line[0] == '#') continue;
    size_t size = tokenize2(line, "\t ", col, sizeof(col));
    CHECK_DIE(size >= 2) << "f...
```

[↑ Back to docs](char_property_cpp_docs.md)

### `too`

```

  CHECK_DIE(category.size() < 18) << "too many categories(>= 18)";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](char_property_cpp_docs.md)

### `type`

```
        << "category [" << c[i] << "] is undefined";
    base.type += (1 << it->second.default_type);
  }
```

[↑ Back to docs](char_property_cpp_docs.md)


## U

### `UNK_DEF_DEFAULT`

```

  std::istringstream iss2(UNK_DEF_DEFAULT);
  std::ifstream ifs2(ufile);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `ufile`

```
bool CharProperty::compile(const char *cfile,
                           const char *ufile,
                           const char *ofile) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `undefined`

```
  CHECK_DIE(it != category->end())
      << "category [" << c[0] << "] is undefined";

```

[↑ Back to docs](char_property_cpp_docs.md)

### `unk`

```

  std::set<std::string> unk;
  while (is2->getline(line, sizeof(line))) {
```

[↑ Back to docs](char_property_cpp_docs.md)

### `unsigned`

```
  const char *ptr = cmmap_->begin();
  unsigned int csize;
  read_static<unsigned int>(&ptr, csize);
```

[↑ Back to docs](char_property_cpp_docs.md)

### `used`

```
    std::cerr << cfile
              << " is not found. minimum setting is used" << std::endl;
    is = &iss;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `utils`

```
#include "char_property.h"
#include "utils.h"
#include "mmap.h"
```

[↑ Back to docs](char_property_cpp_docs.md)


## V

### `value`

```
            && s[0] == '0' && (s[1] == 'x' || s[1] == 'X'))
      << "no hex value: " << s;

```

[↑ Back to docs](char_property_cpp_docs.md)

### `vector`

```
#include <map>
#include <vector>
#include <set>
```

[↑ Back to docs](char_property_cpp_docs.md)

### `void`

```

void CharProperty::close() {
  MMAP_CLOSE(char, cmmap_);
```

[↑ Back to docs](char_property_cpp_docs.md)


## W

### `while`

```
  s += 2;
  while (*s) {
    int r = 0;
```

[↑ Back to docs](char_property_cpp_docs.md)

### `write`

```
    unsigned int size = static_cast<unsigned int>(category.size());
    ofs.write(reinterpret_cast<const char*>(&size), sizeof(size));
    for (std::v...
```

[↑ Back to docs](char_property_cpp_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
