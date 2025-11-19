# Keywords Index: utils.h

**Source:** `third_party/ijma/src/libmecab/utils.h`
**Total Keywords:** 136

---


## A

### `ASCII`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `Analyzer`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)

### `Another`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)

### `algorithm`

```
#include <cstring>
#include <algorithm>
#include <string>
```

[↑ Back to docs](utils_h_docs.md)

### `and`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)


## B

### `bool`

```

bool load_dictionary_resource(Param *);

```

[↑ Back to docs](utils_h_docs.md)

### `break`

```
          if (*str != '"')
            break;
        }
```

[↑ Back to docs](utils_h_docs.md)


## C

### `CP932`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `Copyright`

```
//
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_h_docs.md)

### `Corporation`

```
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UTILS_H
```

[↑ Back to docs](utils_h_docs.md)

### `case`

```
  switch (p) {
    case '0':  return '\0';
    case 'a':  return '\a';
```

[↑ Back to docs](utils_h_docs.md)

### `char`

```
enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);

```

[↑ Back to docs](utils_h_docs.md)

### `charset`

```
enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);

```

[↑ Back to docs](utils_h_docs.md)

### `chasen`

```
//
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_h_docs.md)

### `class`

```

template <class T> inline T _min(T x, T y) { return(x < y) ? x : y; }
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
```

[↑ Back to docs](utils_h_docs.md)

### `common`

```
#include <vector>
#include "common.h"

```

[↑ Back to docs](utils_h_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](utils_h_docs.md)

### `const`

```
enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);

```

[↑ Back to docs](utils_h_docs.md)

### `continus`

```

// continus run of space is regarded as one space
template <class Iterator>
```

[↑ Back to docs](utils_h_docs.md)

### `create_filename`

```

std::string create_filename(const std::string &path,
                            const std::string &file);
```

[↑ Back to docs](utils_h_docs.md)

### `cstdio`

```
#include <cstdlib>
#include <cstdio>
#include <cstring>
```

[↑ Back to docs](utils_h_docs.md)

### `cstdlib`

```

#include <cstdlib>
#include <cstdio>
```

[↑ Back to docs](utils_h_docs.md)

### `cstring`

```
#include <cstdio>
#include <cstring>
#include <algorithm>
```

[↑ Back to docs](utils_h_docs.md)

### `current`

```

int  progress_bar(const char* message, size_t current, size_t total);

```

[↑ Back to docs](utils_h_docs.md)


## D

### `decode_charset`

```
enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);

```

[↑ Back to docs](utils_h_docs.md)

### `default`

```
    case '\\': return '\\';
    default: break;
  }
```

[↑ Back to docs](utils_h_docs.md)

### `define`

```
#ifndef MECAB_UTILS_H
#define MECAB_UTILS_H

```

[↑ Back to docs](utils_h_docs.md)

### `del`

```
template <class Iterator>
inline size_t tokenize(char *str, const char *del,
                       Iterator out, size_t max) {
```

[↑ Back to docs](utils_h_docs.md)

### `dele`

```
  char *stre = str + std::strlen(str);
  const char *dele = del + std::strlen(del);
  size_t size = 0;
```

[↑ Back to docs](utils_h_docs.md)

### `dics`

```
void enum_csv_dictionaries(const char *path,
                           std::vector<std::string> *dics);

```

[↑ Back to docs](utils_h_docs.md)

### `double`

```

void inline dtoa(double val, char *s) {
  std::sprintf(s, "%-16f", val);
```

[↑ Back to docs](utils_h_docs.md)

### `dst`

```
                    const std::string &src,
                    const std::string &dst);

```

[↑ Back to docs](utils_h_docs.md)

### `dtoa`

```

void inline dtoa(double val, char *s) {
  std::sprintf(s, "%-16f", val);
```

[↑ Back to docs](utils_h_docs.md)


## E

### `EUC_JP`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `else`

```
      str = std::find(str, eos, ',');
    } else {
      start = str;
```

[↑ Back to docs](utils_h_docs.md)

### `end`

```
#include "config.h"
#endif

```

[↑ Back to docs](utils_h_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](utils_h_docs.md)

### `enum`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `enum_csv_dictionaries`

```

void enum_csv_dictionaries(const char *path,
                           std::vector<std::string> *dics);
```

[↑ Back to docs](utils_h_docs.md)

### `eos`

```
                          Iterator out, size_t max) {
  char *eos = str + std::strlen(str);
  char *start = 0;
```

[↑ Back to docs](utils_h_docs.md)

### `escape_csv_element`

```

bool escape_csv_element(std::string *w);

```

[↑ Back to docs](utils_h_docs.md)

### `exp`

```

inline double logsumexp(double x, double y, bool flg) {
#define MINUS_LOG_EPSILON  50
```

[↑ Back to docs](utils_h_docs.md)


## F

### `false`

```
    while (*str == ' ' || *str == '\t') ++str;
    bool inquote = false;
    if (*str == '"') {
```

[↑ Back to docs](utils_h_docs.md)

### `file`

```

std::string create_filename(const std::string &path,
                            const std::string &file);
```

[↑ Back to docs](utils_h_docs.md)

### `find`

```
      inquote = true;
      str = std::find(str, eos, ',');
    } else {
```

[↑ Back to docs](utils_h_docs.md)

### `find_first_of`

```
  while (size < max) {
    char *n = std::find_first_of(str, stre, del, dele);
    *n = '\0';
```

[↑ Back to docs](utils_h_docs.md)

### `flg`

```

inline double logsumexp(double x, double y, bool flg) {
#define MINUS_LOG_EPSILON  50
```

[↑ Back to docs](utils_h_docs.md)

### `for`

```
  char *p = s;
  for (; *p != ' '; ++p) {}
  *p = '\0';
```

[↑ Back to docs](utils_h_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](utils_h_docs.md)

### `here`

```

  return '\0';  // never be here
}
```

[↑ Back to docs](utils_h_docs.md)


## I

### `Iterator`

```

template <class Iterator>
inline size_t tokenizeCSV(char *str,
```

[↑ Back to docs](utils_h_docs.md)

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](utils_h_docs.md)

### `ifndef`

```
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UTILS_H
#define MECAB_UTILS_H
```

[↑ Back to docs](utils_h_docs.md)

### `include`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](utils_h_docs.md)

### `init`

```

  if (flg) return y;  // init mode
  double vmin = _min(x, y);
```

[↑ Back to docs](utils_h_docs.md)

### `inline`

```

template <class T> inline T _min(T x, T y) { return(x < y) ? x : y; }
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
```

[↑ Back to docs](utils_h_docs.md)

### `inquote`

```
    while (*str == ' ' || *str == '\t') ++str;
    bool inquote = false;
    if (*str == '"') {
```

[↑ Back to docs](utils_h_docs.md)

### `int`

```
enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);

```

[↑ Back to docs](utils_h_docs.md)

### `itoa`

```
template <class T>
inline void itoa(T val, char *s) {
  char *t;
```

[↑ Back to docs](utils_h_docs.md)


## K

### `Kudo`

```
//
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_h_docs.md)


## L

### `load_dictionary_resource`

```

bool load_dictionary_resource(Param *);

```

[↑ Back to docs](utils_h_docs.md)

### `log`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)

### `logsumexp`

```

inline double logsumexp(double x, double y, bool flg) {
#define MINUS_LOG_EPSILON  50
```

[↑ Back to docs](utils_h_docs.md)


## M

### `MECAB_UTILS_H`

```
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UTILS_H
#define MECAB_UTILS_H
```

[↑ Back to docs](utils_h_docs.md)

### `MINUS_LOG_EPSILON`

```
inline double logsumexp(double x, double y, bool flg) {
#define MINUS_LOG_EPSILON  50

```

[↑ Back to docs](utils_h_docs.md)

### `MeCab`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)

### `Morphological`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)

### `max`

```
template <class T> inline T _min(T x, T y) { return(x < y) ? x : y; }
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }

```

[↑ Back to docs](utils_h_docs.md)

### `memcpy`

```
  const char *r = read_ptr(ptr, sizeof(T));
  memcpy(&value, r, sizeof(T));
}
```

[↑ Back to docs](utils_h_docs.md)

### `message`

```

int  progress_bar(const char* message, size_t current, size_t total);

```

[↑ Back to docs](utils_h_docs.md)

### `mod`

```
  char *t;
  T mod;

```

[↑ Back to docs](utils_h_docs.md)

### `mode`

```

  if (flg) return y;  // init mode
  double vmin = _min(x, y);
```

[↑ Back to docs](utils_h_docs.md)


## N

### `Nippon`

```
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UTILS_H
```

[↑ Back to docs](utils_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](utils_h_docs.md)

### `never`

```

  return '\0';  // never be here
}
```

[↑ Back to docs](utils_h_docs.md)


## O

### `one`

```
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UTILS_H
```

[↑ Back to docs](utils_h_docs.md)

### `org`

```
//
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_h_docs.md)

### `out`

```
inline size_t tokenizeCSV(char *str,
                          Iterator out, size_t max) {
  char *eos = str + std::strlen(str);
```

[↑ Back to docs](utils_h_docs.md)


## P

### `Param`

```

class Param;

```

[↑ Back to docs](utils_h_docs.md)

### `Part`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)

### `path`

```

void enum_csv_dictionaries(const char *path,
                           std::vector<std::string> *dics);
```

[↑ Back to docs](utils_h_docs.md)

### `progress_bar`

```

int  progress_bar(const char* message, size_t current, size_t total);

```

[↑ Back to docs](utils_h_docs.md)

### `ptr`

```

inline const char *read_ptr(const char **ptr, size_t size) {
  const char *r = *ptr;
```

[↑ Back to docs](utils_h_docs.md)


## R

### `read_ptr`

```

inline const char *read_ptr(const char **ptr, size_t size) {
  const char *r = *ptr;
```

[↑ Back to docs](utils_h_docs.md)

### `read_static`

```
template <class T>
inline void read_static(const char **ptr, T& value) {
  const char *r = read_ptr(ptr, sizeof(T));
```

[↑ Back to docs](utils_h_docs.md)

### `regarded`

```

// continus run of space is regarded as one space
template <class Iterator>
```

[↑ Back to docs](utils_h_docs.md)

### `remove_filename`

```
                            const std::string &file);
void remove_filename(std::string *s);
void remove_pathname(std::string *s);
```

[↑ Back to docs](utils_h_docs.md)

### `remove_pathname`

```
void remove_filename(std::string *s);
void remove_pathname(std::string *s);
void replace_string(std::string *s,
```

[↑ Back to docs](utils_h_docs.md)

### `replace_string`

```
void remove_pathname(std::string *s);
void replace_string(std::string *s,
                    const std::string &src,
```

[↑ Back to docs](utils_h_docs.md)

### `return`

```

template <class T> inline T _min(T x, T y) { return(x < y) ? x : y; }
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
```

[↑ Back to docs](utils_h_docs.md)

### `reverse`

```
  *t = '\0';
  std::reverse(s, t);

```

[↑ Back to docs](utils_h_docs.md)

### `run`

```

// continus run of space is regarded as one space
template <class Iterator>
```

[↑ Back to docs](utils_h_docs.md)


## S

### `Speech`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)

### `size`

```

inline const char *read_ptr(const char **ptr, size_t size) {
  const char *r = *ptr;
```

[↑ Back to docs](utils_h_docs.md)

### `size_t`

```

inline const char *read_ptr(const char **ptr, size_t size) {
  const char *r = *ptr;
```

[↑ Back to docs](utils_h_docs.md)

### `sizeof`

```
inline void read_static(const char **ptr, T& value) {
  const char *r = read_ptr(ptr, sizeof(T));
  memcpy(&value, r, sizeof(T));
```

[↑ Back to docs](utils_h_docs.md)

### `skip`

```
  for (; str < eos; ++str) {
    // skip white spaces
    while (*str == ' ' || *str == '\t') ++str;
```

[↑ Back to docs](utils_h_docs.md)

### `space`

```

namespace MeCab {

```

[↑ Back to docs](utils_h_docs.md)

### `spaces`

```
  for (; str < eos; ++str) {
    // skip white spaces
    while (*str == ' ' || *str == '\t') ++str;
```

[↑ Back to docs](utils_h_docs.md)

### `sprintf`

```
void inline dtoa(double val, char *s) {
  std::sprintf(s, "%-16f", val);
  char *p = s;
```

[↑ Back to docs](utils_h_docs.md)

### `src`

```
void replace_string(std::string *s,
                    const std::string &src,
                    const std::string &dst);
```

[↑ Back to docs](utils_h_docs.md)

### `start`

```
  char *eos = str + std::strlen(str);
  char *start = 0;
  char *end = 0;
```

[↑ Back to docs](utils_h_docs.md)

### `static_cast`

```
    mod = val % 10;
    *t++ = static_cast<char>(mod) + '0';
    val /= 10;
```

[↑ Back to docs](utils_h_docs.md)

### `std`

```

#include <cstdlib>
#include <cstdio>
```

[↑ Back to docs](utils_h_docs.md)

### `str`

```
#include <cstdio>
#include <cstring>
#include <algorithm>
```

[↑ Back to docs](utils_h_docs.md)

### `stre`

```
                       Iterator out, size_t max) {
  char *stre = str + std::strlen(str);
  const char *dele = del + std::strlen(del);
```

[↑ Back to docs](utils_h_docs.md)

### `string`

```
#include <cstdio>
#include <cstring>
#include <algorithm>
```

[↑ Back to docs](utils_h_docs.md)

### `strlen`

```
                          Iterator out, size_t max) {
  char *eos = str + std::strlen(str);
  char *start = 0;
```

[↑ Back to docs](utils_h_docs.md)

### `switch`

```
inline char getEscapedChar(const char p) {
  switch (p) {
    case '0':  return '\0';
```

[↑ Back to docs](utils_h_docs.md)


## T

### `T`

```
//
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_h_docs.md)

### `Taku`

```
//
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](utils_h_docs.md)

### `Telegraph`

```
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UTILS_H
```

[↑ Back to docs](utils_h_docs.md)

### `Telephone`

```
//   Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//   Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UTILS_H
```

[↑ Back to docs](utils_h_docs.md)

### `taku`

```
//
//   $Id: utils.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](utils_h_docs.md)

### `template`

```

template <class T> inline T _min(T x, T y) { return(x < y) ? x : y; }
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
```

[↑ Back to docs](utils_h_docs.md)

### `tokenize`

```
template <class Iterator>
inline size_t tokenizeCSV(char *str,
                          Iterator out, size_t max) {
```

[↑ Back to docs](utils_h_docs.md)

### `tokenize2`

```
template <class Iterator>
inline size_t tokenize2(char *str, const char *del,
                        Iterator out, size_t max) {
```

[↑ Back to docs](utils_h_docs.md)

### `total`

```

int  progress_bar(const char* message, size_t current, size_t total);

```

[↑ Back to docs](utils_h_docs.md)

### `true`

```
      }
      inquote = true;
      str = std::find(str, eos, ',');
```

[↑ Back to docs](utils_h_docs.md)


## U

### `UTF16`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `UTF16BE`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `UTF16LE`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `UTF8`

```

enum { EUC_JP, CP932, UTF8, UTF16, UTF16LE, UTF16BE, ASCII };
int decode_charset(const char *charset);
```

[↑ Back to docs](utils_h_docs.md)

### `uitoa`

```
template <class T>
inline void uitoa(T val, char *s) {
  char *t;
```

[↑ Back to docs](utils_h_docs.md)

### `utils`

```
//
//   $Id: utils.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](utils_h_docs.md)


## V

### `val`

```

void inline dtoa(double val, char *s) {
  std::sprintf(s, "%-16f", val);
```

[↑ Back to docs](utils_h_docs.md)

### `value`

```
template <class T>
inline void read_static(const char **ptr, T& value) {
  const char *r = read_ptr(ptr, sizeof(T));
```

[↑ Back to docs](utils_h_docs.md)

### `vector`

```
#include <string>
#include <vector>
#include "common.h"
```

[↑ Back to docs](utils_h_docs.md)

### `vmax`

```
  double vmin = _min(x, y);
  double vmax = _max(x, y);
  if (vmax > vmin + MINUS_LOG_EPSILON) {
```

[↑ Back to docs](utils_h_docs.md)

### `vmin`

```
  if (flg) return y;  // init mode
  double vmin = _min(x, y);
  double vmax = _max(x, y);
```

[↑ Back to docs](utils_h_docs.md)

### `void`

```

void inline dtoa(double val, char *s) {
  std::sprintf(s, "%-16f", val);
```

[↑ Back to docs](utils_h_docs.md)


## W

### `while`

```

  while (val) {
    mod = val % 10;
```

[↑ Back to docs](utils_h_docs.md)

### `white`

```
  for (; str < eos; ++str) {
    // skip white spaces
    while (*str == ' ' || *str == '\t') ++str;
```

[↑ Back to docs](utils_h_docs.md)


## Y

### `Yet`

```
//   MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](utils_h_docs.md)


## _

### `_max`

```
template <class T> inline T _min(T x, T y) { return(x < y) ? x : y; }
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }

```

[↑ Back to docs](utils_h_docs.md)

### `_min`

```

template <class T> inline T _min(T x, T y) { return(x < y) ? x : y; }
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
```

[↑ Back to docs](utils_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
