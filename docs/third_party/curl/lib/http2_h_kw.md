# Keywords Index: http2.h

**Source:** `third_party/curl/lib/http2.h`
**Total Keywords:** 126

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_h_docs.md)

### `bool`

```
/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);

```

[↑ Back to docs](http2_h_docs.md)

### `buffer`

```
/*
 * Store nghttp2 version info in this buffer.
 */
```

[↑ Back to docs](http2_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```

#define Curl_http2_request_upgrade(x,y) CURLE_UNSUPPORTED_PROTOCOL
#define Curl_http2_switch(a,b,c)        CURLE_UNSUPPORTED_PROTOCOL
```

[↑ Back to docs](http2_h_docs.md)

### `CURLcode`

```

CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `Curl_cf_is_http2`

```

#define Curl_cf_is_http2(a,b) FALSE
#define Curl_conn_is_http2(a,b,c) FALSE
```

[↑ Back to docs](http2_h_docs.md)

### `Curl_cfilter`

```

CURLcode Curl_http2_switch_at(struct Curl_cfilter *cf, struct Curl_easy *data);

```

[↑ Back to docs](http2_h_docs.md)

### `Curl_cft_nghttp2`

```

extern struct Curl_cftype Curl_cft_nghttp2;

```

[↑ Back to docs](http2_h_docs.md)

### `Curl_cftype`

```

extern struct Curl_cftype Curl_cft_nghttp2;

```

[↑ Back to docs](http2_h_docs.md)

### `Curl_conn_is_http2`

```

bool Curl_conn_is_http2(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](http2_h_docs.md)

### `Curl_easy`

```
CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data);

```

[↑ Back to docs](http2_h_docs.md)

### `Curl_h2_http_1_1_error`

```
/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);

```

[↑ Back to docs](http2_h_docs.md)

### `Curl_http2_may_switch`

```
                        int sockindex);
bool Curl_http2_may_switch(struct Curl_easy *data,
                           struct connectdata *conn,
```

[↑ Back to docs](http2_h_docs.md)

### `Curl_http2_request_upgrade`

```

CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)

### `Curl_http2_switch`

```

CURLcode Curl_http2_switch(struct Curl_easy *data,
                           struct connectdata *conn, int sockindex);
```

[↑ Back to docs](http2_h_docs.md)

### `Curl_http2_switch_at`

```

CURLcode Curl_http2_switch_at(struct Curl_cfilter *cf, struct Curl_easy *data);

```

[↑ Back to docs](http2_h_docs.md)

### `Curl_http2_upgrade`

```

CURLcode Curl_http2_upgrade(struct Curl_easy *data,
                            struct connectdata *conn, int sockindex,
```

[↑ Back to docs](http2_h_docs.md)

### `Curl_http2_ver`

```
 */
void Curl_http2_ver(char *p, size_t len);

```

[↑ Back to docs](http2_h_docs.md)

### `char`

```
 */
void Curl_http2_ver(char *p, size_t len);

```

[↑ Back to docs](http2_h_docs.md)

### `conn`

```

bool Curl_conn_is_http2(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](http2_h_docs.md)

### `connectdata`

```
bool Curl_conn_is_http2(const struct Curl_easy *data,
                        const struct connectdata *conn,
                        int sockindex);
```

[↑ Back to docs](http2_h_docs.md)

### `const`

```

bool Curl_conn_is_http2(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](http2_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http2_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http2_h_docs.md)


## D

### `DEFAULT_MAX_CONCURRENT_STREAMS`

```
   from the peer */
#define DEFAULT_MAX_CONCURRENT_STREAMS 100

```

[↑ Back to docs](http2_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `data`

```
CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data);

```

[↑ Back to docs](http2_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HTTP2_H
#define HEADER_CURL_HTTP2_H
/***************************************************************************
```

[↑ Back to docs](http2_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `dynbuf`

```

CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `else`

```

#else /* USE_NGHTTP2 */

```

[↑ Back to docs](http2_h_docs.md)

### `endif`

```
#define Curl_h2_http_1_1_error(x) 0
#endif

```

[↑ Back to docs](http2_h_docs.md)

### `error`

```

/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `extern`

```

extern struct Curl_cftype Curl_cft_nghttp2;

```

[↑ Back to docs](http2_h_docs.md)


## F

### `FALSE`

```

#define Curl_cf_is_http2(a,b) FALSE
#define Curl_conn_is_http2(a,b,c) FALSE
```

[↑ Back to docs](http2_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `for`

```

/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
```

[↑ Back to docs](http2_h_docs.md)

### `from`

```
/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
#define DEFAULT_MAX_CONCURRENT_STREAMS 100
```

[↑ Back to docs](http2_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http2_h_docs.md)


## G

### `get`

```

/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
```

[↑ Back to docs](http2_h_docs.md)


## H

### `HEADER_CURL_HTTP2_H`

```
#ifndef HEADER_CURL_HTTP2_H
#define HEADER_CURL_HTTP2_H
```

[↑ Back to docs](http2_h_docs.md)

### `HTTP`

```
#ifndef HEADER_CURL_HTTP2_H
#define HEADER_CURL_HTTP2_H
```

[↑ Back to docs](http2_h_docs.md)

### `HTTP_1_1_REQUIRED`

```

/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http2_h_docs.md)

### `ifdef`

```

#ifdef USE_NGHTTP2
#include "http.h"
```

[↑ Back to docs](http2_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HTTP2_H
#define HEADER_CURL_HTTP2_H
```

[↑ Back to docs](http2_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http2_h_docs.md)

### `info`

```
/*
 * Store nghttp2 version info in this buffer.
 */
```

[↑ Back to docs](http2_h_docs.md)

### `int`

```
                        const struct connectdata *conn,
                        int sockindex);
bool Curl_http2_may_switch(struct Curl_easy *data,
```

[↑ Back to docs](http2_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http2_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http2_h_docs.md)

### `len`

```
 */
void Curl_http2_ver(char *p, size_t len);

```

[↑ Back to docs](http2_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)


## M

### `MAX_CONCURRENT_STREAMS`

```

/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
```

[↑ Back to docs](http2_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)


## N

### `nghttp2`

```
/*
 * Store nghttp2 version info in this buffer.
 */
```

[↑ Back to docs](http2_h_docs.md)

### `nread`

```
                            struct connectdata *conn, int sockindex,
                            const char *ptr, size_t nread);

```

[↑ Back to docs](http2_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http2_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `peer`

```
/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
#define DEFAULT_MAX_CONCURRENT_STREAMS 100
```

[↑ Back to docs](http2_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http2_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http2_h_docs.md)

### `ptr`

```
                            struct connectdata *conn, int sockindex,
                            const char *ptr, size_t nread);

```

[↑ Back to docs](http2_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `req`

```

CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)

### `returns`

```

/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http2_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http2_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `Store`

```
/*
 * Store nghttp2 version info in this buffer.
 */
```

[↑ Back to docs](http2_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)

### `setting`

```

/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
```

[↑ Back to docs](http2_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `size_t`

```
 */
void Curl_http2_ver(char *p, size_t len);

```

[↑ Back to docs](http2_h_docs.md)

### `sockindex`

```
                        const struct connectdata *conn,
                        int sockindex);
bool Curl_http2_may_switch(struct Curl_easy *data,
```

[↑ Back to docs](http2_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `stream`

```

/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)

### `struct`

```

CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)

### `true`

```

/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)


## U

### `USE_NGHTTP2`

```

#ifdef USE_NGHTTP2
#include "http.h"
```

[↑ Back to docs](http2_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http2_h_docs.md)

### `until`

```

/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
```

[↑ Back to docs](http2_h_docs.md)

### `updated`

```

/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
```

[↑ Back to docs](http2_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)


## V

### `value`

```

/* value for MAX_CONCURRENT_STREAMS we use until we get an updated setting
   from the peer */
```

[↑ Back to docs](http2_h_docs.md)

### `version`

```
/*
 * Store nghttp2 version info in this buffer.
 */
```

[↑ Back to docs](http2_h_docs.md)

### `void`

```
 */
void Curl_http2_ver(char *p, size_t len);

```

[↑ Back to docs](http2_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_h_docs.md)

### `was`

```

/* returns true if the HTTP/2 stream error was HTTP_1_1_REQUIRED */
bool Curl_h2_http_1_1_error(struct Curl_easy *data);
```

[↑ Back to docs](http2_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http2_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
