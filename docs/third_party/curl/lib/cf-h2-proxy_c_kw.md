# Keywords Index: cf-h2-proxy.c

**Source:** `third_party/curl/lib/cf-h2-proxy.c`
**Total Keywords:** 500

---


## A

### `ALL`

```
    data->state.authproxy.multipass = FALSE;
    FALLTHROUGH();
  case H2_TUNNEL_FAILED:
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `AND`

```
       * FIXME: there is no way to HOLD all transfers that use this
       * proxy connection AND to UNHOLD all of them again when the
       * window...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Authenticate`

```
  if(ts->resp->status == 401) {
    auth_reply = Curl_dynhds_cget(&ts->resp->headers, "WWW-Authenticate");
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `aborted`

```
  if(check <= 0) {
    failf(data, "Proxy CONNECT aborted due to timeout");
    result = CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `access`

```

/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `accidentally`

```
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally used for the document reque...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ack`

```
static int proxy_h2_client_new(struct Curl_cfilter *cf,
                               nghttp2_session_callbacks *cbs)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `added`

```
  else if(ctx->tunnel.upload_blocked_len) {
    /* the data in `buf` has already been submitted or added to the
     * buffers, but have been EAGAINed...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `after`

```
       make sure that it is not accidentally used for the document request
       after we have connected. So let's free and clear it here. */
    Cur...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `again`

```
  /* with 1.50.0 */
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `against`

```
  /* with 1.50.0 */
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `alive`

```

static bool proxy_h2_connisalive(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `all`

```
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally used for the document reque...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `already`

```
  else if(ctx->tunnel.upload_blocked_len) {
    /* the data in `buf` has already been submitted or added to the
     * buffers, but have been EAGAINed...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `although`

```
  else if(!Curl_bufq_is_empty(&ctx->tunnel.sendbuf)) {
    /* although we wrote everything that nghttp2 wants to send now,
     * there is data left i...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `always`

```

    /* status: always comes first, we might get more than one response,
     * link the previous ones for keepers */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `announce`

```
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETTINGS may announce a much la...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `any`

```
  if(ctx->tunnel.has_final_response) {
    /* we do not do anything with trailers for tunnel streams */
    return 0;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `anymore`

```
                "connection", ctx->tunnel.stream_id);
    connclose(cf->conn, "REFUSED_STREAM"); /* do not use this anymore */
    *err = CURLE_RECV_E...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `anything`

```
  if(ctx->tunnel.has_final_response) {
    /* we do not do anything with trailers for tunnel streams */
    return 0;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `anyway`

```
    else if(result != CURLE_AGAIN) {
      /* the read failed so let's say this is dead anyway */
      alive = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `aprintf`

```
  ts->authority = /* host:port with IPv6 support */
    aprintf("%s%s%s:%d", ipv6_ip?"[":"", hostname, ipv6_ip?"]":"", port);
  if(!ts->authority)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `aptr`

```
       after we have connected. So let's free and clear it here. */
    Curl_safefree(data->state.aptr.proxyuserpwd);
    break;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `assigned`

```
 * This function returns 0 if it succeeds, or -1 and error code will
 * be assigned to *err.
 */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `assume`

```
       * due to exhaustion. The (initial) SETTINGS may announce a much larger
       * window and *assume* that we treat this like a WINDOW_UPDATE. So...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `attempt`

```
    case H2_TUNNEL_INIT:
      /* Prepare the CONNECT request and make a first attempt to send. */
      CURL_TRC_CF(data, cf, "[0] CONNECT start for ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `auth`

```
  struct bufq sendbuf;
  char *authority;
  int32_t stream_id;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `auth_reply`

```
  CURLcode result = CURLE_OK;
  struct dynhds_entry *auth_reply = NULL;
  (void)cf;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `authority`

```
  struct bufq sendbuf;
  char *authority;
  int32_t stream_id;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `authorization`

```
    ts->state = new_state;
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `authproxy`

```
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
    data->state.authproxy.multipass = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `avoid`

```
    /* data pending and no fatal error to report. Need to trigger
     * draining to avoid stalling when no socket events happen. */
    drain_tunnel(...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## B

### `BIT`

```
  h2_tunnel_state state;
  BIT(has_final_response);
  BIT(closed);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `BLOCK`

```
    if(result == CURLE_AGAIN) {
      return NGHTTP2_ERR_WOULDBLOCK;
    }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  Curl_bufq_init2(&ts->recvbuf, PROXY_H2_CHUNK_SIZE, H2_TUNNEL_RECV_CHUNKS,
                  BUFQ_OPT_SOFT_LIMIT);
  Curl_bufq_init(&ts->sendbuf, PRO...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `been`

```
       stream->status_code. Fuzzing has proven this can still be reached
       without status code having been set. */
    if(!ctx->tunnel.resp)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `before`

```
  if(*input_pending) {
    /* This happens before we have sent off a request and the connection is
       not in use by any other transfer, there shou...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `being`

```
    H2_TUNNEL_INIT,     /* init/default/no tunnel state */
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H2_TUNNEL_RESPONSE, /* CONN...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `bits`

```
{
  unsigned char bits;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `blen`

```
static ssize_t on_session_send(nghttp2_session *h2,
                              const uint8_t *buf, size_t blen,
                              int f...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `blocked`

```
  uint32_t error;
  size_t upload_blocked_len;
  h2_tunnel_state state;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `blocked_len`

```
  uint32_t error;
  size_t upload_blocked_len;
  h2_tunnel_state state;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `blocking`

```
                                    struct Curl_easy *data,
                                    bool blocking, bool *done)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `body`

```
  case H2_TUNNEL_CONNECT:
    data->req.ignorebody = FALSE;
    break;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `bool`

```
  int port;
  bool ipv6_ip;
  CURLcode result;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `break`

```
    data->req.ignorebody = FALSE;
    break;
  default:
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `buf`

```
#include "curl_trc.h"
#include "bufq.h"
#include "dynbuf.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `buffer`

```

  struct bufq inbufq;  /* network receive buffer */
  struct bufq outbufq; /* network send buffer */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `buffered`

```
  if(!Curl_bufq_is_empty(&ctx->tunnel.sendbuf)) {
    /* req body data is buffered, resume the potentially suspended stream */
    rv = nghttp2_sessio...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `buffers`

```
    /* the data in `buf` has already been submitted or added to the
     * buffers, but have been EAGAINed on the last invocation. */
    DEBUGASSERT(...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `buflen`

```
static ssize_t proxy_nw_in_reader(void *reader_ctx,
                                  unsigned char *buf, size_t buflen,
                             ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `bufq`

```
#include "curl_trc.h"
#include "bufq.h"
#include "dynbuf.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `bytes`

```
    rv = nghttp2_session_mem_recv(ctx->h2, (const uint8_t *)buf, blen);
    CURL_TRC_CF(data, cf, "[0] %zu bytes to nghttp2 -> %zd", blen, rv);
    if...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## C

### `CF_CTX_CALL_DATA`

```
/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CF_DATA_CURRENT`

```
  if(cf) {
    struct Curl_easy *data = CF_DATA_CURRENT(cf);
    nread = Curl_conn_cf_recv(cf->next, data, (char *)buf, buflen, err);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CF_DATA_RESTORE`

```
  }
  CF_DATA_RESTORE(cf, save);
  return result;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CF_DATA_SAVE`

```

  CF_DATA_SAVE(save, cf, data);
  if(!ctx->h2) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
  "H2-PROXY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CF_TYPE_PROXY`

```
  "H2-PROXY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CONNECT`

```
    H2_TUNNEL_INIT,     /* init/default/no tunnel state */
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H2_TUNNEL_RESPONSE, /* CONN...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_AGAIN`

```
  if(nwritten < 0) {
    if(result == CURLE_AGAIN) {
      CURL_TRC_CF(data, cf, "[0] flush nw send buffer(%zu) -> EAGAIN",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_HTTP2`

```
            nghttp2_strerror(rc), rc);
      result = CURLE_HTTP2;
      goto out;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_HTTP2_STREAM`

```
          ctx->tunnel.error);
    *err = CURLE_HTTP2_STREAM;
    return -1;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    failf(data, "Proxy CONNECT aborted due to timeout");
    result = CURLE_OPERATION_TIMEDOUT;
    goto out;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ts->authority)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_RECV_ERROR`

```
            "%zd:%s", rv, nghttp2_strerror((int)rv));
      *err = CURLE_RECV_ERROR;
      return -1;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLE_SEND_ERROR`

```
                nghttp2_strerror(rv), rv);
    return CURLE_SEND_ERROR;
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_CSELECT_IN`

```
  (void)cf;
  bits = CURL_CSELECT_IN;
  if(!tunnel->closed && !tunnel->reset && tunnel->upload_blocked_len)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_CSELECT_OUT`

```
  if(!tunnel->closed && !tunnel->reset && tunnel->upload_blocked_len)
    bits |= CURL_CSELECT_OUT;
  if(data->state.select_bits != bits) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if defined(USE_NGHTTP2) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
                                  void *userp);
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static int proxy_h2_on_frame_send(nghttp2_session *session,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_EAGAIN`

```

    /* Whatever the cause, we need to return CURL_EAGAIN for this call.
     * We have unwritten state that needs us being invoked again and EAGAIN
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  CURL_LOG_LVL_NONE,
  cf_h2_proxy_destroy,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_TRC_CF`

```
  case H2_TUNNEL_INIT:
    CURL_TRC_CF(data, cf, "[%d] new tunnel state 'init'", ts->stream_id);
    tunnel_stream_clear(ts);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURL_WANT_SEND`

```
       * To be safe, we UNHOLD a stream in order not to stall. */
      if(CURL_WANT_SEND(data)) {
        drain_tunnel(cf, data, &ctx->tunnel);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `CURLcode`

```

static CURLcode tunnel_stream_init(struct Curl_cfilter *cf,
                                    struct tunnel_stream *ts)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Call`

```

  /* Call the nghttp2 send loop and flush to write ALL buffered data,
   * headers and/or request body completely out to the network */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Connect`

```

  /* Connect the lower filters first */
  if(!cf->next->connected) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Couldn`

```
  if(rc) {
    failf(data, "Couldn't initialize nghttp2 callbacks");
    goto out;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_free`

```
  Curl_http_resp_free(ts->resp);
  Curl_bufq_free(&ts->recvbuf);
  Curl_bufq_free(&ts->sendbuf);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_init`

```
  ts->stream_id = -1;
  Curl_bufq_init2(&ts->recvbuf, PROXY_H2_CHUNK_SIZE, H2_TUNNEL_RECV_CHUNKS,
                  BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_init2`

```
  ts->stream_id = -1;
  Curl_bufq_init2(&ts->recvbuf, PROXY_H2_CHUNK_SIZE, H2_TUNNEL_RECV_CHUNKS,
                  BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_is_empty`

```
  (void)data;
  if(Curl_bufq_is_empty(&ctx->outbufq))
    return CURLE_OK;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_is_full`

```
        Curl_bufq_is_empty(&ctx->inbufq) && /* and we consumed our input */
        !Curl_bufq_is_full(&ctx->tunnel.recvbuf)) {

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_len`

```
      CURL_TRC_CF(data, cf, "[0] flush nw send buffer(%zu) -> EAGAIN",
                  Curl_bufq_len(&ctx->outbufq));
      ctx->nw_out_blocked = 1;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_pass`

```

  nwritten = Curl_bufq_pass(&ctx->outbufq, proxy_h2_nw_out_writer, cf,
                            &result);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_peek`

```

  while(Curl_bufq_peek(&ctx->inbufq, &buf, &blen)) {

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_read`

```

  nread = Curl_bufq_read(&ts->sendbuf, buf, length, &result);
  if(nread < 0) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_skip`

```
    }
    Curl_bufq_skip(&ctx->inbufq, (size_t)rv);
    if(Curl_bufq_is_empty(&ctx->inbufq)) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_slurp`

```

    nread = Curl_bufq_slurp(&ctx->inbufq, proxy_nw_in_reader, cf, &result);
    CURL_TRC_CF(data, cf, "[0] read %zu bytes nw data -> %zd, %d",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_write`

```

  nwritten = Curl_bufq_write_pass(&ctx->outbufq, buf, blen,
                                  proxy_h2_nw_out_writer, cf, &result);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_bufq_write_pass`

```

  nwritten = Curl_bufq_write_pass(&ctx->outbufq, buf, blen,
                                  proxy_h2_nw_out_writer, cf, &result);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf_h2_proxy, &Curl_cft_h2_proxy, ctx);
  if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cf_def_cntrl`

```
  cf_h2_proxy_recv,
  Curl_cf_def_cntrl,
  cf_h2_proxy_is_alive,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  cf_h2_proxy_is_alive,
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cf_def_query`

```
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
};
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cf_h2_proxy_insert_after`

```

CURLcode Curl_cf_h2_proxy_insert_after(struct Curl_cfilter *cf,
                                       struct Curl_easy *data)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cf_http_proxy_get_host`

```
  cf_h2_proxy_shutdown,
  Curl_cf_http_proxy_get_host,
  cf_h2_proxy_adjust_pollset,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cfilter`

```

static CURLcode tunnel_stream_init(struct Curl_cfilter *cf,
                                    struct tunnel_stream *ts)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cft_h2_proxy`

```

struct Curl_cftype Curl_cft_h2_proxy = {
  "H2-PROXY",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_h2_proxy = {
  "H2-PROXY",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_client_reset`

```
    Curl_req_soft_reset(&data->req, data);
    Curl_client_reset(data);
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_conn_cf_connect`

```
  if(!cf->next->connected) {
    result = Curl_conn_cf_connect(cf->next, data, blocking, done);
    if(result || !*done)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  struct cf_call_data save;
  curl_socket_t sock = Curl_conn_cf_get_socket(cf, data);
  bool want_recv, want_send;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_conn_cf_insert_after`

```

  Curl_conn_cf_insert_after(cf, cf_h2_proxy);
  result = CURLE_OK;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_conn_cf_recv`

```
    struct Curl_easy *data = CF_DATA_CURRENT(cf);
    nread = Curl_conn_cf_recv(cf->next, data, (char *)buf, buflen, err);
    CURL_TRC_CF(data, cf, "...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_conn_cf_send`

```
    struct Curl_easy *data = CF_DATA_CURRENT(cf);
    nwritten = Curl_conn_cf_send(cf->next, data, (const char *)buf, buflen,
                        ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_creader_set_null`

```
    goto out;
  result = Curl_creader_set_null(data);
  if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_dynhds_add`

```

  result = Curl_dynhds_add(&ctx->tunnel.resp->headers,
                           (const char *)name, namelen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_dynhds_cget`

```
  if(ts->resp->status == 401) {
    auth_reply = Curl_dynhds_cget(&ts->resp->headers, "WWW-Authenticate");
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_dynhds_free`

```
  free(nva);
  Curl_dynhds_free(&h2_headers);
  *pstream_id = stream_id;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_dynhds_init`

```
  (void)cf;
  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);
  result = Curl_http_req_to_h2(&h2_headers, req, data);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_dynhds_to_nva`

```

  nva = Curl_dynhds_to_nva(&h2_headers, &nheader);
  if(!nva) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_easy`

```
                               h2_tunnel_state new_state,
                               struct Curl_easy *data)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_expire`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_decode_status`

```
     * link the previous ones for keepers */
    result = Curl_http_decode_status(&http_status,
                                    (const char *)valu...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_input_auth`

```
                auth_reply->value);
    result = Curl_http_input_auth(data, ts->resp->status == 407,
                                  auth_reply->val...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_proxy_create_CONNECT`

```

  result = Curl_http_proxy_create_CONNECT(&req, cf, data, 2);
  if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_proxy_get_destination`

```

  result = Curl_http_proxy_get_destination(cf, &hostname, &port, &ipv6_ip);
  if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_req_free`

```
  if(req)
    Curl_http_req_free(req);
  if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_req_to_h2`

```
  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);
  result = Curl_http_req_to_h2(&h2_headers, req, data);
  if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_resp_free`

```
{
  Curl_http_resp_free(ts->resp);
  Curl_bufq_free(&ts->recvbuf);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_http_resp_make`

```
      return NGHTTP2_ERR_CALLBACK_FAILURE;
    result = Curl_http_resp_make(&resp, http_status, NULL);
    if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_multi_max_concurrent_streams`

```
    iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
    iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
    iv[1].settings_...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_pollset_check`

```
  else
    Curl_pollset_check(data, ps, sock, &want_recv, &want_send);

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_pollset_set`

```

    Curl_pollset_set(data, ps, sock, want_recv, want_send);
    CF_DATA_RESTORE(cf, save);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_req_soft_reset`

```
    /* The real request will follow the CONNECT, reset request partially */
    Curl_req_soft_reset(&data->req, data);
    Curl_client_reset(data);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_retry_request`

```
    connclose(cf->conn, "REFUSED_STREAM"); /* do not use this anymore */
    *err = CURLE_RECV_ERROR; /* trigger Curl_retry_request() later */
    ret...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_safefree`

```
  Curl_bufq_free(&ts->sendbuf);
  Curl_safefree(ts->authority);
  memset(ts, 0, sizeof(*ts));
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_timeleft`

```

  check = Curl_timeleft(data, NULL, TRUE);
  if(check <= 0) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Curl_trc_cf_is_verbose`

```
  DEBUGASSERT(data);
  if(data && Curl_trc_cf_is_verbose(cf, data)) {
    char buffer[256];
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `c_exhaust`

```
  if(ctx->h2 && (want_recv || want_send)) {
    bool c_exhaust, s_exhaust;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `call`

```
  nghttp2_session *h2;
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `call_data`

```
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `callbacks`

```
static int proxy_h2_client_new(struct Curl_cfilter *cf,
                               nghttp2_session_callbacks *cbs)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `called`

```
  if(result == CURLE_AGAIN) {
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we mi...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `calloc`

```
  (void)data;
  ctx = calloc(1, sizeof(*ctx));
  if(!ctx)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `can`

```
    /* nghttp2 guarantees that :status is received, and we store it to
       stream->status_code. Fuzzing has proven this can still be reached
      ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `case`

```
  switch(ts->state) {
  case H2_TUNNEL_CONNECT:
    data->req.ignorebody = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cause`

```

    /* Whatever the cause, we need to return CURL_EAGAIN for this call.
     * We have unwritten state that needs us being invoked again and EAGAIN
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cbs`

```
static int proxy_h2_client_new(struct Curl_cfilter *cf,
                               nghttp2_session_callbacks *cbs)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_call_data`

```
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2`

```

struct cf_h2_proxy_ctx {
  nghttp2_session *h2;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy`

```

struct cf_h2_proxy_ctx {
  nghttp2_session *h2;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_adjust_pollset`

```

static void cf_h2_proxy_adjust_pollset(struct Curl_cfilter *cf,
                                       struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_close`

```

static void cf_h2_proxy_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_connect`

```

static CURLcode cf_h2_proxy_connect(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_ctx`

```

struct cf_h2_proxy_ctx {
  nghttp2_session *h2;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_ctx_clear`

```

static void cf_h2_proxy_ctx_clear(struct cf_h2_proxy_ctx *ctx)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_ctx_free`

```

static void cf_h2_proxy_ctx_free(struct cf_h2_proxy_ctx *ctx)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_ctx_init`

```
 */
static CURLcode cf_h2_proxy_ctx_init(struct Curl_cfilter *cf,
                                     struct Curl_easy *data)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_data_pending`

```

static bool cf_h2_proxy_data_pending(struct Curl_cfilter *cf,
                                     const struct Curl_easy *data)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_destroy`

```

static void cf_h2_proxy_destroy(struct Curl_cfilter *cf,
                                struct Curl_easy *data)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_is_alive`

```

static bool cf_h2_proxy_is_alive(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_recv`

```

static ssize_t cf_h2_proxy_recv(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_send`

```

static ssize_t cf_h2_proxy_send(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_h2_proxy_shutdown`

```

static CURLcode cf_h2_proxy_shutdown(struct Curl_cfilter *cf,
                                     struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_recv`

```
    struct Curl_easy *data = CF_DATA_CURRENT(cf);
    nread = Curl_conn_cf_recv(cf->next, data, (char *)buf, buflen, err);
    CURL_TRC_CF(data, cf, "...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cf_send`

```
    struct Curl_easy *data = CF_DATA_CURRENT(cf);
    nwritten = Curl_conn_cf_send(cf->next, data, (const char *)buf, buflen,
                        ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cfilter`

```
#include "urldata.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cft`

```
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
}
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `char`

```
  struct bufq sendbuf;
  char *authority;
  int32_t stream_id;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `check`

```
  struct cf_call_data save;
  timediff_t check;
  struct tunnel_stream *ts = &ctx->tunnel;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cleanly`

```
  else if(ctx->tunnel.error != NGHTTP2_NO_ERROR) {
    failf(data, "HTTP/2 stream %u was not closed cleanly: %s (err %u)",
          ctx->tunnel.strea...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `clear`

```

static void tunnel_stream_clear(struct tunnel_stream *ts)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `cleared`

```
  nghttp2_session *h2;
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `closed`

```
  BIT(has_final_response);
  BIT(closed);
  BIT(reset);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `code`

```

static CURLcode tunnel_stream_init(struct Curl_cfilter *cf,
                                    struct tunnel_stream *ts)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `comes`

```

    /* status: always comes first, we might get more than one response,
     * link the previous ones for keepers */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `completed`

```
                ts->stream_id);
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `completely`

```
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H2_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H2_TUNNEL_ESTABLISH...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "curl_trc.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `conn_closed`

```
  int32_t last_stream_id;
  BIT(conn_closed);
  BIT(rcvd_goaway);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `connclose`

```
  if(ctx->conn_closed && Curl_bufq_is_empty(&ctx->inbufq)) {
    connclose(cf->conn, "GOAWAY received");
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "curl_trc.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `connected`

```
       make sure that it is not accidentally used for the document request
       after we have connected. So let's free and clear it here. */
    Cur...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `connection`

```
    if(Curl_bufq_is_empty(&ctx->inbufq)) {
      CURL_TRC_CF(data, cf, "[0] all data in connection buffer processed");
      break;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `considered`

```
      if(proxy_h2_process_pending_input(cf, data, &result) < 0)
        /* immediate error, considered dead */
        alive = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `const`

```
{
  const char *hostname;
  int port;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `consumed`

```
        !ctx->tunnel.closed &&             /* nor the tunnel */
        Curl_bufq_is_empty(&ctx->inbufq) && /* and we consumed our input */
        !C...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `context`

```
/*
 * Initialize the cfilter context
 */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `could`

```
       * window increases.
       * We *could* iterate over all data on this conn maybe? */
      CURL_TRC_CF(data, cf, "[%d] remote flow "
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ctx`

```

struct cf_h2_proxy_ctx {
  nghttp2_session *h2;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `curl_socket_t`

```
  struct cf_call_data save;
  curl_socket_t sock = Curl_conn_cf_get_socket(cf, data);
  bool want_recv, want_send;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `curl_trc`

```
#include "connect.h"
#include "curl_trc.h"
#include "bufq.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `current`

```
  nghttp2_session *h2;
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## D

### `DATA`

```
/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `DEBUGASSERT`

```

  DEBUGASSERT(!ctx->h2);
  memset(&ctx->tunnel, 0, sizeof(ctx->tunnel));
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `DRAIN`

```
  if(data->state.select_bits != bits) {
    CURL_TRC_CF(data, cf, "[%d] DRAIN select_bits=%x",
                tunnel->stream_id, bits);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `DYN_HTTP_REQUEST`

```
  (void)cf;
  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);
  result = Curl_http_req_to_h2(&h2_headers, req, data);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Data`

```
    /* Unable to send all data, due to connection blocked or H2 window
     * exhaustion. Data is left in our stream buffer, or nghttp2's internal
   ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Did`

```
    if(len < ctx->tunnel.upload_blocked_len) {
      /* Did we get called again with a smaller `len`? This should not
       * happen. We are not prep...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `data`

```
#include <nghttp2/nghttp2.h>
#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `data_flags`

```
                                    uint8_t *buf, size_t length,
                                    uint32_t *data_flags,
                           ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `data_prd`

```
  if(read_callback) {
    nghttp2_data_provider data_prd;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `dead`

```
      if(proxy_h2_process_pending_input(cf, data, &result) < 0)
        /* immediate error, considered dead */
        alive = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `decreased`

```
       * happen. We are not prepared to handle that. */
      failf(data, "HTTP/2 proxy, send again with decreased length");
      *err = CURLE_HTTP2;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `default`

```
typedef enum {
    H2_TUNNEL_INIT,     /* init/default/no tunnel state */
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `define`

```

#if defined(USE_NGHTTP2) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `defined`

```

#if defined(USE_NGHTTP2) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `do_close`

```
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
}
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `document`

```
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally used for the document reque...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `done`

```
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
    data->state.authproxy.multipass = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `drain_tunnel`

```

static void drain_tunnel(struct Curl_cfilter *cf,
                         struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `draining`

```
    /* data pending and no fatal error to report. Need to trigger
     * draining to avoid stalling when no socket events happen. */
    drain_tunnel(...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `due`

```
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETTINGS may announce a much la...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `dynbuf`

```
#include "bufq.h"
#include "dynbuf.h"
#include "dynhds.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `dynhds`

```
#include "dynbuf.h"
#include "dynhds.h"
#include "http1.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `dynhds_entry`

```
  CURLcode result = CURLE_OK;
  struct dynhds_entry *auth_reply = NULL;
  (void)cf;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## E

### `EAGAIN`

```
    if(result == CURLE_AGAIN) {
      CURL_TRC_CF(data, cf, "[0] flush nw send buffer(%zu) -> EAGAIN",
                  Curl_bufq_len(&ctx->outbufq))...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `EAGAINed`

```
    /* the data in `buf` has already been submitted or added to the
     * buffers, but have been EAGAINed on the last invocation. */
    DEBUGASSERT(...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `EXPIRE_RUN_NOW`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Establish`

```

  infof(data, "Establish HTTP/2 proxy tunnel to %s", req->authority);

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `easy`

```
                               h2_tunnel_state new_state,
                               struct Curl_easy *data)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `easy_pollset`

```
                                       struct Curl_easy *data,
                                       struct easy_pollset *ps)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `egress`

```

static CURLcode proxy_h2_progress_egress(struct Curl_cfilter *cf,
                                         struct Curl_easy *data)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `else`

```
  }
  else {
    nread = 0;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `end`

```
#include "multiif.h"
#include "sendf.h"
#include "cf-h2-proxy.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `endif`

```
  nghttp2_option_set_no_rfc9113_leading_and_trailing_ws_validation(o, 1);
#endif
  rc = nghttp2_session_client_new2(&ctx->h2, cbs, cf, o);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `enforce`

```
    return rc;
  /* We handle window updates ourself to enforce buffer limits */
  nghttp2_option_set_no_auto_window_update(o, 1);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `enough`

```
  /* Receive data from the "lower" filters, e.g. network until
   * it is time to stop or we have enough data for this stream */
  while(!ctx->conn_cl...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ensure`

```
     * We have unwritten state that needs us being invoked again and EAGAIN
     * is the only way to ensure that. */
    ctx->tunnel.upload_blocked_l...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `entering`

```
  }
  /* entering this one */
  switch(new_state) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `enum`

```

typedef enum {
    H2_TUNNEL_INIT,     /* init/default/no tunnel state */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `eos`

```
      return msnprintf(buffer, blen,
                       "FRAME[DATA, len=%d, eos=%d, padlen=%d]",
                       (int)frame->hd.length,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `err`

```
  int32_t stream_id;
  uint32_t error;
  size_t upload_blocked_len;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `error`

```
  int32_t stream_id;
  uint32_t error;
  size_t upload_blocked_len;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `error_code`

```
                                    int32_t stream_id,
                                    uint32_t error_code, void *userp);
static int proxy_h2_on_h...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `established`

```
  case H2_TUNNEL_ESTABLISHED:
    CURL_TRC_CF(data, cf, "[%d] new tunnel state 'established'",
                ts->stream_id);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `events`

```
    /* data pending and no fatal error to report. Need to trigger
     * draining to avoid stalling when no socket events happen. */
    drain_tunnel(...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `everything`

```
  else if(!Curl_bufq_is_empty(&ctx->tunnel.sendbuf)) {
    /* although we wrote everything that nghttp2 wants to send now,
     * there is data left i...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `exhausted`

```
     * there is data left in our stream send buffer unwritten. This may
     * be due to the stream's HTTP/2 flow window being exhausted. */
    block...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `exhaustion`

```
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETTINGS may announce a much la...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `explicit`

```
       * window and *assume* that we treat this like a WINDOW_UPDATE. Some
       * servers send an explicit WINDOW_UPDATE, but not all seem to do tha...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## F

### `FALLTHROUGH`

```
    data->state.authproxy.multipass = FALSE;
    FALLTHROUGH();
  case H2_TUNNEL_FAILED:
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `FALSE`

```
  case H2_TUNNEL_CONNECT:
    data->req.ignorebody = FALSE;
    break;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `FIXME`

```
      /* H2 flow window exhaustion.
       * FIXME: there is no way to HOLD all transfers that use this
       * proxy connection AND to UNHOLD all of...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `FRAME`

```
      return msnprintf(buffer, blen,
                       "FRAME[DATA, len=%d, eos=%d, padlen=%d]",
                       (int)frame->hd.length,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `FTP`

```

  /* for the secondary socket (FTP), use the "connect to host"
   * but ignore the "connect to port" (use the secondary port)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Failed`

```
      if(result != CURLE_AGAIN) {
        failf(data, "Failed receiving HTTP2 data");
        return result;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Fuzzing`

```
    /* nghttp2 guarantees that :status is received, and we store it to
       stream->status_code. Fuzzing has proven this can still be reached
      ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `failed`

```
    if(new_state == H2_TUNNEL_FAILED)
      CURL_TRC_CF(data, cf, "[%d] new tunnel state 'failed'", ts->stream_id);
    ts->state = new_state;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `failf`

```
  if(rc) {
    failf(data, "Couldn't initialize nghttp2 callbacks");
    goto out;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `fatal`

```

  if(nghttp2_is_fatal(rv)) {
    CURL_TRC_CF(data, cf, "[0] nghttp2_session_send error (%s)%d",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `field`

```
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
  nghttp2_option_set_no_rfc9113_leading_and_trai...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `filter`

```
#include "urldata.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `filters`

```
#include "urldata.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `final`

```
  h2_tunnel_state state;
  BIT(has_final_response);
  BIT(closed);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `first`

```

    /* status: always comes first, we might get more than one response,
     * link the previous ones for keepers */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `fist`

```

  /* Process network input buffer fist */
  if(!Curl_bufq_is_empty(&ctx->inbufq)) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `flags`

```
                              const uint8_t *buf, size_t blen,
                              int flags, void *userp);
static int proxy_h2_on_frame_rec...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `flow`

```
     * there is data left in our stream send buffer unwritten. This may
     * be due to the stream's HTTP/2 flow window being exhausted. */
    block...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `flush`

```

static CURLcode proxy_h2_nw_out_flush(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `flushed`

```
  }
  CURL_TRC_CF(data, cf, "[0] nw send buffer flushed");
  return Curl_bufq_is_empty(&ctx->outbufq)? CURLE_OK: CURLE_AGAIN;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `follow`

```
    cf->connected = TRUE;
    /* The real request will follow the CONNECT, reset request partially */
    Curl_req_soft_reset(&data->req, data);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `for`

```
    ts->state = new_state;
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `frame`

```
                              int flags, void *userp);
static int proxy_h2_on_frame_recv(nghttp2_session *session,
                                  c...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `frames`

```
       not in use by any other transfer, there should not be any data here,
       only "protocol frames" */
    CURLcode result;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `free`

```
{
  Curl_http_resp_free(ts->resp);
  Curl_bufq_free(&ts->recvbuf);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `from`

```

/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `function`

```
 * Processes pending input left in network input buffer.
 * This function returns 0 if it succeeds, or -1 and error code will
 * be assigned to *err.
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `fwd`

```
  if(auth_reply) {
    CURL_TRC_CF(data, cf, "[0] CONNECT: fwd auth header '%s'",
                auth_reply->value);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## G

### `GOAWAY`

```
  if(ctx->conn_closed && Curl_bufq_is_empty(&ctx->inbufq)) {
    connclose(cf->conn, "GOAWAY received");
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `get`

```

  result = Curl_http_proxy_get_destination(cf, &hostname, &port, &ipv6_ip);
  if(result)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `goaway`

```
  struct tunnel_stream tunnel; /* our tunnel CONNECT stream */
  int32_t goaway_error;
  int32_t last_stream_id;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `goaway_error`

```
  struct tunnel_stream tunnel; /* our tunnel CONNECT stream */
  int32_t goaway_error;
  int32_t last_stream_id;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `got`

```
  if(tunnel_stream_init(cf, &ctx->tunnel))
    goto out;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `goto`

```
  if(tunnel_stream_init(cf, &ctx->tunnel))
    goto out;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `guarantees`

```
  case NGHTTP2_HEADERS:
    /* nghttp2 guarantees that :status is received, and we store it to
       stream->status_code. Fuzzing has proven this can...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## H

### `H2_CONNECT`

```

static CURLcode H2_CONNECT(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_CONNECT`

```
    H2_TUNNEL_INIT,     /* init/default/no tunnel state */
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H2_TUNNEL_RESPONSE, /* CONN...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_ESTABLISHED`

```
    H2_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H2_TUNNEL_ESTABLISHED,
    H2_TUNNEL_FAILED
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_FAILED`

```
    H2_TUNNEL_ESTABLISHED,
    H2_TUNNEL_FAILED
} h2_tunnel_state;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_INIT`

```
typedef enum {
    H2_TUNNEL_INIT,     /* init/default/no tunnel state */
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_RECV_CHUNKS`

```

#define H2_TUNNEL_RECV_CHUNKS   (H2_TUNNEL_WINDOW_SIZE / PROXY_H2_CHUNK_SIZE)
#define H2_TUNNEL_SEND_CHUNKS   ((128 * 1024) / PROXY_H2_CHUNK_SIZE)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_RESPONSE`

```
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H2_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H2_TUNNEL_ESTABLISH...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_SEND_CHUNKS`

```
#define H2_TUNNEL_RECV_CHUNKS   (H2_TUNNEL_WINDOW_SIZE / PROXY_H2_CHUNK_SIZE)
#define H2_TUNNEL_SEND_CHUNKS   ((128 * 1024) / PROXY_H2_CHUNK_SIZE)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `H2_TUNNEL_WINDOW_SIZE`

```
#define PROXY_HTTP2_HUGE_WINDOW_SIZE (100 * 1024 * 1024)
#define H2_TUNNEL_WINDOW_SIZE        (10 * 1024 * 1024)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `HEADERS`

```
    }
    case NGHTTP2_HEADERS: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `HOLD`

```
    case NGHTTP2_SETTINGS:
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETT...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `HTTP`

```

#if defined(USE_NGHTTP2) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `HTTP2`

```

#if defined(USE_NGHTTP2) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `HTTP_PSEUDO_STATUS`

```

  if(namelen == sizeof(HTTP_PSEUDO_STATUS) - 1 &&
     memcmp(HTTP_PSEUDO_STATUS, name, namelen) == 0) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `How`

```

/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `h2_handle_tunnel_close`

```

static ssize_t h2_handle_tunnel_close(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `h2_headers`

```
{
  struct dynhds h2_headers;
  nghttp2_nv *nva = NULL;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `h2_tunnel_go_state`

```

static void h2_tunnel_go_state(struct Curl_cfilter *cf,
                               struct tunnel_stream *ts,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `h2_tunnel_state`

```
    H2_TUNNEL_FAILED
} h2_tunnel_state;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `handle`

```
  nghttp2_session *h2;
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `handle_tunnel_close`

```

static ssize_t h2_handle_tunnel_close(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `happen`

```
     * monitor the socket for POLLOUT, but we might not be in SENDING
     * transfer state any longer and are unable to make this happen.
     */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `happens`

```
  if(*input_pending) {
    /* This happens before we have sent off a request and the connection is
       not in use by any other transfer, there shou...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `has`

```
  h2_tunnel_state state;
  BIT(has_final_response);
  BIT(closed);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `has_data_pending`

```
    return TRUE;
  return cf->next? cf->next->cft->has_data_pending(cf->next, data) : FALSE;
}
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `has_final_response`

```
  h2_tunnel_state state;
  BIT(has_final_response);
  BIT(closed);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `having`

```
       stream->status_code. Fuzzing has proven this can still be reached
       without status code having been set. */
    if(!ctx->tunnel.resp)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `header`

```
    ts->state = new_state;
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `headers`

```

  result = Curl_dynhds_add(&ctx->tunnel.resp->headers,
                           (const char *)name, namelen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `hend`

```
      return msnprintf(buffer, blen,
                       "FRAME[HEADERS, len=%d, hend=%d, eos=%d]",
                       (int)frame->hd.length,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `here`

```
       make sure that it is not accidentally used for the document request
       after we have connected. So let's free and clear it here. */
    Cur...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `host`

```
{
  const char *hostname;
  int port;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `hostname`

```
{
  const char *hostname;
  int port;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `http1`

```
#include "dynhds.h"
#include "http1.h"
#include "http2.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `http2`

```

#include <nghttp2/nghttp2.h>
#include "urldata.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `http_proxy`

```
#include "http2.h"
#include "http_proxy.h"
#include "multiif.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `http_resp`

```
struct tunnel_stream {
  struct http_resp *resp;
  struct bufq recvbuf;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `http_status`

```
     memcmp(HTTP_PSEUDO_STATUS, name, namelen) == 0) {
    int http_status;
    struct http_resp *resp;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `httpreq`

```
                                nghttp2_session *h2,
                                struct httpreq *req,
                                const nghttp...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## I

### `IPv6`

```

  ts->authority = /* host:port with IPv6 support */
    aprintf("%s%s%s:%d", ipv6_ip?"[":"", hostname, ipv6_ip?"]":"", port);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Ideally`

```
  if(result == CURLE_AGAIN) {
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we mi...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Indicator`

```
    if(data->req.newurl) {
      /* Indicator that we should try again */
      Curl_safefree(data->req.newurl);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Initialize`

```
/*
 * Initialize the cfilter context
 */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ifndef`

```
                                  void *userp);
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static int proxy_h2_on_frame_send(nghttp2_session *session,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ignore`

```
  case H2_TUNNEL_CONNECT:
    data->req.ignorebody = FALSE;
    break;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ignorebody`

```
  case H2_TUNNEL_CONNECT:
    data->req.ignorebody = FALSE;
    break;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `immediate`

```
      if(proxy_h2_process_pending_input(cf, data, &result) < 0)
        /* immediate error, considered dead */
        alive = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `inbufq`

```

  struct bufq inbufq;  /* network receive buffer */
  struct bufq outbufq; /* network send buffer */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `incr`

```
      return msnprintf(buffer, blen,
                       "FRAME[WINDOW_UPDATE, incr=%d]",
                       frame->window_update.window_size_i...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `increase`

```
  if(nread > 0) {
    CURL_TRC_CF(data, cf, "[%d] increase window by %zd",
                ctx->tunnel.stream_id, nread);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `increases`

```
       * proxy connection AND to UNHOLD all of them again when the
       * window increases.
       * We *could* iterate over all data on this conn m...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `infof`

```
                ts->stream_id);
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ingress`

```

static CURLcode proxy_h2_progress_ingress(struct Curl_cfilter *cf,
                                          struct Curl_easy *data)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `init`

```
typedef enum {
    H2_TUNNEL_INIT,     /* init/default/no tunnel state */
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `initial`

```
  if(rc) {
    failf(data, "Couldn't initialize nghttp2 callbacks");
    goto out;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `initialize`

```
  if(rc) {
    failf(data, "Couldn't initialize nghttp2 callbacks");
    goto out;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `input`

```
/*
 * Processes pending input left in network input buffer.
 * This function returns 0 if it succeeds, or -1 and error code will
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `input_pending`

```
                                 struct Curl_easy *data,
                                 bool *input_pending)
{
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `inspect_response`

```

static CURLcode inspect_response(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `int32_t`

```
  char *authority;
  int32_t stream_id;
  uint32_t error;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `internal`

```
    /* Unable to send all data, due to connection blocked or H2 window
     * exhaustion. Data is left in our stream buffer, or nghttp2's internal
   ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `invocation`

```
    /* the data in `buf` has already been submitted or added to the
     * buffers, but have been EAGAINed on the last invocation. */
    DEBUGASSERT(...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `invoked`

```
    /* Whatever the cause, we need to return CURL_EAGAIN for this call.
     * We have unwritten state that needs us being invoked again and EAGAIN
  ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `ipv6_ip`

```
  int port;
  bool ipv6_ip;
  CURLcode result;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `is_alive`

```
  *input_pending = FALSE;
  if(!cf->next || !cf->next->cft->is_alive(cf->next, data, input_pending))
    return FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `iterate`

```
       * window increases.
       * We *could* iterate over all data on this conn maybe? */
      CURL_TRC_CF(data, cf, "[%d] remote flow "
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `keepers`

```
    /* status: always comes first, we might get more than one response,
     * link the previous ones for keepers */
    result = Curl_http_decode_sta...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `larger`

```
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETTINGS may announce a much la...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `last_stream`

```
  int32_t goaway_error;
  int32_t last_stream_id;
  BIT(conn_closed);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `last_stream_id`

```
  int32_t goaway_error;
  int32_t last_stream_id;
  BIT(conn_closed);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `later`

```
    connclose(cf->conn, "REFUSED_STREAM"); /* do not use this anymore */
    *err = CURLE_RECV_ERROR; /* trigger Curl_retry_request() later */
    ret...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `leading`

```
  /* with 1.50.0 */
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `leaving`

```
    return;
  /* leaving this one */
  switch(ts->state) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `left`

```
/*
 * Processes pending input left in network input buffer.
 * This function returns 0 if it succeeds, or -1 and error code will
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `len`

```
  uint32_t error;
  size_t upload_blocked_len;
  h2_tunnel_state state;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `length`

```
                       "FRAME[DATA, len=%d, eos=%d, padlen=%d]",
                       (int)frame->hd.length,
                       !!(frame->hd.fla...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `let`

```
    H2_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H2_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H2_TUNNEL_ESTABLISH...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `like`

```
       * due to exhaustion. The (initial) SETTINGS may announce a much larger
       * window and *assume* that we treat this like a WINDOW_UPDATE. So...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `limits`

```
    return rc;
  /* We handle window updates ourself to enforce buffer limits */
  nghttp2_option_set_no_auto_window_update(o, 1);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `link`

```
    /* status: always comes first, we might get more than one response,
     * link the previous ones for keepers */
    result = Curl_http_decode_sta...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `longer`

```
     * monitor the socket for POLLOUT, but we might not be in SENDING
     * transfer state any longer and are unable to make this happen.
     */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `loop`

```

  /* Call the nghttp2 send loop and flush to write ALL buffered data,
   * headers and/or request body completely out to the network */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `lower`

```

  /* Receive data from the "lower" filters, e.g. network until
   * it is time to stop or we have enough data for this stream */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## M

### `make`

```
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally used for the document reque...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `maybe`

```
       * window increases.
       * We *could* iterate over all data on this conn maybe? */
      CURL_TRC_CF(data, cf, "[%d] remote flow "
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `mem`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `memcmp`

```
  if(namelen == sizeof(HTTP_PSEUDO_STATUS) - 1 &&
     memcmp(HTTP_PSEUDO_STATUS, name, namelen) == 0) {
    int http_status;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `memcpy`

```
        if(len)
          memcpy(scratch, frame->goaway.opaque_data, len);
        scratch[len] = '\0';
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `memset`

```
  Curl_safefree(ts->authority);
  memset(ts, 0, sizeof(*ts));
  ts->state = H2_TUNNEL_INIT;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `might`

```
    case NGHTTP2_SETTINGS:
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETT...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `monitor`

```
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we might not be in SENDING
     * t...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `more`

```

    /* status: always comes first, we might get more than one response,
     * link the previous ones for keepers */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `msnprintf`

```
    case NGHTTP2_DATA: {
      return msnprintf(buffer, blen,
                       "FRAME[DATA, len=%d, eos=%d, padlen=%d]",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `much`

```
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETTINGS may announce a much la...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `multi`

```
#include "http_proxy.h"
#include "multiif.h"
#include "sendf.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `multiif`

```
#include "http_proxy.h"
#include "multiif.h"
#include "sendf.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `multipass`

```
    data->state.authproxy.done = TRUE;
    data->state.authproxy.multipass = FALSE;
    FALLTHROUGH();
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## N

### `NGHTTP2_DATA`

```
  switch(frame->hd.type) {
    case NGHTTP2_DATA: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_DATA_FLAG_EOF`

```
  if(ts->closed && Curl_bufq_is_empty(&ts->sendbuf))
    *data_flags = NGHTTP2_DATA_FLAG_EOF;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_ERR_CALLBACK_FAILURE`

```
    failf(data, "Failed sending HTTP2 data");
    return NGHTTP2_ERR_CALLBACK_FAILURE;
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_ERR_DEFERRED`

```
      return NGHTTP2_ERR_CALLBACK_FAILURE;
    return NGHTTP2_ERR_DEFERRED;
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_ERR_INVALID_ARGUMENT`

```
  if(!stream_id)
    return NGHTTP2_ERR_INVALID_ARGUMENT;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_ERR_WOULDBLOCK`

```
    if(result == CURLE_AGAIN) {
      return NGHTTP2_ERR_WOULDBLOCK;
    }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_FLAG_ACK`

```
    case NGHTTP2_SETTINGS: {
      if(frame->hd.flags & NGHTTP2_FLAG_ACK) {
        return msnprintf(buffer, blen, "FRAME[SETTINGS, ack=1]");
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_FLAG_END_HEADERS`

```
                       (int)frame->hd.length,
                       !!(frame->hd.flags & NGHTTP2_FLAG_END_HEADERS),
                       !!(frame->...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_FLAG_END_STREAM`

```
                       (int)frame->hd.length,
                       !!(frame->hd.flags & NGHTTP2_FLAG_END_STREAM),
                       (int)frame-...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_FLAG_NONE`

```
    iv[2].value = 0;
    rc = nghttp2_submit_settings(ctx->h2, NGHTTP2_FLAG_NONE, iv, 3);
    if(rc) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_GOAWAY`

```
    }
    case NGHTTP2_GOAWAY: {
      char scratch[128];
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_HEADERS`

```
    }
    case NGHTTP2_HEADERS: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_NO_ERROR`

```
  }
  else if(ctx->tunnel.error != NGHTTP2_NO_ERROR) {
    failf(data, "HTTP/2 stream %u was not closed cleanly: %s (err %u)",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_PING`

```
    }
    case NGHTTP2_PING: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_PRIORITY`

```
    }
    case NGHTTP2_PRIORITY: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_PUSH_PROMISE`

```
    }
    case NGHTTP2_PUSH_PROMISE: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_REFUSED_STREAM`

```

  if(ctx->tunnel.error == NGHTTP2_REFUSED_STREAM) {
    CURL_TRC_CF(data, cf, "[%d] REFUSED_STREAM, try again on a new "
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_RST_STREAM`

```
    }
    case NGHTTP2_RST_STREAM: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_SETTINGS`

```

    iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
    iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_SETTINGS_ENABLE_PUSH`

```
    iv[1].value = H2_TUNNEL_WINDOW_SIZE;
    iv[2].settings_id = NGHTTP2_SETTINGS_ENABLE_PUSH;
    iv[2].value = 0;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_SETTINGS_INITIAL_WINDOW_SIZE`

```
    iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
    iv[1].settings_id = NGHTTP2_SETTINGS_INITIAL_WINDOW_SIZE;
    iv[1].value = H2_T...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS`

```

    iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
    iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_VERSION_NUM`

```
  nghttp2_option_set_no_auto_window_update(o, 1);
#if NGHTTP2_VERSION_NUM >= 0x013200
  /* with 1.50.0 */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NGHTTP2_WINDOW_UPDATE`

```
    }
    case NGHTTP2_WINDOW_UPDATE: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `NULL`

```
  CURLcode result = CURLE_OUT_OF_MEMORY;
  nghttp2_session_callbacks *cbs = NULL;
  int rc;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Need`

```
     (nread >= 0 || *err == CURLE_AGAIN)) {
    /* data pending and no fatal error to report. Need to trigger
     * draining to avoid stalling when n...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `name`

```
{
  const char *hostname;
  int port;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `namelen`

```
                              const nghttp2_frame *frame,
                              const uint8_t *name, size_t namelen,
                         ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `need`

```
  if(result == CURLE_AGAIN) {
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we mi...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `needs`

```
    /* Whatever the cause, we need to return CURL_EAGAIN for this call.
     * We have unwritten state that needs us being invoked again and EAGAIN
  ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `network`

```

  struct bufq inbufq;  /* network receive buffer */
  struct bufq outbufq; /* network send buffer */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `never`

```
  (void)session;
  DEBUGASSERT(stream_id); /* should never be a zero stream ID here */
  if(stream_id != ctx->tunnel.stream_id) {
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `new`

```
                               struct tunnel_stream *ts,
                               h2_tunnel_state new_state,
                               stru...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `new_state`

```
                               struct tunnel_stream *ts,
                               h2_tunnel_state new_state,
                               stru...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `newurl`

```
      return result;
    if(data->req.newurl) {
      /* Indicator that we should try again */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `next`

```
    struct Curl_easy *data = CF_DATA_CURRENT(cf);
    nread = Curl_conn_cf_recv(cf->next, data, (char *)buf, buflen, err);
    CURL_TRC_CF(data, cf, "...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2`

```

#include <nghttp2/nghttp2.h>
#include "urldata.h"
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_data_provider`

```
  if(read_callback) {
    nghttp2_data_provider data_prd;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_data_source`

```
                                    uint32_t *data_flags,
                                    nghttp2_data_source *source,
                           ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_data_source_read_callback`

```
                                void *stream_user_data,
                               nghttp2_data_source_read_callback read_callback,
              ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_frame`

```
static int proxy_h2_on_frame_recv(nghttp2_session *session,
                                  const nghttp2_frame *frame,
                            ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_http2_strerror`

```
  CURL_TRC_CF(data, cf, "[%d] proxy_h2_on_stream_close, %s (err %d)",
              stream_id, nghttp2_http2_strerror(error_code), error_code);
  ctx-...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_is_fatal`

```

  if(nghttp2_is_fatal(rv)) {
    CURL_TRC_CF(data, cf, "[0] nghttp2_session_send error (%s)%d",
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_nv`

```
  struct dynhds h2_headers;
  nghttp2_nv *nva = NULL;
  int32_t stream_id = -1;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_option`

```
  struct cf_h2_proxy_ctx *ctx = cf->ctx;
  nghttp2_option *o;

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_option_del`

```
  rc = nghttp2_session_client_new2(&ctx->h2, cbs, cf, o);
  nghttp2_option_del(o);
  return rc;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_option_new`

```

  int rc = nghttp2_option_new(&o);
  if(rc)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `nghttp2_option_set_no_auto_window_update`

```
  /* We handle window updates ourself to enforce buffer limits */
  nghttp2_option_set_no_auto_window_update(o, 1);
#if NGHTTP2_VERSION_NUM >= 0x01320...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## O

### `Only`

```
      return NGHTTP2_ERR_CALLBACK_FAILURE;
    /* Only final status code signals the end of header */
    CURL_TRC_CF(data, cf, "[%d] got http status:...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## P

### `PING`

```
    }
    case NGHTTP2_PING: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `POLLOUT`

```
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we might not be in SENDING
     * t...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `PRIORITY`

```
    }
    case NGHTTP2_PRIORITY: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `PROXY`

```

#if defined(USE_NGHTTP2) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `PROXY_H2_CHUNK_SIZE`

```

#define PROXY_H2_CHUNK_SIZE  (16*1024)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `PROXY_H2_NW_RECV_CHUNKS`

```

#define PROXY_H2_NW_RECV_CHUNKS  (H2_TUNNEL_WINDOW_SIZE / PROXY_H2_CHUNK_SIZE)
#define PROXY_H2_NW_SEND_CHUNKS   1
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `PROXY_H2_NW_SEND_CHUNKS`

```
#define PROXY_H2_NW_RECV_CHUNKS  (H2_TUNNEL_WINDOW_SIZE / PROXY_H2_CHUNK_SIZE)
#define PROXY_H2_NW_SEND_CHUNKS   1

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `PROXY_HTTP2_HUGE_WINDOW_SIZE`

```

#define PROXY_HTTP2_HUGE_WINDOW_SIZE (100 * 1024 * 1024)
#define H2_TUNNEL_WINDOW_SIZE        (10 * 1024 * 1024)
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `PUSH_PROMISE`

```
    }
    case NGHTTP2_PUSH_PROMISE: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Prepare`

```
    case H2_TUNNEL_INIT:
      /* Prepare the CONNECT request and make a first attempt to send. */
      CURL_TRC_CF(data, cf, "[0] CONNECT start for ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Process`

```
/*
 * Processes pending input left in network input buffer.
 * This function returns 0 if it succeeds, or -1 and error code will
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Processes`

```
/*
 * Processes pending input left in network input buffer.
 * This function returns 0 if it succeeds, or -1 and error code will
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Proxy`

```
  else if(ts->resp->status == 407) {
    auth_reply = Curl_dynhds_cget(&ts->resp->headers, "Proxy-Authenticate");
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## R

### `REFUSED_STREAM`

```

  if(ctx->tunnel.error == NGHTTP2_REFUSED_STREAM) {
    CURL_TRC_CF(data, cf, "[%d] REFUSED_STREAM, try again on a new "
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `RFC`

```
  /* with 1.50.0 */
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `RST_STREAM`

```
    }
    case NGHTTP2_RST_STREAM: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Receive`

```

  /* Receive data from the "lower" filters, e.g. network until
   * it is time to stop or we have enough data for this stream */
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## S

### `SENDING`

```
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we might not be in SENDING
     * t...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `SETTINGS`

```

    iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
    iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Seems`

```

  /* Seems to have failed */
  return CURLE_RECV_ERROR;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Since`

```
    case NGHTTP2_SETTINGS:
      /* Since the initial stream window is 64K, a request might be on HOLD,
       * due to exhaustion. The (initial) SETT...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Some`

```
       * due to exhaustion. The (initial) SETTINGS may announce a much larger
       * window and *assume* that we treat this like a WINDOW_UPDATE. So...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## T

### `TRUE`

```
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
    data->state.authproxy.multipass = FALSE;
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## U

### `UNHOLD`

```
       * servers send an explicit WINDOW_UPDATE, but not all seem to do that.
       * To be safe, we UNHOLD a stream in order not to stall. */
      ...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `USE_NGHTTP2`

```

#if defined(USE_NGHTTP2) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Unable`

```
  if(blocked) {
    /* Unable to send all data, due to connection blocked or H2 window
     * exhaustion. Data is left in our stream buffer, or nghttp...
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `WINDOW_UPDATE`

```
    }
    case NGHTTP2_WINDOW_UPDATE: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `WWW`

```
  if(ts->resp->status == 401) {
    auth_reply = Curl_dynhds_cget(&ts->resp->headers, "WWW-Authenticate");
  }
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)

### `Whatever`

```

    /* Whatever the cause, we need to return CURL_EAGAIN for this call.
     * We have unwritten state that needs us being invoked again and EAGAIN
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h2-proxy_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
