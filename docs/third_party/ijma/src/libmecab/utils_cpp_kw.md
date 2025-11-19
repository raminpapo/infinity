# Keywords Index: utils.cpp

**Source:** `third_party/ijma/src/libmecab/utils.cpp`
**Total Keywords:** 159

---


## A

### `ASCII`

```
  else if (tmp == "ascii")
    return ASCII;

```

[↑ Back to docs](utils_cpp_docs.md)

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `ascii`

```
    return UTF16LE;
  else if (tmp == "ascii")
    return ASCII;
```

[↑ Back to docs](utils_cpp_docs.md)


## B

### `bar`

```

int progress_bar(const char* message, size_t current, size_t total) {
  static char bar[] = "###########################################";
```

[↑ Back to docs](utils_cpp_docs.md)

### `bar_len`

```
  int cur_percentage  = static_cast<int>(100.0 * current/total);
  int bar_len = static_cast<int>(1.0 * current*scale/total);

```

[↑ Back to docs](utils_cpp_docs.md)

### `bool`

```
  int len = static_cast<int>(s->size()) - 1;
  bool ok = false;
  for (; len >= 0; --len) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `break`

```
      ok = true;
      break;
    }
```

[↑ Back to docs](utils_cpp_docs.md)


## C

### `CHECK_DIE`

```
  hFind = FindFirstFile(pat.c_str(), &wfd);
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
```

[↑ Back to docs](utils_cpp_docs.md)

### `CP932`

```
      tmp == "shift_jis" || tmp == "cp932")
    return CP932;
  else if (tmp == "euc"   || tmp == "euc_jp" ||
```

[↑ Back to docs](utils_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](utils_cpp_docs.md)

### `c_str`

```
  const std::string pat = create_filename(path, "*.csv");
  hFind = FindFirstFile(pat.c_str(), &wfd);
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
```

[↑ Back to docs](utils_cpp_docs.md)

### `char`

```

int decode_charset(const char *charset) {
  std::string tmp = charset;
```

[↑ Back to docs](utils_cpp_docs.md)

### `charset`

```

int decode_charset(const char *charset) {
  std::string tmp = charset;
```

[↑ Back to docs](utils_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_cpp_docs.md)

### `clear`

```
                           std::vector<std::string> *dics) {
  dics->clear();

```

[↑ Back to docs](utils_cpp_docs.md)

### `closedir`

```
  }
  closedir(dir);
#endif
```

[↑ Back to docs](utils_cpp_docs.md)

### `common`

```
#include "mecab.h"
#include "common.h"
#include "utils.h"
```

[↑ Back to docs](utils_cpp_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](utils_cpp_docs.md)

### `const`

```

int decode_charset(const char *charset) {
  std::string tmp = charset;
```

[↑ Back to docs](utils_cpp_docs.md)

### `cp932`

```
  if (tmp == "sjis"  || tmp == "shift-jis" ||
      tmp == "shift_jis" || tmp == "cp932")
    return CP932;
```

[↑ Back to docs](utils_cpp_docs.md)

### `cpp`

```
//
//  $Id: utils.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `create_filename`

```

std::string create_filename(const std::string &path,
                            const std::string &file) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `cstring`

```
#include <fstream>
#include <cstring>

```

[↑ Back to docs](utils_cpp_docs.md)

### `csv`

```

void enum_csv_dictionaries(const char *path,
                           std::vector<std::string> *dics) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `cur_percentage`

```

  int cur_percentage  = static_cast<int>(100.0 * current/total);
  int bar_len = static_cast<int>(1.0 * current*scale/total);
```

[↑ Back to docs](utils_cpp_docs.md)

### `current`

```

int progress_bar(const char* message, size_t current, size_t total) {
  static char bar[] = "###########################################";
```

[↑ Back to docs](utils_cpp_docs.md)


## D

### `DICRC`

```
  param->set<std::string>("dicdir", dicdir, true);
  dicdir = create_filename(dicdir, DICRC);

```

[↑ Back to docs](utils_cpp_docs.md)

### `DIR`

```

#ifdef HAVE_DIRENT_H
#include <dirent.h>
```

[↑ Back to docs](utils_cpp_docs.md)

### `DllInstance`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
extern HINSTANCE DllInstance;
#endif
```

[↑ Back to docs](utils_cpp_docs.md)

### `d_name`

```
       dp = readdir(dir)) {
    const std::string tmp = dp->d_name;
    if (tmp.size() >= 5) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `decode_charset`

```

int decode_charset(const char *charset) {
  std::string tmp = charset;
```

[↑ Back to docs](utils_cpp_docs.md)

### `default`

```

  return UTF8;  // default is UTF8
}
```

[↑ Back to docs](utils_cpp_docs.md)

### `defined`

```

#if defined(_WIN32) && !defined(__CYGWIN__)
extern HINSTANCE DllInstance;
```

[↑ Back to docs](utils_cpp_docs.md)

### `dicdir`

```
bool load_dictionary_resource(Param *param) {
  std::string dicdir = param->get<std::string>("dicdir");
  if (dicdir.empty()) dicdir = ".";  // curren...
```

[↑ Back to docs](utils_cpp_docs.md)

### `dics`

```
void enum_csv_dictionaries(const char *path,
                           std::vector<std::string> *dics) {
  dics->clear();
```

[↑ Back to docs](utils_cpp_docs.md)

### `dir`

```
#ifdef HAVE_DIRENT_H
#include <dirent.h>
#endif
```

[↑ Back to docs](utils_cpp_docs.md)

### `directory`

```
  DIR *dir = opendir(path);
  CHECK_DIE(dir) << "no such directory: " << path;

```

[↑ Back to docs](utils_cpp_docs.md)

### `dirent`

```
#ifdef HAVE_DIRENT_H
#include <dirent.h>
#endif
```

[↑ Back to docs](utils_cpp_docs.md)

### `dst`

```
                    const std::string &src,
                    const std::string &dst) {
  size_t pos = s->find(src);
```

[↑ Back to docs](utils_cpp_docs.md)


## E

### `EUC_JP`

```
           tmp == "euc-jp")
    return EUC_JP;
  else if (tmp == "utf8" || tmp == "utf_8" ||
```

[↑ Back to docs](utils_cpp_docs.md)

### `Error`

```
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
  do {
```

[↑ Back to docs](utils_cpp_docs.md)

### `else`

```
    return CP932;
  else if (tmp == "euc"   || tmp == "euc_jp" ||
           tmp == "euc-jp")
```

[↑ Back to docs](utils_cpp_docs.md)

### `empty`

```
  std::string dicdir = param->get<std::string>("dicdir");
  if (dicdir.empty()) dicdir = ".";  // current
  param->set<std::string>("dicdir", dicdir, ...
```

[↑ Back to docs](utils_cpp_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](utils_cpp_docs.md)

### `enum_csv_dictionaries`

```

void enum_csv_dictionaries(const char *path,
                           std::vector<std::string> *dics) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `escape_csv_element`

```

bool escape_csv_element(std::string *w) {
  if (w->find(',') != std::string::npos ||
```

[↑ Back to docs](utils_cpp_docs.md)

### `euc`

```
    return CP932;
  else if (tmp == "euc"   || tmp == "euc_jp" ||
           tmp == "euc-jp")
```

[↑ Back to docs](utils_cpp_docs.md)

### `euc_jp`

```
    return CP932;
  else if (tmp == "euc"   || tmp == "euc_jp" ||
           tmp == "euc-jp")
```

[↑ Back to docs](utils_cpp_docs.md)

### `ext`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
extern HINSTANCE DllInstance;
#endif
```

[↑ Back to docs](utils_cpp_docs.md)

### `extern`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
extern HINSTANCE DllInstance;
#endif
```

[↑ Back to docs](utils_cpp_docs.md)


## F

### `File`

```
  const std::string pat = create_filename(path, "*.csv");
  hFind = FindFirstFile(pat.c_str(), &wfd);
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
```

[↑ Back to docs](utils_cpp_docs.md)

### `FindClose`

```
  } while (FindNextFile(hFind, &wfd));
  FindClose(hFind);
#else
```

[↑ Back to docs](utils_cpp_docs.md)

### `FindFirstFile`

```
  const std::string pat = create_filename(path, "*.csv");
  hFind = FindFirstFile(pat.c_str(), &wfd);
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
```

[↑ Back to docs](utils_cpp_docs.md)

### `FindNextFile`

```
    dics->push_back(tmp);
  } while (FindNextFile(hFind, &wfd));
  FindClose(hFind);
```

[↑ Back to docs](utils_cpp_docs.md)

### `false`

```
  int len = static_cast<int>(s->size()) - 1;
  bool ok = false;
  for (; len >= 0; --len) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `fflush`

```
      printf("\r");
    fflush(stdout);
  }
```

[↑ Back to docs](utils_cpp_docs.md)

### `file`

```

std::string create_filename(const std::string &path,
                            const std::string &file) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `find`

```
                    const std::string &dst) {
  size_t pos = s->find(src);
  if (pos != std::string::npos)
```

[↑ Back to docs](utils_cpp_docs.md)

### `for`

```
  bool ok = false;
  for (; len >= 0; --len) {
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](utils_cpp_docs.md)

### `fstream`

```
#include <iostream>
#include <fstream>
#include <cstring>
```

[↑ Back to docs](utils_cpp_docs.md)


## G

### `Get`

```
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
  do {
```

[↑ Back to docs](utils_cpp_docs.md)

### `get`

```
bool load_dictionary_resource(Param *param) {
  std::string dicdir = param->get<std::string>("dicdir");
  if (dicdir.empty()) dicdir = ".";  // curren...
```

[↑ Back to docs](utils_cpp_docs.md)


## H

### `HANDLE`

```
  WIN32_FIND_DATA wfd;
  HANDLE hFind;
  const std::string pat = create_filename(path, "*.csv");
```

[↑ Back to docs](utils_cpp_docs.md)

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](utils_cpp_docs.md)

### `HAVE_DIRENT_H`

```

#ifdef HAVE_DIRENT_H
#include <dirent.h>
```

[↑ Back to docs](utils_cpp_docs.md)

### `HAVE_SYS_TYPES_H`

```

#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
```

[↑ Back to docs](utils_cpp_docs.md)

### `HAVE_WINDOWS_H`

```

#ifdef HAVE_WINDOWS_H
#include <windows.h>
```

[↑ Back to docs](utils_cpp_docs.md)

### `HINSTANCE`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
extern HINSTANCE DllInstance;
#endif
```

[↑ Back to docs](utils_cpp_docs.md)

### `Handle`

```
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
  do {
```

[↑ Back to docs](utils_cpp_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
  hFind = FindFirstFile(pat.c_str(), &wfd);
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
```

[↑ Back to docs](utils_cpp_docs.md)

### `Invalid`

```
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
  do {
```

[↑ Back to docs](utils_cpp_docs.md)

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](utils_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
#include <fstream>
```

[↑ Back to docs](utils_cpp_docs.md)

### `int`

```

int decode_charset(const char *charset) {
  std::string tmp = charset;
```

[↑ Back to docs](utils_cpp_docs.md)

### `iostream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
#include <fstream>
```

[↑ Back to docs](utils_cpp_docs.md)


## J

### `jis`

```
  toLower(&tmp);
  if (tmp == "sjis"  || tmp == "shift-jis" ||
      tmp == "shift_jis" || tmp == "cp932")
```

[↑ Back to docs](utils_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_cpp_docs.md)


## L

### `Last`

```
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
  do {
```

[↑ Back to docs](utils_cpp_docs.md)

### `len`

```

std::string create_filename(const std::string &path,
                            const std::string &file) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `load`

```

bool load_dictionary_resource(Param *param) {
  std::string dicdir = param->get<std::string>("dicdir");
```

[↑ Back to docs](utils_cpp_docs.md)

### `load_dictionary_resource`

```

bool load_dictionary_resource(Param *param) {
  std::string dicdir = param->get<std::string>("dicdir");
```

[↑ Back to docs](utils_cpp_docs.md)


## M

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `mecab`

```

#include "mecab.h"
#include "common.h"
```

[↑ Back to docs](utils_cpp_docs.md)

### `message`

```

int progress_bar(const char* message, size_t current, size_t total) {
  static char bar[] = "###########################################";
```

[↑ Back to docs](utils_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](utils_cpp_docs.md)

### `namespace`

```

using namespace std;

```

[↑ Back to docs](utils_cpp_docs.md)

### `npos`

```
  size_t pos = s->find(src);
  if (pos != std::string::npos)
    s->replace(pos, src.size(), dst);
```

[↑ Back to docs](utils_cpp_docs.md)


## O

### `opendir`

```
#else
  DIR *dir = opendir(path);
  CHECK_DIE(dir) << "no such directory: " << path;
```

[↑ Back to docs](utils_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_cpp_docs.md)


## P

### `Param`

```

bool load_dictionary_resource(Param *param) {
  std::string dicdir = param->get<std::string>("dicdir");
```

[↑ Back to docs](utils_cpp_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `param`

```
#include "utils.h"
#include "param.h"

```

[↑ Back to docs](utils_cpp_docs.md)

### `pat`

```

std::string create_filename(const std::string &path,
                            const std::string &file) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `path`

```

std::string create_filename(const std::string &path,
                            const std::string &file) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `pos`

```
                    const std::string &dst) {
  size_t pos = s->find(src);
  if (pos != std::string::npos)
```

[↑ Back to docs](utils_cpp_docs.md)

### `prev`

```
  static int scale = sizeof(bar) - 1;
  static int prev = 0;

```

[↑ Back to docs](utils_cpp_docs.md)

### `printf`

```
  if (prev != cur_percentage) {
    printf("%s: %3d%% |%.*s%*s| ", message, cur_percentage,
           bar_len, bar, scale - bar_len, "");
```

[↑ Back to docs](utils_cpp_docs.md)

### `progress_bar`

```

int progress_bar(const char* message, size_t current, size_t total) {
  static char bar[] = "###########################################";
```

[↑ Back to docs](utils_cpp_docs.md)

### `push_back`

```
    std::string tmp = create_filename(path, wfd.cFileName);
    dics->push_back(tmp);
  } while (FindNextFile(hFind, &wfd));
```

[↑ Back to docs](utils_cpp_docs.md)


## R

### `readdir`

```

  for (struct dirent *dp = readdir(dir);
       dp;
```

[↑ Back to docs](utils_cpp_docs.md)

### `remove_filename`

```

void remove_filename(std::string *s) {
  int len = static_cast<int>(s->size()) - 1;
```

[↑ Back to docs](utils_cpp_docs.md)

### `remove_pathname`

```

void remove_pathname(std::string *s) {
  int len = static_cast<int>(s->size()) - 1;
```

[↑ Back to docs](utils_cpp_docs.md)

### `replace`

```

void replace_string(std::string *s,
                    const std::string &src,
```

[↑ Back to docs](utils_cpp_docs.md)

### `replace_string`

```

void replace_string(std::string *s,
                    const std::string &src,
```

[↑ Back to docs](utils_cpp_docs.md)

### `reports`

```
  CHECK_DIE(hFind != INVALID_HANDLE_VALUE)
      << "Invalid File Handle. Get Last Error reports";
  do {
```

[↑ Back to docs](utils_cpp_docs.md)

### `return`

```
      tmp == "shift_jis" || tmp == "cp932")
    return CP932;
  else if (tmp == "euc"   || tmp == "euc_jp" ||
```

[↑ Back to docs](utils_cpp_docs.md)


## S

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `scale`

```
  static char bar[] = "###########################################";
  static int scale = sizeof(bar) - 1;
  static int prev = 0;
```

[↑ Back to docs](utils_cpp_docs.md)

### `set`

```

int decode_charset(const char *charset) {
  std::string tmp = charset;
```

[↑ Back to docs](utils_cpp_docs.md)

### `shift`

```
  toLower(&tmp);
  if (tmp == "sjis"  || tmp == "shift-jis" ||
      tmp == "shift_jis" || tmp == "cp932")
```

[↑ Back to docs](utils_cpp_docs.md)

### `shift_jis`

```
  if (tmp == "sjis"  || tmp == "shift-jis" ||
      tmp == "shift_jis" || tmp == "cp932")
    return CP932;
```

[↑ Back to docs](utils_cpp_docs.md)

### `size`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  if (s.size() && s[s.size()-1] != '\\') s += '\\';
#else
```

[↑ Back to docs](utils_cpp_docs.md)

### `size_t`

```
                    const std::string &dst) {
  size_t pos = s->find(src);
  if (pos != std::string::npos)
```

[↑ Back to docs](utils_cpp_docs.md)

### `sizeof`

```
  static char bar[] = "###########################################";
  static int scale = sizeof(bar) - 1;
  static int prev = 0;
```

[↑ Back to docs](utils_cpp_docs.md)

### `sjis`

```
  toLower(&tmp);
  if (tmp == "sjis"  || tmp == "shift-jis" ||
      tmp == "shift_jis" || tmp == "cp932")
```

[↑ Back to docs](utils_cpp_docs.md)

### `src`

```
void replace_string(std::string *s,
                    const std::string &src,
                    const std::string &dst) {
```

[↑ Back to docs](utils_cpp_docs.md)

### `static`

```
void remove_filename(std::string *s) {
  int len = static_cast<int>(s->size()) - 1;
  bool ok = false;
```

[↑ Back to docs](utils_cpp_docs.md)

### `static_cast`

```
void remove_filename(std::string *s) {
  int len = static_cast<int>(s->size()) - 1;
  bool ok = false;
```

[↑ Back to docs](utils_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](utils_cpp_docs.md)

### `stdout`

```
      printf("\r");
    fflush(stdout);
  }
```

[↑ Back to docs](utils_cpp_docs.md)

### `string`

```
#include <fstream>
#include <cstring>

```

[↑ Back to docs](utils_cpp_docs.md)

### `struct`

```

  for (struct dirent *dp = readdir(dir);
       dp;
```

[↑ Back to docs](utils_cpp_docs.md)

### `substr`

```
  if (ok)
    *s = s->substr(0, len);
  else
```

[↑ Back to docs](utils_cpp_docs.md)

### `such`

```
  DIR *dir = opendir(path);
  CHECK_DIE(dir) << "no such directory: " << path;

```

[↑ Back to docs](utils_cpp_docs.md)

### `sys`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](utils_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](utils_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](utils_cpp_docs.md)

### `taku`

```
//
//  $Id: utils.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](utils_cpp_docs.md)

### `tmp`

```
int decode_charset(const char *charset) {
  std::string tmp = charset;
  toLower(&tmp);
```

[↑ Back to docs](utils_cpp_docs.md)

### `total`

```

int progress_bar(const char* message, size_t current, size_t total) {
  static char bar[] = "###########################################";
```

[↑ Back to docs](utils_cpp_docs.md)

### `true`

```
    if ((*s)[len] == '\\') {
      ok = true;
      break;
```

[↑ Back to docs](utils_cpp_docs.md)

### `types`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](utils_cpp_docs.md)


## U

### `UTF16`

```
           tmp == "utf-16")
    return UTF16;
  else if (tmp == "utf16be" || tmp == "utf_16be" ||
```

[↑ Back to docs](utils_cpp_docs.md)

### `UTF16BE`

```
           tmp == "utf-16be")
    return UTF16BE;
  else if (tmp == "utf16le" || tmp == "utf_16le" ||
```

[↑ Back to docs](utils_cpp_docs.md)

### `UTF16LE`

```
           tmp == "utf-16le")
    return UTF16LE;
  else if (tmp == "ascii")
```

[↑ Back to docs](utils_cpp_docs.md)

### `UTF8`

```
           tmp == "utf-8")
    return UTF8;
  else if (tmp == "utf16" || tmp == "utf_16" ||
```

[↑ Back to docs](utils_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](utils_cpp_docs.md)

### `utf`

```
    return EUC_JP;
  else if (tmp == "utf8" || tmp == "utf_8" ||
           tmp == "utf-8")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf16`

```
    return UTF8;
  else if (tmp == "utf16" || tmp == "utf_16" ||
           tmp == "utf-16")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf16be`

```
    return UTF16;
  else if (tmp == "utf16be" || tmp == "utf_16be" ||
           tmp == "utf-16be")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf16le`

```
    return UTF16BE;
  else if (tmp == "utf16le" || tmp == "utf_16le" ||
           tmp == "utf-16le")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf8`

```
    return EUC_JP;
  else if (tmp == "utf8" || tmp == "utf_8" ||
           tmp == "utf-8")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf_16`

```
    return UTF8;
  else if (tmp == "utf16" || tmp == "utf_16" ||
           tmp == "utf-16")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf_16be`

```
    return UTF16;
  else if (tmp == "utf16be" || tmp == "utf_16be" ||
           tmp == "utf-16be")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf_16le`

```
    return UTF16BE;
  else if (tmp == "utf16le" || tmp == "utf_16le" ||
           tmp == "utf-16le")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utf_8`

```
    return EUC_JP;
  else if (tmp == "utf8" || tmp == "utf_8" ||
           tmp == "utf-8")
```

[↑ Back to docs](utils_cpp_docs.md)

### `utils`

```
//
//  $Id: utils.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](utils_cpp_docs.md)


## V

### `vector`

```
void enum_csv_dictionaries(const char *path,
                           std::vector<std::string> *dics) {
  dics->clear();
```

[↑ Back to docs](utils_cpp_docs.md)

### `void`

```

void remove_filename(std::string *s) {
  int len = static_cast<int>(s->size()) - 1;
```

[↑ Back to docs](utils_cpp_docs.md)


## W

### `WIN32_FIND_DATA`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  WIN32_FIND_DATA wfd;
  HANDLE hFind;
```

[↑ Back to docs](utils_cpp_docs.md)

### `wfd`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  WIN32_FIND_DATA wfd;
  HANDLE hFind;
```

[↑ Back to docs](utils_cpp_docs.md)

### `while`

```
    dics->push_back(tmp);
  } while (FindNextFile(hFind, &wfd));
  FindClose(hFind);
```

[↑ Back to docs](utils_cpp_docs.md)

### `windows`

```
#ifdef HAVE_WINDOWS_H
#include <windows.h>
#endif
```

[↑ Back to docs](utils_cpp_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
