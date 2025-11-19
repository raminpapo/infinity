# Keywords Index: share.c

**Source:** `third_party/curl/lib/share.c`
**Total Keywords:** 190

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_c_docs.md)

### `accesstype`

```
Curl_share_lock(struct Curl_easy *data, curl_lock_data type,
                curl_lock_access accesstype)
{
```

[↑ Back to docs](share_c_docs.md)

### `allow`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)

### `already`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_c_docs.md)

### `break`

```
    case CURL_LOCK_DATA_DNS:
      break;

```

[↑ Back to docs](share_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHE_BAD_OPTION`

```
    default:
      res = CURLSHE_BAD_OPTION;
    }
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHE_INVALID`

```
  if(!GOOD_SHARE_HANDLE(share))
    return CURLSHE_INVALID;

```

[↑ Back to docs](share_c_docs.md)

### `CURLSHE_IN_USE`

```
       using this share */
    return CURLSHE_IN_USE;

```

[↑ Back to docs](share_c_docs.md)

### `CURLSHE_NOMEM`

```
        if(!share->cookies)
          res = CURLSHE_NOMEM;
      }
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHE_NOT_BUILT_IN`

```
#else   /* CURL_DISABLE_HTTP */
      res = CURLSHE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHE_OK`

```
  void *ptr;
  CURLSHcode res = CURLSHE_OK;

```

[↑ Back to docs](share_c_docs.md)

### `CURLSHOPT_LOCKFUNC`

```

  case CURLSHOPT_LOCKFUNC:
    lockfunc = va_arg(param, curl_lock_function);
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHOPT_SHARE`

```
  switch(option) {
  case CURLSHOPT_SHARE:
    /* this is a type this share will share */
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHOPT_UNLOCKFUNC`

```

  case CURLSHOPT_UNLOCKFUNC:
    unlockfunc = va_arg(param, curl_unlock_function);
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHOPT_UNSHARE`

```

  case CURLSHOPT_UNSHARE:
    /* this is a type this share will no longer share */
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHOPT_USERDATA`

```

  case CURLSHOPT_USERDATA:
    ptr = va_arg(param, void *);
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHcode`

```
#undef curl_share_setopt
CURLSHcode
curl_share_setopt(struct Curl_share *share, CURLSHoption option, ...)
```

[↑ Back to docs](share_c_docs.md)

### `CURLSHoption`

```
CURLSHcode
curl_share_setopt(struct Curl_share *share, CURLSHoption option, ...)
{
```

[↑ Back to docs](share_c_docs.md)

### `CURL_DISABLE_COOKIES`

```
    case CURL_LOCK_DATA_COOKIE:
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
      if(!share->cookies) {
```

[↑ Back to docs](share_c_docs.md)

### `CURL_DISABLE_HSTS`

```
    case CURL_LOCK_DATA_HSTS:
#ifndef CURL_DISABLE_HSTS
      if(!share->hsts) {
```

[↑ Back to docs](share_c_docs.md)

### `CURL_DISABLE_HTTP`

```
    case CURL_LOCK_DATA_COOKIE:
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
      if(!share->cookies) {
```

[↑ Back to docs](share_c_docs.md)

### `CURL_GOOD_SHARE`

```
  if(share) {
    share->magic = CURL_GOOD_SHARE;
    share->specifier |= (1<<CURL_LOCK_DATA_SHARE);
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
  if(share->lockfunc)
    share->lockfunc(NULL, CURL_LOCK_DATA_SHARE, CURL_LOCK_ACCESS_SINGLE,
                    share->clientdata);
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_DATA_CONNECT`

```

    case CURL_LOCK_DATA_CONNECT:
      if(Curl_conncache_init(&share->conn_cache, NULL, 103))
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_DATA_COOKIE`

```

    case CURL_LOCK_DATA_COOKIE:
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_DATA_DNS`

```
    switch(type) {
    case CURL_LOCK_DATA_DNS:
      break;
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_DATA_HSTS`

```

    case CURL_LOCK_DATA_HSTS:
#ifndef CURL_DISABLE_HSTS
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_DATA_PSL`

```

    case CURL_LOCK_DATA_PSL:
#ifndef USE_LIBPSL
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_DATA_SHARE`

```
    share->magic = CURL_GOOD_SHARE;
    share->specifier |= (1<<CURL_LOCK_DATA_SHARE);
    Curl_init_dnscache(&share->hostcache, 23);
```

[↑ Back to docs](share_c_docs.md)

### `CURL_LOCK_DATA_SSL_SESSION`

```

    case CURL_LOCK_DATA_SSL_SESSION:
#ifdef USE_SSL
```

[↑ Back to docs](share_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_c_docs.md)

### `Curl_conncache_close_all_connections`

```

  Curl_conncache_close_all_connections(&share->conn_cache);
  Curl_conncache_destroy(&share->conn_cache);
```

[↑ Back to docs](share_c_docs.md)

### `Curl_conncache_destroy`

```
  Curl_conncache_close_all_connections(&share->conn_cache);
  Curl_conncache_destroy(&share->conn_cache);
  Curl_hash_destroy(&share->hostcache);
```

[↑ Back to docs](share_c_docs.md)

### `Curl_conncache_init`

```
    case CURL_LOCK_DATA_CONNECT:
      if(Curl_conncache_init(&share->conn_cache, NULL, 103))
        res = CURLSHE_NOMEM;
```

[↑ Back to docs](share_c_docs.md)

### `Curl_cookie_cleanup`

```
      if(share->cookies) {
        Curl_cookie_cleanup(share->cookies);
        share->cookies = NULL;
```

[↑ Back to docs](share_c_docs.md)

### `Curl_cookie_init`

```
      if(!share->cookies) {
        share->cookies = Curl_cookie_init(NULL, NULL, NULL, TRUE);
        if(!share->cookies)
```

[↑ Back to docs](share_c_docs.md)

### `Curl_easy`

```
CURLSHcode
Curl_share_lock(struct Curl_easy *data, curl_lock_data type,
                curl_lock_access accesstype)
```

[↑ Back to docs](share_c_docs.md)

### `Curl_hash_destroy`

```
  Curl_conncache_destroy(&share->conn_cache);
  Curl_hash_destroy(&share->hostcache);

```

[↑ Back to docs](share_c_docs.md)

### `Curl_hsts_cleanup`

```
      if(share->hsts) {
        Curl_hsts_cleanup(&share->hsts);
      }
```

[↑ Back to docs](share_c_docs.md)

### `Curl_hsts_init`

```
      if(!share->hsts) {
        share->hsts = Curl_hsts_init();
        if(!share->hsts)
```

[↑ Back to docs](share_c_docs.md)

### `Curl_init_dnscache`

```
    share->specifier |= (1<<CURL_LOCK_DATA_SHARE);
    Curl_init_dnscache(&share->hostcache, 23);
  }
```

[↑ Back to docs](share_c_docs.md)

### `Curl_psl_destroy`

```

  Curl_psl_destroy(&share->psl);

```

[↑ Back to docs](share_c_docs.md)

### `Curl_safefree`

```
#ifdef USE_SSL
      Curl_safefree(share->sslsession);
#else
```

[↑ Back to docs](share_c_docs.md)

### `Curl_share`

```

struct Curl_share *
curl_share_init(void)
```

[↑ Back to docs](share_c_docs.md)

### `Curl_share_lock`

```
CURLSHcode
Curl_share_lock(struct Curl_easy *data, curl_lock_data type,
                curl_lock_access accesstype)
```

[↑ Back to docs](share_c_docs.md)

### `Curl_share_unlock`

```
CURLSHcode
Curl_share_unlock(struct Curl_easy *data, curl_lock_data type)
{
```

[↑ Back to docs](share_c_docs.md)

### `Curl_ssl_kill_session`

```
    for(i = 0; i < share->max_ssl_sessions; i++)
      Curl_ssl_kill_session(&(share->sslsession[i]));
    free(share->sslsession);
```

[↑ Back to docs](share_c_docs.md)

### `Curl_ssl_session`

```
        share->sslsession = calloc(share->max_ssl_sessions,
                                   sizeof(struct Curl_ssl_session));
        share->sessio...
```

[↑ Back to docs](share_c_docs.md)

### `call`

```
{
  struct Curl_share *share = calloc(1, sizeof(struct Curl_share));
  if(share) {
```

[↑ Back to docs](share_c_docs.md)

### `calloc`

```
{
  struct Curl_share *share = calloc(1, sizeof(struct Curl_share));
  if(share) {
```

[↑ Back to docs](share_c_docs.md)

### `case`

```
  switch(option) {
  case CURLSHOPT_SHARE:
    /* this is a type this share will share */
```

[↑ Back to docs](share_c_docs.md)

### `clientdata`

```
    ptr = va_arg(param, void *);
    share->clientdata = ptr;
    break;
```

[↑ Back to docs](share_c_docs.md)

### `conn_cache`

```
    case CURL_LOCK_DATA_CONNECT:
      if(Curl_conncache_init(&share->conn_cache, NULL, 103))
        res = CURLSHE_NOMEM;
```

[↑ Back to docs](share_c_docs.md)

### `connect`

```
#include "urldata.h"
#include "connect.h"
#include "share.h"
```

[↑ Back to docs](share_c_docs.md)

### `cookies`

```
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
      if(!share->cookies) {
        share->cookies = Curl_cookie_init(NULL, NULL, NU...
```

[↑ Back to docs](share_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)

### `curl_lock_access`

```
Curl_share_lock(struct Curl_easy *data, curl_lock_data type,
                curl_lock_access accesstype)
{
```

[↑ Back to docs](share_c_docs.md)

### `curl_lock_data`

```
CURLSHcode
Curl_share_lock(struct Curl_easy *data, curl_lock_data type,
                curl_lock_access accesstype)
```

[↑ Back to docs](share_c_docs.md)

### `curl_lock_function`

```
  int type;
  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
```

[↑ Back to docs](share_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](share_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](share_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](share_c_docs.md)

### `curl_share_cleanup`

```
CURLSHcode
curl_share_cleanup(struct Curl_share *share)
{
```

[↑ Back to docs](share_c_docs.md)

### `curl_share_init`

```
struct Curl_share *
curl_share_init(void)
{
```

[↑ Back to docs](share_c_docs.md)

### `curl_share_setopt`

```

#undef curl_share_setopt
CURLSHcode
```

[↑ Back to docs](share_c_docs.md)

### `curl_unlock_function`

```
  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
  void *ptr;
```

[↑ Back to docs](share_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "connect.h"
```

[↑ Back to docs](share_c_docs.md)

### `default`

```

    default:
      res = CURLSHE_BAD_OPTION;
```

[↑ Back to docs](share_c_docs.md)

### `defined`

```
    case CURL_LOCK_DATA_COOKIE:
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
      if(!share->cookies) {
```

[↑ Back to docs](share_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `dirty`

```

  if(share->dirty)
    /* do not allow setting options while one or more handles are already
```

[↑ Back to docs](share_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_c_docs.md)

### `else`

```
      }
#else   /* CURL_DISABLE_HTTP */
      res = CURLSHE_NOT_BUILT_IN;
```

[↑ Back to docs](share_c_docs.md)

### `endif`

```
      res = CURLSHE_NOT_BUILT_IN;
#endif
      break;
```

[↑ Back to docs](share_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](share_c_docs.md)

### `for`

```
    size_t i;
    for(i = 0; i < share->max_ssl_sessions; i++)
      Curl_ssl_kill_session(&(share->sslsession[i]));
```

[↑ Back to docs](share_c_docs.md)

### `free`

```
#ifdef USE_SSL
      Curl_safefree(share->sslsession);
#else
```

[↑ Back to docs](share_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](share_c_docs.md)


## G

### `GOOD_SHARE_HANDLE`

```

  if(!GOOD_SHARE_HANDLE(share))
    return CURLSHE_INVALID;
```

[↑ Back to docs](share_c_docs.md)


## H

### `handles`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_c_docs.md)

### `hostcache`

```
    share->specifier |= (1<<CURL_LOCK_DATA_SHARE);
    Curl_init_dnscache(&share->hostcache, 23);
  }
```

[↑ Back to docs](share_c_docs.md)

### `hsts`

```
#include "vtls/vtls.h"
#include "hsts.h"

```

[↑ Back to docs](share_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](share_c_docs.md)

### `ifdef`

```
    case CURL_LOCK_DATA_SSL_SESSION:
#ifdef USE_SSL
      if(!share->sslsession) {
```

[↑ Back to docs](share_c_docs.md)

### `ifndef`

```
    case CURL_LOCK_DATA_HSTS:
#ifndef CURL_DISABLE_HSTS
      if(!share->hsts) {
```

[↑ Back to docs](share_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](share_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](share_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](share_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](share_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `lock`

```
  int type;
  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
```

[↑ Back to docs](share_c_docs.md)

### `lockfunc`

```
  int type;
  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
```

[↑ Back to docs](share_c_docs.md)

### `longer`

```
  case CURLSHOPT_UNSHARE:
    /* this is a type this share will no longer share */
    type = va_arg(param, int);
```

[↑ Back to docs](share_c_docs.md)


## M

### `magic`

```
  if(share) {
    share->magic = CURL_GOOD_SHARE;
    share->specifier |= (1<<CURL_LOCK_DATA_SHARE);
```

[↑ Back to docs](share_c_docs.md)

### `max_ssl_sessions`

```
      if(!share->sslsession) {
        share->max_ssl_sessions = 8;
        share->sslsession = calloc(share->max_ssl_sessions,
```

[↑ Back to docs](share_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](share_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `more`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)


## N

### `NULL`

```
      if(!share->cookies) {
        share->cookies = Curl_cookie_init(NULL, NULL, NULL, TRUE);
        if(!share->cookies)
```

[↑ Back to docs](share_c_docs.md)

### `not`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)


## O

### `one`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)

### `only`

```
  if(share->specifier & (unsigned int)(1<<type)) {
    if(share->lockfunc) /* only call this if set! */
      share->lockfunc(data, type, accesstype, ...
```

[↑ Back to docs](share_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `option`

```
CURLSHcode
curl_share_setopt(struct Curl_share *share, CURLSHoption option, ...)
{
```

[↑ Back to docs](share_c_docs.md)

### `options`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](share_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](share_c_docs.md)

### `param`

```
{
  va_list param;
  int type;
```

[↑ Back to docs](share_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_c_docs.md)

### `pretend`

```
  }
  /* else if we do not share this, pretend successful lock */

```

[↑ Back to docs](share_c_docs.md)

### `psl`

```
#include "share.h"
#include "psl.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](share_c_docs.md)

### `ptr`

```
  curl_unlock_function unlockfunc;
  void *ptr;
  CURLSHcode res = CURLSHE_OK;
```

[↑ Back to docs](share_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_c_docs.md)

### `return`

```

  return share;
}
```

[↑ Back to docs](share_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](share_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `sessionage`

```
                                   sizeof(struct Curl_ssl_session));
        share->sessionage = 0;
        if(!share->sslsession)
```

[↑ Back to docs](share_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](share_c_docs.md)

### `setting`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)

### `share`

```
#include "connect.h"
#include "share.h"
#include "psl.h"
```

[↑ Back to docs](share_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `size_t`

```
  if(share->sslsession) {
    size_t i;
    for(i = 0; i < share->max_ssl_sessions; i++)
```

[↑ Back to docs](share_c_docs.md)

### `sizeof`

```
{
  struct Curl_share *share = calloc(1, sizeof(struct Curl_share));
  if(share) {
```

[↑ Back to docs](share_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `specifier`

```
    share->magic = CURL_GOOD_SHARE;
    share->specifier |= (1<<CURL_LOCK_DATA_SHARE);
    Curl_init_dnscache(&share->hostcache, 23);
```

[↑ Back to docs](share_c_docs.md)

### `sslsession`

```
#ifdef USE_SSL
      if(!share->sslsession) {
        share->max_ssl_sessions = 8;
```

[↑ Back to docs](share_c_docs.md)

### `struct`

```

struct Curl_share *
curl_share_init(void)
```

[↑ Back to docs](share_c_docs.md)

### `successful`

```
  }
  /* else if we do not share this, pretend successful lock */

```

[↑ Back to docs](share_c_docs.md)

### `switch`

```

  switch(option) {
  case CURLSHOPT_SHARE:
```

[↑ Back to docs](share_c_docs.md)


## T

### `TRUE`

```
      if(!share->cookies) {
        share->cookies = Curl_cookie_init(NULL, NULL, NULL, TRUE);
        if(!share->cookies)
```

[↑ Back to docs](share_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)

### `type`

```
  va_list param;
  int type;
  curl_lock_function lockfunc;
```

[↑ Back to docs](share_c_docs.md)


## U

### `USE_LIBPSL`

```
    case CURL_LOCK_DATA_PSL:
#ifndef USE_LIBPSL
      res = CURLSHE_NOT_BUILT_IN;
```

[↑ Back to docs](share_c_docs.md)

### `USE_SSL`

```
    case CURL_LOCK_DATA_SSL_SESSION:
#ifdef USE_SSL
      if(!share->sslsession) {
```

[↑ Back to docs](share_c_docs.md)

### `undef`

```

#undef curl_share_setopt
CURLSHcode
```

[↑ Back to docs](share_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](share_c_docs.md)

### `unlockfunc`

```
  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
  void *ptr;
```

[↑ Back to docs](share_c_docs.md)

### `unsigned`

```
    if(!res)
      share->specifier |= (unsigned int)(1<<type);
    break;
```

[↑ Back to docs](share_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"
#include "connect.h"
```

[↑ Back to docs](share_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `using`

```
    /* do not allow setting options while one or more handles are already
       using this share */
    return CURLSHE_IN_USE;
```

[↑ Back to docs](share_c_docs.md)


## V

### `va_arg`

```
    /* this is a type this share will share */
    type = va_arg(param, int);

```

[↑ Back to docs](share_c_docs.md)

### `va_end`

```

  va_end(param);

```

[↑ Back to docs](share_c_docs.md)

### `va_list`

```
{
  va_list param;
  int type;
```

[↑ Back to docs](share_c_docs.md)

### `va_start`

```

  va_start(param, option);

```

[↑ Back to docs](share_c_docs.md)

### `void`

```
struct Curl_share *
curl_share_init(void)
{
```

[↑ Back to docs](share_c_docs.md)

### `vtls`

```
#include "psl.h"
#include "vtls/vtls.h"
#include "hsts.h"
```

[↑ Back to docs](share_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_c_docs.md)

### `while`

```
  if(share->dirty)
    /* do not allow setting options while one or more handles are already
       using this share */
```

[↑ Back to docs](share_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_c_docs.md)

### `will`

```
  case CURLSHOPT_SHARE:
    /* this is a type this share will share */
    type = va_arg(param, int);
```

[↑ Back to docs](share_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
