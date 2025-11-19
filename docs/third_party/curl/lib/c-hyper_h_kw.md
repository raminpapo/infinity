# Keywords Index: c-hyper.h

**Source:** `third_party/curl/lib/c-hyper.h`
**Total Keywords:** 114

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)


## B

### `backend`

```

/* per-transfer data for the Hyper backend */
struct hyptransfer {
```

[↑ Back to docs](c-hyper_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_h_docs.md)

### `buf`

```
size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
size_t Curl_hyper_send(void *userp, hyper...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `buflen`

```
size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
size_t Curl_hyper_send(void *userp, hyper...
```

[↑ Back to docs](c-hyper_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_HYPER)

```

[↑ Back to docs](c-hyper_h_docs.md)

### `CURLcode`

```
                       const uint8_t *buf, size_t buflen);
CURLcode Curl_hyper_stream(struct Curl_easy *data,
                           struct connec...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Curl_easy`

```
struct hyp_io_ctx {
  struct Curl_easy *data;
  int sockindex;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Curl_hyper_done`

```
                           const char *line);
void Curl_hyper_done(struct Curl_easy *);

```

[↑ Back to docs](c-hyper_h_docs.md)

### `Curl_hyper_header`

```

CURLcode Curl_hyper_header(struct Curl_easy *data, hyper_headers *headers,
                           const char *line);
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Curl_hyper_recv`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Curl_hyper_send`

```
                       uint8_t *buf, size_t buflen);
size_t Curl_hyper_send(void *userp, hyper_context *ctx,
                       const uint8_t *buf...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Curl_hyper_stream`

```
                       const uint8_t *buf, size_t buflen);
CURLcode Curl_hyper_stream(struct Curl_easy *data,
                           struct connec...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `char`

```
CURLcode Curl_hyper_header(struct Curl_easy *data, hyper_headers *headers,
                           const char *line);
void Curl_hyper_done(struct C...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `conn`

```
CURLcode Curl_hyper_stream(struct Curl_easy *data,
                           struct connectdata *conn,
                           int *didwhat,
```

[↑ Back to docs](c-hyper_h_docs.md)

### `connectdata`

```
CURLcode Curl_hyper_stream(struct Curl_easy *data,
                           struct connectdata *conn,
                           int *didwhat,
```

[↑ Back to docs](c-hyper_h_docs.md)

### `const`

```
  hyper_waker *read_waker;
  const hyper_executor *exec;
  hyper_waker *send_body_waker;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `ctx`

```

struct hyp_io_ctx {
  struct Curl_easy *data;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](c-hyper_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `data`

```
struct hyp_io_ctx {
  struct Curl_easy *data;
  int sockindex;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HYPER_H
#define HEADER_CURL_HYPER_H
/***************************************************************************
```

[↑ Back to docs](c-hyper_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_HYPER)

```

[↑ Back to docs](c-hyper_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `didwhat`

```
                           struct connectdata *conn,
                           int *didwhat,
                           int select_res);
```

[↑ Back to docs](c-hyper_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `else`

```

#else
#define Curl_hyper_done(x)
```

[↑ Back to docs](c-hyper_h_docs.md)

### `endif`

```

#endif /* !defined(CURL_DISABLE_HTTP) && defined(USE_HYPER) */
#endif /* HEADER_CURL_HYPER_H */
```

[↑ Back to docs](c-hyper_h_docs.md)

### `exec`

```
  hyper_waker *read_waker;
  const hyper_executor *exec;
  hyper_waker *send_body_waker;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `for`

```

/* per-transfer data for the Hyper backend */
struct hyptransfer {
```

[↑ Back to docs](c-hyper_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)


## H

### `HEADER_CURL_HYPER_H`

```
#ifndef HEADER_CURL_HYPER_H
#define HEADER_CURL_HYPER_H
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Hyper`

```

/* per-transfer data for the Hyper backend */
struct hyptransfer {
```

[↑ Back to docs](c-hyper_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `headers`

```

CURLcode Curl_hyper_header(struct Curl_easy *data, hyper_headers *headers,
                           const char *line);
```

[↑ Back to docs](c-hyper_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `hyp_io_ctx`

```

struct hyp_io_ctx {
  struct Curl_easy *data;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `hyper`

```

#include <hyper.h>

```

[↑ Back to docs](c-hyper_h_docs.md)

### `hyper_context`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
```

[↑ Back to docs](c-hyper_h_docs.md)

### `hyper_executor`

```
  hyper_waker *read_waker;
  const hyper_executor *exec;
  hyper_waker *send_body_waker;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `hyper_headers`

```

CURLcode Curl_hyper_header(struct Curl_easy *data, hyper_headers *headers,
                           const char *line);
```

[↑ Back to docs](c-hyper_h_docs.md)

### `hyper_waker`

```
struct hyptransfer {
  hyper_waker *write_waker;
  hyper_waker *read_waker;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `hyptransfer`

```
/* per-transfer data for the Hyper backend */
struct hyptransfer {
  hyper_waker *write_waker;
```

[↑ Back to docs](c-hyper_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HYPER_H
#define HEADER_CURL_HYPER_H
```

[↑ Back to docs](c-hyper_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](c-hyper_h_docs.md)

### `int`

```
  struct Curl_easy *data;
  int sockindex;
};
```

[↑ Back to docs](c-hyper_h_docs.md)

### `io_ctx`

```

struct hyp_io_ctx {
  struct Curl_easy *data;
```

[↑ Back to docs](c-hyper_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `line`

```
CURLcode Curl_hyper_header(struct Curl_easy *data, hyper_headers *headers,
                           const char *line);
void Curl_hyper_done(struct C...
```

[↑ Back to docs](c-hyper_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)


## R

### `read_waker`

```
  hyper_waker *write_waker;
  hyper_waker *read_waker;
  const hyper_executor *exec;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `select_res`

```
                           int *didwhat,
                           int select_res);

```

[↑ Back to docs](c-hyper_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)

### `send_body_waker`

```
  const hyper_executor *exec;
  hyper_waker *send_body_waker;
  struct hyp_io_ctx io_ctx;
```

[↑ Back to docs](c-hyper_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `size_t`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
```

[↑ Back to docs](c-hyper_h_docs.md)

### `sockindex`

```
  struct Curl_easy *data;
  int sockindex;
};
```

[↑ Back to docs](c-hyper_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `struct`

```

struct hyp_io_ctx {
  struct Curl_easy *data;
```

[↑ Back to docs](c-hyper_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `transfer`

```

/* per-transfer data for the Hyper backend */
struct hyptransfer {
```

[↑ Back to docs](c-hyper_h_docs.md)


## U

### `USE_HYPER`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_HYPER)

```

[↑ Back to docs](c-hyper_h_docs.md)

### `uint8_t`

```
size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
size_t Curl_hyper_send(void *userp, hyper...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](c-hyper_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)

### `userp`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
```

[↑ Back to docs](c-hyper_h_docs.md)


## V

### `void`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen);
```

[↑ Back to docs](c-hyper_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_h_docs.md)

### `write_waker`

```
struct hyptransfer {
  hyper_waker *write_waker;
  hyper_waker *read_waker;
```

[↑ Back to docs](c-hyper_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
