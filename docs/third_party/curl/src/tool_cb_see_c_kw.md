# Keywords Index: tool_cb_see.c

**Source:** `third_party/curl/src/tool_cb_see.c`
**Total Keywords:** 192

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `actually`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `allow`

```
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if off_t is 32bit. Should be very ra...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `amount`

```
      if(LSEEK_ERROR == lseek(per->infd, step, SEEK_CUR))
        /* could not seek forwards the desired amount */
        return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `around`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `beginning`

```
    if(LSEEK_ERROR == lseek(per->infd, 0, SEEK_SET))
      /* could not rewind to beginning */
      return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `both`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `CURLOPT_SEEKFUNCTION`

```
/*
** callback for CURLOPT_SEEKFUNCTION
**
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `CURL_OFF_T_C`

```
#define OUR_MAX_SEEK_L  2147483647L - 1L
#define OUR_MAX_SEEK_O  CURL_OFF_T_C(0x7FFFFFFF) - CURL_OFF_T_C(0x1)

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `CURL_SEEKFUNC_`

```
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
*/
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```
       libcurl know that it may try other means if it wants to. */
    return CURL_SEEKFUNC_CANTSEEK;

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `CURL_SEEKFUNC_FAIL`

```
      /* this code path does not support other types */
      return CURL_SEEKFUNC_FAIL;

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `CURL_SEEKFUNC_OK`

```
    }
    return CURL_SEEKFUNC_OK;
  }
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `callback`

```
/*
** callback for CURLOPT_SEEKFUNCTION
**
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `care`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `check`

```

  /* The offset check following here is only interesting if curl_off_t is
     larger than off_t and we are not using the WIN32 large file support
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `code`

```
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
*/
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `codes`

```
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
*/
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `correctly`

```
     larger than off_t and we are not using the WIN32 large file support
     macros that provide the support to do 64bit seeks correctly */

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `could`

```
    if(LSEEK_ERROR == lseek(per->infd, 0, SEEK_SET))
      /* could not rewind to beginning */
      return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `curl_off_t`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_cb_see_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `data`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `defined`

```

#if(SIZEOF_CURL_OFF_T > SIZEOF_OFF_T) && !defined(USE_WIN32_LARGE_FILES)

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `desired`

```
      if(LSEEK_ERROR == lseek(per->infd, step, SEEK_CUR))
        /* could not seek forwards the desired amount */
        return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `different`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `does`

```
    if(whence != SEEK_SET)
      /* this code path does not support other types */
      return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## E

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `endif`

```
  }
#endif

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `enough`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `errno`

```
  if(LSEEK_ERROR == lseek(per->infd, offset, whence))
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `even`

```
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if off_t is 32bit. Should be very ra...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## F

### `failed`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `following`

```

  /* The offset check following here is only interesting if curl_off_t is
     larger than off_t and we are not using the WIN32 large file support
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `for`

```
/*
** callback for CURLOPT_SEEKFUNCTION
**
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `forwards`

```
      if(LSEEK_ERROR == lseek(per->infd, step, SEEK_CUR))
        /* could not seek forwards the desired amount */
        return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## H

### `has`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `here`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `infd`

```

    if(LSEEK_ERROR == lseek(per->infd, 0, SEEK_SET))
      /* could not rewind to beginning */
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `interesting`

```

  /* The offset check following here is only interesting if curl_off_t is
     larger than off_t and we are not using the WIN32 large file support
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## J

### `just`

```
  if(LSEEK_ERROR == lseek(per->infd, offset, whence))
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `know`

```
       enough and we do not actually care that much why we failed. We will let
       libcurl know that it may try other means if it wants to. */
    ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `LSEEK_ERROR`

```

    if(LSEEK_ERROR == lseek(per->infd, 0, SEEK_SET))
      /* could not rewind to beginning */
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `large`

```
  /* The offset check following here is only interesting if curl_off_t is
     larger than off_t and we are not using the WIN32 large file support
   ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `larger`

```
  /* The offset check following here is only interesting if curl_off_t is
     larger than off_t and we are not using the WIN32 large file support
   ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `left`

```
       is really valid on weirdo-systems. */
    curl_off_t left = offset;

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `let`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `libcurl`

```
       enough and we do not actually care that much why we failed. We will let
       libcurl know that it may try other means if it wants to. */
    ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `long`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `lseek`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## M

### `Maximum`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `macros`

```
     larger than off_t and we are not using the WIN32 large file support
     macros that provide the support to do 64bit seeks correctly */

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `means`

```
       enough and we do not actually care that much why we failed. We will let
       libcurl know that it may try other means if it wants to. */
    ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `much`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## N

### `Notice`

```
**
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `not`

```
**
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## O

### `OUR_MAX_SEEK_L`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `OUR_MAX_SEEK_O`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `off_t`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `offset`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `only`

```
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
*/
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `other`

```
    if(whence != SEEK_SET)
      /* this code path does not support other types */
      return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `path`

```
    if(whence != SEEK_SET)
      /* this code path does not support other types */
      return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `per_transfer`

```
{
  struct per_transfer *per = userdata;

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `portable`

```
  if(LSEEK_ERROR == lseek(per->infd, offset, whence))
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `precaution`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `problems`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `provide`

```
     larger than off_t and we are not using the WIN32 large file support
     macros that provide the support to do 64bit seeks correctly */

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## R

### `rare`

```
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if off_t is 32bit. Should be very ra...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `really`

```
       to allow seeking >32bit even if off_t is 32bit. Should be very rare and
       is really valid on weirdo-systems. */
    curl_off_t left = offs...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `reason`

```
  if(LSEEK_ERROR == lseek(per->infd, offset, whence))
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `represent`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `resulting`

```
**
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `return`

```
**
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `rewind`

```
    if(LSEEK_ERROR == lseek(per->infd, 0, SEEK_SET))
      /* could not rewind to beginning */
      return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## S

### `SEEK_CUR`

```
      long step = (left > OUR_MAX_SEEK_O) ? OUR_MAX_SEEK_L : (long)left;
      if(LSEEK_ERROR == lseek(per->infd, step, SEEK_CUR))
        /* could no...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `SEEK_SET`

```

    if(whence != SEEK_SET)
      /* this code path does not support other types */
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `SIZEOF_CURL_OFF_T`

```

#if(SIZEOF_CURL_OFF_T > SIZEOF_OFF_T) && !defined(USE_WIN32_LARGE_FILES)

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `SIZEOF_OFF_T`

```

#if(SIZEOF_CURL_OFF_T > SIZEOF_OFF_T) && !defined(USE_WIN32_LARGE_FILES)

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `Should`

```
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if off_t is 32bit. Should be very ra...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `Some`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `same`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `seek`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `seeking`

```
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if off_t is 32bit. Should be very ra...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `seeks`

```
     larger than off_t and we are not using the WIN32 large file support
     macros that provide the support to do 64bit seeks correctly */

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `shall`

```
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
*/
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `sizes`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `step`

```
    while(left) {
      long step = (left > OUR_MAX_SEEK_O) ? OUR_MAX_SEEK_L : (long)left;
      if(LSEEK_ERROR == lseek(per->infd, step, SEEK_CUR))
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `struct`

```
{
  struct per_transfer *per = userdata;

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `support`

```
  /* The offset check following here is only interesting if curl_off_t is
     larger than off_t and we are not using the WIN32 large file support
   ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `supposed`

```
**
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `systems`

```
       to allow seeking >32bit even if off_t is 32bit. Should be very rare and
       is really valid on weirdo-systems. */
    curl_off_t left = offs...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `than`

```
  /* The offset check following here is only interesting if curl_off_t is
     larger than off_t and we are not using the WIN32 large file support
   ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `that`

```
**
** Notice that this is not supposed to return the resulting offset. This
** shall only return CURL_SEEKFUNC_* return codes.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `tool_cb_see`

```
#include "tool_operate.h"
#include "tool_cb_see.h"

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `tool_operate`

```
#include "tool_cfgable.h"
#include "tool_operate.h"
#include "tool_cb_see.h"
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `tool_seek_cb`

```

int tool_seek_cb(void *userdata, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `try`

```
       enough and we do not actually care that much why we failed. We will let
       libcurl know that it may try other means if it wants to. */
    ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `type`

```

/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `types`

```
    if(whence != SEEK_SET)
      /* this code path does not support other types */
      return CURL_SEEKFUNC_FAIL;
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## U

### `USE_WIN32_LARGE_FILES`

```

#if(SIZEOF_CURL_OFF_T > SIZEOF_OFF_T) && !defined(USE_WIN32_LARGE_FILES)

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `used`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `userdata`

```

int tool_seek_cb(void *userdata, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `using`

```
   both represent the same value. Maximum offset used here when we lseek
   using a 'long' data type offset */

```

[↑ Back to docs](tool_cb_see_c_docs.md)


## V

### `valid`

```
       to allow seeking >32bit even if off_t is 32bit. Should be very rare and
       is really valid on weirdo-systems. */
    curl_off_t left = offs...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `value`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `very`

```
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if off_t is 32bit. Should be very ra...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `void`

```

int tool_seek_cb(void *userdata, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `WIN32`

```

#if(SIZEOF_CURL_OFF_T > SIZEOF_OFF_T) && !defined(USE_WIN32_LARGE_FILES)

```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `wants`

```
       enough and we do not actually care that much why we failed. We will let
       libcurl know that it may try other means if it wants to. */
    ...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `weirdo`

```
       to allow seeking >32bit even if off_t is 32bit. Should be very rare and
       is really valid on weirdo-systems. */
    curl_off_t left = offs...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `when`

```
/* OUR_MAX_SEEK_L has 'long' data type, OUR_MAX_SEEK_O has 'curl_off_t,
   both represent the same value. Maximum offset used here when we lseek
   us...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `whence`

```

int tool_seek_cb(void *userdata, curl_off_t offset, int whence)
{
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `while`

```

    while(left) {
      long step = (left > OUR_MAX_SEEK_O) ? OUR_MAX_SEEK_L : (long)left;
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `why`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `will`

```
    /* could not rewind, the reason is in errno but errno is just not portable
       enough and we do not actually care that much why we failed. We w...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `with`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `work`

```
  if(offset > OUR_MAX_SEEK_O) {
    /* Some precaution code to work around problems with different data sizes
       to allow seeking >32bit even if o...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_see_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_see_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
