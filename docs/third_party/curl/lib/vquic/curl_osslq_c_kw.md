# Keywords Index: curl_osslq.c

**Source:** `third_party/curl/lib/vquic/curl_osslq.c`
**Total Keywords:** 500

---


## A

### `ACK`

```
/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
 * when we take things...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ACKed`

```
    return NGHTTP3_ERR_CALLBACK_FAILURE;
  /* nghttp3 keeps references to the sendbuf data until it is ACKed
   * by the server (see `cb_h3_acked_req_...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `AF_INET`

```
  switch(addr->family) {
  case AF_INET: {
    struct sockaddr_in * const sin =
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
  case AF_INET6: {
    struct sockaddr_in6 * const sin =
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `AGAIN`

```
    /* Not EOF, and nothing to give, we signal WOULDBLOCK. */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] read req body -> AGAIN",
                s...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `API`

```
      SSL_shutdown_ex(ctx->tls.ossl.ssl,
                      (SSL_SHUTDOWN_FLAG_NO_BLOCK | SSL_SHUTDOWN_FLAG_RAPID),
                      NULL, 0);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `AWS`

```

#if defined(OPENSSL_IS_BORINGSSL) || defined(OPENSSL_IS_AWSLC)
typedef uint32_t sslerr_t;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Added`

```
#ifdef SSL_VALUE_QUIC_IDLE_TIMEOUT
  /* Added in OpenSSL v3.3.x */
  if(!SSL_set_feature_request_uint(ctx->tls.ossl.ssl,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `All`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Any`

```
   * ACKed yet.
   * Any amount beyond `sendbuf_len_in_flight` we need still to pass
   * to nghttp3. Do that now, if we can. */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Anyways`

```
        /* success, `nread` is the flow for QUIC to count as "consumed",
         * not sure how that will work with OpenSSL. Anyways, without error,
...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `about`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `above`

```
  /* SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED is only available on
     OpenSSL version above v1.1.1, not LibreSSL, BoringSSL, or AWS-LC */
  else if((...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `accepted`

```
      Curl_bufq_initp(&nstream->recvbuf, &ctx->stream_bufcp, 1, BUFQ_OPT_NONE);
      CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] accepted remote uni st...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `access`

```

/* How to access `call_data` from a cf_osslq filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `acked_len`

```
    int eos, ok, rv;
    size_t total_len, acked_len = 0;
    bool blocked = FALSE, eos_written = FALSE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `acknowledged`

```
    return 0;
  /* The server acknowledged `datalen` of bytes from our request body.
   * This is a delta. We have kept this data in `sendbuf` for
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `active`

```
/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
 * when we take things...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `add`

```

static CURLcode make_bio_addr(BIO_ADDR **pbio_addr,
                              const struct Curl_sockaddr_ex *addr)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `adding`

```
    /* once connected, we only modify the socket if it is present.
     * this avoids adding it for paused transfers. */
    bool want_recv, want_send...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `addr`

```

static CURLcode make_bio_addr(BIO_ADDR **pbio_addr,
                              const struct Curl_sockaddr_ex *addr)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `address`

```
  if(!SSL_set1_initial_peer_addr(ctx->tls.ossl.ssl, baddr)) {
    failf(data, "failed to set the initial peer address");
    result = CURLE_FAILED_INI...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `after`

```

  /* we might be called by nghttp3 after we already cleaned up */
  if(!stream)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `again`

```
  /* on recv, we need a flexible buffer limit since we also write
   * headers to it that are not counted against the nghttp3 flow limits. */
  Curl_b...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `against`

```
  /* on recv, we need a flexible buffer limit since we also write
   * headers to it that are not counted against the nghttp3 flow limits. */
  Curl_b...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `alive`

```

static bool cf_osslq_conn_is_alive(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `all`

```

/* How to access `call_data` from a cf_osslq filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `alpn`

```
      cf->connected = TRUE;
      cf->conn->alpn = CURL_HTTP_VERSION_3;
      *done = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `already`

```

  /* detail is already set to the SSL error above */

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `always`

```
  if(token == NGHTTP3_QPACK_TOKEN__STATUS) {
    char line[14]; /* status line is always 13 characters long */
    size_t ncopy;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `amount`

```

/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `any`

```
    /* This happens before we have sent off a request and the connection is
       not in use by any other transfer, there should not be any data here...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `app_err`

```
static int cb_h3_stream_close(nghttp3_conn *conn, int64_t stream_id,
                              uint64_t app_error_code, void *user_data,
         ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `app_error`

```
static int cb_h3_stream_close(nghttp3_conn *conn, int64_t stream_id,
                              uint64_t app_error_code, void *user_data,
         ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `app_error_code`

```
static int cb_h3_stream_close(nghttp3_conn *conn, int64_t stream_id,
                              uint64_t app_error_code, void *user_data,
         ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `appends`

```
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
 * `dat...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `arg1`

```
                                    struct Curl_easy *data,
                                    int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `arg2`

```
                                    struct Curl_easy *data,
                                    int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `args`

```
  if(stream && stream->s.ssl) {
    SSL_STREAM_RESET_ARGS args = {0};
    args.quic_error_code = app_error_code;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `around`

```
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
/* The pool keeps spares around and half of a full stream window
 * seems good. More does not seem to impro...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `assume`

```
      CURL_TRC_CF(data, cf, "error getting negotiated idle timeout, "
                  "assume connection is dead.");
      goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `attempt`

```
  struct cf_osslq_h3conn h3;
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* time ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `avail`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `avoids`

```
    /* once connected, we only modify the socket if it is present.
     * this avoids adding it for paused transfers. */
    bool want_recv, want_send...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `away`

```
  if(!pause) {
    /* unpaused. make it run again right away */
    h3_drain_stream(cf, data);
```

[↑ Back to docs](curl_osslq_c_docs.md)


## B

### `BIO`

```

static CURLcode make_bio_addr(BIO_ADDR **pbio_addr,
                              const struct Curl_sockaddr_ex *addr)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIO_ADDR`

```

static CURLcode make_bio_addr(BIO_ADDR **pbio_addr,
                              const struct Curl_sockaddr_ex *addr)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIO_ADDR_free`

```
  if(result && ba) {
    BIO_ADDR_free(ba);
    ba = NULL;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIO_ADDR_new`

```

  ba = BIO_ADDR_new();
  if(!ba) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIO_ADDR_rawmake`

```
      (struct sockaddr_in * const)(void *)&addr->sa_addr;
    if(!BIO_ADDR_rawmake(ba, AF_INET, &sin->sin_addr,
                         sizeof(sin->s...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIO_NOCLOSE`

```
  }
  bio = BIO_new_dgram((int)ctx->q.sockfd, BIO_NOCLOSE);
#else
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIO_free`

```
  if(bio)
    BIO_free(bio);
  if(baddr)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIO_new_dgram`

```
  }
  bio = BIO_new_dgram((int)ctx->q.sockfd, BIO_NOCLOSE);
#else
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BIT`

```
  struct bufq recvbuf; /* QUIC war data recv buffer */
  BIT(recvd_eos);
  BIT(closed);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BUFQ_OPT_NONE`

```
  DEBUGASSERT(!s->ssl);
  Curl_bufq_initp(&s->recvbuf, bufcp, 1, BUFQ_OPT_NONE);
  s->ssl = SSL_new_stream(conn, flags);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  Curl_bufq_initp(&stream->recvbuf, &ctx->stream_bufcp,
                  H3_STREAM_RECV_CHUNKS, BUFQ_OPT_SOFT_LIMIT);
  stream->recv_buf_nonflow = 0;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
  cf->conn->httpversion = 30;
  cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `BoringSSL`

```
  /* SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED is only available on
     OpenSSL version above v1.1.1, not LibreSSL, BoringSSL, or AWS-LC */
  else if((...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `baddr`

```
  BIO *bio = NULL;
  BIO_ADDR *baddr = NULL;

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `base`

```
    result = Curl_http_decode_status(&stream->status_code,
                                     (const char *)h3val.base, h3val.len);
    if(result)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `been`

```
  BIT(got_first_byte);               /* if first byte was received */
  BIT(x509_store_setup);             /* if x509 store has been set up */
  BIT(p...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `before`

```
      CURL_TRC_CF(data, cf, "QUIC SSL_connect() -> WANT_RECV");
      result = Curl_vquic_tls_before_recv(&ctx->tls, cf, data);
      goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `begin_headers`

```
  cb_h3_deferred_consume,
  NULL, /* begin_headers */
  cb_h3_recv_header,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `begin_trailers`

```
  cb_h3_end_headers,
  NULL, /* begin_trailers */
  cb_h3_recv_header,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `benefit`

```
 * seems good. More does not seem to improve performance.
 * The benefit of the pool is that stream buffer to not keep
 * spares. Memory consumption g...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `best`

```
    if(!cf->shutdown && !ctx->protocol_shutdown) {
      /* last best effort, which OpenSSL calls a "rapid" shutdown. */
      SSL_shutdown_ex(ctx->tl...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `beyond`

```
   * ACKed yet.
   * Any amount beyond `sendbuf_len_in_flight` we need still to pass
   * to nghttp3. Do that now, if we can. */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bidi`

```
  if(*err) {
    failf(data, "cannot get bidi streams");
    *err = CURLE_SEND_ERROR;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bio`

```
#include <openssl/ssl.h>
#include <openssl/bio.h>
#include <openssl/err.h>
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bit`

```

  cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
  cf->conn->httpversion = 30;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bits`

```

  cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
  cf->conn->httpversion = 30;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `blen`

```
      const unsigned char *buf;
      size_t blen;

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `blocked`

```
  BIT(reset);
  BIT(send_blocked);
};
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `blocking`

```
  }
  if(!SSL_set_blocking_mode(ctx->tls.ossl.ssl, 0)) {
    failf(data, "failed to turn off blocking mode");
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `body`

```
  struct cf_osslq_stream s;
  struct bufq sendbuf;   /* h3 request body */
  struct bufq recvbuf;   /* h3 response body */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bool`

```
static CURLcode cf_osslq_shutdown(struct Curl_cfilter *cf,
                                  struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `break`

```
    result = CURLE_OK;
    break;
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `buf`

```
#include "strerror.h"
#include "dynbuf.h"
#include "http1.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bufc_pool`

```
                                     uint64_t flags,
                                     struct bufc_pool *bufcp,
                                   ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bufcp`

```
                                     uint64_t flags,
                                     struct bufc_pool *bufcp,
                                   ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `buffer`

```

/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `buffered`

```
  size_t sendbuf_len_in_flight; /* sendbuf amount "in flight" */
  size_t recv_buf_nonflow; /* buffered bytes, not counting for flow control */
  curl...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `buffers`

```
      if(ok) {
        /* As OpenSSL buffers the data, we count this as acknowledged
         * from nghttp3's point of view */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `buflen`

```
static int cb_h3_recv_data(nghttp3_conn *conn, int64_t stream3_id,
                           const uint8_t *buf, size_t buflen,
                     ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bufq`

```
  SSL *ssl;
  struct bufq recvbuf; /* QUIC war data recv buffer */
  BIT(recvd_eos);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bundle`

```
  cf->conn->httpversion = 30;
  cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `byte`

```
  struct curltime handshake_at;      /* time connect handshake finished */
  struct curltime first_byte_at;     /* when first byte was recvd */
  stru...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bytecount`

```
          stream->s.id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP3;
    goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `bytes`

```
  size_t sendbuf_len_in_flight; /* sendbuf amount "in flight" */
  size_t recv_buf_nonflow; /* buffered bytes, not counting for flow control */
  curl...
```

[↑ Back to docs](curl_osslq_c_docs.md)


## C

### `CERT`

```
  if((lib == ERR_LIB_SSL) &&
     ((reason == SSL_R_CERTIFICATE_VERIFY_FAILED) ||
      (reason == SSL_R_SSLV3_ALERT_CERTIFICATE_EXPIRED))) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_CTRL_DATA_DETACH`

```
    break;
  case CF_CTRL_DATA_DETACH:
    h3_data_done(cf, data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_CTRL_DATA_DONE`

```
    break;
  case CF_CTRL_DATA_DONE:
    h3_data_done(cf, data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_CTRL_DATA_DONE_SEND`

```
    break;
  case CF_CTRL_DATA_DONE_SEND: {
    struct h3_stream_ctx *stream = H3_STREAM_CTX(ctx, data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_CTRL_DATA_IDLE`

```
  }
  case CF_CTRL_DATA_IDLE: {
    struct h3_stream_ctx *stream = H3_STREAM_CTX(ctx, data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_CTRL_DATA_PAUSE`

```
    break;
  case CF_CTRL_DATA_PAUSE:
    result = h3_data_pause(cf, data, (arg1 != 0));
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_CTRL_DATA_SETUP`

```
  switch(event) {
  case CF_CTRL_DATA_SETUP:
    break;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_CTX_CALL_DATA`

```
/* How to access `call_data` from a cf_osslq filter */
#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_DATA_RESTORE`

```
out:
  CF_DATA_RESTORE(cf, save);
  return result;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_DATA_SAVE`

```

  CF_DATA_SAVE(save, cf, data);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_QUERY_CONNECT_REPLY_MS`

```
  }
  case CF_QUERY_CONNECT_REPLY_MS:
    if(ctx->got_first_byte) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_QUERY_MAX_CONCURRENT`

```
  switch(query) {
  case CF_QUERY_MAX_CONCURRENT: {
#ifdef SSL_VALUE_QUIC_STREAM_BIDI_LOCAL_AVAIL
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
  }
  case CF_QUERY_TIMER_APPCONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
    return CURLE_OK;
  case CF_QUERY_TIMER_CONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_TYPE_MULTIPLEX`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CF_TYPE_SSL`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CLOSED`

```
  else {
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] CLOSED", stream->s.id);
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CONNECT`

```
    return "SSL_ERROR_ZERO_RETURN";
  case SSL_ERROR_WANT_CONNECT:
    return "SSL_ERROR_WANT_CONNECT";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CONNECTION_CLOSE`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CONN_INUSE`

```
    /* we report avail + in_use */
    v += CONN_INUSE(cf->conn);
    *pres1 = (v > INT_MAX)? INT_MAX : (int)v;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CRLF`

```
    return 0;
  /* add a CRLF only if we have received some headers */
  result = write_resp_raw(cf, data, "\r\n", 2, FALSE);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_AGAIN`

```
    if(detail == SSL_ERROR_WANT_READ || detail == SSL_ERROR_WANT_WRITE) {
      *err = CURLE_AGAIN;
      return -1;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    default:
      result = cf_osslq_ssl_err(cf, data, detail, CURLE_COULDNT_CONNECT);
      goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_FAILED_INIT`

```
  BIO_ADDR *ba;
  CURLcode result = CURLE_FAILED_INIT;

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_HTTP3`

```
                s->id, vec[i].len, detail);
          result = cf_osslq_ssl_err(cf, data, detail, CURLE_HTTP3);
          goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_OK`

```
    }
    result = CURLE_OK;
    break;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ba) {
    result = CURLE_OUT_OF_MEMORY;
    goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
          stream->s.id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP3;
    goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
      (reason == SSL_R_SSLV3_ALERT_CERTIFICATE_EXPIRED))) {
    result = CURLE_PEER_FAILED_VERIFICATION;

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_QUIC_CONNECT_ERROR`

```
  if(result) {
    result = CURLE_QUIC_CONNECT_ERROR;
    goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_RECV_ERROR`

```
  if(!stream) {
    return CURLE_RECV_ERROR;
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_SEND_ERROR`

```
            nghttp3_strerror((int)n));
      result = CURLE_SEND_ERROR;
      goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_SSL_CLIENTCERT`

```
       error to client */
    result = CURLE_SSL_CLIENTCERT;
    osslq_strerror(errdetail, ebuf, sizeof(ebuf));
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```
   */
  if(CURLE_SSL_CONNECT_ERROR == result && errdetail == 0) {
    char extramsg[80]="";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
     * that as a "weird" reply. */
    result = CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_CSELECT_IN`

```
  (void)cf;
  bits = CURL_CSELECT_IN;
  if(stream && stream->upload_left && !stream->send_closed)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_CSELECT_OUT`

```
  if(stream && stream->upload_left && !stream->send_closed)
    bits |= CURL_CSELECT_OUT;
  if(data->state.select_bits != bits) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
  if(result) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
              "%d vecs%s with %zu (buffered=%zu, left=%"
              CURL_FORMAT_CURL_OFF_T ")",
              stream->s.id, (int)nvecs,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
      cf->connected = TRUE;
      cf->conn->alpn = CURL_HTTP_VERSION_3;
      *done = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_PRId64`

```
    /* rejected, we are full */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] rejecting remote stream",
                stream_id);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_PRIu64`

```
    stream->send_closed = TRUE;
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] RESET: error %" CURL_PRIu64,
                stream->s.id, stream->error...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_QUIC_MAX_IDLE_MS`

```
                                   SSL_VALUE_QUIC_IDLE_TIMEOUT,
                                   CURL_QUIC_MAX_IDLE_MS)) {
    CURL_TRC_CF(data, cf,...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_TRC_CF`

```
  if(rc == 0) {  /* ongoing */
    CURL_TRC_CF(data, cf, "shutdown ongoing");
    ctx->need_recv = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURL_WANT_RECV`

```
    for(sdata = data->multi->easyp; sdata; sdata = sdata->next) {
      if(sdata->conn == data->conn && CURL_WANT_RECV(sdata)) {
        stream = H3_S...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `CURLcode`

```

static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Called`

```
/*
 * Called from transfer.c:data_pending to know if we should keep looping
 * to receive more data from the connection.
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Check`

```

  /* 1. Check for new incoming streams */
  while(1) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Chunk`

```
 * when we take things out of the buffer.
 * Chunk size is large enough to take a full DATA frame */
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Connect`

```

  /* Connect the UDP filter first */
  if(!cf->next->connected) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Could`

```
  else {
    /* Could be a CERT problem */
    failf(data, "%s", err_descr);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_addrinfo`

```
                              struct connectdata *conn,
                              const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufcp_free`

```
  vquic_ctx_free(&ctx->q);
  Curl_bufcp_free(&ctx->stream_bufcp);
  Curl_hash_clean(&ctx->streams);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufcp_init`

```

  Curl_bufcp_init(&ctx->stream_bufcp, H3_STREAM_CHUNK_SIZE,
                  H3_STREAM_POOL_SPARES);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_free`

```
  }
  Curl_bufq_free(&s->recvbuf);
  memset(s, 0, sizeof(*s));
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_initp`

```
  DEBUGASSERT(!s->ssl);
  Curl_bufq_initp(&s->recvbuf, bufcp, 1, BUFQ_OPT_NONE);
  s->ssl = SSL_new_stream(conn, flags);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_is_empty`

```
        (total_recv_len < H3_STREAM_CHUNK_SIZE)) {
    if(Curl_bufq_is_empty(&s->recvbuf) && !s->recvd_eos) {
      while(!eagain && !s->recvd_eos && ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_is_full`

```
    if(Curl_bufq_is_empty(&s->recvbuf) && !s->recvd_eos) {
      while(!eagain && !s->recvd_eos && !Curl_bufq_is_full(&s->recvbuf)) {
        nread = ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_len`

```
   * to nghttp3. Do that now, if we can. */
  if(stream->sendbuf_len_in_flight < Curl_bufq_len(&stream->sendbuf)) {
    nvecs = 0;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_peek`

```
    while(nvecs < veccnt &&
          Curl_bufq_peek_at(&stream->sendbuf,
                            stream->sendbuf_len_in_flight,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_peek_at`

```
    while(nvecs < veccnt &&
          Curl_bufq_peek_at(&stream->sendbuf,
                            stream->sendbuf_len_in_flight,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_read`

```
  if(!Curl_bufq_is_empty(&stream->recvbuf)) {
    nread = Curl_bufq_read(&stream->recvbuf,
                           (unsigned char *)buf, len, err);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_sipn`

```
      while(!eagain && !s->recvd_eos && !Curl_bufq_is_full(&s->recvbuf)) {
        nread = Curl_bufq_sipn(&s->recvbuf, 0, h3_quic_recv, &x, &result);
...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_skip`

```
    skiplen = (size_t)datalen;
  Curl_bufq_skip(&stream->sendbuf, skiplen);
  stream->sendbuf_len_in_flight -= skiplen;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_bufq_write`

```
  }
  nwritten = Curl_bufq_write(&stream->recvbuf, mem, memlen, &result);
  if(nwritten < 0) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_http3, ctx);
  if(result)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  cf_osslq_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  cf_osslq_query,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cf_def_get_host`

```
  cf_osslq_shutdown,
  Curl_cf_def_get_host,
  cf_osslq_adjust_pollset,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cf_osslq_create`

```

CURLcode Curl_cf_osslq_create(struct Curl_cfilter **pcf,
                              struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cf_socket_peek`

```

    Curl_cf_socket_peek(cf->next, data, NULL, NULL, &ip);
    if(sockerr && detail == SSL_ERROR_SYSCALL)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cf_udp_create`

```

  result = Curl_cf_udp_create(&udp_cf, data, conn, ai, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cfilter`

```

static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cft_http3`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_conn_cf_connect`

```
  if(!cf->next->connected) {
    result = Curl_conn_cf_connect(cf->next, data, blocking, done);
    if(result || !*done)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_conn_cf_discard_sub`

```
    if(udp_cf)
      Curl_conn_cf_discard_sub(cf, udp_cf, data, TRUE);
    Curl_safefree(cf);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_conn_is_osslq`

```

bool Curl_conn_is_osslq(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_dynhds_count`

```

  nheader = Curl_dynhds_count(&h2_headers);
  nva = malloc(sizeof(nghttp3_nv) * nheader);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_dynhds_free`

```
  free(nva);
  Curl_dynhds_free(&h2_headers);
  return nwritten;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_dynhds_getn`

```
  for(i = 0; i < nheader; ++i) {
    struct dynhds_entry *e = Curl_dynhds_getn(&h2_headers, i);
    nva[i].name = (unsigned char *)e->name;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_dynhds_init`

```

  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_easy`

```
static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_expire`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_h1_req_parse_free`

```
  Curl_bufq_free(&stream->recvbuf);
  Curl_h1_req_parse_free(&stream->h1);
  free(stream);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_h1_req_parse_init`

```
  stream->recv_buf_nonflow = 0;
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_h1_req_parse_read`

```

  nwritten = Curl_h1_req_parse_read(&stream->h1, buf, len, NULL, 0, err);
  if(nwritten < 0)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_hash`

```
  struct bufc_pool stream_bufcp;     /* chunk pool for streams */
  struct Curl_hash streams;          /* hash `data->id` to `h3_stream_ctx` */
  size...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_hash_clean`

```
  Curl_bufcp_free(&ctx->stream_bufcp);
  Curl_hash_clean(&ctx->streams);
  Curl_hash_destroy(&ctx->streams);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_hash_destroy`

```
  Curl_hash_clean(&ctx->streams);
  Curl_hash_destroy(&ctx->streams);
  Curl_ssl_peer_cleanup(&ctx->peer);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_hash_offt_get`

```
#define H3_STREAM_CTX(ctx,data)   ((struct h3_stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_hash_offt_init`

```
                  H3_STREAM_POOL_SPARES);
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_hash_free);
  result = Curl_ssl_peer_init(&ctx->peer, cf,...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_hash_offt_remove`

```

    Curl_hash_offt_remove(&ctx->streams, data->id);
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_hash_offt_set`

```

  if(!Curl_hash_offt_set(&ctx->streams, data->id, stream)) {
    h3_stream_ctx_free(stream);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_http_decode_status`

```

    result = Curl_http_decode_status(&stream->status_code,
                                     (const char *)h3val.base, h3val.len);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_http_req_to_h2`

```

  *err = Curl_http_req_to_h2(&h2_headers, stream->h1.req, data);
  if(*err) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_now`

```
       * nghttp3 that it can move forward on it */
      ctx->q.last_io = Curl_now();
      rv = nghttp3_conn_add_write_offset(ctx->h3.conn, s->id, ac...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_osslq_ver`

```
 */
void Curl_osslq_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_pollset_check`

```
    bool want_recv, want_send;
    Curl_pollset_check(data, ps, ctx->q.sockfd, &want_recv, &want_send);
    if(want_recv || want_send) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_pollset_set`

```
     * add our socket for polling if SSL wants to send/recv */
    Curl_pollset_set(data, ps, ctx->q.sockfd,
                     SSL_net_read_desired...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_safefree`

```
      Curl_conn_cf_discard_sub(cf, udp_cf, data, TRUE);
    Curl_safefree(cf);
    Curl_safefree(ctx);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_sockaddr_ex`

```
static CURLcode make_bio_addr(BIO_ADDR **pbio_addr,
                              const struct Curl_sockaddr_ex *addr)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_ssl_cf_get_config`

```
  int reason;
  struct ssl_config_data *ssl_config = Curl_ssl_cf_get_config(cf, data);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_ssl_peer_cleanup`

```
  Curl_hash_destroy(&ctx->streams);
  Curl_ssl_peer_cleanup(&ctx->peer);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_ssl_peer_init`

```
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_hash_free);
  result = Curl_ssl_peer_init(&ctx->peer, cf, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_strerror`

```
    if(sockerr && detail == SSL_ERROR_SYSCALL)
      Curl_strerror(sockerr, extramsg, sizeof(extramsg));
    failf(data, "QUIC connect: %s in connecti...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_timediff`

```

  if(ctx->reconnect_at.tv_sec && Curl_timediff(now, ctx->reconnect_at) < 0) {
    /* Not time yet to attempt the next connect */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_trc_is_verbose`

```

  if(Curl_trc_is_verbose(data)) {
    infof(data, "[HTTP/3] [%" CURL_PRId64 "] OPENED stream for %s",
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_vquic_tls_before_recv`

```
      CURL_TRC_CF(data, cf, "QUIC SSL_connect() -> WANT_RECV");
      result = Curl_vquic_tls_before_recv(&ctx->tls, cf, data);
      goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_vquic_tls_cleanup`

```
  cf_osslq_h3conn_cleanup(&ctx->h3);
  Curl_vquic_tls_cleanup(&ctx->tls);
  vquic_ctx_free(&ctx->q);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_vquic_tls_init`

```
#define H3_ALPN "\x2h3"
  result = Curl_vquic_tls_init(&ctx->tls, cf, data, &ctx->peer,
                               H3_ALPN, sizeof(H3_ALPN) - 1,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Curl_vquic_tls_verify_peer`

```

  return Curl_vquic_tls_verify_peer(&ctx->tls, cf, data, &ctx->peer);
}
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `call_data`

```

/* How to access `call_data` from a cf_osslq filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `called`

```

  /* we might be called by nghttp3 after we already cleaned up */
  if(!stream)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `calloc`

```

  stream = calloc(1, sizeof(*stream));
  if(!stream)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `calls`

```
    if(!cf->shutdown && !ctx->protocol_shutdown) {
      /* last best effort, which OpenSSL calls a "rapid" shutdown. */
      SSL_shutdown_ex(ctx->tl...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `can`

```
   * Any amount beyond `sendbuf_len_in_flight` we need still to pass
   * to nghttp3. Do that now, if we can. */
  if(stream->sendbuf_len_in_flight < ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cannot`

```
  if(*err) {
    failf(data, "cannot get bidi streams");
    *err = CURLE_SEND_ERROR;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `case`

```
#include "multiif.h"
#include "strcase.h"
#include "cfilters.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_acked_req_body`

```
  /* nghttp3 keeps references to the sendbuf data until it is ACKed
   * by the server (see `cb_h3_acked_req_body()` for updates).
   * `sendbuf_len_i...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_acked_stream_data`

```

static int cb_h3_acked_stream_data(nghttp3_conn *conn, int64_t stream_id,
                                   uint64_t datalen, void *user_data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_deferred_consume`

```

static int cb_h3_deferred_consume(nghttp3_conn *conn, int64_t stream_id,
                                  size_t consumed, void *user_data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_end_headers`

```

static int cb_h3_end_headers(nghttp3_conn *conn, int64_t sid,
                             int fin, void *user_data, void *stream_user_data)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_read_req_body`

```
static nghttp3_ssize
cb_h3_read_req_body(nghttp3_conn *conn, int64_t stream_id,
                    nghttp3_vec *vec, size_t veccnt,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_recv_data`

```

static int cb_h3_recv_data(nghttp3_conn *conn, int64_t stream3_id,
                           const uint8_t *buf, size_t buflen,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_recv_header`

```

static int cb_h3_recv_header(nghttp3_conn *conn, int64_t sid,
                             int32_t token, nghttp3_rcbuf *name,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_reset_stream`

```

static int cb_h3_reset_stream(nghttp3_conn *conn, int64_t sid,
                              uint64_t app_error_code, void *user_data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_stop_sending`

```

static int cb_h3_stop_sending(nghttp3_conn *conn, int64_t sid,
                              uint64_t app_error_code, void *user_data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cb_h3_stream_close`

```

static int cb_h3_stream_close(nghttp3_conn *conn, int64_t stream_id,
                              uint64_t app_error_code, void *user_data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `certificate`

```
      msnprintf(ebuf, sizeof(ebuf),
                "SSL certificate problem: %s",
                X509_verify_cert_error_string(lerr));
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `certverifyresult`

```
    if(lerr != X509_V_OK) {
      ssl_config->certverifyresult = lerr;
      msnprintf(ebuf, sizeof(ebuf),
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_call_data`

```
  struct curl_tls_ctx tls;
  struct cf_call_data call_data;
  struct cf_osslq_h3conn h3;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq`

```

/* How to access `call_data` from a cf_osslq filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_adjust_pollset`

```

static void cf_osslq_adjust_pollset(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_check_and_unblock`

```
/* Iterate over all streams and check if blocked can be unblocked */
static CURLcode cf_osslq_check_and_unblock(struct Curl_cfilter *cf,
             ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_close`

```

static void cf_osslq_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_conn_is_alive`

```

static bool cf_osslq_conn_is_alive(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_connect`

```

static CURLcode cf_osslq_connect(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_ctx`

```
#define CF_CTX_CALL_DATA(cf)  \
  ((struct cf_osslq_ctx *)(cf)->ctx)->call_data

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_ctx_clear`

```

static void cf_osslq_ctx_clear(struct cf_osslq_ctx *ctx)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_ctx_start`

```

static CURLcode cf_osslq_ctx_start(struct Curl_cfilter *cf,
                                   struct Curl_easy *data)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_data_event`

```

static CURLcode cf_osslq_data_event(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_data_pending`

```
 */
static bool cf_osslq_data_pending(struct Curl_cfilter *cf,
                                  const struct Curl_easy *data)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_destroy`

```

static void cf_osslq_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_get_qstream`

```

static struct cf_osslq_stream *cf_osslq_get_qstream(struct Curl_cfilter *cf,
                                                    struct Curl_easy *da...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_h3conn`

```

struct cf_osslq_h3conn {
  nghttp3_conn *conn;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_h3conn_add_stream`

```

static CURLcode cf_osslq_h3conn_add_stream(struct cf_osslq_h3conn *h3,
                                           SSL *stream_ssl,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_h3conn_cleanup`

```

static void cf_osslq_h3conn_cleanup(struct cf_osslq_h3conn *h3)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_h3conn_init`

```

static CURLcode cf_osslq_h3conn_init(struct cf_osslq_ctx *ctx, SSL *conn,
                                     void *user_data)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_query`

```

static CURLcode cf_osslq_query(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_recv`

```

static ssize_t cf_osslq_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                             char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_send`

```

static ssize_t cf_osslq_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                             const void *buf, size_t len, CURLcode *err...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_shutdown`

```

static CURLcode cf_osslq_shutdown(struct Curl_cfilter *cf,
                                  struct Curl_easy *data, bool *done)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_ssl_err`

```

static CURLcode cf_osslq_ssl_err(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_stream`

```
/* QUIC stream (not necessarily H3) */
struct cf_osslq_stream {
  curl_int64_t id;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_stream_cleanup`

```

static void cf_osslq_stream_cleanup(struct cf_osslq_stream *s)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_stream_close`

```

static void cf_osslq_stream_close(struct cf_osslq_stream *s)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_stream_open`

```

static CURLcode cf_osslq_stream_open(struct cf_osslq_stream *s,
                                     SSL *conn,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_stream_recv`

```

static CURLcode cf_osslq_stream_recv(struct cf_osslq_stream *s,
                                     struct Curl_cfilter *cf,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_osslq_verify_peer`

```

static CURLcode cf_osslq_verify_peer(struct Curl_cfilter *cf,
                                  struct Curl_easy *data)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_progress_egress`

```

static CURLcode cf_progress_egress(struct Curl_cfilter *cf,
                                   struct Curl_easy *data)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_progress_ingress`

```

static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_quic_ctx`

```
struct cf_osslq_ctx {
  struct cf_quic_ctx q;
  struct ssl_peer peer;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_recv`

```
  }
  CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cf_recv(len=%zu) -> %zd, %d",
              stream? stream->s.id : -1, len, nread, *err);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cf_send`

```
    nwritten = Curl_bufq_write(&stream->sendbuf, buf, len, err);
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] cf_send, add to "
                "send...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cfilter`

```
#include "strcase.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cfilters`

```
#include "strcase.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cft`

```

  if(!cf->next || !cf->next->cft->is_alive(cf->next, data, input_pending))
    goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `char`

```

static const char *osslq_SSL_ERROR_to_str(int err)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `characters`

```
  if(token == NGHTTP3_QPACK_TOKEN__STATUS) {
    char line[14]; /* status line is always 13 characters long */
    size_t ncopy;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `check`

```

/* Iterate over all streams and check if blocked can be unblocked */
static CURLcode cf_osslq_check_and_unblock(struct Curl_cfilter *cf,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `check_and_set_expiry`

```

static CURLcode check_and_set_expiry(struct Curl_cfilter *cf,
                                     struct Curl_easy *data)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `chunk`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `chunks`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cleaned`

```

  /* we might be called by nghttp3 after we already cleaned up */
  if(!stream)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `cleanly`

```
          "HTTP/3 stream %" CURL_PRId64
          " was closed cleanly, but before getting"
          " all response header fields, treated as error",
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `client`

```
          (reason == SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED)) {
    /* If client certificate is required, communicate the
       error to client */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `close`

```
  BIT(recvd_eos);
  BIT(closed);
  BIT(reset);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `closed`

```
  BIT(recvd_eos);
  BIT(closed);
  BIT(reset);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `closing`

```
      /* wrote everything and H3 indicates end of stream */
      CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] closing QUIC stream", s->id);
      SSL_st...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `code`

```

static CURLcode cf_progress_ingress(struct Curl_cfilter *cf,
                                    struct Curl_easy *data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `communicate`

```
          (reason == SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED)) {
    /* If client certificate is required, communicate the
       error to client */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `complete`

```
  int status_code; /* HTTP status code */
  bool resp_hds_complete; /* we have a complete, final response */
  bool closed; /* TRUE on stream close */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `conn`

```
#include "cf-socket.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `connect`

```
#include "cf-socket.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `connectdata`

```
                              struct Curl_easy *data,
                              struct connectdata *conn,
                              const stru...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `connected`

```

  cf->connected = FALSE;
  CF_DATA_RESTORE(cf, save);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `connection`

```
  size_t max_stream_window;          /* max flow window for one stream */
  uint64_t max_idle_ms;              /* max idle time for QUIC connection */...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `connkeep`

```
      *done = TRUE;
      connkeep(cf->conn, "HTTP/3 default");
    }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `const`

```

static const char *osslq_SSL_ERROR_to_str(int err)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `consume`

```

static int cb_h3_deferred_consume(nghttp3_conn *conn, int64_t stream_id,
                                  size_t consumed, void *user_data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `consumed`

```
static int cb_h3_deferred_consume(nghttp3_conn *conn, int64_t stream_id,
                                  size_t consumed, void *user_data,
         ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `consumption`

```
 * The benefit of the pool is that stream buffer to not keep
 * spares. Memory consumption goes down when streams run empty,
 * have a large upload do...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `continue`

```
      if(sdata->conn != data->conn)
        continue;
      stream = H3_STREAM_CTX(ctx, sdata);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `control`

```
/* A stream window is the maximum amount we need to buffer for
 * each active transfer. We use HTTP/3 flow control and only ACK
 * when we take things...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `conversions`

```

  /* Type conversions, see #12861: OpenSSL wants an `int`, but on 64-bit
   * Win32 systems, Microsoft defines SOCKET as `unsigned long long`.
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `count`

```
  size_t sendbuf_len_in_flight; /* sendbuf amount "in flight" */
  size_t recv_buf_nonflow; /* buffered bytes, not counting for flow control */
  curl...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `counted`

```
  /* on recv, we need a flexible buffer limit since we also write
   * headers to it that are not counted against the nghttp3 flow limits. */
  Curl_b...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `counting`

```
  size_t sendbuf_len_in_flight; /* sendbuf amount "in flight" */
  size_t recv_buf_nonflow; /* buffered bytes, not counting for flow control */
  curl...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `creating`

```
  if(result) {
    failf(data, "error creating BIO_ADDR from sockaddr");
    goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ctx`

```
#define CF_CTX_CALL_DATA(cf)  \
  ((struct cf_osslq_ctx *)(cf)->ctx)->call_data

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_easy_strerror`

```
    infof(data, "QUIC connect to %s port %u failed: %s",
          ip.remote_ip, ip.remote_port, curl_easy_strerror(result));
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_int64_t`

```
struct cf_osslq_stream {
  curl_int64_t id;
  SSL *ssl;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_off_t`

```
  curl_uint64_t error3; /* HTTP/3 stream error code */
  curl_off_t upload_left; /* number of request bytes left to upload */
  curl_off_t download_re...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_osslq`

```
#include "vtls/openssl.h"
#include "curl_osslq.h"

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_tls_ctx`

```
  struct ssl_peer peer;
  struct curl_tls_ctx tls;
  struct cf_call_data call_data;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curl_uint64_t`

```
  size_t recv_buf_nonflow; /* buffered bytes, not counting for flow control */
  curl_uint64_t error3; /* HTTP/3 stream error code */
  curl_off_t upl...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curltime`

```
  struct cf_osslq_h3conn h3;
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* time ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `curlx_tvtoms`

```
    !is_infinite) {
    timeoutms = curlx_tvtoms(&tv);
    /* QUIC want to be called again latest at the returned timeout */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `current`

```
  struct cf_osslq_h3conn h3;
  struct curltime started_at;        /* time the current attempt started */
  struct curltime handshake_at;      /* time ...
```

[↑ Back to docs](curl_osslq_c_docs.md)


## D

### `DATA`

```
 * when we take things out of the buffer.
 * Chunk size is large enough to take a full DATA frame */
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `DEBUGASSERT`

```
{
  DEBUGASSERT(size);
  *buf = '\0';
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `DRAINING`

```
    /* When a QUIC server instance is shutting down, it may send us a
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
    ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `DYN_HTTP_REQUEST`

```

  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `data`

```

#include "urldata.h"
#include "hash.h"
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `data_pending`

```
/*
 * Called from transfer.c:data_pending to know if we should keep looping
 * to receive more data from the connection.
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `datalen`

```
static int cb_h3_acked_stream_data(nghttp3_conn *conn, int64_t stream_id,
                                   uint64_t datalen, void *user_data,
      ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `dead`

```
      CURL_TRC_CF(data, cf, "error getting negotiated idle timeout, "
                  "assume connection is dead.");
      goto out;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `decided`

```
    if(stream->resp_hds_complete) {
      /* Server decided to close the stream after having sent us a final
       * response. This is valid if it is...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `def_result`

```
                                 struct Curl_easy *data,
                                 int detail, CURLcode def_result)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `default`

```
#endif
  default:
    return "SSL_ERROR unknown";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `deferred`

```

static int cb_h3_deferred_consume(nghttp3_conn *conn, int64_t stream_id,
                                  size_t consumed, void *user_data,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `define`

```

#if defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `defined`

```

#if defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)

```

[↑ Back to docs](curl_osslq_c_docs.md)


## E

### `EOF`

```
  if(stream->upload_left == 0) {
    *pflags = NGHTTP3_DATA_FLAG_EOF;
    stream->send_closed = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `EOS`

```
    else if(detail == SSL_ERROR_ZERO_RETURN) {
      CURL_TRC_CF(x->data, x->cf, "[%" CURL_PRId64 "] h3_quic_recv -> EOS",
                  x->s->id)...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ERROR`

```

static const char *osslq_SSL_ERROR_to_str(int err)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ERR_GET_LIB`

```
  errdetail = ERR_get_error();
  lib = ERR_GET_LIB(errdetail);
  reason = ERR_GET_REASON(errdetail);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ERR_GET_REASON`

```
  lib = ERR_GET_LIB(errdetail);
  reason = ERR_GET_REASON(errdetail);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ERR_LIB_SSL`

```

  if((lib == ERR_LIB_SSL) &&
     ((reason == SSL_R_CERTIFICATE_VERIFY_FAILED) ||
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ERR_clear_error`

```

  ERR_clear_error();

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ERR_error_string_n`

```
#if defined(OPENSSL_IS_BORINGSSL) || defined(OPENSSL_IS_AWSLC)
  ERR_error_string_n((uint32_t)error, buf, size);
#else
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `ERR_get_error`

```
      /* We give up on this. */
      sslerr = ERR_get_error();
      CURL_TRC_CF(data, cf, "shutdown, ignore recv error: '%s', errno %d",
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `EXPIRE_QUIC`

```
    if(!is_infinite) {
      Curl_expire(data, timeoutms, EXPIRE_QUIC);
      CURL_TRC_CF(data, cf, "QUIC expiry in %ldms", (long)timeoutms);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `EXPIRE_RUN_NOW`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)


## F

### `FALSE`

```
  CF_DATA_SAVE(save, cf, data);
  *done = FALSE;
  ctx->need_send = FALSE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Forward`

```

    /* Forward what we have to nghttp3 */
    if(!Curl_bufq_is_empty(&s->recvbuf)) {
```

[↑ Back to docs](curl_osslq_c_docs.md)


## G

### `Get`

```

    /* Get the stream for this data */
    s = cf_osslq_get_qstream(cf, data, stream_id);
```

[↑ Back to docs](curl_osslq_c_docs.md)


## H

### `H1_PARSE_DEFAULT_MAX_LINE_LEN`

```
  stream->recv_buf_nonflow = 0;
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `H3_ALPN`

```

#define H3_ALPN "\x2h3"
  result = Curl_vquic_tls_init(&ctx->tls, cf, data, &ctx->peer,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `H3_STREAM_CHUNK_SIZE`

```
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
/* The pool keeps spares around and half of a full stream window
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `H3_STREAM_CTX`

```

#define H3_STREAM_CTX(ctx,data)   ((struct h3_stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `H3_STREAM_POOL_SPARES`

```
 * have a large upload done, etc. */
#define H3_STREAM_POOL_SPARES \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `H3_STREAM_RECV_CHUNKS`

```
 * chunk size and window size */
#define H3_STREAM_RECV_CHUNKS \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `H3_STREAM_SEND_CHUNKS`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
#define H3_STREAM_SEND_CHUNKS \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `H3_STREAM_WINDOW_SIZE`

```
 * Chunk size is large enough to take a full DATA frame */
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `HTTP`

```

#if defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `HTTP1`

```
  else {
    /* store as an HTTP1-style header */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] header: %.*s: %.*s",
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `HTTPREQ_POST`

```
  switch(data->state.httpreq) {
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `HTTPREQ_POST_FORM`

```
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `HTTPREQ_POST_MIME`

```
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `HTTPREQ_PUT`

```
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
    /* known request body size or -1 */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `How`

```

/* How to access `call_data` from a cf_osslq filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_osslq_c_docs.md)


## I

### `INT_MAX`

```
#if defined(_WIN32) && !defined(__LWIP_OPT_H__) && !defined(LWIP_HDR_OPT_H)
  if(ctx->q.sockfd > INT_MAX) {
    failf(data, "Windows socket identifier...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Indicate`

```
     * CONNECTION_CLOSE right away. Our connection then enters the DRAINING
     * state. The CONNECT may work in the near future again. Indicate
    ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Iterate`

```

/* Iterate over all streams and check if blocked can be unblocked */
static CURLcode cf_osslq_check_and_unblock(struct Curl_cfilter *cf,
```

[↑ Back to docs](curl_osslq_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)


## L

### `LWIP_HDR_OPT_H`

```
   */
#if defined(_WIN32) && !defined(__LWIP_OPT_H__) && !defined(LWIP_HDR_OPT_H)
  if(ctx->q.sockfd > INT_MAX) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `LibreSSL`

```
  /* SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED is only available on
     OpenSSL version above v1.1.1, not LibreSSL, BoringSSL, or AWS-LC */
  else if((...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)


## M

### `MAX_INT`

```
  if(ctx->q.sockfd > INT_MAX) {
    failf(data, "Windows socket identifier larger than MAX_INT, "
          "unable to set in OpenSSL dgram API.");
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `MUST`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Memory`

```
 * The benefit of the pool is that stream buffer to not keep
 * spares. Memory consumption goes down when streams run empty,
 * have a large upload do...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Microsoft`

```
  /* Type conversions, see #12861: OpenSSL wants an `int`, but on 64-bit
   * Win32 systems, Microsoft defines SOCKET as `unsigned long long`.
   */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `More`

```
/* The pool keeps spares around and half of a full stream window
 * seems good. More does not seem to improve performance.
 * The benefit of the pool ...
```

[↑ Back to docs](curl_osslq_c_docs.md)


## N

### `NGHTTP3_DATA_FLAG_EOF`

```
  if(stream->upload_left == 0) {
    *pflags = NGHTTP3_DATA_FLAG_EOF;
    stream->send_closed = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_ERR_CALLBACK_FAILURE`

```
  if(!stream)
    return NGHTTP3_ERR_CALLBACK_FAILURE;

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_ERR_CONN_CLOSING`

```
    switch(rc) {
    case NGHTTP3_ERR_CONN_CLOSING:
      CURL_TRC_CF(data, cf, "h3sid[%"CURL_PRId64"] failed to send, "
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_ERR_STREAM_NOT_FOUND`

```
    int rv = nghttp3_conn_resume_stream(conn, stream_id);
    if(rv && rv != NGHTTP3_ERR_STREAM_NOT_FOUND) {
      return NGHTTP3_ERR_CALLBACK_FAILURE...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_ERR_WOULDBLOCK`

```
                stream->s.id);
    return NGHTTP3_ERR_WOULDBLOCK;
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_H3_NO_ERROR`

```
  stream->error3 = app_error_code;
  if(stream->error3 != NGHTTP3_H3_NO_ERROR) {
    stream->reset = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_H3_REQUEST_CANCELLED`

```
      nghttp3_conn_close_stream(ctx->h3.conn, stream->s.id,
                                NGHTTP3_H3_REQUEST_CANCELLED);
      nghttp3_conn_set_stre...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_NV_FLAG_NONE`

```
    nva[i].valuelen = e->valuelen;
    nva[i].flags = NGHTTP3_NV_FLAG_NONE;
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NGHTTP3_QPACK_TOKEN__STATUS`

```

  if(token == NGHTTP3_QPACK_TOKEN__STATUS) {
    char line[14]; /* status line is always 13 characters long */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NOP`

```
  if(!ctx->tls.ossl.ssl) {
    /* NOP */
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `NULL`

```
    BIO_ADDR_free(ba);
    ba = NULL;
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Not`

```
  else if(!nwritten) {
    /* Not EOF, and nothing to give, we signal WOULDBLOCK. */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] read req body -> AG...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Now`

```
    }
    /* Now write the data to the stream's SSL*, it may not all fit! */
    DEBUGASSERT(s->id == stream_id);
```

[↑ Back to docs](curl_osslq_c_docs.md)


## O

### `OPENED`

```
  if(Curl_trc_is_verbose(data)) {
    infof(data, "[HTTP/3] [%" CURL_PRId64 "] OPENED stream for %s",
          stream->s.id, data->state.url);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `OPENSSL_IS_AWSLC`

```

#if defined(OPENSSL_IS_BORINGSSL) || defined(OPENSSL_IS_AWSLC)
typedef uint32_t sslerr_t;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `OPENSSL_IS_BORINGSSL`

```

#if defined(OPENSSL_IS_BORINGSSL) || defined(OPENSSL_IS_AWSLC)
typedef uint32_t sslerr_t;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `OpenSSL`

```

/* Return error string for last OpenSSL error */
static char *osslq_strerror(unsigned long error, char *buf, size_t size)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Our`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_osslq_c_docs.md)


## P

### `PULL`

```
    struct h3_stream_ctx *stream;
    /* PULL all open streams */
    DEBUGASSERT(data->multi);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_osslq_c_docs.md)


## Q

### `QUIC`

```

#if defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)

```

[↑ Back to docs](curl_osslq_c_docs.md)


## R

### `RESET`

```
    stream->send_closed = TRUE;
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] RESET: error %" CURL_PRIu64,
                stream->s.id, stream->error...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `RST`

```
  /* If we e.g. use SSLv2 request-method and the server does not like us
   * (RST connection, etc.), OpenSSL gives no explanation whatsoever and
   *...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Receive`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Resume`

```

  /* Resume upload processing if we have more data to send */
  if(stream->sendbuf_len_in_flight < Curl_bufq_len(&stream->sendbuf)) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Return`

```

/* Return error string for last OpenSSL error */
static char *osslq_strerror(unsigned long error, char *buf, size_t size)
```

[↑ Back to docs](curl_osslq_c_docs.md)


## S

### `SHOULD`

```
    }
    DEBUGASSERT(nvecs > 0); /* we SHOULD have been be able to peek */
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SOCKERRNO`

```
                   osslq_SSL_ERROR_to_str(err)),
                  SOCKERRNO);
      *done = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SOCKET`

```
  /* Type conversions, see #12861: OpenSSL wants an `int`, but on 64-bit
   * Win32 systems, Microsoft defines SOCKET as `unsigned long long`.
   */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SOCKET_READABLE`

```
  if(!ctx->got_first_byte) {
    int readable = SOCKET_READABLE(ctx->q.sockfd, 0);
    if(readable > 0 && (readable & CURL_CSELECT_IN)) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SO_ERROR`

```
   * (RST connection, etc.), OpenSSL gives no explanation whatsoever and
   * the SO_ERROR is also lost.
   */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL`

```

#if defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ACCEPT_STREAM_NO_BLOCK`

```
    SSL *snew = SSL_accept_stream(ctx->tls.ossl.ssl,
                                  SSL_ACCEPT_STREAM_NO_BLOCK);
    if(!snew)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR`

```

static const char *osslq_SSL_ERROR_to_str(int err)
{
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_NONE`

```
  switch(err) {
  case SSL_ERROR_NONE:
    return "SSL_ERROR_NONE";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_SSL`

```
    return "SSL_ERROR_NONE";
  case SSL_ERROR_SSL:
    return "SSL_ERROR_SSL";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_SYSCALL`

```
    return "SSL_ERROR_WANT_X509_LOOKUP";
  case SSL_ERROR_SYSCALL:
    return "SSL_ERROR_SYSCALL";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_ACCEPT`

```
    return "SSL_ERROR_WANT_CONNECT";
  case SSL_ERROR_WANT_ACCEPT:
    return "SSL_ERROR_WANT_ACCEPT";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_ASYNC`

```
    return "SSL_ERROR_WANT_ACCEPT";
#if defined(SSL_ERROR_WANT_ASYNC)
  case SSL_ERROR_WANT_ASYNC:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_ASYNC_JOB`

```
#endif
#if defined(SSL_ERROR_WANT_ASYNC_JOB)
  case SSL_ERROR_WANT_ASYNC_JOB:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_CONNECT`

```
    return "SSL_ERROR_ZERO_RETURN";
  case SSL_ERROR_WANT_CONNECT:
    return "SSL_ERROR_WANT_CONNECT";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_EARLY`

```
#endif
#if defined(SSL_ERROR_WANT_EARLY)
  case SSL_ERROR_WANT_EARLY:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_READ`

```
    return "SSL_ERROR_SSL";
  case SSL_ERROR_WANT_READ:
    return "SSL_ERROR_WANT_READ";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_RETRY_VERIFY`

```
#endif
#ifdef SSL_ERROR_WANT_RETRY_VERIFY
    case SSL_ERROR_WANT_RETRY_VERIFY:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_WRITE`

```
    return "SSL_ERROR_WANT_READ";
  case SSL_ERROR_WANT_WRITE:
    return "SSL_ERROR_WANT_WRITE";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_WANT_X509_LOOKUP`

```
    return "SSL_ERROR_WANT_WRITE";
  case SSL_ERROR_WANT_X509_LOOKUP:
    return "SSL_ERROR_WANT_X509_LOOKUP";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_ERROR_ZERO_RETURN`

```
    return "SSL_ERROR_SYSCALL";
  case SSL_ERROR_ZERO_RETURN:
    return "SSL_ERROR_ZERO_RETURN";
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_INCOMING_STREAM_POLICY_ACCEPT`

```
  SSL_set_incoming_stream_policy(ctx->tls.ossl.ssl,
                                 SSL_INCOMING_STREAM_POLICY_ACCEPT, 0);
  /* setup the H3 things o...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_R_CERTIFICATE_VERIFY_FAILED`

```
  if((lib == ERR_LIB_SSL) &&
     ((reason == SSL_R_CERTIFICATE_VERIFY_FAILED) ||
      (reason == SSL_R_SSLV3_ALERT_CERTIFICATE_EXPIRED))) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_R_PROTOCOL_IS_SHUTDOWN`

```
#endif
  else if((lib == ERR_LIB_SSL) && (reason == SSL_R_PROTOCOL_IS_SHUTDOWN)) {
    ctx->protocol_shutdown = TRUE;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_R_SSLV3_ALERT_CERTIFICATE_EXPIRED`

```
     ((reason == SSL_R_CERTIFICATE_VERIFY_FAILED) ||
      (reason == SSL_R_SSLV3_ALERT_CERTIFICATE_EXPIRED))) {
    result = CURLE_PEER_FAILED_VERIFI...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED`

```
  }
#if defined(SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED)
  /* SSL_R_TLSV13_ALERT_CERTIFICATE_REQUIRED is only available on
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_SHUTDOWN_FLAG_NO_BLOCK`

```
  rc = SSL_shutdown_ex(ctx->tls.ossl.ssl,
                       SSL_SHUTDOWN_FLAG_NO_BLOCK, NULL, 0);
  if(rc == 0) {  /* ongoing */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_SHUTDOWN_FLAG_RAPID`

```
      SSL_shutdown_ex(ctx->tls.ossl.ssl,
                      (SSL_SHUTDOWN_FLAG_NO_BLOCK | SSL_SHUTDOWN_FLAG_RAPID),
                      NULL, 0);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_STREAM_FLAG_ADVANCE`

```
  result = cf_osslq_stream_open(&h3->s_ctrl, conn,
                                SSL_STREAM_FLAG_ADVANCE|SSL_STREAM_FLAG_UNI,
                      ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_STREAM_FLAG_UNI`

```
  result = cf_osslq_stream_open(&h3->s_ctrl, conn,
                                SSL_STREAM_FLAG_ADVANCE|SSL_STREAM_FLAG_UNI,
                      ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_STREAM_RESET_ARGS`

```
  if(stream && stream->s.ssl) {
    SSL_STREAM_RESET_ARGS args = {0};
    args.quic_error_code = app_error_code;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_STREAM_STATE_RESET_REMOTE`

```
    else if(SSL_get_stream_read_state(x->s->ssl) ==
            SSL_STREAM_STATE_RESET_REMOTE) {
      uint64_t app_error_code = NGHTTP3_H3_NO_ERROR;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_STREAM_TYPE_READ`

```
  switch(SSL_get_stream_type(stream_ssl)) {
    case SSL_STREAM_TYPE_READ: {
      struct cf_osslq_stream *nstream = &h3->remote_ctrl[h3->remote_ctrl_...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_VALUE_CLASS_FEATURE_NEGOTIATED`

```
    if(!SSL_get_value_uint(ctx->tls.ossl.ssl,
                           SSL_VALUE_CLASS_FEATURE_NEGOTIATED,
                           SSL_VALUE_QUIC...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_VALUE_CLASS_GENERIC`

```
    uint64_t v;
    if(!SSL_get_value_uint(ctx->tls.ossl.ssl, SSL_VALUE_CLASS_GENERIC,
                           SSL_VALUE_QUIC_STREAM_BIDI_LOCAL_AVA...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_VALUE_QUIC_IDLE_TIMEOUT`

```

#ifdef SSL_VALUE_QUIC_IDLE_TIMEOUT
  /* Added in OpenSSL v3.3.x */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_VALUE_QUIC_STREAM_BIDI_LOCAL_AVAIL`

```
  case CF_QUERY_MAX_CONCURRENT: {
#ifdef SSL_VALUE_QUIC_STREAM_BIDI_LOCAL_AVAIL
    /* Added in OpenSSL v3.3.x */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_WRITE_FLAG_CONCLUDE`

```
       * pretend the write did succeed. */
      uint64_t flags = (eos && ((i + 1) == n))? SSL_WRITE_FLAG_CONCLUDE : 0;
      written = vec[i].len;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_accept_stream`

```
  while(1) {
    SSL *snew = SSL_accept_stream(ctx->tls.ossl.ssl,
                                  SSL_ACCEPT_STREAM_NO_BLOCK);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_connect`

```
      ctx->q.last_io = now;
      CURL_TRC_CF(data, cf, "QUIC SSL_connect() -> WANT_RECV");
      result = Curl_vquic_tls_before_recv(&ctx->tls, cf, d...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_do_handshake`

```
  ERR_clear_error();
  err = SSL_do_handshake(ctx->tls.ossl.ssl);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_free`

```
    SSL_set_app_data(s->ssl, NULL);
    SSL_free(s->ssl);
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_error`

```
    char err_buffer[256];
    int err = SSL_get_error(ctx->tls.ossl.ssl, rc);

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_event_timeout`

```
  if(ctx->tls.ossl.ssl &&
    SSL_get_event_timeout(ctx->tls.ossl.ssl, &tv, &is_infinite) &&
    !is_infinite) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_stream_id`

```
  }
  s->id = (curl_int64_t)SSL_get_stream_id(s->ssl);
  SSL_set_app_data(s->ssl, user_data);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_stream_read_error_code`

```
      uint64_t app_error_code = NGHTTP3_H3_NO_ERROR;
      SSL_get_stream_read_error_code(x->s->ssl, &app_error_code);
      CURL_TRC_CF(x->data, x->c...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_stream_read_state`

```
    }
    else if(SSL_get_stream_read_state(x->s->ssl) ==
            SSL_STREAM_STATE_RESET_REMOTE) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_stream_type`

```
  }
  switch(SSL_get_stream_type(stream_ssl)) {
    case SSL_STREAM_TYPE_READ: {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_value_uint`

```
    uint64_t idle_ms = ctx->max_idle_ms;
    if(!SSL_get_value_uint(ctx->tls.ossl.ssl,
                           SSL_VALUE_CLASS_FEATURE_NEGOTIATED,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_get_verify_result`

```

    lerr = SSL_get_verify_result(ctx->tls.ossl.ssl);
    if(lerr != X509_V_OK) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_handle_events`

```

  if(!SSL_handle_events(ctx->tls.ossl.ssl)) {
    int detail = SSL_get_error(ctx->tls.ossl.ssl, 0);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_net_read_desired`

```
    Curl_pollset_set(data, ps, ctx->q.sockfd,
                     SSL_net_read_desired(ctx->tls.ossl.ssl),
                     SSL_net_write_desired...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_net_write_desired`

```
                     SSL_net_read_desired(ctx->tls.ossl.ssl),
                     SSL_net_write_desired(ctx->tls.ossl.ssl));
  }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_new_stream`

```
  Curl_bufq_initp(&s->recvbuf, bufcp, 1, BUFQ_OPT_NONE);
  s->ssl = SSL_new_stream(conn, flags);
  if(!s->ssl) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_read_ex`

```
  *err = CURLE_OK;
  rv = SSL_read_ex(x->s->ssl, buf, len, &nread);
  if(rv <= 0) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_set1_initial_peer_addr`

```

  if(!SSL_set1_initial_peer_addr(ctx->tls.ossl.ssl, baddr)) {
    failf(data, "failed to set the initial peer address");
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_set_app_data`

```
  s->id = (curl_int64_t)SSL_get_stream_id(s->ssl);
  SSL_set_app_data(s->ssl, user_data);
  return CURLE_OK;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_set_bio`

```

  SSL_set_bio(ctx->tls.ossl.ssl, bio, bio);
  bio = NULL;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_set_blocking_mode`

```
  }
  if(!SSL_set_blocking_mode(ctx->tls.ossl.ssl, 0)) {
    failf(data, "failed to turn off blocking mode");
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_set_connect_state`

```
  bio = NULL;
  SSL_set_connect_state(ctx->tls.ossl.ssl);
  SSL_set_incoming_stream_policy(ctx->tls.ossl.ssl,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_set_feature_request_uint`

```
  /* Added in OpenSSL v3.3.x */
  if(!SSL_set_feature_request_uint(ctx->tls.ossl.ssl,
                                   SSL_VALUE_QUIC_IDLE_TIMEOUT,
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_set_incoming_stream_policy`

```
  SSL_set_connect_state(ctx->tls.ossl.ssl);
  SSL_set_incoming_stream_policy(ctx->tls.ossl.ssl,
                                 SSL_INCOMING_STREAM_P...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_shutdown_ex`

```

  rc = SSL_shutdown_ex(ctx->tls.ossl.ssl,
                       SSL_SHUTDOWN_FLAG_NO_BLOCK, NULL, 0);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_stream_conclude`

```
      CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] closing QUIC stream", s->id);
      SSL_stream_conclude(s->ssl, 0);
    }
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_stream_reset`

```
    args.quic_error_code = app_error_code;
    rv = !SSL_stream_reset(stream->s.ssl, &args, sizeof(args));
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_want_write`

```
        if(stream && stream->s.ssl && stream->s.send_blocked &&
           !SSL_want_write(stream->s.ssl)) {
          nghttp3_conn_unblock_stream(ctx...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSL_write_ex2`

```
      written = vec[i].len;
      ok = !s->ssl || SSL_write_ex2(s->ssl, vec[i].base, vec[i].len, flags,
                                   &written);
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `SSLv2`

```

  /* If we e.g. use SSLv2 request-method and the server does not like us
   * (RST connection, etc.), OpenSSL gives no explanation whatsoever and
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Send`

```
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE ) / 2
/* Receive and Send max number of chunks just follows from the
 * chunk size and window ...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Server`

```
    if(stream->resp_hds_complete) {
      /* Server decided to close the stream after having sent us a final
       * response. This is valid if it is...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Since`

```
    if(acked_len > 0 || (eos && !s->send_blocked)) {
      /* Since QUIC buffers the data written internally, we can tell
       * nghttp3 that it can...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Store`

```
/*
 * Store ngtcp2 version info in this buffer.
 */
```

[↑ Back to docs](curl_osslq_c_docs.md)


## T

### `TRNSPRT_QUIC`

```
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_hash_free);
  result = Curl_ssl_peer_init(&ctx->peer, cf, TRNSPRT_QUIC);
  if(result)
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `TRUE`

```
  if(cf->shutdown || ctx->protocol_shutdown) {
    *done = TRUE;
    return CURLE_OK;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Type`

```

  /* Type conversions, see #12861: OpenSSL wants an `int`, but on 64-bit
   * Win32 systems, Microsoft defines SOCKET as `unsigned long long`.
```

[↑ Back to docs](curl_osslq_c_docs.md)


## U

### `UDP`

```

  /* Connect the UDP filter first */
  if(!cf->next->connected) {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `USE_IPV6`

```
  }
#ifdef USE_IPV6
  case AF_INET6: {
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `USE_NGHTTP3`

```

#if defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `USE_OPENSSL_QUIC`

```

#if defined(USE_OPENSSL_QUIC) && defined(USE_NGHTTP3)

```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Unknown`

```
  if(!*buf) {
    const char *msg = error ? "Unknown error" : "No error";
    if(strlen(msg) < size)
```

[↑ Back to docs](curl_osslq_c_docs.md)


## W

### `WANT_ASYNC`

```
    return "SSL_ERROR_WANT_ACCEPT";
#if defined(SSL_ERROR_WANT_ASYNC)
  case SSL_ERROR_WANT_ASYNC:
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `WANT_RECV`

```
    for(sdata = data->multi->easyp; sdata; sdata = sdata->next) {
      if(sdata->conn == data->conn && CURL_WANT_RECV(sdata)) {
        stream = H3_S...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `WANT_SEND`

```
      ctx->q.last_io = now;
      CURL_TRC_CF(data, cf, "QUIC SSL_connect() -> WANT_SEND");
      result = CURLE_OK;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `WOULDBLOCK`

```
  else if(!nwritten) {
    /* Not EOF, and nothing to give, we signal WOULDBLOCK. */
    CURL_TRC_CF(data, cf, "[%" CURL_PRId64 "] read req body -> AG...
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `When`

```

  /* When we stopped sending and everything in `sendbuf` is "in flight",
   * we are at the end of the request body. */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Win32`

```
  /* Type conversions, see #12861: OpenSSL wants an `int`, but on 64-bit
   * Win32 systems, Microsoft defines SOCKET as `unsigned long long`.
   */
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Windows`

```
  if(ctx->q.sockfd > INT_MAX) {
    failf(data, "Windows socket identifier larger than MAX_INT, "
          "unable to set in OpenSSL dgram API.");
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `Without`

```
    for(i = 0; (i < n) && !blocked; ++i) {
      /* Without stream->s.ssl, we closed that already, so
       * pretend the write did succeed. */
```

[↑ Back to docs](curl_osslq_c_docs.md)


## X

### `X509_V_OK`

```
    lerr = SSL_get_verify_result(ctx->tls.ossl.ssl);
    if(lerr != X509_V_OK) {
      ssl_config->certverifyresult = lerr;
```

[↑ Back to docs](curl_osslq_c_docs.md)

### `X509_verify_cert_error_string`

```
                "SSL certificate problem: %s",
                X509_verify_cert_error_string(lerr));
    }
```

[↑ Back to docs](curl_osslq_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_osslq_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
