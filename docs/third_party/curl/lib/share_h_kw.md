# Keywords Index: share.h

**Source:** `third_party/curl/lib/share.h`
**Total Keywords:** 119

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `CURLSHcode`

```

CURLSHcode Curl_share_lock(struct Curl_easy *, curl_lock_data,
                           curl_lock_access);
```

[↑ Back to docs](share_h_docs.md)

### `CURL_DISABLE_COOKIES`

```
  struct Curl_hash hostcache;
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
  struct CookieInfo *cookies;
```

[↑ Back to docs](share_h_docs.md)

### `CURL_DISABLE_HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
  struct hsts *hsts;
```

[↑ Back to docs](share_h_docs.md)

### `CURL_DISABLE_HTTP`

```
  struct Curl_hash hostcache;
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
  struct CookieInfo *cookies;
```

[↑ Back to docs](share_h_docs.md)

### `CURL_GOOD_SHARE`

```

#define CURL_GOOD_SHARE 0x7e117a1e
#define GOOD_SHARE_HANDLE(x) ((x) && (x)->magic == CURL_GOOD_SHARE)
```

[↑ Back to docs](share_h_docs.md)

### `CookieInfo`

```
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
  struct CookieInfo *cookies;
#endif
```

[↑ Back to docs](share_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_h_docs.md)

### `Curl_easy`

```

CURLSHcode Curl_share_lock(struct Curl_easy *, curl_lock_data,
                           curl_lock_access);
```

[↑ Back to docs](share_h_docs.md)

### `Curl_hash`

```
  struct conncache conn_cache;
  struct Curl_hash hostcache;
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
```

[↑ Back to docs](share_h_docs.md)

### `Curl_share`

```
/* this struct is libcurl-private, do not export details */
struct Curl_share {
  unsigned int magic; /* CURL_GOOD_SHARE */
```

[↑ Back to docs](share_h_docs.md)

### `Curl_share_lock`

```

CURLSHcode Curl_share_lock(struct Curl_easy *, curl_lock_data,
                           curl_lock_access);
```

[↑ Back to docs](share_h_docs.md)

### `Curl_share_unlock`

```
                           curl_lock_access);
CURLSHcode Curl_share_unlock(struct Curl_easy *, curl_lock_data);

```

[↑ Back to docs](share_h_docs.md)

### `Curl_ssl_session`

```
#ifdef USE_SSL
  struct Curl_ssl_session *sslsession;
  size_t max_ssl_sessions;
```

[↑ Back to docs](share_h_docs.md)

### `clientdata`

```
  curl_unlock_function unlockfunc;
  void *clientdata;
  struct conncache conn_cache;
```

[↑ Back to docs](share_h_docs.md)

### `conn_cache`

```
  void *clientdata;
  struct conncache conn_cache;
  struct Curl_hash hostcache;
```

[↑ Back to docs](share_h_docs.md)

### `conncache`

```
#include "urldata.h"
#include "conncache.h"

```

[↑ Back to docs](share_h_docs.md)

### `cookie`

```
#include <curl/curl.h>
#include "cookie.h"
#include "psl.h"
```

[↑ Back to docs](share_h_docs.md)

### `cookies`

```
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
  struct CookieInfo *cookies;
#endif
```

[↑ Back to docs](share_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)

### `curl_lock_access`

```
CURLSHcode Curl_share_lock(struct Curl_easy *, curl_lock_data,
                           curl_lock_access);
CURLSHcode Curl_share_unlock(struct Curl_...
```

[↑ Back to docs](share_h_docs.md)

### `curl_lock_data`

```

CURLSHcode Curl_share_lock(struct Curl_easy *, curl_lock_data,
                           curl_lock_access);
```

[↑ Back to docs](share_h_docs.md)

### `curl_lock_function`

```

  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
```

[↑ Back to docs](share_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](share_h_docs.md)

### `curl_unlock_function`

```
  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
  void *clientdata;
```

[↑ Back to docs](share_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SHARE_H
#define HEADER_CURL_SHARE_H
/***************************************************************************
```

[↑ Back to docs](share_h_docs.md)

### `defined`

```
  struct Curl_hash hostcache;
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
  struct CookieInfo *cookies;
```

[↑ Back to docs](share_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `details`

```

/* this struct is libcurl-private, do not export details */
struct Curl_share {
```

[↑ Back to docs](share_h_docs.md)

### `dirty`

```
  unsigned int specifier;
  volatile unsigned int dirty;

```

[↑ Back to docs](share_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_h_docs.md)

### `endif`

```
  struct CookieInfo *cookies;
#endif
#ifdef USE_LIBPSL
```

[↑ Back to docs](share_h_docs.md)

### `export`

```

/* this struct is libcurl-private, do not export details */
struct Curl_share {
```

[↑ Back to docs](share_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](share_h_docs.md)


## G

### `GOOD_SHARE_HANDLE`

```
#define CURL_GOOD_SHARE 0x7e117a1e
#define GOOD_SHARE_HANDLE(x) ((x) && (x)->magic == CURL_GOOD_SHARE)

```

[↑ Back to docs](share_h_docs.md)


## H

### `HEADER_CURL_SHARE_H`

```
#ifndef HEADER_CURL_SHARE_H
#define HEADER_CURL_SHARE_H
```

[↑ Back to docs](share_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_h_docs.md)

### `hostcache`

```
  struct conncache conn_cache;
  struct Curl_hash hostcache;
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_COOKIES)
```

[↑ Back to docs](share_h_docs.md)

### `hsts`

```
#ifndef CURL_DISABLE_HSTS
  struct hsts *hsts;
#endif
```

[↑ Back to docs](share_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](share_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](share_h_docs.md)

### `ifdef`

```
#endif
#ifdef USE_LIBPSL
  struct PslCache psl;
```

[↑ Back to docs](share_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SHARE_H
#define HEADER_CURL_SHARE_H
```

[↑ Back to docs](share_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_h_docs.md)

### `include`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](share_h_docs.md)

### `int`

```
struct Curl_share {
  unsigned int magic; /* CURL_GOOD_SHARE */
  unsigned int specifier;
```

[↑ Back to docs](share_h_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](share_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](share_h_docs.md)

### `libcurl`

```

/* this struct is libcurl-private, do not export details */
struct Curl_share {
```

[↑ Back to docs](share_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `lockfunc`

```

  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
```

[↑ Back to docs](share_h_docs.md)

### `long`

```
  size_t max_ssl_sessions;
  long sessionage;
#endif
```

[↑ Back to docs](share_h_docs.md)


## M

### `magic`

```
#define CURL_GOOD_SHARE 0x7e117a1e
#define GOOD_SHARE_HANDLE(x) ((x) && (x)->magic == CURL_GOOD_SHARE)

```

[↑ Back to docs](share_h_docs.md)

### `max_ssl_sessions`

```
  struct Curl_ssl_session *sslsession;
  size_t max_ssl_sessions;
  long sessionage;
```

[↑ Back to docs](share_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)


## N

### `not`

```

/* this struct is libcurl-private, do not export details */
struct Curl_share {
```

[↑ Back to docs](share_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](share_h_docs.md)

### `PslCache`

```
#ifdef USE_LIBPSL
  struct PslCache psl;
#endif
```

[↑ Back to docs](share_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_h_docs.md)

### `private`

```

/* this struct is libcurl-private, do not export details */
struct Curl_share {
```

[↑ Back to docs](share_h_docs.md)

### `psl`

```
#include "cookie.h"
#include "psl.h"
#include "urldata.h"
```

[↑ Back to docs](share_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](share_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](share_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)

### `sessionage`

```
  size_t max_ssl_sessions;
  long sessionage;
#endif
```

[↑ Back to docs](share_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)

### `size_t`

```
  struct Curl_ssl_session *sslsession;
  size_t max_ssl_sessions;
  long sessionage;
```

[↑ Back to docs](share_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `specifier`

```
  unsigned int magic; /* CURL_GOOD_SHARE */
  unsigned int specifier;
  volatile unsigned int dirty;
```

[↑ Back to docs](share_h_docs.md)

### `sslsession`

```
#ifdef USE_SSL
  struct Curl_ssl_session *sslsession;
  size_t max_ssl_sessions;
```

[↑ Back to docs](share_h_docs.md)

### `struct`

```

/* this struct is libcurl-private, do not export details */
struct Curl_share {
```

[↑ Back to docs](share_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)


## U

### `USE_LIBPSL`

```
#endif
#ifdef USE_LIBPSL
  struct PslCache psl;
```

[↑ Back to docs](share_h_docs.md)

### `USE_SSL`

```
#endif
#ifdef USE_SSL
  struct Curl_ssl_session *sslsession;
```

[↑ Back to docs](share_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](share_h_docs.md)

### `unlockfunc`

```
  curl_lock_function lockfunc;
  curl_unlock_function unlockfunc;
  void *clientdata;
```

[↑ Back to docs](share_h_docs.md)

### `unsigned`

```
struct Curl_share {
  unsigned int magic; /* CURL_GOOD_SHARE */
  unsigned int specifier;
```

[↑ Back to docs](share_h_docs.md)

### `urldata`

```
#include "psl.h"
#include "urldata.h"
#include "conncache.h"
```

[↑ Back to docs](share_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)


## V

### `void`

```
  curl_unlock_function unlockfunc;
  void *clientdata;
  struct conncache conn_cache;
```

[↑ Back to docs](share_h_docs.md)

### `volatile`

```
  unsigned int specifier;
  volatile unsigned int dirty;

```

[↑ Back to docs](share_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](share_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](share_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](share_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](share_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](share_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
