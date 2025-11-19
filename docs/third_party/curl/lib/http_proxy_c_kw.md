# Keywords Index: http_proxy.c

**Source:** `third_party/curl/lib/http_proxy.c`
**Total Keywords:** 266

---


## A

### `ALPN`

```
    default:
      infof(data, "CONNECT tunnel: unsupported ALPN(%d) negotiated", alpn);
      result = CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Agent`

```

  if(!Curl_checkProxyheaders(data, cf->conn, STRCONST("User-Agent")) &&
     data->set.str[STRING_USERAGENT] && *data->set.str[STRING_USERAGENT]) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Alive`

```
    !Curl_checkProxyheaders(data, cf->conn, STRCONST("Proxy-Connection"))) {
    result = Curl_dynhds_cadd(&req->headers, "Proxy-Connection", "Keep-Al...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `add`

```

  /* If user is not overriding Host: header, we add for HTTP/1.x */
  if(http_version_major == 1 &&
```

[↑ Back to docs](http_proxy_c_docs.md)

### `after`

```

    /* First time call after the subchain connected */
    switch(alpn) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `again`

```
    /* after we installed the filter "below" us, we call connect
     * on out sub-chain again.
     */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `alpn`

```
    struct Curl_cfilter *cf_protocol = NULL;
    int alpn = Curl_conn_cf_is_ssl(cf->next)?
      cf->conn->proxy_alpn : CURL_HTTP_VERSION_1_1;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `already`

```
  else {
    /* subchain connected and we had already installed the protocol filter.
     * This means the protocol tunnel is established, we are done...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `any`

```

  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `aprintf`

```

  authority = aprintf("%s%s%s:%d", ipv6_ip?"[":"", hostname,
                      ipv6_ip?"]":"", port);
```

[↑ Back to docs](http_proxy_c_docs.md)

### `aptr`

```

  if(data->state.aptr.proxyuserpwd) {
    result = Curl_dynhds_h1_cadd_line(&req->headers,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `assume`

```
    struct Curl_cfilter *f;
    /* if someone already removed it, we assume he also
     * took care of destroying it. */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `authority`

```
  const char *hostname = NULL;
  char *authority = NULL;
  int port;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `authorization`

```

  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_c_docs.md)

### `below`

```
    ctx->cf_protocol = cf_protocol;
    /* after we installed the filter "below" us, we call connect
     * on out sub-chain again.
```

[↑ Back to docs](http_proxy_c_docs.md)

### `bits`

```

  if(cf->conn->bits.conn_to_host)
    *phostname = cf->conn->conn_to_host.name;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `blocking`

```
                                      struct Curl_easy *data,
                                      bool blocking, bool *done)
{
```

[↑ Back to docs](http_proxy_c_docs.md)

### `bool`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip)
{
```

[↑ Back to docs](http_proxy_c_docs.md)

### `break`

```
      cf_protocol = cf->next;
      break;
#ifdef USE_NGHTTP2
```

[↑ Back to docs](http_proxy_c_docs.md)


## C

### `CF_TYPE_IP_CONNECT`

```
  "HTTP-PROXY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  0,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CF_TYPE_PROXY`

```
  "HTTP-PROXY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  0,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CONNECT`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
      infof(data, "CONNECT tunnel: unsupported ALPN(%d) negotiated", alpn);
      result = CURLE_COULDNT_CONNECT;
      goto out;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!authority) {
    result = CURLE_OUT_OF_MEMORY;
    goto out;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
    case CURL_HTTP_VERSION_NONE:
    case CURL_HTTP_VERSION_1_0:
    case CURL_HTTP_VERSION_1_1:
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
    int alpn = Curl_conn_cf_is_ssl(cf->next)?
      cf->conn->proxy_alpn : CURL_HTTP_VERSION_1_1;

```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
#ifdef USE_NGHTTP2
    case CURL_HTTP_VERSION_2:
      CURL_TRC_CF(data, cf, "installing subfilter for HTTP/2");
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
    switch(alpn) {
    case CURL_HTTP_VERSION_NONE:
    case CURL_HTTP_VERSION_1_0:
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURL_TRC_CF`

```

  CURL_TRC_CF(data, cf, "connect");
connect_sub:
```

[↑ Back to docs](http_proxy_c_docs.md)

### `CURLcode`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Connection`

```
  if(http_version_major == 1 &&
    !Curl_checkProxyheaders(data, cf->conn, STRCONST("Proxy-Connection"))) {
    result = Curl_dynhds_cadd(&req->heade...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_create`

```
  }
  result = Curl_cf_create(&cf, &Curl_cft_http_proxy, ctx);
  if(result)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_adjust_pollset`

```
  Curl_cf_http_proxy_get_host,
  Curl_cf_def_adjust_pollset,
  Curl_cf_def_data_pending,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_cntrl`

```
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_conn_is_alive`

```
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_data_pending`

```
  Curl_cf_def_adjust_pollset,
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_query`

```
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
};
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_recv`

```
  Curl_cf_def_send,
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_send`

```
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
  Curl_cf_def_recv,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_def_shutdown`

```
  http_proxy_cf_close,
  Curl_cf_def_shutdown,
  Curl_cf_http_proxy_get_host,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_h1_proxy_insert_after`

```
            (alpn == CURL_HTTP_VERSION_1_0)? 0 : 1);
      result = Curl_cf_h1_proxy_insert_after(cf, data);
      if(result)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_h2_proxy_insert_after`

```
      infof(data, "CONNECT tunnel: HTTP/2 negotiated");
      result = Curl_cf_h2_proxy_insert_after(cf, data);
      if(result)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_http_proxy_get_host`

```

void Curl_cf_http_proxy_get_host(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cf_http_proxy_insert_after`

```

CURLcode Curl_cf_http_proxy_insert_after(struct Curl_cfilter *cf_at,
                                         struct Curl_easy *data)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cfilter`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cft_http_proxy`

```

struct Curl_cftype Curl_cft_http_proxy = {
  "HTTP-PROXY",
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_http_proxy = {
  "HTTP-PROXY",
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_checkProxyheaders`

```
  if(http_version_major == 1 &&
     !Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
    result = Curl_dynhds_cadd(&req->headers, "Host",...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_conn_cf_discard_sub`

```
        /* still in our sub-chain */
        Curl_conn_cf_discard_sub(cf, ctx->cf_protocol, data, FALSE);
        break;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_conn_cf_insert_after`

```
  ctx = NULL;
  Curl_conn_cf_insert_after(cf_at, cf);

```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_conn_cf_is_ssl`

```
    struct Curl_cfilter *cf_protocol = NULL;
    int alpn = Curl_conn_cf_is_ssl(cf->next)?
      cf->conn->proxy_alpn : CURL_HTTP_VERSION_1_1;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_dynhds_add_custom`

```

  result = Curl_dynhds_add_custom(data, TRUE, &req->headers);

```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_dynhds_cadd`

```
     !Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
    result = Curl_dynhds_cadd(&req->headers, "Host", authority);
    if(result)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_dynhds_h1_cadd_line`

```
  if(data->state.aptr.proxyuserpwd) {
    result = Curl_dynhds_h1_cadd_line(&req->headers,
                                      data->state.aptr.prox...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_easy`

```
                                        struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
                     ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_http_output_auth`

```
  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
                      ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_http_proxy_create_CONNECT`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_http_proxy_get_destination`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_http_req_free`

```
  if(result && req) {
    Curl_http_req_free(req);
    req = NULL;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Curl_http_req_make`

```

  result = Curl_http_req_make(&req, "CONNECT", sizeof("CONNECT")-1,
                              NULL, 0, authority, strlen(authority),
```

[↑ Back to docs](http_proxy_c_docs.md)

### `call`

```

    /* First time call after the subchain connected */
    switch(alpn) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `calloc`

```
  (void)data;
  ctx = calloc(1, sizeof(*ctx));
  if(!ctx) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `care`

```
    /* if someone already removed it, we assume he also
     * took care of destroying it. */
    for(f = cf->next; f; f = f->next) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `case`

```
    switch(alpn) {
    case CURL_HTTP_VERSION_NONE:
    case CURL_HTTP_VERSION_1_0:
```

[↑ Back to docs](http_proxy_c_docs.md)

### `cf_at`

```

CURLcode Curl_cf_http_proxy_insert_after(struct Curl_cfilter *cf_at,
                                         struct Curl_easy *data)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `cf_protocol`

```
  /* the protocol specific sub-filter we install during connect */
  struct Curl_cfilter *cf_protocol;
};
```

[↑ Back to docs](http_proxy_c_docs.md)

### `cf_proxy_ctx`

```

struct cf_proxy_ctx {
  /* the protocol specific sub-filter we install during connect */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `cfilters`

```
#include "progress.h"
#include "cfilters.h"
#include "cf-h1-proxy.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `cft`

```
connect_sub:
  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `chain`

```

    /* First time call after the subchain connected */
    switch(alpn) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `char`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `close`

```

static void http_proxy_cf_close(struct Curl_cfilter *cf,
                                struct Curl_easy *data)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `conn`

```
#include "cf-h2-proxy.h"
#include "connect.h"
#include "curlx.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `conn_to_host`

```

  if(cf->conn->bits.conn_to_host)
    *phostname = cf->conn->conn_to_host.name;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `conn_to_port`

```
    *pport = cf->conn->secondary_port;
  else if(cf->conn->bits.conn_to_port)
    *pport = cf->conn->conn_to_port;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `connect`

```
#include "cf-h2-proxy.h"
#include "connect.h"
#include "curlx.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `connect_sub`

```
  CURL_TRC_CF(data, cf, "connect");
connect_sub:
  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
```

[↑ Back to docs](http_proxy_c_docs.md)

### `connected`

```

  if(cf->connected) {
    *done = TRUE;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `const`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `ctx`

```

struct cf_proxy_ctx {
  /* the protocol specific sub-filter we install during connect */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_proxy_c_docs.md)

### `curlx`

```
#include "connect.h"
#include "curlx.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](http_proxy_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(cf);
  DEBUGASSERT(cf->conn);
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `data`

```
                                        struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
                     ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `default`

```
#endif
    default:
      infof(data, "CONNECT tunnel: unsupported ALPN(%d) negotiated", alpn);
```

[↑ Back to docs](http_proxy_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](http_proxy_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `destroy`

```

static void http_proxy_cf_destroy(struct Curl_cfilter *cf,
                                  struct Curl_easy *data)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `destroying`

```
    /* if someone already removed it, we assume he also
     * took care of destroying it. */
    for(f = cf->next; f; f = f->next) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `dispname`

```
    *phost = cf->conn->http_proxy.host.name;
    *pdisplay_host = cf->conn->http_proxy.host.dispname;
    *pport = (int)cf->conn->http_proxy.port;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `do_close`

```
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
}
```

[↑ Back to docs](http_proxy_c_docs.md)

### `do_connect`

```
connect_sub:
  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `done`

```
                                      struct Curl_easy *data,
                                      bool blocking, bool *done)
{
```

[↑ Back to docs](http_proxy_c_docs.md)

### `during`

```
struct cf_proxy_ctx {
  /* the protocol specific sub-filter we install during connect */
  struct Curl_cfilter *cf_protocol;
```

[↑ Back to docs](http_proxy_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `else`

```
    *phostname = cf->conn->conn_to_host.name;
  else if(cf->sockindex == SECONDARYSOCKET)
    *phostname = cf->conn->secondaryhostname;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `endif`

```
#include <hyper.h>
#endif
#include "sendf.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `established`

```
    /* subchain connected and we had already installed the protocol filter.
     * This means the protocol tunnel is established, we are done.
     */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)


## F

### `FALSE`

```

  *done = FALSE;
  if(!ctx->cf_protocol) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `First`

```

    /* First time call after the subchain connected */
    switch(alpn) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `filter`

```
#include "progress.h"
#include "cfilters.h"
#include "cf-h1-proxy.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `for`

```

  /* If user is not overriding Host: header, we add for HTTP/1.x */
  if(http_version_major == 1 &&
```

[↑ Back to docs](http_proxy_c_docs.md)

### `free`

```
  if(result && req) {
    Curl_http_req_free(req);
    req = NULL;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)


## G

### `get_host`

```

void Curl_cf_http_proxy_get_host(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `goto`

```
  if(result)
    goto out;

```

[↑ Back to docs](http_proxy_c_docs.md)


## H

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](http_proxy_c_docs.md)

### `HTTPREQ_GET`

```
  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
                      ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Host`

```

  /* If user is not overriding Host: header, we add for HTTP/1.x */
  if(http_version_major == 1 &&
```

[↑ Back to docs](http_proxy_c_docs.md)

### `had`

```
  else {
    /* subchain connected and we had already installed the protocol filter.
     * This means the protocol tunnel is established, we are done...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `header`

```

  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `headers`

```
  if(http_version_major == 1 &&
     !Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
    result = Curl_dynhds_cadd(&req->headers, "Host",...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `host`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `hostname`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `http_proxy`

```

#include "http_proxy.h"

```

[↑ Back to docs](http_proxy_c_docs.md)

### `http_proxy_cf_close`

```

static void http_proxy_cf_close(struct Curl_cfilter *cf,
                                struct Curl_easy *data)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `http_proxy_cf_connect`

```

static CURLcode http_proxy_cf_connect(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `http_proxy_cf_destroy`

```

static void http_proxy_cf_destroy(struct Curl_cfilter *cf,
                                  struct Curl_easy *data)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `http_version_major`

```
                                        struct Curl_easy *data,
                                        int http_version_major)
{
```

[↑ Back to docs](http_proxy_c_docs.md)

### `httpreq`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `hyper`

```
#ifdef USE_HYPER
#include <hyper.h>
#endif
```

[↑ Back to docs](http_proxy_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `ifdef`

```
#include <curl/curl.h>
#ifdef USE_HYPER
#include <hyper.h>
```

[↑ Back to docs](http_proxy_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_proxy_c_docs.md)

### `infof`

```
      CURL_TRC_CF(data, cf, "installing subfilter for HTTP/1.1");
      infof(data, "CONNECT tunnel: HTTP/1.%d negotiated",
            (alpn == CURL_...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `install`

```
struct cf_proxy_ctx {
  /* the protocol specific sub-filter we install during connect */
  struct Curl_cfilter *cf_protocol;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `installed`

```
    ctx->cf_protocol = cf_protocol;
    /* after we installed the filter "below" us, we call connect
     * on out sub-chain again.
```

[↑ Back to docs](http_proxy_c_docs.md)

### `installing`

```
    case CURL_HTTP_VERSION_1_1:
      CURL_TRC_CF(data, cf, "installing subfilter for HTTP/1.1");
      infof(data, "CONNECT tunnel: HTTP/1.%d negotia...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `ipv6_ip`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip)
{
```

[↑ Back to docs](http_proxy_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Keep`

```
    !Curl_checkProxyheaders(data, cf->conn, STRCONST("Proxy-Connection"))) {
    result = Curl_dynhds_cadd(&req->headers, "Proxy-Connection", "Keep-Al...
```

[↑ Back to docs](http_proxy_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `means`

```
    /* subchain connected and we had already installed the protocol filter.
     * This means the protocol tunnel is established, we are done.
     */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](http_proxy_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `method`

```
  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
                      ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `multiif`

```
#include "transfer.h"
#include "multiif.h"

```

[↑ Back to docs](http_proxy_c_docs.md)


## N

### `NULL`

```
  if(*phostname != cf->conn->host.name)
    *pipv6_ip = (strchr(*phostname, ':') != NULL);
  else
```

[↑ Back to docs](http_proxy_c_docs.md)

### `name`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `negotiated`

```
      CURL_TRC_CF(data, cf, "installing subfilter for HTTP/1.1");
      infof(data, "CONNECT tunnel: HTTP/1.%d negotiated",
            (alpn == CURL_...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `next`

```
connect_sub:
  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `not`

```

  /* If user is not overriding Host: header, we add for HTTP/1.x */
  if(http_version_major == 1 &&
```

[↑ Back to docs](http_proxy_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `our`

```
      if(f == ctx->cf_protocol) {
        /* still in our sub-chain */
        Curl_conn_cf_discard_sub(cf, ctx->cf_protocol, data, FALSE);
```

[↑ Back to docs](http_proxy_c_docs.md)

### `out`

```
  if(result)
    goto out;

```

[↑ Back to docs](http_proxy_c_docs.md)

### `overriding`

```

  /* If user is not overriding Host: header, we add for HTTP/1.x */
  if(http_version_major == 1 &&
```

[↑ Back to docs](http_proxy_c_docs.md)


## P

### `PROXY`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](http_proxy_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Proxy`

```
  if(http_version_major == 1 &&
     !Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
    result = Curl_dynhds_cadd(&req->headers, "Host",...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `pdisplay_host`

```
                                 const char **phost,
                                 const char **pdisplay_host,
                                 int...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `phost`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `phostname`

```
CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
                   ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `pipv6_ip`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip)
{
```

[↑ Back to docs](http_proxy_c_docs.md)

### `port`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip)
{
```

[↑ Back to docs](http_proxy_c_docs.md)

### `pport`

```
                                         const char **phostname,
                                         int *pport, bool *pipv6_ip)
{
```

[↑ Back to docs](http_proxy_c_docs.md)

### `preq`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `progress`

```
#include "select.h"
#include "progress.h"
#include "cfilters.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `protocol`

```
struct cf_proxy_ctx {
  /* the protocol specific sub-filter we install during connect */
  struct Curl_cfilter *cf_protocol;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `proxy`

```

#include "http_proxy.h"

```

[↑ Back to docs](http_proxy_c_docs.md)

### `proxy_alpn`

```
    int alpn = Curl_conn_cf_is_ssl(cf->next)?
      cf->conn->proxy_alpn : CURL_HTTP_VERSION_1_1;

```

[↑ Back to docs](http_proxy_c_docs.md)

### `proxyuserpwd`

```

  if(data->state.aptr.proxyuserpwd) {
    result = Curl_dynhds_h1_cadd_line(&req->headers,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `remote_port`

```
  else
    *pport = cf->conn->remote_port;

```

[↑ Back to docs](http_proxy_c_docs.md)

### `removed`

```
    struct Curl_cfilter *f;
    /* if someone already removed it, we assume he also
     * took care of destroying it. */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `req`

```

CURLcode Curl_http_proxy_create_CONNECT(struct httpreq **preq,
                                        struct Curl_cfilter *cf,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `result`

```
  bool ipv6_ip;
  CURLcode result;
  struct httpreq *req = NULL;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `return`

```

  return CURLE_OK;
}
```

[↑ Back to docs](http_proxy_c_docs.md)


## S

### `SECONDARYSOCKET`

```
    *phostname = cf->conn->conn_to_host.name;
  else if(cf->sockindex == SECONDARYSOCKET)
    *phostname = cf->conn->secondaryhostname;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `STRCONST`

```
  if(http_version_major == 1 &&
     !Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
    result = Curl_dynhds_cadd(&req->headers, "Host",...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `STRING_USERAGENT`

```
  if(!Curl_checkProxyheaders(data, cf->conn, STRCONST("User-Agent")) &&
     data->set.str[STRING_USERAGENT] && *data->set.str[STRING_USERAGENT]) {
  ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Setup`

```

  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `secondary_port`

```
  if(cf->sockindex == SECONDARYSOCKET)
    *pport = cf->conn->secondary_port;
  else if(cf->conn->bits.conn_to_port)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `secondaryhostname`

```
  else if(cf->sockindex == SECONDARYSOCKET)
    *phostname = cf->conn->secondaryhostname;
  else
```

[↑ Back to docs](http_proxy_c_docs.md)

### `select`

```
#include "url.h"
#include "select.h"
#include "progress.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `sendf`

```
#endif
#include "sendf.h"
#include "http.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_proxy_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `sizeof`

```

  result = Curl_http_req_make(&req, "CONNECT", sizeof("CONNECT")-1,
                              NULL, 0, authority, strlen(authority),
```

[↑ Back to docs](http_proxy_c_docs.md)

### `sockindex`

```
    *phostname = cf->conn->conn_to_host.name;
  else if(cf->sockindex == SECONDARYSOCKET)
    *phostname = cf->conn->secondaryhostname;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `someone`

```
    struct Curl_cfilter *f;
    /* if someone already removed it, we assume he also
     * took care of destroying it. */
```

[↑ Back to docs](http_proxy_c_docs.md)

### `specific`

```
struct cf_proxy_ctx {
  /* the protocol specific sub-filter we install during connect */
  struct Curl_cfilter *cf_protocol;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `state`

```

  if(data->state.aptr.proxyuserpwd) {
    result = Curl_dynhds_h1_cadd_line(&req->headers,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `static`

```

static CURLcode http_proxy_cf_connect(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `still`

```
      if(f == ctx->cf_protocol) {
        /* still in our sub-chain */
        Curl_conn_cf_discard_sub(cf, ctx->cf_protocol, data, FALSE);
```

[↑ Back to docs](http_proxy_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `strchr`

```
  if(*phostname != cf->conn->host.name)
    *pipv6_ip = (strchr(*phostname, ':') != NULL);
  else
```

[↑ Back to docs](http_proxy_c_docs.md)

### `strlen`

```
  result = Curl_http_req_make(&req, "CONNECT", sizeof("CONNECT")-1,
                              NULL, 0, authority, strlen(authority),
             ...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `struct`

```

CURLcode Curl_http_proxy_get_destination(struct Curl_cfilter *cf,
                                         const char **phostname,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `sub`

```
struct cf_proxy_ctx {
  /* the protocol specific sub-filter we install during connect */
  struct Curl_cfilter *cf_protocol;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `subchain`

```

    /* First time call after the subchain connected */
    switch(alpn) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `subfilter`

```
    case CURL_HTTP_VERSION_1_1:
      CURL_TRC_CF(data, cf, "installing subfilter for HTTP/1.1");
      infof(data, "CONNECT tunnel: HTTP/1.%d negotia...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `switch`

```
    /* First time call after the subchain connected */
    switch(alpn) {
    case CURL_HTTP_VERSION_NONE:
```

[↑ Back to docs](http_proxy_c_docs.md)


## T

### `TRUE`

```
  result = Curl_http_output_auth(data, cf->conn, req->method, HTTPREQ_GET,
                                 req->authority, TRUE);
  if(result)
```

[↑ Back to docs](http_proxy_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)

### `time`

```

    /* First time call after the subchain connected */
    switch(alpn) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `took`

```
    /* if someone already removed it, we assume he also
     * took care of destroying it. */
    for(f = cf->next; f; f = f->next) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `transfer`

```
#include "vtls/vtls.h"
#include "transfer.h"
#include "multiif.h"
```

[↑ Back to docs](http_proxy_c_docs.md)

### `tunnel`

```
      CURL_TRC_CF(data, cf, "installing subfilter for HTTP/1.1");
      infof(data, "CONNECT tunnel: HTTP/1.%d negotiated",
            (alpn == CURL_...
```

[↑ Back to docs](http_proxy_c_docs.md)


## U

### `USE_HYPER`

```
#include <curl/curl.h>
#ifdef USE_HYPER
#include <hyper.h>
```

[↑ Back to docs](http_proxy_c_docs.md)

### `USE_NGHTTP2`

```
      break;
#ifdef USE_NGHTTP2
    case CURL_HTTP_VERSION_2:
```

[↑ Back to docs](http_proxy_c_docs.md)

### `User`

```

  if(!Curl_checkProxyheaders(data, cf->conn, STRCONST("User-Agent")) &&
     data->set.str[STRING_USERAGENT] && *data->set.str[STRING_USERAGENT]) {
```

[↑ Back to docs](http_proxy_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `unsupported`

```
    default:
      infof(data, "CONNECT tunnel: unsupported ALPN(%d) negotiated", alpn);
      result = CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](http_proxy_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_proxy_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `user`

```

  /* If user is not overriding Host: header, we add for HTTP/1.x */
  if(http_version_major == 1 &&
```

[↑ Back to docs](http_proxy_c_docs.md)


## V

### `void`

```

void Curl_cf_http_proxy_get_host(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](http_proxy_c_docs.md)

### `vtls`

```
#include "curlx.h"
#include "vtls/vtls.h"
#include "transfer.h"
```

[↑ Back to docs](http_proxy_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_proxy_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_proxy_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_proxy_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_proxy_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_proxy_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
