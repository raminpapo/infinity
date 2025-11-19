# Keywords Index: vquic.h

**Source:** `third_party/curl/lib/vquic/vquic.h`
**Total Keywords:** 101

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_h_docs.md)

### `bool`

```

bool Curl_conn_is_http3(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](vquic_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `CURLcode`

```

CURLcode Curl_qlogdir(struct Curl_easy *data,
                      unsigned char *scid,
```

[↑ Back to docs](vquic_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_addrinfo`

```
struct connectdata;
struct Curl_addrinfo;

```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_cf_quic_create`

```

CURLcode Curl_cf_quic_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_cfilter`

```
#ifdef USE_HTTP3
struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_cft_http3`

```

extern struct Curl_cftype Curl_cft_http3;

```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_cftype`

```

extern struct Curl_cftype Curl_cft_http3;

```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_conn_is_http3`

```

bool Curl_conn_is_http3(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_conn_may_http3`

```

CURLcode Curl_conn_may_http3(struct Curl_easy *data,
                             const struct connectdata *conn);
```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_easy`

```
struct Curl_cfilter;
struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_qlogdir`

```

CURLcode Curl_qlogdir(struct Curl_easy *data,
                      unsigned char *scid,
```

[↑ Back to docs](vquic_h_docs.md)

### `Curl_quic_ver`

```

void Curl_quic_ver(char *p, size_t len);

```

[↑ Back to docs](vquic_h_docs.md)

### `char`

```

void Curl_quic_ver(char *p, size_t len);

```

[↑ Back to docs](vquic_h_docs.md)

### `conn`

```
struct Curl_easy;
struct connectdata;
struct Curl_addrinfo;
```

[↑ Back to docs](vquic_h_docs.md)

### `connectdata`

```
struct Curl_easy;
struct connectdata;
struct Curl_addrinfo;
```

[↑ Back to docs](vquic_h_docs.md)

### `const`

```
                             struct connectdata *conn,
                             const struct Curl_addrinfo *ai,
                             int t...
```

[↑ Back to docs](vquic_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](vquic_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `data`

```
struct Curl_easy;
struct connectdata;
struct Curl_addrinfo;
```

[↑ Back to docs](vquic_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_VQUIC_QUIC_H
#define HEADER_CURL_VQUIC_QUIC_H
/***************************************************************************
```

[↑ Back to docs](vquic_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `else`

```

#else /* USE_HTTP3 */

```

[↑ Back to docs](vquic_h_docs.md)

### `endif`

```

#endif /* !USE_HTTP3 */

```

[↑ Back to docs](vquic_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `extern`

```

extern struct Curl_cftype Curl_cft_http3;

```

[↑ Back to docs](vquic_h_docs.md)


## F

### `FALSE`

```

#define Curl_conn_is_http3(a,b,c)   FALSE

```

[↑ Back to docs](vquic_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic_h_docs.md)


## H

### `HEADER_CURL_VQUIC_QUIC_H`

```
#ifndef HEADER_CURL_VQUIC_QUIC_H
#define HEADER_CURL_VQUIC_QUIC_H
```

[↑ Back to docs](vquic_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `ifdef`

```

#ifdef USE_HTTP3
struct Curl_cfilter;
```

[↑ Back to docs](vquic_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_VQUIC_QUIC_H
#define HEADER_CURL_VQUIC_QUIC_H
```

[↑ Back to docs](vquic_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](vquic_h_docs.md)

### `int`

```
                      size_t scidlen,
                      int *qlogfdp);

```

[↑ Back to docs](vquic_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `len`

```

void Curl_quic_ver(char *p, size_t len);

```

[↑ Back to docs](vquic_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vquic_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)

### `pcf`

```

CURLcode Curl_cf_quic_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](vquic_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)


## Q

### `qlogfdp`

```
                      size_t scidlen,
                      int *qlogfdp);

```

[↑ Back to docs](vquic_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `scid`

```
CURLcode Curl_qlogdir(struct Curl_easy *data,
                      unsigned char *scid,
                      size_t scidlen,
```

[↑ Back to docs](vquic_h_docs.md)

### `scidlen`

```
                      unsigned char *scid,
                      size_t scidlen,
                      int *qlogfdp);
```

[↑ Back to docs](vquic_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)

### `size_t`

```

void Curl_quic_ver(char *p, size_t len);

```

[↑ Back to docs](vquic_h_docs.md)

### `sockindex`

```
                        const struct connectdata *conn,
                        int sockindex);

```

[↑ Back to docs](vquic_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `struct`

```
#ifdef USE_HTTP3
struct Curl_cfilter;
struct Curl_easy;
```

[↑ Back to docs](vquic_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)

### `transport`

```
                             const struct Curl_addrinfo *ai,
                             int transport);

```

[↑ Back to docs](vquic_h_docs.md)


## U

### `USE_HTTP3`

```

#ifdef USE_HTTP3
struct Curl_cfilter;
```

[↑ Back to docs](vquic_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic_h_docs.md)

### `unsigned`

```
CURLcode Curl_qlogdir(struct Curl_easy *data,
                      unsigned char *scid,
                      size_t scidlen,
```

[↑ Back to docs](vquic_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)


## V

### `void`

```

void Curl_quic_ver(char *p, size_t len);

```

[↑ Back to docs](vquic_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
