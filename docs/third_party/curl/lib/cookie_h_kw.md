# Keywords Index: cookie.h

**Source:** `third_party/curl/lib/cookie.h`
**Total Keywords:** 267

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_h_docs.md)

### `Add`

```
/*
 * Add a cookie to the internal list of cookies. The domain and path arguments
 * are only used if the header boolean is TRUE.
```

[↑ Back to docs](cookie_h_docs.md)

### `Apache`

```
/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apache...
```

[↑ Back to docs](cookie_h_docs.md)

### `Available`

```
/*
 * Available cookie prefixes, as defined in
 * draft-ietf-httpbis-rfc6265bis-02
```

[↑ Back to docs](cookie_h_docs.md)

### `abort`

```
   the sum of the lengths of the name string and the value string is more than
   4096 octets, abort these steps and ignore the set-cookie-string enti...
```

[↑ Back to docs](cookie_h_docs.md)

### `accept`

```

/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
```

[↑ Back to docs](cookie_h_docs.md)

### `accepted`

```

/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be...
```

[↑ Back to docs](cookie_h_docs.md)

### `adding`

```
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* n...
```

[↑ Back to docs](cookie_h_docs.md)

### `agents`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)

### `allow`

```

/* The longest we allow a line to be when reading a cookie from an HTTP header
   or from a cookie jar */
```

[↑ Back to docs](cookie_h_docs.md)

### `allowed`

```
   there might be more cookies that match. One reason to cap the number is to
   keep the maximum HTTP request within the maximum allowed size. */
#de...
```

[↑ Back to docs](cookie_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `arguments`

```
/*
 * Add a cookie to the internal list of cookies. The domain and path arguments
 * are only used if the header boolean is TRUE.
```

[↑ Back to docs](cookie_h_docs.md)

### `attributes`

```
   - At least 4096 bytes per cookie (as measured by the sum of the length of
     the cookie's name, value, and attributes).
   In the 6265bis draft d...
```

[↑ Back to docs](cookie_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_h_docs.md)

### `bitmap`

```
  int creationtime;  /* time when the cookie was written */
  unsigned char prefix; /* bitmap fields indicating which prefix are set */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `bool`

```
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whethe...
```

[↑ Back to docs](cookie_h_docs.md)

### `boolean`

```
 * Add a cookie to the internal list of cookies. The domain and path arguments
 * are only used if the header boolean is TRUE.
 */
```

[↑ Back to docs](cookie_h_docs.md)

### `bytes`

```

   - At least 4096 bytes per cookie (as measured by the sum of the length of
     the cookie's name, value, and attributes).
```

[↑ Back to docs](cookie_h_docs.md)


## C

### `COOKIE_HASH_SIZE`

```

#define COOKIE_HASH_SIZE 63

```

[↑ Back to docs](cookie_h_docs.md)

### `COOKIE_PREFIX__HOST`

```
#define COOKIE_PREFIX__SECURE (1<<0)
#define COOKIE_PREFIX__HOST (1<<1)

```

[↑ Back to docs](cookie_h_docs.md)

### `COOKIE_PREFIX__SECURE`

```
 */
#define COOKIE_PREFIX__SECURE (1<<0)
#define COOKIE_PREFIX__HOST (1<<1)
```

[↑ Back to docs](cookie_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `CURL_DISABLE_COOKIES`

```

#if defined(CURL_DISABLE_HTTP) || defined(CURL_DISABLE_COOKIES)
#define Curl_cookie_list(x) NULL
```

[↑ Back to docs](cookie_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if defined(CURL_DISABLE_HTTP) || defined(CURL_DISABLE_COOKIES)
#define Curl_cookie_list(x) NULL
```

[↑ Back to docs](cookie_h_docs.md)

### `Cookie`

```

struct Cookie {
  struct Cookie *next; /* next in the chain */
```

[↑ Back to docs](cookie_h_docs.md)

### `CookieInfo`

```

struct CookieInfo {
  /* linked list of cookies we know of */
```

[↑ Back to docs](cookie_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_add`

```

struct Cookie *Curl_cookie_add(struct Curl_easy *data,
                               struct CookieInfo *c, bool header,
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_cleanup`

```
#define Curl_cookie_init(x,y,z,w) NULL
#define Curl_cookie_cleanup(x) Curl_nop_stmt
#define Curl_flush_cookies(x,y) Curl_nop_stmt
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_clearall`

```
void Curl_cookie_freelist(struct Cookie *cookies);
void Curl_cookie_clearall(struct CookieInfo *cookies);
void Curl_cookie_clearsess(struct CookieInfo...
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_clearsess`

```
void Curl_cookie_clearall(struct CookieInfo *cookies);
void Curl_cookie_clearsess(struct CookieInfo *cookies);

```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_freelist`

```
                                   const char *path, bool secure);
void Curl_cookie_freelist(struct Cookie *cookies);
void Curl_cookie_clearall(struct...
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_getlist`

```

struct Cookie *Curl_cookie_getlist(struct Curl_easy *data,
                                   struct CookieInfo *c, const char *host,
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_init`

```
#define Curl_cookie_loadfiles(x) Curl_nop_stmt
#define Curl_cookie_init(x,y,z,w) NULL
#define Curl_cookie_cleanup(x) Curl_nop_stmt
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_list`

```
#if defined(CURL_DISABLE_HTTP) || defined(CURL_DISABLE_COOKIES)
#define Curl_cookie_list(x) NULL
#define Curl_cookie_loadfiles(x) Curl_nop_stmt
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_cookie_loadfiles`

```
#define Curl_cookie_list(x) NULL
#define Curl_cookie_loadfiles(x) Curl_nop_stmt
#define Curl_cookie_init(x,y,z,w) NULL
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_easy`

```

struct Curl_easy;
/*
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_flush_cookies`

```
#define Curl_cookie_cleanup(x) Curl_nop_stmt
#define Curl_flush_cookies(x,y) Curl_nop_stmt
#else
```

[↑ Back to docs](cookie_h_docs.md)

### `Curl_nop_stmt`

```
#define Curl_cookie_list(x) NULL
#define Curl_cookie_loadfiles(x) Curl_nop_stmt
#define Curl_cookie_init(x,y,z,w) NULL
```

[↑ Back to docs](cookie_h_docs.md)

### `cap`

```
   "general-use user agents SHOULD provide each of the following minimum
   capabilities":

```

[↑ Back to docs](cookie_h_docs.md)

### `capabilities`

```
   "general-use user agents SHOULD provide each of the following minimum
   capabilities":

```

[↑ Back to docs](cookie_h_docs.md)

### `chain`

```
struct Cookie {
  struct Cookie *next; /* next in the chain */
  char *name;        /* <this> = value */
```

[↑ Back to docs](cookie_h_docs.md)

### `char`

```
  struct Cookie *next; /* next in the chain */
  char *name;        /* <this> = value */
  char *value;       /* name = <this> */
```

[↑ Back to docs](cookie_h_docs.md)

### `cleanup`

```
#define Curl_cookie_init(x,y,z,w) NULL
#define Curl_cookie_cleanup(x) Curl_nop_stmt
#define Curl_flush_cookies(x,y) Curl_nop_stmt
```

[↑ Back to docs](cookie_h_docs.md)

### `const`

```
                               struct CookieInfo *c, bool header,
                               bool noexpiry, const char *lineptr,
                 ...
```

[↑ Back to docs](cookie_h_docs.md)

### `content`

```

/* Maximum length of an incoming cookie name or content we deal with. Longer
   cookies are ignored. */
```

[↑ Back to docs](cookie_h_docs.md)

### `cookie`

```
  char *path;         /* path = <this> which is in Set-Cookie: */
  char *spath;        /* sanitized cookie path */
  char *domain;      /* domain = <...
```

[↑ Back to docs](cookie_h_docs.md)

### `cookies`

```
struct CookieInfo {
  /* linked list of cookies we know of */
  struct Cookie *cookies[COOKIE_HASH_SIZE];
```

[↑ Back to docs](cookie_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `count`

```
   such header lines are received, they are ignored. This value must be less
   than 256 since an unsigned char is used to count. */
#define MAX_SET_C...
```

[↑ Back to docs](cookie_h_docs.md)

### `creation`

```
  bool httponly;     /* true if the httponly directive is present */
  int creationtime;  /* time when the cookie was written */
  unsigned char prefi...
```

[↑ Back to docs](cookie_h_docs.md)

### `creationtime`

```
  bool httponly;     /* true if the httponly directive is present */
  int creationtime;  /* time when the cookie was written */
  unsigned char prefi...
```

[↑ Back to docs](cookie_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `curl_off_t`

```
  char *domain;      /* domain = <this> */
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the do...
```

[↑ Back to docs](cookie_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cookie_h_docs.md)

### `curl_slist`

```
                                    bool newsession);
struct curl_slist *Curl_cookie_list(struct Curl_easy *data);
void Curl_cookie_loadfiles(struct C...
```

[↑ Back to docs](cookie_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `data`

```

struct Cookie *Curl_cookie_add(struct Curl_easy *data,
                               struct CookieInfo *c, bool header,
```

[↑ Back to docs](cookie_h_docs.md)

### `deal`

```

/* Maximum length of an incoming cookie name or content we deal with. Longer
   cookies are ignored. */
```

[↑ Back to docs](cookie_h_docs.md)

### `default`

```
/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apache...
```

[↑ Back to docs](cookie_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_COOKIE_H
#define HEADER_CURL_COOKIE_H
/***************************************************************************
```

[↑ Back to docs](cookie_h_docs.md)

### `defined`

```
/*
 * Available cookie prefixes, as defined in
 * draft-ietf-httpbis-rfc6265bis-02
```

[↑ Back to docs](cookie_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `directive`

```
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly;     /* true if the httponly directive is present */
  int creatio...
```

[↑ Back to docs](cookie_h_docs.md)

### `discard`

```
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* new session, discard session cookies on load */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `document`

```
     the cookie's name, value, and attributes).
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the length...
```

[↑ Back to docs](cookie_h_docs.md)

### `domain`

```
  char *spath;        /* sanitized cookie path */
  char *domain;      /* domain = <this> */
  curl_off_t expires;  /* expires = <this> */
```

[↑ Back to docs](cookie_h_docs.md)

### `draft`

```
 * Available cookie prefixes, as defined in
 * draft-ietf-httpbis-rfc6265bis-02
 */
```

[↑ Back to docs](cookie_h_docs.md)


## E

### `each`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `else`

```
#define Curl_flush_cookies(x,y) Curl_nop_stmt
#else
void Curl_flush_cookies(struct Curl_easy *data, bool cleanup);
```

[↑ Back to docs](cookie_h_docs.md)

### `endif`

```
void Curl_cookie_loadfiles(struct Curl_easy *data);
#endif

```

[↑ Back to docs](cookie_h_docs.md)

### `entirely`

```
   the sum of the lengths of the name string and the value string is more than
   4096 octets, abort these steps and ignore the set-cookie-string enti...
```

[↑ Back to docs](cookie_h_docs.md)

### `even`

```
     the cookie's name, value, and attributes).
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the length...
```

[↑ Back to docs](cookie_h_docs.md)

### `expiration`

```
  struct Cookie *cookies[COOKIE_HASH_SIZE];
  curl_off_t next_expiration; /* the next time at which expiration happens */
  int numcookies;  /* number...
```

[↑ Back to docs](cookie_h_docs.md)

### `expires`

```
  char *domain;      /* domain = <this> */
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the do...
```

[↑ Back to docs](cookie_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_h_docs.md)


## F

### `fields`

```
  int creationtime;  /* time when the cookie was written */
  unsigned char prefix; /* bitmap fields indicating which prefix are set */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `following`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)

### `for`

```
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* n...
```

[↑ Back to docs](cookie_h_docs.md)

### `from`

```
  bool secure;       /* whether the 'secure' keyword was used */
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly; ...
```

[↑ Back to docs](cookie_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cookie_h_docs.md)


## G

### `general`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)


## H

### `HEADER_CURL_COOKIE_H`

```
#ifndef HEADER_CURL_COOKIE_H
#define HEADER_CURL_COOKIE_H
```

[↑ Back to docs](cookie_h_docs.md)

### `HTTP`

```

/* The longest we allow a line to be when reading a cookie from an HTTP header
   or from a cookie jar */
```

[↑ Back to docs](cookie_h_docs.md)

### `happens`

```
  struct Cookie *cookies[COOKIE_HASH_SIZE];
  curl_off_t next_expiration; /* the next time at which expiration happens */
  int numcookies;  /* number...
```

[↑ Back to docs](cookie_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `header`

```

/* The longest we allow a line to be when reading a cookie from an HTTP header
   or from a cookie jar */
```

[↑ Back to docs](cookie_h_docs.md)

### `host`

```
struct Cookie *Curl_cookie_getlist(struct Curl_easy *data,
                                   struct CookieInfo *c, const char *host,
                ...
```

[↑ Back to docs](cookie_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `httpbis`

```
 * Available cookie prefixes, as defined in
 * draft-ietf-httpbis-rfc6265bis-02
 */
```

[↑ Back to docs](cookie_h_docs.md)

### `httpd`

```
   request. This is the default maximum length used in some versions of Apache
   httpd. */
#define MAX_COOKIE_HEADER_LEN 8190
```

[↑ Back to docs](cookie_h_docs.md)

### `httponly`

```
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly;     /* true if the httponly directive is present */
  int creatio...
```

[↑ Back to docs](cookie_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cookie_h_docs.md)


## I

### `INCOMING`

```

/** Limits for INCOMING cookies **/

```

[↑ Back to docs](cookie_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `ietf`

```
 * Available cookie prefixes, as defined in
 * draft-ietf-httpbis-rfc6265bis-02
 */
```

[↑ Back to docs](cookie_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_COOKIE_H
#define HEADER_CURL_COOKIE_H
```

[↑ Back to docs](cookie_h_docs.md)

### `ignore`

```
   the sum of the lengths of the name string and the value string is more than
   4096 octets, abort these steps and ignore the set-cookie-string enti...
```

[↑ Back to docs](cookie_h_docs.md)

### `ignored`

```
/* Maximum length of an incoming cookie name or content we deal with. Longer
   cookies are ignored. */
#define MAX_NAME 4096
```

[↑ Back to docs](cookie_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `inc`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cookie_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cookie_h_docs.md)

### `incoming`

```

/* Maximum length of an incoming cookie name or content we deal with. Longer
   cookies are ignored. */
```

[↑ Back to docs](cookie_h_docs.md)

### `indicating`

```
  int creationtime;  /* time when the cookie was written */
  unsigned char prefix; /* bitmap fields indicating which prefix are set */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `info`

```
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* n...
```

[↑ Back to docs](cookie_h_docs.md)

### `information`

```
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* n...
```

[↑ Back to docs](cookie_h_docs.md)

### `int`

```
  bool httponly;     /* true if the httponly directive is present */
  int creationtime;  /* time when the cookie was written */
  unsigned char prefi...
```

[↑ Back to docs](cookie_h_docs.md)

### `internal`

```
/*
 * Add a cookie to the internal list of cookies. The domain and path arguments
 * are only used if the header boolean is TRUE.
```

[↑ Back to docs](cookie_h_docs.md)


## J

### `jar`

```
  curl_off_t next_expiration; /* the next time at which expiration happens */
  int numcookies;  /* number of cookies in the "jar" */
  int lastct;   ...
```

[↑ Back to docs](cookie_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `keep`

```
   there might be more cookies that match. One reason to cap the number is to
   keep the maximum HTTP request within the maximum allowed size. */
#de...
```

[↑ Back to docs](cookie_h_docs.md)

### `keyword`

```
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whether the 'secure' keyword was used */
  bool live...
```

[↑ Back to docs](cookie_h_docs.md)

### `know`

```
struct CookieInfo {
  /* linked list of cookies we know of */
  struct Cookie *cookies[COOKIE_HASH_SIZE];
```

[↑ Back to docs](cookie_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `Limits`

```

/** Limits for INCOMING cookies **/

```

[↑ Back to docs](cookie_h_docs.md)

### `Longer`

```

/* Maximum length of an incoming cookie name or content we deal with. Longer
   cookies are ignored. */
```

[↑ Back to docs](cookie_h_docs.md)

### `last`

```
  int numcookies;  /* number of cookies in the "jar" */
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, ...
```

[↑ Back to docs](cookie_h_docs.md)

### `lastct`

```
  int numcookies;  /* number of cookies in the "jar" */
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, ...
```

[↑ Back to docs](cookie_h_docs.md)

### `least`

```

   - At least 4096 bytes per cookie (as measured by the sum of the length of
     the cookie's name, value, and attributes).
```

[↑ Back to docs](cookie_h_docs.md)

### `length`

```

   - At least 4096 bytes per cookie (as measured by the sum of the length of
     the cookie's name, value, and attributes).
```

[↑ Back to docs](cookie_h_docs.md)

### `lengths`

```
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the lengths of the name string and the value string is mor...
```

[↑ Back to docs](cookie_h_docs.md)

### `less`

```
/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be ...
```

[↑ Back to docs](cookie_h_docs.md)

### `libcurl`

```

/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apach...
```

[↑ Back to docs](cookie_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `line`

```

/* The longest we allow a line to be when reading a cookie from an HTTP header
   or from a cookie jar */
```

[↑ Back to docs](cookie_h_docs.md)

### `lineptr`

```
                               struct CookieInfo *c, bool header,
                               bool noexpiry, const char *lineptr,
                 ...
```

[↑ Back to docs](cookie_h_docs.md)

### `lines`

```

/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be...
```

[↑ Back to docs](cookie_h_docs.md)

### `linked`

```
struct CookieInfo {
  /* linked list of cookies we know of */
  struct Cookie *cookies[COOKIE_HASH_SIZE];
```

[↑ Back to docs](cookie_h_docs.md)

### `list`

```
struct CookieInfo {
  /* linked list of cookies we know of */
  struct Cookie *cookies[COOKIE_HASH_SIZE];
```

[↑ Back to docs](cookie_h_docs.md)

### `livecookie`

```
  bool secure;       /* whether the 'secure' keyword was used */
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly; ...
```

[↑ Back to docs](cookie_h_docs.md)

### `load`

```
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* new session, discard session cookies on load */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `longest`

```

/* The longest we allow a line to be when reading a cookie from an HTTP header
   or from a cookie jar */
```

[↑ Back to docs](cookie_h_docs.md)


## M

### `MAX_COOKIE_HEADER_LEN`

```
   httpd. */
#define MAX_COOKIE_HEADER_LEN 8190

```

[↑ Back to docs](cookie_h_docs.md)

### `MAX_COOKIE_LINE`

```
   or from a cookie jar */
#define MAX_COOKIE_LINE 5000

```

[↑ Back to docs](cookie_h_docs.md)

### `MAX_COOKIE_SEND_AMOUNT`

```
   keep the maximum HTTP request within the maximum allowed size. */
#define MAX_COOKIE_SEND_AMOUNT 150

```

[↑ Back to docs](cookie_h_docs.md)

### `MAX_NAME`

```
   cookies are ignored. */
#define MAX_NAME 4096

```

[↑ Back to docs](cookie_h_docs.md)

### `MAX_SET_COOKIE_AMOUNT`

```
   than 256 since an unsigned char is used to count. */
#define MAX_SET_COOKIE_AMOUNT 50

```

[↑ Back to docs](cookie_h_docs.md)

### `Maximum`

```

/* Maximum length of an incoming cookie name or content we deal with. Longer
   cookies are ignored. */
```

[↑ Back to docs](cookie_h_docs.md)

### `match`

```
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whethe...
```

[↑ Back to docs](cookie_h_docs.md)

### `matching`

```
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whethe...
```

[↑ Back to docs](cookie_h_docs.md)

### `maximum`

```

/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
```

[↑ Back to docs](cookie_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `measured`

```

   - At least 4096 bytes per cookie (as measured by the sum of the length of
     the cookie's name, value, and attributes).
```

[↑ Back to docs](cookie_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `might`

```
/* Maximum number of cookies libcurl will send in a single request, even if
   there might be more cookies that match. One reason to cap the number is...
```

[↑ Back to docs](cookie_h_docs.md)

### `minimum`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `more`

```
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the lengths of the name string and the value string is mor...
```

[↑ Back to docs](cookie_h_docs.md)

### `must`

```
/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be ...
```

[↑ Back to docs](cookie_h_docs.md)


## N

### `NULL`

```
#if defined(CURL_DISABLE_HTTP) || defined(CURL_DISABLE_COOKIES)
#define Curl_cookie_list(x) NULL
#define Curl_cookie_loadfiles(x) Curl_nop_stmt
```

[↑ Back to docs](cookie_h_docs.md)

### `name`

```
  struct Cookie *next; /* next in the chain */
  char *name;        /* <this> = value */
  char *value;       /* name = <this> */
```

[↑ Back to docs](cookie_h_docs.md)

### `new`

```
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* new session, discard session cookies on load */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `newsession`

```
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* new session, discard session cookies on load */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `next`

```
struct Cookie {
  struct Cookie *next; /* next in the chain */
  char *name;        /* <this> = value */
```

[↑ Back to docs](cookie_h_docs.md)

### `next_expiration`

```
  struct Cookie *cookies[COOKIE_HASH_SIZE];
  curl_off_t next_expiration; /* the next time at which expiration happens */
  int numcookies;  /* number...
```

[↑ Back to docs](cookie_h_docs.md)

### `noexpiry`

```
                               struct CookieInfo *c, bool header,
                               bool noexpiry, const char *lineptr,
                 ...
```

[↑ Back to docs](cookie_h_docs.md)

### `not`

```
  bool secure;       /* whether the 'secure' keyword was used */
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly; ...
```

[↑ Back to docs](cookie_h_docs.md)

### `number`

```
  curl_off_t next_expiration; /* the next time at which expiration happens */
  int numcookies;  /* number of cookies in the "jar" */
  int lastct;   ...
```

[↑ Back to docs](cookie_h_docs.md)

### `numcookies`

```
  curl_off_t next_expiration; /* the next time at which expiration happens */
  int numcookies;  /* number of cookies in the "jar" */
  int lastct;   ...
```

[↑ Back to docs](cookie_h_docs.md)


## O

### `OUTGOING`

```

/** Limits for OUTGOING cookies **/

```

[↑ Back to docs](cookie_h_docs.md)

### `One`

```
/* Maximum number of cookies libcurl will send in a single request, even if
   there might be more cookies that match. One reason to cap the number is...
```

[↑ Back to docs](cookie_h_docs.md)

### `octets`

```
   the sum of the lengths of the name string and the value string is more than
   4096 octets, abort these steps and ignore the set-cookie-string enti...
```

[↑ Back to docs](cookie_h_docs.md)

### `only`

```
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly;     /* true if the httponly directive is present */
  int creatio...
```

[↑ Back to docs](cookie_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `outgoing`

```

/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apach...
```

[↑ Back to docs](cookie_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cookie_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `path`

```
  char *value;       /* name = <this> */
  char *path;         /* path = <this> which is in Set-Cookie: */
  char *spath;        /* sanitized cookie p...
```

[↑ Back to docs](cookie_h_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_h_docs.md)

### `phrased`

```
     the cookie's name, value, and attributes).
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the length...
```

[↑ Back to docs](cookie_h_docs.md)

### `prefix`

```
  int creationtime;  /* time when the cookie was written */
  unsigned char prefix; /* bitmap fields indicating which prefix are set */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `prefixes`

```
/*
 * Available cookie prefixes, as defined in
 * draft-ietf-httpbis-rfc6265bis-02
```

[↑ Back to docs](cookie_h_docs.md)

### `present`

```
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly;     /* true if the httponly directive is present */
  int creatio...
```

[↑ Back to docs](cookie_h_docs.md)

### `provide`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)


## R

### `RFC`

```

/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
```

[↑ Back to docs](cookie_h_docs.md)

### `reading`

```

/* The longest we allow a line to be when reading a cookie from an HTTP header
   or from a cookie jar */
```

[↑ Back to docs](cookie_h_docs.md)

### `reason`

```
/* Maximum number of cookies libcurl will send in a single request, even if
   there might be more cookies that match. One reason to cap the number is...
```

[↑ Back to docs](cookie_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `request`

```
/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apache...
```

[↑ Back to docs](cookie_h_docs.md)

### `response`

```

/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be...
```

[↑ Back to docs](cookie_h_docs.md)

### `rfc6265bis`

```
 * Available cookie prefixes, as defined in
 * draft-ietf-httpbis-rfc6265bis-02
 */
```

[↑ Back to docs](cookie_h_docs.md)

### `running`

```
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* n...
```

[↑ Back to docs](cookie_h_docs.md)


## S

### `SHOULD`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `Set`

```
  char *value;       /* name = <this> */
  char *path;         /* path = <this> which is in Set-Cookie: */
  char *spath;        /* sanitized cookie p...
```

[↑ Back to docs](cookie_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `sanitized`

```
  char *path;         /* path = <this> which is in Set-Cookie: */
  char *spath;        /* sanitized cookie path */
  char *domain;      /* domain = <...
```

[↑ Back to docs](cookie_h_docs.md)

### `says`

```

/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
```

[↑ Back to docs](cookie_h_docs.md)

### `section`

```

/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
```

[↑ Back to docs](cookie_h_docs.md)

### `secure`

```
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whether the 'secure' keyword was used */
  bool live...
```

[↑ Back to docs](cookie_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `send`

```

/* Maximum number of cookies libcurl will send in a single request, even if
   there might be more cookies that match. One reason to cap the number i...
```

[↑ Back to docs](cookie_h_docs.md)

### `server`

```
  bool secure;       /* whether the 'secure' keyword was used */
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly; ...
```

[↑ Back to docs](cookie_h_docs.md)

### `session`

```
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* new session, discard session cookies on load */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cookie_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `since`

```
   such header lines are received, they are ignored. This value must be less
   than 256 since an unsigned char is used to count. */
#define MAX_SET_C...
```

[↑ Back to docs](cookie_h_docs.md)

### `single`

```

/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be...
```

[↑ Back to docs](cookie_h_docs.md)

### `size`

```

/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
```

[↑ Back to docs](cookie_h_docs.md)

### `sizes`

```

/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
```

[↑ Back to docs](cookie_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `some`

```
/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apache...
```

[↑ Back to docs](cookie_h_docs.md)

### `spath`

```
  char *path;         /* path = <this> which is in Set-Cookie: */
  char *spath;        /* sanitized cookie path */
  char *domain;      /* domain = <...
```

[↑ Back to docs](cookie_h_docs.md)

### `state`

```
  int lastct;      /* last creation-time used in the jar */
  bool running;    /* state info, for cookie adding information */
  bool newsession; /* n...
```

[↑ Back to docs](cookie_h_docs.md)

### `steps`

```
   the sum of the lengths of the name string and the value string is more than
   4096 octets, abort these steps and ignore the set-cookie-string enti...
```

[↑ Back to docs](cookie_h_docs.md)

### `stored`

```
  bool secure;       /* whether the 'secure' keyword was used */
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly; ...
```

[↑ Back to docs](cookie_h_docs.md)

### `string`

```
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the lengths of the name string and the value string is mor...
```

[↑ Back to docs](cookie_h_docs.md)

### `stronger`

```
     the cookie's name, value, and attributes).
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the length...
```

[↑ Back to docs](cookie_h_docs.md)

### `struct`

```

struct Cookie {
  struct Cookie *next; /* next in the chain */
```

[↑ Back to docs](cookie_h_docs.md)

### `such`

```
/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be ...
```

[↑ Back to docs](cookie_h_docs.md)

### `sum`

```

   - At least 4096 bytes per cookie (as measured by the sum of the length of
     the cookie's name, value, and attributes).
```

[↑ Back to docs](cookie_h_docs.md)


## T

### `TRUE`

```
 * Add a cookie to the internal list of cookies. The domain and path arguments
 * are only used if the header boolean is TRUE.
 */
```

[↑ Back to docs](cookie_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `tail`

```
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whethe...
```

[↑ Back to docs](cookie_h_docs.md)

### `tailmatch`

```
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whethe...
```

[↑ Back to docs](cookie_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `than`

```
   In the 6265bis draft document section 5.4 it is phrased even stronger: "If
   the sum of the lengths of the name string and the value string is mor...
```

[↑ Back to docs](cookie_h_docs.md)

### `that`

```
/* Maximum number of cookies libcurl will send in a single request, even if
   there might be more cookies that match. One reason to cap the number is...
```

[↑ Back to docs](cookie_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `there`

```
/* Maximum number of cookies libcurl will send in a single request, even if
   there might be more cookies that match. One reason to cap the number is...
```

[↑ Back to docs](cookie_h_docs.md)

### `these`

```
   the sum of the lengths of the name string and the value string is more than
   4096 octets, abort these steps and ignore the set-cookie-string enti...
```

[↑ Back to docs](cookie_h_docs.md)

### `they`

```
/* Maximum number of Set-Cookie: lines accepted in a single response. If more
   such header lines are received, they are ignored. This value must be ...
```

[↑ Back to docs](cookie_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)

### `time`

```
  bool httponly;     /* true if the httponly directive is present */
  int creationtime;  /* time when the cookie was written */
  unsigned char prefi...
```

[↑ Back to docs](cookie_h_docs.md)

### `true`

```
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly;     /* true if the httponly directive is present */
  int creatio...
```

[↑ Back to docs](cookie_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cookie_h_docs.md)

### `unsigned`

```
  int creationtime;  /* time when the cookie was written */
  unsigned char prefix; /* bitmap fields indicating which prefix are set */
};
```

[↑ Back to docs](cookie_h_docs.md)

### `updated`

```
  bool secure;       /* whether the 'secure' keyword was used */
  bool livecookie;   /* updated from a server, not a stored file */
  bool httponly; ...
```

[↑ Back to docs](cookie_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `used`

```
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whether the 'secure' keyword was used */
  bool live...
```

[↑ Back to docs](cookie_h_docs.md)

### `user`

```
/* The maximum sizes we accept for cookies. RFC 6265 section 6.1 says
   "general-use user agents SHOULD provide each of the following minimum
   capa...
```

[↑ Back to docs](cookie_h_docs.md)


## V

### `value`

```
  struct Cookie *next; /* next in the chain */
  char *name;        /* <this> = value */
  char *value;       /* name = <this> */
```

[↑ Back to docs](cookie_h_docs.md)

### `versions`

```
/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apache...
```

[↑ Back to docs](cookie_h_docs.md)

### `void`

```
                                   const char *path, bool secure);
void Curl_cookie_freelist(struct Cookie *cookies);
void Curl_cookie_clearall(struct...
```

[↑ Back to docs](cookie_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cookie_h_docs.md)

### `was`

```
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whether the 'secure' keyword was used */
  bool live...
```

[↑ Back to docs](cookie_h_docs.md)

### `when`

```
  bool httponly;     /* true if the httponly directive is present */
  int creationtime;  /* time when the cookie was written */
  unsigned char prefi...
```

[↑ Back to docs](cookie_h_docs.md)

### `whether`

```
  curl_off_t expires;  /* expires = <this> */
  bool tailmatch;    /* whether we do tail-matching of the domain name */
  bool secure;       /* whethe...
```

[↑ Back to docs](cookie_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cookie_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cookie_h_docs.md)

### `will`

```

/* Maximum size for an outgoing cookie line libcurl will use in an http
   request. This is the default maximum length used in some versions of Apach...
```

[↑ Back to docs](cookie_h_docs.md)

### `with`

```

/* Maximum length of an incoming cookie name or content we deal with. Longer
   cookies are ignored. */
```

[↑ Back to docs](cookie_h_docs.md)

### `within`

```
   there might be more cookies that match. One reason to cap the number is to
   keep the maximum HTTP request within the maximum allowed size. */
#de...
```

[↑ Back to docs](cookie_h_docs.md)

### `written`

```
  bool httponly;     /* true if the httponly directive is present */
  int creationtime;  /* time when the cookie was written */
  unsigned char prefi...
```

[↑ Back to docs](cookie_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cookie_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cookie_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
