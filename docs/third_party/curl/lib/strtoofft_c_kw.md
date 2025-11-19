# Keywords Index: strtoofft.c

**Source:** `third_party/curl/lib/strtoofft.c`
**Total Keywords:** 218

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `ASCII`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `according`

```
 *
 * @param c     the character to interpret according to base
 * @param base  the base in which to interpret c
```

[↑ Back to docs](strtoofft_c_docs.md)

### `actually`

```
    if(endp)
      *endp = (char *)str; /* did not actually move */
    return CURL_OFFT_INVAL; /* nothing parsed */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `allowed`

```

  /* Handle special beginnings, if present and allowed. */
  if(end[0] == '0' && end[1] == 'x') {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `alphanum`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `any`

```

  /* Handle the sign, if any. */
  if(end[0] == '-') {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `array`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `ascii`

```
/*
 * Parse a *positive* up to 64-bit number written in ascii.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `assume`

```
  /* Matching strtol, if the base is 0 and it does not look like
   * the number is octal or hex, we assume it is base 10.
   */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `avoid`

```
  *num = 0; /* clear by default */
  DEBUGASSERT(base); /* starting now, avoid base zero */

```

[↑ Back to docs](strtoofft_c_docs.md)


## B

### `base`

```

static int get_char(char c, int base);

```

[↑ Back to docs](strtoofft_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `beginnings`

```

  /* Handle special beginnings, if present and allowed. */
  if(end[0] == '0' && end[1] == 'x') {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `bit`

```
/*
 * Parse a *positive* up to 64-bit number written in ascii.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `bool`

```
  char *end;
  bool is_negative = FALSE;
  bool overflow = FALSE;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `break`

```
      overflow = TRUE;
      break;
    }
```

[↑ Back to docs](strtoofft_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `CURL_OFFT_FLOW`

```
    /* overflow/underflow */
    return CURL_OFFT_FLOW;
  else if(str == end)
```

[↑ Back to docs](strtoofft_c_docs.md)

### `CURL_OFFT_INVAL`

```
      *endp = (char *)str; /* did not actually move */
    return CURL_OFFT_INVAL; /* nothing parsed */
  }
```

[↑ Back to docs](strtoofft_c_docs.md)

### `CURL_OFFT_OK`

```
  *num = number;
  return CURL_OFFT_OK;
}
```

[↑ Back to docs](strtoofft_c_docs.md)

### `CURL_OFF_T_MAX`

```

    if(value > (CURL_OFF_T_MAX - i) / base) {
      overflow = TRUE;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `CURL_OFF_T_MIN`

```
    if(is_negative)
      value = CURL_OFF_T_MIN;
    else
```

[↑ Back to docs](strtoofft_c_docs.md)

### `CURLofft`

```
 */
CURLofft curlx_strtoofft(const char *str, char **endp, int base,
                         curl_off_t *num)
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Custom`

```
/**
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `can`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `cannot`

```
/**
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
```

[↑ Back to docs](strtoofft_c_docs.md)

### `case`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `char`

```
         _Check_return_ _CRTIMP __int64 __cdecl _strtoi64(
             _In_z_ const char *_String,
             _Out_opt_ _Deref_post_z_ char **_EndP...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `character`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `characters`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `clear`

```
  errno = 0;
  *num = 0; /* clear by default */
  DEBUGASSERT(base); /* starting now, avoid base zero */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `condition`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `consecutive`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `const`

```
         _Check_return_ _CRTIMP __int64 __cdecl _strtoi64(
             _In_z_ const char *_String,
             _Out_opt_ _Deref_post_z_ char **_EndP...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `could`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `curl_off_t`

```
/**
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `curl_setup`

```
#include <errno.h>
#include "curl_setup.h"

```

[↑ Back to docs](strtoofft_c_docs.md)

### `curlx_strtoofft`

```
 */
CURLofft curlx_strtoofft(const char *str, char **endp, int base,
                         curl_off_t *num)
```

[↑ Back to docs](strtoofft_c_docs.md)


## D

### `DEBUGASSERT`

```
  *num = 0; /* clear by default */
  DEBUGASSERT(base); /* starting now, avoid base zero */

```

[↑ Back to docs](strtoofft_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Determine`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `decoding`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `default`

```
  errno = 0;
  *num = 0; /* clear by default */
  DEBUGASSERT(base); /* starting now, avoid base zero */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `define`

```
#  ifdef HAVE_STRTOLL
#    define strtooff strtoll
#  else
```

[↑ Back to docs](strtoofft_c_docs.md)

### `defined`

```
#  else
#    if defined(_MSC_VER) && (_MSC_VER >= 1300) && (_INTEGRAL_MAX_BITS >= 64)
#      if defined(_SAL_VERSION)
```

[↑ Back to docs](strtoofft_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `did`

```
    if(endp)
      *endp = (char *)str; /* did not actually move */
    return CURL_OFFT_INVAL; /* nothing parsed */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `digits`

```

  /* Loop handling digits. */
  for(i = get_char(end[0], base);
```

[↑ Back to docs](strtoofft_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `does`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)


## E

### `ERANGE`

```

    errno = ERANGE;
  }
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Else`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `else`

```
#    define strtooff strtoll
#  else
#    if defined(_MSC_VER) && (_MSC_VER >= 1300) && (_INTEGRAL_MAX_BITS >= 64)
```

[↑ Back to docs](strtoofft_c_docs.md)

### `end`

```
                                           char **_EndPtr, int _Radix);
#      endif
#      define strtooff _strtoi64
```

[↑ Back to docs](strtoofft_c_docs.md)

### `endif`

```
                                           char **_EndPtr, int _Radix);
#      endif
#      define strtooff _strtoi64
```

[↑ Back to docs](strtoofft_c_docs.md)

### `endp`

```
 */
static curl_off_t strtooff(const char *nptr, char **endptr, int base)
{
```

[↑ Back to docs](strtoofft_c_docs.md)

### `endptr`

```
 */
static curl_off_t strtooff(const char *nptr, char **endptr, int base)
{
```

[↑ Back to docs](strtoofft_c_docs.md)

### `errno`

```

#include <errno.h>
#include "curl_setup.h"
```

[↑ Back to docs](strtoofft_c_docs.md)

### `etc`

```
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `exist`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `extracts`

```
/**
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
```

[↑ Back to docs](strtoofft_c_docs.md)


## F

### `FALSE`

```
  char *end;
  bool is_negative = FALSE;
  bool overflow = FALSE;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Fix`

```
    if(is_negative) {
      /* Fix the sign. */
      value *= -1;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `for`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `from`

```
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `function`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `functions`

```
 * could use in case strtoll() does not exist... See
 * https://www.opengroup.org/onlinepubs/009695399/functions/strtoimax.html
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)


## G

### `get_char`

```

static int get_char(char c, int base);

```

[↑ Back to docs](strtoofft_c_docs.md)

### `given`

```
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)


## H

### `HAVE_STRTOLL`

```
#if (SIZEOF_CURL_OFF_T > SIZEOF_LONG)
#  ifdef HAVE_STRTOLL
#    define strtooff strtoll
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Handle`

```

  /* Handle the sign, if any. */
  if(end[0] == '-') {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `had`

```
  else if(end[0] == '\0') {
    /* We had nothing but perhaps some whitespace -- there was no number. */
    if(endptr) {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `handling`

```

  /* Loop handling digits. */
  for(i = get_char(end[0], base);
```

[↑ Back to docs](strtoofft_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `hex`

```
  /* Matching strtol, if the base is 0 and it does not look like
   * the number is octal or hex, we assume it is base 10.
   */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)


## I

### `IEEE`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `ISBLANK`

```
  end = (char *)nptr;
  while(ISBLANK(end[0])) {
    end++;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `ISO`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `ISSPACE`

```
    str++;
  if(('-' == *str) || (ISSPACE(*str))) {
    if(endp)
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `ifdef`

```
#if (SIZEOF_CURL_OFF_T > SIZEOF_LONG)
#  ifdef HAVE_STRTOLL
#    define strtooff strtoll
```

[↑ Back to docs](strtoofft_c_docs.md)

### `ifndef`

```
{
#ifndef NO_RANGE_TEST
  int value = -1;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `include`

```

#include <errno.h>
#include "curl_setup.h"
```

[↑ Back to docs](strtoofft_c_docs.md)

### `input`

```
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `int`

```
#      if defined(_SAL_VERSION)
         _Check_return_ _CRTIMP __int64 __cdecl _strtoi64(
             _In_z_ const char *_String,
```

[↑ Back to docs](strtoofft_c_docs.md)

### `interpret`

```
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
```

[↑ Back to docs](strtoofft_c_docs.md)

### `interpreted`

```
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
```

[↑ Back to docs](strtoofft_c_docs.md)

### `is_negative`

```
  char *end;
  bool is_negative = FALSE;
  bool overflow = FALSE;
```

[↑ Back to docs](strtoofft_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Loop`

```

  /* Loop handling digits. */
  for(i = get_char(end[0], base);
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Lowercase`

```
  if(value >= 10 + 26)
    value -= 26;                /* Lowercase. */
#endif
```

[↑ Back to docs](strtoofft_c_docs.md)

### `leading`

```

  /* Skip leading whitespace. */
  end = (char *)nptr;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `like`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `look`

```

  /* Matching strtol, if the base is 0 and it does not look like
   * the number is octal or hex, we assume it is base 10.
```

[↑ Back to docs](strtoofft_c_docs.md)


## M

### `Matching`

```

  /* Matching strtol, if the base is 0 and it does not look like
   * the number is octal or hex, we assume it is base 10.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `memchr`

```

  cp = memchr(valchars, c, 10 + 26 + 26);

```

[↑ Back to docs](strtoofft_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `move`

```
    if(endp)
      *endp = (char *)str; /* did not actually move */
    return CURL_OFFT_INVAL; /* nothing parsed */
```

[↑ Back to docs](strtoofft_c_docs.md)


## N

### `NOTE`

```
/*
 * NOTE:
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `NO_RANGE_TEST`

```

#define NO_RANGE_TEST

```

[↑ Back to docs](strtoofft_c_docs.md)

### `NULL`

```
{
  char *end = NULL;
  curl_off_t number;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `need`

```
}
#endif  /* Only present if we need strtoll, but do not have it. */

```

[↑ Back to docs](strtoofft_c_docs.md)

### `not`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `nothing`

```
  else if(end[0] == '\0') {
    /* We had nothing but perhaps some whitespace -- there was no number. */
    if(endptr) {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `now`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `nptr`

```
 */
static curl_off_t strtooff(const char *nptr, char **endptr, int base)
{
```

[↑ Back to docs](strtoofft_c_docs.md)

### `null`

```
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `num`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `number`

```
  else if(end[0] == '\0') {
    /* We had nothing but perhaps some whitespace -- there was no number. */
    if(endptr) {
```

[↑ Back to docs](strtoofft_c_docs.md)


## O

### `Only`

```
}
#endif  /* Only present if we need strtoll, but do not have it. */

```

[↑ Back to docs](strtoofft_c_docs.md)

### `octal`

```
  /* Matching strtol, if the base is 0 and it does not look like
   * the number is octal or hex, we assume it is base 10.
   */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `onlinepubs`

```
 * could use in case strtoll() does not exist... See
 * https://www.opengroup.org/onlinepubs/009695399/functions/strtoimax.html
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `opengroup`

```
 * could use in case strtoll() does not exist... See
 * https://www.opengroup.org/onlinepubs/009695399/functions/strtoimax.html
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `org`

```
 * could use in case strtoll() does not exist... See
 * https://www.opengroup.org/onlinepubs/009695399/functions/strtoimax.html
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `out`

```
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
```

[↑ Back to docs](strtoofft_c_docs.md)

### `overflow`

```
  bool is_negative = FALSE;
  bool overflow = FALSE;
  int i;
```

[↑ Back to docs](strtoofft_c_docs.md)


## P

### `PRIVATE_STRTOOFF`

```
#    else
#      define PRIVATE_STRTOOFF 1
#    endif
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Parse`

```
/*
 * Parse a *positive* up to 64-bit number written in ascii.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `param`

```
 *
 * @param c     the character to interpret according to base
 * @param base  the base in which to interpret c
```

[↑ Back to docs](strtoofft_c_docs.md)

### `parsed`

```
      *endp = (char *)str; /* did not actually move */
    return CURL_OFFT_INVAL; /* nothing parsed */
  }
```

[↑ Back to docs](strtoofft_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `perhaps`

```
  else if(end[0] == '\0') {
    /* We had nothing but perhaps some whitespace -- there was no number. */
    if(endptr) {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `positive`

```
/*
 * Parse a *positive* up to 64-bit number written in ascii.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `present`

```

  /* Handle special beginnings, if present and allowed. */
  if(end[0] == '0' && end[1] == 'x') {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `properly`

```
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
```

[↑ Back to docs](strtoofft_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)


## R

### `Range`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Returns`

```
/**
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
```

[↑ Back to docs](strtoofft_c_docs.md)

### `range`

```
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
```

[↑ Back to docs](strtoofft_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `return`

```
#      if defined(_SAL_VERSION)
         _Check_return_ _CRTIMP __int64 __cdecl _strtoi64(
             _In_z_ const char *_String,
```

[↑ Back to docs](strtoofft_c_docs.md)

### `returns`

```
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)


## S

### `SIZEOF_CURL_OFF_T`

```

#if (SIZEOF_CURL_OFF_T > SIZEOF_LONG)
#  ifdef HAVE_STRTOLL
```

[↑ Back to docs](strtoofft_c_docs.md)

### `SIZEOF_LONG`

```

#if (SIZEOF_CURL_OFF_T > SIZEOF_LONG)
#  ifdef HAVE_STRTOLL
```

[↑ Back to docs](strtoofft_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `See`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Skip`

```

  /* Skip leading whitespace. */
  end = (char *)nptr;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Std`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `scanned`

```
/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition n...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `sign`

```

  /* Handle the sign, if any. */
  if(end[0] == '-') {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `some`

```
  else if(end[0] == '\0') {
    /* We had nothing but perhaps some whitespace -- there was no number. */
    if(endptr) {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `special`

```

  /* Handle special beginnings, if present and allowed. */
  if(end[0] == '0' && end[1] == 'x') {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `standard`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `starting`

```
  *num = 0; /* clear by default */
  DEBUGASSERT(base); /* starting now, avoid base zero */

```

[↑ Back to docs](strtoofft_c_docs.md)

### `static`

```

static const char valchars[] =
            "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
```

[↑ Back to docs](strtoofft_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `string`

```
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `strtoimax`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `strtol`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `strtoll`

```
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
 * https://www.ope...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `strtooff`

```

#include "strtoofft.h"

```

[↑ Back to docs](strtoofft_c_docs.md)

### `strtoofft`

```

#include "strtoofft.h"

```

[↑ Back to docs](strtoofft_c_docs.md)


## T

### `TRUE`

```
  if(end[0] == '-') {
    is_negative = TRUE;
    end++;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `tests`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `that`

```
 * Returns the value of c in the given base, or -1 if c cannot
 * be interpreted properly in that base (i.e., is out of range,
 * is a null, etc.).
```

[↑ Back to docs](strtoofft_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `there`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](strtoofft_c_docs.md)

### `underflow`

```
  if(errno == ERANGE)
    /* overflow/underflow */
    return CURL_OFFT_FLOW;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `used`

```

/* Range tests can be used for alphanum decoding if characters are consecutive,
   like in ASCII. Else an array is scanned. Determine this condition ...
```

[↑ Back to docs](strtoofft_c_docs.md)


## V

### `valchars`

```

static const char valchars[] =
            "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
```

[↑ Back to docs](strtoofft_c_docs.md)

### `value`

```
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `version`

```
/**
 * Custom version of the strtooff function. This extracts a curl_off_t
 * value from the given input string and returns it.
```

[↑ Back to docs](strtoofft_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtoofft_c_docs.md)

### `was`

```
  else if(end[0] == '\0') {
    /* We had nothing but perhaps some whitespace -- there was no number. */
    if(endptr) {
```

[↑ Back to docs](strtoofft_c_docs.md)

### `we`

```
 *
 * In the ISO C standard (IEEE Std 1003.1), there is a strtoimax() function we
 * could use in case strtoll() does not exist... See
```

[↑ Back to docs](strtoofft_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtoofft_c_docs.md)

### `while`

```
  end = (char *)nptr;
  while(ISBLANK(end[0])) {
    end++;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `whitespace`

```

  /* Skip leading whitespace. */
  end = (char *)nptr;
```

[↑ Back to docs](strtoofft_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtoofft_c_docs.md)

### `written`

```
/*
 * Parse a *positive* up to 64-bit number written in ascii.
 */
```

[↑ Back to docs](strtoofft_c_docs.md)

### `www`

```
 * could use in case strtoll() does not exist... See
 * https://www.opengroup.org/onlinepubs/009695399/functions/strtoimax.html
 */
```

[↑ Back to docs](strtoofft_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtoofft_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtoofft_c_docs.md)


## Z

### `zero`

```
  *num = 0; /* clear by default */
  DEBUGASSERT(base); /* starting now, avoid base zero */

```

[↑ Back to docs](strtoofft_c_docs.md)


## _

### `_strtoi64`

```
#      if defined(_SAL_VERSION)
         _Check_return_ _CRTIMP __int64 __cdecl _strtoi64(
             _In_z_ const char *_String,
```

[↑ Back to docs](strtoofft_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
