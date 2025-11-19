# Keywords Index: http1.h

**Source:** `third_party/curl/lib/http1.h`
**Total Keywords:** 106

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_h_docs.md)

### `bool`

```
  size_t line_len;
  bool done;
};
```

[↑ Back to docs](http1_h_docs.md)

### `buf`

```
#ifndef CURL_DISABLE_HTTP
#include "bufq.h"
#include "http.h"
```

[↑ Back to docs](http1_h_docs.md)

### `buflen`

```
ssize_t Curl_h1_req_parse_read(struct h1_req_parser *parser,
                               const char *buf, size_t buflen,
                          ...
```

[↑ Back to docs](http1_h_docs.md)

### `bufq`

```
#ifndef CURL_DISABLE_HTTP
#include "bufq.h"
#include "http.h"
```

[↑ Back to docs](http1_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP
#include "bufq.h"
```

[↑ Back to docs](http1_h_docs.md)

### `CURLcode`

```
                               const char *scheme_default, int options,
                               CURLcode *err);

```

[↑ Back to docs](http1_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `Curl_h1_req_dprint`

```

CURLcode Curl_h1_req_dprint(const struct httpreq *req,
                            struct dynbuf *dbuf);
```

[↑ Back to docs](http1_h_docs.md)

### `Curl_h1_req_parse_free`

```
void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len);
void Curl_h1_req_parse_free(struct h1_req_parser *parser);

```

[↑ Back to docs](http1_h_docs.md)

### `Curl_h1_req_parse_init`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len);
void Curl_h1_req_parse_free(struct h1_req_parser *parser);
```

[↑ Back to docs](http1_h_docs.md)

### `Curl_h1_req_parse_read`

```

ssize_t Curl_h1_req_parse_read(struct h1_req_parser *parser,
                               const char *buf, size_t buflen,
```

[↑ Back to docs](http1_h_docs.md)

### `Curl_h1_req_write_head`

```

CURLcode Curl_h1_req_write_head(struct httpreq *req, int http_minor,
                                struct dynbuf *dbuf);
```

[↑ Back to docs](http1_h_docs.md)

### `char`

```
  size_t scratch_skip;
  const char *line;
  size_t max_line_len;
```

[↑ Back to docs](http1_h_docs.md)

### `const`

```
  size_t scratch_skip;
  const char *line;
  size_t max_line_len;
```

[↑ Back to docs](http1_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http1_h_docs.md)


## D

### `DYN_HTTP_REQUEST`

```

#define H1_PARSE_DEFAULT_MAX_LINE_LEN   DYN_HTTP_REQUEST

```

[↑ Back to docs](http1_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `dbuf`

```
CURLcode Curl_h1_req_dprint(const struct httpreq *req,
                            struct dynbuf *dbuf);

```

[↑ Back to docs](http1_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HTTP1_H
#define HEADER_CURL_HTTP1_H
/***************************************************************************
```

[↑ Back to docs](http1_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `done`

```
  size_t line_len;
  bool done;
};
```

[↑ Back to docs](http1_h_docs.md)

### `dynbuf`

```
  struct httpreq *req;
  struct dynbuf scratch;
  size_t scratch_skip;
```

[↑ Back to docs](http1_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `endif`

```

#endif /* !CURL_DISABLE_HTTP */
#endif /* HEADER_CURL_HTTP1_H */
```

[↑ Back to docs](http1_h_docs.md)

### `err`

```
                               const char *scheme_default, int options,
                               CURLcode *err);

```

[↑ Back to docs](http1_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http1_h_docs.md)


## H

### `H1_PARSE_DEFAULT_MAX_LINE_LEN`

```

#define H1_PARSE_DEFAULT_MAX_LINE_LEN   DYN_HTTP_REQUEST

```

[↑ Back to docs](http1_h_docs.md)

### `H1_PARSE_OPT_NONE`

```

#define H1_PARSE_OPT_NONE       (0)
#define H1_PARSE_OPT_STRICT     (1 << 0)
```

[↑ Back to docs](http1_h_docs.md)

### `H1_PARSE_OPT_STRICT`

```
#define H1_PARSE_OPT_NONE       (0)
#define H1_PARSE_OPT_STRICT     (1 << 0)

```

[↑ Back to docs](http1_h_docs.md)

### `HEADER_CURL_HTTP1_H`

```
#ifndef HEADER_CURL_HTTP1_H
#define HEADER_CURL_HTTP1_H
```

[↑ Back to docs](http1_h_docs.md)

### `h1_req_parser`

```

struct h1_req_parser {
  struct httpreq *req;
```

[↑ Back to docs](http1_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `http_minor`

```

CURLcode Curl_h1_req_write_head(struct httpreq *req, int http_minor,
                                struct dynbuf *dbuf);
```

[↑ Back to docs](http1_h_docs.md)

### `httpreq`

```
struct h1_req_parser {
  struct httpreq *req;
  struct dynbuf scratch;
```

[↑ Back to docs](http1_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http1_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HTTP1_H
#define HEADER_CURL_HTTP1_H
```

[↑ Back to docs](http1_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http1_h_docs.md)

### `int`

```
                               const char *buf, size_t buflen,
                               const char *scheme_default, int options,
               ...
```

[↑ Back to docs](http1_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http1_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `line`

```
  size_t scratch_skip;
  const char *line;
  size_t max_line_len;
```

[↑ Back to docs](http1_h_docs.md)

### `line_len`

```
  const char *line;
  size_t max_line_len;
  size_t line_len;
```

[↑ Back to docs](http1_h_docs.md)


## M

### `max_line_len`

```
  const char *line;
  size_t max_line_len;
  size_t line_len;
```

[↑ Back to docs](http1_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)

### `options`

```
                               const char *buf, size_t buflen,
                               const char *scheme_default, int options,
               ...
```

[↑ Back to docs](http1_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http1_h_docs.md)

### `parser`

```

struct h1_req_parser {
  struct httpreq *req;
```

[↑ Back to docs](http1_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)

### `req`

```

struct h1_req_parser {
  struct httpreq *req;
```

[↑ Back to docs](http1_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http1_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `scheme_default`

```
                               const char *buf, size_t buflen,
                               const char *scheme_default, int options,
               ...
```

[↑ Back to docs](http1_h_docs.md)

### `scratch`

```
  struct httpreq *req;
  struct dynbuf scratch;
  size_t scratch_skip;
```

[↑ Back to docs](http1_h_docs.md)

### `scratch_skip`

```
  struct dynbuf scratch;
  size_t scratch_skip;
  const char *line;
```

[↑ Back to docs](http1_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)

### `size_t`

```
  struct dynbuf scratch;
  size_t scratch_skip;
  const char *line;
```

[↑ Back to docs](http1_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `ssize_t`

```

ssize_t Curl_h1_req_parse_read(struct h1_req_parser *parser,
                               const char *buf, size_t buflen,
```

[↑ Back to docs](http1_h_docs.md)

### `struct`

```

struct h1_req_parser {
  struct httpreq *req;
```

[↑ Back to docs](http1_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http1_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)


## V

### `void`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len);
void Curl_h1_req_parse_free(struct h1_req_parser *parser);
```

[↑ Back to docs](http1_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
