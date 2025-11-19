# Keywords Index: zsv_strencode.c

**Source:** `third_party/zsv/src/zsv_strencode.c`
**Total Keywords:** 73

---


## A

### `allow`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## B

### `basis`

```
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
 *
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `break`

```
        if (!ZSV_UTF8_SUBSEQUENT_CHAR_OK(s[i2 + valid_n]))
          break;
      if (valid_n == clen) { /* valid_n utf8; copy it */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `byte`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `bytes`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## C

### `char`

```
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigne...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `check`

```
      clen = 1;
    } else { /* might be valid multi-byte utf8; check */
      unsigned char valid_n;
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `clen`

```
  size_t new_len = 0;
  int clen;
  for (size_t i2 = 0; i2 < n; i2 += (size_t)clen) {
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `compiler`

```
#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>

```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `const`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `copy`

```
          break;
      if (valid_n == clen) { /* valid_n utf8; copy it */
        memmove(s + new_len, s + i2, clen);
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## D

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## E

### `Ensure`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `else`

```
      s[new_len++] = s[i2];
    else if (UNLIKELY(clen < 0) || UNLIKELY(i2 + clen > n)) {
      if (malformed_handler)
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `encoding`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `expected`

```
        new_len += clen;
      } else { /* invalid; valid_n smaller than expected */
        if (malformed_handler)
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## F

### `file`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `for`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## H

### `handler_ctx`

```
                     int (*malformed_handler)(void *, const unsigned char *s, size_t n, size_t offset),
                     void *handler_ctx) {
  si...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## I

### `include`

```

#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `int`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `invalid`

```
        new_len += clen;
      } else { /* invalid; valid_n smaller than expected */
        if (malformed_handler)
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## L

### `LIKELY`

```
    clen = ZSV_UTF8_CHARLEN(s[i2]);
    if (LIKELY(clen == 1))
      s[new_len++] = s[i2];
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `length`

```
  }
  return new_len; // new length
}
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `lib`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `malformed`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `malformed_handler`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `memmove`

```
      if (valid_n == clen) { /* valid_n utf8; copy it */
        memmove(s + new_len, s + i2, clen);
        new_len += clen;
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `memset`

```
        if (replace) {
          memset(s + new_len, replace, valid_n);
          new_len += valid_n;
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `might`

```
      clen = 1;
    } else { /* might be valid multi-byte utf8; check */
      unsigned char valid_n;
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `multi`

```
      clen = 1;
    } else { /* might be valid multi-byte utf8; check */
      unsigned char valid_n;
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## N

### `needed`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `new`

```
                     void *handler_ctx) {
  size_t new_len = 0;
  int clen;
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `new_len`

```
                     void *handler_ctx) {
  size_t new_len = 0;
  int clen;
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## O

### `offset`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## P

### `parser`

```
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
 *
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## R

### `replace`

```
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigne...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `replacing`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `return`

```
  }
  return new_len; // new length
}
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## S

### `size_t`

```
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigne...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `smaller`

```
        new_len += clen;
      } else { /* invalid; valid_n smaller than expected */
        if (malformed_handler)
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `standalone`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## T

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `than`

```
        new_len += clen;
      } else { /* invalid; valid_n smaller than expected */
        if (malformed_handler)
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `that`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `the`

```
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
 *
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `this`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## U

### `UNLIKELY`

```
      s[new_len++] = s[i2];
    else if (UNLIKELY(clen < 0) || UNLIKELY(i2 + clen > n)) {
      if (malformed_handler)
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `UTF8`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `unsigned`

```
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigne...
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `use`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `used`

```
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
 *
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `utf8`

```

#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `utilities`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `utils`

```

#include <zsv/utils/utf8.h>
#include <zsv/utils/compiler.h>
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## V

### `valid`

```
/**
 * Ensure valid UTF8 encoding by, if needed, replacing malformed bytes
 */
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `valid_n`

```
    } else { /* might be valid multi-byte utf8; check */
      unsigned char valid_n;
      for (valid_n = 1; valid_n < clen; valid_n++)
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `void`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## W

### `without`

```
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
 *
```

[↑ Back to docs](zsv_strencode_c_docs.md)


## Z

### `ZSV_EXPORT`

```
 */
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `ZSV_UTF8_CHARLEN`

```
  for (size_t i2 = 0; i2 < n; i2 += (size_t)clen) {
    clen = ZSV_UTF8_CHARLEN(s[i2]);
    if (LIKELY(clen == 1))
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `ZSV_UTF8_SUBSEQUENT_CHAR_OK`

```
      for (valid_n = 1; valid_n < clen; valid_n++)
        if (!ZSV_UTF8_SUBSEQUENT_CHAR_OK(s[i2 + valid_n]))
          break;
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `zsv`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)

### `zsv_strencode`

```
/*
 * zsv_strencode(): standalone file to allow zsv utilities that use this
 * to be used on a standalone basis without the zsv parser
```

[↑ Back to docs](zsv_strencode_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
