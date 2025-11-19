# Keywords Index: curl_ngtcp2.c

**Source:** `third_party/curl/lib/vquic/curl_ngtcp2.c`
**Total Keywords:** 500

---


## A

### `ACK`

```
/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
 * when we take things...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `ACKed`

```
    return NGHTTP3_ERR_CALLBACK_FAILURE;
  /* nghttp3 keeps references to the sendbuf data until it is ACKed
   * by the server (see `cb_h3_acked_req_...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `ACKs`

```
/**
 * Connection maintenance like timeouts on packet ACKs etc. are done by us, not
 * the OS like for TCP. POLL events on the socket therefore are no...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `AGAIN`

```
  }
  *err = CURLE_AGAIN;
  nread = -1;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `API`

```
{
  /* TODO: there seems right now no API in ngtcp2 to shrink/enlarge
   * the streams windows. As we do in HTTP/2. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `AUTHORITY_DST_IDX`

```
   field list. */
#define AUTHORITY_DST_IDX 3

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `All`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Any`

```
   * ACKed yet.
   * Any amount beyond `sendbuf_len_in_flight` we need still to pass
   * to nghttp3. Do that now, if we can. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `aborting`

```
        CURL_TRC_CF(data, cf, "error %d adding shutdown packets to sendbuf, "
                    "aborting shutdown", result);
        goto out;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `about`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `above`

```
  (void)Curl_qlogdir(data, ctx->scid.data, NGTCP2_MAX_CIDLEN, &qfd);
  ctx->qlogfd = qfd; /* -1 if failure above */
  quic_settings(ctx, data, pktx);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `access`

```

/* How to access `call_data` from a cf_ngtcp2 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `ack_datagram`

```
  NULL, /* recv_datagram */
  NULL, /* ack_datagram */
  NULL, /* lost_datagram */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `acked_stream_data`

```
static int
cb_acked_stream_data_offset(ngtcp2_conn *tconn, int64_t stream_id,
                            uint64_t offset, uint64_t datalen, void *use...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `acknowledged`

```
    return 0;
  /* The server acknowledged `datalen` of bytes from our request body.
   * This is a delta. We have kept this data in `sendbuf` for
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `active`

```
/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
 * when we take things...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `add`

```

  rv = nghttp3_conn_add_ack_offset(ctx->h3conn, stream_id, datalen);
  if(rv && rv != NGHTTP3_ERR_STREAM_NOT_FOUND) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `added`

```
            (gsolen > path_max_payload_size && (size_t)nread != gsolen)) {
      /* The just added packet is a PMTUD *or* the one(s) before the
      ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `adding`

```
      if(result) {
        CURL_TRC_CF(data, cf, "error %d adding shutdown packets to sendbuf, "
                    "aborting shutdown", result);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `addrlen`

```
                         struct sockaddr_storage *remote_addr,
                         socklen_t remote_addrlen, int ecn,
                         vo...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `after`

```

  /* we might be called by nghttp3 after we already cleaned up */
  if(!stream)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `again`

```
 * sufficient.
 * ngtcp2 tells us when it wants to be invoked again. We handle that via
 * the `Curl_expire()` mechanisms.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `alive`

```

static bool cf_ngtcp2_conn_is_alive(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `all`

```
  ngtcp2_crypto_conn_ref conn_ref;
  struct cf_call_data call_data;
  nghttp3_conn *h3conn;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `alpn`

```
      cf->connected = TRUE;
      cf->conn->alpn = CURL_HTTP_VERSION_3;
      *done = TRUE;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `already`

```

  /* we might be called by nghttp3 after we already cleaned up */
  if(!stream)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `amount`

```

/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `announce`

```

  /* Both sides of the QUIC connection announce they max idle times in
   * the transport parameters. Look at the minimum of both and if
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `another`

```
   * When `NGTCP2_ERR_WRITE_MORE` is returned, we *need* to make
   * another iteration.
   * When ngtcp2 is happy (because it has no other frame that...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `any`

```
    stream->xfer_result = Curl_xfer_write_resp(data, buf, blen, eos);
    /* If the transfer write is errored, we do not want any more data */
    if(...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `anything`

```
    result = cf_progress_egress(cf, data, &pktx);
    /* we do not expect to be able to recv anything yet */
    goto out;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `app_error`

```
    ngtcp2_ccerr_set_application_error(&ctx->last_error,
      nghttp3_err_infer_quic_app_error_code(code), NULL, 0);
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `app_error_code`

```
    ngtcp2_ccerr_set_application_error(&ctx->last_error,
      nghttp3_err_infer_quic_app_error_code(code), NULL, 0);
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `appear`

```

/* Index where :authority header field will appear in request header
   field list. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `arg1`

```
                                     struct Curl_easy *data,
                                     int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `arg2`

```
                                     struct Curl_easy *data,
                                     int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `around`

```
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
/* The pool keeps spares around and half of a full stream windows
 * seems good. More does not seem to impr...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `arrived`

```
    CF_DATA_SAVE(save, cf, data);
    /* Set after transport params arrived and continually updated
     * by callback. QUIC counts the number over th...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `ask`

```
  ngtcp2_crypto_decrypt_cb,
  ngtcp2_crypto_hp_mask_cb,
  cb_recv_stream_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `assembled`

```
   * or it has nothing more to send), it returns the total length
   * of the assembled packet. This may be 0 if there was nothing to send. */
  nwrit...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `attempt`

```
  nghttp3_settings h3settings;
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* tim...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `attempts`

```
    if(rc == -1) {
      /* on write error, stop further write attempts */
      close(ctx->qlogfd);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `authority`

```

/* Index where :authority header field will appear in request header
   field list. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `avail_bidi_streams`

```
    else if(ctx->max_bidi_streams) {
      uint64_t avail_bidi_streams = 0;
      uint64_t max_streams = CONN_INUSE(cf->conn);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `away`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## B

### `BIT`

```
  int qlogfd;
  BIT(shutdown_started);             /* queued shutdown packets */
};
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `BUFQ_OPT_NONE`

```
  Curl_bufq_initp(&stream->sendbuf, &ctx->stream_bufcp,
                  H3_STREAM_SEND_CHUNKS, BUFQ_OPT_NONE);
  stream->sendbuf_len_in_flight = 0;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
  cf->conn->httpversion = 30;
  cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Because`

```
   * Since a PMTUD might be rejected right on send, we do not want it
   * be followed by other packets of lesser size. Because those would
   * also ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Both`

```

  /* Both sides of the QUIC connection announce they max idle times in
   * the transport parameters. Look at the minimum of both and if
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `base`

```
    result = Curl_http_decode_status(&stream->status_code,
                                     (const char *)h3val.base, h3val.len);
    if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `because`

```
   * another iteration.
   * When ngtcp2 is happy (because it has no other frame that would fit
   * or it has nothing more to send), it returns the t...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `been`

```
   * `sendbuf_len_in_flight` is the amount of bytes in `sendbuf`
   * that we have already passed to nghttp3, but which have not been
   * ACKed yet.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `before`

```
    failf(data,
          "HTTP/3 stream %" CURL_PRId64 " was closed cleanly, but before "
          "getting all response header fields, treated as e...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `begin_headers`

```
  cb_h3_deferred_consume,
  NULL, /* begin_headers */
  cb_h3_recv_header,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `begin_trailers`

```
  cb_h3_end_headers,
  NULL, /* begin_trailers */
  cb_h3_recv_header,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `benefit`

```
 * seems good. More does not seem to improve performance.
 * The benefit of the pool is that stream buffer to not keep
 * spares. Memory consumption g...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `beyond`

```
   * ACKed yet.
   * Any amount beyond `sendbuf_len_in_flight` we need still to pass
   * to nghttp3. Do that now, if we can. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bidi`

```
  uint64_t max_idle_ms;              /* max idle time for QUIC connection */
  uint64_t used_bidi_streams;        /* bidi streams we have opened */
  ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bits`

```
  struct h3_stream_ctx *stream = H3_STREAM_CTX(ctx, data);
  unsigned char bits;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `blen`

```
                                  struct h3_stream_ctx *stream,
                                  const char *buf, size_t blen, bool eos)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `block`

```
  bool send_closed; /* stream is local closed */
  BIT(quic_flow_blocked); /* stream is blocked by QUIC flow control */
};
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `blocked`

```
  bool send_closed; /* stream is local closed */
  BIT(quic_flow_blocked); /* stream is blocked by QUIC flow control */
};
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `blocking`

```
                                  struct Curl_easy *data,
                                  bool blocking, bool *done)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `body`

```
  curl_int64_t id; /* HTTP/3 protocol identifier */
  struct bufq sendbuf;   /* h3 request body */
  struct h1_req_parser h1; /* h1 request parsing */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bool`

```
  CURLcode xfer_result; /* result from xfer_resp_write(_hd) */
  bool resp_hds_complete; /* we have a complete, final response */
  bool closed; /* TR...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `both`

```
   * now and then a packet payload larger than the minimum. It that
   * is ACKed by the peer, both parties know that it works and
   * the subsequent...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `break`

```
      stream->upload_left = -1; /* unknown */
    break;
  default:
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `budget`

```
     * connection, ever increasing.
     * We count the *open* transfers plus the budget for new ones. */
    if(!ctx->qconn || ctx->shutdown_started)...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `buf`

```
#include "strerror.h"
#include "dynbuf.h"
#include "http1.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bufc_pool`

```
  struct curltime reconnect_at;      /* time the next attempt should start */
  struct bufc_pool stream_bufcp;     /* chunk pool for streams */
  stru...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `buffer`

```

/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `buffered`

```
  CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] read req body -> "
              "%d vecs%s with %zu (buffered=%zu, left=%"
              CURL_FORMAT_CURL...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `buffering`

```
   * be followed by other packets of lesser size. Because those would
   * also fail then. So, if we detect a PMTUD while buffering, we flush.
   */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `buflen`

```
                               int64_t sid, uint64_t offset,
                               const uint8_t *buf, size_t buflen,
                       ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bufq`

```
  curl_int64_t id; /* HTTP/3 protocol identifier */
  struct bufq sendbuf;   /* h3 request body */
  struct h1_req_parser h1; /* h1 request parsing */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bundle`

```
  cf->conn->httpversion = 30;
  cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `burst`

```
/* ngtcp2 default congestion controller does not perform pacing. Limit
   the maximum packet burst to MAX_PKT_BURST packets. */
#define MAX_PKT_BURST ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bytecount`

```
          "HTTP/3 stream %" CURL_PRId64 " reset by server", stream->id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP3;
    goto ou...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `bytes`

```
  curl_uint64_t error3; /* HTTP/3 stream error code */
  curl_off_t upload_left; /* number of request bytes left to upload */
  int status_code; /* HT...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## C

### `CF_CTRL_DATA_DETACH`

```
    break;
  case CF_CTRL_DATA_DETACH:
    h3_data_done(cf, data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_CTRL_DATA_DONE`

```
    break;
  case CF_CTRL_DATA_DONE:
    h3_data_done(cf, data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_CTRL_DATA_DONE_SEND`

```
    break;
  case CF_CTRL_DATA_DONE_SEND: {
    struct h3_stream_ctx *stream = H3_STREAM_CTX(ctx, data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_CTRL_DATA_IDLE`

```
  }
  case CF_CTRL_DATA_IDLE: {
    struct h3_stream_ctx *stream = H3_STREAM_CTX(ctx, data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_CTRL_DATA_PAUSE`

```
    break;
  case CF_CTRL_DATA_PAUSE:
    result = h3_data_pause(cf, data, (arg1 != 0));
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_CTRL_DATA_SETUP`

```
  switch(event) {
  case CF_CTRL_DATA_SETUP:
    break;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_CTX_CALL_DATA`

```
/* How to access `call_data` from a cf_ngtcp2 filter */
#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_DATA_CURRENT`

```
  if(!data)
    data = CF_DATA_CURRENT(cf);
  if(data)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_DATA_RESTORE`

```
    Curl_pollset_set(data, ps, ctx->q.sockfd, want_recv, want_send);
    CF_DATA_RESTORE(cf, save);
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_DATA_SAVE`

```

    CF_DATA_SAVE(save, cf, data);
    c_exhaust = want_send && (!ngtcp2_conn_get_cwnd_left(ctx->qconn) ||
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_QUERY_CONNECT_REPLY_MS`

```
  }
  case CF_QUERY_CONNECT_REPLY_MS:
    if(ctx->q.got_first_byte) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_QUERY_MAX_CONCURRENT`

```
  switch(query) {
  case CF_QUERY_MAX_CONCURRENT: {
    DEBUGASSERT(pres1);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
  }
  case CF_QUERY_TIMER_APPCONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
    return CURLE_OK;
  case CF_QUERY_TIMER_CONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_TYPE_MULTIPLEX`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CF_TYPE_SSL`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CLOSED`

```
  return (NGHTTP3_ERR_FATAL >= code) ||
         (NGHTTP3_ERR_H3_CLOSED_CRITICAL_STREAM == code);
}
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CONNECT`

```
  if(ngtcp2_conn_get_streams_uni_left(ctx->qconn) < 3) {
    return CURLE_QUIC_CONNECT_ERROR;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CONNECTION_CLOSE`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CONN_INUSE`

```
      uint64_t avail_bidi_streams = 0;
      uint64_t max_streams = CONN_INUSE(cf->conn);
      if(ctx->max_bidi_streams > ctx->used_bidi_streams)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CRLF`

```
    return 0;
  /* add a CRLF only if we have received some headers */
  h3_xfer_write_resp_hd(cf, data, stream, STRCONST("\r\n"), stream->closed);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_AGAIN`

```
  }
  *err = CURLE_AGAIN;
  nread = -1;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_FAILED_INIT`

```
    failf(data, "initialization failure, transfer not http initialized");
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_HTTP3`

```
          "HTTP/3 stream %" CURL_PRId64 " reset by server", stream->id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP3;
    goto ou...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_OK`

```
  if(stream)
    return CURLE_OK;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!stream)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
          "HTTP/3 stream %" CURL_PRId64 " reset by server", stream->id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP3;
    goto ou...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
         is a common reason for this */
      return CURLE_PEER_FAILED_VERIFICATION;
    return CURLE_RECV_ERROR;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_QUIC_CONNECT_ERROR`

```
  if(ngtcp2_conn_get_streams_uni_left(ctx->qconn) < 3) {
    return CURLE_QUIC_CONNECT_ERROR;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_RECV_ERROR`

```
  if(!stream || ctx->shutdown_started) {
    *err = CURLE_RECV_ERROR;
    goto out;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_SEND_ERROR`

```
        cf_ngtcp2_err_set(cf, data, rv);
        return CURLE_SEND_ERROR;
      }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
     * that as a "weird" reply. */
    result = CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLMIN`

```
  /* maximum number of packets buffered before we flush to the socket */
  max_pktcnt = CURLMIN(MAX_PKT_BURST,
                       ctx->q.sendbuf.c...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_CSELECT_IN`

```
  (void)cf;
  bits = CURL_CSELECT_IN;
  if(stream && stream->upload_left && !stream->send_closed)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_CSELECT_OUT`

```
  if(stream && stream->upload_left && !stream->send_closed)
    bits |= CURL_CSELECT_OUT;
  if(data->state.select_bits != bits) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
  if(result) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
              "%d vecs%s with %zu (buffered=%zu, left=%"
              CURL_FORMAT_CURL_OFF_T ")",
              stream->id, (int)nvecs,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
      cf->connected = TRUE;
      cf->conn->alpn = CURL_HTTP_VERSION_3;
      *done = TRUE;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```
                  H3_STREAM_POOL_SPARES);
  Curl_dyn_init(&ctx->scratch, CURL_MAX_HTTP_HEADER);
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_has...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_PRId64`

```
    if(result)
      CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cancel stream -> %d",
                  stream->id, result);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_PRIu64`

```
  CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] quic close(app_error=%"
              CURL_PRIu64 ") -> %d", stream_id, (curl_uint64_t)app_error_code,
   ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_QUIC_MAX_IDLE_MS`

```
  ctx->max_stream_window = H3_STREAM_WINDOW_SIZE;
  ctx->max_idle_ms = CURL_QUIC_MAX_IDLE_MS;
  Curl_bufcp_init(&ctx->stream_bufcp, H3_STREAM_CHUNK_SI...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURL_TRC_CF`

```
    if(result)
      CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cancel stream -> %d",
                  stream->id, result);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `CURLcode`

```
struct pkt_io_ctx;
static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Called`

```
/*
 * Called from transfer.c:data_pending to know if we should keep looping
 * to receive more data from the connection.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Chunk`

```
 * when we take things out of the buffer.
 * Chunk size is large enough to take a full DATA frame */
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Connect`

```
/**
 * Connection maintenance like timeouts on packet ACKs etc. are done by us, not
 * the OS like for TCP. POLL events on the socket therefore are no...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Connection`

```
/**
 * Connection maintenance like timeouts on packet ACKs etc. are done by us, not
 * the OS like for TCP. POLL events on the socket therefore are no...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_addrinfo`

```
                               struct connectdata *conn,
                               const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufcp_free`

```
    ngtcp2_conn_del(ctx->qconn);
  Curl_bufcp_free(&ctx->stream_bufcp);
  Curl_dyn_free(&ctx->scratch);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufcp_init`

```
  ctx->max_idle_ms = CURL_QUIC_MAX_IDLE_MS;
  Curl_bufcp_init(&ctx->stream_bufcp, H3_STREAM_CHUNK_SIZE,
                  H3_STREAM_POOL_SPARES);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_free`

```
{
  Curl_bufq_free(&stream->sendbuf);
  Curl_h1_req_parse_free(&stream->h1);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_initp`

```
  /* on send, we control how much we put into the buffer */
  Curl_bufq_initp(&stream->sendbuf, &ctx->stream_bufcp,
                  H3_STREAM_SEND_C...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_is_empty`

```
  Curl_pollset_check(data, ps, ctx->q.sockfd, &want_recv, &want_send);
  if(!want_send && !Curl_bufq_is_empty(&ctx->q.sendbuf))
    want_send = TRUE;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_len`

```
  /* Resume upload processing if we have more data to send */
  if(stream->sendbuf_len_in_flight < Curl_bufq_len(&stream->sendbuf)) {
    int rv = ngh...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_peek_at`

```
    while(nvecs < veccnt &&
          Curl_bufq_peek_at(&stream->sendbuf,
                            stream->sendbuf_len_in_flight,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_sipn`

```
    /* add the next packet to send, if any, to our buffer */
    nread = Curl_bufq_sipn(&ctx->q.sendbuf, max_payload_size,
                           ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_skip`

```
    skiplen = (size_t)datalen;
  Curl_bufq_skip(&stream->sendbuf, skiplen);
  stream->sendbuf_len_in_flight -= skiplen;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_bufq_write`

```
  else {
    sent = Curl_bufq_write(&stream->sendbuf, buf, len, err);
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cf_send, add to "
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_http3, ctx);
  if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  cf_ngtcp2_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  cf_ngtcp2_query,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cf_def_get_host`

```
  cf_ngtcp2_shutdown,
  Curl_cf_def_get_host,
  cf_ngtcp2_adjust_pollset,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cf_ngtcp2_create`

```

CURLcode Curl_cf_ngtcp2_create(struct Curl_cfilter **pcf,
                               struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cf_socket_peek`

```

  Curl_cf_socket_peek(cf->next, data, &ctx->q.sockfd, &sockaddr, NULL);
  if(!sockaddr)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cf_udp_create`

```

  result = Curl_cf_udp_create(&udp_cf, data, conn, ai, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cfilter`

```
struct pkt_io_ctx;
static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cft_http3`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_conn_cf_connect`

```
  if(!cf->next->connected) {
    result = Curl_conn_cf_connect(cf->next, data, blocking, done);
    if(result || !*done)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_conn_cf_discard_sub`

```
    if(udp_cf)
      Curl_conn_cf_discard_sub(cf, udp_cf, data, TRUE);
    Curl_safefree(cf);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_conn_is_ngtcp2`

```

bool Curl_conn_is_ngtcp2(const struct Curl_easy *data,
                         const struct connectdata *conn,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dyn_addn`

```
    Curl_dyn_reset(&ctx->scratch);
    result = Curl_dyn_addn(&ctx->scratch, STRCONST("HTTP/3 "));
    if(!result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dyn_free`

```
  Curl_bufcp_free(&ctx->stream_bufcp);
  Curl_dyn_free(&ctx->scratch);
  Curl_hash_clean(&ctx->streams);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dyn_init`

```
                  H3_STREAM_POOL_SPARES);
  Curl_dyn_init(&ctx->scratch, CURL_MAX_HTTP_HEADER);
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_has...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dyn_len`

```
      h3_xfer_write_resp_hd(cf, data, stream, Curl_dyn_ptr(&ctx->scratch),
                            Curl_dyn_len(&ctx->scratch), FALSE);
    CURL_T...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dyn_ptr`

```
    if(!result)
      h3_xfer_write_resp_hd(cf, data, stream, Curl_dyn_ptr(&ctx->scratch),
                            Curl_dyn_len(&ctx->scratch), FA...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dyn_reset`

```
      return -1;
    Curl_dyn_reset(&ctx->scratch);
    result = Curl_dyn_addn(&ctx->scratch, STRCONST("HTTP/3 "));
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dynhds_count`

```

  nheader = Curl_dynhds_count(&h2_headers);
  nva = malloc(sizeof(nghttp3_nv) * nheader);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dynhds_free`

```
  free(nva);
  Curl_dynhds_free(&h2_headers);
  return nwritten;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dynhds_getn`

```
  for(i = 0; i < nheader; ++i) {
    struct dynhds_entry *e = Curl_dynhds_getn(&h2_headers, i);
    nva[i].name = (unsigned char *)e->name;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_dynhds_init`

```

  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_easy`

```
static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
                             ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_expire`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_h1_req_parse_free`

```
  Curl_bufq_free(&stream->sendbuf);
  Curl_h1_req_parse_free(&stream->h1);
  free(stream);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_h1_req_parse_init`

```
  stream->sendbuf_len_in_flight = 0;
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_h1_req_parse_read`

```

  nwritten = Curl_h1_req_parse_read(&stream->h1, buf, len, NULL, 0, err);
  if(nwritten < 0)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_hash`

```
  struct dynbuf scratch;             /* temp buffer for header construction */
  struct Curl_hash streams;          /* hash `data->id` to `h3_stream_c...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_hash_clean`

```
  Curl_dyn_free(&ctx->scratch);
  Curl_hash_clean(&ctx->streams);
  Curl_hash_destroy(&ctx->streams);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_hash_destroy`

```
  Curl_hash_clean(&ctx->streams);
  Curl_hash_destroy(&ctx->streams);
  Curl_ssl_peer_cleanup(&ctx->peer);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_hash_offt_get`

```
#define H3_STREAM_CTX(ctx,data)   ((struct h3_stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
#define H3_ST...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_hash_offt_init`

```
  Curl_dyn_init(&ctx->scratch, CURL_MAX_HTTP_HEADER);
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_hash_free);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_hash_offt_remove`

```
    cf_ngtcp2_stream_close(cf, data, stream);
    Curl_hash_offt_remove(&ctx->streams, data->id);
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_hash_offt_set`

```

  if(!Curl_hash_offt_set(&ctx->streams, data->id, stream)) {
    h3_stream_ctx_free(stream);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_http_decode_status`

```

    result = Curl_http_decode_status(&stream->status_code,
                                     (const char *)h3val.base, h3val.len);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_http_req_to_h2`

```

  *err = Curl_http_req_to_h2(&h2_headers, stream->h1.req, data);
  if(*err) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_multi_max_concurrent_streams`

```
    else  /* transport params not arrived yet? take our default. */
      *pres1 = (int)Curl_multi_max_concurrent_streams(data->multi);
    CURL_TRC_C...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_ngtcp2_ver`

```
 */
void Curl_ngtcp2_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_now`

```
  *done = FALSE;
  now = Curl_now();
  pktx_init(&pktx, cf, data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_ossl_add_session`

```
  if(cf && data && ctx) {
    Curl_ossl_add_session(cf, data, &ctx->peer, ssl_sessionid);
    return 1;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_pollset_check`

```

  Curl_pollset_check(data, ps, ctx->q.sockfd, &want_recv, &want_send);
  if(!want_send && !Curl_bufq_is_empty(&ctx->q.sendbuf))
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_pollset_set`

```

    Curl_pollset_set(data, ps, ctx->q.sockfd, want_recv, want_send);
    CF_DATA_RESTORE(cf, save);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_qlogdir`

```

  (void)Curl_qlogdir(data, ctx->scid.data, NGTCP2_MAX_CIDLEN, &qfd);
  ctx->qlogfd = qfd; /* -1 if failure above */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_rand`

```

  result = Curl_rand(NULL, dest, destlen);
  if(result) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_safefree`

```
      Curl_conn_cf_discard_sub(cf, udp_cf, data, TRUE);
    Curl_safefree(cf);
    Curl_safefree(ctx);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_sockaddr_ex`

```
  CURLcode result;
  const struct Curl_sockaddr_ex *sockaddr = NULL;
  int qfd;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_ssl_peer_cleanup`

```
  Curl_hash_destroy(&ctx->streams);
  Curl_ssl_peer_cleanup(&ctx->peer);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_ssl_peer_init`

```

  result = Curl_ssl_peer_init(&ctx->peer, cf, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_timediff`

```

  if(ctx->reconnect_at.tv_sec && Curl_timediff(now, ctx->reconnect_at) < 0) {
    /* Not time yet to attempt the next connect */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_trc_is_verbose`

```

  if(Curl_trc_is_verbose(data)) {
    infof(data, "[HTTP/3] [%" CURL_PRId64 "] OPENED stream for %s",
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_vquic_tls_before_recv`

```

  result = Curl_vquic_tls_before_recv(&ctx->tls, cf, data);
  if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_vquic_tls_cleanup`

```
  }
  Curl_vquic_tls_cleanup(&ctx->tls);
  vquic_ctx_free(&ctx->q);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_vquic_tls_init`

```
#define H3_ALPN "\x2h3\x5h3-29"
  result = Curl_vquic_tls_init(&ctx->tls, cf, data, &ctx->peer,
                               H3_ALPN, sizeof(H3_ALPN...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_vquic_tls_verify_peer`

```

  return Curl_vquic_tls_verify_peer(&ctx->tls, cf, data, &ctx->peer);
}
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_xfer_write_resp`

```
  if(!stream->xfer_result) {
    stream->xfer_result = Curl_xfer_write_resp_hd(data, buf, blen, eos);
    if(stream->xfer_result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Curl_xfer_write_resp_hd`

```
  if(!stream->xfer_result) {
    stream->xfer_result = Curl_xfer_write_resp_hd(data, buf, blen, eos);
    if(stream->xfer_result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `c_exhaust`

```
    struct cf_call_data save;
    bool c_exhaust, s_exhaust;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cache`

```
/* The "new session" callback must return zero if the session can be removed
 * or non-zero if the session has been put into the session cache.
 */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `call`

```
  ngtcp2_crypto_conn_ref conn_ref;
  struct cf_call_data call_data;
  nghttp3_conn *h3conn;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `call_data`

```
  ngtcp2_crypto_conn_ref conn_ref;
  struct cf_call_data call_data;
  nghttp3_conn *h3conn;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `callback`

```

static void qlog_callback(void *user_data, uint32_t flags,
                          const void *data, size_t datalen)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `called`

```

  /* we might be called by nghttp3 after we already cleaned up */
  if(!stream)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `calloc`

```

  stream = calloc(1, sizeof(*stream));
  if(!stream)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `can`

```
  uint64_t used_bidi_streams;        /* bidi streams we have opened */
  uint64_t max_bidi_streams;         /* max bidi streams we can open */
  int q...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cancel`

```
    if(result)
      CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cancel stream -> %d",
                  stream->id, result);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cannot`

```
    if(ctx->shutdown_started) {
      CURL_TRC_CF(data, cf, "cannot open stream on closed connection");
      *err = CURLE_SEND_ERROR;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `capacity`

```
      /* Reached MAX_PKT_BURST *or*
       * the capacity of our buffer *or*
       * last add was shorter than the previous ones, flush */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `case`

```
#include "multiif.h"
#include "strcase.h"
#include "cfilters.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_acked_stream_data_offset`

```
static int
cb_acked_stream_data_offset(ngtcp2_conn *tconn, int64_t stream_id,
                            uint64_t offset, uint64_t datalen, void *use...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_extend_max_local_streams_bidi`

```

static int cb_extend_max_local_streams_bidi(ngtcp2_conn *tconn,
                                            uint64_t max_streams,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_extend_max_stream_data`

```

static int cb_extend_max_stream_data(ngtcp2_conn *tconn, int64_t sid,
                                     uint64_t max_data, void *user_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_get_new_connection_id`

```

static int cb_get_new_connection_id(ngtcp2_conn *tconn, ngtcp2_cid *cid,
                                    uint8_t *token, size_t cidlen,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_acked_req_body`

```

static int cb_h3_acked_req_body(nghttp3_conn *conn, int64_t stream_id,
                                   uint64_t datalen, void *user_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_deferred_consume`

```

static int cb_h3_deferred_consume(nghttp3_conn *conn, int64_t stream3_id,
                                  size_t consumed, void *user_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_end_headers`

```

static int cb_h3_end_headers(nghttp3_conn *conn, int64_t sid,
                             int fin, void *user_data, void *stream_user_data)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_read_req_body`

```
static nghttp3_ssize
cb_h3_read_req_body(nghttp3_conn *conn, int64_t stream_id,
                    nghttp3_vec *vec, size_t veccnt,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_recv_data`

```

static int cb_h3_recv_data(nghttp3_conn *conn, int64_t stream3_id,
                           const uint8_t *buf, size_t blen,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_recv_header`

```

static int cb_h3_recv_header(nghttp3_conn *conn, int64_t sid,
                             int32_t token, nghttp3_rcbuf *name,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_reset_stream`

```

static int cb_h3_reset_stream(nghttp3_conn *conn, int64_t sid,
                              uint64_t app_error_code, void *user_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_stop_sending`

```

static int cb_h3_stop_sending(nghttp3_conn *conn, int64_t stream_id,
                              uint64_t app_error_code, void *user_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_h3_stream_close`

```

static int cb_h3_stream_close(nghttp3_conn *conn, int64_t sid,
                              uint64_t app_error_code, void *user_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_handshake_completed`

```

static int cb_handshake_completed(ngtcp2_conn *tconn, void *user_data)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_rand`

```

static void cb_rand(uint8_t *dest, size_t destlen,
                    const ngtcp2_rand_ctx *rand_ctx)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_recv_rx_key`

```

static int cb_recv_rx_key(ngtcp2_conn *tconn, ngtcp2_encryption_level level,
                          void *user_data)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_recv_stream_data`

```

static int cb_recv_stream_data(ngtcp2_conn *tconn, uint32_t flags,
                               int64_t sid, uint64_t offset,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_stream_close`

```

static int cb_stream_close(ngtcp2_conn *tconn, uint32_t flags,
                           int64_t sid, uint64_t app_error_code,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_stream_reset`

```

static int cb_stream_reset(ngtcp2_conn *tconn, int64_t sid,
                           uint64_t final_size, uint64_t app_error_code,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cb_stream_stop_sending`

```

static int cb_stream_stop_sending(ngtcp2_conn *tconn, int64_t stream_id,
                                  uint64_t app_error_code, void *user_data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `certificate`

```
    if(rv == NGTCP2_ERR_CRYPTO)
      /* this is a "TLS problem", but a failed certificate verification
         is a common reason for this */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_call_data`

```
  ngtcp2_crypto_conn_ref conn_ref;
  struct cf_call_data call_data;
  nghttp3_conn *h3conn;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_connect_start`

```
 */
static CURLcode cf_connect_start(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2`

```

struct cf_ngtcp2_ctx {
  struct cf_quic_ctx q;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_adjust_pollset`

```

static void cf_ngtcp2_adjust_pollset(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_close`

```

static void cf_ngtcp2_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_conn_close`

```

static void cf_ngtcp2_conn_close(struct Curl_cfilter *cf,
                                 struct Curl_easy *data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_conn_is_alive`

```

static bool cf_ngtcp2_conn_is_alive(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_connect`

```

static CURLcode cf_ngtcp2_connect(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_ctx`

```

struct cf_ngtcp2_ctx {
  struct cf_quic_ctx q;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_ctx_clear`

```

static void cf_ngtcp2_ctx_clear(struct cf_ngtcp2_ctx *ctx)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_data_event`

```

static CURLcode cf_ngtcp2_data_event(struct Curl_cfilter *cf,
                                     struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_data_pending`

```
 */
static bool cf_ngtcp2_data_pending(struct Curl_cfilter *cf,
                                   const struct Curl_easy *data)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_destroy`

```

static void cf_ngtcp2_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_err_is_fatal`

```

static bool cf_ngtcp2_err_is_fatal(int code)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_err_set`

```

static void cf_ngtcp2_err_set(struct Curl_cfilter *cf,
                              struct Curl_easy *data, int code)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_h3_err_is_fatal`

```

static bool cf_ngtcp2_h3_err_is_fatal(int code)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_h3_err_set`

```

static void cf_ngtcp2_h3_err_set(struct Curl_cfilter *cf,
                                 struct Curl_easy *data, int code)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_query`

```

static CURLcode cf_ngtcp2_query(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_recv`

```
/* incoming data frames on the h3 stream */
static ssize_t cf_ngtcp2_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                           ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_send`

```

static ssize_t cf_ngtcp2_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                              const void *buf, size_t len, CURLcode *e...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_shutdown`

```

static CURLcode cf_ngtcp2_shutdown(struct Curl_cfilter *cf,
                                   struct Curl_easy *data, bool *done)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_ngtcp2_stream_close`

```

static void cf_ngtcp2_stream_close(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_progress_egress`

```
                                    struct pkt_io_ctx *pktx);
static CURLcode cf_progress_egress(struct Curl_cfilter *cf,
                            ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_progress_ingress`

```
struct pkt_io_ctx;
static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_quic_ctx`

```
struct cf_ngtcp2_ctx {
  struct cf_quic_ctx q;
  struct ssl_peer peer;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_recv`

```
  }
  CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cf_recv(blen=%zu) -> %zd, %d",
              stream? stream->id : -1, blen, nread, *err);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cf_send`

```
    sent = Curl_bufq_write(&stream->sendbuf, buf, len, err);
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cf_send, add to "
                "sendbuf(...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cfilter`

```
#include "strcase.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cfilters`

```
#include "strcase.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cft`

```
  return cf->next?
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `changed`

```
        return result;
      /* ask again, things might have changed */
      expiry = ngtcp2_conn_get_expiry(ctx->qconn);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `char`

```
 */
void Curl_ngtcp2_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `check_and_set_expiry`

```
 */
static CURLcode check_and_set_expiry(struct Curl_cfilter *cf,
                                     struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `chunk`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `chunk_size`

```
  max_pktcnt = CURLMIN(MAX_PKT_BURST,
                       ctx->q.sendbuf.chunk_size / max_payload_size);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `chunks`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cid`

```
  ngtcp2_conn *qconn;
  ngtcp2_cid dcid;
  ngtcp2_cid scid;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cidlen`

```
static int cb_get_new_connection_id(ngtcp2_conn *tconn, ngtcp2_cid *cid,
                                    uint8_t *token, size_t cidlen,
          ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cleaned`

```

  /* we might be called by nghttp3 after we already cleaned up */
  if(!stream)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cleanly`

```
    failf(data,
          "HTTP/3 stream %" CURL_PRId64 " was closed cleanly, but before "
          "getting all response header fields, treated as e...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `close`

```
  bool resp_hds_complete; /* we have a complete, final response */
  bool closed; /* TRUE on stream close */
  bool reset;  /* TRUE on stream reset */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `closed`

```
  bool resp_hds_complete; /* we have a complete, final response */
  bool closed; /* TRUE on stream close */
  bool reset;  /* TRUE on stream reset */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `closing`

```
      CURL_TRC_CF(data, cf, "h3sid[%" CURL_PRId64 "] failed to send, "
                  "connection is closing", stream->id);
      break;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `clue`

```
  size_t pktcnt = 0;
  size_t gsolen = 0;  /* this disables gso until we have a clue */
  CURLcode curlcode;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `code`

```
struct pkt_io_ctx;
static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `common`

```
      /* this is a "TLS problem", but a failed certificate verification
         is a common reason for this */
      return CURLE_PEER_FAILED_VERIFIC...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `complete`

```
  CURLcode xfer_result; /* result from xfer_resp_write(_hd) */
  bool resp_hds_complete; /* we have a complete, final response */
  bool closed; /* TR...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `completely`

```
      }
      /* pktbuf has been completely sent */
      pktcnt = 0;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `congestion`

```

/* ngtcp2 default congestion controller does not perform pacing. Limit
   the maximum packet burst to MAX_PKT_BURST packets. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `conn`

```
#include "cf-socket.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `conn_ref`

```
  ngtcp2_ccerr last_error;
  ngtcp2_crypto_conn_ref conn_ref;
  struct cf_call_data call_data;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `connect`

```
#include "cf-socket.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `connectdata`

```
                               struct Curl_easy *data,
                               struct connectdata *conn,
                               const s...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `connected`

```
  struct curl_tls_ctx tls;
  ngtcp2_path connected_path;
  ngtcp2_conn *qconn;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `connected_path`

```
  struct curl_tls_ctx tls;
  ngtcp2_path connected_path;
  ngtcp2_conn *qconn;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `connection`

```
  size_t max_stream_window;          /* max flow window for one stream */
  uint64_t max_idle_ms;              /* max idle time for QUIC connection */...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `connection_id`

```

static int cb_get_new_connection_id(ngtcp2_conn *tconn, ngtcp2_cid *cid,
                                    uint8_t *token, size_t cidlen,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `connkeep`

```
      *done = TRUE;
      connkeep(cf->conn, "HTTP/3 default");
    }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `consists`

```

  /* number of bytes inside buflen which consists of framing overhead
   * including QPACK HEADERS. In other words, it does not consume payload of
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `const`

```
{
  const ngtcp2_info *ng2 = ngtcp2_version(0);
  const nghttp3_info *ht3 = nghttp3_version(0);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `construction`

```
  struct bufc_pool stream_bufcp;     /* chunk pool for streams */
  struct dynbuf scratch;             /* temp buffer for header construction */
  str...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `consume`

```
  curl_int64_t stream_id = (curl_int64_t)sid;
  nghttp3_ssize nconsumed;
  int fin = (flags & NGTCP2_STREAM_DATA_FLAG_FIN) ? 1 : 0;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `consumed`

```
  curl_int64_t stream_id = (curl_int64_t)sid;
  nghttp3_ssize nconsumed;
  int fin = (flags & NGTCP2_STREAM_DATA_FLAG_FIN) ? 1 : 0;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `consumption`

```
 * The benefit of the pool is that stream buffer to not keep
 * spares. Memory consumption goes down when streams run empty,
 * have a large upload do...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `context`

```
  if(result) {
    /* cb_rand is only used for non-cryptographic context. If Curl_rand
       failed, just fill 0 and call it *random*. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `continually`

```
    CF_DATA_SAVE(save, cf, data);
    /* Set after transport params arrived and continually updated
     * by callback. QUIC counts the number over th...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `continue`

```
      if(sdata->conn != data->conn)
        continue;
      stream = H3_STREAM_CTX(ctx, sdata);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `control`

```
/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
 * when we take things...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `controller`

```

/* ngtcp2 default congestion controller does not perform pacing. Limit
   the maximum packet burst to MAX_PKT_BURST packets. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `count`

```
  ngtcp2_tstamp ts;
  size_t pkt_count;
  ngtcp2_path_storage ps;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `counts`

```
    /* Set after transport params arrived and continually updated
     * by callback. QUIC counts the number over the lifetime of the
     * connectio...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `creating`

```
   * "new session" callback. Use the "external storage" mode to prevent
   * OpenSSL from creating an internal session cache.
   */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cref`

```
  struct Curl_easy *data;
  ngtcp2_crypto_conn_ref *cref;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `cryptographic`

```
  if(result) {
    /* cb_rand is only used for non-cryptographic context. If Curl_rand
       failed, just fill 0 and call it *random*. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `ctrl_stream_id`

```
  int rc;
  int64_t ctrl_stream_id, qpack_enc_stream_id, qpack_dec_stream_id;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `ctx`

```

struct cf_ngtcp2_ctx {
  struct cf_quic_ctx q;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_easy_strerror`

```
    infof(data, "QUIC connect to %s port %u failed: %s",
          ip.remote_ip, ip.remote_port, curl_easy_strerror(result));
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_int64_t`

```
struct h3_stream_ctx {
  curl_int64_t id; /* HTTP/3 protocol identifier */
  struct bufq sendbuf;   /* h3 request body */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_ngtcp2`

```
#include "vtls/vtls.h"
#include "curl_ngtcp2.h"

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_off_t`

```
  curl_uint64_t error3; /* HTTP/3 stream error code */
  curl_off_t upload_left; /* number of request bytes left to upload */
  int status_code; /* HT...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_tls_ctx`

```
  struct ssl_peer peer;
  struct curl_tls_ctx tls;
  ngtcp2_path connected_path;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curl_uint64_t`

```
  size_t sendbuf_len_in_flight; /* sendbuf amount "in flight" */
  curl_uint64_t error3; /* HTTP/3 stream error code */
  curl_off_t upload_left; /* n...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curlcode`

```
  size_t gsolen = 0;  /* this disables gso until we have a clue */
  CURLcode curlcode;
  struct pkt_io_ctx local_pktx;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `curltime`

```
  nghttp3_settings h3settings;
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* tim...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `current`

```
  nghttp3_settings h3settings;
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* tim...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## D

### `DATA`

```
#define QUIC_MAX_STREAMS (256*1024)
#define QUIC_MAX_DATA (1*1024*1024)
#define QUIC_HANDSHAKE_TIMEOUT (10*NGTCP2_SECONDS)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `DEBUGASSERT`

```
{
  DEBUGASSERT(stream);
  h3_stream_ctx_free((struct h3_stream_ctx *)stream);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `DEBUG_NGTCP2`

```

#ifdef DEBUG_NGTCP2
static void quic_printf(void *user_data, const char *fmt, ...)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `DRAINING`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `DYN_HTTP_REQUEST`

```

  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Discovery`

```
   * the subsequent packets can use a larger one.
   * This is called PMTUD (Path Maximum Transmission Unit Discovery).
   * Since a PMTUD might be re...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `data`

```

#include "urldata.h"
#include "hash.h"
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `data_pending`

```
/*
 * Called from transfer.c:data_pending to know if we should keep looping
 * to receive more data from the connection.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `datalen`

```
static int cb_h3_acked_req_body(nghttp3_conn *conn, int64_t stream_id,
                                   uint64_t datalen, void *user_data,
         ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `dcid`

```
  ngtcp2_conn *qconn;
  ngtcp2_cid dcid;
  ngtcp2_cid scid;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `dcid_status`

```
  cb_extend_max_stream_data,
  NULL, /* dcid_status */
  NULL, /* handshake_confirmed */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `dead`

```
   * the transport parameters. Look at the minimum of both and if
   * we exceed this, regard the connection as dead. The other side
   * may have com...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `decided`

```
    if(stream->resp_hds_complete) {
      /* Server decided to close the stream after having sent us a final
       * response. This is valid if it is...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `default`

```

/* ngtcp2 default congestion controller does not perform pacing. Limit
   the maximum packet burst to MAX_PKT_BURST packets. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `define`

```

#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
#include <ngtcp2/ngtcp2.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `defined`

```

#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
#include <ngtcp2/ngtcp2.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `delta`

```
  /* The server acknowledged `datalen` of bytes from our request body.
   * This is a delta. We have kept this data in `sendbuf` for
   * re-transmiss...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `dest`

```

static void cb_rand(uint8_t *dest, size_t destlen,
                    const ngtcp2_rand_ctx *rand_ctx)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `destlen`

```

static void cb_rand(uint8_t *dest, size_t destlen,
                    const ngtcp2_rand_ctx *rand_ctx)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `destroy`

```
  Curl_hash_clean(&ctx->streams);
  Curl_hash_destroy(&ctx->streams);
  Curl_ssl_peer_cleanup(&ctx->peer);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `detect`

```
   * a minimum payload length that is "guaranteed" to work.
   * To detect if this minimum payload can be increased, ngtcp2 sends
   * now and then a ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `different`

```

  /* ngtcp2 may want to put several frames from different streams into
   * this packet. `NGTCP2_WRITE_STREAM_FLAG_MORE` tells it to do so.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `disables`

```
  size_t pktcnt = 0;
  size_t gsolen = 0;  /* this disables gso until we have a clue */
  CURLcode curlcode;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `discard`

```
       * body. This happens on 30x or 40x responses.
       * We silently discard the data sent, since this is not a transport
       * error situatio...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `discarding`

```
       * error situation. */
      CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] discarding data"
                  "on closed stream with response", stre...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `dms`

```
    ctx->handshake_at = now;
    CURL_TRC_CF(data, cf, "handshake complete after %dms",
               (int)Curl_timediff(now, ctx->started_at));
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## E

### `EOF`

```
  if(stream->upload_left == 0) {
    *pflags = NGHTTP3_DATA_FLAG_EOF;
    stream->send_closed = TRUE;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `EXPIRE_QUIC`

```
      Curl_expire(data, (timediff_t)(timeout / NGTCP2_MILLISECONDS),
                  EXPIRE_QUIC);
    }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `EXPIRE_RUN_NOW`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Enable`

```
#endif /* !OPENSSL_IS_BORINGSSL && !OPENSSL_IS_AWSLC */
  /* Enable the session cache because it is a prerequisite for the
   * "new session" callback...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## F

### `FALSE`

```
                stream_id);
    stream->quic_flow_blocked = FALSE;
    h3_drain_stream(cf, s_data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Flush`

```
       * just added were PMTUD and the last one is smaller.
       * Flush the buffer before the last add. */
      curlcode = vquic_send_tail_split(c...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## H

### `H1_PARSE_DEFAULT_MAX_LINE_LEN`

```
  stream->sendbuf_len_in_flight = 0;
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_ALPN`

```

#define H3_ALPN "\x2h3\x5h3-29"
  result = Curl_vquic_tls_init(&ctx->tls, cf, data, &ctx->peer,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_STREAM_CHUNK_SIZE`

```
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
/* The pool keeps spares around and half of a full stream window...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_STREAM_CTX`

```

#define H3_STREAM_CTX(ctx,data)   ((struct h3_stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_STREAM_CTX_ID`

```
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
#define H3_STREAM_CTX_ID(ctx,id)  ((struct h3_stream_ctx *)(\
            C...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_STREAM_POOL_SPARES`

```
 * have a large upload done, etc. */
#define H3_STREAM_POOL_SPARES \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_STREAM_RECV_CHUNKS`

```
 * chunk size and window size */
#define H3_STREAM_RECV_CHUNKS \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_STREAM_SEND_CHUNKS`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
#define H3_STREAM_SEND_CHUNKS \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `H3_STREAM_WINDOW_SIZE`

```
 * Chunk size is large enough to take a full DATA frame */
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `HEADERS`

```
  /* number of bytes inside buflen which consists of framing overhead
   * including QPACK HEADERS. In other words, it does not consume payload of
   ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `HTTP`

```

#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
#include <ngtcp2/ngtcp2.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `HTTP1`

```
  else {
    /* store as an HTTP1-style header */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] header: %.*s: %.*s",
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `HTTPREQ_POST`

```
  switch(data->state.httpreq) {
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `HTTPREQ_POST_FORM`

```
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `HTTPREQ_POST_MIME`

```
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `HTTPREQ_PUT`

```
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
    /* known request body size or -1 */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `How`

```

/* How to access `call_data` from a cf_ngtcp2 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## I

### `INT_MAX`

```
      max_streams += avail_bidi_streams;
      *pres1 = (max_streams > INT_MAX)? INT_MAX : (int)max_streams;
    }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Index`

```

/* Index where :authority header field will appear in request header
   field list. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Indicate`

```
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
     * state. The CONNECT may work in the near future again. Indicate
    ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Limit`

```

/* ngtcp2 default congestion controller does not perform pacing. Limit
   the maximum packet burst to MAX_PKT_BURST packets. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Look`

```
  /* Both sides of the QUIC connection announce they max idle times in
   * the transport parameters. Look at the minimum of both and if
   * we excee...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## M

### `MAX_CONCURRENT`

```
  switch(query) {
  case CF_QUERY_MAX_CONCURRENT: {
    DEBUGASSERT(pres1);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `MAX_PKT_BURST`

```
/* ngtcp2 default congestion controller does not perform pacing. Limit
   the maximum packet burst to MAX_PKT_BURST packets. */
#define MAX_PKT_BURST ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Maximum`

```
   * the subsequent packets can use a larger one.
   * This is called PMTUD (Path Maximum Transmission Unit Discovery).
   * Since a PMTUD might be re...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Memory`

```
 * The benefit of the pool is that stream buffer to not keep
 * spares. Memory consumption goes down when streams run empty,
 * have a large upload do...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Might`

```
/*
 * Might be called twice for happy eyeballs.
 */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `More`

```
/* The pool keeps spares around and half of a full stream windows
 * seems good. More does not seem to improve performance.
 * The benefit of the pool...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## N

### `NGHTTP3_DATA_FLAG_EOF`

```
  if(stream->upload_left == 0) {
    *pflags = NGHTTP3_DATA_FLAG_EOF;
    stream->send_closed = TRUE;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_ERR_CALLBACK_FAILURE`

```
  if(!stream)
    return NGHTTP3_ERR_CALLBACK_FAILURE;

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_ERR_CONN_CLOSING`

```
    switch(rc) {
    case NGHTTP3_ERR_CONN_CLOSING:
      CURL_TRC_CF(data, cf, "h3sid[%" CURL_PRId64 "] failed to send, "
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_ERR_FATAL`

```
{
  return (NGHTTP3_ERR_FATAL >= code) ||
         (NGHTTP3_ERR_H3_CLOSED_CRITICAL_STREAM == code);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_ERR_H3_CLOSED_CRITICAL_STREAM`

```
  return (NGHTTP3_ERR_FATAL >= code) ||
         (NGHTTP3_ERR_H3_CLOSED_CRITICAL_STREAM == code);
}
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_ERR_STREAM_NOT_FOUND`

```
  rv = nghttp3_conn_add_ack_offset(ctx->h3conn, stream_id, datalen);
  if(rv && rv != NGHTTP3_ERR_STREAM_NOT_FOUND) {
    return NGTCP2_ERR_CALLBACK_F...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_ERR_WOULDBLOCK`

```
                stream->id);
    return NGHTTP3_ERR_WOULDBLOCK;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_H3_NO_ERROR`

```
  if(!(flags & NGTCP2_STREAM_CLOSE_FLAG_APP_ERROR_CODE_SET)) {
    app_error_code = NGHTTP3_H3_NO_ERROR;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_H3_REQUEST_CANCELLED`

```
    (void)ngtcp2_conn_shutdown_stream(ctx->qconn, 0, stream->id,
                                      NGHTTP3_H3_REQUEST_CANCELLED);
    result = cf_...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_NV_FLAG_NONE`

```
    nva[i].valuelen = e->valuelen;
    nva[i].flags = NGHTTP3_NV_FLAG_NONE;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGHTTP3_QPACK_TOKEN__STATUS`

```

  if(token == NGHTTP3_QPACK_TOKEN__STATUS) {

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ENCRYPTION_LEVEL_1RTT`

```

  if(level != NGTCP2_ENCRYPTION_LEVEL_1RTT) {
    return 0;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_CALLBACK_FAILURE`

```
    }
    return NGTCP2_ERR_CALLBACK_FAILURE;
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_CRYPTO`

```
  if(!ctx->last_error.error_code) {
    if(NGTCP2_ERR_CRYPTO == code) {
      ngtcp2_ccerr_set_tls_alert(&ctx->last_error,
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_DROP_CONN`

```
  return (NGTCP2_ERR_FATAL >= code) ||
         (NGTCP2_ERR_DROP_CONN == code) ||
         (NGTCP2_ERR_IDLE_CLOSE == code);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_FATAL`

```
{
  return (NGTCP2_ERR_FATAL >= code) ||
         (NGTCP2_ERR_DROP_CONN == code) ||
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_IDLE_CLOSE`

```
         (NGTCP2_ERR_DROP_CONN == code) ||
         (NGTCP2_ERR_IDLE_CLOSE == code);
}
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_STREAM_DATA_BLOCKED`

```
      switch(n) {
      case NGTCP2_ERR_STREAM_DATA_BLOCKED: {
        struct h3_stream_ctx *stream = H3_STREAM_CTX(ctx, x->data);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_STREAM_NOT_FOUND`

```
                                        app_error_code);
  if(rv && rv != NGTCP2_ERR_STREAM_NOT_FOUND) {
    return NGTCP2_ERR_CALLBACK_FAILURE;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_STREAM_SHUT_WR`

```
      }
      case NGTCP2_ERR_STREAM_SHUT_WR:
        DEBUGASSERT(ndatalen == -1);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_ERR_WRITE_MORE`

```
   * this packet. `NGTCP2_WRITE_STREAM_FLAG_MORE` tells it to do so.
   * When `NGTCP2_ERR_WRITE_MORE` is returned, we *need* to make
   * another ite...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_MAX_CIDLEN`

```

  ctx->dcid.datalen = NGTCP2_MAX_CIDLEN;
  result = Curl_rand(data, ctx->dcid.data, NGTCP2_MAX_CIDLEN);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_MAX_UDP_PAYLOAD_SIZE`

```
  if(!ctx->shutdown_started) {
    char buffer[NGTCP2_MAX_UDP_PAYLOAD_SIZE];
    ngtcp2_ssize nwritten;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_MICROSECONDS`

```
  pktx->ts = (ngtcp2_tstamp)ctx->q.last_op.tv_sec * NGTCP2_SECONDS +
             (ngtcp2_tstamp)ctx->q.last_op.tv_usec * NGTCP2_MICROSECONDS;
}
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_MILLISECONDS`

```
  t->initial_max_streams_uni = QUIC_MAX_STREAMS;
  t->max_idle_timeout = (ctx->max_idle_ms * NGTCP2_MILLISECONDS);
  if(ctx->qlogfd != -1) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_PROTO_VER_MAX`

```

  ctx->version = NGTCP2_PROTO_VER_MAX;
  ctx->max_stream_window = H3_STREAM_WINDOW_SIZE;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_PROTO_VER_V1`

```
                              &ctx->connected_path,
                              NGTCP2_PROTO_VER_V1, &ng_callbacks,
                              &c...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_SECONDS`

```
#define QUIC_MAX_DATA (1*1024*1024)
#define QUIC_HANDSHAKE_TIMEOUT (10*NGTCP2_SECONDS)

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_STATELESS_RESET_TOKENLEN`

```

  result = Curl_rand(NULL, token, NGTCP2_STATELESS_RESET_TOKENLEN);
  if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_STREAM_CLOSE_FLAG_APP_ERROR_CODE_SET`

```

  if(!(flags & NGTCP2_STREAM_CLOSE_FLAG_APP_ERROR_CODE_SET)) {
    app_error_code = NGHTTP3_H3_NO_ERROR;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_STREAM_DATA_FLAG_FIN`

```
  nghttp3_ssize nconsumed;
  int fin = (flags & NGTCP2_STREAM_DATA_FLAG_FIN) ? 1 : 0;
  struct Curl_easy *data = stream_user_data;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_WRITE_STREAM_FLAG_FIN`

```
    flags = NGTCP2_WRITE_STREAM_FLAG_MORE |
            (fin ? NGTCP2_WRITE_STREAM_FLAG_FIN : 0);
    n = ngtcp2_conn_writev_stream(ctx->qconn, &x->ps...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NGTCP2_WRITE_STREAM_FLAG_MORE`

```
  /* ngtcp2 may want to put several frames from different streams into
   * this packet. `NGTCP2_WRITE_STREAM_FLAG_MORE` tells it to do so.
   * When ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `NULL`

```
#define H3_STREAM_CTX(ctx,data)   ((struct h3_stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
#define H3_ST...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Not`

```
  else if(!nwritten) {
    /* Not EOF, and nothing to give, we signal WOULDBLOCK. */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] read req body -> AG...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Nothing`

```
        return curlcode;
      /* Nothing more to add, flush and leave */
      curlcode = vquic_send(cf, data, &ctx->q, gsolen);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## O

### `OPENED`

```
  if(Curl_trc_is_verbose(data)) {
    infof(data, "[HTTP/3] [%" CURL_PRId64 "] OPENED stream for %s",
          stream->id, data->state.url);
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `OPENSSL_IS_AWSLC`

```
#include <openssl/err.h>
#if defined(OPENSSL_IS_BORINGSSL) || defined(OPENSSL_IS_AWSLC)
#include <ngtcp2/ngtcp2_crypto_boringssl.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `OPENSSL_IS_BORINGSSL`

```
#include <openssl/err.h>
#if defined(OPENSSL_IS_BORINGSSL) || defined(OPENSSL_IS_AWSLC)
#include <ngtcp2/ngtcp2_crypto_boringssl.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `OpenSSL`

```
   * "new session" callback. Use the "external storage" mode to prevent
   * OpenSSL from creating an internal session cache.
   */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Our`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## P

### `PMTUD`

```
   * the subsequent packets can use a larger one.
   * This is called PMTUD (Path Maximum Transmission Unit Discovery).
   * Since a PMTUD might be re...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `POLL`

```
 * Connection maintenance like timeouts on packet ACKs etc. are done by us, not
 * the OS like for TCP. POLL events on the socket therefore are not
 *...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Path`

```
   * the subsequent packets can use a larger one.
   * This is called PMTUD (Path Maximum Transmission Unit Discovery).
   * Since a PMTUD might be re...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## Q

### `QPACK`

```
  /* number of bytes inside buflen which consists of framing overhead
   * including QPACK HEADERS. In other words, it does not consume payload of
   ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `QUIC`

```

#define QUIC_MAX_STREAMS (256*1024)
#define QUIC_MAX_DATA (1*1024*1024)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `QUIC_HANDSHAKE_TIMEOUT`

```
#define QUIC_MAX_DATA (1*1024*1024)
#define QUIC_HANDSHAKE_TIMEOUT (10*NGTCP2_SECONDS)

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `QUIC_MAX_DATA`

```
#define QUIC_MAX_STREAMS (256*1024)
#define QUIC_MAX_DATA (1*1024*1024)
#define QUIC_HANDSHAKE_TIMEOUT (10*NGTCP2_SECONDS)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `QUIC_MAX_STREAMS`

```

#define QUIC_MAX_STREAMS (256*1024)
#define QUIC_MAX_DATA (1*1024*1024)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## R

### `RESET`

```

  result = Curl_rand(NULL, token, NGTCP2_STATELESS_RESET_TOKENLEN);
  if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Reached`

```
    if(++pktcnt >= max_pktcnt || (size_t)nread < gsolen) {
      /* Reached MAX_PKT_BURST *or*
       * the capacity of our buffer *or*
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Read`

```
/**
 * Read a network packet to send from ngtcp2 into `buf`.
 * Return number of bytes written or -1 with *err set.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Receive`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Resume`

```

  /* Resume upload processing if we have more data to send */
  if(stream->sendbuf_len_in_flight < Curl_bufq_len(&stream->sendbuf)) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Return`

```
 * Read a network packet to send from ngtcp2 into `buf`.
 * Return number of bytes written or -1 with *err set.
 */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## S

### `SHOULD`

```
    }
    DEBUGASSERT(nvecs > 0); /* we SHOULD have been be able to peek */
  }
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL`

```

#ifdef USE_OPENSSL
#include <openssl/err.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL_CTX_sess_set_new_cb`

```
                                 SSL_SESS_CACHE_NO_INTERNAL);
  SSL_CTX_sess_set_new_cb(ctx->ossl.ssl_ctx, quic_ossl_new_session_cb);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL_CTX_set_session_cache_mode`

```
   */
  SSL_CTX_set_session_cache_mode(ctx->ossl.ssl_ctx,
                                 SSL_SESS_CACHE_CLIENT |
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL_SESSION`

```
 */
static int quic_ossl_new_session_cb(SSL *ssl, SSL_SESSION *ssl_sessionid)
{
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL_SESS_CACHE_CLIENT`

```
  SSL_CTX_set_session_cache_mode(ctx->ossl.ssl_ctx,
                                 SSL_SESS_CACHE_CLIENT |
                                 SSL_SESS...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL_SESS_CACHE_NO_INTERNAL`

```
                                 SSL_SESS_CACHE_CLIENT |
                                 SSL_SESS_CACHE_NO_INTERNAL);
  SSL_CTX_sess_set_new_cb(ctx->...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL_get_app_data`

```

  cref = (ngtcp2_crypto_conn_ref *)SSL_get_app_data(ssl);
  cf = cref? cref->user_data : NULL;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `SSL_set_quic_use_legacy_codepoint`

```
#ifdef USE_OPENSSL
  SSL_set_quic_use_legacy_codepoint(ctx->tls.ossl.ssl, 0);
#endif
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `STRCONST`

```
  /* add a CRLF only if we have received some headers */
  h3_xfer_write_resp_hd(cf, data, stream, STRCONST("\r\n"), stream->closed);

```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Send`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Sent`

```
  if(Curl_bufq_is_empty(&ctx->q.sendbuf)) {
    /* Sent everything off. ngtcp2 seems to have no support for graceful
     * shutdowns. So, we are done...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Server`

```
    if(stream->resp_hds_complete) {
      /* Server decided to close the stream after having sent us a final
       * response. This is valid if it is...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Set`

```
    CF_DATA_SAVE(save, cf, data);
    /* Set after transport params arrived and continually updated
     * by callback. QUIC counts the number over th...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Since`

```
   * This is called PMTUD (Path Maximum Transmission Unit Discovery).
   * Since a PMTUD might be rejected right on send, we do not want it
   * be fo...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Store`

```
/*
 * Store ngtcp2 version info in this buffer.
 */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## T

### `TCP`

```

#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
#include <ngtcp2/ngtcp2.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `TLS`

```
#include "vtls/openssl.h"
#elif defined(USE_GNUTLS)
#include <ngtcp2/ngtcp2_crypto_gnutls.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `TODO`

```

  (void)ctx;  /* TODO: need an easy handle to infof() message */
  va_list ap;
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `TRNSPRT_QUIC`

```

  result = Curl_ssl_peer_init(&ctx->peer, cf, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `TRUE`

```
  bool resp_hds_complete; /* we have a complete, final response */
  bool closed; /* TRUE on stream close */
  bool reset;  /* TRUE on stream reset */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Transmission`

```
   * the subsequent packets can use a larger one.
   * This is called PMTUD (Path Maximum Transmission Unit Discovery).
   * Since a PMTUD might be re...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## U

### `UDP`

```

  /* In UDP, there is a maximum theoretical packet paload length and
   * a minimum payload length that is "guaranteed" to work.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `UINT64_MAX`

```
  expiry = ngtcp2_conn_get_expiry(ctx->qconn);
  if(expiry != UINT64_MAX) {
    if(expiry <= pktx->ts) {
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `USE_GNUTLS`

```
#include "vtls/openssl.h"
#elif defined(USE_GNUTLS)
#include <ngtcp2/ngtcp2_crypto_gnutls.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `USE_NGHTTP3`

```

#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
#include <ngtcp2/ngtcp2.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `USE_NGTCP2`

```

#if defined(USE_NGTCP2) && defined(USE_NGHTTP3)
#include <ngtcp2/ngtcp2.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `USE_OPENSSL`

```

#ifdef USE_OPENSSL
#include <openssl/err.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `USE_WOLFSSL`

```
#include "vtls/gtls.h"
#elif defined(USE_WOLFSSL)
#include <ngtcp2/ngtcp2_crypto_wolfssl.h>
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Unit`

```
   * the subsequent packets can use a larger one.
   * This is called PMTUD (Path Maximum Transmission Unit Discovery).
   * Since a PMTUD might be re...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `Use`

```
  /* Enable the session cache because it is a prerequisite for the
   * "new session" callback. Use the "external storage" mode to prevent
   * OpenSS...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `WOULDBLOCK`

```
  else if(!nwritten) {
    /* Not EOF, and nothing to give, we signal WOULDBLOCK. */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] read req body -> AG...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)

### `When`

```

  /* When we stopped sending and everything in `sendbuf` is "in flight",
   * we are at the end of the request body. */
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


## _

### `_hd`

```
  int status_code; /* HTTP status code */
  CURLcode xfer_result; /* result from xfer_resp_write(_hd) */
  bool resp_hds_complete; /* we have a comple...
```

[↑ Back to docs](curl_ngtcp2_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
