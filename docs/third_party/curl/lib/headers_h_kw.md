# Keywords Index: headers.h

**Source:** `third_party/curl/lib/headers.h`
**Total Keywords:** 123

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_h_docs.md)

### `add`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `all`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `associated`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_h_docs.md)

### `blob`

```
  unsigned char type; /* CURLH_* defines */
  char buffer[1]; /* this is the raw header blob */
};
```

[↑ Back to docs](headers_h_docs.md)

### `buffer`

```
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
  char *value; /* points into 'buffer */
```

[↑ Back to docs](headers_h_docs.md)


## C

### `CLIENTWRITE_HEADER`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `CURLE_OK`

```
#else
#define Curl_headers_init(x) CURLE_OK
#define Curl_headers_push(x,y,z) CURLE_OK
```

[↑ Back to docs](headers_h_docs.md)

### `CURLH_`

```
  int request; /* 0 is the first request, then 1.. 2.. */
  unsigned char type; /* CURLH_* defines */
  char buffer[1]; /* this is the raw header blob...
```

[↑ Back to docs](headers_h_docs.md)

### `CURL_DISABLE_HEADERS_API`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_headers_init(struct Curl_easy *data);

```

[↑ Back to docs](headers_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_headers_init(struct Curl_easy *data);

```

[↑ Back to docs](headers_h_docs.md)

### `Curl_header_store`

```

struct Curl_header_store {
  struct Curl_llist_element node;
```

[↑ Back to docs](headers_h_docs.md)

### `Curl_headers_cleanup`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `Curl_headers_init`

```
 */
CURLcode Curl_headers_init(struct Curl_easy *data);

```

[↑ Back to docs](headers_h_docs.md)

### `Curl_headers_push`

```
/*
 * Curl_headers_push() gets passed a full header to store.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `Curl_llist_element`

```
struct Curl_header_store {
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
```

[↑ Back to docs](headers_h_docs.md)

### `Curl_nop_stmt`

```
#define Curl_headers_push(x,y,z) CURLE_OK
#define Curl_headers_cleanup(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](headers_h_docs.md)

### `catches`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `char`

```
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
  char *value; /* points into 'buffer */
```

[↑ Back to docs](headers_h_docs.md)

### `client`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `collecting`

```
/*
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
```

[↑ Back to docs](headers_h_docs.md)

### `const`

```
 */
CURLcode Curl_headers_push(struct Curl_easy *data, const char *header,
                           unsigned char type);
```

[↑ Back to docs](headers_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](headers_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `data`

```
 */
CURLcode Curl_headers_init(struct Curl_easy *data);

```

[↑ Back to docs](headers_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HEADER_H
#define HEADER_CURL_HEADER_H
/***************************************************************************
```

[↑ Back to docs](headers_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_HEADERS_API)

```

[↑ Back to docs](headers_h_docs.md)

### `defines`

```
  int request; /* 0 is the first request, then 1.. 2.. */
  unsigned char type; /* CURLH_* defines */
  char buffer[1]; /* this is the raw header blob...
```

[↑ Back to docs](headers_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `else`

```

#else
#define Curl_headers_init(x) CURLE_OK
```

[↑ Back to docs](headers_h_docs.md)

### `endif`

```
#define Curl_headers_cleanup(x) Curl_nop_stmt
#endif

```

[↑ Back to docs](headers_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_h_docs.md)


## F

### `Free`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `first`

```
  char *value; /* points into 'buffer */
  int request; /* 0 is the first request, then 1.. 2.. */
  unsigned char type; /* CURLH_* defines */
```

[↑ Back to docs](headers_h_docs.md)

### `for`

```
/*
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
```

[↑ Back to docs](headers_h_docs.md)

### `full`

```
/*
 * Curl_headers_push() gets passed a full header to store.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](headers_h_docs.md)


## G

### `gets`

```
/*
 * Curl_headers_push() gets passed a full header to store.
 */
```

[↑ Back to docs](headers_h_docs.md)


## H

### `HEADER_CURL_HEADER_H`

```
#ifndef HEADER_CURL_HEADER_H
#define HEADER_CURL_HEADER_H
```

[↑ Back to docs](headers_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `header`

```

struct Curl_header_store {
  struct Curl_llist_element node;
```

[↑ Back to docs](headers_h_docs.md)

### `headers`

```
 */
CURLcode Curl_headers_init(struct Curl_easy *data);

```

[↑ Back to docs](headers_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](headers_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](headers_h_docs.md)

### `Initialize`

```
/*
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
```

[↑ Back to docs](headers_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HEADER_H
#define HEADER_CURL_HEADER_H
```

[↑ Back to docs](headers_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](headers_h_docs.md)

### `int`

```
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
  char *value; /* points into 'buffer */
```

[↑ Back to docs](headers_h_docs.md)

### `into`

```
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
  char *value; /* points into 'buffer */
```

[↑ Back to docs](headers_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](headers_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](headers_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)

### `memory`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)


## N

### `name`

```
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
  char *value; /* points into 'buffer */
```

[↑ Back to docs](headers_h_docs.md)

### `node`

```
struct Curl_header_store {
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
```

[↑ Back to docs](headers_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](headers_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `passed`

```
/*
 * Curl_headers_push() gets passed a full header to store.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_h_docs.md)

### `points`

```
  struct Curl_llist_element node;
  char *name; /* points into 'buffer' */
  char *value; /* points into 'buffer */
```

[↑ Back to docs](headers_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)


## R

### `raw`

```
  unsigned char type; /* CURLH_* defines */
  char buffer[1]; /* this is the raw header blob */
};
```

[↑ Back to docs](headers_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `request`

```
  char *value; /* points into 'buffer */
  int request; /* 0 is the first request, then 1.. 2.. */
  unsigned char type; /* CURLH_* defines */
```

[↑ Back to docs](headers_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](headers_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `store`

```

struct Curl_header_store {
  struct Curl_llist_element node;
```

[↑ Back to docs](headers_h_docs.md)

### `stored`

```
/*
 * Curl_headers_cleanup(). Free all stored headers and associated memory.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `struct`

```

struct Curl_header_store {
  struct Curl_llist_element node;
```

[↑ Back to docs](headers_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `that`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `then`

```
  char *value; /* points into 'buffer */
  int request; /* 0 is the first request, then 1.. 2.. */
  unsigned char type; /* CURLH_* defines */
```

[↑ Back to docs](headers_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)

### `transfer`

```
/*
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
```

[↑ Back to docs](headers_h_docs.md)

### `type`

```
  int request; /* 0 is the first request, then 1.. 2.. */
  unsigned char type; /* CURLH_* defines */
  char buffer[1]; /* this is the raw header blob...
```

[↑ Back to docs](headers_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](headers_h_docs.md)

### `unsigned`

```
  int request; /* 0 is the first request, then 1.. 2.. */
  unsigned char type; /* CURLH_* defines */
  char buffer[1]; /* this is the raw header blob...
```

[↑ Back to docs](headers_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)


## V

### `value`

```
  char *name; /* points into 'buffer' */
  char *value; /* points into 'buffer */
  int request; /* 0 is the first request, then 1.. 2.. */
```

[↑ Back to docs](headers_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](headers_h_docs.md)

### `Will`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](headers_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](headers_h_docs.md)

### `writer`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)

### `writes`

```
 * Initialize header collecting for a transfer.
 * Will add a client writer that catches CLIENTWRITE_HEADER writes.
 */
```

[↑ Back to docs](headers_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](headers_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](headers_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
