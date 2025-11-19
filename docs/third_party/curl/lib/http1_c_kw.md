# Keywords Index: http1.c

**Source:** `third_party/curl/lib/http1.c`
**Total Keywords:** 241

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_c_docs.md)

### `absolute`

```
   * origin-form:     path + optional query
   * absolute-form:   absolute URI
   * authority-form:  host+port for CONNECT
```

[↑ Back to docs](http1_c_docs.md)

### `add`

```
      /* append detected line to scratch to have the complete line */
      *err = Curl_dyn_addn(&parser->scratch, parser->line, parser->line_len);
  ...
```

[↑ Back to docs](http1_c_docs.md)

### `adjustments`

```
      Curl_dyn_reset(&parser->scratch);
      /* last chance adjustments */
    }
```

[↑ Back to docs](http1_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `append`

```
    if(Curl_dyn_len(&parser->scratch)) {
      /* append detected line to scratch to have the complete line */
      *err = Curl_dyn_addn(&parser->scr...
```

[↑ Back to docs](http1_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `asterisk`

```
   * authority-form:  host+port for CONNECT
   * asterisk-form:   '*' for OPTIONS
   *
```

[↑ Back to docs](http1_c_docs.md)

### `authority`

```
{
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
```

[↑ Back to docs](http1_c_docs.md)

### `authority_len`

```
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
  size_t i;
```

[↑ Back to docs](http1_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)


## B

### `backwards`

```

  /* URL may contain spaces so scan backwards */
  for(i = parser->line_len; i > m_len; --i) {
```

[↑ Back to docs](http1_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_c_docs.md)

### `break`

```
      target_len = (hv - target) - 1;
      break;
    }
```

[↑ Back to docs](http1_c_docs.md)

### `buf`

```
static ssize_t detect_line(struct h1_req_parser *parser,
                           const char *buf, const size_t buflen,
                           C...
```

[↑ Back to docs](http1_c_docs.md)

### `buflen`

```
static ssize_t detect_line(struct h1_req_parser *parser,
                           const char *buf, const size_t buflen,
                           C...
```

[↑ Back to docs](http1_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `bytes`

```
    if(!parser->line) {
      /* consumed bytes, but line not complete */
      if(!buflen)
```

[↑ Back to docs](http1_c_docs.md)


## C

### `CONNECT`

```
   * absolute-form:   absolute URI
   * authority-form:  host+port for CONNECT
   * asterisk-form:   '*' for OPTIONS
```

[↑ Back to docs](http1_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `CURLE_AGAIN`

```
  if(!line_end) {
    *err = CURLE_AGAIN;
    return -1;
```

[↑ Back to docs](http1_c_docs.md)

### `CURLE_OK`

```
  }
  return CURLE_OK;
}
```

[↑ Back to docs](http1_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      if(!url) {
        result = CURLE_OUT_OF_MEMORY;
        goto out;
```

[↑ Back to docs](http1_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
      else if(options & H1_PARSE_OPT_STRICT)
        return CURLE_URL_MALFORMAT;
    }
```

[↑ Back to docs](http1_c_docs.md)

### `CURLU`

```
  size_t i;
  CURLU *url = NULL;
  CURLcode result = CURLE_URL_MALFORMAT; /* Use this as default fail */
```

[↑ Back to docs](http1_c_docs.md)

### `CURLUPART_URL`

```
        url_options |= CURLU_ALLOW_SPACE;
      uc = curl_url_set(url, CURLUPART_URL, tmp, url_options);
      if(uc) {
```

[↑ Back to docs](http1_c_docs.md)

### `CURLU_ALLOW_SPACE`

```
      if(!(options & H1_PARSE_OPT_STRICT))
        url_options |= CURLU_ALLOW_SPACE;
      uc = curl_url_set(url, CURLUPART_URL, tmp, url_options);
```

[↑ Back to docs](http1_c_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
      }
      url_options = (CURLU_NON_SUPPORT_SCHEME|
                     CURLU_PATH_AS_IS|
```

[↑ Back to docs](http1_c_docs.md)

### `CURLU_NO_DEFAULT_PORT`

```
                     CURLU_PATH_AS_IS|
                     CURLU_NO_DEFAULT_PORT);
      if(!(options & H1_PARSE_OPT_STRICT))
```

[↑ Back to docs](http1_c_docs.md)

### `CURLU_PATH_AS_IS`

```
      url_options = (CURLU_NON_SUPPORT_SCHEME|
                     CURLU_PATH_AS_IS|
                     CURLU_NO_DEFAULT_PORT);
```

[↑ Back to docs](http1_c_docs.md)

### `CURLUcode`

```
    /* origin-form OR absolute-form */
    CURLUcode uc;
    char tmp[H1_MAX_URL_LEN];
```

[↑ Back to docs](http1_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http1_c_docs.md)

### `CURLcode`

```

static CURLcode trim_line(struct h1_req_parser *parser, int options)
{
```

[↑ Back to docs](http1_c_docs.md)

### `Consume`

```

    /* Consume this line */
    nread += (size_t)n;
```

[↑ Back to docs](http1_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dyn_addf`

```

  result = Curl_dyn_addf(dbuf, "%s %s%s%s%s HTTP/1.%d\r\n",
                         req->method,
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dyn_addn`

```
      /* append detected line to scratch to have the complete line */
      *err = Curl_dyn_addn(&parser->scratch, parser->line, parser->line_len);
  ...
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dyn_free`

```
    Curl_http_req_free(parser->req);
    Curl_dyn_free(&parser->scratch);
    parser->req = NULL;
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dyn_init`

```
  parser->max_line_len = max_line_len;
  Curl_dyn_init(&parser->scratch, max_line_len);
}
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dyn_len`

```
  if(nread >= 0) {
    if(Curl_dyn_len(&parser->scratch)) {
      /* append detected line to scratch to have the complete line */
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dyn_ptr`

```
        return -1;
      parser->line = Curl_dyn_ptr(&parser->scratch);
      parser->line_len = Curl_dyn_len(&parser->scratch);
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dyn_reset`

```
    parser->line_len = 0;
    Curl_dyn_reset(&parser->scratch);
  }
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dynhds_h1_add_line`

```
    else {
      *err = Curl_dynhds_h1_add_line(&parser->req->headers,
                                     parser->line, parser->line_len);
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_dynhds_h1_dprint`

```

  result = Curl_dynhds_h1_dprint(&req->headers, dbuf);
  if(result)
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_h1_req_parse_free`

```

void Curl_h1_req_parse_free(struct h1_req_parser *parser)
{
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_h1_req_parse_init`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_h1_req_parse_read`

```

ssize_t Curl_h1_req_parse_read(struct h1_req_parser *parser,
                               const char *buf, size_t buflen,
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_h1_req_write_head`

```

CURLcode Curl_h1_req_write_head(struct httpreq *req, int http_minor,
                                struct dynbuf *dbuf)
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_http_req_free`

```
  if(parser) {
    Curl_http_req_free(parser->req);
    Curl_dyn_free(&parser->scratch);
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_http_req_make`

```
  if(url) {
    result = Curl_http_req_make2(&parser->req, m, m_len, url, scheme_default);
  }
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_http_req_make2`

```
  if(url) {
    result = Curl_http_req_make2(&parser->req, m, m_len, url, scheme_default);
  }
```

[↑ Back to docs](http1_c_docs.md)

### `Curl_is_absolute_url`

```
    /* See if treating TARGET as an absolute URL makes sense */
    if(Curl_is_absolute_url(tmp, NULL, 0, FALSE)) {
      unsigned int url_options;
```

[↑ Back to docs](http1_c_docs.md)

### `can`

```

  /* URL may contain spaces so scan backwards */
  for(i = parser->line_len; i > m_len; --i) {
```

[↑ Back to docs](http1_c_docs.md)

### `chance`

```
      Curl_dyn_reset(&parser->scratch);
      /* last chance adjustments */
    }
```

[↑ Back to docs](http1_c_docs.md)

### `char`

```
static ssize_t detect_line(struct h1_req_parser *parser,
                           const char *buf, const size_t buflen,
                           C...
```

[↑ Back to docs](http1_c_docs.md)

### `check`

```

  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
```

[↑ Back to docs](http1_c_docs.md)

### `complete`

```
    if(Curl_dyn_len(&parser->scratch)) {
      /* append detected line to scratch to have the complete line */
      *err = Curl_dyn_addn(&parser->scr...
```

[↑ Back to docs](http1_c_docs.md)

### `conformity`

```

  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
```

[↑ Back to docs](http1_c_docs.md)

### `const`

```
static ssize_t detect_line(struct h1_req_parser *parser,
                           const char *buf, const size_t buflen,
                           C...
```

[↑ Back to docs](http1_c_docs.md)

### `consumed`

```
    if(!parser->line) {
      /* consumed bytes, but line not complete */
      if(!buflen)
```

[↑ Back to docs](http1_c_docs.md)

### `contain`

```

  /* URL may contain spaces so scan backwards */
  for(i = parser->line_len; i > m_len; --i) {
```

[↑ Back to docs](http1_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http1_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http1_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http1_c_docs.md)

### `curl_url`

```

      url = curl_url();
      if(!url) {
```

[↑ Back to docs](http1_c_docs.md)

### `curl_url_cleanup`

```
out:
  curl_url_cleanup(url);
  return result;
```

[↑ Back to docs](http1_c_docs.md)

### `curl_url_set`

```
        url_options |= CURLU_ALLOW_SPACE;
      uc = curl_url_set(url, CURLUPART_URL, tmp, url_options);
      if(uc) {
```

[↑ Back to docs](http1_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(parser->line);
  if(parser->line_len) {
```

[↑ Back to docs](http1_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `dbuf`

```
CURLcode Curl_h1_req_write_head(struct httpreq *req, int http_minor,
                                struct dynbuf *dbuf)
{
```

[↑ Back to docs](http1_c_docs.md)

### `default`

```
static CURLcode start_req(struct h1_req_parser *parser,
                          const char *scheme_default, int options)
{
```

[↑ Back to docs](http1_c_docs.md)

### `define`

```

#define H1_MAX_URL_LEN   (8*1024)

```

[↑ Back to docs](http1_c_docs.md)

### `derive`

```
   *
   * from TARGET, we derive `scheme` `authority` `path`
   * origin-form            --        --          TARGET
```

[↑ Back to docs](http1_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `detect_line`

```

static ssize_t detect_line(struct h1_req_parser *parser,
                           const char *buf, const size_t buflen,
```

[↑ Back to docs](http1_c_docs.md)

### `detected`

```
    if(Curl_dyn_len(&parser->scratch)) {
      /* append detected line to scratch to have the complete line */
      *err = Curl_dyn_addn(&parser->scr...
```

[↑ Back to docs](http1_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `done`

```
    parser->req = NULL;
    parser->done = FALSE;
  }
```

[↑ Back to docs](http1_c_docs.md)

### `dynbuf`

```
CURLcode Curl_h1_req_write_head(struct httpreq *req, int http_minor,
                                struct dynbuf *dbuf)
{
```

[↑ Back to docs](http1_c_docs.md)


## E

### `earlier`

```
    if(!url && (options & H1_PARSE_OPT_STRICT)) {
      /* we should have an absolute URL or have seen `/` earlier */
      goto out;
```

[↑ Back to docs](http1_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `else`

```
        --parser->line_len;
      else if(options & H1_PARSE_OPT_STRICT)
        return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](http1_c_docs.md)

### `empty`

```
  }
  /* no SPACE found or empty TARGET or empty HTTP_VERSION */
  if(!target_len || !hv_len)
```

[↑ Back to docs](http1_c_docs.md)

### `end`

```
{
  const char  *line_end;

```

[↑ Back to docs](http1_c_docs.md)

### `endif`

```

#endif /* !CURL_DISABLE_HTTP */

```

[↑ Back to docs](http1_c_docs.md)

### `err`

```
                           const char *buf, const size_t buflen,
                           CURLcode *err)
{
```

[↑ Back to docs](http1_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_c_docs.md)


## F

### `FALSE`

```
    parser->req = NULL;
    parser->done = FALSE;
  }
```

[↑ Back to docs](http1_c_docs.md)

### `fail`

```
  CURLU *url = NULL;
  CURLcode result = CURLE_URL_MALFORMAT; /* Use this as default fail */

```

[↑ Back to docs](http1_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http1_c_docs.md)

### `finished`

```
    else if(parser->line_len == 0) {
      /* last, empty line, we are finished */
      if(!parser->req) {
```

[↑ Back to docs](http1_c_docs.md)

### `for`

```
  /* URL may contain spaces so scan backwards */
  for(i = parser->line_len; i > m_len; --i) {
    if(parser->line[i] == ' ') {
```

[↑ Back to docs](http1_c_docs.md)

### `form`

```

  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
```

[↑ Back to docs](http1_c_docs.md)

### `found`

```
  }
  /* no SPACE found or empty TARGET or empty HTTP_VERSION */
  if(!target_len || !hv_len)
```

[↑ Back to docs](http1_c_docs.md)

### `from`

```
   *
   * from TARGET, we derive `scheme` `authority` `path`
   * origin-form            --        --          TARGET
```

[↑ Back to docs](http1_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http1_c_docs.md)


## G

### `goto`

```
  if(!p || p == parser->line)
    goto out;

```

[↑ Back to docs](http1_c_docs.md)


## H

### `H1_MAX_URL_LEN`

```

#define H1_MAX_URL_LEN   (8*1024)

```

[↑ Back to docs](http1_c_docs.md)

### `H1_PARSE_OPT_STRICT`

```
        --parser->line_len;
      else if(options & H1_PARSE_OPT_STRICT)
        return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](http1_c_docs.md)

### `HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http1_c_docs.md)

### `HTTP_VERSION`

```
  DEBUGASSERT(!parser->req);
  /* line must match: "METHOD TARGET HTTP_VERSION" */
  p = memchr(parser->line, ' ', parser->line_len);
```

[↑ Back to docs](http1_c_docs.md)

### `h1_req_parser`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `headers`

```
    else {
      *err = Curl_dynhds_h1_add_line(&parser->req->headers,
                                     parser->line, parser->line_len);
```

[↑ Back to docs](http1_c_docs.md)

### `host`

```
   * absolute-form:   absolute URI
   * authority-form:  host+port for CONNECT
   * asterisk-form:   '*' for OPTIONS
```

[↑ Back to docs](http1_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `http1`

```
#include "http.h"
#include "http1.h"
#include "urlapi-int.h"
```

[↑ Back to docs](http1_c_docs.md)

### `http_minor`

```

CURLcode Curl_h1_req_write_head(struct httpreq *req, int http_minor,
                                struct dynbuf *dbuf)
```

[↑ Back to docs](http1_c_docs.md)

### `httpreq`

```

CURLcode Curl_h1_req_write_head(struct httpreq *req, int http_minor,
                                struct dynbuf *dbuf)
```

[↑ Back to docs](http1_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `hv_len`

```
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
  size_t i;
```

[↑ Back to docs](http1_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http1_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http1_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http1_c_docs.md)

### `int`

```
#include "http1.h"
#include "urlapi-int.h"

```

[↑ Back to docs](http1_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http1_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http1_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http1_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `line`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `line_end`

```
{
  const char  *line_end;

```

[↑ Back to docs](http1_c_docs.md)

### `line_len`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)


## M

### `METHOD`

```
  DEBUGASSERT(!parser->req);
  /* line must match: "METHOD TARGET HTTP_VERSION" */
  p = memchr(parser->line, ' ', parser->line_len);
```

[↑ Back to docs](http1_c_docs.md)

### `m_len`

```
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
  size_t i;
```

[↑ Back to docs](http1_c_docs.md)

### `makes`

```
    tmp[target_len] = '\0';
    /* See if treating TARGET as an absolute URL makes sense */
    if(Curl_is_absolute_url(tmp, NULL, 0, FALSE)) {
```

[↑ Back to docs](http1_c_docs.md)

### `match`

```
  DEBUGASSERT(!parser->req);
  /* line must match: "METHOD TARGET HTTP_VERSION" */
  p = memchr(parser->line, ' ', parser->line_len);
```

[↑ Back to docs](http1_c_docs.md)

### `max_line_len`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `memchr`

```
  DEBUGASSERT(!parser->line);
  line_end = memchr(buf, '\n', buflen);
  if(!line_end) {
```

[↑ Back to docs](http1_c_docs.md)

### `memcpy`

```
      goto out;
    memcpy(tmp, target, target_len);
    tmp[target_len] = '\0';
```

[↑ Back to docs](http1_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](http1_c_docs.md)

### `memset`

```
{
  memset(parser, 0, sizeof(*parser));
  parser->max_line_len = max_line_len;
```

[↑ Back to docs](http1_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `method`

```
  result = Curl_dyn_addf(dbuf, "%s %s%s%s%s HTTP/1.%d\r\n",
                         req->method,
                         req->scheme? req->scheme : ...
```

[↑ Back to docs](http1_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `must`

```
  DEBUGASSERT(!parser->req);
  /* line must match: "METHOD TARGET HTTP_VERSION" */
  p = memchr(parser->line, ' ', parser->line_len);
```

[↑ Back to docs](http1_c_docs.md)


## N

### `NULL`

```
    Curl_dyn_free(&parser->scratch);
    parser->req = NULL;
    parser->done = FALSE;
```

[↑ Back to docs](http1_c_docs.md)

### `next_line`

```

static ssize_t next_line(struct h1_req_parser *parser,
                         const char *buf, const size_t buflen, int options,
```

[↑ Back to docs](http1_c_docs.md)

### `not`

```

  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
```

[↑ Back to docs](http1_c_docs.md)

### `nread`

```
{
  ssize_t nread = 0;

```

[↑ Back to docs](http1_c_docs.md)


## O

### `OPTIONS`

```
   * authority-form:  host+port for CONNECT
   * asterisk-form:   '*' for OPTIONS
   *
```

[↑ Back to docs](http1_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `option`

```

static CURLcode trim_line(struct h1_req_parser *parser, int options)
{
```

[↑ Back to docs](http1_c_docs.md)

### `optional`

```
  /* The TARGET can be (rfc 9112, ch. 3.2):
   * origin-form:     path + optional query
   * absolute-form:   absolute URI
```

[↑ Back to docs](http1_c_docs.md)

### `options`

```

static CURLcode trim_line(struct h1_req_parser *parser, int options)
{
```

[↑ Back to docs](http1_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http1_c_docs.md)

### `origin`

```
  /* The TARGET can be (rfc 9112, ch. 3.2):
   * origin-form:     path + optional query
   * absolute-form:   absolute URI
```

[↑ Back to docs](http1_c_docs.md)

### `our`

```
  else if(*err == CURLE_AGAIN) {
    /* no line end in `buf`, add it to our scratch */
    *err = Curl_dyn_addn(&parser->scratch, (const unsigned char...
```

[↑ Back to docs](http1_c_docs.md)

### `out`

```
  if(!p || p == parser->line)
    goto out;

```

[↑ Back to docs](http1_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http1_c_docs.md)

### `parser`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `path`

```
{
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
```

[↑ Back to docs](http1_c_docs.md)

### `path_len`

```
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
  size_t i;
```

[↑ Back to docs](http1_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_c_docs.md)

### `port`

```
   * absolute-form:   absolute URI
   * authority-form:  host+port for CONNECT
   * asterisk-form:   '*' for OPTIONS
```

[↑ Back to docs](http1_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)


## Q

### `query`

```
  /* The TARGET can be (rfc 9112, ch. 3.2):
   * origin-form:     path + optional query
   * absolute-form:   absolute URI
```

[↑ Back to docs](http1_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `req`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `result`

```
  CURLU *url = NULL;
  CURLcode result = CURLE_URL_MALFORMAT; /* Use this as default fail */

```

[↑ Back to docs](http1_c_docs.md)

### `return`

```
      else if(options & H1_PARSE_OPT_STRICT)
        return CURLE_URL_MALFORMAT;
    }
```

[↑ Back to docs](http1_c_docs.md)

### `rfc`

```

  /* The TARGET can be (rfc 9112, ch. 3.2):
   * origin-form:     path + optional query
```

[↑ Back to docs](http1_c_docs.md)


## S

### `SPACE`

```
  }
  /* no SPACE found or empty TARGET or empty HTTP_VERSION */
  if(!target_len || !hv_len)
```

[↑ Back to docs](http1_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http1_c_docs.md)

### `STRCONST`

```

  result = Curl_dyn_addn(dbuf, STRCONST("\r\n"));

```

[↑ Back to docs](http1_c_docs.md)

### `STRICT`

```
        --parser->line_len;
      else if(options & H1_PARSE_OPT_STRICT)
        return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](http1_c_docs.md)

### `See`

```
    tmp[target_len] = '\0';
    /* See if treating TARGET as an absolute URL makes sense */
    if(Curl_is_absolute_url(tmp, NULL, 0, FALSE)) {
```

[↑ Back to docs](http1_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `scan`

```

  /* URL may contain spaces so scan backwards */
  for(i = parser->line_len; i > m_len; --i) {
```

[↑ Back to docs](http1_c_docs.md)

### `scheme`

```
static CURLcode start_req(struct h1_req_parser *parser,
                          const char *scheme_default, int options)
{
```

[↑ Back to docs](http1_c_docs.md)

### `scheme_default`

```
static CURLcode start_req(struct h1_req_parser *parser,
                          const char *scheme_default, int options)
{
```

[↑ Back to docs](http1_c_docs.md)

### `scheme_len`

```
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
  size_t i;
```

[↑ Back to docs](http1_c_docs.md)

### `scratch`

```
  parser->max_line_len = max_line_len;
  Curl_dyn_init(&parser->scratch, max_line_len);
}
```

[↑ Back to docs](http1_c_docs.md)

### `see`

```

    /* default, unless we see an absolute URL */
    path = target;
```

[↑ Back to docs](http1_c_docs.md)

### `seen`

```
    if(!url && (options & H1_PARSE_OPT_STRICT)) {
      /* we should have an absolute URL or have seen `/` earlier */
      goto out;
```

[↑ Back to docs](http1_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `sense`

```
    tmp[target_len] = '\0';
    /* See if treating TARGET as an absolute URL makes sense */
    if(Curl_is_absolute_url(tmp, NULL, 0, FALSE)) {
```

[↑ Back to docs](http1_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `size_t`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `sizeof`

```
{
  memset(parser, 0, sizeof(*parser));
  parser->max_line_len = max_line_len;
```

[↑ Back to docs](http1_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `spaces`

```

  /* URL may contain spaces so scan backwards */
  for(i = parser->line_len; i > m_len; --i) {
```

[↑ Back to docs](http1_c_docs.md)

### `ssize_t`

```

static ssize_t detect_line(struct h1_req_parser *parser,
                           const char *buf, const size_t buflen,
```

[↑ Back to docs](http1_c_docs.md)

### `start_req`

```

static CURLcode start_req(struct h1_req_parser *parser,
                          const char *scheme_default, int options)
```

[↑ Back to docs](http1_c_docs.md)

### `static`

```

static CURLcode trim_line(struct h1_req_parser *parser, int options)
{
```

[↑ Back to docs](http1_c_docs.md)

### `strlen`

```
      scheme = scheme_default;
      scheme_len = strlen(scheme_default);
    }
```

[↑ Back to docs](http1_c_docs.md)

### `strncmp`

```
  }
  else if(!strncmp("CONNECT", m, m_len)) {
    /* authority-form */
```

[↑ Back to docs](http1_c_docs.md)

### `struct`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)

### `supplied`

```
  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
  (void)hv;
```

[↑ Back to docs](http1_c_docs.md)


## T

### `TARGET`

```
  DEBUGASSERT(!parser->req);
  /* line must match: "METHOD TARGET HTTP_VERSION" */
  p = memchr(parser->line, ' ', parser->line_len);
```

[↑ Back to docs](http1_c_docs.md)

### `TODO`

```

  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
```

[↑ Back to docs](http1_c_docs.md)

### `TRUE`

```
      }
      parser->done = TRUE;
      Curl_dyn_reset(&parser->scratch);
```

[↑ Back to docs](http1_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `target`

```
{
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
```

[↑ Back to docs](http1_c_docs.md)

### `target_len`

```
  const char  *p, *m, *target, *hv, *scheme, *authority, *path;
  size_t m_len, target_len, hv_len, scheme_len, authority_len, path_len;
  size_t i;
```

[↑ Back to docs](http1_c_docs.md)

### `termination`

```

    /* URL parser wants 0-termination */
    if(target_len >= sizeof(tmp))
```

[↑ Back to docs](http1_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `that`

```
  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
  (void)hv;
```

[↑ Back to docs](http1_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)

### `tmp`

```
    CURLUcode uc;
    char tmp[H1_MAX_URL_LEN];

```

[↑ Back to docs](http1_c_docs.md)

### `treating`

```
    tmp[target_len] = '\0';
    /* See if treating TARGET as an absolute URL makes sense */
    if(Curl_is_absolute_url(tmp, NULL, 0, FALSE)) {
```

[↑ Back to docs](http1_c_docs.md)

### `trim_line`

```

static CURLcode trim_line(struct h1_req_parser *parser, int options)
{
```

[↑ Back to docs](http1_c_docs.md)


## U

### `URI`

```
   * origin-form:     path + optional query
   * absolute-form:   absolute URI
   * authority-form:  host+port for CONNECT
```

[↑ Back to docs](http1_c_docs.md)

### `URL`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http1_c_docs.md)

### `Use`

```
  CURLU *url = NULL;
  CURLcode result = CURLE_URL_MALFORMAT; /* Use this as default fail */

```

[↑ Back to docs](http1_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `unless`

```

    /* default, unless we see an absolute URL */
    path = target;
```

[↑ Back to docs](http1_c_docs.md)

### `unsigned`

```
    /* no line end in `buf`, add it to our scratch */
    *err = Curl_dyn_addn(&parser->scratch, (const unsigned char *)buf, buflen);
    nread = (*er...
```

[↑ Back to docs](http1_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http1_c_docs.md)

### `url_options`

```
    if(Curl_is_absolute_url(tmp, NULL, 0, FALSE)) {
      unsigned int url_options;

```

[↑ Back to docs](http1_c_docs.md)

### `urlapi`

```
#include "http1.h"
#include "urlapi-int.h"

```

[↑ Back to docs](http1_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](http1_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)


## V

### `void`

```

void Curl_h1_req_parse_init(struct h1_req_parser *parser, size_t max_line_len)
{
```

[↑ Back to docs](http1_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http1_c_docs.md)

### `wants`

```

    /* URL parser wants 0-termination */
    if(target_len >= sizeof(tmp))
```

[↑ Back to docs](http1_c_docs.md)

### `when`

```
  /* TODO: we do not check HTTP_VERSION for conformity, should
   + do that when STRICT option is supplied. */
  (void)hv;
```

[↑ Back to docs](http1_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http1_c_docs.md)

### `while`

```
  *err = CURLE_OK;
  while(!parser->done) {
    n = next_line(parser, buf, buflen, options, err);
```

[↑ Back to docs](http1_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http1_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http1_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http1_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
