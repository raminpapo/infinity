# Keywords Index: dynbuf.c

**Source:** `third_party/curl/lib/dynbuf.c`
**Total Keywords:** 213

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Append`

```
/*
 * Appends a buffer with length.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Appends`

```
/*
 * Appends a buffer with length.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `add`

```
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
 *...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `again`

```
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
 *...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `allc`

```
  s->leng = 0;
  s->allc = 0;
  s->toobig = toobig;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `allocating`

```
    if(a > s->toobig)
      /* no point in allocating a larger buffer than this is allowed to use */
      a = s->toobig;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `allocation`

```
/*
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `allocs`

```
  char *str;
  str = vaprintf(fmt, ap); /* this allocs a new string to append */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `allowed`

```
    if(a > s->toobig)
      /* no point in allocating a larger buffer than this is allowed to use */
      a = s->toobig;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `already`

```
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)

### `append`

```
/*
 * Store/append an chunk of memory to the dynbuf.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)


## B

### `BUILDING_LIBCURL`

```
#include "curl_printf.h"
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
```

[↑ Back to docs](dynbuf_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `buffer`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `bufr`

```
  DEBUGASSERT(toobig);
  s->bufr = NULL;
  s->leng = 0;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `byte`

```
  size_t a = s->allc;
  size_t fit = len + indx + 1; /* new string + old string + zero byte */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `bytes`

```
/*
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
```

[↑ Back to docs](dynbuf_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  if(trail > s->leng)
    return CURLE_BAD_FUNCTION_ARGUMENT;
  else if(trail == s->leng)
```

[↑ Back to docs](dynbuf_c_docs.md)

### `CURLE_OK`

```
  s->bufr[s->leng] = 0;
  return CURLE_OK;
}
```

[↑ Back to docs](dynbuf_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      Curl_dyn_free(s);
      return CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](dynbuf_c_docs.md)

### `CURLE_TOO_LARGE`

```
    Curl_dyn_free(s);
    return CURLE_TOO_LARGE;
  }
```

[↑ Back to docs](dynbuf_c_docs.md)

### `CURLcode`

```
 */
static CURLcode dyn_nappend(struct dynbuf *s,
                            const unsigned char *mem, size_t len)
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Clears`

```
/*
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_add`

```
 */
CURLcode Curl_dyn_addn(struct dynbuf *s, const void *mem, size_t len)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_addf`

```
 */
CURLcode Curl_dyn_addf(struct dynbuf *s, const char *fmt, ...)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_addn`

```
 */
CURLcode Curl_dyn_addn(struct dynbuf *s, const void *mem, size_t len)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_free`

```
 */
void Curl_dyn_free(struct dynbuf *s)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_init`

```
 */
void Curl_dyn_init(struct dynbuf *s, size_t toobig)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_len`

```
 */
size_t Curl_dyn_len(const struct dynbuf *s)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_ptr`

```
 */
char *Curl_dyn_ptr(const struct dynbuf *s)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_reset`

```
 */
void Curl_dyn_reset(struct dynbuf *s)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_setlen`

```
 */
CURLcode Curl_dyn_setlen(struct dynbuf *s, size_t set)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_tail`

```
 */
CURLcode Curl_dyn_tail(struct dynbuf *s, size_t trail)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_uptr`

```
 */
unsigned char *Curl_dyn_uptr(const struct dynbuf *s)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_vaddf`

```
 */
CURLcode Curl_dyn_vaddf(struct dynbuf *s, const char *fmt, va_list ap)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_dyn_vprintf`

```
  DEBUGASSERT(fmt);
  rc = Curl_dyn_vprintf(s, fmt, ap);

```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_safefree`

```
  DEBUGASSERT(s);
  Curl_safefree(s->bufr);
  s->leng = s->allc = 0;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Curl_saferealloc`

```
  if(a != s->allc) {
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `called`

```
/*
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `can`

```
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
 *...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `char`

```
static CURLcode dyn_nappend(struct dynbuf *s,
                            const unsigned char *mem, size_t len)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `chunk`

```
/*
 * Store/append an chunk of memory to the dynbuf.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `cleanup`

```
  }
  /* If we failed, we cleanup the whole buffer and return error */
  Curl_dyn_free(s);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `code`

```
 */
static CURLcode dyn_nappend(struct dynbuf *s,
                            const unsigned char *mem, size_t len)
```

[↑ Back to docs](dynbuf_c_docs.md)

### `const`

```
static CURLcode dyn_nappend(struct dynbuf *s,
                            const unsigned char *mem, size_t len)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `curl_memory`

```
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
#endif
```

[↑ Back to docs](dynbuf_c_docs.md)

### `curl_printf`

```
#include "dynbuf.h"
#include "curl_printf.h"
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](dynbuf_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "dynbuf.h"
```

[↑ Back to docs](dynbuf_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(s);
  DEBUGASSERT(toobig);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `DEBUGBUILD`

```
  s->toobig = toobig;
#ifdef DEBUGBUILD
  s->init = DYNINIT;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `DYNINIT`

```

#define DYNINIT 0xbee51da /* random pattern */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `data`

```
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
 *...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `define`

```

#define MIN_FIRST_ALLOC 32

```

[↑ Back to docs](dynbuf_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `detect`

```

  /* try to detect if there is rubbish in the struct */
  DEBUGASSERT(s->init == DYNINIT);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `does`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `dropped`

```
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `dyn_nappend`

```
 */
static CURLcode dyn_nappend(struct dynbuf *s,
                            const unsigned char *mem, size_t len)
```

[↑ Back to docs](dynbuf_c_docs.md)

### `dynbuf`

```
#include "curl_setup.h"
#include "dynbuf.h"
#include "curl_printf.h"
```

[↑ Back to docs](dynbuf_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `else`

```
  }
  else if(!a) {
    DEBUGASSERT(!indx);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `end`

```
#include "curl_memory.h"
#endif
#include "memdebug.h"
```

[↑ Back to docs](dynbuf_c_docs.md)

### `endif`

```
#include "curl_memory.h"
#endif
#include "memdebug.h"
```

[↑ Back to docs](dynbuf_c_docs.md)

### `error`

```
  }
  /* If we failed, we cleanup the whole buffer and return error */
  Curl_dyn_free(s);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)


## F

### `failed`

```
  }
  /* If we failed, we cleanup the whole buffer and return error */
  Curl_dyn_free(s);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `field`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `fields`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `first`

```
    DEBUGASSERT(!indx);
    /* first invoke */
    if(MIN_FIRST_ALLOC > s->toobig)
```

[↑ Back to docs](dynbuf_c_docs.md)

### `fit`

```
  size_t a = s->allc;
  size_t fit = len + indx + 1; /* new string + old string + zero byte */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `fmt`

```
 */
CURLcode Curl_dyn_vaddf(struct dynbuf *s, const char *fmt, va_list ap)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `free`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `freed`

```
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `from`

```
/*
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Init`

```
/*
 * Init a dynbuf struct.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `ifdef`

```
#include "curl_printf.h"
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
```

[↑ Back to docs](dynbuf_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "dynbuf.h"
```

[↑ Back to docs](dynbuf_c_docs.md)

### `indx`

```
{
  size_t indx = s->leng;
  size_t a = s->allc;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `init`

```
 */
void Curl_dyn_init(struct dynbuf *s, size_t toobig)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `int`

```
#include "dynbuf.h"
#include "curl_printf.h"
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](dynbuf_c_docs.md)

### `invoke`

```
    DEBUGASSERT(!indx);
    /* first invoke */
    if(MIN_FIRST_ALLOC > s->toobig)
```

[↑ Back to docs](dynbuf_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `keep`

```
/*
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `keeps`

```
/*
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
```

[↑ Back to docs](dynbuf_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `larger`

```
    if(a > s->toobig)
      /* no point in allocating a larger buffer than this is allowed to use */
      a = s->toobig;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `len`

```
  s->bufr = NULL;
  s->leng = 0;
  s->allc = 0;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `leng`

```
  s->bufr = NULL;
  s->leng = 0;
  s->allc = 0;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `length`

```
/*
 * Appends a buffer with length.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `logic`

```
  if(a != s->allc) {
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code...
```

[↑ Back to docs](dynbuf_c_docs.md)


## M

### `MERR_TOO_LARGE`

```
    return CURLE_OK;
  else if(rc == MERR_TOO_LARGE)
    return CURLE_TOO_LARGE;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `MIN_FIRST_ALLOC`

```

#define MIN_FIRST_ALLOC 32

```

[↑ Back to docs](dynbuf_c_docs.md)

### `make`

```
  if(a != s->allc) {
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)

### `mem`

```
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
#endif
```

[↑ Back to docs](dynbuf_c_docs.md)

### `memcpy`

```
  if(len)
    memcpy(&s->bufr[indx], mem, len);
  s->leng = indx + len;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `memdebug`

```
#endif
#include "memdebug.h"

```

[↑ Back to docs](dynbuf_c_docs.md)

### `memmove`

```
  else {
    memmove(&s->bufr[0], &s->bufr[s->leng - trail], trail);
    s->leng = trail;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `memory`

```
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
#endif
```

[↑ Back to docs](dynbuf_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)


## N

### `NULL`

```
  DEBUGASSERT(toobig);
  s->bufr = NULL;
  s->leng = 0;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `necessary`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `new`

```
  size_t a = s->allc;
  size_t fit = len + indx + 1; /* new string + old string + zero byte */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `not`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `null`

```
/*
 * Append a null-terminated string at the end.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `number`

```
/*
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
```

[↑ Back to docs](dynbuf_c_docs.md)


## O

### `old`

```
  size_t a = s->allc;
  size_t fit = len + indx + 1; /* new string + old string + zero byte */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `pattern`

```

#define DYNINIT 0xbee51da /* random pattern */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `point`

```
    if(a > s->toobig)
      /* no point in allocating a larger buffer than this is allowed to use */
      a = s->toobig;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `pointer`

```
/*
 * Returns a pointer to the buffer.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `printf`

```
#include "dynbuf.h"
#include "curl_printf.h"
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](dynbuf_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)


## R

### `Returns`

```
/*
 * Returns a pointer to the buffer.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `random`

```

#define DYNINIT 0xbee51da /* random pattern */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `realloc`

```
  if(a != s->allc) {
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `rest`

```
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `result`

```
  if(str) {
    CURLcode result = dyn_nappend(s, (unsigned char *)str, strlen(str));
    free(str);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `return`

```
    Curl_dyn_free(s);
    return CURLE_TOO_LARGE;
  }
```

[↑ Back to docs](dynbuf_c_docs.md)

### `reused`

```
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
 *...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `rubbish`

```

  /* try to detect if there is rubbish in the struct */
  DEBUGASSERT(s->init == DYNINIT);
```

[↑ Back to docs](dynbuf_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Set`

```
/*
 * Set a new (smaller) length.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Specify`

```
/*
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `Store`

```
/*
 * Store/append an chunk of memory to the dynbuf.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)

### `set`

```

#include "curl_setup.h"
#include "dynbuf.h"
```

[↑ Back to docs](dynbuf_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `size`

```
 */
void Curl_dyn_init(struct dynbuf *s, size_t toobig)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `size_t`

```
 */
void Curl_dyn_init(struct dynbuf *s, size_t toobig)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `smaller`

```
/*
 * Set a new (smaller) length.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `static`

```
 */
static CURLcode dyn_nappend(struct dynbuf *s,
                            const unsigned char *mem, size_t len)
```

[↑ Back to docs](dynbuf_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `string`

```
  size_t a = s->allc;
  size_t fit = len + indx + 1; /* new string + old string + zero byte */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `strlen`

```
  DEBUGASSERT(!s->leng || s->bufr);
  n = strlen(str);
  return dyn_nappend(s, (unsigned char *)str, n);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `struct`

```
/*
 * Init a dynbuf struct.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `style`

```
/*
 * Append a string vprintf()-style
 */
```

[↑ Back to docs](dynbuf_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `tail`

```
/*
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `terminated`

```
/*
 * Append a null-terminated string at the end.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `than`

```
    if(a > s->toobig)
      /* no point in allocating a larger buffer than this is allowed to use */
      a = s->toobig;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `that`

```
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code */
    void *p = rea...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `there`

```

  /* try to detect if there is rubbish in the struct */
  DEBUGASSERT(s->init == DYNINIT);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `thus`

```
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
 *...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `toobig`

```
 */
void Curl_dyn_init(struct dynbuf *s, size_t toobig)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `tool`

```
  if(a != s->allc) {
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `touch`

```
/*
 * free the buffer and re-init the necessary fields. It does not touch the
 * 'init' field and thus this buffer can be reused to add data to again.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `trail`

```
 */
CURLcode Curl_dyn_tail(struct dynbuf *s, size_t trail)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `try`

```

  /* try to detect if there is rubbish in the struct */
  DEBUGASSERT(s->init == DYNINIT);
```

[↑ Back to docs](dynbuf_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynbuf_c_docs.md)

### `unsigned`

```
static CURLcode dyn_nappend(struct dynbuf *s,
                            const unsigned char *mem, size_t len)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)

### `uses`

```
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code */
    void *p = rea...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `using`

```
  if(a != s->allc) {
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code...
```

[↑ Back to docs](dynbuf_c_docs.md)


## V

### `va_end`

```
  result = Curl_dyn_vaddf(s, fmt, ap);
  va_end(ap);
  return result;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `va_list`

```
 */
CURLcode Curl_dyn_vaddf(struct dynbuf *s, const char *fmt, va_list ap)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `va_start`

```
  DEBUGASSERT(!s->leng || s->bufr);
  va_start(ap, fmt);
  result = Curl_dyn_vaddf(s, fmt, ap);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `vaprintf`

```
  char *str;
  str = vaprintf(fmt, ap); /* this allocs a new string to append */

```

[↑ Back to docs](dynbuf_c_docs.md)

### `void`

```
 */
void Curl_dyn_init(struct dynbuf *s, size_t toobig)
{
```

[↑ Back to docs](dynbuf_c_docs.md)

### `vprintf`

```
/*
 * Append a string vprintf()-style
 */
```

[↑ Back to docs](dynbuf_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_c_docs.md)

### `was`

```
 * Clears the string, keeps the allocation. This can also be called on a
 * buffer that already was freed.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `well`

```
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code */
    void *p = rea...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `when`

```
    /* this logic is not using Curl_saferealloc() to make the tool not have to
       include that as well when it uses this code */
    void *p = rea...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_c_docs.md)

### `while`

```
  else {
    while(a < fit)
      a *= 2;
```

[↑ Back to docs](dynbuf_c_docs.md)

### `whole`

```
  }
  /* If we failed, we cleanup the whole buffer and return error */
  Curl_dyn_free(s);
```

[↑ Back to docs](dynbuf_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_c_docs.md)

### `will`

```
 * Specify the size of the tail to keep (number of bytes from the end of the
 * buffer). The rest will be dropped.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)

### `with`

```
/*
 * Appends a buffer with length.
 */
```

[↑ Back to docs](dynbuf_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_c_docs.md)


## Z

### `zero`

```
  size_t a = s->allc;
  size_t fit = len + indx + 1; /* new string + old string + zero byte */

```

[↑ Back to docs](dynbuf_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
