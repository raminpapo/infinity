# Keywords Index: libmecab.cpp

**Source:** `third_party/ijma/src/libmecab/libmecab.cpp`
**Total Keywords:** 130

---


## A

### `Analyzer`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Another`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `all_morphs`

```

int mecab_get_all_morphs(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `allocated`

```
struct mecab_t {
  int allocated;
  MeCab::Tagger* ptr;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `and`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `arg`

```

mecab_t* mecab_new(int argc, char **argv) {
  mecab_t *c = new mecab_t;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `argc`

```

mecab_t* mecab_new(int argc, char **argv) {
  mecab_t *c = new mecab_t;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `argment`

```
  if (!(c) || (c)->allocated != LIBMECAB_ID) {          \
    setGlobalError("first argment seems invalid");      \
    return 0;                     ...
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `argv`

```

mecab_t* mecab_new(int argc, char **argv) {
  mecab_t *c = new mecab_t;
```

[↑ Back to docs](libmecab_cpp_docs.md)


## B

### `BOOL`

```
#endif
  BOOL WINAPI DllMain(HINSTANCE hinst, DWORD dwReason, LPVOID) {
    if (!DllInstance) {
```

[↑ Back to docs](libmecab_cpp_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#if defined(_WIN32) && !d...
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `c_str`

```
const char *getGlobalError() {
  return getStaticErrorString()->c_str();
}
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `char`

```

const char *getGlobalError() {
  return getStaticErrorString()->c_str();
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `const`

```

static const int LIBMECAB_ID = 77718;

```

[↑ Back to docs](libmecab_cpp_docs.md)

### `const_cast`

```
  if (!c || !c->allocated)
    return const_cast<char *>(getGlobalError());
  return c->ptr->what();
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `cpp`

```
//
//  $Id: libmecab.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](libmecab_cpp_docs.md)


## D

### `DWORD`

```
#endif
  BOOL WINAPI DllMain(HINSTANCE hinst, DWORD dwReason, LPVOID) {
    if (!DllInstance) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `DllInstance`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
HINSTANCE DllInstance = 0;

```

[↑ Back to docs](libmecab_cpp_docs.md)

### `DllMain`

```
#endif
  BOOL WINAPI DllMain(HINSTANCE hinst, DWORD dwReason, LPVOID) {
    if (!DllInstance) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `define`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h>
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `defined`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h>
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `delete`

```
  if (!c || !ptr) {
    delete c;
    delete ptr;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `dictionary_info`

```

const mecab_dictionary_info_t *mecab_dictionary_info(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)


## E

### `endif`

```
#include <windows.h>
#endif

```

[↑ Back to docs](libmecab_cpp_docs.md)

### `error`

```
std::string *getStaticErrorString() {
  static std::string errorStr;
  return &errorStr;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `extern`

```
#ifdef __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](libmecab_cpp_docs.md)


## F

### `first`

```
  if (!(c) || (c)->allocated != LIBMECAB_ID) {          \
    setGlobalError("first argment seems invalid");      \
    return 0;                     ...
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `float`

```

float  mecab_get_theta(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)


## G

### `global`

```
                    "C", std::locale::numeric);
    std::locale::global(loc);
    return TRUE;
```

[↑ Back to docs](libmecab_cpp_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `HINSTANCE`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
HINSTANCE DllInstance = 0;

```

[↑ Back to docs](libmecab_cpp_docs.md)

### `hinst`

```
#endif
  BOOL WINAPI DllMain(HINSTANCE hinst, DWORD dwReason, LPVOID) {
    if (!DllInstance) {
```

[↑ Back to docs](libmecab_cpp_docs.md)


## I

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `include`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h>
#endif
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `int`

```

static const int LIBMECAB_ID = 77718;

```

[↑ Back to docs](libmecab_cpp_docs.md)

### `invalid`

```
  if (!(c) || (c)->allocated != LIBMECAB_ID) {          \
    setGlobalError("first argment seems invalid");      \
    return 0;                     ...
```

[↑ Back to docs](libmecab_cpp_docs.md)


## J

### `japanese`

```
    }
    std::locale loc(std::locale("japanese"),
                    "C", std::locale::numeric);
```

[↑ Back to docs](libmecab_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](libmecab_cpp_docs.md)


## L

### `LIBMECAB_ID`

```

static const int LIBMECAB_ID = 77718;

```

[↑ Back to docs](libmecab_cpp_docs.md)

### `LPVOID`

```
#endif
  BOOL WINAPI DllMain(HINSTANCE hinst, DWORD dwReason, LPVOID) {
    if (!DllInstance) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `lattice_level`

```

int  mecab_get_lattice_level(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `len`

```

const char* mecab_sparse_tostr2(mecab_t *c, const char *str, size_t len) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `len2`

```
char* mecab_sparse_tostr3(mecab_t *c, const char *str, size_t len,
                          char *out, size_t len2) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `level`

```

int  mecab_get_lattice_level(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `libmecab`

```
//
//  $Id: libmecab.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `loc`

```
  MeCab::Mutex *m = getGlobalMutex();
  m->lock();
  std::string *error = getStaticErrorString();
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `locale`

```
    }
    std::locale loc(std::locale("japanese"),
                    "C", std::locale::numeric);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `lock`

```
  MeCab::Mutex *m = getGlobalMutex();
  m->lock();
  std::string *error = getStaticErrorString();
```

[↑ Back to docs](libmecab_cpp_docs.md)


## M

### `MECAB_CHECK_FIRST_ARG`

```

#define MECAB_CHECK_FIRST_ARG(c, t)                     \
  if (!(c) || (c)->allocated != LIBMECAB_ID) {          \
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `MECAB_CHECK_FIRST_ARG_VOID`

```

#define MECAB_CHECK_FIRST_ARG_VOID(c, t)                \
  if (!(c) || (c)->allocated != LIBMECAB_ID) {          \
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `MeCab`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Morphological`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Mutex`

```

MeCab::Mutex *getGlobalMutex() {
  static MeCab::Mutex m;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab`

```
//
//  $Id: libmecab.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_destroy`

```

void mecab_destroy(mecab_t *c) {
  if (c && c->allocated) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_dictionary_info`

```

const mecab_dictionary_info_t *mecab_dictionary_info(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_dictionary_info_t`

```

const mecab_dictionary_info_t *mecab_dictionary_info(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_format_node`

```

const char* mecab_format_node(mecab_t *c, const mecab_node_t* n) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_get_all_morphs`

```

int mecab_get_all_morphs(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_get_lattice_level`

```

int  mecab_get_lattice_level(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_get_partial`

```

int  mecab_get_partial(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_get_theta`

```

float  mecab_get_theta(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_init`

```

int mecab_nbest_init(mecab_t *c, const char *str) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_init2`

```

int mecab_nbest_init2(mecab_t *c, const char *str, size_t len) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_next_tonode`

```

const mecab_node_t* mecab_nbest_next_tonode(mecab_t* c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_next_tostr`

```

const char* mecab_nbest_next_tostr(mecab_t* c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_next_tostr2`

```

char* mecab_nbest_next_tostr2(mecab_t* c, char *out, size_t len2) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_sparse_tostr`

```

const char* mecab_nbest_sparse_tostr(mecab_t* c, size_t N,
                                     const char *str) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_sparse_tostr2`

```

const char* mecab_nbest_sparse_tostr2(mecab_t* c, size_t N,
                                      const char* str, size_t len) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_nbest_sparse_tostr3`

```

char* mecab_nbest_sparse_tostr3(mecab_t* c, size_t N,
                                const char *str, size_t len,
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_new`

```

mecab_t* mecab_new(int argc, char **argv) {
  mecab_t *c = new mecab_t;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_new2`

```

mecab_t* mecab_new2(const char *arg) {
  mecab_t *c = new mecab_t;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_node_t`

```

const mecab_node_t* mecab_sparse_tonode(mecab_t *c, const char *str) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_set_all_morphs`

```

void mecab_set_all_morphs(mecab_t *c, int all_morphs) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_set_lattice_level`

```

void mecab_set_lattice_level(mecab_t *c, int level) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_set_partial`

```

void mecab_set_partial(mecab_t *c, int partial) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_set_theta`

```

void mecab_set_theta(mecab_t *c, float theta) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_sparse_tonode`

```

const mecab_node_t* mecab_sparse_tonode(mecab_t *c, const char *str) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_sparse_tonode2`

```

const mecab_node_t* mecab_sparse_tonode2(mecab_t *c,
                                         const char *str, size_t len) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_sparse_tostr`

```

const char* mecab_sparse_tostr(mecab_t *c, const char *str) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_sparse_tostr2`

```

const char* mecab_sparse_tostr2(mecab_t *c, const char *str, size_t len) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_sparse_tostr3`

```

char* mecab_sparse_tostr3(mecab_t *c, const char *str, size_t len,
                          char *out, size_t len2) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_strerror`

```

const char* mecab_strerror(mecab_t *c) {
  if (!c || !c->allocated)
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_t`

```

struct mecab_t {
  int allocated;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mecab_version`

```

const char *mecab_version() {
  return MeCab::Tagger::version();
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `mutex`

```
#include "mecab.h"
#include "mutex.h"
#include "utils.h"
```

[↑ Back to docs](libmecab_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#if defined(_WIN32) && !d...
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `new`

```

mecab_t* mecab_new(int argc, char **argv) {
  mecab_t *c = new mecab_t;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `next`

```

const char* mecab_nbest_next_tostr(mecab_t* c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `numeric`

```
    std::locale loc(std::locale("japanese"),
                    "C", std::locale::numeric);
    std::locale::global(loc);
```

[↑ Back to docs](libmecab_cpp_docs.md)


## O

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `out`

```
char* mecab_sparse_tostr3(mecab_t *c, const char *str, size_t len,
                          char *out, size_t len2) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)


## P

### `Part`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `parse`

```

const char* mecab_sparse_tostr(mecab_t *c, const char *str) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `partial`

```

int  mecab_get_partial(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `ptr`

```
  int allocated;
  MeCab::Tagger* ptr;
};
```

[↑ Back to docs](libmecab_cpp_docs.md)


## R

### `reinterpret_cast`

```
  MECAB_CHECK_FIRST_ARG(c, t);
  return reinterpret_cast<const mecab_node_t *>(t->parseToNode(str));
}
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `return`

```
  static MeCab::Mutex m;
  return &m;
}
```

[↑ Back to docs](libmecab_cpp_docs.md)


## S

### `Speech`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `seems`

```
  if (!(c) || (c)->allocated != LIBMECAB_ID) {          \
    setGlobalError("first argment seems invalid");      \
    return 0;                     ...
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `set_all_morphs`

```

void mecab_set_all_morphs(mecab_t *c, int all_morphs) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `set_lattice_level`

```

void mecab_set_lattice_level(mecab_t *c, int level) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `set_partial`

```

void mecab_set_partial(mecab_t *c, int partial) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `set_theta`

```

void mecab_set_theta(mecab_t *c, float theta) {
  MECAB_CHECK_FIRST_ARG_VOID(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `size_t`

```

const char* mecab_sparse_tostr2(mecab_t *c, const char *str, size_t len) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `static`

```

static const int LIBMECAB_ID = 77718;

```

[↑ Back to docs](libmecab_cpp_docs.md)

### `static_cast`

```
  MECAB_CHECK_FIRST_ARG(c, t);
  return static_cast<int>(t->all_morphs());
}
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `std`

```

std::string *getStaticErrorString() {
  static std::string errorStr;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `str`

```

std::string *getStaticErrorString() {
  static std::string errorStr;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `string`

```

std::string *getStaticErrorString() {
  static std::string errorStr;
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `struct`

```

struct mecab_t {
  int allocated;
```

[↑ Back to docs](libmecab_cpp_docs.md)


## T

### `TRUE`

```
    std::locale::global(loc);
    return TRUE;
  }
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Tagger`

```
  int allocated;
  MeCab::Tagger* ptr;
};
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#if defined(_WIN32) && !d...
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#if defined(_WIN32) && !d...
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `taku`

```
//
//  $Id: libmecab.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `theta`

```

float  mecab_get_theta(mecab_t *c) {
  MECAB_CHECK_FIRST_ARG(c, t);
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `tokenizer`

```
#include "utils.h"
#include "tokenizer.h"

```

[↑ Back to docs](libmecab_cpp_docs.md)


## U

### `unlock`

```
  *error = str;
  m->unlock();
}
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `utils`

```
#include "mutex.h"
#include "utils.h"
#include "tokenizer.h"
```

[↑ Back to docs](libmecab_cpp_docs.md)


## V

### `version`

```

const char *mecab_version() {
  return MeCab::Tagger::version();
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `void`

```

void setGlobalError(const char *str) {
  MeCab::Mutex *m = getGlobalMutex();
```

[↑ Back to docs](libmecab_cpp_docs.md)


## W

### `WINAPI`

```
#endif
  BOOL WINAPI DllMain(HINSTANCE hinst, DWORD dwReason, LPVOID) {
    if (!DllInstance) {
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `what`

```
    return const_cast<char *>(getGlobalError());
  return c->ptr->what();
}
```

[↑ Back to docs](libmecab_cpp_docs.md)

### `windows`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h>
#endif
```

[↑ Back to docs](libmecab_cpp_docs.md)


## Y

### `Yet`

```
//
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](libmecab_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
