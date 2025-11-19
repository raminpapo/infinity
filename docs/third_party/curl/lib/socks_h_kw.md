# Keywords Index: socks.h

**Source:** `third_party/curl/lib/socks.h`
**Total Keywords:** 121

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_h_docs.md)

### `API`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
/*
```

[↑ Back to docs](socks_h_docs.md)

### `all`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `amount`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)


## B

### `BLOCKING`

```
 *
 * This is STUPID BLOCKING behavior
 */
```

[↑ Back to docs](socks_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_h_docs.md)

### `behavior`

```
 *
 * This is STUPID BLOCKING behavior
 */
```

[↑ Back to docs](socks_h_docs.md)

### `blocks`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)

### `buf`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)

### `buffersize`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)

### `bytes`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#ifdef CURL_DISABLE_PROXY
#define Curl_SOCKS4(a,b,c,d,e) CURLE_NOT_BUILT_IN
#define Curl_SOCKS5(a,b,c,d,e,f) CURLE_NOT_BUILT_IN
```

[↑ Back to docs](socks_h_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifdef CURL_DISABLE_PROXY
#define Curl_SOCKS4(a,b,c,d,e) CURLE_NOT_BUILT_IN
```

[↑ Back to docs](socks_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                      struct Curl_easy *data);
```

[↑ Back to docs](socks_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_SOCKS4`

```
#ifdef CURL_DISABLE_PROXY
#define Curl_SOCKS4(a,b,c,d,e) CURLE_NOT_BUILT_IN
#define Curl_SOCKS5(a,b,c,d,e,f) CURLE_NOT_BUILT_IN
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_SOCKS5`

```
#define Curl_SOCKS4(a,b,c,d,e) CURLE_NOT_BUILT_IN
#define Curl_SOCKS5(a,b,c,d,e,f) CURLE_NOT_BUILT_IN
#define Curl_SOCKS_getsock(x,y,z) 0
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_SOCKS5_gssapi_negotiate`

```
 */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                      struct Curl_easy *data);
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_SOCKS_getsock`

```
#define Curl_SOCKS5(a,b,c,d,e,f) CURLE_NOT_BUILT_IN
#define Curl_SOCKS_getsock(x,y,z) 0
#else
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_blockread_all`

```
 */
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_cf_socks_proxy_insert_after`

```

CURLcode Curl_cf_socks_proxy_insert_after(struct Curl_cfilter *cf_at,
                                          struct Curl_easy *data);
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_cfilter`

```
 */
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_cft_socks_proxy`

```

extern struct Curl_cftype Curl_cft_socks_proxy;

```

[↑ Back to docs](socks_h_docs.md)

### `Curl_cftype`

```

extern struct Curl_cftype Curl_cft_socks_proxy;

```

[↑ Back to docs](socks_h_docs.md)

### `Curl_easy`

```
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,
                       char *buf,
```

[↑ Back to docs](socks_h_docs.md)

### `Curl_read`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `cf_at`

```

CURLcode Curl_cf_socks_proxy_insert_after(struct Curl_cfilter *cf_at,
                                          struct Curl_easy *data);
```

[↑ Back to docs](socks_h_docs.md)

### `char`

```
                       struct Curl_easy *data,
                       char *buf,
                       ssize_t buffersize,
```

[↑ Back to docs](socks_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `Does`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `data`

```
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,
                       char *buf,
```

[↑ Back to docs](socks_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SOCKS_H
#define HEADER_CURL_SOCKS_H
/***************************************************************************
```

[↑ Back to docs](socks_h_docs.md)

### `defined`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
/*
```

[↑ Back to docs](socks_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `else`

```
#define Curl_SOCKS_getsock(x,y,z) 0
#else
/*
```

[↑ Back to docs](socks_h_docs.md)

### `endif`

```
                                      struct Curl_easy *data);
#endif

```

[↑ Back to docs](socks_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `extern`

```

extern struct Curl_cftype Curl_cft_socks_proxy;

```

[↑ Back to docs](socks_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `from`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `function`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `functions`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socks_h_docs.md)


## G

### `GSS`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
/*
```

[↑ Back to docs](socks_h_docs.md)


## H

### `HAVE_GSSAPI`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
/*
```

[↑ Back to docs](socks_h_docs.md)

### `HEADER_CURL_SOCKS_H`

```
#ifndef HEADER_CURL_SOCKS_H
#define HEADER_CURL_SOCKS_H
```

[↑ Back to docs](socks_h_docs.md)

### `Helper`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `handles`

```
/*
 * This function handles the SOCKS5 GSS-API negotiation and initialization
 */
```

[↑ Back to docs](socks_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_h_docs.md)

### `ifdef`

```

#ifdef CURL_DISABLE_PROXY
#define Curl_SOCKS4(a,b,c,d,e) CURLE_NOT_BUILT_IN
```

[↑ Back to docs](socks_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SOCKS_H
#define HEADER_CURL_SOCKS_H
```

[↑ Back to docs](socks_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_h_docs.md)

### `initialization`

```
/*
 * This function handles the SOCKS5 GSS-API negotiation and initialization
 */
```

[↑ Back to docs](socks_h_docs.md)

### `int`

```
 */
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,
```

[↑ Back to docs](socks_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_h_docs.md)

### `less`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)

### `more`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)


## N

### `negotiation`

```
/*
 * This function handles the SOCKS5 GSS-API negotiation and initialization
 */
```

[↑ Back to docs](socks_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](socks_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)


## R

### `read`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)


## S

### `SOCKS5`

```
#define Curl_SOCKS4(a,b,c,d,e) CURLE_NOT_BUILT_IN
#define Curl_SOCKS5(a,b,c,d,e,f) CURLE_NOT_BUILT_IN
#define Curl_SOCKS_getsock(x,y,z) 0
```

[↑ Back to docs](socks_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_h_docs.md)

### `STUPID`

```
 *
 * This is STUPID BLOCKING behavior
 */
```

[↑ Back to docs](socks_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `same`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)

### `socket`

```
/*
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no ...
```

[↑ Back to docs](socks_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `ssize_t`

```
                       char *buf,
                       ssize_t buffersize,
                       ssize_t *n);
```

[↑ Back to docs](socks_h_docs.md)

### `struct`

```
 */
int Curl_blockread_all(struct Curl_cfilter *cf,
                       struct Curl_easy *data,
```

[↑ Back to docs](socks_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)


## U

### `USE_WINDOWS_SSPI`

```

#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
/*
```

[↑ Back to docs](socks_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socks_h_docs.md)

### `until`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_h_docs.md)

### `will`

```
 * Helper read-from-socket functions. Does the same as Curl_read() but it
 * blocks until all bytes amount of buffersize will be read. No more, no les...
```

[↑ Back to docs](socks_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
