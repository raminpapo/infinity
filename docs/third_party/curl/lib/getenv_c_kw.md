# Keywords Index: getenv.c

**Source:** `third_party/curl/lib/getenv.c`
**Total Keywords:** 131

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getenv_c_docs.md)

### `API`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)

### `again`

```

    /* else rc is bytes needed, try again */
  }
```

[↑ Back to docs](getenv_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `always`

```
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always visible to the latter....
```

[↑ Back to docs](getenv_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getenv_c_docs.md)

### `buf`

```
     variable since some changes are not always visible to the latter. #4774 */
  char *buf = NULL;
  char *tmp;
```

[↑ Back to docs](getenv_c_docs.md)

### `bufsize`

```
  char *tmp;
  DWORD bufsize;
  DWORD rc = 1;
```

[↑ Back to docs](getenv_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `bytes`

```

    /* if rc < bufsize then rc is bytes written not including null */
    if(rc < bufsize)
```

[↑ Back to docs](getenv_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `CURL_WINDOWS_APP`

```
{
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP) || \
  defined(__ORBIS__) || defined(__PROSPERO__) /* PlayStation 4 and 5 */
```

[↑ Back to docs](getenv_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `changes`

```
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always visible to the latter....
```

[↑ Back to docs](getenv_c_docs.md)

### `char`

```

static char *GetEnv(const char *variable)
{
```

[↑ Back to docs](getenv_c_docs.md)

### `const`

```

static char *GetEnv(const char *variable)
{
```

[↑ Back to docs](getenv_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getenv_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `curl_getenv`

```

char *curl_getenv(const char *v)
{
```

[↑ Back to docs](getenv_c_docs.md)

### `curl_memory`

```
#include <curl/curl.h>
#include "curl_memory.h"

```

[↑ Back to docs](getenv_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](getenv_c_docs.md)


## D

### `DWORD`

```
  char *tmp;
  DWORD bufsize;
  DWORD rc = 1;
```

[↑ Back to docs](getenv_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `defined`

```
{
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP) || \
  defined(__ORBIS__) || defined(__PROSPERO__) /* PlayStation 4 and 5 */
```

[↑ Back to docs](getenv_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `distinction`

```
    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
...
```

[↑ Back to docs](getenv_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getenv_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `does`

```
    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
...
```

[↑ Back to docs](getenv_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `elif`

```
  return NULL;
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
```

[↑ Back to docs](getenv_c_docs.md)

### `else`

```

    /* else rc is bytes needed, try again */
  }
```

[↑ Back to docs](getenv_c_docs.md)

### `empty`

```

    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
```

[↑ Back to docs](getenv_c_docs.md)

### `endif`

```
  return (env && env[0])?strdup(env):NULL;
#endif
}
```

[↑ Back to docs](getenv_c_docs.md)

### `env`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)

### `environment`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getenv_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `for`

```

  for(;;) {
    tmp = realloc(buf, rc);
```

[↑ Back to docs](getenv_c_docs.md)

### `found`

```

    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
```

[↑ Back to docs](getenv_c_docs.md)

### `free`

```
    if(!tmp) {
      free(buf);
      return NULL;
```

[↑ Back to docs](getenv_c_docs.md)

### `from`

```
  DWORD rc = 1;
  const DWORD max = 32768; /* max env var size from MSCRT source */

```

[↑ Back to docs](getenv_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](getenv_c_docs.md)


## G

### `GetEnv`

```

static char *GetEnv(const char *variable)
{
```

[↑ Back to docs](getenv_c_docs.md)

### `GetEnvironmentVariableA`

```
       Since getenv does not make that distinction we ignore it as well. */
    rc = GetEnvironmentVariableA(variable, buf, bufsize);
    if(!rc || rc...
```

[↑ Back to docs](getenv_c_docs.md)

### `get`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)

### `getenv`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getenv_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `ignore`

```
    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
...
```

[↑ Back to docs](getenv_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](getenv_c_docs.md)

### `including`

```

    /* if rc < bufsize then rc is bytes written not including null */
    if(rc < bufsize)
```

[↑ Back to docs](getenv_c_docs.md)

### `instead`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getenv_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `latter`

```
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always visible to the latter....
```

[↑ Back to docs](getenv_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)


## M

### `MSCRT`

```
  DWORD rc = 1;
  const DWORD max = 32768; /* max env var size from MSCRT source */

```

[↑ Back to docs](getenv_c_docs.md)

### `make`

```
    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
...
```

[↑ Back to docs](getenv_c_docs.md)

### `max`

```
  DWORD rc = 1;
  const DWORD max = 32768; /* max env var size from MSCRT source */

```

[↑ Back to docs](getenv_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)

### `memdebug`

```

#include "memdebug.h"

```

[↑ Back to docs](getenv_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)


## N

### `NULL`

```
  (void)variable;
  return NULL;
#elif defined(_WIN32)
```

[↑ Back to docs](getenv_c_docs.md)

### `needed`

```

    /* else rc is bytes needed, try again */
  }
```

[↑ Back to docs](getenv_c_docs.md)

### `not`

```
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always visible to the latter....
```

[↑ Back to docs](getenv_c_docs.md)

### `null`

```

    /* if rc < bufsize then rc is bytes written not including null */
    if(rc < bufsize)
```

[↑ Back to docs](getenv_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)


## P

### `PlayStation`

```
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP) || \
  defined(__ORBIS__) || defined(__PROSPERO__) /* PlayStation 4 and 5 */
  (void)variable;
```

[↑ Back to docs](getenv_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](getenv_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getenv_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getenv_c_docs.md)

### `possible`

```

    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
```

[↑ Back to docs](getenv_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)


## R

### `realloc`

```
  for(;;) {
    tmp = realloc(buf, rc);
    if(!tmp) {
```

[↑ Back to docs](getenv_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `return`

```
  (void)variable;
  return NULL;
#elif defined(_WIN32)
```

[↑ Back to docs](getenv_c_docs.md)

### `runtime`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `Since`

```
    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
...
```

[↑ Back to docs](getenv_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getenv_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `since`

```
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always visible to the latter....
```

[↑ Back to docs](getenv_c_docs.md)

### `size`

```
  char *tmp;
  DWORD bufsize;
  DWORD rc = 1;
```

[↑ Back to docs](getenv_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `some`

```
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always visible to the latter....
```

[↑ Back to docs](getenv_c_docs.md)

### `source`

```
  DWORD rc = 1;
  const DWORD max = 32768; /* max env var size from MSCRT source */

```

[↑ Back to docs](getenv_c_docs.md)

### `static`

```

static char *GetEnv(const char *variable)
{
```

[↑ Back to docs](getenv_c_docs.md)

### `strdup`

```
  char *env = getenv(variable);
  return (env && env[0])?strdup(env):NULL;
#endif
```

[↑ Back to docs](getenv_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `that`

```
    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
...
```

[↑ Back to docs](getenv_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `then`

```

    /* if rc < bufsize then rc is bytes written not including null */
    if(rc < bufsize)
```

[↑ Back to docs](getenv_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)

### `tmp`

```
  char *buf = NULL;
  char *tmp;
  DWORD bufsize;
```

[↑ Back to docs](getenv_c_docs.md)

### `try`

```

    /* else rc is bytes needed, try again */
  }
```

[↑ Back to docs](getenv_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](getenv_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)

### `uses`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)


## V

### `var`

```

static char *GetEnv(const char *variable)
{
```

[↑ Back to docs](getenv_c_docs.md)

### `variable`

```

static char *GetEnv(const char *variable)
{
```

[↑ Back to docs](getenv_c_docs.md)

### `visible`

```
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always visible to the latter....
```

[↑ Back to docs](getenv_c_docs.md)

### `void`

```
  defined(__ORBIS__) || defined(__PROSPERO__) /* PlayStation 4 and 5 */
  (void)variable;
  return NULL;
```

[↑ Back to docs](getenv_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getenv_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getenv_c_docs.md)

### `Windows`

```
#elif defined(_WIN32)
  /* This uses Windows API instead of C runtime getenv() to get the environment
     variable since some changes are not always ...
```

[↑ Back to docs](getenv_c_docs.md)

### `was`

```

    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
```

[↑ Back to docs](getenv_c_docs.md)

### `well`

```
    /* it is possible for rc to be 0 if the variable was found but empty.
       Since getenv does not make that distinction we ignore it as well. */
...
```

[↑ Back to docs](getenv_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getenv_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getenv_c_docs.md)

### `written`

```

    /* if rc < bufsize then rc is bytes written not including null */
    if(rc < bufsize)
```

[↑ Back to docs](getenv_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getenv_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getenv_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
