# Keywords Index: strtok.c

**Source:** `third_party/curl/lib/strtok.c`
**Total Keywords:** 123

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtok_c_docs.md)

### `advance`

```
      **end = '\0';  /* null-terminate it! */
      ++*end;        /* advance the last pointer to beyond the null byte */
    }
```

[↑ Back to docs](strtok_c_docs.md)

### `after`

```

    /* set the end pointer to the first byte after the start */
    *end = start + 1;
```

[↑ Back to docs](strtok_c_docs.md)

### `all`

```

  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
```

[↑ Back to docs](strtok_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtok_c_docs.md)

### `beyond`

```
      **end = '\0';  /* null-terminate it! */
      ++*end;        /* advance the last pointer to beyond the null byte */
    }
```

[↑ Back to docs](strtok_c_docs.md)

### `byte`

```

    /* set the end pointer to the first byte after the start */
    *end = start + 1;
```

[↑ Back to docs](strtok_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `Curl_strtok_r`

```
char *
Curl_strtok_r(char *ptr, const char *sep, char **end)
{
```

[↑ Back to docs](strtok_c_docs.md)

### `char`

```

char *
Curl_strtok_r(char *ptr, const char *sep, char **end)
```

[↑ Back to docs](strtok_c_docs.md)

### `character`

```
    /* scan through the string to find where it ends, it ends on a
       null byte or a character that exists in the separator string */
    while(**...
```

[↑ Back to docs](strtok_c_docs.md)

### `compiled`

```

#endif /* this was only compiled if strtok_r was not present */

```

[↑ Back to docs](strtok_c_docs.md)

### `const`

```
char *
Curl_strtok_r(char *ptr, const char *sep, char **end)
{
```

[↑ Back to docs](strtok_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtok_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](strtok_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtok_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `end`

```
char *
Curl_strtok_r(char *ptr, const char *sep, char **end)
{
```

[↑ Back to docs](strtok_c_docs.md)

### `ended`

```

  /* we ended up on a null byte, there are no more strings to find! */
  return NULL;
```

[↑ Back to docs](strtok_c_docs.md)

### `endif`

```

#endif /* this was only compiled if strtok_r was not present */

```

[↑ Back to docs](strtok_c_docs.md)

### `ends`

```

    /* scan through the string to find where it ends, it ends on a
       null byte or a character that exists in the separator string */
```

[↑ Back to docs](strtok_c_docs.md)

### `exists`

```
    /* scan through the string to find where it ends, it ends on a
       null byte or a character that exists in the separator string */
    while(**...
```

[↑ Back to docs](strtok_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtok_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `find`

```

    /* scan through the string to find where it ends, it ends on a
       null byte or a character that exists in the separator string */
```

[↑ Back to docs](strtok_c_docs.md)

### `first`

```

    /* set the end pointer to the first byte after the start */
    *end = start + 1;
```

[↑ Back to docs](strtok_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](strtok_c_docs.md)


## G

### `get`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)

### `got`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)


## H

### `HAVE_STRTOK_R`

```

#ifndef HAVE_STRTOK_R
#include <stddef.h>
```

[↑ Back to docs](strtok_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strtok_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `ifndef`

```

#ifndef HAVE_STRTOK_R
#include <stddef.h>
```

[↑ Back to docs](strtok_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](strtok_c_docs.md)

### `including`

```

  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
```

[↑ Back to docs](strtok_c_docs.md)

### `input`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)

### `instead`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strtok_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `last`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)

### `letters`

```

  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
```

[↑ Back to docs](strtok_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `more`

```

  /* we ended up on a null byte, there are no more strings to find! */
  return NULL;
```

[↑ Back to docs](strtok_c_docs.md)


## N

### `NULL`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)

### `next`

```
  if(*ptr) {
    /* so this is where the next piece of string starts */
    char *start = ptr;
```

[↑ Back to docs](strtok_c_docs.md)

### `not`

```
    if(**end) {
      /* the end is not a null byte */
      **end = '\0';  /* null-terminate it! */
```

[↑ Back to docs](strtok_c_docs.md)

### `null`

```
    /* scan through the string to find where it ends, it ends on a
       null byte or a character that exists in the separator string */
    while(**...
```

[↑ Back to docs](strtok_c_docs.md)


## O

### `only`

```

#endif /* this was only compiled if strtok_r was not present */

```

[↑ Back to docs](strtok_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `our`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](strtok_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `pass`

```

  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
```

[↑ Back to docs](strtok_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtok_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtok_c_docs.md)

### `piece`

```
  if(*ptr) {
    /* so this is where the next piece of string starts */
    char *start = ptr;
```

[↑ Back to docs](strtok_c_docs.md)

### `pointer`

```

    /* set the end pointer to the first byte after the start */
    *end = start + 1;
```

[↑ Back to docs](strtok_c_docs.md)

### `position`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)

### `present`

```

#endif /* this was only compiled if strtok_r was not present */

```

[↑ Back to docs](strtok_c_docs.md)

### `ptr`

```
char *
Curl_strtok_r(char *ptr, const char *sep, char **end)
{
```

[↑ Back to docs](strtok_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `return`

```

    return start; /* return the position where the string starts */
  }
```

[↑ Back to docs](strtok_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtok_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `scan`

```

    /* scan through the string to find where it ends, it ends on a
       null byte or a character that exists in the separator string */
```

[↑ Back to docs](strtok_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `sep`

```
char *
Curl_strtok_r(char *ptr, const char *sep, char **end)
{
```

[↑ Back to docs](strtok_c_docs.md)

### `separator`

```

  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
```

[↑ Back to docs](strtok_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](strtok_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `start`

```
  if(*ptr) {
    /* so this is where the next piece of string starts */
    char *start = ptr;
```

[↑ Back to docs](strtok_c_docs.md)

### `starts`

```
  if(*ptr) {
    /* so this is where the next piece of string starts */
    char *start = ptr;
```

[↑ Back to docs](strtok_c_docs.md)

### `stddef`

```
#ifndef HAVE_STRTOK_R
#include <stddef.h>

```

[↑ Back to docs](strtok_c_docs.md)

### `strchr`

```
  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
    ++ptr;
```

[↑ Back to docs](strtok_c_docs.md)

### `string`

```

  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
```

[↑ Back to docs](strtok_c_docs.md)

### `strings`

```

  /* we ended up on a null byte, there are no more strings to find! */
  return NULL;
```

[↑ Back to docs](strtok_c_docs.md)

### `strtok`

```

#include "strtok.h"

```

[↑ Back to docs](strtok_c_docs.md)

### `strtok_r`

```
char *
Curl_strtok_r(char *ptr, const char *sep, char **end)
{
```

[↑ Back to docs](strtok_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `terminate`

```
      /* the end is not a null byte */
      **end = '\0';  /* null-terminate it! */
      ++*end;        /* advance the last pointer to beyond the nu...
```

[↑ Back to docs](strtok_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `that`

```

  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
```

[↑ Back to docs](strtok_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `then`

```
  if(!ptr)
    /* we got NULL input so then we get our last position instead */
    ptr = *end;
```

[↑ Back to docs](strtok_c_docs.md)

### `there`

```

  /* we ended up on a null byte, there are no more strings to find! */
  return NULL;
```

[↑ Back to docs](strtok_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)

### `through`

```

    /* scan through the string to find where it ends, it ends on a
       null byte or a character that exists in the separator string */
```

[↑ Back to docs](strtok_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](strtok_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtok_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strtok_c_docs.md)

### `was`

```

#endif /* this was only compiled if strtok_r was not present */

```

[↑ Back to docs](strtok_c_docs.md)

### `where`

```
  if(*ptr) {
    /* so this is where the next piece of string starts */
    char *start = ptr;
```

[↑ Back to docs](strtok_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strtok_c_docs.md)

### `while`

```
  /* pass all letters that are including in the separator string */
  while(*ptr && strchr(sep, *ptr))
    ++ptr;
```

[↑ Back to docs](strtok_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strtok_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strtok_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strtok_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
