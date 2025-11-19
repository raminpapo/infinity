# Keywords Index: cf-https-connect.c

**Source:** `third_party/curl/lib/cf-https-connect.c`
**Total Keywords:** 298

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `add`

```
#ifdef USE_NGHTTP2
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `adjust_pollset`

```

static void cf_hc_adjust_pollset(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `again`

```
    }
    /* set the effective hard timeout again */
    Curl_expire(data, ctx->hard_eyeballs_timeout_ms - elapsed_ms,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `all`

```

struct cf_hc_baller {
  const char *name;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `alpn`

```

  switch(cf->conn->alpn) {
  case CURL_HTTP_VERSION_3:
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `already`

```

  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `any`

```
      CURL_TRC_CF(data, cf, "soft timeout of %dms reached, h3 has not "
                  "seen any data, starting h21",
                  ctx->soft_e...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `assume`

```
  else if(data->state.httpwant >= CURL_HTTP_VERSION_3) {
    /* We assume that silently not even trying H3 is ok here */
    /* TODO: should we fail i...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## B

### `BIT`

```
  int reply_ms;
  BIT(enabled);
  BIT(shutdown);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `baller_connected`

```

static CURLcode baller_connected(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `ballers`

```
  struct cf_hc_ctx *ctx = cf->ctx;
  struct cf_hc_baller *ballers[2];
  size_t i;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `bdone`

```
    struct cf_hc_baller *b = ballers[i];
    bool bdone = FALSE;
    if(!cf_hc_baller_is_active(b) || b->shutdown)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `below`

```
#ifdef USE_NGHTTP2
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `bits`

```

  if(!conn->bits.tls_enable_alpn)
    goto out;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `blocking`

```
                              struct Curl_easy *data,
                              bool blocking, bool *done)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `bool`

```

static bool cf_hc_baller_is_active(struct cf_hc_baller *b)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `both`

```
       (!ctx->h21_baller.enabled || ctx->h21_baller.result)) {
      /* both failed or disabled. we give up */
      CURL_TRC_CF(data, cf, "connect, a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `break`

```
    infof(data, "using HTTP/3");
    break;
  case CURL_HTTP_VERSION_2:
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## C

### `CF_CTRL_CONN_INFO_UPDATE`

```
  Curl_conn_cf_cntrl(cf->next, data, TRUE,
                     CF_CTRL_CONN_INFO_UPDATE, 0, NULL);
  return result;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CF_HC_CONNECT`

```
  CF_HC_INIT,
  CF_HC_CONNECT,
  CF_HC_SUCCESS,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CF_HC_FAILURE`

```
  CF_HC_SUCCESS,
  CF_HC_FAILURE
} cf_hc_state;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CF_HC_INIT`

```
typedef enum {
  CF_HC_INIT,
  CF_HC_CONNECT,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CF_HC_SUCCESS`

```
  CF_HC_CONNECT,
  CF_HC_SUCCESS,
  CF_HC_FAILURE
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CF_QUERY_CONNECT_REPLY_MS`

```
  if(b->reply_ms < 0)
    b->cf->cft->query(b->cf, data, CF_QUERY_CONNECT_REPLY_MS,
                      &b->reply_ms, NULL);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
    }
    case CF_QUERY_TIMER_APPCONNECT: {
      struct curltime *when = pres2;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
    switch(query) {
    case CF_QUERY_TIMER_CONNECT: {
      struct curltime *when = pres2;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CONNECT`

```
  CF_HC_INIT,
  CF_HC_CONNECT,
  CF_HC_SUCCESS,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURLE_OK`

```
  }
  b->result = CURLE_OK;
  b->reply_ms = -1;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ctx) {
    result = CURLE_OUT_OF_MEMORY;
    goto out;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURL_CF_SSL_ENABLE`

```
  b->result = Curl_cf_setup_insert_after(cf, data, ctx->remotehost,
                                         transport, CURL_CF_SSL_ENABLE);
  b->cf =...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
    break;
  case CURL_HTTP_VERSION_2:
#ifdef USE_NGHTTP2
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
  switch(cf->conn->alpn) {
  case CURL_HTTP_VERSION_3:
    infof(data, "using HTTP/3");
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURL_HTTP_VERSION_3ONLY`

```

  if(data->state.httpwant == CURL_HTTP_VERSION_3ONLY) {
    result = Curl_conn_may_http3(data, conn);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  0,
  CURL_LOG_LVL_NONE,
  cf_hc_destroy,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURL_TRC_CF`

```

  CURL_TRC_CF(data, cf, "connect+handshake %s: %dms, 1st data: %dms",
              winner->name, (int)Curl_timediff(Curl_now(), winner->started),
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `CURLcode`

```
  struct Curl_cfilter *cf;
  CURLcode result;
  struct curltime started;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_http_connect, ctx);
  if(result)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_def_cntrl`

```
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_def_conn_is_alive`

```
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  cf_hc_query,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_def_get_host`

```
  cf_hc_shutdown,
  Curl_cf_def_get_host,
  cf_hc_adjust_pollset,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_def_recv`

```
  Curl_cf_def_send,
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_def_send`

```
  cf_hc_data_pending,
  Curl_cf_def_send,
  Curl_cf_def_recv,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_https_setup`

```

CURLcode Curl_cf_https_setup(struct Curl_easy *data,
                             struct connectdata *conn,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cf_setup_insert_after`

```
  b->started = Curl_now();
  b->result = Curl_cf_setup_insert_after(cf, data, ctx->remotehost,
                                         transport, CUR...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cfilter`

```
  const char *name;
  struct Curl_cfilter *cf;
  CURLcode result;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cft_http_connect`

```

struct Curl_cftype Curl_cft_http_connect = {
  "HTTPS-CONNECT",
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_http_connect = {
  "HTTPS-CONNECT",
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_conn_cf_add`

```
    goto out;
  Curl_conn_cf_add(data, conn, sockindex, cf);
out:
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_conn_cf_adjust_pollset`

```
        continue;
      Curl_conn_cf_adjust_pollset(b->cf, data, ps);
    }
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_conn_cf_close`

```
  if(b->cf) {
    Curl_conn_cf_close(b->cf, data);
    Curl_conn_cf_discard_chain(&b->cf, data);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_conn_cf_cntrl`

```
  cf->connected = TRUE;
  Curl_conn_cf_cntrl(cf->next, data, TRUE,
                     CF_CTRL_CONN_INFO_UPDATE, 0, NULL);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_conn_cf_connect`

```
  cf->next = b->cf;
  b->result = Curl_conn_cf_connect(cf->next, data, FALSE, done);
  b->cf = cf->next; /* it might mutate */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_conn_cf_discard_chain`

```
    Curl_conn_cf_close(b->cf, data);
    Curl_conn_cf_discard_chain(&b->cf, data);
    b->cf = NULL;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_conn_may_http3`

```
  if(data->state.httpwant == CURL_HTTP_VERSION_3ONLY) {
    result = Curl_conn_may_http3(data, conn);
    if(result) /* cannot do it */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_dns_entry`

```
  cf_hc_state state;
  const struct Curl_dns_entry *remotehost;
  struct curltime started;  /* when connect started */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_easy`

```
static void cf_hc_baller_reset(struct cf_hc_baller *b,
                               struct Curl_easy *data)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_expire`

```
    /* set the effective hard timeout again */
    Curl_expire(data, ctx->hard_eyeballs_timeout_ms - elapsed_ms,
                EXPIRE_ALPN_EYEBALLS)...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_http2_switch_at`

```
     * closes, we tear it down for a fresh reconnect */
    result = Curl_http2_switch_at(cf, data);
    if(result) {
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_now`

```
  cf->next = NULL;
  b->started = Curl_now();
  b->result = Curl_cf_setup_insert_after(cf, data, ctx->remotehost,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_safefree`

```
  cf_hc_reset(cf, data);
  Curl_safefree(ctx);
}
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_timediff`

```
  CURL_TRC_CF(data, cf, "connect+handshake %s: %dms, 1st data: %dms",
              winner->name, (int)Curl_timediff(Curl_now(), winner->started),
   ...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Curl_timediff_us`

```
  if(cfb && !cfb->cft->query(cfb, data, query, NULL, &t)) {
    if((t.tv_sec || t.tv_usec) && Curl_timediff_us(t, tmax) > 0)
      tmax = t;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `calloc`

```
  (void)data;
  ctx = calloc(1, sizeof(*ctx));
  if(!ctx) {
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cannot`

```
    result = Curl_conn_may_http3(data, conn);
    if(result) /* cannot do it */
      goto out;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `case`

```
  switch(cf->conn->alpn) {
  case CURL_HTTP_VERSION_3:
    infof(data, "using HTTP/3");
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_get_max_baller_time`

```

static struct curltime cf_get_max_baller_time(struct Curl_cfilter *cf,
                                              struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_adjust_pollset`

```

static void cf_hc_adjust_pollset(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller`

```

struct cf_hc_baller {
  const char *name;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller_connect`

```

static CURLcode cf_hc_baller_connect(struct cf_hc_baller *b,
                                     struct Curl_cfilter *cf,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller_data_pending`

```

static bool cf_hc_baller_data_pending(struct cf_hc_baller *b,
                                      const struct Curl_easy *data)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller_has_started`

```

static bool cf_hc_baller_has_started(struct cf_hc_baller *b)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller_init`

```

static void cf_hc_baller_init(struct cf_hc_baller *b,
                              struct Curl_cfilter *cf,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller_is_active`

```

static bool cf_hc_baller_is_active(struct cf_hc_baller *b)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller_reply_ms`

```

static int cf_hc_baller_reply_ms(struct cf_hc_baller *b,
                                 struct Curl_easy *data)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_baller_reset`

```

static void cf_hc_baller_reset(struct cf_hc_baller *b,
                               struct Curl_easy *data)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_close`

```

static void cf_hc_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_connect`

```

static CURLcode cf_hc_connect(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_create`

```

static CURLcode cf_hc_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_ctx`

```

struct cf_hc_ctx {
  cf_hc_state state;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_data_pending`

```

static bool cf_hc_data_pending(struct Curl_cfilter *cf,
                               const struct Curl_easy *data)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_destroy`

```

static void cf_hc_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_query`

```

static CURLcode cf_hc_query(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_reset`

```

static void cf_hc_reset(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_shutdown`

```

static CURLcode cf_hc_shutdown(struct Curl_cfilter *cf,
                               struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_hc_state`

```
  CF_HC_FAILURE
} cf_hc_state;

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cf_http_connect_add`

```

static CURLcode cf_http_connect_add(struct Curl_easy *data,
                                    struct connectdata *conn,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cfb`

```
  struct cf_hc_ctx *ctx = cf->ctx;
  struct Curl_cfilter *cfb;
  struct curltime t, tmax;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cfilters`

```
#include "curl_trc.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `cft`

```
  if(b->reply_ms < 0)
    b->cf->cft->query(b->cf, data, CF_QUERY_CONNECT_REPLY_MS,
                      &b->reply_ms, NULL);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `char`

```
struct cf_hc_baller {
  const char *name;
  struct Curl_cfilter *cf;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `check`

```
    if(cf_hc_baller_is_active(&ctx->h21_baller)) {
      CURL_TRC_CF(data, cf, "connect, check h21");
      result = cf_hc_baller_connect(&ctx->h21_ba...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `close`

```
  if(b->cf) {
    Curl_conn_cf_close(b->cf, data);
    Curl_conn_cf_discard_chain(&b->cf, data);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `closes`

```
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
    result = Curl_http2_s...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "multiif.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "multiif.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `connectdata`

```
static CURLcode cf_http_connect_add(struct Curl_easy *data,
                                    struct connectdata *conn,
                            ...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `connected`

```

static CURLcode baller_connected(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `const`

```
struct cf_hc_baller {
  const char *name;
  struct Curl_cfilter *cf;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `continue`

```
  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
  ballers[0] = &c...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `ctx`

```

struct cf_hc_ctx {
  cf_hc_state state;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `curl_trc`

```
#include <curl/curl.h>
#include "curl_trc.h"
#include "cfilters.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `curltime`

```
  CURLcode result;
  struct curltime started;
  int reply_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(winner->cf);
  if(winner != &ctx->h3_baller)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `data_pending`

```

static bool cf_hc_baller_data_pending(struct cf_hc_baller *b,
                                      const struct Curl_easy *data)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `default`

```
    break;
  default:
    infof(data, "using HTTP/1.x");
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `defaults`

```
{
  bool try_h3 = FALSE, try_h21 = TRUE; /* defaults, for now */
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `destroy`

```

static void cf_hc_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `disabled`

```
       (!ctx->h21_baller.enabled || ctx->h21_baller.result)) {
      /* both failed or disabled. we give up */
      CURL_TRC_CF(data, cf, "connect, a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `dms`

```

  CURL_TRC_CF(data, cf, "connect+handshake %s: %dms, 1st data: %dms",
              winner->name, (int)Curl_timediff(Curl_now(), winner->started),
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `do_close`

```
  if(cf->next) {
    cf->next->cft->do_close(cf->next, data);
    Curl_conn_cf_discard_chain(&cf->next, data);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `do_shutdown`

```
      continue;
    b->result = b->cf->cft->do_shutdown(b->cf, data, &bdone);
    if(b->result || bdone)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `done`

```
                                     struct Curl_easy *data,
                                     bool *done)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `down`

```
  BIT(enabled);
  BIT(shutdown);
};
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## E

### `EXPIRE_ALPN_EYEBALLS`

```
    Curl_expire(data, ctx->hard_eyeballs_timeout_ms - elapsed_ms,
                EXPIRE_ALPN_EYEBALLS);
  }
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `easy_pollset`

```
                                  struct Curl_easy *data,
                                  struct easy_pollset *ps)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `effective`

```
    }
    /* set the effective hard timeout again */
    Curl_expire(data, ctx->hard_eyeballs_timeout_ms - elapsed_ms,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `elapsed_ms`

```
  struct cf_hc_ctx *ctx = cf->ctx;
  timediff_t elapsed_ms;

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `else`

```
    }
    else if(ctx->h21_baller.enabled)
      cf_hc_baller_init(&ctx->h21_baller, cf, data, "h21",
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `enabled`

```
  int reply_ms;
  BIT(enabled);
  BIT(shutdown);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `endif`

```
    }
#endif
    infof(data, "using HTTP/2");
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `enum`

```

typedef enum {
  CF_HC_INIT,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `even`

```
  else if(data->state.httpwant >= CURL_HTTP_VERSION_3) {
    /* We assume that silently not even trying H3 is ok here */
    /* TODO: should we fail i...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## F

### `FALLTHROUGH`

```
    ctx->state = CF_HC_CONNECT;
    FALLTHROUGH();

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `FALSE`

```
  cf->next = b->cf;
  b->result = Curl_conn_cf_connect(cf->next, data, FALSE, done);
  b->cf = cf->next; /* it might mutate */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `fail`

```
       (!ctx->h21_baller.enabled || ctx->h21_baller.result)) {
      /* both failed or disabled. we give up */
      CURL_TRC_CF(data, cf, "connect, a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `failed`

```
       (!ctx->h21_baller.enabled || ctx->h21_baller.result)) {
      /* both failed or disabled. we give up */
      CURL_TRC_CF(data, cf, "connect, a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `fails`

```

  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `filter`

```
#include "curl_trc.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `for`

```
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
    result = Curl_http2_s...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `free`

```
  cf_hc_reset(cf, data);
  Curl_safefree(ctx);
}
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `fresh`

```
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
    result = Curl_http2_s...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## G

### `give`

```
       (!ctx->h21_baller.enabled || ctx->h21_baller.result)) {
      /* both failed or disabled. we give up */
      CURL_TRC_CF(data, cf, "connect, a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `goto`

```
        result = baller_connected(cf, data, &ctx->h3_baller);
        goto out;
      }
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## H

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `HTTPS`

```
struct Curl_cftype Curl_cft_http_connect = {
  "HTTPS-CONNECT",
  0,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `h21`

```
  struct cf_hc_baller h3_baller;
  struct cf_hc_baller h21_baller;
  unsigned int soft_eyeballs_timeout_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `h21_baller`

```
  struct cf_hc_baller h3_baller;
  struct cf_hc_baller h21_baller;
  unsigned int soft_eyeballs_timeout_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `h3_baller`

```
  CURLcode result;          /* overall result */
  struct cf_hc_baller h3_baller;
  struct cf_hc_baller h21_baller;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `handshake`

```

  CURL_TRC_CF(data, cf, "connect+handshake %s: %dms, 1st data: %dms",
              winner->name, (int)Curl_timediff(Curl_now(), winner->started),
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `happy_eyeballs_timeout`

```
    ctx->result = CURLE_OK;
    ctx->hard_eyeballs_timeout_ms = data->set.happy_eyeballs_timeout;
    ctx->soft_eyeballs_timeout_ms = data->set.happy_...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `hard`

```
  unsigned int soft_eyeballs_timeout_ms;
  unsigned int hard_eyeballs_timeout_ms;
};
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `hard_eyeballs_timeout_ms`

```
  unsigned int soft_eyeballs_timeout_ms;
  unsigned int hard_eyeballs_timeout_ms;
};
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `has`

```

static bool cf_hc_baller_has_started(struct cf_hc_baller *b)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `has_data_pending`

```
{
  return b->cf && !b->result && b->cf->cft->has_data_pending(b->cf, data);
}
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `here`

```
  else if(data->state.httpwant >= CURL_HTTP_VERSION_3) {
    /* We assume that silently not even trying H3 is ok here */
    /* TODO: should we fail i...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `http2`

```
#include "cf-https-connect.h"
#include "http2.h"
#include "vquic/vquic.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `httpwant`

```

  if(data->state.httpwant == CURL_HTTP_VERSION_3ONLY) {
    result = Curl_conn_may_http3(data, conn);
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `ifdef`

```
  case CURL_HTTP_VERSION_2:
#ifdef USE_NGHTTP2
    /* Using nghttp2, we add the filter "below" us, so when the conn
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `infof`

```
  case CURL_HTTP_VERSION_3:
    infof(data, "using HTTP/3");
    break;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `init`

```

static void cf_hc_baller_init(struct cf_hc_baller *b,
                              struct Curl_cfilter *cf,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `instead`

```
    /* We assume that silently not even trying H3 is ok here */
    /* TODO: should we fail instead? */
    try_h3 = (Curl_conn_may_http3(data, conn) ...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `memset`

```

  memset(&tmax, 0, sizeof(tmax));
  memset(&t, 0, sizeof(t));
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `might`

```
  b->result = Curl_conn_cf_connect(cf->next, data, FALSE, done);
  b->cf = cf->next; /* it might mutate */
  cf->next = save;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `multiif`

```
#include "connect.h"
#include "multiif.h"
#include "cf-https-connect.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `mutate`

```
  b->result = Curl_conn_cf_connect(cf->next, data, FALSE, done);
  b->cf = cf->next; /* it might mutate */
  cf->next = save;
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## N

### `NULL`

```
    Curl_conn_cf_discard_chain(&b->cf, data);
    b->cf = NULL;
  }
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `name`

```
struct cf_hc_baller {
  const char *name;
  struct Curl_cfilter *cf;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `next`

```
  struct cf_hc_ctx *ctx = cf->ctx;
  struct Curl_cfilter *save = cf->next;

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `nghttp2`

```
#ifdef USE_NGHTTP2
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `not`

```
    if(cf_hc_baller_reply_ms(&ctx->h3_baller, data) < 0) {
      CURL_TRC_CF(data, cf, "soft timeout of %dms reached, h3 has not "
                  "...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `now`

```
  cf->next = NULL;
  b->started = Curl_now();
  b->result = Curl_cf_setup_insert_after(cf, data, ctx->remotehost,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `num`

```

typedef enum {
  CF_HC_INIT,
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## O

### `one`

```
                                     struct Curl_easy *data,
                                     bool *done)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `others`

```
  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
  ballers[0] = &c...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `out`

```
  struct cf_hc_baller h21_baller;
  unsigned int soft_eyeballs_timeout_ms;
  unsigned int hard_eyeballs_timeout_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `overall`

```
  struct curltime started;  /* when connect started */
  CURLcode result;          /* overall result */
  struct cf_hc_baller h3_baller;
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `pcf`

```

static CURLcode cf_hc_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `pres1`

```
                            struct Curl_easy *data,
                            int query, int *pres1, void *pres2)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `pres2`

```
                            struct Curl_easy *data,
                            int query, int *pres1, void *pres2)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## Q

### `query`

```
  if(b->reply_ms < 0)
    b->cf->cft->query(b->cf, data, CF_QUERY_CONNECT_REPLY_MS,
                      &b->reply_ms, NULL);
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## R

### `reached`

```
  if(elapsed_ms >= ctx->hard_eyeballs_timeout_ms) {
    CURL_TRC_CF(data, cf, "hard timeout of %dms reached, starting h21",
                ctx->hard_...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `reconnect`

```
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
    result = Curl_http2_s...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `remotehost`

```
  cf_hc_state state;
  const struct Curl_dns_entry *remotehost;
  struct curltime started;  /* when connect started */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `reply_ms`

```
  struct curltime started;
  int reply_ms;
  BIT(enabled);
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `result`

```
  struct Curl_cfilter *cf;
  CURLcode result;
  struct curltime started;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `return`

```
{
  return b->enabled && b->cf && !b->result;
}
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `save`

```
  struct cf_hc_ctx *ctx = cf->ctx;
  struct Curl_cfilter *save = cf->next;

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `seen`

```
      CURL_TRC_CF(data, cf, "soft timeout of %dms reached, h3 has not "
                  "seen any data, starting h21",
                  ctx->soft_e...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `shutdown`

```
  BIT(enabled);
  BIT(shutdown);
};
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `shutting`

```
  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
  ballers[0] = &c...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `silently`

```
  else if(data->state.httpwant >= CURL_HTTP_VERSION_3) {
    /* We assume that silently not even trying H3 is ok here */
    /* TODO: should we fail i...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `size_t`

```
  struct cf_hc_baller *ballers[2];
  size_t i;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `sizeof`

```
  ballers[1] = &ctx->h21_baller;
  for(i = 0; i < sizeof(ballers)/sizeof(ballers[0]); i++) {
    struct cf_hc_baller *b = ballers[i];
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `sockindex`

```
                                    struct connectdata *conn,
                                    int sockindex,
                                    c...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `socks`

```
    }
    CURL_TRC_CF(data, cf, "adjust_pollset -> %d socks", ps->num);
  }
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `soft`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `soft_eyeballs_timeout_ms`

```
  struct cf_hc_baller h21_baller;
  unsigned int soft_eyeballs_timeout_ms;
  unsigned int hard_eyeballs_timeout_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `started`

```
  CURLcode result;
  struct curltime started;
  int reply_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `starting`

```
  if(elapsed_ms >= ctx->hard_eyeballs_timeout_ms) {
    CURL_TRC_CF(data, cf, "hard timeout of %dms reached, starting h21",
                ctx->hard_...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `state`

```
  CF_HC_FAILURE
} cf_hc_state;

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `static`

```

static void cf_hc_baller_reset(struct cf_hc_baller *b,
                               struct Curl_easy *data)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `struct`

```

struct cf_hc_baller {
  const char *name;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `switch`

```

  switch(cf->conn->alpn) {
  case CURL_HTTP_VERSION_3:
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## T

### `TODO`

```
    /* We assume that silently not even trying H3 is ok here */
    /* TODO: should we fail instead? */
    try_h3 = (Curl_conn_may_http3(data, conn) ...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `TRNSPRT_QUIC`

```
    if(ctx->h3_baller.enabled) {
      cf_hc_baller_init(&ctx->h3_baller, cf, data, "h3", TRNSPRT_QUIC);
      if(ctx->h21_baller.enabled)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `TRUE`

```
  ctx->state = CF_HC_SUCCESS;
  cf->connected = TRUE;
  Curl_conn_cf_cntrl(cf->next, data, TRUE,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `tear`

```
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
    result = Curl_http2_s...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `that`

```

  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `time_to_start_h21`

```

static bool time_to_start_h21(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `timediff_t`

```
  struct cf_hc_ctx *ctx = cf->ctx;
  timediff_t elapsed_ms;

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `timeout`

```
  struct cf_hc_baller h21_baller;
  unsigned int soft_eyeballs_timeout_ms;
  unsigned int hard_eyeballs_timeout_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `tls_enable_alpn`

```

  if(!conn->bits.tls_enable_alpn)
    goto out;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `tmax`

```
  struct Curl_cfilter *cfb;
  struct curltime t, tmax;

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `transport`

```
                              const char *name,
                              int transport)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `treat`

```
    if(b->result || bdone)
      b->shutdown = TRUE; /* treat a failed shutdown as done */
  }
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `try_h21`

```
                             const struct Curl_dns_entry *remotehost,
                             bool try_h3, bool try_h21)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `try_h3`

```
                             const struct Curl_dns_entry *remotehost,
                             bool try_h3, bool try_h21)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `trying`

```
  else if(data->state.httpwant >= CURL_HTTP_VERSION_3) {
    /* We assume that silently not even trying H3 is ok here */
    /* TODO: should we fail i...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `tv_sec`

```
  if(cfb && !cfb->cft->query(cfb, data, query, NULL, &t)) {
    if((t.tv_sec || t.tv_usec) && Curl_timediff_us(t, tmax) > 0)
      tmax = t;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `tv_usec`

```
  if(cfb && !cfb->cft->query(cfb, data, query, NULL, &t)) {
    if((t.tv_sec || t.tv_usec) && Curl_timediff_us(t, tmax) > 0)
      tmax = t;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `typedef`

```

typedef enum {
  CF_HC_INIT,
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## U

### `USE_HYPER`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(USE_HYPER)

```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `USE_NGHTTP2`

```
  case CURL_HTTP_VERSION_2:
#ifdef USE_NGHTTP2
    /* Using nghttp2, we add the filter "below" us, so when the conn
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `Using`

```
#ifdef USE_NGHTTP2
    /* Using nghttp2, we add the filter "below" us, so when the conn
     * closes, we tear it down for a fresh reconnect */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `unsigned`

```
  struct cf_hc_baller h21_baller;
  unsigned int soft_eyeballs_timeout_ms;
  unsigned int hard_eyeballs_timeout_ms;
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `until`

```
  /* shutdown all ballers that have not done so already. If one fails,
   * continue shutting down others until all are shutdown. */
  ballers[0] = &c...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `using`

```
  case CURL_HTTP_VERSION_3:
    infof(data, "using HTTP/3");
    break;
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## V

### `void`

```

static void cf_hc_baller_reset(struct cf_hc_baller *b,
                               struct Curl_easy *data)
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `vquic`

```
#include "http2.h"
#include "vquic/vquic.h"

```

[↑ Back to docs](cf-https-connect_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `when`

```
  const struct Curl_dns_entry *remotehost;
  struct curltime started;  /* when connect started */
  CURLcode result;          /* overall result */
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `winner`

```
                                 struct Curl_easy *data,
                                 struct cf_hc_baller *winner)
{
```

[↑ Back to docs](cf-https-connect_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-https-connect_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-https-connect_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
