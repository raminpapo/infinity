# Keywords Index: dictionary.h

**Source:** `third_party/ijma/src/libmecab/dictionary.h`
**Total Keywords:** 106

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)


## B

### `bool`

```

  bool open(const char *filename,
            const char *mode = "r");
```

[↑ Back to docs](dictionary_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_h_docs.md)

### `c_str`

```

  const char *filename() const { return filename_.c_str(); }
  const char *charset() const { return const_cast<const char*>(charset_); }
```

[↑ Back to docs](dictionary_h_docs.md)

### `char`

```
#include "darts.h"
#include "char_property.h"

```

[↑ Back to docs](dictionary_h_docs.md)

### `char_property`

```
#include "darts.h"
#include "char_property.h"

```

[↑ Back to docs](dictionary_h_docs.md)

### `charset`

```
  const char         *feature_;
  const char         *charset_;
  unsigned int        version_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `charset_`

```
  const char         *feature_;
  const char         *charset_;
  unsigned int        version_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_h_docs.md)

### `class`

```

class Param;
template <class T> class Mmap;
```

[↑ Back to docs](dictionary_h_docs.md)

### `close`

```
            const char *mode = "r");
  void close();

```

[↑ Back to docs](dictionary_h_docs.md)

### `compile`

```

  static bool compile(const Param &param,
                      const std::vector<std::string> &dics,
```

[↑ Back to docs](dictionary_h_docs.md)

### `const`

```
  Mmap<char>         *dmmap_;
  const Token        *token_;
  const char         *feature_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `const_cast`

```
  const char *filename() const { return filename_.c_str(); }
  const char *charset() const { return const_cast<const char*>(charset_); }
  unsigned sh...
```

[↑ Back to docs](dictionary_h_docs.md)


## D

### `Darts`

```
  whatlog             what_;
  Darts::DoubleArray  da_;

```

[↑ Back to docs](dictionary_h_docs.md)

### `Dictionary`

```

class Dictionary {
 private:
```

[↑ Back to docs](dictionary_h_docs.md)

### `DoubleArray`

```
  whatlog             what_;
  Darts::DoubleArray  da_;

```

[↑ Back to docs](dictionary_h_docs.md)

### `da_`

```
  whatlog             what_;
  Darts::DoubleArray  da_;

```

[↑ Back to docs](dictionary_h_docs.md)

### `darts`

```
#include "mecab.h"
#include "darts.h"
#include "char_property.h"
```

[↑ Back to docs](dictionary_h_docs.md)

### `decode_charset`

```
           rsize_  == d.rsize_   &&
           decode_charset(charset_) ==
           decode_charset(d.charset_));
```

[↑ Back to docs](dictionary_h_docs.md)

### `define`

```
#ifndef MECAB_DICTIONARY_H
#define MECAB_DICTIONARY_H

```

[↑ Back to docs](dictionary_h_docs.md)

### `dics`

```
  static bool compile(const Param &param,
                      const std::vector<std::string> &dics,
                      const char *matrix_file,
```

[↑ Back to docs](dictionary_h_docs.md)

### `dictionary`

```
//
//  $Id: dictionary.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `dmmap_`

```
 private:
  Mmap<char>         *dmmap_;
  const Token        *token_;
```

[↑ Back to docs](dictionary_h_docs.md)


## E

### `endif`

```
}
#endif

```

[↑ Back to docs](dictionary_h_docs.md)

### `explicit`

```

  explicit Dictionary(): dmmap_(0), token_(0),
                         feature_(0), charset_(0) {}
```

[↑ Back to docs](dictionary_h_docs.md)


## F

### `feature`

```
  const Token        *token_;
  const char         *feature_;
  const char         *charset_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `feature_`

```
  const Token        *token_;
  const char         *feature_;
  const char         *charset_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `filename`

```
  unsigned int        rsize_;
  std::string         filename_;
  whatlog             what_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `filename_`

```
  unsigned int        rsize_;
  std::string         filename_;
  whatlog             what_;
```

[↑ Back to docs](dictionary_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_H
#define MECAB_DICTIONARY_H
```

[↑ Back to docs](dictionary_h_docs.md)

### `include`

```

#include "mecab.h"
#include "darts.h"
```

[↑ Back to docs](dictionary_h_docs.md)

### `int`

```
  const char         *charset_;
  unsigned int        version_;
  unsigned int        type_;
```

[↑ Back to docs](dictionary_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_h_docs.md)

### `key`

```

  size_t commonPrefixSearch(const char* key, size_t len,
                            result_type *result,
```

[↑ Back to docs](dictionary_h_docs.md)


## L

### `left_id_file`

```
                      const char *matrix_bin_file,
                      const char *left_id_file,
                      const char *right_id_file,
```

[↑ Back to docs](dictionary_h_docs.md)

### `len`

```
  unsigned int        rsize_;
  std::string         filename_;
  whatlog             what_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `lexsize_`

```
  unsigned int        type_;
  unsigned int        lexsize_;
  unsigned int        lsize_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `lsize`

```
  unsigned int        lexsize_;
  unsigned int        lsize_;
  unsigned int        rsize_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `lsize_`

```
  unsigned int        lexsize_;
  unsigned int        lsize_;
  unsigned int        rsize_;
```

[↑ Back to docs](dictionary_h_docs.md)


## M

### `MECAB_DICTIONARY_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_H
#define MECAB_DICTIONARY_H
```

[↑ Back to docs](dictionary_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `Mmap`

```
class Param;
template <class T> class Mmap;

```

[↑ Back to docs](dictionary_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `matrix_bin_file`

```
                      const char *matrix_file,
                      const char *matrix_bin_file,
                      const char *left_id_file,
```

[↑ Back to docs](dictionary_h_docs.md)

### `matrix_file`

```
                      const std::vector<std::string> &dics,
                      const char *matrix_file,
                      const char *matrix_bi...
```

[↑ Back to docs](dictionary_h_docs.md)

### `mecab`

```

#include "mecab.h"
#include "darts.h"
```

[↑ Back to docs](dictionary_h_docs.md)

### `mode`

```
  bool open(const char *filename,
            const char *mode = "r");
  void close();
```

[↑ Back to docs](dictionary_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](dictionary_h_docs.md)


## O

### `open`

```

  bool open(const char *filename,
            const char *mode = "r");
```

[↑ Back to docs](dictionary_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_h_docs.md)

### `output`

```
                      const char* pos_id_file,
                      const char* output);  // outputs

```

[↑ Back to docs](dictionary_h_docs.md)

### `outputs`

```
                      const char* pos_id_file,
                      const char* output);  // outputs

```

[↑ Back to docs](dictionary_h_docs.md)


## P

### `Param`

```

class Param;
template <class T> class Mmap;
```

[↑ Back to docs](dictionary_h_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `param`

```

  static bool compile(const Param &param,
                      const std::vector<std::string> &dics,
```

[↑ Back to docs](dictionary_h_docs.md)

### `pos_id_file`

```
                      const char *rewrite_file,
                      const char* pos_id_file,
                      const char* output);  // outputs
```

[↑ Back to docs](dictionary_h_docs.md)

### `private`

```
class Dictionary {
 private:
  Mmap<char>         *dmmap_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `public`

```

 public:
  typedef Darts::DoubleArray::result_pair_type result_type;
```

[↑ Back to docs](dictionary_h_docs.md)


## R

### `result`

```
 public:
  typedef Darts::DoubleArray::result_pair_type result_type;

```

[↑ Back to docs](dictionary_h_docs.md)

### `result_pair_type`

```
 public:
  typedef Darts::DoubleArray::result_pair_type result_type;

```

[↑ Back to docs](dictionary_h_docs.md)

### `result_type`

```
 public:
  typedef Darts::DoubleArray::result_pair_type result_type;

```

[↑ Back to docs](dictionary_h_docs.md)

### `return`

```
                            size_t rlen) {
    return da_.commonPrefixSearch(key, result, rlen, len);
  }
```

[↑ Back to docs](dictionary_h_docs.md)

### `rewrite_file`

```
                      const char *right_id_file,
                      const char *rewrite_file,
                      const char* pos_id_file,
```

[↑ Back to docs](dictionary_h_docs.md)

### `right_id_file`

```
                      const char *left_id_file,
                      const char *right_id_file,
                      const char *rewrite_file,
```

[↑ Back to docs](dictionary_h_docs.md)

### `rlen`

```
                            result_type *result,
                            size_t rlen) {
    return da_.commonPrefixSearch(key, result, rlen, len);
```

[↑ Back to docs](dictionary_h_docs.md)

### `rsize`

```
  unsigned int        lsize_;
  unsigned int        rsize_;
  std::string         filename_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `rsize_`

```
  unsigned int        lsize_;
  unsigned int        rsize_;
  std::string         filename_;
```

[↑ Back to docs](dictionary_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `short`

```
  const char *charset() const { return const_cast<const char*>(charset_); }
  unsigned short version() const { return version_; }
  size_t  size() con...
```

[↑ Back to docs](dictionary_h_docs.md)

### `size`

```
  unsigned int        type_;
  unsigned int        lexsize_;
  unsigned int        lsize_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `size_t`

```

  size_t commonPrefixSearch(const char* key, size_t len,
                            result_type *result,
```

[↑ Back to docs](dictionary_h_docs.md)

### `static`

```
  unsigned short version() const { return version_; }
  size_t  size() const { return static_cast<size_t>(lexsize_); }
  int type() const { return sta...
```

[↑ Back to docs](dictionary_h_docs.md)

### `static_cast`

```
  unsigned short version() const { return version_; }
  size_t  size() const { return static_cast<size_t>(lexsize_); }
  int type() const { return sta...
```

[↑ Back to docs](dictionary_h_docs.md)

### `std`

```
  unsigned int        rsize_;
  std::string         filename_;
  whatlog             what_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `str`

```
  unsigned int        rsize_;
  std::string         filename_;
  whatlog             what_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `string`

```
  unsigned int        rsize_;
  std::string         filename_;
  whatlog             what_;
```

[↑ Back to docs](dictionary_h_docs.md)


## T

### `T`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_h_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_h_docs.md)

### `Token`

```
  Mmap<char>         *dmmap_;
  const Token        *token_;
  const char         *feature_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `taku`

```
//
//  $Id: dictionary.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_h_docs.md)

### `template`

```
class Param;
template <class T> class Mmap;

```

[↑ Back to docs](dictionary_h_docs.md)

### `this`

```
                         feature_(0), charset_(0) {}
  virtual ~Dictionary() { this->close(); }
};
```

[↑ Back to docs](dictionary_h_docs.md)

### `token`

```
  Mmap<char>         *dmmap_;
  const Token        *token_;
  const char         *feature_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `token_`

```
  Mmap<char>         *dmmap_;
  const Token        *token_;
  const char         *feature_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `token_size`

```
  }
  size_t token_size(const result_type &n) const { return 0xff & n.value; }
  const char  *feature(const Token &t) const { return feature_ + t.feat...
```

[↑ Back to docs](dictionary_h_docs.md)

### `type`

```
  unsigned int        version_;
  unsigned int        type_;
  unsigned int        lexsize_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `type_`

```
  unsigned int        version_;
  unsigned int        type_;
  unsigned int        lexsize_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `typedef`

```
 public:
  typedef Darts::DoubleArray::result_pair_type result_type;

```

[↑ Back to docs](dictionary_h_docs.md)


## U

### `unsigned`

```
  const char         *charset_;
  unsigned int        version_;
  unsigned int        type_;
```

[↑ Back to docs](dictionary_h_docs.md)


## V

### `value`

```
  const Token *token(const result_type &n) const {
    return token_ +(n.value >> 8);
  }
```

[↑ Back to docs](dictionary_h_docs.md)

### `vector`

```
  static bool compile(const Param &param,
                      const std::vector<std::string> &dics,
                      const char *matrix_file,
```

[↑ Back to docs](dictionary_h_docs.md)

### `version`

```
  const char         *charset_;
  unsigned int        version_;
  unsigned int        type_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `version_`

```
  const char         *charset_;
  unsigned int        version_;
  unsigned int        type_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `virtual`

```
                         feature_(0), charset_(0) {}
  virtual ~Dictionary() { this->close(); }
};
```

[↑ Back to docs](dictionary_h_docs.md)

### `void`

```
            const char *mode = "r");
  void close();

```

[↑ Back to docs](dictionary_h_docs.md)


## W

### `what`

```
  std::string         filename_;
  whatlog             what_;
  Darts::DoubleArray  da_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `what_`

```
  std::string         filename_;
  whatlog             what_;
  Darts::DoubleArray  da_;
```

[↑ Back to docs](dictionary_h_docs.md)

### `whatlog`

```
  std::string         filename_;
  whatlog             what_;
  Darts::DoubleArray  da_;
```

[↑ Back to docs](dictionary_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
