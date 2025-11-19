# Keywords Index: curl_get_line.c

**Source:** `third_party/curl/lib/curl_get_line.c`
**Total Keywords:** 117

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `all`

```
        /* end of the line */
        return 1; /* all good */

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `append`

```
      else if(feof(input)) {
        /* append a newline */
        result = Curl_dyn_addn(buf, "\n", 1);
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `break`

```
      if(!rlen)
        break;

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `buf`

```
 */
int Curl_get_line(struct dynbuf *buf, FILE *input)
{
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `buffer`

```
  CURLcode result;
  char buffer[128];
  Curl_dyn_reset(buf);
```

[↑ Back to docs](curl_get_line_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```

#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS) || !defined(CURL_DISABLE_NETRC)
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `CURL_DISABLE_COOKIES`

```

#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS) || !defined(CURL_DISABLE_NETRC)
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `CURL_DISABLE_HSTS`

```
#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS) || !defined(CURL_DISABLE_NETRC)

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `CURL_DISABLE_NETRC`

```
#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS) || !defined(CURL_DISABLE_NETRC)

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `CURLcode`

```
{
  CURLcode result;
  char buffer[128];
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `Curl_dyn_addn`

```

      result = Curl_dyn_addn(buf, b, rlen);
      if(result)
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `Curl_dyn_reset`

```
  char buffer[128];
  Curl_dyn_reset(buf);
  while(1) {
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `Curl_get_line`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `char`

```
  CURLcode result;
  char buffer[128];
  Curl_dyn_reset(buf);
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `complete`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `curl_get_line`

```

#include "curl_get_line.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `curl_memory`

```
#include "curl_get_line.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_get_line_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_COOKIES) || !defined(CURL_DISABLE_ALTSVC) ||  \
  !defined(CURL_DISABLE_HSTS) || !defined(CURL_DISABLE_NETRC)
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `disabled`

```

#endif /* if not disabled */

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `dynbuf`

```
 */
int Curl_get_line(struct dynbuf *buf, FILE *input)
{
```

[↑ Back to docs](curl_get_line_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `else`

```

      else if(b[rlen-1] == '\n')
        /* end of the line */
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `end`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `endif`

```

#endif /* if not disabled */

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `error`

```
        /* too long line or out of memory */
        return 0; /* error */

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)


## F

### `FILE`

```
 */
int Curl_get_line(struct dynbuf *buf, FILE *input)
{
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `feof`

```

      else if(feof(input)) {
        /* append a newline */
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `fgets`

```
  while(1) {
    char *b = fgets(buffer, sizeof(buffer), input);

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)


## G

### `good`

```
        /* end of the line */
        return 1; /* all good */

```

[↑ Back to docs](curl_get_line_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `input`

```
 */
int Curl_get_line(struct dynbuf *buf, FILE *input)
{
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `int`

```
 */
int Curl_get_line(struct dynbuf *buf, FILE *input)
{
```

[↑ Back to docs](curl_get_line_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `line`

```

#include "curl_get_line.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `lines`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `long`

```
      if(result)
        /* too long line or out of memory */
        return 0; /* error */
```

[↑ Back to docs](curl_get_line_c_docs.md)


## M

### `makes`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `memory`

```
#include "curl_get_line.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)


## N

### `newline`

```
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
 */
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `newlines`

```
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
 */
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `not`

```

#endif /* if not disabled */

```

[↑ Back to docs](curl_get_line_c_docs.md)


## O

### `only`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `out`

```
      if(result)
        /* too long line or out of memory */
        return 0; /* error */
```

[↑ Back to docs](curl_get_line_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `result`

```
{
  CURLcode result;
  char buffer[128];
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `return`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `rlen`

```
    if(b) {
      size_t rlen = strlen(b);

```

[↑ Back to docs](curl_get_line_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `size_t`

```
    if(b) {
      size_t rlen = strlen(b);

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `sizeof`

```
  while(1) {
    char *b = fgets(buffer, sizeof(buffer), input);

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `strlen`

```
    if(b) {
      size_t rlen = strlen(b);

```

[↑ Back to docs](curl_get_line_c_docs.md)

### `struct`

```
 */
int Curl_get_line(struct dynbuf *buf, FILE *input)
{
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `sure`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `that`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `too`

```
      if(result)
        /* too long line or out of memory */
        return 0; /* error */
```

[↑ Back to docs](curl_get_line_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `while`

```
  Curl_dyn_reset(buf);
  while(1) {
    char *b = fgets(buffer, sizeof(buffer), input);
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `whole`

```
/*
 * Curl_get_line() makes sure to only return complete whole lines that end
 * newlines.
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_get_line_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_get_line_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_get_line_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
