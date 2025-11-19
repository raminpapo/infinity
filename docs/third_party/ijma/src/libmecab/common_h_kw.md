# Keywords Index: common.h

**Source:** `third_party/ijma/src/libmecab/common.h`
**Total Keywords:** 161

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)

### `algorithm`

```
#include <iostream>
#include <algorithm>
#include <cmath>
```

[↑ Back to docs](common_h_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)


## B

### `BOS`

```
#define DICRC                   "dicrc"
#define BOS_KEY                 "BOS/EOS"

```

[↑ Back to docs](common_h_docs.md)

### `BOS_KEY`

```
#define DICRC                   "dicrc"
#define BOS_KEY                 "BOS/EOS"

```

[↑ Back to docs](common_h_docs.md)

### `BUF_SIZE`

```
#define MAX_INPUT_BUFFER_SIZE 8192*640
#define BUF_SIZE 8192

```

[↑ Back to docs](common_h_docs.md)

### `below`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `bin`

```
#define MATRIX_DEF_FILE         "matrix.def"
#define MATRIX_FILE             "matrix.bin"
#define CHAR_PROPERTY_DEF_FILE  "char.def"
```

[↑ Back to docs](common_h_docs.md)

### `both`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)


## C

### `CHAR_PROPERTY_DEF_DEFAULT`

```

#define CHAR_PROPERTY_DEF_DEFAULT "DEFAULT 1 0 0\nSPACE   0 1 0\n0x0020 SPACE\n"
#define UNK_DEF_DEFAULT           "DEFAULT,0,0,0,*\nSPACE,0,0,0,*\n"
```

[↑ Back to docs](common_h_docs.md)

### `CHAR_PROPERTY_DEF_FILE`

```
#define MATRIX_FILE             "matrix.bin"
#define CHAR_PROPERTY_DEF_FILE  "char.def"
#define CHAR_PROPERTY_FILE      "char.bin"
```

[↑ Back to docs](common_h_docs.md)

### `CHAR_PROPERTY_FILE`

```
#define CHAR_PROPERTY_DEF_FILE  "char.def"
#define CHAR_PROPERTY_FILE      "char.bin"
#define FEATURE_FILE            "feature.def"
```

[↑ Back to docs](common_h_docs.md)

### `CHECK_0`

```

#define CHECK_0(condition)      CHECK_RETURN(condition, 0)
#define CHECK_FALSE(condition)  CHECK_RETURN(condition, false)
```

[↑ Back to docs](common_h_docs.md)

### `CHECK_CLOSE_FALSE`

```

#define CHECK_CLOSE_FALSE(condition) \
if (condition) {} else \
```

[↑ Back to docs](common_h_docs.md)

### `CHECK_DIE`

```

#define CHECK_DIE(condition) \
(condition) ? 0 : die() & std::cerr
```

[↑ Back to docs](common_h_docs.md)

### `CHECK_FALSE`

```
#define CHECK_0(condition)      CHECK_RETURN(condition, 0)
#define CHECK_FALSE(condition)  CHECK_RETURN(condition, false)

```

[↑ Back to docs](common_h_docs.md)

### `CHECK_RETURN`

```

#define CHECK_RETURN(condition, value) \
if (condition) {} else \
```

[↑ Back to docs](common_h_docs.md)

### `CHECK_WARN`

```

#define CHECK_WARN(condition) \
(condition) ? 0 : warn() & std::cerr
```

[↑ Back to docs](common_h_docs.md)

### `COPYRIGHT`

```

#define COPYRIGHT "MeCab: Yet Another Part-of-Speech and Morphological Analyzer\n\
\nCopyright(C) 2001-2009 Taku Kudo \nCopyright(C) 2004-2008 Nippon...
```

[↑ Back to docs](common_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](common_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `c_str`

```
      str_ = stream_.str();
      return str_.c_str();
    }
```

[↑ Back to docs](common_h_docs.md)

### `cerr`

```
    die() {}
    ~die() { std::cerr << std::endl; exit(-1); }
    int operator&(std::ostream&) { return 0; }
```

[↑ Back to docs](common_h_docs.md)

### `change`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `char`

```
#define MATRIX_FILE             "matrix.bin"
#define CHAR_PROPERTY_DEF_FILE  "char.def"
#define CHAR_PROPERTY_FILE      "char.bin"
```

[↑ Back to docs](common_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](common_h_docs.md)

### `class`

```

  class die {
  public:
```

[↑ Back to docs](common_h_docs.md)

### `clear`

```
    whatlog *l_;
    explicit wlog(whatlog *l): l_(l) { l_->stream_.clear(); }
    ~wlog() { longjmp(l_->cond_, 1); }
```

[↑ Back to docs](common_h_docs.md)

### `close`

```
  if (setjmp(what_.cond_) == 1) { \
    close(); \
    return false;  \
```

[↑ Back to docs](common_h_docs.md)

### `cmath`

```
#include <algorithm>
#include <cmath>
#include <sstream>
```

[↑ Back to docs](common_h_docs.md)

### `commented`

```
// MODIFY START - JUN
// below is commented out to disable print
//<<  __FILE__ << "(" << __LINE__ << ") [" << #condition << "] "
```

[↑ Back to docs](common_h_docs.md)

### `common`

```
//
//  $Id: common.h 177 2009-05-31 03:16:43Z taku-ku $;
//
```

[↑ Back to docs](common_h_docs.md)

### `cond_`

```
    }
    jmp_buf cond_;
  };
```

[↑ Back to docs](common_h_docs.md)

### `condition`

```

#define CHECK_RETURN(condition, value) \
if (condition) {} else \
```

[↑ Back to docs](common_h_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](common_h_docs.md)

### `const`

```
    std::string str_;     
    const char *str() {
      str_ = stream_.str();
```

[↑ Back to docs](common_h_docs.md)

### `cstdio`

```
#include <cstdlib>
#include <cstdio>
#include <cstring>
```

[↑ Back to docs](common_h_docs.md)

### `cstdlib`

```
#include <setjmp.h>
#include <cstdlib>
#include <cstdio>
```

[↑ Back to docs](common_h_docs.md)

### `cstring`

```
#include <cstdio>
#include <cstring>
#include <string>
```

[↑ Back to docs](common_h_docs.md)


## D

### `DEFAULT`

```

#define DEFAULT_MAX_GROUPING_SIZE 24

```

[↑ Back to docs](common_h_docs.md)

### `DEFAULT_MAX_GROUPING_SIZE`

```

#define DEFAULT_MAX_GROUPING_SIZE 24

```

[↑ Back to docs](common_h_docs.md)

### `DICRC`

```
#define POS_ID_FILE             "pos-id.def"
#define DICRC                   "dicrc"
#define BOS_KEY                 "BOS/EOS"
```

[↑ Back to docs](common_h_docs.md)

### `def`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_COMMON_H
#define MECAB_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `default`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `define`

```
#ifndef MECAB_COMMON_H
#define MECAB_COMMON_H

```

[↑ Back to docs](common_h_docs.md)

### `defined`

```
// tricky macro for MSVC
#if defined(_MSC_VER) || defined(__CYGWIN__)
#define for if (0); else for
```

[↑ Back to docs](common_h_docs.md)

### `dic`

```

#define SYS_DIC_FILE            "sys.dic"
#define UNK_DEF_FILE            "unk.def"
```

[↑ Back to docs](common_h_docs.md)

### `dicrc`

```
#define POS_ID_FILE             "pos-id.def"
#define DICRC                   "dicrc"
#define BOS_KEY                 "BOS/EOS"
```

[↑ Back to docs](common_h_docs.md)

### `die`

```

  class die {
  public:
```

[↑ Back to docs](common_h_docs.md)

### `disable`

```
// MODIFY START - JUN
// below is commented out to disable print
//<<  __FILE__ << "(" << __LINE__ << ") [" << #condition << "] "
```

[↑ Back to docs](common_h_docs.md)


## E

### `END`

```
#define MECAB_DEFAULT_CHARSET "EUC-JP"
// MODIFY END - JUN
#else
```

[↑ Back to docs](common_h_docs.md)

### `EOS`

```
#define DICRC                   "dicrc"
#define BOS_KEY                 "BOS/EOS"

```

[↑ Back to docs](common_h_docs.md)

### `EUC`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `EXIT_FAILURE`

```

#ifndef EXIT_FAILURE
#define EXIT_FAILURE 1
```

[↑ Back to docs](common_h_docs.md)

### `EXIT_SUCCESS`

```

#ifndef EXIT_SUCCESS
#define EXIT_SUCCESS 0
```

[↑ Back to docs](common_h_docs.md)

### `else`

```
#if defined(_MSC_VER) || defined(__CYGWIN__)
#define for if (0); else for
/* why windows.h define such a generic macro */
```

[↑ Back to docs](common_h_docs.md)

### `encoding`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `endif`

```
#define _GLIBCXX_EXPORT_TEMPLATE
#endif

```

[↑ Back to docs](common_h_docs.md)

### `endl`

```
    die() {}
    ~die() { std::cerr << std::endl; exit(-1); }
    int operator&(std::ostream&) { return 0; }
```

[↑ Back to docs](common_h_docs.md)

### `exit`

```
    die() {}
    ~die() { std::cerr << std::endl; exit(-1); }
    int operator&(std::ostream&) { return 0; }
```

[↑ Back to docs](common_h_docs.md)

### `explicit`

```
    whatlog *l_;
    explicit wlog(whatlog *l): l_(l) { l_->stream_.clear(); }
    ~wlog() { longjmp(l_->cond_, 1); }
```

[↑ Back to docs](common_h_docs.md)


## F

### `FEATURE_FILE`

```
#define CHAR_PROPERTY_FILE      "char.bin"
#define FEATURE_FILE            "feature.def"
#define REWRITE_FILE            "rewrite.def"
```

[↑ Back to docs](common_h_docs.md)

### `false`

```
#define CHECK_0(condition)      CHECK_RETURN(condition, 0)
#define CHECK_FALSE(condition)  CHECK_RETURN(condition, false)

```

[↑ Back to docs](common_h_docs.md)

### `feature`

```
#define CHAR_PROPERTY_FILE      "char.bin"
#define FEATURE_FILE            "feature.def"
#define REWRITE_FILE            "rewrite.def"
```

[↑ Back to docs](common_h_docs.md)

### `for`

```

// tricky macro for MSVC
#if defined(_MSC_VER) || defined(__CYGWIN__)
```

[↑ Back to docs](common_h_docs.md)


## G

### `generic`

```
#define for if (0); else for
/* why windows.h define such a generic macro */
#undef max
```

[↑ Back to docs](common_h_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](common_h_docs.md)


## I

### `ifdef`

```

#ifdef __CYGWIN__
#define _GLIBCXX_EXPORT_TEMPLATE
```

[↑ Back to docs](common_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_COMMON_H
#define MECAB_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `include`

```

#include <setjmp.h>
#include <cstdlib>
```

[↑ Back to docs](common_h_docs.md)

### `int`

```
#undef min
#define snprintf _snprintf
#endif
```

[↑ Back to docs](common_h_docs.md)

### `iostream`

```
#include <string>
#include <iostream>
#include <algorithm>
```

[↑ Back to docs](common_h_docs.md)


## J

### `JIS`

```
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEFAULT_CHARSET "SHIFT-JI...
```

[↑ Back to docs](common_h_docs.md)

### `JUN`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in ...
```

[↑ Back to docs](common_h_docs.md)

### `jmp_buf`

```
    }
    jmp_buf cond_;
  };
```

[↑ Back to docs](common_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](common_h_docs.md)


## L

### `LEFT_ID_FILE`

```
#define REWRITE_FILE            "rewrite.def"
#define LEFT_ID_FILE            "left-id.def"
#define RIGHT_ID_FILE           "right-id.def"
```

[↑ Back to docs](common_h_docs.md)

### `Linux`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `left`

```
#define REWRITE_FILE            "rewrite.def"
#define LEFT_ID_FILE            "left-id.def"
#define RIGHT_ID_FILE           "right-id.def"
```

[↑ Back to docs](common_h_docs.md)

### `longjmp`

```
    explicit wlog(whatlog *l): l_(l) { l_->stream_.clear(); }
    ~wlog() { longjmp(l_->cond_, 1); }
    int operator&(std::ostream &) { return 0; }
```

[↑ Back to docs](common_h_docs.md)


## M

### `MATRIX_DEF_DEFAULT`

```
#define UNK_DEF_DEFAULT           "DEFAULT,0,0,0,*\nSPACE,0,0,0,*\n"
#define MATRIX_DEF_DEFAULT        "1 1\n0 0 0\n"

```

[↑ Back to docs](common_h_docs.md)

### `MATRIX_DEF_FILE`

```
#define UNK_DIC_FILE            "unk.dic"
#define MATRIX_DEF_FILE         "matrix.def"
#define MATRIX_FILE             "matrix.bin"
```

[↑ Back to docs](common_h_docs.md)

### `MATRIX_FILE`

```
#define MATRIX_DEF_FILE         "matrix.def"
#define MATRIX_FILE             "matrix.bin"
#define CHAR_PROPERTY_DEF_FILE  "char.def"
```

[↑ Back to docs](common_h_docs.md)

### `MAX_INPUT_BUFFER_SIZE`

```
#define MIN_INPUT_BUFFER_SIZE 8192
#define MAX_INPUT_BUFFER_SIZE 8192*640
#define BUF_SIZE 8192
```

[↑ Back to docs](common_h_docs.md)

### `MECAB_COMMON_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_COMMON_H
#define MECAB_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `MECAB_DEFAULT_CHARSET`

```
#ifdef MECAB_USE_UTF8_ONLY
#define MECAB_DEFAULT_CHARSET "UTF-8"
#endif
```

[↑ Back to docs](common_h_docs.md)

### `MECAB_USE_UTF8_ONLY`

```

#ifdef MECAB_USE_UTF8_ONLY
#define MECAB_DEFAULT_CHARSET "UTF-8"
```

[↑ Back to docs](common_h_docs.md)

### `MIN_INPUT_BUFFER_SIZE`

```
#define PATH_FREELIST_SIZE 2048
#define MIN_INPUT_BUFFER_SIZE 8192
#define MAX_INPUT_BUFFER_SIZE 8192*640
```

[↑ Back to docs](common_h_docs.md)

### `MODIFY`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in ...
```

[↑ Back to docs](common_h_docs.md)

### `MSVC`

```

// tricky macro for MSVC
#if defined(_MSC_VER) || defined(__CYGWIN__)
```

[↑ Back to docs](common_h_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)

### `macro`

```

// tricky macro for MSVC
#if defined(_MSC_VER) || defined(__CYGWIN__)
```

[↑ Back to docs](common_h_docs.md)

### `matrix`

```
#define UNK_DIC_FILE            "unk.dic"
#define MATRIX_DEF_FILE         "matrix.def"
#define MATRIX_FILE             "matrix.bin"
```

[↑ Back to docs](common_h_docs.md)

### `max`

```
/* why windows.h define such a generic macro */
#undef max
#undef min
```

[↑ Back to docs](common_h_docs.md)

### `min`

```
#undef max
#undef min
#define snprintf _snprintf
```

[↑ Back to docs](common_h_docs.md)


## N

### `NBEST_MAX`

```

#define NBEST_MAX 512
#define NODE_FREELIST_SIZE 512
```

[↑ Back to docs](common_h_docs.md)

### `NODE_FREELIST_SIZE`

```
#define NBEST_MAX 512
#define NODE_FREELIST_SIZE 512
#define PATH_FREELIST_SIZE 2048
```

[↑ Back to docs](common_h_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `n0x0020`

```

#define CHAR_PROPERTY_DEF_DEFAULT "DEFAULT 1 0 0\nSPACE   0 1 0\n0x0020 SPACE\n"
#define UNK_DEF_DEFAULT           "DEFAULT,0,0,0,*\nSPACE,0,0,0,*\n"
```

[↑ Back to docs](common_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](common_h_docs.md)


## O

### `operator`

```
    ~die() { std::cerr << std::endl; exit(-1); }
    int operator&(std::ostream&) { return 0; }
  };
```

[↑ Back to docs](common_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](common_h_docs.md)

### `ostream`

```
#include <string>
#include <iostream>
#include <algorithm>
```

[↑ Back to docs](common_h_docs.md)

### `ostringstream`

```
  struct whatlog {
    std::ostringstream stream_;
    std::string str_;     
```

[↑ Back to docs](common_h_docs.md)

### `out`

```
// MODIFY START - JUN
// below is commented out to disable print
//<<  __FILE__ << "(" << __LINE__ << ") [" << #condition << "] "
```

[↑ Back to docs](common_h_docs.md)


## P

### `PATH_FREELIST_SIZE`

```
#define NODE_FREELIST_SIZE 512
#define PATH_FREELIST_SIZE 2048
#define MIN_INPUT_BUFFER_SIZE 8192
```

[↑ Back to docs](common_h_docs.md)

### `POS_ID_FILE`

```
#define RIGHT_ID_FILE           "right-id.def"
#define POS_ID_FILE             "pos-id.def"
#define DICRC                   "dicrc"
```

[↑ Back to docs](common_h_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)

### `pos`

```
#define RIGHT_ID_FILE           "right-id.def"
#define POS_ID_FILE             "pos-id.def"
#define DICRC                   "dicrc"
```

[↑ Back to docs](common_h_docs.md)

### `print`

```
#undef min
#define snprintf _snprintf
#endif
```

[↑ Back to docs](common_h_docs.md)

### `public`

```
  class die {
  public:
    die() {}
```

[↑ Back to docs](common_h_docs.md)


## R

### `REWRITE_FILE`

```
#define FEATURE_FILE            "feature.def"
#define REWRITE_FILE            "rewrite.def"
#define LEFT_ID_FILE            "left-id.def"
```

[↑ Back to docs](common_h_docs.md)

### `RIGHT_ID_FILE`

```
#define LEFT_ID_FILE            "left-id.def"
#define RIGHT_ID_FILE           "right-id.def"
#define POS_ID_FILE             "pos-id.def"
```

[↑ Back to docs](common_h_docs.md)

### `return`

```
    ~die() { std::cerr << std::endl; exit(-1); }
    int operator&(std::ostream&) { return 0; }
  };
```

[↑ Back to docs](common_h_docs.md)

### `rewrite`

```
#define FEATURE_FILE            "feature.def"
#define REWRITE_FILE            "rewrite.def"
#define LEFT_ID_FILE            "left-id.def"
```

[↑ Back to docs](common_h_docs.md)

### `right`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](common_h_docs.md)


## S

### `SHIFT`

```
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEFAULT_CHARSET "SHIFT-JI...
```

[↑ Back to docs](common_h_docs.md)

### `SPACE`

```

#define CHAR_PROPERTY_DEF_DEFAULT "DEFAULT 1 0 0\nSPACE   0 1 0\n0x0020 SPACE\n"
#define UNK_DEF_DEFAULT           "DEFAULT,0,0,0,*\nSPACE,0,0,0,*\n"
```

[↑ Back to docs](common_h_docs.md)

### `START`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in ...
```

[↑ Back to docs](common_h_docs.md)

### `SYS_DIC_FILE`

```

#define SYS_DIC_FILE            "sys.dic"
#define UNK_DEF_FILE            "unk.def"
```

[↑ Back to docs](common_h_docs.md)

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)

### `set`

```

#include <setjmp.h>
#include <cstdlib>
```

[↑ Back to docs](common_h_docs.md)

### `setjmp`

```

#include <setjmp.h>
#include <cstdlib>
```

[↑ Back to docs](common_h_docs.md)

### `snprintf`

```
#undef min
#define snprintf _snprintf
#endif
```

[↑ Back to docs](common_h_docs.md)

### `sstream`

```
#include <cmath>
#include <sstream>

```

[↑ Back to docs](common_h_docs.md)

### `std`

```
#include <setjmp.h>
#include <cstdlib>
#include <cstdio>
```

[↑ Back to docs](common_h_docs.md)

### `str`

```
#include <cstdio>
#include <cstring>
#include <string>
```

[↑ Back to docs](common_h_docs.md)

### `str_`

```
    std::ostringstream stream_;
    std::string str_;     
    const char *str() {
```

[↑ Back to docs](common_h_docs.md)

### `stream_`

```
  struct whatlog {
    std::ostringstream stream_;
    std::string str_;     
```

[↑ Back to docs](common_h_docs.md)

### `string`

```
#include <cstdio>
#include <cstring>
#include <string>
```

[↑ Back to docs](common_h_docs.md)

### `struct`

```

  struct whatlog {
    std::ostringstream stream_;
```

[↑ Back to docs](common_h_docs.md)

### `such`

```
#define for if (0); else for
/* why windows.h define such a generic macro */
#undef max
```

[↑ Back to docs](common_h_docs.md)

### `sys`

```

#define SYS_DIC_FILE            "sys.dic"
#define UNK_DEF_FILE            "unk.def"
```

[↑ Back to docs](common_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](common_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_COMMON_H
```

[↑ Back to docs](common_h_docs.md)

### `taku`

```
//
//  $Id: common.h 177 2009-05-31 03:16:43Z taku-ku $;
//
```

[↑ Back to docs](common_h_docs.md)

### `the`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)

### `tricky`

```

// tricky macro for MSVC
#if defined(_MSC_VER) || defined(__CYGWIN__)
```

[↑ Back to docs](common_h_docs.md)


## U

### `UNK_DEF_DEFAULT`

```
#define CHAR_PROPERTY_DEF_DEFAULT "DEFAULT 1 0 0\nSPACE   0 1 0\n0x0020 SPACE\n"
#define UNK_DEF_DEFAULT           "DEFAULT,0,0,0,*\nSPACE,0,0,0,*\n"
...
```

[↑ Back to docs](common_h_docs.md)

### `UNK_DEF_FILE`

```
#define SYS_DIC_FILE            "sys.dic"
#define UNK_DEF_FILE            "unk.def"
#define UNK_DIC_FILE            "unk.dic"
```

[↑ Back to docs](common_h_docs.md)

### `UNK_DIC_FILE`

```
#define UNK_DEF_FILE            "unk.def"
#define UNK_DIC_FILE            "unk.dic"
#define MATRIX_DEF_FILE         "matrix.def"
```

[↑ Back to docs](common_h_docs.md)

### `UTF`

```

#ifdef MECAB_USE_UTF8_ONLY
#define MECAB_DEFAULT_CHARSET "UTF-8"
```

[↑ Back to docs](common_h_docs.md)

### `undef`

```
/* why windows.h define such a generic macro */
#undef max
#undef min
```

[↑ Back to docs](common_h_docs.md)

### `under`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `unify`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `unk`

```
#define SYS_DIC_FILE            "sys.dic"
#define UNK_DEF_FILE            "unk.def"
#define UNK_DIC_FILE            "unk.dic"
```

[↑ Back to docs](common_h_docs.md)


## V

### `VERY_SMALL_LOGPROB`

```

#define VERY_SMALL_LOGPROB      0.0001

```

[↑ Back to docs](common_h_docs.md)

### `value`

```

#define CHECK_RETURN(condition, value) \
if (condition) {} else \
```

[↑ Back to docs](common_h_docs.md)


## W

### `WHAT`

```

#define WHAT what_.stream_

```

[↑ Back to docs](common_h_docs.md)

### `Win32`

```
// MODIFY START - JUN
// to unify the default encoding under both Linux and Win32, change the char set in Win32 to "EUC-JP" below.
//#define MECAB_DEF...
```

[↑ Back to docs](common_h_docs.md)

### `warn`

```

  class warn {
  public:
```

[↑ Back to docs](common_h_docs.md)

### `what_`

```

#define WHAT what_.stream_

```

[↑ Back to docs](common_h_docs.md)

### `whatlog`

```

  struct whatlog {
    std::ostringstream stream_;
```

[↑ Back to docs](common_h_docs.md)

### `why`

```
#define for if (0); else for
/* why windows.h define such a generic macro */
#undef max
```

[↑ Back to docs](common_h_docs.md)

### `windows`

```
#define for if (0); else for
/* why windows.h define such a generic macro */
#undef max
```

[↑ Back to docs](common_h_docs.md)

### `wlog`

```

  class wlog {
  public:
```

[↑ Back to docs](common_h_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](common_h_docs.md)


## _

### `_snprintf`

```
#undef min
#define snprintf _snprintf
#endif
```

[↑ Back to docs](common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
