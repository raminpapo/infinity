# Keywords Index: char_property.h

**Source:** `third_party/ijma/src/libmecab/char_property.h`
**Total Keywords:** 99

---


## A

### `ASCII`

```
      case UTF16BE: t = utf16be_to_ucs2(begin, end, mblen); break;
      case ASCII:   t = ascii_to_ucs2(begin, end, mblen); break;
      default:    ...
```

[↑ Back to docs](char_property_h_docs.md)

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)

### `ascii_to_ucs2`

```
      case UTF16BE: t = utf16be_to_ucs2(begin, end, mblen); break;
      case ASCII:   t = ascii_to_ucs2(begin, end, mblen); break;
      default:    ...
```

[↑ Back to docs](char_property_h_docs.md)


## B

### `begin`

```

  inline const char *seekToOtherType(const char *begin, const char *end,
                                     CharInfo c, CharInfo *fail,
```

[↑ Back to docs](char_property_h_docs.md)

### `bool`

```
  unsigned int invoke:       1;
  bool isKindOf(CharInfo c) { return type & c.type; }
};
```

[↑ Back to docs](char_property_h_docs.md)

### `break`

```
    switch (charset_) {
      case EUC_JP:  t = euc_to_ucs2(begin, end, mblen); break;
      case CP932:   t = cp932_to_ucs2(begin, end, mblen); break...
```

[↑ Back to docs](char_property_h_docs.md)


## C

### `CP932`

```
      case EUC_JP:  t = euc_to_ucs2(begin, end, mblen); break;
      case CP932:   t = cp932_to_ucs2(begin, end, mblen); break;
      case UTF8:    t ...
```

[↑ Back to docs](char_property_h_docs.md)

### `CharInfo`

```

struct CharInfo {
  unsigned int type:         18;
```

[↑ Back to docs](char_property_h_docs.md)

### `CharProperty`

```

class CharProperty {
 private:
```

[↑ Back to docs](char_property_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CHARACTER_C...
```

[↑ Back to docs](char_property_h_docs.md)

### `case`

```
    switch (charset_) {
      case EUC_JP:  t = euc_to_ucs2(begin, end, mblen); break;
      case CP932:   t = cp932_to_ucs2(begin, end, mblen); break...
```

[↑ Back to docs](char_property_h_docs.md)

### `char`

```
//
//  $Id: char_property.h 174 2009-05-30 10:15:18Z taku-ku $;
//
```

[↑ Back to docs](char_property_h_docs.md)

### `char_property`

```
//
//  $Id: char_property.h 174 2009-05-30 10:15:18Z taku-ku $;
//
```

[↑ Back to docs](char_property_h_docs.md)

### `charset`

```
  const CharInfo            *map_;
  int                        charset_;
  whatlog                    what_;
```

[↑ Back to docs](char_property_h_docs.md)

### `charset_`

```
  const CharInfo            *map_;
  int                        charset_;
  whatlog                    what_;
```

[↑ Back to docs](char_property_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_h_docs.md)

### `class`

```
namespace MeCab {
class Param;
template <class T> class Mmap;
```

[↑ Back to docs](char_property_h_docs.md)

### `clen`

```
                                     CharInfo c, CharInfo *fail,
                                     size_t *mblen, size_t *clen) const {
     const ...
```

[↑ Back to docs](char_property_h_docs.md)

### `clist_`

```
  MeCab::Mmap<char>         *cmmap_;
  std::vector<const char *>  clist_;
  const CharInfo            *map_;
```

[↑ Back to docs](char_property_h_docs.md)

### `close`

```
  bool open(const char*);
  void close();
  size_t size() const;
```

[↑ Back to docs](char_property_h_docs.md)

### `cmmap_`

```
 private:
  MeCab::Mmap<char>         *cmmap_;
  std::vector<const char *>  clist_;
```

[↑ Back to docs](char_property_h_docs.md)

### `compile`

```

  static bool compile(const char *, const char *, const char*);

```

[↑ Back to docs](char_property_h_docs.md)

### `const`

```
  MeCab::Mmap<char>         *cmmap_;
  std::vector<const char *>  clist_;
  const CharInfo            *map_;
```

[↑ Back to docs](char_property_h_docs.md)

### `cp932_to_ucs2`

```
      case EUC_JP:  t = euc_to_ucs2(begin, end, mblen); break;
      case CP932:   t = cp932_to_ucs2(begin, end, mblen); break;
      case UTF8:    t ...
```

[↑ Back to docs](char_property_h_docs.md)


## D

### `default`

```
  unsigned int type:         18;
  unsigned int default_type: 8;
  unsigned int length:       4;
```

[↑ Back to docs](char_property_h_docs.md)

### `default_type`

```
  unsigned int type:         18;
  unsigned int default_type: 8;
  unsigned int length:       4;
```

[↑ Back to docs](char_property_h_docs.md)

### `define`

```
#ifndef MECAB_CHARACTER_CATEGORY_H
#define MECAB_CHARACTER_CATEGORY_H

```

[↑ Back to docs](char_property_h_docs.md)


## E

### `EUC_JP`

```
    switch (charset_) {
      case EUC_JP:  t = euc_to_ucs2(begin, end, mblen); break;
      case CP932:   t = cp932_to_ucs2(begin, end, mblen); break...
```

[↑ Back to docs](char_property_h_docs.md)

### `else`

```
    }
#else
    switch (charset_) {
```

[↑ Back to docs](char_property_h_docs.md)

### `end`

```

  inline const char *seekToOtherType(const char *begin, const char *end,
                                     CharInfo c, CharInfo *fail,
```

[↑ Back to docs](char_property_h_docs.md)

### `endif`

```
    }
#endif
    return map_[t];
```

[↑ Back to docs](char_property_h_docs.md)

### `euc_to_ucs2`

```
    switch (charset_) {
      case EUC_JP:  t = euc_to_ucs2(begin, end, mblen); break;
      case CP932:   t = cp932_to_ucs2(begin, end, mblen); break...
```

[↑ Back to docs](char_property_h_docs.md)

### `explicit`

```

  explicit CharProperty(): cmmap_(0), map_(0), charset_(0) {}
  virtual ~CharProperty() { this->close(); }
```

[↑ Back to docs](char_property_h_docs.md)


## F

### `fail`

```
  inline const char *seekToOtherType(const char *begin, const char *end,
                                     CharInfo c, CharInfo *fail,
            ...
```

[↑ Back to docs](char_property_h_docs.md)


## G

### `group`

```
  unsigned int length:       4;
  unsigned int group:        1;
  unsigned int invoke:       1;
```

[↑ Back to docs](char_property_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CHARACTER_CATEGORY_H
#define MECAB_CHARACTER_CATEGORY_H
```

[↑ Back to docs](char_property_h_docs.md)

### `include`

```

#include "ucs.h"
#include "utils.h"
```

[↑ Back to docs](char_property_h_docs.md)

### `inline`

```

  inline const char *seekToOtherType(const char *begin, const char *end,
                                     CharInfo c, CharInfo *fail,
```

[↑ Back to docs](char_property_h_docs.md)

### `int`

```
struct CharInfo {
  unsigned int type:         18;
  unsigned int default_type: 8;
```

[↑ Back to docs](char_property_h_docs.md)

### `invoke`

```
  unsigned int group:        1;
  unsigned int invoke:       1;
  bool isKindOf(CharInfo c) { return type & c.type; }
```

[↑ Back to docs](char_property_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_h_docs.md)


## L

### `length`

```
  unsigned int default_type: 8;
  unsigned int length:       4;
  unsigned int group:        1;
```

[↑ Back to docs](char_property_h_docs.md)


## M

### `MECAB_CHARACTER_CATEGORY_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CHARACTER_CATEGORY_H
#define MECAB_CHARACTER_CATEGORY_H
```

[↑ Back to docs](char_property_h_docs.md)

### `MECAB_USE_UTF8_ONLY`

```
    unsigned short int t = 0;
#ifndef MECAB_USE_UTF8_ONLY
    switch (charset_) {
```

[↑ Back to docs](char_property_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)

### `Mmap`

```
class Param;
template <class T> class Mmap;

```

[↑ Back to docs](char_property_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)

### `map_`

```
 private:
  MeCab::Mmap<char>         *cmmap_;
  std::vector<const char *>  clist_;
```

[↑ Back to docs](char_property_h_docs.md)

### `mblen`

```
                                     CharInfo c, CharInfo *fail,
                                     size_t *mblen, size_t *clen) const {
     const ...
```

[↑ Back to docs](char_property_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CHARACTER_C...
```

[↑ Back to docs](char_property_h_docs.md)

### `name`

```

namespace MeCab {
class Param;
```

[↑ Back to docs](char_property_h_docs.md)

### `namespace`

```

namespace MeCab {
class Param;
```

[↑ Back to docs](char_property_h_docs.md)


## O

### `open`

```
 public:
  bool open(const Param &);
  bool open(const char*);
```

[↑ Back to docs](char_property_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_h_docs.md)


## P

### `Param`

```
namespace MeCab {
class Param;
template <class T> class Mmap;
```

[↑ Back to docs](char_property_h_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)

### `private`

```
class CharProperty {
 private:
  MeCab::Mmap<char>         *cmmap_;
```

[↑ Back to docs](char_property_h_docs.md)

### `public`

```

 public:
  bool open(const Param &);
```

[↑ Back to docs](char_property_h_docs.md)


## R

### `return`

```
  unsigned int invoke:       1;
  bool isKindOf(CharInfo c) { return type & c.type; }
};
```

[↑ Back to docs](char_property_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)

### `set_charset`

```
  size_t size() const;
  void set_charset(const char *charset);
  int id(const char *) const;
```

[↑ Back to docs](char_property_h_docs.md)

### `short`

```
                              size_t *mblen) const {
    unsigned short int t = 0;
#ifndef MECAB_USE_UTF8_ONLY
```

[↑ Back to docs](char_property_h_docs.md)

### `size`

```
  void close();
  size_t size() const;
  void set_charset(const char *charset);
```

[↑ Back to docs](char_property_h_docs.md)

### `size_t`

```
  void close();
  size_t size() const;
  void set_charset(const char *charset);
```

[↑ Back to docs](char_property_h_docs.md)

### `static`

```

  static bool compile(const char *, const char *, const char*);

```

[↑ Back to docs](char_property_h_docs.md)

### `std`

```
  MeCab::Mmap<char>         *cmmap_;
  std::vector<const char *>  clist_;
  const CharInfo            *map_;
```

[↑ Back to docs](char_property_h_docs.md)

### `str`

```

struct CharInfo {
  unsigned int type:         18;
```

[↑ Back to docs](char_property_h_docs.md)

### `struct`

```

struct CharInfo {
  unsigned int type:         18;
```

[↑ Back to docs](char_property_h_docs.md)

### `switch`

```
#ifndef MECAB_USE_UTF8_ONLY
    switch (charset_) {
      case EUC_JP:  t = euc_to_ucs2(begin, end, mblen); break;
```

[↑ Back to docs](char_property_h_docs.md)


## T

### `T`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_h_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](char_property_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CHARACTER_C...
```

[↑ Back to docs](char_property_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CHARACTER_C...
```

[↑ Back to docs](char_property_h_docs.md)

### `taku`

```
//
//  $Id: char_property.h 174 2009-05-30 10:15:18Z taku-ku $;
//
```

[↑ Back to docs](char_property_h_docs.md)

### `template`

```
class Param;
template <class T> class Mmap;

```

[↑ Back to docs](char_property_h_docs.md)

### `this`

```
  explicit CharProperty(): cmmap_(0), map_(0), charset_(0) {}
  virtual ~CharProperty() { this->close(); }
};
```

[↑ Back to docs](char_property_h_docs.md)

### `type`

```
struct CharInfo {
  unsigned int type:         18;
  unsigned int default_type: 8;
```

[↑ Back to docs](char_property_h_docs.md)


## U

### `UTF16`

```
      case UTF8:    t = utf8_to_ucs2(begin, end, mblen); break;
      case UTF16:   t = utf16_to_ucs2(begin, end, mblen); break;
      case UTF16LE: t...
```

[↑ Back to docs](char_property_h_docs.md)

### `UTF16BE`

```
      case UTF16LE: t = utf16le_to_ucs2(begin, end, mblen); break;
      case UTF16BE: t = utf16be_to_ucs2(begin, end, mblen); break;
      case ASCII...
```

[↑ Back to docs](char_property_h_docs.md)

### `UTF16LE`

```
      case UTF16:   t = utf16_to_ucs2(begin, end, mblen); break;
      case UTF16LE: t = utf16le_to_ucs2(begin, end, mblen); break;
      case UTF16BE...
```

[↑ Back to docs](char_property_h_docs.md)

### `UTF8`

```
    unsigned short int t = 0;
#ifndef MECAB_USE_UTF8_ONLY
    switch (charset_) {
```

[↑ Back to docs](char_property_h_docs.md)

### `ucs`

```

#include "ucs.h"
#include "utils.h"
```

[↑ Back to docs](char_property_h_docs.md)

### `unsigned`

```
struct CharInfo {
  unsigned int type:         18;
  unsigned int default_type: 8;
```

[↑ Back to docs](char_property_h_docs.md)

### `utf16_to_ucs2`

```
      case UTF8:    t = utf8_to_ucs2(begin, end, mblen); break;
      case UTF16:   t = utf16_to_ucs2(begin, end, mblen); break;
      case UTF16LE: t...
```

[↑ Back to docs](char_property_h_docs.md)

### `utf16be_to_ucs2`

```
      case UTF16LE: t = utf16le_to_ucs2(begin, end, mblen); break;
      case UTF16BE: t = utf16be_to_ucs2(begin, end, mblen); break;
      case ASCII...
```

[↑ Back to docs](char_property_h_docs.md)

### `utf16le_to_ucs2`

```
      case UTF16:   t = utf16_to_ucs2(begin, end, mblen); break;
      case UTF16LE: t = utf16le_to_ucs2(begin, end, mblen); break;
      case UTF16BE...
```

[↑ Back to docs](char_property_h_docs.md)

### `utf8_to_ucs2`

```
      case CP932:   t = cp932_to_ucs2(begin, end, mblen); break;
      case UTF8:    t = utf8_to_ucs2(begin, end, mblen); break;
      case UTF16:   t...
```

[↑ Back to docs](char_property_h_docs.md)

### `utils`

```
#include "ucs.h"
#include "utils.h"

```

[↑ Back to docs](char_property_h_docs.md)


## V

### `vector`

```
  MeCab::Mmap<char>         *cmmap_;
  std::vector<const char *>  clist_;
  const CharInfo            *map_;
```

[↑ Back to docs](char_property_h_docs.md)

### `virtual`

```
  explicit CharProperty(): cmmap_(0), map_(0), charset_(0) {}
  virtual ~CharProperty() { this->close(); }
};
```

[↑ Back to docs](char_property_h_docs.md)

### `void`

```
  bool open(const char*);
  void close();
  size_t size() const;
```

[↑ Back to docs](char_property_h_docs.md)


## W

### `what`

```
  int                        charset_;
  whatlog                    what_;

```

[↑ Back to docs](char_property_h_docs.md)

### `what_`

```
  int                        charset_;
  whatlog                    what_;

```

[↑ Back to docs](char_property_h_docs.md)

### `whatlog`

```
  int                        charset_;
  whatlog                    what_;

```

[↑ Back to docs](char_property_h_docs.md)

### `while`

```
    *clen = 0;
    while (p != end && c.isKindOf(*fail = getCharInfo(p, end, mblen))) {
      p += *mblen;
```

[↑ Back to docs](char_property_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](char_property_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
