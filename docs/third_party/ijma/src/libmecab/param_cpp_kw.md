# Keywords Index: param.cpp

**Source:** `third_party/ijma/src/libmecab/param.cpp`
**Total Keywords:** 163

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `allow`

```
    case 1: WHAT << "`" << argv[ind] << "` requres an argument";  break;
    case 2: WHAT << "`" << argv[ind] << "` dosen't allow an argument"; break;...
```

[↑ Back to docs](param_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `arg`

```
    size_t l = 1 + std::strlen(opts[i].name);
    if (opts[i].arg_description)
      l += (1 + std::strlen(opts[i].arg_description));
```

[↑ Back to docs](param_cpp_docs.md)

### `arg_description`

```
    size_t l = 1 + std::strlen(opts[i].name);
    if (opts[i].arg_description)
      l += (1 + std::strlen(opts[i].arg_description));
```

[↑ Back to docs](param_cpp_docs.md)

### `argc`

```

bool Param::open(int argc, char **argv, const Option *opts) {
  int ind = 0;
```

[↑ Back to docs](param_cpp_docs.md)

### `argument`

```
    case 0: WHAT << "unrecognized option `" << argv[ind] << "`"; break;
    case 1: WHAT << "`" << argv[ind] << "` requres an argument";  break;
    c...
```

[↑ Back to docs](param_cpp_docs.md)

### `argv`

```

bool Param::open(int argc, char **argv, const Option *opts) {
  int ind = 0;
```

[↑ Back to docs](param_cpp_docs.md)


## B

### `BUF_SIZE`

```
bool Param::open(const char *arg, const Option *opts) {
  char str[BUF_SIZE];
  std::strncpy(str, arg, sizeof(str));
```

[↑ Back to docs](param_cpp_docs.md)

### `begin`

```
void Param::dump_config(std::ostream *os) const {
  for (std::map<std::string, std::string>::const_iterator it = conf_.begin();
       it != conf_.end...
```

[↑ Back to docs](param_cpp_docs.md)

### `bool`

```

bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;
```

[↑ Back to docs](param_cpp_docs.md)

### `break`

```
            hit = true;
            break;
          }
```

[↑ Back to docs](param_cpp_docs.md)


## C

### `CHECK_FALSE`

```

  CHECK_FALSE(*p_ist) << "no such file or directory: " << filename;

```

[↑ Back to docs](param_cpp_docs.md)

### `COPYRIGHT`

```
                const Option *opts) {
  *help = std::string(COPYRIGHT) + "\nUsage: " +
      system_name + " [options] files\n";
```

[↑ Back to docs](param_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](param_cpp_docs.md)

### `c_str`

```
    const std::string key   = line.substr(0, s2 + 1);
    set<std::string>(key.c_str(), value, false);
  }
```

[↑ Back to docs](param_cpp_docs.md)

### `case`

```
  switch (_errno) {
    case 0: WHAT << "unrecognized option `" << argv[ind] << "`"; break;
    case 1: WHAT << "`" << argv[ind] << "` requres an argu...
```

[↑ Back to docs](param_cpp_docs.md)

### `char`

```

bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;
```

[↑ Back to docs](param_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_cpp_docs.md)

### `clear`

```

void Param::clear() {
  conf_.clear();
```

[↑ Back to docs](param_cpp_docs.md)

### `common`

```
#include "param.h"
#include "common.h"
#include "utils.h"
```

[↑ Back to docs](param_cpp_docs.md)

### `conf_`

```
void Param::dump_config(std::ostream *os) const {
  for (std::map<std::string, std::string>::const_iterator it = conf_.begin();
       it != conf_.end...
```

[↑ Back to docs](param_cpp_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](param_cpp_docs.md)

### `const`

```
                std::string *version,
                const std::string &system_name,
                const Option *opts) {
```

[↑ Back to docs](param_cpp_docs.md)

### `const_cast`

```
  unsigned int size = 1;
  ptr[0] = const_cast<char*>(PACKAGE);

```

[↑ Back to docs](param_cpp_docs.md)

### `const_iterator`

```
void Param::dump_config(std::ostream *os) const {
  for (std::map<std::string, std::string>::const_iterator it = conf_.begin();
       it != conf_.end...
```

[↑ Back to docs](param_cpp_docs.md)

### `continue`

```
    if (!line.size() ||
        (line.size() && (line[0] == ';' || line[0] == '#'))) continue;

```

[↑ Back to docs](param_cpp_docs.md)

### `cout`

```
  if (get<bool>("help")) {
    std::cout << help();
    return 0;
```

[↑ Back to docs](param_cpp_docs.md)

### `cpp`

```
//
//  $Id: param.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](param_cpp_docs.md)

### `cstdio`

```
#include <fstream>
#include <cstdio>
#include "param.h"
```

[↑ Back to docs](param_cpp_docs.md)


## D

### `DictUnit`

```

  const jma::DictUnit* dict = jma::JMA_Dictionary::instance()->getDict(filename);
  if(dict)
```

[↑ Back to docs](param_cpp_docs.md)

### `default_value`

```
  for (size_t i = 0; opts[i].name; ++i) {
    if (opts[i].default_value) set<std::string>
                                   (opts[i].name, opts[i].de...
```

[↑ Back to docs](param_cpp_docs.md)

### `define`

```

#define GOTO_ERROR(n) {                         \
    _errno = n;                                 \
```

[↑ Back to docs](param_cpp_docs.md)

### `description`

```
    size_t l = 1 + std::strlen(opts[i].name);
    if (opts[i].arg_description)
      l += (1 + std::strlen(opts[i].arg_description));
```

[↑ Back to docs](param_cpp_docs.md)

### `dict`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include <strstream>
```

[↑ Back to docs](param_cpp_docs.md)

### `directory`

```

  CHECK_FALSE(*p_ist) << "no such file or directory: " << filename;

```

[↑ Back to docs](param_cpp_docs.md)

### `dosen`

```
    case 1: WHAT << "`" << argv[ind] << "` requres an argument";  break;
    case 2: WHAT << "`" << argv[ind] << "` dosen't allow an argument"; break;...
```

[↑ Back to docs](param_cpp_docs.md)

### `dump_config`

```

void Param::dump_config(std::ostream *os) const {
  for (std::map<std::string, std::string>::const_iterator it = conf_.begin();
```

[↑ Back to docs](param_cpp_docs.md)


## E

### `ERROR_LABEL`

```
    _errno = n;                                 \
    goto ERROR_LABEL; } while (0)

```

[↑ Back to docs](param_cpp_docs.md)

### `else`

```
    p_ist.reset(new std::istrstream(dict->text_, dict->length_));
  else
    p_ist.reset(new std::ifstream(filename));
```

[↑ Back to docs](param_cpp_docs.md)

### `end`

```
#include "config.h"
#endif

```

[↑ Back to docs](param_cpp_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](param_cpp_docs.md)

### `endl`

```
       ++it) {
    *os << it->first << ": " << it->second << std::endl;
  }
```

[↑ Back to docs](param_cpp_docs.md)

### `error`

```
    size_t pos = line.find('=');
    CHECK_FALSE(pos != std::string::npos) << "format error: " << line;

```

[↑ Back to docs](param_cpp_docs.md)


## F

### `false`

```
    const std::string key   = line.substr(0, s2 + 1);
    set<std::string>(key.c_str(), value, false);
  }
```

[↑ Back to docs](param_cpp_docs.md)

### `file`

```
  *help = std::string(COPYRIGHT) + "\nUsage: " +
      system_name + " [options] files\n";

```

[↑ Back to docs](param_cpp_docs.md)

### `filename`

```

bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;
```

[↑ Back to docs](param_cpp_docs.md)

### `files`

```
  *help = std::string(COPYRIGHT) + "\nUsage: " +
      system_name + " [options] files\n";

```

[↑ Back to docs](param_cpp_docs.md)

### `find`

```

    size_t pos = line.find('=');
    CHECK_FALSE(pos != std::string::npos) << "format error: " << line;
```

[↑ Back to docs](param_cpp_docs.md)

### `first`

```
       ++it) {
    *os << it->first << ": " << it->second << std::endl;
  }
```

[↑ Back to docs](param_cpp_docs.md)

### `for`

```
  size_t max = 0;
  for (size_t i = 0; opts[i].name; ++i) {
    size_t l = 1 + std::strlen(opts[i].name);
```

[↑ Back to docs](param_cpp_docs.md)

### `format`

```
    size_t pos = line.find('=');
    CHECK_FALSE(pos != std::string::npos) << "format error: " << line;

```

[↑ Back to docs](param_cpp_docs.md)

### `fstream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include <cstdio>
```

[↑ Back to docs](param_cpp_docs.md)


## G

### `GOTO_ERROR`

```

#define GOTO_ERROR(n) {                         \
    _errno = n;                                 \
```

[↑ Back to docs](param_cpp_docs.md)

### `get`

```

  const jma::DictUnit* dict = jma::JMA_Dictionary::instance()->getDict(filename);
  if(dict)
```

[↑ Back to docs](param_cpp_docs.md)

### `getline`

```
  std::string line;
  while (std::getline(*p_ist, line)) {
    if (!line.size() ||
```

[↑ Back to docs](param_cpp_docs.md)

### `goto`

```
    _errno = n;                                 \
    goto ERROR_LABEL; } while (0)

```

[↑ Back to docs](param_cpp_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](param_cpp_docs.md)

### `help`

```

void init_param(std::string *help,
                std::string *version,
```

[↑ Back to docs](param_cpp_docs.md)

### `help_`

```

  init_param(&help_, &version_, system_name_, opts);

```

[↑ Back to docs](param_cpp_docs.md)

### `help_version`

```

int Param::help_version() const {
  if (get<bool>("help")) {
```

[↑ Back to docs](param_cpp_docs.md)

### `hit`

```

        bool hit = false;
        size_t i = 0;
```

[↑ Back to docs](param_cpp_docs.md)


## I

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](param_cpp_docs.md)

### `ifstream`

```
  else
    p_ist.reset(new std::ifstream(filename));

```

[↑ Back to docs](param_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include <cstdio>
```

[↑ Back to docs](param_cpp_docs.md)

### `ind`

```

    size_t pos = line.find('=');
    CHECK_FALSE(pos != std::string::npos) << "format error: " << line;
```

[↑ Back to docs](param_cpp_docs.md)

### `init_param`

```

void init_param(std::string *help,
                std::string *version,
```

[↑ Back to docs](param_cpp_docs.md)

### `instance`

```

  const jma::DictUnit* dict = jma::JMA_Dictionary::instance()->getDict(filename);
  if(dict)
```

[↑ Back to docs](param_cpp_docs.md)

### `int`

```

bool Param::open(int argc, char **argv, const Option *opts) {
  int ind = 0;
```

[↑ Back to docs](param_cpp_docs.md)

### `isspace`

```
    size_t s1, s2;
    for (s1 = pos+1; s1 < line.size() && isspace(line[s1]); s1++);
    for (s2 = pos-1; static_cast<long>(s2) >= 0 && isspace(line[...
```

[↑ Back to docs](param_cpp_docs.md)

### `istream`

```
bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](param_cpp_docs.md)

### `istrstream`

```
  if(dict)
    p_ist.reset(new std::istrstream(dict->text_, dict->length_));
  else
```

[↑ Back to docs](param_cpp_docs.md)


## J

### `JMA_Dictionary`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include <strstream>
```

[↑ Back to docs](param_cpp_docs.md)

### `jma`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include <strstream>
```

[↑ Back to docs](param_cpp_docs.md)

### `jma_dictionary`

```

#include "jma_dictionary.h" // JMA_Dictionary
#include <strstream>
```

[↑ Back to docs](param_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_cpp_docs.md)

### `key`

```
    const std::string value = line.substr(s1, line.size() - s1);
    const std::string key   = line.substr(0, s2 + 1);
    set<std::string>(key.c_str(...
```

[↑ Back to docs](param_cpp_docs.md)


## L

### `len`

```
  for (size_t i = 0; opts[i].name; ++i) {
    size_t l = 1 + std::strlen(opts[i].name);
    if (opts[i].arg_description)
```

[↑ Back to docs](param_cpp_docs.md)

### `length_`

```
  if(dict)
    p_ist.reset(new std::istrstream(dict->text_, dict->length_));
  else
```

[↑ Back to docs](param_cpp_docs.md)

### `line`

```

  std::string line;
  while (std::getline(*p_ist, line)) {
```

[↑ Back to docs](param_cpp_docs.md)

### `load`

```

bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;
```

[↑ Back to docs](param_cpp_docs.md)

### `long`

```
    for (s1 = pos+1; s1 < line.size() && isspace(line[s1]); s1++);
    for (s2 = pos-1; static_cast<long>(s2) >= 0 && isspace(line[s2]); s2--);
    co...
```

[↑ Back to docs](param_cpp_docs.md)


## M

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `map`

```
void Param::dump_config(std::ostream *os) const {
  for (std::map<std::string, std::string>::const_iterator it = conf_.begin();
       it != conf_.end...
```

[↑ Back to docs](param_cpp_docs.md)

### `max`

```

  size_t max = 0;
  for (size_t i = 0; opts[i].name; ++i) {
```

[↑ Back to docs](param_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](param_cpp_docs.md)

### `name`

```

namespace MeCab {

```

[↑ Back to docs](param_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](param_cpp_docs.md)

### `new`

```
  if(dict)
    p_ist.reset(new std::istrstream(dict->text_, dict->length_));
  else
```

[↑ Back to docs](param_cpp_docs.md)

### `nlen`

```
        for (i = 0; opts[i].name; ++i) {
          size_t nlen = std::strlen(opts[i].name);
          if (nlen == len && std::strncmp(&argv[ind][2],
```

[↑ Back to docs](param_cpp_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `npos`

```
    size_t pos = line.find('=');
    CHECK_FALSE(pos != std::string::npos) << "format error: " << line;

```

[↑ Back to docs](param_cpp_docs.md)


## O

### `Option`

```
                const std::string &system_name,
                const Option *opts) {
  *help = std::string(COPYRIGHT) + "\nUsage: " +
```

[↑ Back to docs](param_cpp_docs.md)

### `open`

```

bool Param::open(int argc, char **argv, const Option *opts) {
  int ind = 0;
```

[↑ Back to docs](param_cpp_docs.md)

### `option`

```
  *help = std::string(COPYRIGHT) + "\nUsage: " +
      system_name + " [options] files\n";

```

[↑ Back to docs](param_cpp_docs.md)

### `options`

```
  *help = std::string(COPYRIGHT) + "\nUsage: " +
      system_name + " [options] files\n";

```

[↑ Back to docs](param_cpp_docs.md)

### `opts`

```
                const std::string &system_name,
                const Option *opts) {
  *help = std::string(COPYRIGHT) + "\nUsage: " +
```

[↑ Back to docs](param_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_cpp_docs.md)

### `ostream`

```

void Param::dump_config(std::ostream *os) const {
  for (std::map<std::string, std::string>::const_iterator it = conf_.begin();
```

[↑ Back to docs](param_cpp_docs.md)

### `others`

```
    } else {
      rest_.push_back(std::string(argv[ind]));  // others
    }
```

[↑ Back to docs](param_cpp_docs.md)


## P

### `PACKAGE`

```

  *version = std::string(PACKAGE) + " of " + VERSION + '\n';

```

[↑ Back to docs](param_cpp_docs.md)

### `Param`

```

void Param::dump_config(std::ostream *os) const {
  for (std::map<std::string, std::string>::const_iterator it = conf_.begin();
```

[↑ Back to docs](param_cpp_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `p_ist`

```
bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](param_cpp_docs.md)

### `param`

```
//
//  $Id: param.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](param_cpp_docs.md)

### `pos`

```

    size_t pos = line.find('=');
    CHECK_FALSE(pos != std::string::npos) << "format error: " << line;
```

[↑ Back to docs](param_cpp_docs.md)

### `ptr`

```
bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](param_cpp_docs.md)

### `push_back`

```
    } else {
      rest_.push_back(std::string(argv[ind]));  // others
    }
```

[↑ Back to docs](param_cpp_docs.md)


## R

### `requres`

```
    case 0: WHAT << "unrecognized option `" << argv[ind] << "`"; break;
    case 1: WHAT << "`" << argv[ind] << "` requres an argument";  break;
    c...
```

[↑ Back to docs](param_cpp_docs.md)

### `reset`

```
  if(dict)
    p_ist.reset(new std::istrstream(dict->text_, dict->length_));
  else
```

[↑ Back to docs](param_cpp_docs.md)

### `rest_`

```
    } else {
      rest_.push_back(std::string(argv[ind]));  // others
    }
```

[↑ Back to docs](param_cpp_docs.md)

### `return`

```
  *help += '\n';
  return;
}
```

[↑ Back to docs](param_cpp_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `scanning`

```
        size_t len = (size_t)(s - &argv[ind][2]);
        if (len == 0) return true;  // stop the scanning

```

[↑ Back to docs](param_cpp_docs.md)

### `scoped_ptr`

```
bool Param::load(const char *filename) {
  scoped_ptr<std::istream> p_ist;

```

[↑ Back to docs](param_cpp_docs.md)

### `second`

```
       ++it) {
    *os << it->first << ": " << it->second << std::endl;
  }
```

[↑ Back to docs](param_cpp_docs.md)

### `set`

```
  if(dict)
    p_ist.reset(new std::istrstream(dict->text_, dict->length_));
  else
```

[↑ Back to docs](param_cpp_docs.md)

### `short`

```
    *help += " -";
    *help += opts[i].short_name;
    *help += ", --";
```

[↑ Back to docs](param_cpp_docs.md)

### `short_name`

```
    *help += " -";
    *help += opts[i].short_name;
    *help += ", --";
```

[↑ Back to docs](param_cpp_docs.md)

### `size`

```

  size_t max = 0;
  for (size_t i = 0; opts[i].name; ++i) {
```

[↑ Back to docs](param_cpp_docs.md)

### `size_t`

```

  size_t max = 0;
  for (size_t i = 0; opts[i].name; ++i) {
```

[↑ Back to docs](param_cpp_docs.md)

### `sizeof`

```
  char str[BUF_SIZE];
  std::strncpy(str, arg, sizeof(str));
  char* ptr[64];
```

[↑ Back to docs](param_cpp_docs.md)

### `static_cast`

```
    for (s1 = pos+1; s1 < line.size() && isspace(line[s1]); s1++);
    for (s2 = pos-1; static_cast<long>(s2) >= 0 && isspace(line[s2]); s2--);
    co...
```

[↑ Back to docs](param_cpp_docs.md)

### `std`

```
#include <fstream>
#include <cstdio>
#include "param.h"
```

[↑ Back to docs](param_cpp_docs.md)

### `stop`

```
        size_t len = (size_t)(s - &argv[ind][2]);
        if (len == 0) return true;  // stop the scanning

```

[↑ Back to docs](param_cpp_docs.md)

### `str`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include <cstdio>
```

[↑ Back to docs](param_cpp_docs.md)

### `string`

```
#include "utils.h"
#include "string_buffer.h"

```

[↑ Back to docs](param_cpp_docs.md)

### `string_buffer`

```
#include "utils.h"
#include "string_buffer.h"

```

[↑ Back to docs](param_cpp_docs.md)

### `strlen`

```
  for (size_t i = 0; opts[i].name; ++i) {
    size_t l = 1 + std::strlen(opts[i].name);
    if (opts[i].arg_description)
```

[↑ Back to docs](param_cpp_docs.md)

### `strncmp`

```
          size_t nlen = std::strlen(opts[i].name);
          if (nlen == len && std::strncmp(&argv[ind][2],
                                          ...
```

[↑ Back to docs](param_cpp_docs.md)

### `strncpy`

```
  char str[BUF_SIZE];
  std::strncpy(str, arg, sizeof(str));
  char* ptr[64];
```

[↑ Back to docs](param_cpp_docs.md)

### `strstream`

```
#include "jma_dictionary.h" // JMA_Dictionary
#include <strstream>

```

[↑ Back to docs](param_cpp_docs.md)

### `substr`

```
    for (s2 = pos-1; static_cast<long>(s2) >= 0 && isspace(line[s2]); s2--);
    const std::string value = line.substr(s1, line.size() - s1);
    cons...
```

[↑ Back to docs](param_cpp_docs.md)

### `such`

```

  CHECK_FALSE(*p_ist) << "no such file or directory: " << filename;

```

[↑ Back to docs](param_cpp_docs.md)

### `switch`

```
ERROR_LABEL:
  switch (_errno) {
    case 0: WHAT << "unrecognized option `" << argv[ind] << "`"; break;
```

[↑ Back to docs](param_cpp_docs.md)

### `system_name`

```
                std::string *version,
                const std::string &system_name,
                const Option *opts) {
```

[↑ Back to docs](param_cpp_docs.md)

### `system_name_`

```
  if (argc <= 0) {
    system_name_ = "unknown";
    return true;  // this is not error
```

[↑ Back to docs](param_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](param_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](param_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](param_cpp_docs.md)

### `taku`

```
//
//  $Id: param.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](param_cpp_docs.md)

### `text_`

```
  if(dict)
    p_ist.reset(new std::istrstream(dict->text_, dict->length_));
  else
```

[↑ Back to docs](param_cpp_docs.md)

### `the`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)

### `this`

```
    system_name_ = "unknown";
    return true;  // this is not error
  }
```

[↑ Back to docs](param_cpp_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](param_cpp_docs.md)


## U

### `unknown`

```
  if (argc <= 0) {
    system_name_ = "unknown";
    return true;  // this is not error
```

[↑ Back to docs](param_cpp_docs.md)

### `unrecognized`

```
  switch (_errno) {
    case 0: WHAT << "unrecognized option `" << argv[ind] << "`"; break;
    case 1: WHAT << "`" << argv[ind] << "` requres an argu...
```

[↑ Back to docs](param_cpp_docs.md)

### `unsigned`

```
  char* ptr[64];
  unsigned int size = 1;
  ptr[0] = const_cast<char*>(PACKAGE);
```

[↑ Back to docs](param_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](param_cpp_docs.md)

### `utils`

```
#include "common.h"
#include "utils.h"
#include "string_buffer.h"
```

[↑ Back to docs](param_cpp_docs.md)


## V

### `VERSION`

```

  *version = std::string(PACKAGE) + " of " + VERSION + '\n';

```

[↑ Back to docs](param_cpp_docs.md)

### `value`

```
    for (s2 = pos-1; static_cast<long>(s2) >= 0 && isspace(line[s2]); s2--);
    const std::string value = line.substr(s1, line.size() - s1);
    cons...
```

[↑ Back to docs](param_cpp_docs.md)

### `version`

```
void init_param(std::string *help,
                std::string *version,
                const std::string &system_name,
```

[↑ Back to docs](param_cpp_docs.md)

### `version_`

```

  init_param(&help_, &version_, system_name_, opts);

```

[↑ Back to docs](param_cpp_docs.md)

### `void`

```

void init_param(std::string *help,
                std::string *version,
```

[↑ Back to docs](param_cpp_docs.md)


## W

### `WHAT`

```
  switch (_errno) {
    case 0: WHAT << "unrecognized option `" << argv[ind] << "`"; break;
    case 1: WHAT << "`" << argv[ind] << "` requres an argu...
```

[↑ Back to docs](param_cpp_docs.md)

### `while`

```
  std::string line;
  while (std::getline(*p_ist, line)) {
    if (!line.size() ||
```

[↑ Back to docs](param_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](param_cpp_docs.md)


## _

### `_errno`

```
  int ind = 0;
  int _errno = 0;

```

[↑ Back to docs](param_cpp_docs.md)

### `_max`

```
      l += (1 + std::strlen(opts[i].arg_description));
    max = _max(l, max);
  }
```

[↑ Back to docs](param_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
