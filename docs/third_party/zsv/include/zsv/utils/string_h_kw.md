# Keywords Index: string.h

**Source:** `third_party/zsv/include/zsv/utils/string.h`
**Total Keywords:** 175

---


## A

### `ASCII_STRING_H`

```

#ifndef ASCII_STRING_H
#define ASCII_STRING_H
```

[↑ Back to docs](string_h_docs.md)

### `All`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](string_h_docs.md)

### `allocated`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)

### `and`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](string_h_docs.md)

### `any`

```
 * @param len   length of input string
 * @param flags bitfield of any of the following flags:
 *                ZSV_STRWHITE_FLAG_NO_EMBEDDED_NEWLINE
```

[↑ Back to docs](string_h_docs.md)

### `are`

```
 *
 * @returns 0 if the strings are equal, -1 if s1 < s2, else 1
 */
```

[↑ Back to docs](string_h_docs.md)

### `ascii`

```
 * zsv_stricmp, zsv_strincmp(): case-insensitive comparison (unicode-compatible if built with utf8proc)
 * zsv_strincmp_ascii: ascii case-insensitive ...
```

[↑ Back to docs](string_h_docs.md)


## B

### `bitfield`

```
 * @param len   length of input string
 * @param flags bitfield of any of the following flags:
 *                ZSV_STRWHITE_FLAG_NO_EMBEDDED_NEWLINE
```

[↑ Back to docs](string_h_docs.md)

### `built`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)

### `bytes`

```
 * if replace = 0
 * @param  s        input string. invalid UTF8 bytes will be overwritten
 * @param  n        length (in bytes) of input
```

[↑ Back to docs](string_h_docs.md)


## C

### `Check`

```
/**
 *  Check if the next char is a plus or minus. If so, return its length, else return 0
 */
```

[↑ Back to docs](string_h_docs.md)

### `Convert`

```
/*
 * Convert a string to a double. must convert entire string, else returns error
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)

### `Copyright`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](string_h_docs.md)

### `callback`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](string_h_docs.md)

### `caller`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)

### `case`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)

### `char`

```
 */
unsigned char *zsv_strtolowercase(const unsigned char *s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `character`

```
 * @param  n        length (in bytes) of input
 * @param  replace  the character to replace any malformed UTF8 bytes with, or 0
 *                  to...
```

[↑ Back to docs](string_h_docs.md)

### `codepoint`

```
/**
 * Get the next UTF8 codepoint in a string
 * Return: length of next character (in bytes), or 0 on error or end of string
```

[↑ Back to docs](string_h_docs.md)

### `comparison`

```
/*
 * zsv_stricmp, zsv_strincmp(): case-insensitive comparison (unicode-compatible if built with utf8proc)
 * zsv_strincmp_ascii: ascii case-insensiti...
```

[↑ Back to docs](string_h_docs.md)

### `compatible`

```
/*
 * zsv_stricmp, zsv_strincmp(): case-insensitive comparison (unicode-compatible if built with utf8proc)
 * zsv_strincmp_ascii: ascii case-insensiti...
```

[↑ Back to docs](string_h_docs.md)

### `conform`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](string_h_docs.md)

### `conforming`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](string_h_docs.md)

### `consecutive`

```
/**
 * zsv_strwhite(): convert consecutive white to single space
 *
```

[↑ Back to docs](string_h_docs.md)

### `const`

```
 */
unsigned char *zsv_strtolowercase(const unsigned char *s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `context`

```
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      context pointer passed to callback
 * @return          ...
```

[↑ Back to docs](string_h_docs.md)

### `contributors`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](string_h_docs.md)

### `convert`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)

### `converted`

```
 * @param s     string to convert
 * @param d     pointer to converted value, on success
 *
```

[↑ Back to docs](string_h_docs.md)

### `converts`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)

### `ctx`

```
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      context pointer passed to callback
 * @return          ...
```

[↑ Back to docs](string_h_docs.md)

### `currency`

```
/**
 *  Check if the next char is a currency char. If so, return its length, else return 0
 */
```

[↑ Back to docs](string_h_docs.md)


## D

### `define`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `defined`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `distributed`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `double`

```
/*
 * Convert a string to a double. must convert entire string, else returns error
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)


## E

### `else`

```
 *
 * @returns 0 if the strings are equal, -1 if s1 < s2, else 1
 */
```

[↑ Back to docs](string_h_docs.md)

### `encoding`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](string_h_docs.md)

### `end`

```
 * Get the next UTF8 codepoint in a string
 * Return: length of next character (in bytes), or 0 on error or end of string
 */
```

[↑ Back to docs](string_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](string_h_docs.md)

### `entire`

```
/*
 * Convert a string to a double. must convert entire string, else returns error
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)

### `equal`

```
 *
 * @returns 0 if the strings are equal, -1 if s1 < s2, else 1
 */
```

[↑ Back to docs](string_h_docs.md)

### `equivalent`

```
/*
 * `zsv_get_cell_trimmed` is equivalent to `zsv_get_cell`, except that it
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)

### `error`

```
 * Get the next UTF8 codepoint in a string
 * Return: length of next character (in bytes), or 0 on error or end of string
 */
```

[↑ Back to docs](string_h_docs.md)

### `except`

```
/*
 * `zsv_get_cell_trimmed` is equivalent to `zsv_get_cell`, except that it
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)


## F

### `Force`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](string_h_docs.md)

### `file`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `flags`

```
 * @param len   length of input string
 * @param flags bitfield of any of the following flags:
 *                ZSV_STRWHITE_FLAG_NO_EMBEDDED_NEWLINE
```

[↑ Back to docs](string_h_docs.md)

### `following`

```
 * @param len   length of input string
 * @param flags bitfield of any of the following flags:
 *                ZSV_STRWHITE_FLAG_NO_EMBEDDED_NEWLINE
```

[↑ Back to docs](string_h_docs.md)

### `free`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)

### `from`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](string_h_docs.md)


## G

### `Get`

```
/**
 * Get the next UTF8 codepoint in a string
 * Return: length of next character (in bytes), or 0 on error or end of string
```

[↑ Back to docs](string_h_docs.md)


## H

### `handler_ctx`

```
                     int (*malformed_handler)(void *, const unsigned char *s, size_t n, size_t offset),
                     void *handler_ctx);

```

[↑ Back to docs](string_h_docs.md)

### `hay`

```

const unsigned char *zsv_strstr(const unsigned char *hay, const unsigned char *needle);

```

[↑ Back to docs](string_h_docs.md)

### `https`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](string_h_docs.md)


## I

### `ifndef`

```

#ifndef ASCII_STRING_H
#define ASCII_STRING_H
```

[↑ Back to docs](string_h_docs.md)

### `include`

```

#include "../zsv_export.h"
#include <stddef.h>
```

[↑ Back to docs](string_h_docs.md)

### `index`

```
#include <zsv.h>
struct zsv_cell zsv_get_cell_trimmed(zsv_parser parser, size_t index);

```

[↑ Back to docs](string_h_docs.md)

### `input`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `insensitive`

```
/*
 * zsv_stricmp, zsv_strincmp(): case-insensitive comparison (unicode-compatible if built with utf8proc)
 * zsv_strincmp_ascii: ascii case-insensiti...
```

[↑ Back to docs](string_h_docs.md)

### `int`

```
#include <stddef.h>
#include <stdint.h>

```

[↑ Back to docs](string_h_docs.md)

### `int32_t`

```
 */
size_t zsv_strnext(const unsigned char *s, size_t len, int32_t *codepoint);

```

[↑ Back to docs](string_h_docs.md)

### `invalid`

```
 * if replace = 0
 * @param  s        input string. invalid UTF8 bytes will be overwritten
 * @param  n        length (in bytes) of input
```

[↑ Back to docs](string_h_docs.md)

### `invoked`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](string_h_docs.md)

### `its`

```
/**
 *  Check if the next char is a plus or minus. If so, return its length, else return 0
 */
```

[↑ Back to docs](string_h_docs.md)


## L

### `Liquidaty`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](string_h_docs.md)

### `last`

```
/**
 * Get the last UTF8 codepoint in a string
 * Return: length of last character (in bytes), or 0 on error or end of string
```

[↑ Back to docs](string_h_docs.md)

### `leading`

```
/**
 * Trim leading whitespace
 * Returns the pointer to the new string start and new length
```

[↑ Back to docs](string_h_docs.md)

### `len`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `len1`

```
 * @param   s1     string to convert
 * @param   len1   length of s1
 * @param   s2     string to convert
```

[↑ Back to docs](string_h_docs.md)

### `len2`

```
 * @param   s2     string to convert
 * @param   len2   length of s2
 *
```

[↑ Back to docs](string_h_docs.md)

### `length`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `lenp`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `lib`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](string_h_docs.md)

### `license`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `licenses`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](string_h_docs.md)

### `lower`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)


## M

### `MIT`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](string_h_docs.md)

### `malformed`

```
 * @param  n        length (in bytes) of input
 * @param  replace  the character to replace any malformed UTF8 bytes with, or 0
 *                  to...
```

[↑ Back to docs](string_h_docs.md)

### `malformed_handler`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](string_h_docs.md)

### `minus`

```
/**
 *  Check if the next char is a plus or minus. If so, return its length, else return 0
 */
```

[↑ Back to docs](string_h_docs.md)

### `must`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)


## N

### `needle`

```

const unsigned char *zsv_strstr(const unsigned char *hay, const unsigned char *needle);

```

[↑ Back to docs](string_h_docs.md)

### `new`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)

### `newly`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)

### `next`

```
/**
 * Get the next UTF8 codepoint in a string
 * Return: length of next character (in bytes), or 0 on error or end of string
```

[↑ Back to docs](string_h_docs.md)

### `non`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](string_h_docs.md)


## O

### `offset`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](string_h_docs.md)

### `opensource`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](string_h_docs.md)

### `optional`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](string_h_docs.md)

### `org`

```
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
 */
```

[↑ Back to docs](string_h_docs.md)

### `output`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `overwritten`

```
 * if replace = 0
 * @param  s        input string. invalid UTF8 bytes will be overwritten
 * @param  n        length (in bytes) of input
```

[↑ Back to docs](string_h_docs.md)


## P

### `param`

```
 *
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
```

[↑ Back to docs](string_h_docs.md)

### `parser`

```
#include <zsv.h>
struct zsv_cell zsv_get_cell_trimmed(zsv_parser parser, size_t index);

```

[↑ Back to docs](string_h_docs.md)

### `part`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `passed`

```
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      context pointer passed to callback
 * @return          ...
```

[↑ Back to docs](string_h_docs.md)

### `plus`

```
/**
 *  Check if the next char is a plus or minus. If so, return its length, else return 0
 */
```

[↑ Back to docs](string_h_docs.md)

### `pointer`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `points`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)


## R

### `Replaces`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](string_h_docs.md)

### `Return`

```
 * Trim trailing whitespace
 * Returns the input string and new length
 */
```

[↑ Back to docs](string_h_docs.md)

### `Returns`

```
 * Trim trailing whitespace
 * Returns the input string and new length
 */
```

[↑ Back to docs](string_h_docs.md)

### `remove`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](string_h_docs.md)

### `removed`

```
 * @param len   length of input string
 * returns a value with leading and trailing whitespace removed
 */
```

[↑ Back to docs](string_h_docs.md)

### `removes`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](string_h_docs.md)

### `replace`

```
 * with the specified char, or removes from the string (and shortens the string)
 * if replace = 0
 * @param  s        input string. invalid UTF8 byte...
```

[↑ Back to docs](string_h_docs.md)

### `reserved`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](string_h_docs.md)

### `restrict`

```
 */
const unsigned char *zsv_strtrim_right(const char unsigned *restrict s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `result`

```
 * @param  replace  the character to replace any malformed UTF8 bytes with, or 0
 *                  to remove and shorten the result
 * @param  callb...
```

[↑ Back to docs](string_h_docs.md)

### `return`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)

### `returns`

```
 *
 * @returns     newly-allocated string; caller must free()
 */
```

[↑ Back to docs](string_h_docs.md)

### `rights`

```
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
 *
```

[↑ Back to docs](string_h_docs.md)


## S

### `scanning`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](string_h_docs.md)

### `set`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `shorten`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](string_h_docs.md)

### `shortens`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](string_h_docs.md)

### `single`

```
/**
 * zsv_strwhite(): convert consecutive white to single space
 *
```

[↑ Back to docs](string_h_docs.md)

### `size_t`

```
 */
unsigned char *zsv_strtolowercase(const unsigned char *s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `space`

```
/**
 * zsv_strwhite(): convert consecutive white to single space
 *
```

[↑ Back to docs](string_h_docs.md)

### `specified`

```
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shortens t...
```

[↑ Back to docs](string_h_docs.md)

### `start`

```
 * Trim leading whitespace
 * Returns the pointer to the new string start and new length
 */
```

[↑ Back to docs](string_h_docs.md)

### `stddef`

```
#include "../zsv_export.h"
#include <stddef.h>
#include <stdint.h>
```

[↑ Back to docs](string_h_docs.md)

### `stdint`

```
#include <stddef.h>
#include <stdint.h>

```

[↑ Back to docs](string_h_docs.md)

### `string`

```
 *
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
```

[↑ Back to docs](string_h_docs.md)

### `strings`

```
 *
 * @returns 0 if the strings are equal, -1 if s1 < s2, else 1
 */
```

[↑ Back to docs](string_h_docs.md)

### `struct`

```
#include <zsv.h>
struct zsv_cell zsv_get_cell_trimmed(zsv_parser parser, size_t index);

```

[↑ Back to docs](string_h_docs.md)

### `success`

```
 * @param s     string to convert
 * @param d     pointer to converted value, on success
 *
```

[↑ Back to docs](string_h_docs.md)


## T

### `This`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `Trim`

```
/**
 * Trim trailing whitespace
 * Returns the input string and new length
```

[↑ Back to docs](string_h_docs.md)

### `that`

```
/*
 * `zsv_get_cell_trimmed` is equivalent to `zsv_get_cell`, except that it
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)

### `the`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](string_h_docs.md)

### `trailing`

```

size_t zsv_strip_trailing_zeros(const char *s, size_t len);

```

[↑ Back to docs](string_h_docs.md)


## U

### `UTF8`

```
/**
 * Force a string to conform to UTF8 encoding. Replaces any non-conforming utf8
 * with the specified char, or removes from the string (and shorte...
```

[↑ Back to docs](string_h_docs.md)

### `under`

```
 *
 * This file is part of zsv/lib, distributed under the license defined at
 * https://opensource.org/licenses/MIT
```

[↑ Back to docs](string_h_docs.md)

### `unicode`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)

### `unsigned`

```
 */
unsigned char *zsv_strtolowercase(const unsigned char *s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `upon`

```
 *                  to remove and shorten the result
 * @param  callback optional callback invoked upon scanning malformed UTF8
 * @param  ctx      co...
```

[↑ Back to docs](string_h_docs.md)

### `utf8`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)

### `utf8proc`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)


## V

### `valid`

```
 * if replace = 0
 * @param  s        input string. invalid UTF8 bytes will be overwritten
 * @param  n        length (in bytes) of input
```

[↑ Back to docs](string_h_docs.md)

### `value`

```
 * @param len   length of input string
 * @param flags bitfield of ZSV_STRWHITE_FLAG_XXX values
 */
```

[↑ Back to docs](string_h_docs.md)

### `values`

```
 * @param len   length of input string
 * @param flags bitfield of ZSV_STRWHITE_FLAG_XXX values
 */
```

[↑ Back to docs](string_h_docs.md)

### `void`

```
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigned char *s, ...
```

[↑ Back to docs](string_h_docs.md)


## W

### `white`

```
/**
 * zsv_strwhite(): convert consecutive white to single space
 *
```

[↑ Back to docs](string_h_docs.md)

### `whitespace`

```
/**
 * Trim trailing whitespace
 * Returns the input string and new length
```

[↑ Back to docs](string_h_docs.md)

### `will`

```
 * @param s     string to convert
 * @param lenp  pointer to length of input string; will be set to length of output string
 *
```

[↑ Back to docs](string_h_docs.md)

### `with`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)


## Z

### `ZSV_EXPORT`

```
 */
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
```

[↑ Back to docs](string_h_docs.md)

### `ZSV_STRWHITE_FLAG_NO_EMBEDDED_NEWLINE`

```

#define ZSV_STRWHITE_FLAG_NO_EMBEDDED_NEWLINE 1
/**
```

[↑ Back to docs](string_h_docs.md)

### `ZSV_STRWHITE_FLAG_XXX`

```
 * @param len   length of input string
 * @param flags bitfield of ZSV_STRWHITE_FLAG_XXX values
 */
```

[↑ Back to docs](string_h_docs.md)

### `zero`

```

size_t zsv_strip_trailing_zeros(const char *s, size_t len);

```

[↑ Back to docs](string_h_docs.md)

### `zsv`

```
/*
 * Copyright (C) 2021 Liquidaty and the zsv/lib contributors
 * All rights reserved
```

[↑ Back to docs](string_h_docs.md)

### `zsv_cell`

```
#include <zsv.h>
struct zsv_cell zsv_get_cell_trimmed(zsv_parser parser, size_t index);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_export`

```

#include "../zsv_export.h"
#include <stddef.h>
```

[↑ Back to docs](string_h_docs.md)

### `zsv_get_cell`

```
/*
 * `zsv_get_cell_trimmed` is equivalent to `zsv_get_cell`, except that it
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)

### `zsv_get_cell_trimmed`

```
/*
 * `zsv_get_cell_trimmed` is equivalent to `zsv_get_cell`, except that it
 * @param s     string to convert
```

[↑ Back to docs](string_h_docs.md)

### `zsv_parser`

```
#include <zsv.h>
struct zsv_cell zsv_get_cell_trimmed(zsv_parser parser, size_t index);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strencode`

```
ZSV_EXPORT
size_t zsv_strencode(unsigned char *s, size_t n, unsigned char replace,
                     int (*malformed_handler)(void *, const unsigne...
```

[↑ Back to docs](string_h_docs.md)

### `zsv_stricmp`

```
/*
 * zsv_stricmp, zsv_strincmp(): case-insensitive comparison (unicode-compatible if built with utf8proc)
 * zsv_strincmp_ascii: ascii case-insensiti...
```

[↑ Back to docs](string_h_docs.md)

### `zsv_strincmp`

```
/*
 * zsv_stricmp, zsv_strincmp(): case-insensitive comparison (unicode-compatible if built with utf8proc)
 * zsv_strincmp_ascii: ascii case-insensiti...
```

[↑ Back to docs](string_h_docs.md)

### `zsv_strincmp_ascii`

```
 * zsv_stricmp, zsv_strincmp(): case-insensitive comparison (unicode-compatible if built with utf8proc)
 * zsv_strincmp_ascii: ascii case-insensitive ...
```

[↑ Back to docs](string_h_docs.md)

### `zsv_strip_trailing_zeros`

```

size_t zsv_strip_trailing_zeros(const char *s, size_t len);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strlast`

```
 */
size_t zsv_strlast(const unsigned char *s, size_t len, int32_t *codepoint);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strnext`

```
 */
size_t zsv_strnext(const unsigned char *s, size_t len, int32_t *codepoint);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strnext_is_currency`

```
 */
size_t zsv_strnext_is_currency(const unsigned char *s, size_t len);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strnext_is_sign`

```
 */
size_t zsv_strnext_is_sign(const unsigned char *s, size_t len);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strstr`

```

const unsigned char *zsv_strstr(const unsigned char *hay, const unsigned char *needle);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strtod_exact`

```
 */
int zsv_strtod_exact(const char *s, double *d);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strtolowercase`

```
/*
 * zsv_strtolowercase(): convert to lower case. if built with utf8proc, converts unicode points
 *
```

[↑ Back to docs](string_h_docs.md)

### `zsv_strtrim`

```
 */
const unsigned char *zsv_strtrim_right(const char unsigned *restrict s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strtrim_left`

```
 */
const unsigned char *zsv_strtrim_left(const char unsigned *restrict s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strtrim_right`

```
 */
const unsigned char *zsv_strtrim_right(const char unsigned *restrict s, size_t *lenp);

```

[↑ Back to docs](string_h_docs.md)

### `zsv_strunescape_backslash`

```
/**
 * zsv_strunescape_backslash(): convert consecutive white to single space
 *
```

[↑ Back to docs](string_h_docs.md)

### `zsv_strwhite`

```
/**
 * zsv_strwhite(): convert consecutive white to single space
 *
```

[↑ Back to docs](string_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
