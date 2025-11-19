# Keywords Index: curl_quiche.c

**Source:** `third_party/curl/lib/vquic/curl_quiche.c`
**Total Keywords:** 500

---


## A

### `ALPN`

```

    /* Replace each ALPN length prefix by a comma. */
    while(offset < sizeof(alpn_protocols) - 1) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `API`

```
{
  /* TODO: there seems right now no API in quiche to shrink/enlarge
   * the streams windows. As we do in HTTP/2. */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `AUTHORITY_DST_IDX`

```
   field list. */
#define AUTHORITY_DST_IDX 3

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `All`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `aborting`

```
      CURL_TRC_CF(data, cf, "error %d adding shutdown packet, "
                  "aborting shutdown", err);
      result = CURLE_SEND_ERROR;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `about`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `accepted`

```
    else {
      /* quiche accepted all or at least a part of the buf */
      if(stream->upload_left > 0) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `add`

```
static CURLcode recv_pkt(const unsigned char *pkt, size_t pktlen,
                         struct sockaddr_storage *remote_addr,
                     ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `adding`

```
    if(err) {
      CURL_TRC_CF(data, cf, "error %d adding shutdown packet, "
                  "aborting shutdown", err);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `addrlen`

```
                         struct sockaddr_storage *remote_addr,
                         socklen_t remote_addrlen, int ecn,
                         vo...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `after`

```
  curl_off_t upload_left; /* number of request bytes left to upload */
  BIT(opened); /* TRUE after stream has been opened */
  BIT(closed); /* TRUE o...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `again`

```
    /* quiche digested ingress packets. It might have opened flow control
     * windows again. */
    check_resumes(cf, data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `alive`

```

static bool cf_quiche_conn_is_alive(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `all`

```
  BIT(reset);  /* TRUE on stream reset */
  BIT(send_closed); /* stream is locally closed */
  BIT(resp_hds_complete);  /* final response has been rec...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `alpn`

```
  {
    unsigned char alpn_protocols[] = QUICHE_H3_APPLICATION_PROTOCOL;
    unsigned alpn_len, offset = 0;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `alpn_len`

```
    unsigned char alpn_protocols[] = QUICHE_H3_APPLICATION_PROTOCOL;
    unsigned alpn_len, offset = 0;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `alpn_protocols`

```
  {
    unsigned char alpn_protocols[] = QUICHE_H3_APPLICATION_PROTOCOL;
    unsigned alpn_len, offset = 0;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `amount`

```
    else
      /* data sending without specifying the data amount up front */
      stream->upload_left = -1; /* unknown */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `another`

```
           * transfer we were called with. Otherwise we fail a transfer
           * due to a problem in another one. */
          quiche_h3_event_fre...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `any`

```
      /* Connection timed out, expire all transfers belonging to it
       * as will not get any more POLL events here. */
      cf_quiche_expire_conn...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `anything`

```
    result = cf_flush_egress(cf, data);
    /* we do not expect to be able to recv anything yet */
    goto out;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `appear`

```

/* Index where :authority header field will appear in request header
   field list. */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `appends`

```
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
 * `dat...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `arg1`

```
                                     struct Curl_easy *data,
                                     int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `arg2`

```
                                     struct Curl_easy *data,
                                     int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `argp`

```
#ifdef DEBUG_QUICHE
static void quiche_debug_log(const char *line, void *argp)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `around`

```
#define H3_STREAM_CHUNK_SIZE    (16 * 1024)
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to imp...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `attempt`

```
  uint8_t scid[QUICHE_MAX_CONN_ID_LEN];
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;   ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `authority`

```

/* Index where :authority header field will appear in request header
   field list. */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `away`

```
  curl_off_t data_recvd;
  BIT(goaway);                       /* got GOAWAY from server */
  BIT(x509_store_setup);             /* if x509 store has b...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## B

### `BIT`

```
  curl_off_t data_recvd;
  BIT(goaway);                       /* got GOAWAY from server */
  BIT(x509_store_setup);             /* if x509 store has b...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  Curl_bufq_initp(&stream->recvbuf, &ctx->stream_bufcp,
                  H3_STREAM_RECV_CHUNKS, BUFQ_OPT_SOFT_LIMIT);
  Curl_h1_req_parse_init(&strea...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
  cf->conn->httpversion = 30;
  cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `But`

```
      /* TODO: we seem to be blocked on flow control and should HOLD
       * sending. But when do we open again? */
      if(!quiche_conn_stream_writ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `been`

```
  BIT(goaway);                       /* got GOAWAY from server */
  BIT(x509_store_setup);             /* if x509 store has been set up */
  BIT(shutd...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `before`

```
  DEBUGASSERT(ctx->qconn);
  result = Curl_vquic_tls_before_recv(&ctx->tls, cf, data);
  if(result)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `belonging`

```
        failf(data, "connection closed by server");
      /* Connection timed out, expire all transfers belonging to it
       * as will not get any m...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `benefit`

```
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to improve performance. The benefit of the pool is...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `bits`

```
  struct stream_ctx *stream = H3_STREAM_CTX(ctx, data);
  unsigned char bits;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `blocked`

```
  BIT(resp_got_header); /* TRUE when h3 stream has recvd some HEADER */
  BIT(quic_flow_blocked); /* stream is blocked by QUIC flow control */
};
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `blocking`

```
                                  struct Curl_easy *data,
                                  bool blocking, bool *done)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `body`

```

  nread = quiche_h3_recv_body(ctx->h3c, ctx->qconn, stream->id,
                              buf, len);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `bool`

```
  else {
    bool eof = (stream->upload_left >= 0 &&
                (curl_off_t)len >= stream->upload_left);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `break`

```
    CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] <- [HEADERS]", stream->id);
    break;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `buf`

```
#include <openssl/ssl.h>
#include "bufq.h"
#include "hash.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `bufc_pool`

```
  struct curltime reconnect_at;      /* time the next attempt should start */
  struct bufc_pool stream_bufcp;     /* chunk pool for streams */
  stru...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `buffer`

```
 * More does not seem to improve performance. The benefit of the pool is that
 * stream buffer to not keep spares. Memory consumption goes down when s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `buffers`

```
/*
 * flush_egress drains the buffers and sends off data.
 * Calls failf() on errors.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `buflen`

```
static ssize_t read_pkt_to_send(void *userp,
                                unsigned char *buf, size_t buflen,
                                CURLco...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `bufq`

```
#include <openssl/ssl.h>
#include "bufq.h"
#include "hash.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `bundle`

```
  cf->conn->httpversion = 30;
  cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `bytecount`

```
          "HTTP/3 stream %" CURL_PRIu64 " reset by server", stream->id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP3;
    CURL_TR...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `bytes`

```
  curl_uint64_t error3; /* HTTP/3 stream error code */
  curl_off_t upload_left; /* number of request bytes left to upload */
  BIT(opened); /* TRUE a...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## C

### `CF_CTRL_DATA_DETACH`

```
    break;
  case CF_CTRL_DATA_DETACH:
    h3_data_done(cf, data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_CTRL_DATA_DONE`

```
    break;
  case CF_CTRL_DATA_DONE:
    h3_data_done(cf, data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_CTRL_DATA_DONE_SEND`

```
    break;
  case CF_CTRL_DATA_DONE_SEND: {
    struct stream_ctx *stream = H3_STREAM_CTX(ctx, data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_CTRL_DATA_IDLE`

```
  }
  case CF_CTRL_DATA_IDLE: {
    struct stream_ctx *stream = H3_STREAM_CTX(ctx, data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_CTRL_DATA_PAUSE`

```
    break;
  case CF_CTRL_DATA_PAUSE:
    result = h3_data_pause(cf, data, (arg1 != 0));
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_CTRL_DATA_SETUP`

```
  switch(event) {
  case CF_CTRL_DATA_SETUP:
    break;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_QUERY_CONNECT_REPLY_MS`

```
  }
  case CF_QUERY_CONNECT_REPLY_MS:
    if(ctx->q.got_first_byte) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_QUERY_MAX_CONCURRENT`

```
  switch(query) {
  case CF_QUERY_MAX_CONCURRENT: {
    curl_uint64_t max_streams = CONN_INUSE(cf->conn);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
  }
  case CF_QUERY_TIMER_APPCONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
    return CURLE_OK;
  case CF_QUERY_TIMER_CONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_TYPE_MULTIPLEX`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CF_TYPE_SSL`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CLOSED`

```
  case QUICHE_H3_EVENT_FINISHED:
    CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] CLOSED", stream->id);
    if(!stream->resp_hds_complete) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CONNECT`

```
  if(rv == -1)
    return CURLE_QUIC_CONNECT_ERROR;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CONNECTION_CLOSE`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CONN_INUSE`

```
  case CF_QUERY_MAX_CONCURRENT: {
    curl_uint64_t max_streams = CONN_INUSE(cf->conn);
    if(!ctx->goaway) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_AGAIN`

```
  else {
    *err = CURLE_AGAIN;
    return -1;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_FAILED_INIT`

```
    failf(data, "cannot create quiche config");
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_HTTP3`

```
      CURL_TRC_CF(data, cf, "error poll: %"CURL_PRId64, stream3_id);
      return CURLE_HTTP3;
    }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_OK`

```
  if(stream)
    return CURLE_OK;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!stream)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
          "HTTP/3 stream %" CURL_PRIu64 " reset by server", stream->id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP3;
    CURL_TR...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
              X509_verify_cert_error_string(verify_ok));
        return CURLE_PEER_FAILED_VERIFICATION;
      }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_QUIC_CONNECT_ERROR`

```
  if(rv == -1)
    return CURLE_QUIC_CONNECT_ERROR;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_RECV_ERROR`

```
  if(!stream)
    return CURLE_RECV_ERROR;
  nwritten = Curl_bufq_write(&stream->recvbuf, mem, memlen, &result);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_SEND_ERROR`

```
    failf(x->data, "quiche_conn_send returned %zd", nwritten);
    *err = CURLE_SEND_ERROR;
    return -1;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
     * that as a "weird" reply. */
    result = CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_CSELECT_IN`

```
  (void)cf;
  bits = CURL_CSELECT_IN;
  if(stream && !stream->send_closed && stream->upload_left)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_CSELECT_OUT`

```
  if(stream && !stream->send_closed && stream->upload_left)
    bits |= CURL_CSELECT_OUT;
  if(data->state.select_bits != bits) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
out:
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  if(result && result != CURLE_AGAIN) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] cf_recv(total=%"
              CURL_FORMAT_CURL_OFF_T ") -> %zd, %d",
              stream->id, ctx->data_re...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_H3_NO_ERROR`

```
/* HTTP/3 error values defined in RFC 9114, ch. 8.1 */
#define CURL_H3_NO_ERROR  (0x0100)

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
      cf->connected = TRUE;
      cf->conn->alpn = CURL_HTTP_VERSION_3;
      *done = TRUE;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_PRId64`

```
    else if(stream3_id < 0) {
      CURL_TRC_CF(data, cf, "error poll: %"CURL_PRId64, stream3_id);
      return CURLE_HTTP3;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_PRIu64`

```
        Curl_expire(data, 0, EXPIRE_RUN_NOW);
        CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] unblock", stream->id);
      }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_QUIC_MAX_IDLE_MS`

```
  quiche_config_enable_pacing(ctx->cfg, false);
  quiche_config_set_max_idle_timeout(ctx->cfg, CURL_QUIC_MAX_IDLE_MS);
  quiche_config_set_initial_max...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_SOCKET_BAD`

```

  DEBUGASSERT(ctx->q.sockfd != CURL_SOCKET_BAD);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURL_TRC_CF`

```
        Curl_expire(data, 0, EXPIRE_RUN_NOW);
        CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] unblock", stream->id);
      }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `CURLcode`

```

static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Called`

```
/*
 * Called from transfer.c:data_pending to know if we should keep looping
 * to receive more data from the connection.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Calls`

```
 * flush_egress drains the buffers and sends off data.
 * Calls failf() on errors.
 */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Connect`

```
        failf(data, "connection closed by server");
      /* Connection timed out, expire all transfers belonging to it
       * as will not get any m...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Connection`

```
        failf(data, "connection closed by server");
      /* Connection timed out, expire all transfers belonging to it
       * as will not get any m...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Create`

```

      /* Create a new HTTP/3 connection on the QUIC connection. */
      ctx->h3c = quiche_h3_conn_new_with_transport(ctx->qconn, ctx->h3config);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_addrinfo`

```
                               struct connectdata *conn,
                               const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufcp_free`

```
    vquic_ctx_free(&ctx->q);
    Curl_bufcp_free(&ctx->stream_bufcp);
    Curl_hash_clean(&ctx->streams);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufcp_init`

```
#endif
  Curl_bufcp_init(&ctx->stream_bufcp, H3_STREAM_CHUNK_SIZE,
                  H3_STREAM_POOL_SPARES);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufq_free`

```
{
  Curl_bufq_free(&stream->recvbuf);
  Curl_h1_req_parse_free(&stream->h1);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufq_initp`

```
  stream->id = -1;
  Curl_bufq_initp(&stream->recvbuf, &ctx->stream_bufcp,
                  H3_STREAM_RECV_CHUNKS, BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufq_is_empty`

```

  if(!Curl_bufq_is_empty(&stream->recvbuf)) {
    nread = Curl_bufq_read(&stream->recvbuf,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufq_read`

```
  if(!Curl_bufq_is_empty(&stream->recvbuf)) {
    nread = Curl_bufq_read(&stream->recvbuf,
                           (unsigned char *)buf, len, err);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufq_sipn`

```
    /* add the next packet to send, if any, to our buffer */
    nread = Curl_bufq_sipn(&ctx->q.sendbuf, 0,
                           read_pkt_to_sen...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufq_slurp`

```
  cb_ctx.data = data;
  nwritten = Curl_bufq_slurp(&stream->recvbuf,
                             stream_resp_read, &cb_ctx, &result);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_bufq_write`

```
    return CURLE_RECV_ERROR;
  nwritten = Curl_bufq_write(&stream->recvbuf, mem, memlen, &result);
  if(nwritten < 0)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_http3, ctx);
  if(result)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  cf_quiche_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  cf_quiche_query,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cf_def_get_host`

```
  cf_quiche_shutdown,
  Curl_cf_def_get_host,
  cf_quiche_adjust_pollset,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cf_quiche_create`

```

CURLcode Curl_cf_quiche_create(struct Curl_cfilter **pcf,
                               struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cf_socket_peek`

```

  Curl_cf_socket_peek(cf->next, data, &ctx->q.sockfd, &sockaddr, NULL);
  ctx->q.local_addrlen = sizeof(ctx->q.local_addr);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cf_udp_create`

```

  result = Curl_cf_udp_create(&udp_cf, data, conn, ai, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cfilter`

```

static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cft_http3`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_conn_cf_connect`

```
  if(!cf->next->connected) {
    result = Curl_conn_cf_connect(cf->next, data, blocking, done);
    if(result || !*done)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_conn_cf_discard_sub`

```
    if(udp_cf)
      Curl_conn_cf_discard_sub(cf, udp_cf, data, TRUE);
    Curl_safefree(cf);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_conn_is_quiche`

```

bool Curl_conn_is_quiche(const struct Curl_easy *data,
                         const struct connectdata *conn,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_dynhds_count`

```

  nheader = Curl_dynhds_count(&h2_headers);
  nva = malloc(sizeof(quiche_h3_header) * nheader);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_dynhds_free`

```
  free(nva);
  Curl_dynhds_free(&h2_headers);
  return nwritten;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_dynhds_getn`

```
  for(i = 0; i < nheader; ++i) {
    struct dynhds_entry *e = Curl_dynhds_getn(&h2_headers, i);
    nva[i].name = (unsigned char *)e->name;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_dynhds_init`

```

  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_easy`

```
static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_expire`

```
        stream->quic_flow_blocked = FALSE;
        Curl_expire(data, 0, EXPIRE_RUN_NOW);
        CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] unblock", str...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_h1_req_parse_free`

```
  Curl_bufq_free(&stream->recvbuf);
  Curl_h1_req_parse_free(&stream->h1);
  free(stream);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_h1_req_parse_init`

```
                  H3_STREAM_RECV_CHUNKS, BUFQ_OPT_SOFT_LIMIT);
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_h1_req_parse_read`

```
  DEBUGASSERT(stream);
  nwritten = Curl_h1_req_parse_read(&stream->h1, buf, len, NULL, 0, err);
  if(nwritten < 0)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_hash`

```
  struct bufc_pool stream_bufcp;     /* chunk pool for streams */
  struct Curl_hash streams;          /* hash `data->id` to `stream_ctx` */
  curl_of...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_hash_clean`

```
    Curl_bufcp_free(&ctx->stream_bufcp);
    Curl_hash_clean(&ctx->streams);
    Curl_hash_destroy(&ctx->streams);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_hash_destroy`

```
    Curl_hash_clean(&ctx->streams);
    Curl_hash_destroy(&ctx->streams);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_hash_offt_get`

```
#define H3_STREAM_CTX(ctx,data)   ((struct stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_hash_offt_init`

```
                  H3_STREAM_POOL_SPARES);
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_hash_free);
  ctx->data_recvd = 0;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_hash_offt_remove`

```
    }
    Curl_hash_offt_remove(&ctx->streams, data->id);
  }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_hash_offt_set`

```

  if(!Curl_hash_offt_set(&ctx->streams, data->id, stream)) {
    h3_stream_ctx_free(stream);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_http_req_to_h2`

```

  *err = Curl_http_req_to_h2(&h2_headers, stream->h1.req, data);
  if(*err) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_pollset_check`

```

  Curl_pollset_check(data, ps, ctx->q.sockfd, &want_recv, &want_send);
  if(want_recv || want_send) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_pollset_set`

```

    Curl_pollset_set(data, ps, ctx->q.sockfd, want_recv, want_send);
  }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_qlogdir`

```
    int qfd;
    (void)Curl_qlogdir(data, ctx->scid, sizeof(ctx->scid), &qfd);
    if(qfd != -1)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_quiche_ver`

```
 */
void Curl_quiche_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_rand`

```

  result = Curl_rand(data, ctx->scid, sizeof(ctx->scid));
  if(result)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_safefree`

```
      Curl_conn_cf_discard_sub(cf, udp_cf, data, TRUE);
    Curl_safefree(cf);
    Curl_safefree(ctx);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_sockaddr_ex`

```
  CURLcode result;
  const struct Curl_sockaddr_ex *sockaddr;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_ssl_peer_cleanup`

```
    Curl_vquic_tls_cleanup(&ctx->tls);
    Curl_ssl_peer_cleanup(&ctx->peer);
    vquic_ctx_free(&ctx->q);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_ssl_peer_init`

```

  result = Curl_ssl_peer_init(&ctx->peer, cf, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_timediff`

```
  if(ctx->reconnect_at.tv_sec &&
     Curl_timediff(ctx->q.last_op, ctx->reconnect_at) < 0) {
    /* Not time yet to attempt the next connect */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_trc_is_verbose`

```

  if(Curl_trc_is_verbose(data)) {
    infof(data, "[HTTP/3] [%" CURL_PRIu64 "] OPENED stream for %s",
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_vquic_tls_before_recv`

```
  DEBUGASSERT(ctx->qconn);
  result = Curl_vquic_tls_before_recv(&ctx->tls, cf, data);
  if(result)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_vquic_tls_cleanup`

```
    ctx->tls.ossl.ssl = NULL;
    Curl_vquic_tls_cleanup(&ctx->tls);
    Curl_ssl_peer_cleanup(&ctx->peer);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_vquic_tls_init`

```

  result = Curl_vquic_tls_init(&ctx->tls, cf, data, &ctx->peer,
                               QUICHE_H3_APPLICATION_PROTOCOL,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Curl_vquic_tls_verify_peer`

```

  return Curl_vquic_tls_verify_peer(&ctx->tls, cf, data, &ctx->peer);
}
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `c_exhaust`

```
    struct stream_ctx *stream = H3_STREAM_CTX(ctx, data);
    bool c_exhaust, s_exhaust;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `call`

```
  BIT(reset);  /* TRUE on stream reset */
  BIT(send_closed); /* stream is locally closed */
  BIT(resp_hds_complete);  /* final response has been rec...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `callback`

```
#ifdef DEBUG_QUICHE
  /* initialize debug log callback only once */
  static int debug_log_init = 0;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `called`

```
          /* Only report this error to the caller if it is about the
           * transfer we were called with. Otherwise we fail a transfer
         ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `caller`

```
        if(data == sdata) {
          /* Only report this error to the caller if it is about the
           * transfer we were called with. Otherwise ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `calloc`

```

  stream = calloc(1, sizeof(*stream));
  if(!stream)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cannot`

```
  if(!ctx->cfg) {
    failf(data, "cannot create quiche config");
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `case`

```
#include "rand.h"
#include "strcase.h"
#include "multiif.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cb_ctx`

```

struct cb_ctx {
  struct Curl_cfilter *cf;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cb_each_header`

```

static int cb_each_header(uint8_t *name, size_t name_len,
                          uint8_t *value, size_t value_len,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `certificate`

```
      if(verify_ok != X509_V_OK) {
        failf(r->data, "SSL certificate problem: %s",
              X509_verify_cert_error_string(verify_ok));
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_connect_start`

```

static CURLcode cf_connect_start(struct Curl_cfilter *cf,
                                 struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_ev_name`

```
#ifdef DEBUGBUILD
static const char *cf_ev_name(quiche_h3_event *ev)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_flush_egress`

```

static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_poll_events`

```

static CURLcode cf_poll_events(struct Curl_cfilter *cf,
                               struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_process_ingress`

```

static CURLcode cf_process_ingress(struct Curl_cfilter *cf,
                                   struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quic_ctx`

```
struct cf_quiche_ctx {
  struct cf_quic_ctx q;
  struct ssl_peer peer;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_adjust_pollset`

```

static void cf_quiche_adjust_pollset(struct Curl_cfilter *cf,
                                     struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_close`

```

static void cf_quiche_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_conn_is_alive`

```

static bool cf_quiche_conn_is_alive(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_connect`

```

static CURLcode cf_quiche_connect(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_ctx`

```

struct cf_quiche_ctx {
  struct cf_quic_ctx q;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_ctx_clear`

```

static void cf_quiche_ctx_clear(struct cf_quiche_ctx *ctx)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_data_event`

```

static CURLcode cf_quiche_data_event(struct Curl_cfilter *cf,
                                     struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_data_pending`

```
 */
static bool cf_quiche_data_pending(struct Curl_cfilter *cf,
                                   const struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_destroy`

```

static void cf_quiche_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_expire_conn_closed`

```

static void cf_quiche_expire_conn_closed(struct Curl_cfilter *cf,
                                         struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_query`

```

static CURLcode cf_quiche_query(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_recv`

```

static ssize_t cf_quiche_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                              char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_send`

```

static ssize_t cf_quiche_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                              const void *buf, size_t len, CURLcode *e...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_shutdown`

```

static CURLcode cf_quiche_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data, bool *done)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_quiche_verify_peer`

```

static CURLcode cf_quiche_verify_peer(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_recv`

```

static CURLcode cf_recv_body(struct Curl_cfilter *cf,
                             struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_recv_body`

```

static CURLcode cf_recv_body(struct Curl_cfilter *cf,
                             struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cf_send`

```
  }
  CURL_TRC_CF(data, cf, "[%" CURL_PRIu64 "] cf_send(len=%zu) -> %zd, %d",
              stream? stream->id : (uint64_t)~0, len, nwritten, *err);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cfg`

```
  quiche_conn *qconn;
  quiche_config *cfg;
  quiche_h3_conn *h3c;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cfilter`

```
#include "urldata.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cft`

```
  return cf->next?
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `char`

```
 */
void Curl_quiche_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `check_resumes`

```

static void check_resumes(struct Curl_cfilter *cf,
                          struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `chunk`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `chunks`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `cleanly`

```
    failf(data,
          "HTTP/3 stream %" CURL_PRIu64 " was closed cleanly, but before "
          "getting all response header fields, treated as e...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `client`

```

    CURL_TRC_CF(data, cf, "Sent QUIC client Initial, ALPN: %s",
                alpn_protocols + 1);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `close`

```
  BIT(opened); /* TRUE after stream has been opened */
  BIT(closed); /* TRUE on stream close */
  BIT(reset);  /* TRUE on stream reset */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `closed`

```
  BIT(opened); /* TRUE after stream has been opened */
  BIT(closed); /* TRUE on stream close */
  BIT(reset);  /* TRUE on stream reset */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `code`

```

static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `comma`

```

    /* Replace each ALPN length prefix by a comma. */
    while(offset < sizeof(alpn_protocols) - 1) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `complete`

```
  BIT(send_closed); /* stream is locally closed */
  BIT(resp_hds_complete);  /* final response has been received */
  BIT(resp_got_header); /* TRUE w...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `completely`

```
     * shutdown waiting for a reply, so ware done. */
    CURL_TRC_CF(data, cf, "shutdown completely sent off, done");
    *done = TRUE;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `config`

```
  quiche_conn *qconn;
  quiche_config *cfg;
  quiche_h3_conn *h3c;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `conn`

```
#include "multiif.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `connect`

```
#include "multiif.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `connectdata`

```
                               struct Curl_easy *data,
                               struct connectdata *conn,
                               const s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `connected`

```

  if(cf->connected) {
    *done = TRUE;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `connection`

```
      if(quiche_conn_is_draining(ctx->qconn)) {
        CURL_TRC_CF(r->data, r->cf, "ingress, connection is draining");
        return CURLE_RECV_ERRO...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `connection_id`

```
                "MAX_CONCURRENT -> %d (%zu in use)",
                cf->conn->connection_id, *pres1, CONN_INUSE(cf->conn));
    return CURLE_OK;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `connkeep`

```
      *done = TRUE;
      connkeep(cf->conn, "HTTP/3 default");
    }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `const`

```
#ifdef DEBUG_QUICHE
static void quiche_debug_log(const char *line, void *argp)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `consumption`

```
 * More does not seem to improve performance. The benefit of the pool is that
 * stream buffer to not keep spares. Memory consumption goes down when s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `continue`

```
      if(sdata->conn != data->conn)
        continue;
      stream = H3_STREAM_CTX(ctx, sdata);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `control`

```
  BIT(resp_got_header); /* TRUE when h3 stream has recvd some HEADER */
  BIT(quic_flow_blocked); /* stream is blocked by QUIC flow control */
};
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `create`

```
  if(!ctx->cfg) {
    failf(data, "cannot create quiche config");
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `ctx`

```

struct cf_quiche_ctx {
  struct cf_quic_ctx q;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_easy_strerror`

```
    infof(data, "connect to %s port %u failed: %s",
          ip.remote_ip, ip.remote_port, curl_easy_strerror(result));
  }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_int64_t`

```
  while(ctx->h3c) {
    curl_int64_t stream3_id = quiche_h3_conn_poll(ctx->h3c, ctx->qconn, &ev);
    if(stream3_id == QUICHE_H3_ERR_DONE) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_off_t`

```
  struct Curl_hash streams;          /* hash `data->id` to `stream_ctx` */
  curl_off_t data_recvd;
  BIT(goaway);                       /* got GOAWAY...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_quiche`

```
#include "vquic-tls.h"
#include "curl_quiche.h"
#include "transfer.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_tls_ctx`

```
  struct ssl_peer peer;
  struct curl_tls_ctx tls;
  quiche_conn *qconn;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curl_uint64_t`

```
struct stream_ctx {
  curl_uint64_t id; /* HTTP/3 protocol stream identifier */
  struct bufq recvbuf; /* h3 response */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `curltime`

```
  uint8_t scid[QUICHE_MAX_CONN_ID_LEN];
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;   ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `current`

```
  uint8_t scid[QUICHE_MAX_CONN_ID_LEN];
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;   ...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## D

### `DATA`

```
    return "HEADERS";
  case QUICHE_H3_EVENT_DATA:
    return "DATA";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `DEBUGASSERT`

```
{
  DEBUGASSERT(stream);
  h3_stream_ctx_free((struct stream_ctx *)stream);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
static const char *cf_ev_name(quiche_h3_event *ev)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `DEBUG_QUICHE`

```

#ifdef DEBUG_QUICHE
static void quiche_debug_log(const char *line, void *argp)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `DONE`

```
    curl_int64_t stream3_id = quiche_h3_conn_poll(ctx->h3c, ctx->qconn, &ev);
    if(stream3_id == QUICHE_H3_ERR_DONE) {
      break;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `DONE_SEND`

```
    break;
  case CF_CTRL_DATA_DONE_SEND: {
    struct stream_ctx *stream = H3_STREAM_CTX(ctx, data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `DRAINING`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `DYN_HTTP_REQUEST`

```

  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `data`

```
#include "hash.h"
#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `data_done`

```

static void h3_data_done(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `data_pending`

```
/*
 * Called from transfer.c:data_pending to know if we should keep looping
 * to receive more data from the connection.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `data_recvd`

```
  struct Curl_hash streams;          /* hash `data->id` to `stream_ctx` */
  curl_off_t data_recvd;
  BIT(goaway);                       /* got GOAWAY...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `debug_log_init`

```
  /* initialize debug log callback only once */
  static int debug_log_init = 0;
  if(!debug_log_init) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `default`

```
    return "GOAWAY";
  default:
    return "Unknown";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `define`

```

/* HTTP/3 error values defined in RFC 9114, ch. 8.1 */
#define CURL_H3_NO_ERROR  (0x0100)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `defined`

```

/* HTTP/3 error values defined in RFC 9114, ch. 8.1 */
#define CURL_H3_NO_ERROR  (0x0100)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `digested`

```
  if(rctx.pkts > 0) {
    /* quiche digested ingress packets. It might have opened flow control
     * windows again. */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `dimensioned`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `discard`

```
    if(!sdata || !stream) {
      CURL_TRC_CF(data, cf, "discard event %s for unknown [%"CURL_PRId64"]",
                  cf_ev_name(ev), stream3_id)...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `discarding`

```
       * it would see the response and stop/discard sending on its own- */
      CURL_TRC_CF(data, cf, "[%" CURL_PRIu64 "] discarding data"
          ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `dms`

```
    ctx->handshake_at = ctx->q.last_op;
    CURL_TRC_CF(data, cf, "handshake complete after %dms",
                (int)Curl_timediff(ctx->handshake_a...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `does`

```
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to improve performance. The benefit of the pool is...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `done`

```
 * stream buffer to not keep spares. Memory consumption goes down when streams
 * run empty, have a large upload done, etc. */
#define H3_STREAM_POOL_...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `down`

```
 * More does not seem to improve performance. The benefit of the pool is that
 * stream buffer to not keep spares. Memory consumption goes down when s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `drain_stream`

```

static void drain_stream(struct Curl_cfilter *cf,
                         struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `draining`

```
    if(QUICHE_ERR_DONE == nread) {
      if(quiche_conn_is_draining(ctx->qconn)) {
        CURL_TRC_CF(r->data, r->cf, "ingress, connection is drainin...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `drains`

```
/*
 * flush_egress drains the buffers and sends off data.
 * Calls failf() on errors.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `due`

```
           * transfer we were called with. Otherwise we fail a transfer
           * due to a problem in another one. */
          quiche_h3_event_fre...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `dynhds`

```
  curl_int64_t stream3_id;
  struct dynhds h2_headers;
  quiche_h3_header *nva = NULL;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `dynhds_entry`

```
  for(i = 0; i < nheader; ++i) {
    struct dynhds_entry *e = Curl_dynhds_getn(&h2_headers, i);
    nva[i].name = (unsigned char *)e->name;
```

[↑ Back to docs](curl_quiche_c_docs.md)


## E

### `EXPIRE_QUIC`

```
    if(result == CURLE_AGAIN) {
      Curl_expire(data, 1, EXPIRE_QUIC);
      return CURLE_OK;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `EXPIRE_RUN_NOW`

```
        stream->quic_flow_blocked = FALSE;
        Curl_expire(data, 0, EXPIRE_RUN_NOW);
        CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] unblock", str...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `End`

```
    stream->closed = TRUE;
    streamclose(cf->conn, "End of stream");
    break;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Error`

```
                stream->id, nwritten);
    failf(data, "Error %d in HTTP/3 response body for stream[%"CURL_PRIu64"]",
          result, stream->id);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `each`

```

static int cb_each_header(uint8_t *name, size_t name_len,
                          uint8_t *value, size_t value_len,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `easy`

```
static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `easy_pollset`

```
                                     struct Curl_easy *data,
                                     struct easy_pollset *ps)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `easyp`

```
  DEBUGASSERT(data->multi);
  for(sdata = data->multi->easyp; sdata; sdata = sdata->next) {
    if(sdata->conn == data->conn) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `ecn`

```
                         struct sockaddr_storage *remote_addr,
                         socklen_t remote_addrlen, int ecn,
                         vo...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `egress`

```

static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `else`

```
  }
  else {
    DEBUGASSERT(data->multi);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `empty`

```
 * stream buffer to not keep spares. Memory consumption goes down when streams
 * run empty, have a large upload done, etc. */
#define H3_STREAM_POOL_...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `enlarge`

```
{
  /* TODO: there seems right now no API in quiche to shrink/enlarge
   * the streams windows. As we do in HTTP/2. */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `enough`

```
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
 * `dat...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `enters`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `eof`

```

    memset(ctx, 0, sizeof(*ctx));
  }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `err`

```
#include <quiche.h>
#include <openssl/err.h>
#include <openssl/ssl.h>
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `error`

```
#include "progress.h"
#include "strerror.h"
#include "http1.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `error3`

```
  struct h1_req_parser h1; /* h1 request parsing */
  curl_uint64_t error3; /* HTTP/3 stream error code */
  curl_off_t upload_left; /* number of requ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `errors`

```
 * flush_egress drains the buffers and sends off data.
 * Calls failf() on errors.
 */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `etc`

```
 * stream buffer to not keep spares. Memory consumption goes down when streams
 * run empty, have a large upload done, etc. */
#define H3_STREAM_POOL_...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `event`

```
#ifdef DEBUGBUILD
static const char *cf_ev_name(quiche_h3_event *ev)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `events`

```

static CURLcode cf_poll_events(struct Curl_cfilter *cf,
                               struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `everything`

```
  if(Curl_bufq_is_empty(&ctx->q.sendbuf)) {
    /* sent everything, quiche does not seem to support a graceful
     * shutdown waiting for a reply, so...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `example`

```
       * silently discard the send data.
       * This happens for example on redirects where the server, instead
       * of reading the full request...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `exceeds`

```
      CURL_TRC_CF(data, cf, "[%" CURL_PRIu64 "] send_body(len=%zu) "
                  "-> exceeds size", stream->id, len);
      *err = CURLE_SEND_ER...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `exhausted`

```
      /* quiche seems to report this error if the connection window is
       * exhausted. Which happens frequently and intermittent. */
      CURL_TR...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `expect`

```
    result = cf_flush_egress(cf, data);
    /* we do not expect to be able to recv anything yet */
    goto out;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `expire`

```
        stream->quic_flow_blocked = FALSE;
        Curl_expire(data, 0, EXPIRE_RUN_NOW);
        CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] unblock", str...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `expiry_ns`

```
  CURLcode result;
  curl_int64_t expiry_ns;
  curl_int64_t timeout_ns;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)


## F

### `FALSE`

```
      if(stream && stream->quic_flow_blocked) {
        stream->quic_flow_blocked = FALSE;
        Curl_expire(data, 0, EXPIRE_RUN_NOW);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `FINISHED`

```
    return "RESET";
  case QUICHE_H3_EVENT_FINISHED:
    return "FINISHED";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `fail`

```
                stream->id, nwritten);
    failf(data, "Error %d in HTTP/3 response body for stream[%"CURL_PRIu64"]",
          result, stream->id);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `failed`

```
  if(result) {
    CURL_TRC_CF(data, cf, "cf_recv, flush egress failed");
    *err = result;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `failf`

```
                stream->id, nwritten);
    failf(data, "Error %d in HTTP/3 response body for stream[%"CURL_PRIu64"]",
          result, stream->id);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `false`

```
  }
  quiche_config_enable_pacing(ctx->cfg, false);
  quiche_config_set_max_idle_timeout(ctx->cfg, CURL_QUIC_MAX_IDLE_MS);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `field`

```
          "HTTP/3 stream %" CURL_PRIu64 " was closed cleanly, but before "
          "getting all response header fields, treated as error",
         ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `fields`

```
          "HTTP/3 stream %" CURL_PRIu64 " was closed cleanly, but before "
          "getting all response header fields, treated as error",
         ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `filter`

```
#include "urldata.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `final`

```
  BIT(send_closed); /* stream is locally closed */
  BIT(resp_hds_complete);  /* final response has been received */
  BIT(resp_got_header); /* TRUE w...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `finished`

```
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* time connect handshake finished */...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `first`

```
       * sending the 30x response.
       * This is sort of a race: had the transfer loop called recv first,
       * it would see the response and st...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `first_byte_at`

```
    if(ctx->q.got_first_byte) {
      timediff_t ms = Curl_timediff(ctx->q.first_byte_at, ctx->started_at);
      *pres1 = (ms < INT_MAX)? (int)ms : I...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `flags`

```
      return TRUE;
    if(cf->cft->flags & CF_TYPE_IP_CONNECT)
      return FALSE;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `flow`

```
  BIT(resp_got_header); /* TRUE when h3 stream has recvd some HEADER */
  BIT(quic_flow_blocked); /* stream is blocked by QUIC flow control */
};
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `flush`

```

static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `flush_egress`

```

static CURLcode cf_flush_egress(struct Curl_cfilter *cf,
                                struct Curl_easy *data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `flushing`

```
  if(!Curl_bufq_is_empty(&ctx->q.sendbuf)) {
    CURL_TRC_CF(data, cf, "shutdown, flushing sendbuf");
    result = cf_flush_egress(cf, data);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `follows`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `for`

```
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to improve performance. The benefit of the pool is...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `format`

```
/*
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `found`

```

    c_exhaust = FALSE; /* Have not found any call in quiche that tells
                          us if the connection itself is blocked */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `fprintf`

```
  (void)argp;
  fprintf(stderr, "%s\n", line);
}
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `frames`

```
       not in use by any other transfer, there should not be any data here,
       only "protocol frames" */
    *input_pending = FALSE;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `free`

```
    if(ctx->h3c)
      quiche_h3_conn_free(ctx->h3c);
    if(ctx->h3config)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `freed`

```
      quiche_config_free(ctx->cfg);
    /* quiche just freed it */
    ctx->tls.ossl.ssl = NULL;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `frequently`

```
      /* quiche seems to report this error if the connection window is
       * exhausted. Which happens frequently and intermittent. */
      CURL_TR...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `from`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `from_len`

```
  recv_info.from = (struct sockaddr *)remote_addr;
  recv_info.from_len = remote_addrlen;

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `front`

```
    else
      /* data sending without specifying the data amount up front */
      stream->upload_left = -1; /* unknown */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `full`

```
#define H3_STREAM_CHUNK_SIZE    (16 * 1024)
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to imp...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `future`

```
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
     * state. The CONNECT may work in the near future again. Indicate
    ...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## G

### `GOAWAY`

```
  curl_off_t data_recvd;
  BIT(goaway);                       /* got GOAWAY from server */
  BIT(x509_store_setup);             /* if x509 store has b...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `get`

```
#define H3_STREAM_CTX(ctx,data)   ((struct stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `get_stream_easy`

```

static struct Curl_easy *get_stream_easy(struct Curl_cfilter *cf,
                                         struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `getsockname`

```
  ctx->q.local_addrlen = sizeof(ctx->q.local_addr);
  rv = getsockname(ctx->q.sockfd, (struct sockaddr *)&ctx->q.local_addr,
                   &ctx->...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `getting`

```
          "HTTP/3 stream %" CURL_PRIu64 " was closed cleanly, but before "
          "getting all response header fields, treated as error",
         ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `goaway`

```
  curl_off_t data_recvd;
  BIT(goaway);                       /* got GOAWAY from server */
  BIT(x509_store_setup);             /* if x509 store has b...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `goes`

```
 * More does not seem to improve performance. The benefit of the pool is that
 * stream buffer to not keep spares. Memory consumption goes down when s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `good`

```
#define H3_STREAM_CHUNK_SIZE    (16 * 1024)
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to imp...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `got`

```
  curl_off_t data_recvd;
  BIT(goaway);                       /* got GOAWAY from server */
  BIT(x509_store_setup);             /* if x509 store has b...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `got_first_byte`

```
  case CF_QUERY_CONNECT_REPLY_MS:
    if(ctx->q.got_first_byte) {
      timediff_t ms = Curl_timediff(ctx->q.first_byte_at, ctx->started_at);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `goto`

```
      }
      goto out;
    }
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `graceful`

```
  if(Curl_bufq_is_empty(&ctx->q.sendbuf)) {
    /* sent everything, quiche does not seem to support a graceful
     * shutdown waiting for a reply, so...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `gsolen`

```
  struct read_ctx readx;
  size_t pkt_count, gsolen;

```

[↑ Back to docs](curl_quiche_c_docs.md)


## H

### `H1_PARSE_DEFAULT_MAX_LINE_LEN`

```
                  H3_STREAM_RECV_CHUNKS, BUFQ_OPT_SOFT_LIMIT);
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `H3_STREAM_CHUNK_SIZE`

```
#define H3_STREAM_WINDOW_SIZE  (128 * 1024)
#define H3_STREAM_CHUNK_SIZE    (16 * 1024)
/* The pool keeps spares around and half of a full stream wind...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `H3_STREAM_CTX`

```

#define H3_STREAM_CTX(ctx,data)   ((struct stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `H3_STREAM_POOL_SPARES`

```
 * run empty, have a large upload done, etc. */
#define H3_STREAM_POOL_SPARES \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `H3_STREAM_RECV_CHUNKS`

```
 * chunk size and window size */
#define H3_STREAM_RECV_CHUNKS \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `H3_STREAM_SEND_CHUNKS`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
#define H3_STREAM_SEND_CHUNKS \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `H3_STREAM_WINDOW_SIZE`

```

#define H3_STREAM_WINDOW_SIZE  (128 * 1024)
#define H3_STREAM_CHUNK_SIZE    (16 * 1024)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HAVE_QUICHE_CONN_SET_QLOG_FD`

```
  /* Known to not work on Windows */
#if !defined(_WIN32) && defined(HAVE_QUICHE_CONN_SET_QLOG_FD)
  {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HEADER`

```
  BIT(resp_hds_complete);  /* final response has been received */
  BIT(resp_got_header); /* TRUE when h3 stream has recvd some HEADER */
  BIT(quic_f...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HEADERS`

```
  switch(quiche_h3_event_type(ev)) {
  case QUICHE_H3_EVENT_HEADERS:
    return "HEADERS";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HOLD`

```
    if(nwritten == QUICHE_H3_ERR_DONE || (nwritten == 0 && len > 0)) {
      /* TODO: we seem to be blocked on flow control and should HOLD
       * s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HTTP`

```

/* HTTP/3 error values defined in RFC 9114, ch. 8.1 */
#define CURL_H3_NO_ERROR  (0x0100)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HTTPREQ_POST`

```
  switch(data->state.httpreq) {
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HTTPREQ_POST_FORM`

```
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HTTPREQ_POST_MIME`

```
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HTTPREQ_PUT`

```
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
    if(data->state.infilesize != -1)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `HTTP_PSEUDO_STATUS`

```

  if((name_len == 7) && !strncmp(HTTP_PSEUDO_STATUS, (char *)name, 7)) {
    CURL_TRC_CF(x->data, x->cf, "[%" CURL_PRIu64 "] status: %.*s",
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Have`

```

    c_exhaust = FALSE; /* Have not found any call in quiche that tells
                          us if the connection itself is blocked */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h1_req_parser`

```
  struct bufq recvbuf; /* h3 response */
  struct h1_req_parser h1; /* h1 request parsing */
  curl_uint64_t error3; /* HTTP/3 stream error code */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h2_headers`

```
  curl_int64_t stream3_id;
  struct dynhds h2_headers;
  quiche_h3_header *nva = NULL;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3_data_done`

```

static void h3_data_done(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3_data_pause`

```

static CURLcode h3_data_pause(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3_data_setup`

```

static CURLcode h3_data_setup(struct Curl_cfilter *cf,
                              struct Curl_easy *data)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3_open_stream`

```

static ssize_t h3_open_stream(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3_process_event`

```

static CURLcode h3_process_event(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3_stream_ctx_free`

```

static void h3_stream_ctx_free(struct stream_ctx *stream)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3_stream_hash_free`

```

static void h3_stream_hash_free(void *stream)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3c`

```
  quiche_config *cfg;
  quiche_h3_conn *h3c;
  quiche_h3_config *h3config;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `h3config`

```
  quiche_h3_conn *h3c;
  quiche_h3_config *h3config;
  uint8_t scid[QUICHE_MAX_CONN_ID_LEN];
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `had`

```

  /* recvbuf had nothing before, maybe after progressing ingress? */
  if(nread < 0 && !Curl_bufq_is_empty(&stream->recvbuf)) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `half`

```
#define H3_STREAM_CHUNK_SIZE    (16 * 1024)
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to imp...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `handle`

```
  if(stream) {
    CURL_TRC_CF(data, cf, "[%"CURL_PRIu64"] easy handle is done", stream->id);
    if(ctx->qconn && !stream->closed) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `handshake`

```
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* time connect handshake finished */...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `handshake_at`

```
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* time connect handshake finished */...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `happen`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `happens`

```
      /* quiche seems to report this error if the connection window is
       * exhausted. Which happens frequently and intermittent. */
      CURL_TR...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `has`

```
#include "bufq.h"
#include "hash.h"
#include "urldata.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `hash`

```
#include "bufq.h"
#include "hash.h"
#include "urldata.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `header`

```
  BIT(resp_hds_complete);  /* final response has been received */
  BIT(resp_got_header); /* TRUE when h3 stream has recvd some HEADER */
  BIT(quic_f...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `here`

```
      /* Connection timed out, expire all transfers belonging to it
       * as will not get any more POLL events here. */
      cf_quiche_expire_conn...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `hold`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `http1`

```
#include "strerror.h"
#include "http1.h"
#include "vquic.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `httpreq`

```

  switch(data->state.httpreq) {
  case HTTPREQ_POST:
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `httpversion`

```
  cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
  cf->conn->httpversion = 30;
  cf->conn->bundle->multiuse = BUNDLE_MULTIPLE...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## I

### `INT_MAX`

```
    }
    *pres1 = (max_streams > INT_MAX)? INT_MAX : (int)max_streams;
    CURL_TRC_CF(data, cf, "query conn[%" CURL_FORMAT_CURL_OFF_T "]: "
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Index`

```

/* Index where :authority header field will appear in request header
   field list. */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Indicate`

```
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
     * state. The CONNECT may work in the near future again. Indicate
    ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Initial`

```

    CURL_TRC_CF(data, cf, "Sent QUIC client Initial, ALPN: %s",
                alpn_protocols + 1);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `identifier`

```
struct stream_ctx {
  curl_uint64_t id; /* HTTP/3 protocol stream identifier */
  struct bufq recvbuf; /* h3 response */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `idle`

```
      if(quiche_conn_is_timed_out(ctx->qconn))
        failf(data, "connection closed by idle timeout");
      else
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `ifdef`

```

#ifdef USE_QUICHE
#include <quiche.h>
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `ifndef`

```
out:
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  if(result && result != CURLE_AGAIN) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `improve`

```
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to improve performance. The benefit of the pool is...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_quiche_c_docs.md)

### `incomplete`

```
    *err = CURLE_HTTP3;
    CURL_TRC_CF(data, cf, "[%" CURL_PRIu64 "] cf_recv, closed incomplete"
                " -> %d", stream->id, *err);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `inet_pton`

```
#include "transfer.h"
#include "inet_pton.h"
#include "vtls/openssl.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `infilesize`

```
  case HTTPREQ_PUT:
    if(data->state.infilesize != -1)
      stream->upload_left = data->state.infilesize;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `info`

```
/*
 * Store quiche version info in this buffer.
 */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `infof`

```
  if(Curl_trc_is_verbose(data)) {
    infof(data, "[HTTP/3] [%" CURL_PRIu64 "] OPENED stream for %s",
          stream->id, data->state.url);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `ingress`

```
      if(quiche_conn_is_draining(ctx->qconn)) {
        CURL_TRC_CF(r->data, r->cf, "ingress, connection is draining");
        return CURLE_RECV_ERRO...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `initialize`

```
#ifdef DEBUG_QUICHE
  /* initialize debug log callback only once */
  static int debug_log_init = 0;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `input_pending`

```
                                    struct Curl_easy *data,
                                    bool *input_pending)
{
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `instance`

```
  else if(quiche_conn_is_draining(ctx->qconn)) {
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right a...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `instead`

```
       * silently discard the send data.
       * This happens for example on redirects where the server, instead
       * of reading the full request...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `int`

```
#include "vquic.h"
#include "vquic_int.h"
#include "vquic-tls.h"
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `intermittent`

```
      /* quiche seems to report this error if the connection window is
       * exhausted. Which happens frequently and intermittent. */
      CURL_TR...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `internals`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_quiche_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Known`

```

  /* Known to not work on Windows */
#if !defined(_WIN32) && defined(HAVE_QUICHE_CONN_SET_QLOG_FD)
```

[↑ Back to docs](curl_quiche_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)


## M

### `MAX_CONCURRENT`

```
  switch(query) {
  case CF_QUERY_MAX_CONCURRENT: {
    curl_uint64_t max_streams = CONN_INUSE(cf->conn);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `MAX_PKT_BURST`

```
    ++pkt_count;
    if((size_t)nread < gsolen || pkt_count >= MAX_PKT_BURST) {
      result = vquic_send(cf, data, &ctx->q, gsolen);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `MUST`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Memory`

```
 * More does not seem to improve performance. The benefit of the pool is that
 * stream buffer to not keep spares. Memory consumption goes down when s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `More`

```
/* The pool keeps spares around and half of a full stream windows seems good.
 * More does not seem to improve performance. The benefit of the pool is...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## N

### `NULL`

```
    /* quiche just freed it */
    ctx->tls.ossl.ssl = NULL;
    Curl_vquic_tls_cleanup(&ctx->tls);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Not`

```
        return result;
      /* Nothing more to add, flush and leave */
      result = vquic_send(cf, data, &ctx->q, gsolen);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Nothing`

```
        return result;
      /* Nothing more to add, flush and leave */
      result = vquic_send(cf, data, &ctx->q, gsolen);
```

[↑ Back to docs](curl_quiche_c_docs.md)


## O

### `OPENED`

```
  if(Curl_trc_is_verbose(data)) {
    infof(data, "[HTTP/3] [%" CURL_PRIu64 "] OPENED stream for %s",
          stream->id, data->state.url);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Only`

```
        if(data == sdata) {
          /* Only report this error to the caller if it is about the
           * transfer we were called with. Otherwise ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Otherwise`

```
          /* Only report this error to the caller if it is about the
           * transfer we were called with. Otherwise we fail a transfer
         ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Our`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## P

### `POLL`

```
      /* Connection timed out, expire all transfers belonging to it
       * as will not get any more POLL events here. */
      cf_quiche_expire_conn...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## Q

### `QUIC`

```

#ifdef USE_QUICHE
#include <quiche.h>
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_ERR_DONE`

```
  if(nread < 0) {
    if(QUICHE_ERR_DONE == nread) {
      if(quiche_conn_is_draining(ctx->qconn)) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_ERR_TLS_FAIL`

```
    }
    else if(QUICHE_ERR_TLS_FAIL == nread) {
      long verify_ok = SSL_get_verify_result(ctx->tls.ossl.ssl);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_APPLICATION_PROTOCOL`

```
                                       (uint8_t *)
                                       QUICHE_H3_APPLICATION_PROTOCOL,
                            ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_ERR_DONE`

```
    curl_int64_t stream3_id = quiche_h3_conn_poll(ctx->h3c, ctx->qconn, &ev);
    if(stream3_id == QUICHE_H3_ERR_DONE) {
      break;
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_ERR_STREAM_BLOCKED`

```
  if(stream3_id < 0) {
    if(QUICHE_H3_ERR_STREAM_BLOCKED == stream3_id) {
      /* quiche seems to report this error if the connection window is
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_EVENT_DATA`

```
    return "HEADERS";
  case QUICHE_H3_EVENT_DATA:
    return "DATA";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_EVENT_FINISHED`

```
    return "RESET";
  case QUICHE_H3_EVENT_FINISHED:
    return "FINISHED";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_EVENT_GOAWAY`

```
    return "FINISHED";
  case QUICHE_H3_EVENT_GOAWAY:
    return "GOAWAY";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_EVENT_HEADERS`

```
  switch(quiche_h3_event_type(ev)) {
  case QUICHE_H3_EVENT_HEADERS:
    return "HEADERS";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_EVENT_RESET`

```
    return "DATA";
  case QUICHE_H3_EVENT_RESET:
    return "RESET";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_TRANSPORT_ERR_FINAL_SIZE`

```
    }
    else if(nwritten == QUICHE_H3_TRANSPORT_ERR_FINAL_SIZE) {
      CURL_TRC_CF(data, cf, "[%" CURL_PRIu64 "] send_body(len=%zu) "
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_H3_TRANSPORT_ERR_INVALID_STREAM_STATE`

```
    }
    else if(nwritten == QUICHE_H3_TRANSPORT_ERR_INVALID_STREAM_STATE) {
      CURL_TRC_CF(data, cf, "[%" CURL_PRIu64 "] send_body(len=%zu) "
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_MAX_CONN_ID_LEN`

```
  quiche_h3_config *h3config;
  uint8_t scid[QUICHE_MAX_CONN_ID_LEN];
  struct curltime started_at;        /* time the current attempt started */
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_PROTOCOL_VERSION`

```

  ctx->cfg = quiche_config_new(QUICHE_PROTOCOL_VERSION);
  if(!ctx->cfg) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_SHUTDOWN_READ`

```
      quiche_conn_stream_shutdown(ctx->qconn, stream->id,
                                  QUICHE_SHUTDOWN_READ, CURL_H3_NO_ERROR);
      if(!stream-...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUICHE_SHUTDOWN_WRITE`

```
        quiche_conn_stream_shutdown(ctx->qconn, stream->id,
                                    QUICHE_SHUTDOWN_WRITE, CURL_H3_NO_ERROR);
        stre...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `QUIC_MAX_STREAMS`

```

#define QUIC_MAX_STREAMS              (100)

```

[↑ Back to docs](curl_quiche_c_docs.md)


## R

### `RESET`

```
    return "DATA";
  case QUICHE_H3_EVENT_RESET:
    return "RESET";
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `RFC`

```

/* HTTP/3 error values defined in RFC 9114, ch. 8.1 */
#define CURL_H3_NO_ERROR  (0x0100)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Receive`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Replace`

```

    /* Replace each ALPN length prefix by a comma. */
    while(offset < sizeof(alpn_protocols) - 1) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Reset`

```
    stream->send_closed = TRUE;
    streamclose(cf->conn, "Reset of stream");
    return result;
```

[↑ Back to docs](curl_quiche_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `SSL`

```
    else if(QUICHE_ERR_TLS_FAIL == nread) {
      long verify_ok = SSL_get_verify_result(ctx->tls.ossl.ssl);
      if(verify_ok != X509_V_OK) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `SSL_get_verify_result`

```
    else if(QUICHE_ERR_TLS_FAIL == nread) {
      long verify_ok = SSL_get_verify_result(ctx->tls.ossl.ssl);
      if(verify_ok != X509_V_OK) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Send`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Sent`

```

    CURL_TRC_CF(data, cf, "Sent QUIC client Initial, ALPN: %s",
                alpn_protocols + 1);
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Store`

```
/*
 * Store quiche version info in this buffer.
 */
```

[↑ Back to docs](curl_quiche_c_docs.md)


## T

### `TODO`

```
    if(nwritten == QUICHE_H3_ERR_DONE || (nwritten == 0 && len > 0)) {
      /* TODO: we seem to be blocked on flow control and should HOLD
       * s...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `TRNSPRT_QUIC`

```

  result = Curl_ssl_peer_init(&ctx->peer, cf, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `TRUE`

```
  curl_off_t upload_left; /* number of request bytes left to upload */
  BIT(opened); /* TRUE after stream has been opened */
  BIT(closed); /* TRUE o...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Take`

```

  /* Take in the events and distribute them to the transfers. */
  while(ctx->h3c) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_quiche_c_docs.md)


## U

### `UDP`

```

  /* Connect the UDP filter first */
  if(!cf->next->connected) {
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `USE_QUICHE`

```

#ifdef USE_QUICHE
#include <quiche.h>
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Unknown`

```
  default:
    return "Unknown";
  }
```

[↑ Back to docs](curl_quiche_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `When`

```
  else if(quiche_conn_is_draining(ctx->qconn)) {
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right a...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Which`

```
      /* quiche seems to report this error if the connection window is
       * exhausted. Which happens frequently and intermittent. */
      CURL_TR...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `Windows`

```

  /* Known to not work on Windows */
#if !defined(_WIN32) && defined(HAVE_QUICHE_CONN_SET_QLOG_FD)
```

[↑ Back to docs](curl_quiche_c_docs.md)


## X

### `X509_V_OK`

```
      long verify_ok = SSL_get_verify_result(ctx->tls.ossl.ssl);
      if(verify_ok != X509_V_OK) {
        failf(r->data, "SSL certificate problem: %...
```

[↑ Back to docs](curl_quiche_c_docs.md)

### `X509_verify_cert_error_string`

```
        failf(r->data, "SSL certificate problem: %s",
              X509_verify_cert_error_string(verify_ok));
        return CURLE_PEER_FAILED_VERIFI...
```

[↑ Back to docs](curl_quiche_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_quiche_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
