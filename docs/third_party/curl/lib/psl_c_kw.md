# Keywords Index: psl.c

**Source:** `third_party/curl/lib/psl.c`
**Total Keywords:** 141

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](psl_c_docs.md)

### `already`

```

      /* Only get the built-in PSL if we do not already have the "latest". */
      if(!psl && !pslcache->dynamic)
```

[↑ Back to docs](psl_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)

### `another`

```

    /* Recheck in case another thread did the job. */
    now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `avoids`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](psl_c_docs.md)

### `bool`

```
    if(!pslcache->psl || pslcache->expires <= now) {
      bool dynamic = FALSE;
      time_t expires = TIME_T_MAX;
```

[↑ Back to docs](psl_c_docs.md)

### `built`

```

      /* Only get the built-in PSL if we do not already have the "latest". */
      if(!psl && !pslcache->dynamic)
```

[↑ Back to docs](psl_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `CURL_LOCK_ACCESS_SHARED`

```

  Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SHARED);
  now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
    /* Update cache: this needs an exclusive lock. */
    Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](psl_c_docs.md)

### `CURL_LOCK_DATA_PSL`

```

  Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SHARED);
  now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `Curl_easy`

```

const psl_ctx_t *Curl_psl_use(struct Curl_easy *easy)
{
```

[↑ Back to docs](psl_c_docs.md)

### `Curl_now`

```
{
  struct curltime now = Curl_now();

```

[↑ Back to docs](psl_c_docs.md)

### `Curl_psl_destroy`

```

void Curl_psl_destroy(struct PslCache *pslcache)
{
```

[↑ Back to docs](psl_c_docs.md)

### `Curl_psl_release`

```

void Curl_psl_release(struct Curl_easy *easy)
{
```

[↑ Back to docs](psl_c_docs.md)

### `Curl_psl_use`

```

const psl_ctx_t *Curl_psl_use(struct Curl_easy *easy)
{
```

[↑ Back to docs](psl_c_docs.md)

### `Curl_share_lock`

```

  Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SHARED);
  now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `Curl_share_unlock`

```
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy, CURL_LOCK_DATA_PSL);

```

[↑ Back to docs](psl_c_docs.md)

### `cache`

```

void Curl_psl_destroy(struct PslCache *pslcache)
{
```

[↑ Back to docs](psl_c_docs.md)

### `care`

```
      dynamic = psl != NULL;
      /* Take care of possible time computation overflow. */
      expires = now < TIME_T_MAX - PSL_TTL? now + PSL_TTL: T...
```

[↑ Back to docs](psl_c_docs.md)

### `case`

```

    /* Recheck in case another thread did the job. */
    now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `chance`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)

### `computation`

```
      dynamic = psl != NULL;
      /* Take care of possible time computation overflow. */
      expires = now < TIME_T_MAX - PSL_TTL? now + PSL_TTL: T...
```

[↑ Back to docs](psl_c_docs.md)

### `const`

```

const psl_ctx_t *Curl_psl_use(struct Curl_easy *easy)
{
```

[↑ Back to docs](psl_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](psl_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](psl_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](psl_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](psl_c_docs.md)

### `curltime`

```
{
  struct curltime now = Curl_now();

```

[↑ Back to docs](psl_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `deadlock`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)

### `defined`

```

#if defined(PSL_VERSION_NUMBER) && PSL_VERSION_NUMBER >= 0x001000
      psl = psl_latest(NULL);
```

[↑ Back to docs](psl_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `did`

```

    /* Recheck in case another thread did the job. */
    now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](psl_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `dynamic`

```
  if(pslcache->psl) {
    if(pslcache->dynamic)
      psl_free((psl_ctx_t *) pslcache->psl);
```

[↑ Back to docs](psl_c_docs.md)


## E

### `easy`

```

const psl_ctx_t *Curl_psl_use(struct Curl_easy *easy)
{
```

[↑ Back to docs](psl_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `endif`

```
      if(!psl && !pslcache->dynamic)
#endif

```

[↑ Back to docs](psl_c_docs.md)

### `exclusive`

```

    /* Update cache: this needs an exclusive lock. */
    Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SINGLE);
```

[↑ Back to docs](psl_c_docs.md)

### `expires`

```
  now = now_seconds();
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
```

[↑ Back to docs](psl_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](psl_c_docs.md)


## F

### `FALSE`

```
    pslcache->psl = NULL;
    pslcache->dynamic = FALSE;
  }
```

[↑ Back to docs](psl_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](psl_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](psl_c_docs.md)


## G

### `get`

```

      /* Only get the built-in PSL if we do not already have the "latest". */
      if(!psl && !pslcache->dynamic)
```

[↑ Back to docs](psl_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](psl_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](psl_c_docs.md)

### `ifdef`

```

#ifdef USE_LIBPSL

```

[↑ Back to docs](psl_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](psl_c_docs.md)


## J

### `job`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](psl_c_docs.md)


## L

### `Let`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](psl_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](psl_c_docs.md)

### `latest`

```
#if defined(PSL_VERSION_NUMBER) && PSL_VERSION_NUMBER >= 0x001000
      psl = psl_latest(NULL);
      dynamic = psl != NULL;
```

[↑ Back to docs](psl_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `lock`

```

  Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SHARED);
  now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](psl_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)


## N

### `NULL`

```
      psl_free((psl_ctx_t *) pslcache->psl);
    pslcache->psl = NULL;
    pslcache->dynamic = FALSE;
```

[↑ Back to docs](psl_c_docs.md)

### `needs`

```

    /* Update cache: this needs an exclusive lock. */
    Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SINGLE);
```

[↑ Back to docs](psl_c_docs.md)

### `not`

```

    /* Recheck in case another thread did the job. */
    now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `now`

```

static time_t now_seconds(void)
{
```

[↑ Back to docs](psl_c_docs.md)

### `now_seconds`

```

static time_t now_seconds(void)
{
```

[↑ Back to docs](psl_c_docs.md)


## O

### `Only`

```

      /* Only get the built-in PSL if we do not already have the "latest". */
      if(!psl && !pslcache->dynamic)
```

[↑ Back to docs](psl_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](psl_c_docs.md)

### `other`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)

### `overflow`

```
      dynamic = psl != NULL;
      /* Take care of possible time computation overflow. */
      expires = now < TIME_T_MAX - PSL_TTL? now + PSL_TTL: T...
```

[↑ Back to docs](psl_c_docs.md)


## P

### `PSL`

```

#ifdef USE_LIBPSL

```

[↑ Back to docs](psl_c_docs.md)

### `PSL_TTL`

```
      /* Take care of possible time computation overflow. */
      expires = now < TIME_T_MAX - PSL_TTL? now + PSL_TTL: TIME_T_MAX;

```

[↑ Back to docs](psl_c_docs.md)

### `PSL_VERSION_NUMBER`

```

#if defined(PSL_VERSION_NUMBER) && PSL_VERSION_NUMBER >= 0x001000
      psl = psl_latest(NULL);
```

[↑ Back to docs](psl_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](psl_c_docs.md)

### `PslCache`

```

void Curl_psl_destroy(struct PslCache *pslcache)
{
```

[↑ Back to docs](psl_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](psl_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](psl_c_docs.md)

### `possible`

```
      dynamic = psl != NULL;
      /* Take care of possible time computation overflow. */
      expires = now < TIME_T_MAX - PSL_TTL? now + PSL_TTL: T...
```

[↑ Back to docs](psl_c_docs.md)

### `psl`

```

#include "psl.h"
#include "share.h"
```

[↑ Back to docs](psl_c_docs.md)

### `psl_builtin`

```

        psl = psl_builtin();

```

[↑ Back to docs](psl_c_docs.md)

### `psl_ctx_t`

```
    if(pslcache->dynamic)
      psl_free((psl_ctx_t *) pslcache->psl);
    pslcache->psl = NULL;
```

[↑ Back to docs](psl_c_docs.md)

### `psl_free`

```
    if(pslcache->dynamic)
      psl_free((psl_ctx_t *) pslcache->psl);
    pslcache->psl = NULL;
```

[↑ Back to docs](psl_c_docs.md)

### `psl_latest`

```
#if defined(PSL_VERSION_NUMBER) && PSL_VERSION_NUMBER >= 0x001000
      psl = psl_latest(NULL);
      dynamic = psl != NULL;
```

[↑ Back to docs](psl_c_docs.md)

### `pslcache`

```

void Curl_psl_destroy(struct PslCache *pslcache)
{
```

[↑ Back to docs](psl_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)


## R

### `Recheck`

```

    /* Recheck in case another thread did the job. */
    now = now_seconds();
```

[↑ Back to docs](psl_c_docs.md)

### `Release`

```
    }
    Curl_share_unlock(easy, CURL_LOCK_DATA_PSL);  /* Release exclusive lock. */
    Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_S...
```

[↑ Back to docs](psl_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `return`

```

  return now.tv_sec;
}
```

[↑ Back to docs](psl_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](psl_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](psl_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)

### `share`

```
#include "psl.h"
#include "share.h"

```

[↑ Back to docs](psl_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `static`

```

static time_t now_seconds(void)
{
```

[↑ Back to docs](psl_c_docs.md)

### `struct`

```

void Curl_psl_destroy(struct PslCache *pslcache)
{
```

[↑ Back to docs](psl_c_docs.md)


## T

### `TIME_T_MAX`

```
      bool dynamic = FALSE;
      time_t expires = TIME_T_MAX;

```

[↑ Back to docs](psl_c_docs.md)

### `Take`

```
      dynamic = psl != NULL;
      /* Take care of possible time computation overflow. */
      expires = now < TIME_T_MAX - PSL_TTL? now + PSL_TTL: T...
```

[↑ Back to docs](psl_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)

### `thread`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)

### `threads`

```
  if(!pslcache->psl || pslcache->expires <= now) {
    /* Let a chance to other threads to do the job: avoids deadlock. */
    Curl_share_unlock(easy,...
```

[↑ Back to docs](psl_c_docs.md)

### `time`

```

static time_t now_seconds(void)
{
```

[↑ Back to docs](psl_c_docs.md)

### `time_t`

```

static time_t now_seconds(void)
{
```

[↑ Back to docs](psl_c_docs.md)

### `tv_sec`

```

  return now.tv_sec;
}
```

[↑ Back to docs](psl_c_docs.md)


## U

### `USE_LIBPSL`

```

#ifdef USE_LIBPSL

```

[↑ Back to docs](psl_c_docs.md)

### `Update`

```

    /* Update cache: this needs an exclusive lock. */
    Curl_share_lock(easy, CURL_LOCK_DATA_PSL, CURL_LOCK_ACCESS_SINGLE);
```

[↑ Back to docs](psl_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](psl_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)


## V

### `void`

```

void Curl_psl_destroy(struct PslCache *pslcache)
{
```

[↑ Back to docs](psl_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](psl_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](psl_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](psl_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](psl_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](psl_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](psl_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
