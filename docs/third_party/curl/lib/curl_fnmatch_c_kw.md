# Keywords Index: curl_fnmatch.c

**Source:** `third_party/curl/lib/curl_fnmatch.c`
**Total Keywords:** 222

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `alnum`

```
    charset[CURLFNM_DIGIT] = 1;
  else if(strcmp(keyword, "alnum") == 0)
    charset[CURLFNM_ALNUM] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `alpha`

```
    charset[CURLFNM_ALNUM] = 1;
  else if(strcmp(keyword, "alpha") == 0)
    charset[CURLFNM_ALPHA] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `argument`

```
{
  (void)ptr; /* the argument is specified by the curl_fnmatch_callback
                prototype, but not used by Curl_fnmatch() */
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `avoid`

```
      else
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of th...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## B

### `bad`

```

/* returns 1 (true) if pattern is OK, 0 if is bad ("p" is pattern pointer) */
static int setcharset(unsigned char **p, unsigned char *charset)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `because`

```
        return CURL_FNMATCH_NOMATCH;
      /* Regroup consecutive stars and question marks. This can be done because
         '*?*?*' can be expressed...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `blank`

```
    charset[CURLFNM_SPACE] = 1;
  else if(strcmp(keyword, "blank") == 0)
    charset[CURLFNM_BLANK] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `bool`

```
  unsigned char *p = *pattern;
  bool found = FALSE;
  for(i = 0; !found; i++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `break`

```
        return SETCHARSET_FAIL;
      break;
    case CURLFNM_PKW_DDOT:
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## C

### `CCLASS_DIGIT`

```
  CCLASS_OTHER = 0,
  CCLASS_DIGIT,
  CCLASS_UPPER,
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CCLASS_LOWER`

```
  CCLASS_UPPER,
  CCLASS_LOWER
} char_class;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CCLASS_OTHER`

```
typedef enum {
  CCLASS_OTHER = 0,
  CCLASS_DIGIT,
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CCLASS_UPPER`

```
  CCLASS_DIGIT,
  CCLASS_UPPER,
  CCLASS_LOWER
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_ALNUM`

```

#define CURLFNM_ALNUM   (CURLFNM_CHARSET_LEN + 1)
#define CURLFNM_DIGIT   (CURLFNM_CHARSET_LEN + 2)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_ALPHA`

```
#define CURLFNM_XDIGIT  (CURLFNM_CHARSET_LEN + 3)
#define CURLFNM_ALPHA   (CURLFNM_CHARSET_LEN + 4)
#define CURLFNM_PRINT   (CURLFNM_CHARSET_LEN + 5)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_BLANK`

```
#define CURLFNM_PRINT   (CURLFNM_CHARSET_LEN + 5)
#define CURLFNM_BLANK   (CURLFNM_CHARSET_LEN + 6)
#define CURLFNM_LOWER   (CURLFNM_CHARSET_LEN + 7)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_CHARSET_LEN`

```

#define CURLFNM_CHARSET_LEN (sizeof(char) * 256)
#define CURLFNM_CHSET_SIZE (CURLFNM_CHARSET_LEN + 15)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_CHSET_SIZE`

```
#define CURLFNM_CHARSET_LEN (sizeof(char) * 256)
#define CURLFNM_CHSET_SIZE (CURLFNM_CHARSET_LEN + 15)

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_DIGIT`

```
#define CURLFNM_ALNUM   (CURLFNM_CHARSET_LEN + 1)
#define CURLFNM_DIGIT   (CURLFNM_CHARSET_LEN + 2)
#define CURLFNM_XDIGIT  (CURLFNM_CHARSET_LEN + 3)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_GRAPH`

```
#define CURLFNM_LOWER   (CURLFNM_CHARSET_LEN + 7)
#define CURLFNM_GRAPH   (CURLFNM_CHARSET_LEN + 8)
#define CURLFNM_SPACE   (CURLFNM_CHARSET_LEN + 9)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_LOWER`

```
#define CURLFNM_BLANK   (CURLFNM_CHARSET_LEN + 6)
#define CURLFNM_LOWER   (CURLFNM_CHARSET_LEN + 7)
#define CURLFNM_GRAPH   (CURLFNM_CHARSET_LEN + 8)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_NEGATE`

```

#define CURLFNM_NEGATE  CURLFNM_CHARSET_LEN

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_PKW_DDOT`

```
  CURLFNM_PKW_INIT = 0,
  CURLFNM_PKW_DDOT
} parsekey_state;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_PKW_INIT`

```
typedef enum {
  CURLFNM_PKW_INIT = 0,
  CURLFNM_PKW_DDOT
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_PRINT`

```
#define CURLFNM_ALPHA   (CURLFNM_CHARSET_LEN + 4)
#define CURLFNM_PRINT   (CURLFNM_CHARSET_LEN + 5)
#define CURLFNM_BLANK   (CURLFNM_CHARSET_LEN + 6)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_SCHS_DEFAULT`

```
typedef enum {
  CURLFNM_SCHS_DEFAULT = 0,
  CURLFNM_SCHS_RIGHTBR,
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_SCHS_RIGHTBR`

```
  CURLFNM_SCHS_DEFAULT = 0,
  CURLFNM_SCHS_RIGHTBR,
  CURLFNM_SCHS_RIGHTBRLEFTBR
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_SCHS_RIGHTBRLEFTBR`

```
  CURLFNM_SCHS_RIGHTBR,
  CURLFNM_SCHS_RIGHTBRLEFTBR
} setcharset_state;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_SPACE`

```
#define CURLFNM_GRAPH   (CURLFNM_CHARSET_LEN + 8)
#define CURLFNM_SPACE   (CURLFNM_CHARSET_LEN + 9)
#define CURLFNM_UPPER   (CURLFNM_CHARSET_LEN + 10)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_UPPER`

```
#define CURLFNM_SPACE   (CURLFNM_CHARSET_LEN + 9)
#define CURLFNM_UPPER   (CURLFNM_CHARSET_LEN + 10)

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURLFNM_XDIGIT`

```
#define CURLFNM_DIGIT   (CURLFNM_CHARSET_LEN + 2)
#define CURLFNM_XDIGIT  (CURLFNM_CHARSET_LEN + 3)
#define CURLFNM_ALPHA   (CURLFNM_CHARSET_LEN + 4)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURL_DISABLE_FTP`

```
#include "curl_setup.h"
#ifndef CURL_DISABLE_FTP
#include <curl/curl.h>
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURL_FNMATCH_FAIL`

```
  if(!pattern || !string) {
    return CURL_FNMATCH_FAIL;
  }
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURL_FNMATCH_MATCH`

```
        if(*++p == '\0')
          return CURL_FNMATCH_MATCH;
        if(*p == '?') {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `CURL_FNMATCH_NOMATCH`

```
      if(!maxstars)
        return CURL_FNMATCH_NOMATCH;
      /* Regroup consecutive stars and question marks. This can be done because
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Chars`

```
      while(c++ != endrange)
        if(charclass(c) == cc)  /* Chars in class may be not consecutive. */
          charset[c] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Curl_fnmatch`

```
 */
int Curl_fnmatch(void *ptr, const char *pattern, const char *string)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `caller`

```

  *pattern = p; /* move caller's pattern pointer */
  if(strcmp(keyword, "digit") == 0)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `can`

```
        return CURL_FNMATCH_NOMATCH;
      /* Regroup consecutive stars and question marks. This can be done because
         '*?*?*' can be expressed...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `case`

```
    switch(state) {
    case CURLFNM_PKW_INIT:
      if(ISLOWER(c))
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `char`

```

#define CURLFNM_CHARSET_LEN (sizeof(char) * 256)
#define CURLFNM_CHSET_SIZE (CURLFNM_CHARSET_LEN + 15)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `char_class`

```
  CCLASS_LOWER
} char_class;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `character`

```

/* Return the character class. */
static char_class charclass(unsigned char c)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `characters`

```
      }
      /* Skip string characters until we find a match with pattern suffix. */
      for(maxstars--; *s; s++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `charclass`

```
/* Return the character class. */
static char_class charclass(unsigned char c)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `charset`

```
  CURLFNM_SCHS_RIGHTBRLEFTBR
} setcharset_state;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `class`

```
  CCLASS_LOWER
} char_class;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `compiling`

```
         * nonsense warning 'statement not reached' at end of the fnc when
         * compiling on Solaris */
        goto fail;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `consecutive`

```
      while(c++ != endrange)
        if(charclass(c) == cc)  /* Chars in class may be not consecutive. */
          charset[c] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `const`

```

static int loop(const unsigned char *pattern, const unsigned char *string,
                int maxstars)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `curl_fnmatch`

```

#include "curl_fnmatch.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `curl_fnmatch_callback`

```
{
  (void)ptr; /* the argument is specified by the curl_fnmatch_callback
                prototype, but not used by Curl_fnmatch() */
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `curl_memory`

```
#include "curl_fnmatch.h"
#include "curl_memory.h"

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#ifndef CURL_DISABLE_FTP
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `default`

```

    default:
      if(*p++ != *s++)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `define`

```

#define CURLFNM_CHARSET_LEN (sizeof(char) * 256)
#define CURLFNM_CHSET_SIZE (CURLFNM_CHARSET_LEN + 15)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `digit`

```
  *pattern = p; /* move caller's pattern pointer */
  if(strcmp(keyword, "digit") == 0)
    charset[CURLFNM_DIGIT] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `disabled`

```

#endif /* if FTP is disabled */

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `done`

```
        return CURL_FNMATCH_NOMATCH;
      /* Regroup consecutive stars and question marks. This can be done because
         '*?*?*' can be expressed...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `else`

```
        keyword[i] = c;
      else if(c == ':')
        state = CURLFNM_PKW_DDOT;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `end`

```
    char_class cc = charclass(c);
    unsigned char endrange = *p++;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `endrange`

```
    char_class cc = charclass(c);
    unsigned char endrange = *p++;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `enum`

```

typedef enum {
  CURLFNM_SCHS_DEFAULT = 0,
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `error`

```
    case '[':
      pp = p + 1; /* Copy in case of syntax error in set. */
      if(setcharset(&pp, charset)) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `expressed`

```
      /* Regroup consecutive stars and question marks. This can be done because
         '*?*?*' can be expressed as '??*'. */
      for(;;) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## F

### `FALSE`

```
  unsigned char *p = *pattern;
  bool found = FALSE;
  for(i = 0; !found; i++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `FNM_NOMATCH`

```
    return CURL_FNMATCH_MATCH;
  case FNM_NOMATCH:
    return CURL_FNMATCH_NOMATCH;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `FTP`

```
#include "curl_setup.h"
#ifndef CURL_DISABLE_FTP
#include <curl/curl.h>
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `fail`

```
      else
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of th...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `find`

```
      }
      /* Skip string characters until we find a match with pattern suffix. */
      for(maxstars--; *s; s++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `fnc`

```
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of the fnc when
...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `fnmatch`

```

#include "curl_fnmatch.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `for`

```
  bool found = FALSE;
  for(i = 0; !found; i++) {
    char c = (char)*p++;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `found`

```
  unsigned char *p = *pattern;
  bool found = FALSE;
  for(i = 0; !found; i++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## G

### `goto`

```
      else
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of th...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `graph`

```
    charset[CURLFNM_PRINT] = 1;
  else if(strcmp(keyword, "graph") == 0)
    charset[CURLFNM_GRAPH] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## H

### `HAVE_FNMATCH`

```

#ifndef HAVE_FNMATCH

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## I

### `ISALNUM`

```
  charset[c] = 1;
  if(ISALNUM(c) && *p++ == '-') {
    char_class cc = charclass(c);
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISALPHA`

```
        else if(charset[CURLFNM_ALPHA])
          found = ISALPHA(*s);
        else if(charset[CURLFNM_DIGIT])
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISBLANK`

```
        else if(charset[CURLFNM_BLANK])
          found = ISBLANK(*s);
        else if(charset[CURLFNM_GRAPH])
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISDIGIT`

```
    return CCLASS_LOWER;
  if(ISDIGIT(c))
    return CCLASS_DIGIT;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISGRAPH`

```
        else if(charset[CURLFNM_GRAPH])
          found = ISGRAPH(*s);

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISLOWER`

```
    case CURLFNM_PKW_INIT:
      if(ISLOWER(c))
        keyword[i] = c;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISPRINT`

```
      }
      else if(ISPRINT(c)) {
        charset[c] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISSPACE`

```
        else if(charset[CURLFNM_SPACE])
          found = ISSPACE(*s);
        else if(charset[CURLFNM_UPPER])
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISUPPER`

```
{
  if(ISUPPER(c))
    return CCLASS_UPPER;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ISXDIGIT`

```
        else if(charset[CURLFNM_XDIGIT])
          found = ISXDIGIT(*s);
        else if(charset[CURLFNM_PRINT])
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Include`

```

/* Include a character or a range in set. */
static void setcharorrange(unsigned char **pp, unsigned char *charset)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ifndef`

```
#include "curl_setup.h"
#ifndef CURL_DISABLE_FTP
#include <curl/curl.h>
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `include`

```

#include "curl_setup.h"
#ifndef CURL_DISABLE_FTP
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `instead`

```
      else
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of th...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `int`

```

static int parsekeyword(unsigned char **pattern, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## K

### `KEYLEN`

```
  parsekey_state state = CURLFNM_PKW_INIT;
#define KEYLEN 10
  char keyword[KEYLEN] = { 0 };
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `keyword`

```

static int parsekeyword(unsigned char **pattern, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `last`

```

/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `loop`

```

static int loop(const unsigned char *pattern, const unsigned char *string,
                int maxstars)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `lower`

```
    charset[CURLFNM_UPPER] = 1;
  else if(strcmp(keyword, "lower") == 0)
    charset[CURLFNM_LOWER] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## M

### `marks`

```
        return CURL_FNMATCH_NOMATCH;
      /* Regroup consecutive stars and question marks. This can be done because
         '*?*?*' can be expressed...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `match`

```

#include "curl_fnmatch.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `maxstars`

```
static int loop(const unsigned char *pattern, const unsigned char *string,
                int maxstars)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `memset`

```

  memset(charset, 0, CURLFNM_CHSET_SIZE);
  for(;;) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `mismatch`

```
      }
      /* Syntax error in set; mismatch! */
      return CURL_FNMATCH_NOMATCH;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `move`

```

  *pattern = p; /* move caller's pattern pointer */
  if(strcmp(keyword, "digit") == 0)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## N

### `negate`

```
          else
            charset[CURLFNM_NEGATE] = 1; /* negate charset */
        }
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `nonsense`

```
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of the fnc when
...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `not`

```
      while(c++ != endrange)
        if(charclass(c) == cc)  /* Chars in class may be not consecutive. */
          charset[c] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `parsekey_state`

```
  CURLFNM_PKW_DDOT
} parsekey_state;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `parsekeyword`

```

static int parsekeyword(unsigned char **pattern, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `pattern`

```

static int parsekeyword(unsigned char **pattern, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `pointer`

```

  *pattern = p; /* move caller's pattern pointer */
  if(strcmp(keyword, "digit") == 0)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `print`

```
    charset[CURLFNM_XDIGIT] = 1;
  else if(strcmp(keyword, "print") == 0)
    charset[CURLFNM_PRINT] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `prototype`

```
  (void)ptr; /* the argument is specified by the curl_fnmatch_callback
                prototype, but not used by Curl_fnmatch() */
  if(!pattern || !...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `ptr`

```
 */
int Curl_fnmatch(void *ptr, const char *pattern, const char *string)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## Q

### `question`

```
        return CURL_FNMATCH_NOMATCH;
      /* Regroup consecutive stars and question marks. This can be done because
         '*?*?*' can be expressed...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## R

### `Regroup`

```
        return CURL_FNMATCH_NOMATCH;
      /* Regroup consecutive stars and question marks. This can be done because
         '*?*?*' can be expressed...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Return`

```

/* Return the character class. */
static char_class charclass(unsigned char c)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `range`

```

/* Include a character or a range in set. */
static void setcharorrange(unsigned char **pp, unsigned char *charset)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `reached`

```
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of the fnc when
...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `return`

```
    if(i >= KEYLEN)
      return SETCHARSET_FAIL;
    switch(state) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `returns`

```

/* returns 1 (true) if pattern is OK, 0 if is bad ("p" is pattern pointer) */
static int setcharset(unsigned char **p, unsigned char *charset)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## S

### `SETCHARSET_FAIL`

```
#define SETCHARSET_OK     1
#define SETCHARSET_FAIL   0

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `SETCHARSET_OK`

```

#define SETCHARSET_OK     1
#define SETCHARSET_FAIL   0
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Skip`

```
      }
      /* Skip string characters until we find a match with pattern suffix. */
      for(maxstars--; *s; s++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Solaris`

```
         * nonsense warning 'statement not reached' at end of the fnc when
         * compiling on Solaris */
        goto fail;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `Syntax`

```
      }
      /* Syntax error in set; mismatch! */
      return CURL_FNMATCH_NOMATCH;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `set`

```

#include "curl_setup.h"
#ifndef CURL_DISABLE_FTP
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `setcharorrange`

```
/* Include a character or a range in set. */
static void setcharorrange(unsigned char **pp, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `setcharset`

```
  CURLFNM_SCHS_RIGHTBRLEFTBR
} setcharset_state;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `setcharset_state`

```
  CURLFNM_SCHS_RIGHTBRLEFTBR
} setcharset_state;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `sizeof`

```

#define CURLFNM_CHARSET_LEN (sizeof(char) * 256)
#define CURLFNM_CHSET_SIZE (CURLFNM_CHARSET_LEN + 15)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `something_found`

```
  setcharset_state state = CURLFNM_SCHS_DEFAULT;
  bool something_found = FALSE;
  unsigned char c;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `space`

```
    charset[CURLFNM_GRAPH] = 1;
  else if(strcmp(keyword, "space") == 0)
    charset[CURLFNM_SPACE] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `specified`

```
{
  (void)ptr; /* the argument is specified by the curl_fnmatch_callback
                prototype, but not used by Curl_fnmatch() */
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `stars`

```
static int loop(const unsigned char *pattern, const unsigned char *string,
                int maxstars)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `state`

```
  CURLFNM_SCHS_RIGHTBRLEFTBR
} setcharset_state;

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `statement`

```
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of the fnc when
...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `static`

```

static int parsekeyword(unsigned char **pattern, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `strcmp`

```
  *pattern = p; /* move caller's pattern pointer */
  if(strcmp(keyword, "digit") == 0)
    charset[CURLFNM_DIGIT] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `string`

```

static int loop(const unsigned char *pattern, const unsigned char *string,
                int maxstars)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `suffix`

```
      }
      /* Skip string characters until we find a match with pattern suffix. */
      for(maxstars--; *s; s++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `switch`

```
      return SETCHARSET_FAIL;
    switch(state) {
    case CURLFNM_PKW_INIT:
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `syntax`

```
    case '[':
      pp = p + 1; /* Copy in case of syntax error in set. */
      if(setcharset(&pp, charset)) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## T

### `TRUE`

```
      if(c == ']')
        found = TRUE;
      else
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `true`

```

/* returns 1 (true) if pattern is OK, 0 if is bad ("p" is pattern pointer) */
static int setcharset(unsigned char **p, unsigned char *charset)
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `typedef`

```

typedef enum {
  CURLFNM_SCHS_DEFAULT = 0,
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## U

### `undef`

```
  }
#undef KEYLEN

```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `unittest`

```
/*
 * @unittest: 1307
 */
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `unsigned`

```

static int parsekeyword(unsigned char **pattern, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `until`

```
      }
      /* Skip string characters until we find a match with pattern suffix. */
      for(maxstars--; *s; s++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `upper`

```
    charset[CURLFNM_BLANK] = 1;
  else if(strcmp(keyword, "upper") == 0)
    charset[CURLFNM_UPPER] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `used`

```
      else
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of th...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## V

### `void`

```
/* Include a character or a range in set. */
static void setcharorrange(unsigned char **pp, unsigned char *charset)
{
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `warning`

```
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of the fnc when
...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `when`

```
        /* used 'goto fail' instead of 'return SETCHARSET_FAIL' to avoid a
         * nonsense warning 'statement not reached' at end of the fnc when
...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `while`

```
    if(endrange >= c && charclass(endrange) == cc) {
      while(c++ != endrange)
        if(charclass(c) == cc)  /* Chars in class may be not consecu...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `with`

```
      }
      /* Skip string characters until we find a match with pattern suffix. */
      for(maxstars--; *s; s++) {
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## X

### `xdigit`

```
    charset[CURLFNM_ALPHA] = 1;
  else if(strcmp(keyword, "xdigit") == 0)
    charset[CURLFNM_XDIGIT] = 1;
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_fnmatch_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_fnmatch_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
