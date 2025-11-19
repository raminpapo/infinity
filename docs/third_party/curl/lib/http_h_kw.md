# Keywords Index: http.h

**Source:** `third_party/curl/lib/http.h`
**Total Keywords:** 368

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_h_docs.md)

### `All`

```
/**
 * All about a core HTTP request, excluding body and trailers
 */
```

[↑ Back to docs](http_h_docs.md)

### `Applies`

```
 *
 * Applies the following transformations:
 * - if `authority` is set, any "Host" header is removed.
```

[↑ Back to docs](http_h_docs.md)

### `a_len`

```
                            const char *scheme, size_t s_len,
                            const char *authority, size_t a_len,
                       ...
```

[↑ Back to docs](http_h_docs.md)

### `about`

```
 *
 * @param data all information about the current transfer
 * @param conn all information about the current connection
```

[↑ Back to docs](http_h_docs.md)

### `account`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)

### `actively`

```
/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
 ...
```

[↑ Back to docs](http_h_docs.md)

### `add`

```

CURLcode Curl_add_timecondition(struct Curl_easy *data,
#ifndef USE_HYPER
```

[↑ Back to docs](http_h_docs.md)

### `afforded`

```
   will always be unconditionally sent and thus it may not be larger than can
   always be afforded to send twice.

```

[↑ Back to docs](http_h_docs.md)

### `all`

```
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
  HTTPREQ_POST_MIME, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `allows`

```
/* MAX_HTTP_RESP_HEADER_SIZE is the maximum size of all response headers
   combined that libcurl allows for a single HTTP response, any HTTP
   versi...
```

[↑ Back to docs](http_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `always`

```
   if the server rejects the POST due for authentication reasons, this data
   will always be unconditionally sent and thus it may not be larger than ...
```

[↑ Back to docs](http_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `any`

```
/* MAX_HTTP_RESP_HEADER_SIZE is the maximum size of all response headers
   combined that libcurl allows for a single HTTP response, any HTTP
   versi...
```

[↑ Back to docs](http_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `auth`

```
/* These functions are in http.c */
CURLcode Curl_http_input_auth(struct Curl_easy *data, bool proxy,
                              const char *auth);
```

[↑ Back to docs](http_h_docs.md)

### `authdone`

```
 * host/proxy and the correct authentication
 * method. data->state.authdone is set to TRUE when authentication is
 * done.
```

[↑ Back to docs](http_h_docs.md)

### `authentication`

```
   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this ...
```

[↑ Back to docs](http_h_docs.md)

### `authority`

```
  char *scheme;
  char *authority;
  char *path;
```

[↑ Back to docs](http_h_docs.md)

### `automatically`

```
   data get included in the initial data chunk sent to the server. If the
   data is larger than this, it will automatically get split up in multiple
...
```

[↑ Back to docs](http_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_h_docs.md)

### `been`

```

/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
```

[↑ Back to docs](http_h_docs.md)

### `big`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)

### `bit`

```

/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
```

[↑ Back to docs](http_h_docs.md)

### `blen`

```
CURLcode Curl_http_write_resp(struct Curl_easy *data,
                              const char *buf, size_t blen,
                              bool i...
```

[↑ Back to docs](http_h_docs.md)

### `body`

```

/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. ...
```

[↑ Back to docs](http_h_docs.md)

### `bool`

```
                              size_t delta,
                              bool connect_only);

```

[↑ Back to docs](http_h_docs.md)

### `boolean`

```
 * @param path pointer to the requested path
 * @param proxytunnel boolean if this is the request setting up a "proxy
 * tunnel"
```

[↑ Back to docs](http_h_docs.md)

### `buf`

```

#include "bufq.h"
#include "dynhds.h"
```

[↑ Back to docs](http_h_docs.md)

### `bufq`

```

#include "bufq.h"
#include "dynhds.h"
```

[↑ Back to docs](http_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `bytes`

```
                        const char *header,   /* header keyword _with_ colon */
                        const size_t hlen,   /* len of the keyword in ...
```

[↑ Back to docs](http_h_docs.md)


## C

### `CONNECT`

```
   combined that libcurl allows for a single HTTP response, any HTTP
   version. This count includes CONNECT response headers. */
#define MAX_HTTP_RES...
```

[↑ Back to docs](http_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `CURLAUTH_`

```
   selected to use no auth at all. Ie, we actively select no auth, as opposed
   to not having one selected. The other CURLAUTH_* defines are present ...
```

[↑ Back to docs](http_h_docs.md)

### `CURLAUTH_PICKNONE`

```
   public curl/curl.h header. */
#define CURLAUTH_PICKNONE (1<<30) /* do not use auth */

```

[↑ Back to docs](http_h_docs.md)

### `CURLE_OK`

```
#else
#define Curl_http_cookies(a,b,c) CURLE_OK
#endif
```

[↑ Back to docs](http_h_docs.md)

### `CURLU`

```
                             const char *method, size_t m_len,
                             CURLU *url, const char *scheme_default);

```

[↑ Back to docs](http_h_docs.md)

### `CURL_DISABLE_COOKIES`

```
                           const struct connectdata *conn);
#ifndef CURL_DISABLE_COOKIES
CURLcode Curl_http_cookies(struct Curl_easy *data,
```

[↑ Back to docs](http_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http_h_docs.md)

### `CURLcode`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `Connection`

```
 *   that as `authority` and remove "Host"
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field...
```

[↑ Back to docs](http_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_h_docs.md)

### `Create`

```
/**
 * Create an HTTP request struct.
 */
```

[↑ Back to docs](http_h_docs.md)

### `Curl_HttpReq`

```
  HTTPREQ_HEAD
} Curl_HttpReq;

```

[↑ Back to docs](http_h_docs.md)

### `Curl_add_custom_headers`

```
  );
CURLcode Curl_add_custom_headers(struct Curl_easy *data,
                                 bool is_connect,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_add_timecondition`

```

CURLcode Curl_add_timecondition(struct Curl_easy *data,
#ifndef USE_HYPER
```

[↑ Back to docs](http_h_docs.md)

### `Curl_bump_headersize`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_checkProxyheaders`

```

char *Curl_checkProxyheaders(struct Curl_easy *data,
                             const struct connectdata *conn,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_compareheader`

```
/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* ...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_copy_header_value`

```

char *Curl_copy_header_value(const char *header);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_dynhds_add_custom`

```
  );
CURLcode Curl_dynhds_add_custom(struct Curl_easy *data,
                                bool is_connect,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_easy`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_http;

```

[↑ Back to docs](http_h_docs.md)

### `Curl_handler_http`

```

extern const struct Curl_handler Curl_handler_http;

```

[↑ Back to docs](http_h_docs.md)

### `Curl_handler_https`

```
#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_https;
#endif
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http`

```

void Curl_http_method(struct Curl_easy *data, struct connectdata *conn,
                      const char **method, Curl_HttpReq *);
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_auth_act`

```
                              const char *auth);
CURLcode Curl_http_auth_act(struct Curl_easy *data);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_connect`

```
CURLcode Curl_http_done(struct Curl_easy *data, CURLcode, bool premature);
CURLcode Curl_http_connect(struct Curl_easy *data, bool *done);
int Curl_ht...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_cookies`

```
#ifndef CURL_DISABLE_COOKIES
CURLcode Curl_http_cookies(struct Curl_easy *data,
                           struct connectdata *conn,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_decode_status`

```
/* Decode HTTP status code string. */
CURLcode Curl_http_decode_status(int *pstatus, const char *s, size_t len);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_done`

```
CURLcode Curl_http(struct Curl_easy *data, bool *done);
CURLcode Curl_http_done(struct Curl_easy *data, CURLcode, bool premature);
CURLcode Curl_http_...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_exp100_got100`

```
bool Curl_http_exp100_is_selected(struct Curl_easy *data);
void Curl_http_exp100_got100(struct Curl_easy *data);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_exp100_is_selected`

```

bool Curl_http_exp100_is_selected(struct Curl_easy *data);
void Curl_http_exp100_got100(struct Curl_easy *data);
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_firstwrite`

```
                         Curl_HttpReq httpreq);
CURLcode Curl_http_firstwrite(struct Curl_easy *data);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_getsock_do`

```
CURLcode Curl_http_connect(struct Curl_easy *data, bool *done);
int Curl_http_getsock_do(struct Curl_easy *data, struct connectdata *conn,
           ...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_header`

```
                              struct connectdata *conn);
CURLcode Curl_http_header(struct Curl_easy *data,
                          const char *hd, s...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_host`

```
CURLcode Curl_http_useragent(struct Curl_easy *data);
CURLcode Curl_http_host(struct Curl_easy *data, struct connectdata *conn);
CURLcode Curl_http_ta...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_input_auth`

```
/* These functions are in http.c */
CURLcode Curl_http_input_auth(struct Curl_easy *data, bool proxy,
                              const char *auth);
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_method`

```

void Curl_http_method(struct Curl_easy *data, struct connectdata *conn,
                      const char **method, Curl_HttpReq *);
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_output_auth`

```
/**
 * Curl_http_output_auth() setups the authentication headers for the
 * host/proxy and the correct authentication
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_range`

```
#endif
CURLcode Curl_http_range(struct Curl_easy *data,
                         Curl_HttpReq httpreq);
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_req_complete`

```
                                  const char **tep);
CURLcode Curl_http_req_complete(struct Curl_easy *data,
                                struct dy...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_req_free`

```

void Curl_http_req_free(struct httpreq *req);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_req_make`

```
 */
CURLcode Curl_http_req_make(struct httpreq **preq,
                            const char *method, size_t m_len,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_req_make2`

```

CURLcode Curl_http_req_make2(struct httpreq **preq,
                             const char *method, size_t m_len,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_req_set_reader`

```
CURLcode Curl_transferencode(struct Curl_easy *data);
CURLcode Curl_http_req_set_reader(struct Curl_easy *data,
                                  Curl...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_req_to_h2`

```
 */
CURLcode Curl_http_req_to_h2(struct dynhds *h2_headers,
                             struct httpreq *req, struct Curl_easy *data);
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_resp_free`

```

void Curl_http_resp_free(struct http_resp *resp);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_resp_make`

```
 */
CURLcode Curl_http_resp_make(struct http_resp **presp,
                             int status,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_setup_conn`

```
/* protocol-specific functions set up to be called by the main engine */
CURLcode Curl_http_setup_conn(struct Curl_easy *data,
                       ...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_size`

```

CURLcode Curl_http_size(struct Curl_easy *data);

```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_statusline`

```
                          struct dynbuf *req);
CURLcode Curl_http_statusline(struct Curl_easy *data,
                              struct connectdata ...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_target`

```
CURLcode Curl_http_host(struct Curl_easy *data, struct connectdata *conn);
CURLcode Curl_http_target(struct Curl_easy *data, struct connectdata *conn,...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_useragent`

```
                      const char **method, Curl_HttpReq *);
CURLcode Curl_http_useragent(struct Curl_easy *data);
CURLcode Curl_http_host(struct Curl_...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_write_resp`

```
                         curl_socket_t *socks);
CURLcode Curl_http_write_resp(struct Curl_easy *data,
                              const char *buf, s...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_write_resp_hd`

```
                              bool is_eos);
CURLcode Curl_http_write_resp_hd(struct Curl_easy *data,
                                 const char *hd, ...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_http_write_resp_hds`

```

CURLcode Curl_http_write_resp_hds(struct Curl_easy *data,
                                  const char *buf, size_t blen,
```

[↑ Back to docs](http_h_docs.md)

### `Curl_transferencode`

```
                          const char *hd, size_t hdlen);
CURLcode Curl_transferencode(struct Curl_easy *data);
CURLcode Curl_http_req_set_reader(struc...
```

[↑ Back to docs](http_h_docs.md)

### `Curl_use_http_1_1plus`

```
                                struct dynbuf *r, Curl_HttpReq httpreq);
bool Curl_use_http_1_1plus(const struct Curl_easy *data,
                    ...
```

[↑ Back to docs](http_h_docs.md)

### `called`

```

/* protocol-specific functions set up to be called by the main engine */
CURLcode Curl_http_setup_conn(struct Curl_easy *data,
```

[↑ Back to docs](http_h_docs.md)

### `calls`

```
   data is larger than this, it will automatically get split up in multiple
   system calls.

```

[↑ Back to docs](http_h_docs.md)

### `can`

```
   if the server rejects the POST due for authentication reasons, this data
   will always be unconditionally sent and thus it may not be larger than ...
```

[↑ Back to docs](http_h_docs.md)

### `cases`

```
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field names
 *
```

[↑ Back to docs](http_h_docs.md)

### `char`

```
/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* ...
```

[↑ Back to docs](http_h_docs.md)

### `check`

```
/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* ...
```

[↑ Back to docs](http_h_docs.md)

### `chunk`

```
/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If t...
```

[↑ Back to docs](http_h_docs.md)

### `clen`

```
                        const char *content, /* content string to find */
                        const size_t clen);   /* len of the content in bytes...
```

[↑ Back to docs](http_h_docs.md)

### `code`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `colon`

```
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* header keyword _with_ colon */
 ...
```

[↑ Back to docs](http_h_docs.md)

### `combined`

```
/* MAX_HTTP_RESP_HEADER_SIZE is the maximum size of all response headers
   combined that libcurl allows for a single HTTP response, any HTTP
   versi...
```

[↑ Back to docs](http_h_docs.md)

### `conn`

```
                              size_t delta,
                              bool connect_only);

```

[↑ Back to docs](http_h_docs.md)

### `connect_only`

```
                              size_t delta,
                              bool connect_only);

```

[↑ Back to docs](http_h_docs.md)

### `connectdata`

```
char *Curl_checkProxyheaders(struct Curl_easy *data,
                             const struct connectdata *conn,
                             const c...
```

[↑ Back to docs](http_h_docs.md)

### `connection`

```
 * @param data all information about the current transfer
 * @param conn all information about the current connection
 * @param request pointer to the...
```

[↑ Back to docs](http_h_docs.md)

### `const`

```

extern const struct Curl_handler Curl_handler_http;

```

[↑ Back to docs](http_h_docs.md)

### `contain`

```
 *
 * @param h2_headers will contain the HTTP/2 headers on success
 * @param req        the request to transform
```

[↑ Back to docs](http_h_docs.md)

### `content`

```
                        const size_t hlen,   /* len of the keyword in bytes */
                        const char *content, /* content string to find ...
```

[↑ Back to docs](http_h_docs.md)

### `continue`

```
/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. W...
```

[↑ Back to docs](http_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `core`

```
/**
 * All about a core HTTP request, excluding body and trailers
 */
```

[↑ Back to docs](http_h_docs.md)

### `correct`

```
 * Curl_http_output_auth() setups the authentication headers for the
 * host/proxy and the correct authentication
 * method. data->state.authdone is s...
```

[↑ Back to docs](http_h_docs.md)

### `count`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](http_h_docs.md)

### `curl_socket_t`

```
int Curl_http_getsock_do(struct Curl_easy *data, struct connectdata *conn,
                         curl_socket_t *socks);
CURLcode Curl_http_write_re...
```

[↑ Back to docs](http_h_docs.md)

### `current`

```
 *
 * @param data all information about the current transfer
 * @param conn all information about the current connection
```

[↑ Back to docs](http_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_h_docs.md)

### `Decode`

```

/* Decode HTTP status code string. */
CURLcode Curl_http_decode_status(int *pstatus, const char *s, size_t len);
```

[↑ Back to docs](http_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_h_docs.md)

### `data`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `defaults`

```
 * @param req        the request to transform
 * @param data       the handle to lookup defaults like ' :scheme' from
 */
```

[↑ Back to docs](http_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HTTP_H
#define HEADER_CURL_HTTP_H
/***************************************************************************
```

[↑ Back to docs](http_h_docs.md)

### `defined`

```

#if defined(USE_MSH3) && !defined(_WIN32)
#include <pthread.h>
```

[↑ Back to docs](http_h_docs.md)

### `defines`

```
   selected to use no auth at all. Ie, we actively select no auth, as opposed
   to not having one selected. The other CURLAUTH_* defines are present ...
```

[↑ Back to docs](http_h_docs.md)

### `delta`

```
CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
                              bool connect_only);
```

[↑ Back to docs](http_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `description`

```
  int status;
  char *description;
  struct dynhds headers;
```

[↑ Back to docs](http_h_docs.md)

### `difference`

```
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
  HTTPREQ_POST_MIME, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `done`

```
                              struct connectdata *conn);
CURLcode Curl_http(struct Curl_easy *data, bool *done);
CURLcode Curl_http_done(struct Curl_e...
```

[↑ Back to docs](http_h_docs.md)

### `due`

```
   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this ...
```

[↑ Back to docs](http_h_docs.md)

### `dynbuf`

```
#ifndef USE_HYPER
                                struct dynbuf *req
#else
```

[↑ Back to docs](http_h_docs.md)

### `dynhds`

```
#include "bufq.h"
#include "dynhds.h"
#include "ws.h"
```

[↑ Back to docs](http_h_docs.md)


## E

### `EXPECT_100_THRESHOLD`

```

/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. ...
```

[↑ Back to docs](http_h_docs.md)

### `Expect`

```
/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. W...
```

[↑ Back to docs](http_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_h_docs.md)

### `else`

```
                                struct dynbuf *req
#else
                                void *headers
```

[↑ Back to docs](http_h_docs.md)

### `endif`

```
#include <pthread.h>
#endif

```

[↑ Back to docs](http_h_docs.md)

### `engine`

```

/* protocol-specific functions set up to be called by the main engine */
CURLcode Curl_http_setup_conn(struct Curl_easy *data,
```

[↑ Back to docs](http_h_docs.md)

### `enum`

```

typedef enum {
  HTTPREQ_GET,
```

[↑ Back to docs](http_h_docs.md)

### `excluding`

```
/**
 * All about a core HTTP request, excluding body and trailers
 */
```

[↑ Back to docs](http_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_http;

```

[↑ Back to docs](http_h_docs.md)


## F

### `fairly`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)

### `field`

```
 *   that as `authority` and remove "Host"
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field...
```

[↑ Back to docs](http_h_docs.md)

### `fields`

```
 *   that as `authority` and remove "Host"
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field...
```

[↑ Back to docs](http_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `find`

```
                        const size_t hlen,   /* len of the keyword in bytes */
                        const char *content, /* content string to find ...
```

[↑ Back to docs](http_h_docs.md)

### `following`

```
 *
 * Applies the following transformations:
 * - if `authority` is set, any "Host" header is removed.
```

[↑ Back to docs](http_h_docs.md)

### `for`

```
   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this ...
```

[↑ Back to docs](http_h_docs.md)

### `from`

```
 * @param req        the request to transform
 * @param data       the handle to lookup defaults like ' :scheme' from
 */
```

[↑ Back to docs](http_h_docs.md)

### `functions`

```

/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
```

[↑ Back to docs](http_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_h_docs.md)


## G

### `get`

```
CURLcode Curl_http_host(struct Curl_easy *data, struct connectdata *conn);
CURLcode Curl_http_target(struct Curl_easy *data, struct connectdata *conn,...
```

[↑ Back to docs](http_h_docs.md)

### `greater`

```

   It must not be greater than 64K to work on VMS.
*/
```

[↑ Back to docs](http_h_docs.md)


## H

### `HEADER_CURL_HTTP_H`

```
#ifndef HEADER_CURL_HTTP_H
#define HEADER_CURL_HTTP_H
```

[↑ Back to docs](http_h_docs.md)

### `HTTP`

```
#ifndef HEADER_CURL_HTTP_H
#define HEADER_CURL_HTTP_H
```

[↑ Back to docs](http_h_docs.md)

### `HTTPREQ_GET`

```
typedef enum {
  HTTPREQ_GET,
  HTTPREQ_POST,
```

[↑ Back to docs](http_h_docs.md)

### `HTTPREQ_HEAD`

```
  HTTPREQ_PUT,
  HTTPREQ_HEAD
} Curl_HttpReq;
```

[↑ Back to docs](http_h_docs.md)

### `HTTPREQ_POST`

```
  HTTPREQ_GET,
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `HTTPREQ_POST_FORM`

```
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
  HTTPREQ_POST_MIME, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `HTTPREQ_POST_MIME`

```
  HTTPREQ_POST_FORM, /* we make a difference internally */
  HTTPREQ_POST_MIME, /* we make a difference internally */
  HTTPREQ_PUT,
```

[↑ Back to docs](http_h_docs.md)

### `HTTPREQ_PUT`

```
  HTTPREQ_POST_MIME, /* we make a difference internally */
  HTTPREQ_PUT,
  HTTPREQ_HEAD
```

[↑ Back to docs](http_h_docs.md)

### `HTTP_PSEUDO_AUTHORITY`

```
#define HTTP_PSEUDO_SCHEME ":scheme"
#define HTTP_PSEUDO_AUTHORITY ":authority"
#define HTTP_PSEUDO_PATH ":path"
```

[↑ Back to docs](http_h_docs.md)

### `HTTP_PSEUDO_METHOD`

```

#define HTTP_PSEUDO_METHOD ":method"
#define HTTP_PSEUDO_SCHEME ":scheme"
```

[↑ Back to docs](http_h_docs.md)

### `HTTP_PSEUDO_PATH`

```
#define HTTP_PSEUDO_AUTHORITY ":authority"
#define HTTP_PSEUDO_PATH ":path"
#define HTTP_PSEUDO_STATUS ":status"
```

[↑ Back to docs](http_h_docs.md)

### `HTTP_PSEUDO_SCHEME`

```
#define HTTP_PSEUDO_METHOD ":method"
#define HTTP_PSEUDO_SCHEME ":scheme"
#define HTTP_PSEUDO_AUTHORITY ":authority"
```

[↑ Back to docs](http_h_docs.md)

### `HTTP_PSEUDO_STATUS`

```
#define HTTP_PSEUDO_PATH ":path"
#define HTTP_PSEUDO_STATUS ":status"

```

[↑ Back to docs](http_h_docs.md)

### `Header`

```

/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
```

[↑ Back to docs](http_h_docs.md)

### `Host`

```
 * Applies the following transformations:
 * - if `authority` is set, any "Host" header is removed.
 * - if `authority` is unset and a "Host" header i...
```

[↑ Back to docs](http_h_docs.md)

### `h2_headers`

```
 *
 * @param h2_headers will contain the HTTP/2 headers on success
 * @param req        the request to transform
```

[↑ Back to docs](http_h_docs.md)

### `handle`

```

extern const struct Curl_handler Curl_handler_http;

```

[↑ Back to docs](http_h_docs.md)

### `has`

```

/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
```

[↑ Back to docs](http_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `having`

```
   selected to use no auth at all. Ie, we actively select no auth, as opposed
   to not having one selected. The other CURLAUTH_* defines are present ...
```

[↑ Back to docs](http_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_h_docs.md)

### `hdlen`

```
CURLcode Curl_http_header(struct Curl_easy *data,
                          const char *hd, size_t hdlen);
CURLcode Curl_transferencode(struct Curl_ea...
```

[↑ Back to docs](http_h_docs.md)

### `hds`

```
#include "bufq.h"
#include "dynhds.h"
#include "ws.h"
```

[↑ Back to docs](http_h_docs.md)

### `header`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `headerline`

```
/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* ...
```

[↑ Back to docs](http_h_docs.md)

### `headers`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `hlen`

```
                        const char *header,   /* header keyword _with_ colon */
                        const size_t hlen,   /* len of the keyword in ...
```

[↑ Back to docs](http_h_docs.md)

### `host`

```
CURLcode Curl_http_useragent(struct Curl_easy *data);
CURLcode Curl_http_host(struct Curl_easy *data, struct connectdata *conn);
CURLcode Curl_http_ta...
```

[↑ Back to docs](http_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `http_resp`

```
 */
struct http_resp {
  int status;
```

[↑ Back to docs](http_h_docs.md)

### `httpreq`

```
CURLcode Curl_http_req_set_reader(struct Curl_easy *data,
                                  Curl_HttpReq httpreq,
                                  co...
```

[↑ Back to docs](http_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_h_docs.md)

### `ifdef`

```

#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_https;
```

[↑ Back to docs](http_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HTTP_H
#define HEADER_CURL_HTTP_H
```

[↑ Back to docs](http_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](http_h_docs.md)

### `included`

```
/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If t...
```

[↑ Back to docs](http_h_docs.md)

### `includes`

```
   combined that libcurl allows for a single HTTP response, any HTTP
   version. This count includes CONNECT response headers. */
#define MAX_HTTP_RES...
```

[↑ Back to docs](http_h_docs.md)

### `indicates`

```

/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If ...
```

[↑ Back to docs](http_h_docs.md)

### `information`

```
 *
 * @param data all information about the current transfer
 * @param conn all information about the current connection
```

[↑ Back to docs](http_h_docs.md)

### `initial`

```
/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If t...
```

[↑ Back to docs](http_h_docs.md)

### `int`

```
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
  HTTPREQ_POST_MIME, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `internally`

```
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
  HTTPREQ_POST_MIME, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `into`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)

### `is_connect`

```
CURLcode Curl_add_custom_headers(struct Curl_easy *data,
                                 bool is_connect,
#ifndef USE_HYPER
```

[↑ Back to docs](http_h_docs.md)

### `is_eos`

```
                              const char *buf, size_t blen,
                              bool is_eos);
CURLcode Curl_http_write_resp_hd(struct Curl_e...
```

[↑ Back to docs](http_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_h_docs.md)

### `keyword`

```
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* header keyword _with_ colon */
 ...
```

[↑ Back to docs](http_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_h_docs.md)

### `larger`

```
   data get included in the initial data chunk sent to the server. If the
   data is larger than this, it will automatically get split up in multiple
...
```

[↑ Back to docs](http_h_docs.md)

### `len`

```
                        const char *header,   /* header keyword _with_ colon */
                        const size_t hlen,   /* len of the keyword in ...
```

[↑ Back to docs](http_h_docs.md)

### `libcurl`

```

/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. ...
```

[↑ Back to docs](http_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `like`

```
 * @param req        the request to transform
 * @param data       the handle to lookup defaults like ' :scheme' from
 */
```

[↑ Back to docs](http_h_docs.md)

### `limit`

```

/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. ...
```

[↑ Back to docs](http_h_docs.md)

### `line`

```
/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* ...
```

[↑ Back to docs](http_h_docs.md)

### `list`

```
/**
 * Create the list of HTTP/2 headers which represent the request,
 * using HTTP/2 pseudo headers preceding the `req->headers`.
```

[↑ Back to docs](http_h_docs.md)

### `lookup`

```
 * @param req        the request to transform
 * @param data       the handle to lookup defaults like ' :scheme' from
 */
```

[↑ Back to docs](http_h_docs.md)

### `lower`

```
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field names
 *
```

[↑ Back to docs](http_h_docs.md)


## M

### `MAX_HTTP_RESP_HEADER_SIZE`

```

/* MAX_HTTP_RESP_HEADER_SIZE is the maximum size of all response headers
   combined that libcurl allows for a single HTTP response, any HTTP
```

[↑ Back to docs](http_h_docs.md)

### `MAX_INITIAL_POST_SIZE`

```

/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If ...
```

[↑ Back to docs](http_h_docs.md)

### `m_len`

```
CURLcode Curl_http_req_make(struct httpreq **preq,
                            const char *method, size_t m_len,
                            const cha...
```

[↑ Back to docs](http_h_docs.md)

### `main`

```

/* protocol-specific functions set up to be called by the main engine */
CURLcode Curl_http_setup_conn(struct Curl_easy *data,
```

[↑ Back to docs](http_h_docs.md)

### `make`

```
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
  HTTPREQ_POST_MIME, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `maximum`

```

/* MAX_HTTP_RESP_HEADER_SIZE is the maximum size of all response headers
   combined that libcurl allows for a single HTTP response, any HTTP
```

[↑ Back to docs](http_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `method`

```

void Curl_http_method(struct Curl_easy *data, struct connectdata *conn,
                      const char **method, Curl_HttpReq *);
```

[↑ Back to docs](http_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `multiple`

```
   data get included in the initial data chunk sent to the server. If the
   data is larger than this, it will automatically get split up in multiple
...
```

[↑ Back to docs](http_h_docs.md)

### `must`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)


## N

### `names`

```
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field names
 *
```

[↑ Back to docs](http_h_docs.md)

### `not`

```
   selected to use no auth at all. Ie, we actively select no auth, as opposed
   to not having one selected. The other CURLAUTH_* defines are present ...
```

[↑ Back to docs](http_h_docs.md)

### `number`

```

/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If ...
```

[↑ Back to docs](http_h_docs.md)


## O

### `one`

```
                              struct connectdata *conn);
CURLcode Curl_http(struct Curl_easy *data, bool *done);
CURLcode Curl_http_done(struct Curl_e...
```

[↑ Back to docs](http_h_docs.md)

### `only`

```
                              size_t delta,
                              bool connect_only);

```

[↑ Back to docs](http_h_docs.md)

### `opposed`

```
/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
 ...
```

[↑ Back to docs](http_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `other`

```
   selected to use no auth at all. Ie, we actively select no auth, as opposed
   to not having one selected. The other CURLAUTH_* defines are present ...
```

[↑ Back to docs](http_h_docs.md)


## P

### `PICKNONE`

```

/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
```

[↑ Back to docs](http_h_docs.md)

### `POST`

```
  HTTPREQ_GET,
  HTTPREQ_POST,
  HTTPREQ_POST_FORM, /* we make a difference internally */
```

[↑ Back to docs](http_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_h_docs.md)

### `p_len`

```
                            const char *authority, size_t a_len,
                            const char *path, size_t p_len);

```

[↑ Back to docs](http_h_docs.md)

### `param`

```
 *
 * @param data all information about the current transfer
 * @param conn all information about the current connection
```

[↑ Back to docs](http_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `path`

```
 * @param httpreq is the request type
 * @param path pointer to the requested path
 * @param proxytunnel boolean if this is the request setting up a "...
```

[↑ Back to docs](http_h_docs.md)

### `pconsumed`

```
                                  const char *buf, size_t blen,
                                  size_t *pconsumed);

```

[↑ Back to docs](http_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_h_docs.md)

### `pointer`

```
 * @param conn all information about the current connection
 * @param request pointer to the request keyword
 * @param httpreq is the request type
```

[↑ Back to docs](http_h_docs.md)

### `preceding`

```
 * Create the list of HTTP/2 headers which represent the request,
 * using HTTP/2 pseudo headers preceding the `req->headers`.
 *
```

[↑ Back to docs](http_h_docs.md)

### `premature`

```
CURLcode Curl_http(struct Curl_easy *data, bool *done);
CURLcode Curl_http_done(struct Curl_easy *data, CURLcode, bool premature);
CURLcode Curl_http_...
```

[↑ Back to docs](http_h_docs.md)

### `preq`

```
CURLcode Curl_http_req_set_reader(struct Curl_easy *data,
                                  Curl_HttpReq httpreq,
                                  co...
```

[↑ Back to docs](http_h_docs.md)

### `present`

```
   selected to use no auth at all. Ie, we actively select no auth, as opposed
   to not having one selected. The other CURLAUTH_* defines are present ...
```

[↑ Back to docs](http_h_docs.md)

### `presp`

```
 */
CURLcode Curl_http_resp_make(struct http_resp **presp,
                             int status,
```

[↑ Back to docs](http_h_docs.md)

### `prev`

```
  struct dynhds trailers;
  struct http_resp *prev;
};
```

[↑ Back to docs](http_h_docs.md)

### `protocol`

```

/* protocol-specific functions set up to be called by the main engine */
CURLcode Curl_http_setup_conn(struct Curl_easy *data,
```

[↑ Back to docs](http_h_docs.md)

### `proxy`

```
/* These functions are in http.c */
CURLcode Curl_http_input_auth(struct Curl_easy *data, bool proxy,
                              const char *auth);
```

[↑ Back to docs](http_h_docs.md)

### `proxytunnel`

```
 * @param path pointer to the requested path
 * @param proxytunnel boolean if this is the request setting up a "proxy
 * tunnel"
```

[↑ Back to docs](http_h_docs.md)

### `pseudo`

```
 * Create the list of HTTP/2 headers which represent the request,
 * using HTTP/2 pseudo headers preceding the `req->headers`.
 *
```

[↑ Back to docs](http_h_docs.md)

### `pstatus`

```
/* Decode HTTP status code string. */
CURLcode Curl_http_decode_status(int *pstatus, const char *s, size_t len);

```

[↑ Back to docs](http_h_docs.md)

### `pthread`

```
#if defined(USE_MSH3) && !defined(_WIN32)
#include <pthread.h>
#endif
```

[↑ Back to docs](http_h_docs.md)

### `public`

```
   to not having one selected. The other CURLAUTH_* defines are present in the
   public curl/curl.h header. */
#define CURLAUTH_PICKNONE (1<<30) /* d...
```

[↑ Back to docs](http_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)


## R

### `reasons`

```
   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this ...
```

[↑ Back to docs](http_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `rejects`

```
   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this ...
```

[↑ Back to docs](http_h_docs.md)

### `remove`

```
 * Applies the following transformations:
 * - if `authority` is set, any "Host" header is removed.
 * - if `authority` is unset and a "Host" header i...
```

[↑ Back to docs](http_h_docs.md)

### `removed`

```
 * Applies the following transformations:
 * - if `authority` is set, any "Host" header is removed.
 * - if `authority` is unset and a "Host" header i...
```

[↑ Back to docs](http_h_docs.md)

### `removes`

```
 *   that as `authority` and remove "Host"
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field...
```

[↑ Back to docs](http_h_docs.md)

### `represent`

```
/**
 * Create the list of HTTP/2 headers which represent the request,
 * using HTTP/2 pseudo headers preceding the `req->headers`.
```

[↑ Back to docs](http_h_docs.md)

### `req`

```
#ifndef USE_HYPER
                                struct dynbuf *req
#else
```

[↑ Back to docs](http_h_docs.md)

### `request`

```

/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. ...
```

[↑ Back to docs](http_h_docs.md)

### `requested`

```
 * @param httpreq is the request type
 * @param path pointer to the requested path
 * @param proxytunnel boolean if this is the request setting up a "...
```

[↑ Back to docs](http_h_docs.md)

### `requests`

```
/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. W...
```

[↑ Back to docs](http_h_docs.md)

### `resp`

```
                         curl_socket_t *socks);
CURLcode Curl_http_write_resp(struct Curl_easy *data,
                              const char *buf, s...
```

[↑ Back to docs](http_h_docs.md)

### `response`

```

/* MAX_HTTP_RESP_HEADER_SIZE is the maximum size of all response headers
   combined that libcurl allows for a single HTTP response, any HTTP
```

[↑ Back to docs](http_h_docs.md)

### `returns`

```
 *
 * @returns CURLcode
 */
```

[↑ Back to docs](http_h_docs.md)

### `rfc9113`

```
 *   that as `authority` and remove "Host"
 * - removes and Connection header fields as defined in rfc9113 ch. 8.2.2
 * - lower-cases the header field...
```

[↑ Back to docs](http_h_docs.md)

### `round`

```

/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
```

[↑ Back to docs](http_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_h_docs.md)

### `s_len`

```
                            const char *method, size_t m_len,
                            const char *scheme, size_t s_len,
                          ...
```

[↑ Back to docs](http_h_docs.md)

### `scheme`

```
  char method[24];
  char *scheme;
  char *authority;
```

[↑ Back to docs](http_h_docs.md)

### `scheme_default`

```
                             const char *method, size_t m_len,
                             CURLU *url, const char *scheme_default);

```

[↑ Back to docs](http_h_docs.md)

### `select`

```
/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
 ...
```

[↑ Back to docs](http_h_docs.md)

### `selected`

```
/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
 ...
```

[↑ Back to docs](http_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `send`

```
   will always be unconditionally sent and thus it may not be larger than can
   always be afforded to send twice.

```

[↑ Back to docs](http_h_docs.md)

### `sent`

```
   selected to use no auth at all. Ie, we actively select no auth, as opposed
   to not having one selected. The other CURLAUTH_* defines are present ...
```

[↑ Back to docs](http_h_docs.md)

### `server`

```
/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If t...
```

[↑ Back to docs](http_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](http_h_docs.md)

### `setting`

```
 * @param path pointer to the requested path
 * @param proxytunnel boolean if this is the request setting up a "proxy
 * tunnel"
```

[↑ Back to docs](http_h_docs.md)

### `setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](http_h_docs.md)

### `setups`

```
/**
 * Curl_http_output_auth() setups the authentication headers for the
 * host/proxy and the correct authentication
```

[↑ Back to docs](http_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `single`

```
/* MAX_HTTP_RESP_HEADER_SIZE is the maximum size of all response headers
   combined that libcurl allows for a single HTTP response, any HTTP
   versi...
```

[↑ Back to docs](http_h_docs.md)

### `size`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_h_docs.md)

### `size_t`

```
CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
                              bool connect_only);
```

[↑ Back to docs](http_h_docs.md)

### `socks`

```
int Curl_http_getsock_do(struct Curl_easy *data, struct connectdata *conn,
                         curl_socket_t *socks);
CURLcode Curl_http_write_re...
```

[↑ Back to docs](http_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `specific`

```

/* Header specific functions */
bool Curl_compareheader(const char *headerline,  /* line to check */
```

[↑ Back to docs](http_h_docs.md)

### `split`

```
   data get included in the initial data chunk sent to the server. If the
   data is larger than this, it will automatically get split up in multiple
...
```

[↑ Back to docs](http_h_docs.md)

### `state`

```
 * host/proxy and the correct authentication
 * method. data->state.authdone is set to TRUE when authentication is
 * done.
```

[↑ Back to docs](http_h_docs.md)

### `status`

```
                          struct dynbuf *req);
CURLcode Curl_http_statusline(struct Curl_easy *data,
                              struct connectdata ...
```

[↑ Back to docs](http_h_docs.md)

### `stdint`

```
#if defined(USE_HTTP3)
#include <stdint.h>
#endif
```

[↑ Back to docs](http_h_docs.md)

### `string`

```
                        const size_t hlen,   /* len of the keyword in bytes */
                        const char *content, /* content string to find ...
```

[↑ Back to docs](http_h_docs.md)

### `struct`

```

extern const struct Curl_handler Curl_handler_http;

```

[↑ Back to docs](http_h_docs.md)

### `success`

```
 *
 * @param h2_headers will contain the HTTP/2 headers on success
 * @param req        the request to transform
```

[↑ Back to docs](http_h_docs.md)

### `system`

```
   data is larger than this, it will automatically get split up in multiple
   system calls.

```

[↑ Back to docs](http_h_docs.md)


## T

### `TRUE`

```
 * host/proxy and the correct authentication
 * method. data->state.authdone is set to TRUE when authentication is
 * done.
```

[↑ Back to docs](http_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `These`

```

/* These functions are in http.c */
CURLcode Curl_http_input_auth(struct Curl_easy *data, bool proxy,
```

[↑ Back to docs](http_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `take`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)

### `tep`

```
                                  Curl_HttpReq httpreq,
                                  const char **tep);
CURLcode Curl_http_req_complete(struct Cu...
```

[↑ Back to docs](http_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `than`

```
   data get included in the initial data chunk sent to the server. If the
   data is larger than this, it will automatically get split up in multiple
...
```

[↑ Back to docs](http_h_docs.md)

### `that`

```

/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If ...
```

[↑ Back to docs](http_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `there`

```

/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
```

[↑ Back to docs](http_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)

### `thisheader`

```
                             const struct connectdata *conn,
                             const char *thisheader,
                             const s...
```

[↑ Back to docs](http_h_docs.md)

### `thislen`

```
                             const char *thisheader,
                             const size_t thislen);

```

[↑ Back to docs](http_h_docs.md)

### `thus`

```
   if the server rejects the POST due for authentication reasons, this data
   will always be unconditionally sent and thus it may not be larger than ...
```

[↑ Back to docs](http_h_docs.md)

### `trailers`

```
/**
 * All about a core HTTP request, excluding body and trailers
 */
```

[↑ Back to docs](http_h_docs.md)

### `transfer`

```
                          const char *hd, size_t hdlen);
CURLcode Curl_transferencode(struct Curl_easy *data);
CURLcode Curl_http_req_set_reader(struc...
```

[↑ Back to docs](http_h_docs.md)

### `transform`

```
 *
 * Applies the following transformations:
 * - if `authority` is set, any "Host" header is removed.
```

[↑ Back to docs](http_h_docs.md)

### `transformations`

```
 *
 * Applies the following transformations:
 * - if `authority` is set, any "Host" header is removed.
```

[↑ Back to docs](http_h_docs.md)

### `trip`

```

/* If only the PICKNONE bit is set, there has been a round-trip and we
   selected to use no auth at all. Ie, we actively select no auth, as opposed
```

[↑ Back to docs](http_h_docs.md)

### `tunnel`

```
 * @param path pointer to the requested path
 * @param proxytunnel boolean if this is the request setting up a "proxy
 * tunnel"
```

[↑ Back to docs](http_h_docs.md)

### `twice`

```
   will always be unconditionally sent and thus it may not be larger than can
   always be afforded to send twice.

```

[↑ Back to docs](http_h_docs.md)

### `type`

```

typedef enum {
  HTTPREQ_GET,
```

[↑ Back to docs](http_h_docs.md)

### `typedef`

```

typedef enum {
  HTTPREQ_GET,
```

[↑ Back to docs](http_h_docs.md)


## U

### `USE_HTTP3`

```

#if defined(USE_HTTP3)
#include <stdint.h>
```

[↑ Back to docs](http_h_docs.md)

### `USE_HYPER`

```
CURLcode Curl_add_timecondition(struct Curl_easy *data,
#ifndef USE_HYPER
                                struct dynbuf *req
```

[↑ Back to docs](http_h_docs.md)

### `USE_MSH3`

```

#if defined(USE_MSH3) && !defined(_WIN32)
#include <pthread.h>
```

[↑ Back to docs](http_h_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_https;
```

[↑ Back to docs](http_h_docs.md)

### `unconditionally`

```
   if the server rejects the POST due for authentication reasons, this data
   will always be unconditionally sent and thus it may not be larger than ...
```

[↑ Back to docs](http_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_h_docs.md)

### `unique`

```
/****************************************************************************
 * HTTP unique setup
 **************************************************...
```

[↑ Back to docs](http_h_docs.md)

### `unknown`

```
 * automatically add an "Expect: 100-continue" header in HTTP requests. When
 * the size is unknown, it will always add it.
 *
```

[↑ Back to docs](http_h_docs.md)

### `unset`

```
 * - if `authority` is set, any "Host" header is removed.
 * - if `authority` is unset and a "Host" header is present, use
 *   that as `authority` an...
```

[↑ Back to docs](http_h_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `used`

```

   This value used to be fairly big (100K), but we must take into account that
   if the server rejects the POST due for authentication reasons, this...
```

[↑ Back to docs](http_h_docs.md)

### `using`

```
 * Create the list of HTTP/2 headers which represent the request,
 * using HTTP/2 pseudo headers preceding the `req->headers`.
 *
```

[↑ Back to docs](http_h_docs.md)


## V

### `VMS`

```

   It must not be greater than 64K to work on VMS.
*/
```

[↑ Back to docs](http_h_docs.md)

### `value`

```

char *Curl_copy_header_value(const char *header);

```

[↑ Back to docs](http_h_docs.md)

### `version`

```
   combined that libcurl allows for a single HTTP response, any HTTP
   version. This count includes CONNECT response headers. */
#define MAX_HTTP_RES...
```

[↑ Back to docs](http_h_docs.md)

### `void`

```
#else
                                void *headers
#endif
```

[↑ Back to docs](http_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_h_docs.md)

### `When`

```
/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. W...
```

[↑ Back to docs](http_h_docs.md)

### `when`

```

/* EXPECT_100_THRESHOLD is the request body size limit for when libcurl will
 * automatically add an "Expect: 100-continue" header in HTTP requests. ...
```

[↑ Back to docs](http_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_h_docs.md)

### `will`

```

/* MAX_INITIAL_POST_SIZE indicates the number of bytes that will make the POST
   data get included in the initial data chunk sent to the server. If ...
```

[↑ Back to docs](http_h_docs.md)

### `work`

```

   It must not be greater than 64K to work on VMS.
*/
```

[↑ Back to docs](http_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_h_docs.md)


## _

### `_with_`

```
bool Curl_compareheader(const char *headerline,  /* line to check */
                        const char *header,   /* header keyword _with_ colon */
 ...
```

[↑ Back to docs](http_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
