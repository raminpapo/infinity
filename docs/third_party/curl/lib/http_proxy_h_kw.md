# Keywords Index: http_proxy.h

**Source:** `third_party/curl/lib/http_proxy.h`
**Total Keywords:** 105

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_h_docs.md)

### `bool`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip);

```

[↑ Back to docs](http_proxy_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `CURLPROXY_HTTPS`

```

#define IS_HTTPS_PROXY(t) (((t) == CURLPROXY_HTTPS) ||  \
                           ((t) == CURLPROXY_HTTPS2))
```

[↑ Back to docs](http_proxy_h_docs.md)

### `CURLPROXY_HTTPS2`

```
#define IS_HTTPS_PROXY(t) (((t) == CURLPROXY_HTTPS) ||  \
                           ((t) == CURLPROXY_HTTPS2))

```

[↑ Back to docs](http_proxy_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](http_proxy_h_docs.md)

### `CURL_DISABLE_PROXY`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](http_proxy_h_docs.md)

### `CURLcode`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_cf_http_proxy_get_host`

```

void Curl_cf_http_proxy_get_host(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_cf_http_proxy_insert_after`

```

CURLcode Curl_cf_http_proxy_insert_after(struct Curl_cfilter *cf_at,
                                         struct Curl_easy *data);
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_cfilter`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_cft_http_proxy`

```

extern struct Curl_cftype Curl_cft_http_proxy;

```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_cftype`

```

extern struct Curl_cftype Curl_cft_http_proxy;

```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_easy`

```
                                        struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
                     ...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_http_proxy_create_CONNECT`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Curl_http_proxy_get_destination`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `cf_at`

```

CURLcode Curl_cf_http_proxy_insert_after(struct Curl_cfilter *cf_at,
                                         struct Curl_easy *data);
```

[↑ Back to docs](http_proxy_h_docs.md)

### `char`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `const`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_proxy_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Default`

```

/* Default proxy timeout in milliseconds */
#define PROXY_TIMEOUT (3600*1000)
```

[↑ Back to docs](http_proxy_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `data`

```

#include "urldata.h"

```

[↑ Back to docs](http_proxy_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HTTP_PROXY_H
#define HEADER_CURL_HTTP_PROXY_H
/***************************************************************************
```

[↑ Back to docs](http_proxy_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](http_proxy_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `endif`

```

#endif /* !CURL_DISABLE_PROXY  && !CURL_DISABLE_HTTP */

```

[↑ Back to docs](http_proxy_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `extern`

```

extern struct Curl_cftype Curl_cft_http_proxy;

```

[↑ Back to docs](http_proxy_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)


## H

### `HEADER_CURL_HTTP_PROXY_H`

```
#ifndef HEADER_CURL_HTTP_PROXY_H
#define HEADER_CURL_HTTP_PROXY_H
```

[↑ Back to docs](http_proxy_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `http_version_major`

```
                                        struct Curl_easy *data,
                                        int http_version_major);

```

[↑ Back to docs](http_proxy_h_docs.md)

### `httpreq`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)


## I

### `IS_HTTPS_PROXY`

```

#define IS_HTTPS_PROXY(t) (((t) == CURLPROXY_HTTPS) ||  \
                           ((t) == CURLPROXY_HTTPS2))
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HTTP_PROXY_H
#define HEADER_CURL_HTTP_PROXY_H
```

[↑ Back to docs](http_proxy_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_proxy_h_docs.md)

### `int`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip);

```

[↑ Back to docs](http_proxy_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)

### `milliseconds`

```

/* Default proxy timeout in milliseconds */
#define PROXY_TIMEOUT (3600*1000)
```

[↑ Back to docs](http_proxy_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)


## P

### `PROXY_TIMEOUT`

```
/* Default proxy timeout in milliseconds */
#define PROXY_TIMEOUT (3600*1000)

```

[↑ Back to docs](http_proxy_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `pdisplay_host`

```
                                 const char **phost,
                                 const char **pdisplay_host,
                                 int...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `phost`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `phostname`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `pipv6_ip`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip);

```

[↑ Back to docs](http_proxy_h_docs.md)

### `pport`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip);

```

[↑ Back to docs](http_proxy_h_docs.md)

### `preq`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `proxy`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `struct`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)

### `timeout`

```

/* Default proxy timeout in milliseconds */
#define PROXY_TIMEOUT (3600*1000)
```

[↑ Back to docs](http_proxy_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_proxy_h_docs.md)

### `urldata`

```

#include "urldata.h"

```

[↑ Back to docs](http_proxy_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)


## V

### `void`

```

void Curl_cf_http_proxy_get_host(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](http_proxy_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
