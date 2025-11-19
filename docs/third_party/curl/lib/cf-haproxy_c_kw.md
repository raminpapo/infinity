# Keywords Index: cf-haproxy.c

**Source:** `third_party/curl/lib/cf-haproxy.c`
**Total Keywords:** 216

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `all`

```
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
} haproxy_state;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `being`

```
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `below`

```
  if(cf->next->connected && !cf->connected) {
    /* If we are not connected, but the filter "below" is
     * and not waiting on something, we are se...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `bits`

```
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
  if(data->set.str[STRING_HAPROXY_CLIENT_IP])
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `blocking`

```
                                   struct Curl_easy *data,
                                   bool blocking, bool *done)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `bool`

```
                                   struct Curl_easy *data,
                                   bool blocking, bool *done)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `break`

```
    Curl_dyn_free(&ctx->data_out);
    break;
  }
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `buffer`

```
  if(cf->conn->unix_domain_socket)
    /* the buffer is large enough to hold this! */
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNO...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## C

### `CF_TYPE_PROXY`

```
  "HAPROXY",
  CF_TYPE_PROXY,
  0,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `CURLE_AGAIN`

```
                              len, &written);
      if(result == CURLE_AGAIN) {
        result = CURLE_OK;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `CURLE_OK`

```
    *done = TRUE;
    return CURLE_OK;
  }
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ctx) {
    result = CURLE_OUT_OF_MEMORY;
    goto out;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `CURL_TRC_CF`

```
  (void)data;
  CURL_TRC_CF(data, cf, "destroy");
  cf_haproxy_ctx_free(cf->ctx);
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `CURLcode`

```

static CURLcode cf_haproxy_date_out_set(struct Curl_cfilter*cf,
                                        struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_haproxy, ctx);
  if(result)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_cntrl`

```
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_conn_is_alive`

```
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_data_pending`

```
  cf_haproxy_adjust_pollset,
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_get_host`

```
  Curl_cf_def_shutdown,
  Curl_cf_def_get_host,
  cf_haproxy_adjust_pollset,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_query`

```
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
};
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_recv`

```
  Curl_cf_def_send,
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_send`

```
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
  Curl_cf_def_recv,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_def_shutdown`

```
  cf_haproxy_close,
  Curl_cf_def_shutdown,
  Curl_cf_def_get_host,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cf_haproxy_insert_after`

```

CURLcode Curl_cf_haproxy_insert_after(struct Curl_cfilter *cf_at,
                                      struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cfilter`

```

static CURLcode cf_haproxy_date_out_set(struct Curl_cfilter*cf,
                                        struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cft_haproxy`

```

struct Curl_cftype Curl_cft_haproxy = {
  "HAPROXY",
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_haproxy = {
  "HAPROXY",
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_conn_cf_get_socket`

```
     * and not waiting on something, we are sending. */
    Curl_pollset_set_out_only(data, ps, Curl_conn_cf_get_socket(cf, data));
  }
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_conn_cf_insert_after`

```
    goto out;
  Curl_conn_cf_insert_after(cf_at, cf);

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_conn_send`

```
      size_t written;
      result = Curl_conn_send(data, cf->sockindex,
                              Curl_dyn_ptr(&ctx->data_out),
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_addf`

```

  result = Curl_dyn_addf(&ctx->data_out, "PROXY %s %s %s %i %i\r\n",
                         tcp_version,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_addn`

```
    /* the buffer is large enough to hold this! */
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNOWN\r\n"));
  else {
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_free`

```
  if(ctx) {
    Curl_dyn_free(&ctx->data_out);
    free(ctx);
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_init`

```
  ctx->state = HAPROXY_INIT;
  Curl_dyn_init(&ctx->data_out, DYN_HAXPROXY);

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_len`

```
  case HAPROXY_SEND:
    len = Curl_dyn_len(&ctx->data_out);
    if(len > 0) {
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_ptr`

```
      result = Curl_conn_send(data, cf->sockindex,
                              Curl_dyn_ptr(&ctx->data_out),
                              len, &wri...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_reset`

```
  ctx->state = HAPROXY_INIT;
  Curl_dyn_reset(&ctx->data_out);
}
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_dyn_tail`

```
        goto out;
      Curl_dyn_tail(&ctx->data_out, len - written);
      if(Curl_dyn_len(&ctx->data_out) > 0) {
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_easy`

```
static CURLcode cf_haproxy_date_out_set(struct Curl_cfilter*cf,
                                        struct Curl_easy *data)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Curl_pollset_set_out_only`

```
     * and not waiting on something, we are sending. */
    Curl_pollset_set_out_only(data, ps, Curl_conn_cf_get_socket(cf, data));
  }
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `calloc`

```
  (void)data;
  ctx = calloc(1, sizeof(*ctx));
  if(!ctx) {
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `case`

```
  switch(ctx->state) {
  case HAPROXY_INIT:
    result = cf_haproxy_date_out_set(cf, data);
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_at`

```

CURLcode Curl_cf_haproxy_insert_after(struct Curl_cfilter *cf_at,
                                      struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_adjust_pollset`

```

static void cf_haproxy_adjust_pollset(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_close`

```

static void cf_haproxy_close(struct Curl_cfilter *cf,
                             struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_connect`

```

static CURLcode cf_haproxy_connect(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_create`

```

static CURLcode cf_haproxy_create(struct Curl_cfilter **pcf,
                                  struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_ctx`

```

struct cf_haproxy_ctx {
  int state;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_ctx_free`

```

static void cf_haproxy_ctx_free(struct cf_haproxy_ctx *ctx)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_ctx_reset`

```

static void cf_haproxy_ctx_reset(struct cf_haproxy_ctx *ctx)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_date_out_set`

```

static CURLcode cf_haproxy_date_out_set(struct Curl_cfilter*cf,
                                        struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cf_haproxy_destroy`

```

static void cf_haproxy_destroy(struct Curl_cfilter *cf,
                               struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "cf-haproxy.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `cft`

```

  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `char`

```
  CURLcode result;
  const char *tcp_version;
  const char *client_ip;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `client_ip`

```
  const char *tcp_version;
  const char *client_ip;

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `close`

```

static void cf_haproxy_close(struct Curl_cfilter *cf,
                             struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `conn`

```
#ifdef USE_UNIX_SOCKETS
  if(cf->conn->unix_domain_socket)
    /* the buffer is large enough to hold this! */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `connected`

```
  DEBUGASSERT(ctx);
  if(cf->connected) {
    *done = TRUE;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `const`

```
  CURLcode result;
  const char *tcp_version;
  const char *client_ip;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `correct`

```
#endif /* USE_UNIX_SOCKETS */
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `ctx`

```

struct cf_haproxy_ctx {
  int state;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `curl_trc`

```
#include "cf-haproxy.h"
#include "curl_trc.h"
#include "multiif.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(ctx);
  ctx->state = HAPROXY_INIT;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `DYN_HAXPROXY`

```
  ctx->state = HAPROXY_INIT;
  Curl_dyn_init(&ctx->data_out, DYN_HAXPROXY);

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `data_out`

```
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `default`

```
typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `destroy`

```

static void cf_haproxy_destroy(struct Curl_cfilter *cf,
                               struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `do_close`

```
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
}
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `do_connect`

```

  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `done`

```
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
} haproxy_state;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `dynbuf`

```
  int state;
  struct dynbuf data_out;
};
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## E

### `Emit`

```
#endif /* USE_UNIX_SOCKETS */
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `easy_pollset`

```
                                      struct Curl_easy *data,
                                      struct easy_pollset *ps)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `else`

```
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNOWN\r\n"));
  else {
#endif /* USE_UNIX_SOCKETS */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `endif`

```
  else {
#endif /* USE_UNIX_SOCKETS */
  /* Emit the correct prefix for IPv6 */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `enough`

```
  if(cf->conn->unix_domain_socket)
    /* the buffer is large enough to hold this! */
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNO...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `enum`

```

typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## F

### `FALLTHROUGH`

```
    ctx->state = HAPROXY_SEND;
    FALLTHROUGH();
  case HAPROXY_SEND:
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `FALSE`

```
  CURL_TRC_CF(data, cf, "close");
  cf->connected = FALSE;
  cf_haproxy_ctx_reset(cf->ctx);
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `filter`

```
#include "urldata.h"
#include "cfilters.h"
#include "cf-haproxy.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `for`

```
#endif /* USE_UNIX_SOCKETS */
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `free`

```

static void cf_haproxy_ctx_free(struct cf_haproxy_ctx *ctx)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## G

### `goto`

```
    if(result)
      goto out;
    ctx->state = HAPROXY_SEND;
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## H

### `HAPROXY`

```
typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `HAPROXY_DONE`

```
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
} haproxy_state;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `HAPROXY_INIT`

```
typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `HAPROXY_SEND`

```
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `haproxy`

```
#include "cfilters.h"
#include "cf-haproxy.h"
#include "curl_trc.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `haproxy_state`

```
    HAPROXY_DONE      /* all work done */
} haproxy_state;

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `hold`

```
  if(cf->conn->unix_domain_socket)
    /* the buffer is large enough to hold this! */
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNO...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## I

### `IPv6`

```
#endif /* USE_UNIX_SOCKETS */
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `ifdef`

```
  DEBUGASSERT(ctx->state == HAPROXY_INIT);
#ifdef USE_UNIX_SOCKETS
  if(cf->conn->unix_domain_socket)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `info`

```
  else
    client_ip = data->info.primary.local_ip;

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `init`

```
typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `ipv6`

```
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
  if(data->set.str[STRING_HAPROXY_CLIENT_IP])
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `large`

```
  if(cf->conn->unix_domain_socket)
    /* the buffer is large enough to hold this! */
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNO...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `len`

```
  CURLcode result;
  size_t len;

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `local_ip`

```
  else
    client_ip = data->info.primary.local_ip;

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `local_port`

```
                         data->info.primary.remote_ip,
                         data->info.primary.local_port,
                         data->info.pri...
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `multiif`

```
#include "curl_trc.h"
#include "multiif.h"

```

[↑ Back to docs](cf-haproxy_c_docs.md)


## N

### `NULL`

```
{
  struct Curl_cfilter *cf = NULL;
  struct cf_haproxy_ctx *ctx;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `next`

```

  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `not`

```
  if(cf->next->connected && !cf->connected) {
    /* If we are not connected, but the filter "below" is
     * and not waiting on something, we are se...
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `out`

```
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## P

### `PROXY`

```

#if !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `pcf`

```

static CURLcode cf_haproxy_create(struct Curl_cfilter **pcf,
                                  struct Curl_easy *data)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `prefix`

```
#endif /* USE_UNIX_SOCKETS */
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `primary`

```
  else
    client_ip = data->info.primary.local_ip;

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `remote_ip`

```
                         client_ip,
                         data->info.primary.remote_ip,
                         data->info.primary.local_port,
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `remote_port`

```
                         data->info.primary.local_port,
                         data->info.primary.remote_port);

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `result`

```
  struct cf_haproxy_ctx *ctx = cf->ctx;
  CURLcode result;
  const char *tcp_version;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `return`

```
#endif /* USE_UNIX_SOCKETS */
  return result;
}
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `STRCONST`

```
    /* the buffer is large enough to hold this! */
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNOWN\r\n"));
  else {
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `STRING_HAPROXY_CLIENT_IP`

```
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
  if(data->set.str[STRING_HAPROXY_CLIENT_IP])
    client_ip = data->set.str[STRING_HAPROXY_CLIE...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `sending`

```
    /* If we are not connected, but the filter "below" is
     * and not waiting on something, we are sending. */
    Curl_pollset_set_out_only(data, ...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `sent`

```
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `size_t`

```
  CURLcode result;
  size_t len;

```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `sizeof`

```
  (void)data;
  ctx = calloc(1, sizeof(*ctx));
  if(!ctx) {
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `sockindex`

```
      size_t written;
      result = Curl_conn_send(data, cf->sockindex,
                              Curl_dyn_ptr(&ctx->data_out),
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `something`

```
    /* If we are not connected, but the filter "below" is
     * and not waiting on something, we are sending. */
    Curl_pollset_set_out_only(data, ...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `state`

```
typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `static`

```

static void cf_haproxy_ctx_reset(struct cf_haproxy_ctx *ctx)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `struct`

```

struct cf_haproxy_ctx {
  int state;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `switch`

```

  switch(ctx->state) {
  case HAPROXY_INIT:
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## T

### `TCP4`

```
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
  if(data->set.str[STRING_HAPROXY_CLIENT_IP])
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `TCP6`

```
  /* Emit the correct prefix for IPv6 */
  tcp_version = cf->conn->bits.ipv6 ? "TCP6" : "TCP4";
  if(data->set.str[STRING_HAPROXY_CLIENT_IP])
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `TRUE`

```
  if(cf->connected) {
    *done = TRUE;
    return CURLE_OK;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `tcp_version`

```
  CURLcode result;
  const char *tcp_version;
  const char *client_ip;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `tunnel`

```
typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
    HAPROXY_SEND,     /* data_out being sent */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `typedef`

```

typedef enum {
    HAPROXY_INIT,     /* init/default/no tunnel state */
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## U

### `UNKNOWN`

```
    /* the buffer is large enough to hold this! */
    result = Curl_dyn_addn(&ctx->data_out, STRCONST("PROXY UNKNOWN\r\n"));
  else {
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `USE_UNIX_SOCKETS`

```
  DEBUGASSERT(ctx->state == HAPROXY_INIT);
#ifdef USE_UNIX_SOCKETS
  if(cf->conn->unix_domain_socket)
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `unix_domain_socket`

```
#ifdef USE_UNIX_SOCKETS
  if(cf->conn->unix_domain_socket)
    /* the buffer is large enough to hold this! */
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## V

### `void`

```

static void cf_haproxy_ctx_reset(struct cf_haproxy_ctx *ctx)
{
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `waiting`

```
    /* If we are not connected, but the filter "below" is
     * and not waiting on something, we are sending. */
    Curl_pollset_set_out_only(data, ...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `work`

```
    HAPROXY_SEND,     /* data_out being sent */
    HAPROXY_DONE      /* all work done */
} haproxy_state;
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `written`

```
    if(len > 0) {
      size_t written;
      result = Curl_conn_send(data, cf->sockindex,
```

[↑ Back to docs](cf-haproxy_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-haproxy_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-haproxy_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
