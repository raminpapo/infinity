# Keywords Index: ucs.h

**Source:** `third_party/ijma/src/libmecab/ucs.h`
**Total Keywords:** 78

---


## A

### `All`

```

// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
```

[↑ Back to docs](ucs_h_docs.md)

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)

### `are`

```

// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
```

[↑ Back to docs](ucs_h_docs.md)

### `ascii_to_ucs2`

```

inline unsigned short ascii_to_ucs2(const char *begin, const char *end,
                                    size_t *mblen) {
```

[↑ Back to docs](ucs_h_docs.md)


## B

### `begin`

```

inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `belows`

```

    /* belows are out of UCS2 */
  } else if (len >= 4 && (begin[0] & 0xf8) == 0xf0) {
```

[↑ Back to docs](ucs_h_docs.md)

### `big5`

```
// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local c...
```

[↑ Back to docs](ucs_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](ucs_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UCS_H
```

[↑ Back to docs](ucs_h_docs.md)

### `char`

```

inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](ucs_h_docs.md)

### `code`

```

// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
```

[↑ Back to docs](ucs_h_docs.md)

### `codes`

```

// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
```

[↑ Back to docs](ucs_h_docs.md)

### `const`

```

inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `cp932_tbl`

```
    *mblen = 1;
    return cp932_tbl[static_cast<unsigned char>(begin[0]) ];
  } else if ((static_cast<unsigned char>(begin[0]) & 0x80) && len >= 2) {
```

[↑ Back to docs](ucs_h_docs.md)

### `cp932_to_ucs2`

```

inline unsigned short cp932_to_ucs2(const char *begin, const char *end,
                                    size_t *mblen) {
```

[↑ Back to docs](ucs_h_docs.md)


## D

### `define`

```
#ifndef MECAB_UCS_H
#define MECAB_UCS_H

```

[↑ Back to docs](ucs_h_docs.md)

### `defined`

```
  *mblen = 2;
#if defined WORDS_BIGENDIAN
  return (begin[0] << 8 | begin[1]);
```

[↑ Back to docs](ucs_h_docs.md)


## E

### `else`

```

  } else if (len >= 2 && (begin[0] & 0xe0) == 0xc0) {
    *mblen = 2;
```

[↑ Back to docs](ucs_h_docs.md)

### `end`

```
#include "ucstable.h"
#endif

```

[↑ Back to docs](ucs_h_docs.md)

### `endif`

```
#include "ucstable.h"
#endif

```

[↑ Back to docs](ucs_h_docs.md)

### `euc`

```
// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local c...
```

[↑ Back to docs](ucs_h_docs.md)

### `euc_hojo_tbl`

```
    *mblen = 3;
    return euc_hojo_tbl[ key - 0xA0A0 ];
    // JISX 0208 + 0201
```

[↑ Back to docs](ucs_h_docs.md)

### `euc_tbl`

```
    *mblen = 2;
    return euc_tbl[(static_cast<unsigned char>(begin[0]) << 8) +
                   static_cast<unsigned char>(begin[1]) ];
```

[↑ Back to docs](ucs_h_docs.md)

### `euc_to_ucs2`

```
#ifndef MECAB_USE_UTF8_ONLY
inline unsigned short euc_to_ucs2(const char *begin, const char *end,
                                  size_t *mblen) {
```

[↑ Back to docs](ucs_h_docs.md)


## F

### `function`

```
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local code to the UCS code.

```

[↑ Back to docs](ucs_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UCS_H
#define MECAB_UCS_H
```

[↑ Back to docs](ucs_h_docs.md)

### `include`

```
#ifndef MECAB_USE_UTF8_ONLY
#include "ucstable.h"
#endif
```

[↑ Back to docs](ucs_h_docs.md)

### `inline`

```

inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `internal`

```

// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
```

[↑ Back to docs](ucs_h_docs.md)


## J

### `JISX`

```

  // JISX 0212, 0213
  if (static_cast<unsigned char>(begin[0]) == 0x8f && len >= 3) {
```

[↑ Back to docs](ucs_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](ucs_h_docs.md)

### `key`

```
  if (static_cast<unsigned char>(begin[0]) == 0x8f && len >= 3) {
    unsigned short key = (static_cast<unsigned char>(begin[1]) << 8) +
        stati...
```

[↑ Back to docs](ucs_h_docs.md)


## L

### `len`

```
inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
  const size_t len = end -...
```

[↑ Back to docs](ucs_h_docs.md)

### `local`

```
// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local c...
```

[↑ Back to docs](ucs_h_docs.md)


## M

### `MECAB_UCS_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UCS_H
#define MECAB_UCS_H
```

[↑ Back to docs](ucs_h_docs.md)

### `MECAB_USE_UTF8_ONLY`

```

#ifndef MECAB_USE_UTF8_ONLY
#include "ucstable.h"
```

[↑ Back to docs](ucs_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)

### `make`

```
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local code to the UCS code.

```

[↑ Back to docs](ucs_h_docs.md)

### `maps`

```
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local code to the UCS code.

```

[↑ Back to docs](ucs_h_docs.md)

### `mblen`

```
inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
  const size_t len = end -...
```

[↑ Back to docs](ucs_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UCS_H
```

[↑ Back to docs](ucs_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](ucs_h_docs.md)


## O

### `offset`

```
        static_cast<unsigned char>(begin[2]);
    if (key < 0xA0A0) {  // offset  violation
      *mblen = 1;
```

[↑ Back to docs](ucs_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](ucs_h_docs.md)

### `out`

```

    /* belows are out of UCS2 */
  } else if (len >= 4 && (begin[0] & 0xf8) == 0xf0) {
```

[↑ Back to docs](ucs_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)


## R

### `represented`

```

// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
```

[↑ Back to docs](ucs_h_docs.md)

### `return`

```
    *mblen = 1;
    return static_cast<unsigned char>(begin[0]);

```

[↑ Back to docs](ucs_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)

### `short`

```

inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `size_t`

```
inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
  const size_t len = end -...
```

[↑ Back to docs](ucs_h_docs.md)

### `specific`

```
// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local c...
```

[↑ Back to docs](ucs_h_docs.md)

### `static_cast`

```

  if (static_cast<unsigned char>(begin[0]) < 0x80) {
    *mblen = 1;
```

[↑ Back to docs](ucs_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](ucs_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UCS_H
```

[↑ Back to docs](ucs_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UCS_H
```

[↑ Back to docs](ucs_h_docs.md)

### `taku`

```
//
//  $Id: ucs.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](ucs_h_docs.md)

### `the`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)


## U

### `UCS`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_UCS_H
#define MECAB_UCS_H
```

[↑ Back to docs](ucs_h_docs.md)

### `UCS2`

```

// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
```

[↑ Back to docs](ucs_h_docs.md)

### `ucs`

```
//
//  $Id: ucs.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](ucs_h_docs.md)

### `ucstable`

```
#ifndef MECAB_USE_UTF8_ONLY
#include "ucstable.h"
#endif
```

[↑ Back to docs](ucs_h_docs.md)

### `unsigned`

```

inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `use`

```
// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local c...
```

[↑ Back to docs](ucs_h_docs.md)

### `utf16_to_ucs2`

```

inline unsigned short utf16_to_ucs2(const char *begin, const char *end,
                                    size_t *mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `utf16be_to_ucs2`

```

inline unsigned short utf16be_to_ucs2(const char *begin, const char *end,
                                      size_t *mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `utf16le_to_ucs2`

```

inline unsigned short utf16le_to_ucs2(const char *begin, const char *end,
                                      size_t *mblen) {
```

[↑ Back to docs](ucs_h_docs.md)

### `utf8_to_ucs2`

```

inline unsigned short utf8_to_ucs2(const char *begin, const char *end,
                                   size_t*  mblen) {
```

[↑ Back to docs](ucs_h_docs.md)


## V

### `violation`

```
        static_cast<unsigned char>(begin[2]);
    if (key < 0xA0A0) {  // offset  violation
      *mblen = 1;
```

[↑ Back to docs](ucs_h_docs.md)


## W

### `WORDS_BIGENDIAN`

```
  *mblen = 2;
#if defined WORDS_BIGENDIAN
  return (begin[0] << 8 | begin[1]);
```

[↑ Back to docs](ucs_h_docs.md)

### `want`

```
// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local c...
```

[↑ Back to docs](ucs_h_docs.md)

### `which`

```
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local code to the UCS code.

```

[↑ Back to docs](ucs_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](ucs_h_docs.md)

### `you`

```
// All internal codes are represented in UCS2,
// if you want to use specific local codes, e.g, big5/euc-kr,
// make a function which maps the local c...
```

[↑ Back to docs](ucs_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
