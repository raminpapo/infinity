# Keywords Index: cf-https-connect.h

**Source:** `third_party/curl/lib/cf-https-connect.h`
**Total Keywords:** 92

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `bool`

```
                                  const struct Curl_dns_entry *remotehost,
                                  bool try_h3, bool try_h21);

```

[↑ Back to docs](cf-https-connect_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)

```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `CURLcode`

```

CURLcode Curl_cf_http_connect_add(struct Curl_easy *data,
                                  struct connectdata *conn,
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_cf_http_connect_add`

```

CURLcode Curl_cf_http_connect_add(struct Curl_easy *data,
                                  struct connectdata *conn,
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_cf_http_connect_insert_after`

```
CURLcode
Curl_cf_http_connect_insert_after(struct Curl_cfilter *cf_at,
                                  struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_cf_https_setup`

```

CURLcode Curl_cf_https_setup(struct Curl_easy *data,
                             struct connectdata *conn,
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_cfilter`

```

struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_cft_http_connect`

```

extern struct Curl_cftype Curl_cft_http_connect;

```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_cftype`

```
struct connectdata;
struct Curl_cftype;
struct Curl_dns_entry;
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_dns_entry`

```
struct Curl_cftype;
struct Curl_dns_entry;

```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Curl_easy`

```
struct Curl_cfilter;
struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `cf_at`

```
CURLcode
Curl_cf_http_connect_insert_after(struct Curl_cfilter *cf_at,
                                  struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `conn`

```
struct Curl_easy;
struct connectdata;
struct Curl_cftype;
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `connectdata`

```
struct Curl_easy;
struct connectdata;
struct Curl_cftype;
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `const`

```
                                  int sockindex,
                                  const struct Curl_dns_entry *remotehost,
                          ...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cf-https-connect_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `data`

```
struct Curl_easy;
struct connectdata;
struct Curl_cftype;
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_CF_HTTP_H
#define HEADER_CURL_CF_HTTP_H
/***************************************************************************
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)

```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `endif`

```

#endif /* !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER) */
#endif /* HEADER_CURL_CF_HTTP_H */
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `extern`

```

extern struct Curl_cftype Curl_cft_http_connect;

```

[↑ Back to docs](cf-https-connect_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## H

### `HEADER_CURL_CF_HTTP_H`

```
#ifndef HEADER_CURL_CF_HTTP_H
#define HEADER_CURL_CF_HTTP_H
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_CF_HTTP_H
#define HEADER_CURL_CF_HTTP_H
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `int`

```
                                  struct connectdata *conn,
                                  int sockindex,
                                  const s...
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `remotehost`

```
                                  int sockindex,
                                  const struct Curl_dns_entry *remotehost,
                          ...
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `sockindex`

```
                                  struct connectdata *conn,
                                  int sockindex,
                                  const s...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `struct`

```

struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `try_h21`

```
                                  const struct Curl_dns_entry *remotehost,
                                  bool try_h3, bool try_h21);

```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `try_h3`

```
                                  const struct Curl_dns_entry *remotehost,
                                  bool try_h3, bool try_h21);

```

[↑ Back to docs](cf-https-connect_h_docs.md)


## U

### `USE_HYPER`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)

```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
