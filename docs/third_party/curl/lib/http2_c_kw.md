# Keywords Index: http2.c

**Source:** `third_party/curl/lib/http2.c`
**Total Keywords:** 500

---


## A

### `ACKs`

```

  /* Send out our SETTINGS and ACKs and such. If that blocks, we
   * have it buffered and  can count this filter as being connected */
```

[↑ Back to docs](http2_c_docs.md)

### `ALL`

```
/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](http2_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_c_docs.md)

### `Abnormal`

```
  if(!stream) {
    /* Abnormal call sequence: either this transfer has never opened a stream
     * (unlikely) or the transfer has been done, cleaned...
```

[↑ Back to docs](http2_c_docs.md)

### `All`

```
/**
 * All about the H2 internals of a stream
 */
```

[↑ Back to docs](http2_c_docs.md)

### `Also`

```
  /* Verify that we got a good easy handle in the push header struct,
     mostly to detect rubbish input fast(er). Also empty header name
     is jus...
```

[↑ Back to docs](http2_c_docs.md)

### `Append`

```
/*
 * Append headers to ask for an HTTP1.1 to HTTP2 upgrade.
 */
```

[↑ Back to docs](http2_c_docs.md)

### `abort`

```
    /* Receiving a Stream ID not in the hash should not happen - unless
       we have aborted a transfer artificially and there were more data
      ...
```

[↑ Back to docs](http2_c_docs.md)

### `aborted`

```
    /* Receiving a Stream ID not in the hash should not happen - unless
       we have aborted a transfer artificially and there were more data
      ...
```

[↑ Back to docs](http2_c_docs.md)

### `about`

```
/**
 * All about the H2 internals of a stream
 */
```

[↑ Back to docs](http2_c_docs.md)

### `acc`

```
#define H2_NW_RECV_CHUNKS       (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SIZE)
/* on send into TLS, we just want to accumulate small frames */
#define H2_NW_...
```

[↑ Back to docs](http2_c_docs.md)

### `access`

```

/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](http2_c_docs.md)

### `accommodate`

```

/* We need to accommodate the max number of streams with their window sizes on
 * the overall connection. Streams might become PAUSED which will bloc...
```

[↑ Back to docs](http2_c_docs.md)

### `account`

```

#define MAX_ACC 60000  /* <64KB to account for some overhead */
  if(Curl_trc_is_verbose(data)) {
```

[↑ Back to docs](http2_c_docs.md)

### `accumulate`

```
#define H2_NW_RECV_CHUNKS       (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SIZE)
/* on send into TLS, we just want to accumulate small frames */
#define H2_NW_...
```

[↑ Back to docs](http2_c_docs.md)

### `ack`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define nghttp2_session_callbacks_set_error_callback(x,y)
#endif
```

[↑ Back to docs](http2_c_docs.md)

### `actual`

```
 * The implementation of nghttp2_send_callback type. Here we write |data| with
 * size |length| to the network and return the number of bytes actually...
```

[↑ Back to docs](http2_c_docs.md)

### `actually`

```
 * The implementation of nghttp2_send_callback type. Here we write |data| with
 * size |length| to the network and return the number of bytes actually...
```

[↑ Back to docs](http2_c_docs.md)

### `add`

```

    /* approved, add to the multi handle and immediately switch to PERFORM
       state with the given connection !*/
```

[↑ Back to docs](http2_c_docs.md)

### `added`

```
    if(stream->upload_blocked_len) {
      /* the data in `buf` has already been submitted or added to the
       * buffers, but have been EAGAINed on...
```

[↑ Back to docs](http2_c_docs.md)

### `adjusts`

```
     * the actual amount of DATA consumed to the H2 session, so
     * that it adjusts stream flow control */
    if(stream->resp_hds_len >= data_cons...
```

[↑ Back to docs](http2_c_docs.md)

### `after`

```
    if(stream->bodystarted) {
      /* Only valid HEADERS after body started is trailer HEADERS. We
         buffer them in on_header callback. */
```

[↑ Back to docs](http2_c_docs.md)

### `again`

```
  /* with 1.50.0 */
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
```

[↑ Back to docs](http2_c_docs.md)

### `against`

```
  /* with 1.50.0 */
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
```

[↑ Back to docs](http2_c_docs.md)

### `alive`

```
 */
static bool http2_connisalive(struct Curl_cfilter *cf, struct Curl_easy *data,
                              bool *input_pending)
```

[↑ Back to docs](http2_c_docs.md)

### `all`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define nghttp2_session_callbacks_set_error_callback(x,y)
#endif
```

[↑ Back to docs](http2_c_docs.md)

### `allocated`

```

  char **push_headers;       /* allocated array */
  size_t push_headers_used;  /* number of entries filled in */
```

[↑ Back to docs](http2_c_docs.md)

### `allow`

```

  if(nghttp2_session_check_request_allowed(ctx->h2) == 0) {
    /* No more requests are allowed in the current session, so
```

[↑ Back to docs](http2_c_docs.md)

### `allowed`

```

  if(nghttp2_session_check_request_allowed(ctx->h2) == 0) {
    /* No more requests are allowed in the current session, so
```

[↑ Back to docs](http2_c_docs.md)

### `already`

```
  if(via_h1_upgrade) {
    /* HTTP/1.1 Upgrade issued. H2 Settings have already been submitted
     * in the H1 request and we upgrade from there. Thi...
```

[↑ Back to docs](http2_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_c_docs.md)

### `although`

```
  else if(stream && !Curl_bufq_is_empty(&stream->sendbuf)) {
    /* although we wrote everything that nghttp2 wants to send now,
     * there is data ...
```

[↑ Back to docs](http2_c_docs.md)

### `amount`

```
  struct dynhds resp_trailers; /* response trailer fields */
  size_t resp_hds_len; /* amount of response header bytes in recvbuf */
  size_t upload_b...
```

[↑ Back to docs](http2_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_c_docs.md)

### `announce`

```
        /* Since the initial stream window is 64K, a request might be on HOLD,
         * due to exhaustion. The (initial) SETTINGS may announce a muc...
```

[↑ Back to docs](http2_c_docs.md)

### `another`

```

  /* if we receive data for another handle, wake that up */
  drain_stream(cf, data_s, stream);
```

[↑ Back to docs](http2_c_docs.md)

### `any`

```
 * received QUOTA in the connection window. If we run out of space, the server
 * is blocked from sending us any data. See #10988 for an issue with th...
```

[↑ Back to docs](http2_c_docs.md)

### `anymore`

```
                "connection", stream->id);
    connclose(cf->conn, "REFUSED_STREAM"); /* do not use this anymore */
    data->state.refused_stream = T...
```

[↑ Back to docs](http2_c_docs.md)

### `anything`

```
    /* Receiving a Stream ID not in the hash should not happen, this is an
       internal error more than anything else! */
    return NGHTTP2_ERR_CA...
```

[↑ Back to docs](http2_c_docs.md)

### `anyway`

```
    else if(result != CURLE_AGAIN) {
      /* the read failed so let's say this is dead anyway */
      alive = FALSE;
```

[↑ Back to docs](http2_c_docs.md)

### `application`

```

    /* ask the application */
    CURL_TRC_CF(data, cf, "Got PUSH_PROMISE, ask application");
```

[↑ Back to docs](http2_c_docs.md)

### `apply`

```
      /* We do not support HTTP/2 proxies yet. Also it is debatable
         whether or not this setting should apply to HTTP/2 proxies. */
      info...
```

[↑ Back to docs](http2_c_docs.md)

### `approved`

```

    /* approved, add to the multi handle and immediately switch to PERFORM
       state with the given connection !*/
```

[↑ Back to docs](http2_c_docs.md)

### `aprintf`

```
      int rc = 0;
      char *check = aprintf("%s:%d", cf->conn->host.name,
                            cf->conn->remote_port);
```

[↑ Back to docs](http2_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_c_docs.md)

### `arg1`

```
                            struct Curl_easy *data,
                            int event, int arg1, void *arg2)
{
```

[↑ Back to docs](http2_c_docs.md)

### `arg2`

```
                            struct Curl_easy *data,
                            int event, int arg1, void *arg2)
{
```

[↑ Back to docs](http2_c_docs.md)

### `around`

```
    /* We are asked to only receive `max_recv_speed` bytes per second.
     * Let's limit our stream window size around that, otherwise the server
   ...
```

[↑ Back to docs](http2_c_docs.md)

### `array`

```

  char **push_headers;       /* allocated array */
  size_t push_headers_used;  /* number of entries filled in */
```

[↑ Back to docs](http2_c_docs.md)

### `artificially`

```
    /* Receiving a Stream ID not in the hash should not happen - unless
       we have aborted a transfer artificially and there were more data
      ...
```

[↑ Back to docs](http2_c_docs.md)

### `ask`

```

    /* ask the application */
    CURL_TRC_CF(data, cf, "Got PUSH_PROMISE, ask application");
```

[↑ Back to docs](http2_c_docs.md)

### `asked`

```
          !strcasecompare(cf->conn->host.name, (const char *)value))) {
        /* This is push is not for the same authority that was asked for in
  ...
```

[↑ Back to docs](http2_c_docs.md)

### `assertion`

```
       * buffers, but have been EAGAINed on the last invocation. */
      /* TODO: this assertion triggers in OSSFuzz runs and it is not
       * clea...
```

[↑ Back to docs](http2_c_docs.md)

### `assigned`

```
 * This function returns 0 if it succeeds, or -1 and error code will
 * be assigned to *err.
 */
```

[↑ Back to docs](http2_c_docs.md)

### `associated`

```
  if(!data_s) {
    CURL_TRC_CF(data, cf, "[%d] No Curl_easy associated", stream_id);
    return 0;
```

[↑ Back to docs](http2_c_docs.md)

### `assume`

```
 * The server may send us data at any point (e.g. PING frames). Therefore,
 * we cannot assume that an HTTP/2 socket is dead just because it is readab...
```

[↑ Back to docs](http2_c_docs.md)

### `attempt`

```

    /* attempt to send the window update */
    (void)h2_progress_egress(cf, data);
```

[↑ Back to docs](http2_c_docs.md)

### `authoritative`

```
         * the URL. RFC 7540 section 8.2 says: "A client MUST treat a
         * PUSH_PROMISE for which the server is not authoritative as a stream
  ...
```

[↑ Back to docs](http2_c_docs.md)

### `authority`

```
  if(v) {
    uc = Curl_url_set_authority(u, v);
    if(uc) {
```

[↑ Back to docs](http2_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http2_c_docs.md)

### `avoid`

```
     * will send in large bursts only. We make the window 50% larger to
     * allow for data in flight and avoid stalling. */
    curl_off_t n = (((d...
```

[↑ Back to docs](http2_c_docs.md)


## B

### `BIT`

```
  int32_t local_max_sid;        /* max id processed by us */
  BIT(conn_closed);
  BIT(rcvd_goaway);
```

[↑ Back to docs](http2_c_docs.md)

### `BLOCK`

```
      ctx->nw_out_blocked = 1;
      return NGHTTP2_ERR_WOULDBLOCK;
    }
```

[↑ Back to docs](http2_c_docs.md)

### `BUFQ_OPT_NONE`

```
  Curl_bufq_initp(&stream->sendbuf, &ctx->stream_bufcp,
                  H2_STREAM_SEND_CHUNKS, BUFQ_OPT_NONE);
  Curl_h1_req_parse_init(&stream->h1,...
```

[↑ Back to docs](http2_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
  conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
  conn->bundle->multiuse = BUNDLE_MULTIPLEX;
  Curl_multi_connchanged(data->mult...
```

[↑ Back to docs](http2_c_docs.md)

### `bail`

```
      if(stream->push_headers_alloc > 1000) {
        /* this is beyond crazy many headers, bail out */
        failf(data_s, "Too many PUSH_PROMISE h...
```

[↑ Back to docs](http2_c_docs.md)

### `bars`

```
/* keep smaller stream upload buffer (default h2 window size) to have
 * our progress bars and "upload done" reporting closer to reality */
#define H2...
```

[↑ Back to docs](http2_c_docs.md)

### `base64`

```
#include "select.h"
#include "curl_base64.h"
#include "strcase.h"
```

[↑ Back to docs](http2_c_docs.md)

### `based`

```

  /* get the stream from the hash based on Stream ID */
  data_s = nghttp2_session_get_stream_user_data(session, stream_id);
```

[↑ Back to docs](http2_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_c_docs.md)

### `because`

```
 * The server may send us data at any point (e.g. PING frames). Therefore,
 * we cannot assume that an HTTP/2 socket is dead just because it is readab...
```

[↑ Back to docs](http2_c_docs.md)

### `become`

```
/* We need to accommodate the max number of streams with their window sizes on
 * the overall connection. Streams might become PAUSED which will block...
```

[↑ Back to docs](http2_c_docs.md)

### `been`

```
  if(via_h1_upgrade) {
    /* HTTP/1.1 Upgrade issued. H2 Settings have already been submitted
     * in the H1 request and we upgrade from there. Thi...
```

[↑ Back to docs](http2_c_docs.md)

### `before`

```
  if(*input_pending) {
    /* This happens before we have sent off a request and the connection is
       not in use by any other transfer, there shou...
```

[↑ Back to docs](http2_c_docs.md)

### `beginning`

```
     mostly to detect rubbish input fast(er). Also empty header name
     is just a rubbish too. We have to allow ":" at the beginning of
     the hea...
```

[↑ Back to docs](http2_c_docs.md)

### `being`

```
     * there is data left in our stream send buffer unwritten. This may
     * be due to the stream's HTTP/2 flow window being exhausted. */
    block...
```

[↑ Back to docs](http2_c_docs.md)

### `between`

```
 * Check the lower filters first and, if successful, peek at the socket
 * and distinguish between closed and data.
 */
```

[↑ Back to docs](http2_c_docs.md)

### `beyond`

```
      if(stream->push_headers_alloc > 1000) {
        /* this is beyond crazy many headers, bail out */
        failf(data_s, "Too many PUSH_PROMISE h...
```

[↑ Back to docs](http2_c_docs.md)

### `binlen`

```
    uint8_t binsettings[H2_BINSETTINGS_LEN];
    ssize_t binlen; /* length of the binsettings data */

```

[↑ Back to docs](http2_c_docs.md)

### `binsettings`

```

static ssize_t populate_binsettings(uint8_t *binsettings,
                                    struct Curl_easy *data)
```

[↑ Back to docs](http2_c_docs.md)

### `bits`

```
{
  unsigned char bits;

```

[↑ Back to docs](http2_c_docs.md)

### `blen`

```
  const unsigned char *buf;
  size_t blen;
  ssize_t rv;
```

[↑ Back to docs](http2_c_docs.md)

### `block`

```
/* We need to accommodate the max number of streams with their window sizes on
 * the overall connection. Streams might become PAUSED which will block...
```

[↑ Back to docs](http2_c_docs.md)

### `blocked`

```
 * received QUOTA in the connection window. If we run out of space, the server
 * is blocked from sending us any data. See #10988 for an issue with th...
```

[↑ Back to docs](http2_c_docs.md)

### `blocked_len`

```
  size_t resp_hds_len; /* amount of response header bytes in recvbuf */
  size_t upload_blocked_len;
  curl_off_t upload_left; /* number of request by...
```

[↑ Back to docs](http2_c_docs.md)

### `blocking`

```
                              struct Curl_easy *data,
                              bool blocking, bool *done)
{
```

[↑ Back to docs](http2_c_docs.md)

### `blocks`

```

  /* Send out our SETTINGS and ACKs and such. If that blocks, we
   * have it buffered and  can count this filter as being connected */
```

[↑ Back to docs](http2_c_docs.md)

### `body`

```
  BIT(close_handled); /* TRUE if stream closure is handled by libcurl */
  BIT(bodystarted);
  BIT(send_closed); /* transfer is done sending, we might...
```

[↑ Back to docs](http2_c_docs.md)

### `bodylen`

```
  const void *body = NULL;
  size_t nheader, bodylen, i;
  nghttp2_data_provider data_prd;
```

[↑ Back to docs](http2_c_docs.md)

### `bodystarted`

```
  BIT(close_handled); /* TRUE if stream closure is handled by libcurl */
  BIT(bodystarted);
  BIT(send_closed); /* transfer is done sending, we might...
```

[↑ Back to docs](http2_c_docs.md)

### `bool`

```
  if(ctx->h2) {
    bool flush_egress = FALSE;
    /* returns error if stream not known, which is fine here */
```

[↑ Back to docs](http2_c_docs.md)

### `break`

```
    if(Curl_bufq_is_empty(&ctx->inbufq)) {
      break;
    }
```

[↑ Back to docs](http2_c_docs.md)

### `buf`

```
#include "urldata.h"
#include "bufq.h"
#include "hash.h"
```

[↑ Back to docs](http2_c_docs.md)

### `bufc_pool`

```
  struct bufq outbufq;          /* network output */
  struct bufc_pool stream_bufcp; /* spares for stream buffers */
  struct dynbuf scratch;        ...
```

[↑ Back to docs](http2_c_docs.md)

### `buffer`

```

/* buffer dimensioning:
 * use 16K as chunk size, as that fits H2 DATA frames well */
```

[↑ Back to docs](http2_c_docs.md)

### `buffered`

```
  BIT(send_closed); /* transfer is done sending, we might have still
                       buffered data in stream->sendbuf to upload. */
};
```

[↑ Back to docs](http2_c_docs.md)

### `buffers`

```
  struct bufq outbufq;          /* network output */
  struct bufc_pool stream_bufcp; /* spares for stream buffers */
  struct dynbuf scratch;        ...
```

[↑ Back to docs](http2_c_docs.md)

### `buflen`

```
static ssize_t nw_in_reader(void *reader_ctx,
                              unsigned char *buf, size_t buflen,
                              CURLcode ...
```

[↑ Back to docs](http2_c_docs.md)

### `bufq`

```
#include "urldata.h"
#include "bufq.h"
#include "hash.h"
```

[↑ Back to docs](http2_c_docs.md)

### `bundle`

```
  conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
  conn->bundle->multiuse = BUNDLE_MULTIPLEX;
  Curl_multi_connchanged(data->mult...
```

[↑ Back to docs](http2_c_docs.md)

### `bursts`

```
     * Let's limit our stream window size around that, otherwise the server
     * will send in large bursts only. We make the window 50% larger to
  ...
```

[↑ Back to docs](http2_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_c_docs.md)

### `bytecount`

```
    failf(data, "HTTP/2 stream %u was reset", stream->id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP2;
    return -1;
```

[↑ Back to docs](http2_c_docs.md)

### `bytes`

```
  ivlen = populate_settings(iv, data);
  /* this returns number of bytes it wrote or a negative number on error. */
  return nghttp2_pack_settings_pay...
```

[↑ Back to docs](http2_c_docs.md)


## C

### `CF_CTRL_DATA_DETACH`

```
    break;
  case CF_CTRL_DATA_DETACH:
    http2_data_done(cf, data);
```

[↑ Back to docs](http2_c_docs.md)

### `CF_CTRL_DATA_DONE`

```
    break;
  case CF_CTRL_DATA_DONE_SEND:
    result = http2_data_done_send(cf, data);
```

[↑ Back to docs](http2_c_docs.md)

### `CF_CTRL_DATA_DONE_SEND`

```
    break;
  case CF_CTRL_DATA_DONE_SEND:
    result = http2_data_done_send(cf, data);
```

[↑ Back to docs](http2_c_docs.md)

### `CF_CTRL_DATA_PAUSE`

```
    break;
  case CF_CTRL_DATA_PAUSE:
    result = http2_data_pause(cf, data, (arg1 != 0));
```

[↑ Back to docs](http2_c_docs.md)

### `CF_CTRL_DATA_SETUP`

```
  switch(event) {
  case CF_CTRL_DATA_SETUP:
    break;
```

[↑ Back to docs](http2_c_docs.md)

### `CF_CTX_CALL_DATA`

```
/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](http2_c_docs.md)

### `CF_DATA_CURRENT`

```
  struct Curl_cfilter *cf = reader_ctx;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);

```

[↑ Back to docs](http2_c_docs.md)

### `CF_DATA_RESTORE`

```

  CF_DATA_RESTORE(cf, save);
  return nread;
```

[↑ Back to docs](http2_c_docs.md)

### `CF_DATA_SAVE`

```

  CF_DATA_SAVE(save, cf, data);

```

[↑ Back to docs](http2_c_docs.md)

### `CF_QUERY_MAX_CONCURRENT`

```
  switch(query) {
  case CF_QUERY_MAX_CONCURRENT:
    DEBUGASSERT(pres1);
```

[↑ Back to docs](http2_c_docs.md)

### `CF_QUERY_STREAM_ERROR`

```
    return CURLE_OK;
  case CF_QUERY_STREAM_ERROR: {
    struct h2_stream_ctx *stream = H2_STREAM_CTX(ctx, data);
```

[↑ Back to docs](http2_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
      return TRUE;
    if(cf->cft->flags & CF_TYPE_IP_CONNECT)
      return FALSE;
```

[↑ Back to docs](http2_c_docs.md)

### `CF_TYPE_MULTIPLEX`

```
  "HTTP/2",
  CF_TYPE_MULTIPLEX,
  CURL_LOG_LVL_NONE,
```

[↑ Back to docs](http2_c_docs.md)

### `CLIENTWRITE_HEADER`

```
                 Curl_dyn_len(&dbuf));
      *err = Curl_client_write(data, CLIENTWRITE_HEADER|CLIENTWRITE_TRAILER,
                               Cur...
```

[↑ Back to docs](http2_c_docs.md)

### `CLIENTWRITE_TRAILER`

```
                 Curl_dyn_len(&dbuf));
      *err = Curl_client_write(data, CLIENTWRITE_HEADER|CLIENTWRITE_TRAILER,
                               Cur...
```

[↑ Back to docs](http2_c_docs.md)

### `CLOSE`

```
      nghttp2_submit_rst_stream(ctx->h2, NGHTTP2_FLAG_NONE,
                                stream->id, NGHTTP2_STREAM_CLOSED);
      flush_egress = T...
```

[↑ Back to docs](http2_c_docs.md)

### `CLOSED`

```
      nghttp2_submit_rst_stream(ctx->h2, NGHTTP2_FLAG_NONE,
                                stream->id, NGHTTP2_STREAM_CLOSED);
      flush_egress = T...
```

[↑ Back to docs](http2_c_docs.md)

### `CONN_INUSE`

```
      /* the limit is what we have in use right now */
      effective_max = CONN_INUSE(cf->conn);
    }
```

[↑ Back to docs](http2_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_AGAIN`

```
    }
    else if(result != CURLE_AGAIN) {
      /* the read failed so let's say this is dead anyway */
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_FAILED_INIT`

```
      failf(data, "nghttp2 unexpectedly failed on pack_settings_payload");
      result = CURLE_FAILED_INIT;
      goto out;
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_HTTP2`

```
            nghttp2_strerror(rc), rc);
      result = CURLE_HTTP2;
      goto out;
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_HTTP2_STREAM`

```
          stream->error);
    *err = CURLE_HTTP2_STREAM;
    return -1;
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_OK`

```
    *pstream = stream;
    return CURLE_OK;
  }
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!stream)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
    failf(data, "HTTP/2 stream %u was reset", stream->id);
    *err = data->req.bytecount? CURLE_PARTIAL_FILE : CURLE_HTTP2;
    return -1;
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_RECV_ERROR`

```
            "%zd:%s", rv, nghttp2_strerror((int)rv));
      *err = CURLE_RECV_ERROR;
      return -1;
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_SEND_ERROR`

```
          nghttp2_strerror(rc), rc);
    return CURLE_SEND_ERROR;
  }
```

[↑ Back to docs](http2_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](http2_c_docs.md)

### `CURLH_PSEUDO`

```
              stream->status_code);
    result = Curl_headers_push(data_s, buffer, CURLH_PSEUDO);
    if(result)
```

[↑ Back to docs](http2_c_docs.md)

### `CURLINFO_HEADER_IN`

```
        break;
      Curl_debug(data, CURLINFO_HEADER_IN, Curl_dyn_ptr(&dbuf),
                 Curl_dyn_len(&dbuf));
```

[↑ Back to docs](http2_c_docs.md)

### `CURLMAX`

```
    curl_off_t n = (((data->set.max_recv_speed - 1) / H2_CHUNK_SIZE) + 1);
    n += CURLMAX((n/2), 1);
    if(n < (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SI...
```

[↑ Back to docs](http2_c_docs.md)

### `CURLMcode`

```
    struct curl_pushheaders heads;
    CURLMcode rc;
    CURLcode result;
```

[↑ Back to docs](http2_c_docs.md)

### `CURLU`

```
  const char *v;
  CURLUcode uc;
  char *url = NULL;
```

[↑ Back to docs](http2_c_docs.md)

### `CURLUPART_PATH`

```
  if(v) {
    uc = curl_url_set(u, CURLUPART_PATH, v, 0);
    if(uc) {
```

[↑ Back to docs](http2_c_docs.md)

### `CURLUPART_SCHEME`

```
  if(v) {
    uc = curl_url_set(u, CURLUPART_SCHEME, v, 0);
    if(uc) {
```

[↑ Back to docs](http2_c_docs.md)

### `CURLUPART_URL`

```

  uc = curl_url_get(u, CURLUPART_URL, &url, 0);
  if(uc)
```

[↑ Back to docs](http2_c_docs.md)

### `CURLUcode`

```
  const char *v;
  CURLUcode uc;
  char *url = NULL;
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_CSELECT_IN`

```
  (void)cf;
  bits = CURL_CSELECT_IN;
  if(!stream->send_closed &&
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_CSELECT_OUT`

```
     (stream->upload_left || stream->upload_blocked_len))
    bits |= CURL_CSELECT_OUT;
  if(data->state.select_bits != bits) {
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_DISABLE_PROXY`

```
     data->state.httpwant == CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE) {
#ifndef CURL_DISABLE_PROXY
    if(conn->bits.httpproxy && !conn->bits.tunnel_proxy...
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define nghttp2_session_callbacks_set_error_callback(x,y)
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  CURL_TRC_CF(data_s, cf, "[%d] req_body_read(len=%zu) left=%"
              CURL_FORMAT_CURL_OFF_T " -> %zd, %d",
              stream_id, length, st...
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE`

```
  if(!Curl_conn_is_http2(data, conn, sockindex) &&
     data->state.httpwant == CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE) {
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_LOG_LVL_NONE`

```
  CF_TYPE_MULTIPLEX,
  CURL_LOG_LVL_NONE,
  cf_h2_destroy,
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```
  Curl_bufq_initp(&ctx->outbufq, &ctx->stream_bufcp, H2_NW_SEND_CHUNKS, 0);
  Curl_dyn_init(&ctx->scratch, CURL_MAX_HTTP_HEADER);
  Curl_hash_offt_ini...
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_PUSH_`

```
  struct cf_h2_ctx *ctx = cf->ctx;
  int rv; /* one of the CURL_PUSH_* defines */

```

[↑ Back to docs](http2_c_docs.md)

### `CURL_PUSH_DENY`

```
      infof(data, "failed to duplicate handle");
      rv = CURL_PUSH_DENY; /* FAIL HARD */
      goto fail;
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_PUSH_ERROROUT`

```
    if(rv) {
      DEBUGASSERT((rv > CURL_PUSH_OK) && (rv <= CURL_PUSH_ERROROUT));
      /* denied, kill off the new handle again */
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_PUSH_OK`

```
    if(rv) {
      DEBUGASSERT((rv > CURL_PUSH_OK) && (rv <= CURL_PUSH_ERROROUT));
      /* denied, kill off the new handle again */
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_TRC_CF`

```
  if(data->state.select_bits != bits) {
    CURL_TRC_CF(data, cf, "[%d] DRAIN select_bits=%x",
                stream->id, bits);
```

[↑ Back to docs](http2_c_docs.md)

### `CURL_WANT_SEND`

```
  case NGHTTP2_WINDOW_UPDATE:
    if(CURL_WANT_SEND(data)) {
      drain_stream(cf, data, stream);
```

[↑ Back to docs](http2_c_docs.md)

### `CURLcode`

```

static CURLcode h2_progress_egress(struct Curl_cfilter *cf,
                                  struct Curl_easy *data);
```

[↑ Back to docs](http2_c_docs.md)

### `Call`

```

  /* Call the nghttp2 send loop and flush to write ALL buffered data,
   * headers and/or request body completely out to the network */
```

[↑ Back to docs](http2_c_docs.md)

### `Check`

```
 *
 * Check the lower filters first and, if successful, peek at the socket
 * and distinguish between closed and data.
```

[↑ Back to docs](http2_c_docs.md)

### `Connect`

```
  result = Curl_dyn_addf(req,
                         "Connection: Upgrade, HTTP2-Settings\r\n"
                         "Upgrade: %s\r\n"
```

[↑ Back to docs](http2_c_docs.md)

### `Connection`

```
  result = Curl_dyn_addf(req,
                         "Connection: Upgrade, HTTP2-Settings\r\n"
                         "Upgrade: %s\r\n"
```

[↑ Back to docs](http2_c_docs.md)

### `Copied`

```
    }
    infof(data, "Copied HTTP/2 data in stream buffer to connection buffer"
          " after upgrade: len=%zu", nread);
```

[↑ Back to docs](http2_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_c_docs.md)

### `Couldn`

```
  if(rc) {
    failf(data, "Couldn't initialize nghttp2 callbacks");
    goto out;
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_base64url_encode`

```

  result = Curl_base64url_encode((const char *)binsettings, (size_t)binlen,
                                 &base64, &blen);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufcp_free`

```
  Curl_bufq_free(&ctx->outbufq);
  Curl_bufcp_free(&ctx->stream_bufcp);
  Curl_dyn_free(&ctx->scratch);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufcp_init`

```
  DEBUGASSERT(!ctx->h2);
  Curl_bufcp_init(&ctx->stream_bufcp, H2_CHUNK_SIZE, H2_STREAM_POOL_SPARES);
  Curl_bufq_initp(&ctx->inbufq, &ctx->stream_buf...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_free`

```
  }
  Curl_bufq_free(&ctx->inbufq);
  Curl_bufq_free(&ctx->outbufq);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_initp`

```
  stream->id = -1;
  Curl_bufq_initp(&stream->sendbuf, &ctx->stream_bufcp,
                  H2_STREAM_SEND_CHUNKS, BUFQ_OPT_NONE);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_is_empty`

```
    Curl_bufq_skip(&ctx->inbufq, (size_t)rv);
    if(Curl_bufq_is_empty(&ctx->inbufq)) {
      break;
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_len`

```
      CURL_TRC_CF(data, cf, "process_pending_input: %zu bytes left "
                  "in connection buffer", Curl_bufq_len(&ctx->inbufq));
    }
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_pass`

```

  nwritten = Curl_bufq_pass(&ctx->outbufq, nw_out_writer, cf, &result);
  if(nwritten < 0) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_peek`

```

  while(Curl_bufq_peek(&ctx->inbufq, &buf, &blen)) {

```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_read`

```

  nread = Curl_bufq_read(&stream->sendbuf, buf, length, &result);
  if(nread < 0) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_sipn`

```

    nread = Curl_bufq_sipn(&ctx->inbufq, 0, nw_in_reader, cf, &result);
    if(nread < 0) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_skip`

```
    }
    Curl_bufq_skip(&ctx->inbufq, (size_t)rv);
    if(Curl_bufq_is_empty(&ctx->inbufq)) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_slurp`

```
    *input_pending = FALSE;
    nread = Curl_bufq_slurp(&ctx->inbufq, nw_in_reader, cf, &result);
    if(nread != -1) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_write`

```

  nwritten = Curl_bufq_write_pass(&ctx->outbufq, buf, blen,
                                  nw_out_writer, cf, &result);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_bufq_write_pass`

```

  nwritten = Curl_bufq_write_pass(&ctx->outbufq, buf, blen,
                                  nw_out_writer, cf, &result);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_nghttp2, ctx);
  if(result)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_cf_def_get_host`

```
  cf_h2_shutdown,
  Curl_cf_def_get_host,
  cf_h2_adjust_pollset,
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_cf_is_http2`

```

static bool Curl_cf_is_http2(struct Curl_cfilter *cf,
                             const struct Curl_easy *data)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_cfilter`

```

static CURLcode h2_progress_egress(struct Curl_cfilter *cf,
                                  struct Curl_easy *data);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_cft_nghttp2`

```

struct Curl_cftype Curl_cft_nghttp2 = {
  "HTTP/2",
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_nghttp2 = {
  "HTTP/2",
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_client_write`

```
                 Curl_dyn_len(&dbuf));
      *err = Curl_client_write(data, CLIENTWRITE_HEADER|CLIENTWRITE_TRAILER,
                               Cur...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_close`

```
  http2_data_done(cf, newhandle);
  (void)Curl_close(&newhandle);
}
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_cf_add`

```
  ctx = NULL;
  Curl_conn_cf_add(data, conn, sockindex, cf);
  result = cf_h2_ctx_init(cf, data, via_h1_upgrade);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_cf_connect`

```
  if(!cf->next->connected) {
    result = Curl_conn_cf_connect(cf->next, data, blocking, done);
    if(result || !*done)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_cf_get_socket`

```

  sock = Curl_conn_cf_get_socket(cf, data);
  Curl_pollset_check(data, ps, sock, &want_recv, &want_send);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_cf_insert_after`

```
  ctx = NULL;
  Curl_conn_cf_insert_after(cf, cf_h2);
  result = cf_h2_ctx_init(cf_h2, data, via_h1_upgrade);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_cf_recv`

```

  return Curl_conn_cf_recv(cf->next, data, (char *)buf, buflen, err);
}
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_cf_send`

```
  if(data) {
    ssize_t nwritten = Curl_conn_cf_send(cf->next, data,
                                         (const char *)buf, buflen, err);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_get_stream_error`

```
  if(Curl_conn_is_http2(data, data->conn, FIRSTSOCKET)) {
    int err = Curl_conn_get_stream_error(data, data->conn, FIRSTSOCKET);
    return (err == ...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_conn_is_http2`

```

bool Curl_conn_is_http2(const struct Curl_easy *data,
                        const struct connectdata *conn,
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_data_priority`

```
{
  struct Curl_data_priority *prio = &data->set.priority;
  struct h2_stream_ctx *depstream = H2_STREAM_CTX(ctx, prio->parent);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_debug`

```
        break;
      Curl_debug(data, CURLINFO_HEADER_IN, Curl_dyn_ptr(&dbuf),
                 Curl_dyn_len(&dbuf));
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dyn_addf`

```

  result = Curl_dyn_addf(req,
                         "Connection: Upgrade, HTTP2-Settings\r\n"
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dyn_addn`

```
    Curl_dyn_reset(&ctx->scratch);
    result = Curl_dyn_addn(&ctx->scratch, STRCONST("HTTP/2 "));
    if(!result)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dyn_free`

```
  Curl_bufcp_free(&ctx->stream_bufcp);
  Curl_dyn_free(&ctx->scratch);
  Curl_hash_clean(&ctx->streams);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dyn_init`

```
  Curl_bufq_initp(&ctx->outbufq, &ctx->stream_bufcp, H2_NW_SEND_CHUNKS, 0);
  Curl_dyn_init(&ctx->scratch, CURL_MAX_HTTP_HEADER);
  Curl_hash_offt_ini...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dyn_len`

```
      h2_xfer_write_resp_hd(cf, data_s, stream, Curl_dyn_ptr(&ctx->scratch),
                            Curl_dyn_len(&ctx->scratch), FALSE);
    if(r...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dyn_ptr`

```
    if(!result)
      h2_xfer_write_resp_hd(cf, data_s, stream, Curl_dyn_ptr(&ctx->scratch),
                            Curl_dyn_len(&ctx->scratch), ...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dyn_reset`

```
      return NGHTTP2_ERR_CALLBACK_FAILURE;
    Curl_dyn_reset(&ctx->scratch);
    result = Curl_dyn_addn(&ctx->scratch, STRCONST("HTTP/2 "));
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dynhds_add`

```
                stream->id, (int)namelen, name, (int)valuelen, value);
    result = Curl_dynhds_add(&stream->resp_trailers,
                          ...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dynhds_count`

```

  if(Curl_dynhds_count(&stream->resp_trailers)) {
    struct dynhds_entry *e;
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dynhds_free`

```
  Curl_h1_req_parse_free(&stream->h1);
  Curl_dynhds_free(&stream->resp_trailers);
  free_push_headers(stream);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dynhds_getn`

```
    for(i = 0; i < Curl_dynhds_count(&stream->resp_trailers); ++i) {
      e = Curl_dynhds_getn(&stream->resp_trailers, i);
      if(!e)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dynhds_init`

```
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&stream->resp_trailers, 0, DYN_HTTP_REQUEST);
  stream->resp_...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_dynhds_to_nva`

```

  nva = Curl_dynhds_to_nva(&h2_headers, &nheader);
  if(!nva) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_easy`

```
static size_t populate_settings(nghttp2_settings_entry *iv,
                                struct Curl_easy *data)
{
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_expire`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_h1_req_parse_free`

```
  Curl_bufq_free(&stream->sendbuf);
  Curl_h1_req_parse_free(&stream->h1);
  Curl_dynhds_free(&stream->resp_trailers);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_h1_req_parse_init`

```
                  H2_STREAM_SEND_CHUNKS, BUFQ_OPT_NONE);
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&str...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_h1_req_parse_read`

```

  nwritten = Curl_h1_req_parse_read(&stream->h1, buf, len, NULL, 0, err);
  if(nwritten < 0)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_h2_http_1_1_error`

```
   CURLE_HTTP2_STREAM error! */
bool Curl_h2_http_1_1_error(struct Curl_easy *data)
{
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_hash`

```

  struct Curl_hash streams; /* hash of `data->id` to `h2_stream_ctx` */
  size_t drain_total; /* sum of all stream's UrlState drain */
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_hash_clean`

```
  Curl_dyn_free(&ctx->scratch);
  Curl_hash_clean(&ctx->streams);
  Curl_hash_destroy(&ctx->streams);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_hash_destroy`

```
  Curl_hash_clean(&ctx->streams);
  Curl_hash_destroy(&ctx->streams);
  memset(ctx, 0, sizeof(*ctx));
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_hash_offt_get`

```
#define H2_STREAM_CTX(ctx,data)   ((struct h2_stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))

```

[↑ Back to docs](http2_c_docs.md)

### `Curl_hash_offt_init`

```
  Curl_dyn_init(&ctx->scratch, CURL_MAX_HTTP_HEADER);
  Curl_hash_offt_init(&ctx->streams, 63, h2_stream_hash_free);
  ctx->remote_max_sid = 214748364...
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_hash_offt_remove`

```

  Curl_hash_offt_remove(&ctx->streams, data->id);
}
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_hash_offt_set`

```

  if(!Curl_hash_offt_set(&ctx->streams, data->id, stream)) {
    h2_stream_ctx_free(stream);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_headers_push`

```
              stream->status_code);
    result = Curl_headers_push(data_s, buffer, CURLH_PSEUDO);
    if(result)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http2_may_switch`

```

bool Curl_http2_may_switch(struct Curl_easy *data,
                           struct connectdata *conn,
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http2_request_upgrade`

```
 */
CURLcode Curl_http2_request_upgrade(struct dynbuf *req,
                                    struct Curl_easy *data)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http2_switch`

```

CURLcode Curl_http2_switch(struct Curl_easy *data,
                           struct connectdata *conn, int sockindex)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http2_switch_at`

```

CURLcode Curl_http2_switch_at(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http2_upgrade`

```

CURLcode Curl_http2_upgrade(struct Curl_easy *data,
                            struct connectdata *conn, int sockindex,
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http2_ver`

```
 */
void Curl_http2_ver(char *p, size_t len)
{
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http_decode_status`

```
    char buffer[32];
    result = Curl_http_decode_status(&stream->status_code,
                                     (const char *)value, valuelen);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_http_req_to_h2`

```

  *err = Curl_http_req_to_h2(&h2_headers, stream->h1.req, data);
  if(*err) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_multi_add_perform`

```
       state with the given connection !*/
    rc = Curl_multi_add_perform(data->multi, newhandle, cf->conn);
    if(rc) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_multi_connchanged`

```
                      ctx->max_concurrent_streams);
          Curl_multi_connchanged(data->multi);
        }
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_multi_max_concurrent_streams`

```
  iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
  iv[0].value = Curl_multi_max_concurrent_streams(data->multi);

```

[↑ Back to docs](http2_c_docs.md)

### `Curl_pollset_check`

```
  sock = Curl_conn_cf_get_socket(cf, data);
  Curl_pollset_check(data, ps, sock, &want_recv, &want_send);
  if(want_recv || want_send) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_pollset_set`

```

    Curl_pollset_set(data, ps, sock, want_recv, want_send);
    CF_DATA_RESTORE(cf, save);
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_retry_request`

```
    data->state.refused_stream = TRUE;
    *err = CURLE_RECV_ERROR; /* trigger Curl_retry_request() later */
    return -1;
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_safefree`

```
    free(stream->push_headers[i]);
  Curl_safefree(stream->push_headers);
  stream->push_headers_used = 0;
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_set_in_callback`

```

    Curl_set_in_callback(data, true);
    rv = data->multi->push_cb(data, newhandle,
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_trc_cf_is_verbose`

```
  DEBUGASSERT(data);
  if(data && Curl_trc_cf_is_verbose(cf, data)) {
    char buffer[256];
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_trc_is_verbose`

```
#define MAX_ACC 60000  /* <64KB to account for some overhead */
  if(Curl_trc_is_verbose(data)) {
    size_t acc = 0;
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_url_set_authority`

```
  if(v) {
    uc = Curl_url_set_authority(u, v);
    if(uc) {
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_xfer_write_resp`

```
  if(!stream->xfer_result) {
    stream->xfer_result = Curl_xfer_write_resp_hd(data, buf, blen, eos);
    if(stream->xfer_result)
```

[↑ Back to docs](http2_c_docs.md)

### `Curl_xfer_write_resp_hd`

```
  if(!stream->xfer_result) {
    stream->xfer_result = Curl_xfer_write_resp_hd(data, buf, blen, eos);
    if(stream->xfer_result)
```

[↑ Back to docs](http2_c_docs.md)

### `c_exhaust`

```
    struct h2_stream_ctx *stream = H2_STREAM_CTX(ctx, data);
    bool c_exhaust, s_exhaust;

```

[↑ Back to docs](http2_c_docs.md)

### `call`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define nghttp2_session_callbacks_set_error_callback(x,y)
#endif
```

[↑ Back to docs](http2_c_docs.md)

### `call_data`

```
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;

```

[↑ Back to docs](http2_c_docs.md)

### `callback`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define nghttp2_session_callbacks_set_error_callback(x,y)
#endif
```

[↑ Back to docs](http2_c_docs.md)

### `callbacks`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define nghttp2_session_callbacks_set_error_callback(x,y)
#endif
```

[↑ Back to docs](http2_c_docs.md)

### `called`

```
      stream->upload_left = Curl_bufq_len(&stream->sendbuf);
      /* resume sending here to trigger the callback to get called again so
         that...
```

[↑ Back to docs](http2_c_docs.md)

### `calling`

```
     * (unlikely) or the transfer has been done, cleaned up its resources, but
     * a read() is called anyway. It is not clear what the calling sequ...
```

[↑ Back to docs](http2_c_docs.md)

### `calloc`

```
  (void)ctx;
  stream = calloc(1, sizeof(*stream));
  if(!stream)
```

[↑ Back to docs](http2_c_docs.md)

### `can`

```
 * The server may send us data at any point (e.g. PING frames). Therefore,
 * we cannot assume that an HTTP/2 socket is dead just because it is readab...
```

[↑ Back to docs](http2_c_docs.md)

### `cannot`

```
 * The server may send us data at any point (e.g. PING frames). Therefore,
 * we cannot assume that an HTTP/2 socket is dead just because it is readab...
```

[↑ Back to docs](http2_c_docs.md)

### `case`

```
#include "curl_base64.h"
#include "strcase.h"
#include "multiif.h"
```

[↑ Back to docs](http2_c_docs.md)

### `cause`

```
 * The server may send us data at any point (e.g. PING frames). Therefore,
 * we cannot assume that an HTTP/2 socket is dead just because it is readab...
```

[↑ Back to docs](http2_c_docs.md)

### `cbs`

```
static int h2_client_new(struct Curl_cfilter *cf,
                         nghttp2_session_callbacks *cbs)
{
```

[↑ Back to docs](http2_c_docs.md)

### `cf_call_data`

```
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;

```

[↑ Back to docs](http2_c_docs.md)

### `cf_connect`

```
  if(!cf->next->connected) {
    result = Curl_conn_cf_connect(cf->next, data, blocking, done);
    if(result || !*done)
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2`

```

struct cf_h2_ctx {
  nghttp2_session *h2;
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_adjust_pollset`

```

static void cf_h2_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_close`

```

static void cf_h2_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_cntrl`

```

static CURLcode cf_h2_cntrl(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_connect`

```

static CURLcode cf_h2_connect(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_ctx`

```

struct cf_h2_ctx {
  nghttp2_session *h2;
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_ctx_clear`

```

static void cf_h2_ctx_clear(struct cf_h2_ctx *ctx)
{
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_ctx_free`

```

static void cf_h2_ctx_free(struct cf_h2_ctx *ctx)
{
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_ctx_init`

```
 */
static CURLcode cf_h2_ctx_init(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_data_pending`

```

static bool cf_h2_data_pending(struct Curl_cfilter *cf,
                               const struct Curl_easy *data)
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_destroy`

```

static void cf_h2_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_is_alive`

```

static bool cf_h2_is_alive(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_keep_alive`

```

static CURLcode cf_h2_keep_alive(struct Curl_cfilter *cf,
                                 struct Curl_easy *data)
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_query`

```

static CURLcode cf_h2_query(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_recv`

```

static ssize_t cf_h2_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                          char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_send`

```

static ssize_t cf_h2_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const void *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](http2_c_docs.md)

### `cf_h2_shutdown`

```

static CURLcode cf_h2_shutdown(struct Curl_cfilter *cf,
                               struct Curl_easy *data, bool *done)
```

[↑ Back to docs](http2_c_docs.md)

### `cf_recv`

```

  return Curl_conn_cf_recv(cf->next, data, (char *)buf, buflen, err);
}
```

[↑ Back to docs](http2_c_docs.md)

### `cf_send`

```
  if(data) {
    ssize_t nwritten = Curl_conn_cf_send(cf->next, data,
                                         (const char *)buf, buflen, err);
```

[↑ Back to docs](http2_c_docs.md)

### `cfilter`

```
#include "urlapi-int.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](http2_c_docs.md)

### `cfilters`

```
#include "urlapi-int.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](http2_c_docs.md)

### `cft`

```
  *input_pending = FALSE;
  if(!cf->next || !cf->next->cft->is_alive(cf->next, data, input_pending))
    return FALSE;
```

[↑ Back to docs](http2_c_docs.md)

### `change`

```
        if(data && max_conn != ctx->max_concurrent_streams) {
          /* only signal change if the value actually changed */
          CURL_TRC_CF(d...
```

[↑ Back to docs](http2_c_docs.md)

### `changed`

```
        if(data && max_conn != ctx->max_concurrent_streams) {
          /* only signal change if the value actually changed */
          CURL_TRC_CF(d...
```

[↑ Back to docs](http2_c_docs.md)

### `char`

```

  char **push_headers;       /* allocated array */
  size_t push_headers_used;  /* number of entries filled in */
```

[↑ Back to docs](http2_c_docs.md)

### `check`

```

  if(nghttp2_session_check_request_allowed(ctx->h2) == 0) {
    /* No more requests are allowed in the current session, so
```

[↑ Back to docs](http2_c_docs.md)

### `chunk`

```
/* buffer dimensioning:
 * use 16K as chunk size, as that fits H2 DATA frames well */
#define H2_CHUNK_SIZE           (16 * 1024)
```

[↑ Back to docs](http2_c_docs.md)

### `chunks`

```
#define H2_NW_SEND_CHUNKS       1
/* stream recv/send chunks are a result of window / chunk sizes */
#define H2_STREAM_RECV_CHUNKS   (H2_STREAM_WINDOW...
```

[↑ Back to docs](http2_c_docs.md)

### `cleaned`

```
    /* Abnormal call sequence: either this transfer has never opened a stream
     * (unlikely) or the transfer has been done, cleaned up its resource...
```

[↑ Back to docs](http2_c_docs.md)

### `cleanly`

```
    }
    failf(data, "HTTP/2 stream %u was not closed cleanly: %s (err %u)",
          stream->id, nghttp2_http2_strerror(stream->error),
```

[↑ Back to docs](http2_c_docs.md)

### `clear`

```
  nghttp2_session *h2;
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;
```

[↑ Back to docs](http2_c_docs.md)

### `cleared`

```
  nghttp2_session *h2;
  /* The easy handle used in the current filter call, cleared at return */
  struct cf_call_data call_data;
```

[↑ Back to docs](http2_c_docs.md)

### `client`

```

static int h2_client_new(struct Curl_cfilter *cf,
                         nghttp2_session_callbacks *cbs)
```

[↑ Back to docs](http2_c_docs.md)

### `clone`

```
    CURLcode result;
    /* clone the parent */
    struct Curl_easy *newhandle = h2_duphandle(cf, data);
```

[↑ Back to docs](http2_c_docs.md)

### `close`

```
/* keep smaller stream upload buffer (default h2 window size) to have
 * our progress bars and "upload done" reporting closer to reality */
#define H2...
```

[↑ Back to docs](http2_c_docs.md)

### `close_handled`

```
  BIT(reset);  /* TRUE on stream reset */
  BIT(close_handled); /* TRUE if stream closure is handled by libcurl */
  BIT(bodystarted);
```

[↑ Back to docs](http2_c_docs.md)

### `closed`

```
  int32_t local_max_sid;        /* max id processed by us */
  BIT(conn_closed);
  BIT(rcvd_goaway);
```

[↑ Back to docs](http2_c_docs.md)

### `closer`

```
/* keep smaller stream upload buffer (default h2 window size) to have
 * our progress bars and "upload done" reporting closer to reality */
#define H2...
```

[↑ Back to docs](http2_c_docs.md)

### `closure`

```
  BIT(reset);  /* TRUE on stream reset */
  BIT(close_handled); /* TRUE if stream closure is handled by libcurl */
  BIT(bodystarted);
```

[↑ Back to docs](http2_c_docs.md)

### `code`

```
  uint32_t max_concurrent_streams;
  uint32_t goaway_error;        /* goaway error code from server */
  int32_t remote_max_sid;       /* max id proce...
```

[↑ Back to docs](http2_c_docs.md)

### `colon`

```
    if(!strncmp(header, stream->push_headers[i], len)) {
      /* sub-match, make sure that it is followed by a colon */
      if(stream->push_headers...
```

[↑ Back to docs](http2_c_docs.md)

### `comes`

```
  /* Store received PUSH_PROMISE headers to be used when the subsequent
     PUSH_PROMISE callback comes */
  if(frame->hd.type == NGHTTP2_PUSH_PROMIS...
```

[↑ Back to docs](http2_c_docs.md)

### `compiled`

```

/* Satisfy external references even if http2 is not compiled in. */
#include <curl/curl.h>
```

[↑ Back to docs](http2_c_docs.md)

### `complete`

```
  int32_t id; /* HTTP/2 protocol identifier for stream */
  BIT(resp_hds_complete); /* we have a complete, final response */
  BIT(closed); /* TRUE on...
```

[↑ Back to docs](http2_c_docs.md)

### `completely`

```
  /* Call the nghttp2 send loop and flush to write ALL buffered data,
   * headers and/or request body completely out to the network */
  result = h2_...
```

[↑ Back to docs](http2_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "rand.h"
```

[↑ Back to docs](http2_c_docs.md)

### `conn_closed`

```
  int32_t local_max_sid;        /* max id processed by us */
  BIT(conn_closed);
  BIT(rcvd_goaway);
```

[↑ Back to docs](http2_c_docs.md)

### `connclose`

```
       identifiers has been reached. */
    connclose(cf->conn, "http/2: No new requests allowed");
  }
```

[↑ Back to docs](http2_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "rand.h"
```

[↑ Back to docs](http2_c_docs.md)

### `connectdata`

```
                                  struct Curl_easy *data,
                                  struct connectdata *conn,
                                ...
```

[↑ Back to docs](http2_c_docs.md)

### `connected`

```

  if(cf->connected) {
    *done = TRUE;
```

[↑ Back to docs](http2_c_docs.md)

### `connection`

```
/* We need to accommodate the max number of streams with their window sizes on
 * the overall connection. Streams might become PAUSED which will block...
```

[↑ Back to docs](http2_c_docs.md)

### `connection_id`

```
          "or already cleared", (ssize_t)data->id,
          (ssize_t)cf->conn->connection_id);
    *err = CURLE_HTTP2;
```

[↑ Back to docs](http2_c_docs.md)

### `considered`

```
      if(h2_process_pending_input(cf, data, &result) < 0)
        /* immediate error, considered dead */
        alive = FALSE;
```

[↑ Back to docs](http2_c_docs.md)

### `const`

```
static ssize_t nw_out_writer(void *writer_ctx,
                             const unsigned char *buf, size_t buflen,
                             CURL...
```

[↑ Back to docs](http2_c_docs.md)

### `consumed`

```
                stream_id);
    /* consumed explicitly as no one will read it */
    nghttp2_session_consume(session, stream_id, len);
```

[↑ Back to docs](http2_c_docs.md)

### `contents`

```

/* We pass a pointer to this struct in the push callback, but the contents of
   the struct are hidden from the user. */
```

[↑ Back to docs](http2_c_docs.md)

### `context`

```
/*
 * Initialize the cfilter context
 */
```

[↑ Back to docs](http2_c_docs.md)

### `continue`

```
      if(stream->push_headers[i][len] != ':')
        continue;
      return &stream->push_headers[i][len + 1];
```

[↑ Back to docs](http2_c_docs.md)

### `control`

```
     * the actual amount of DATA consumed to the H2 session, so
     * that it adjusts stream flow control */
    if(stream->resp_hds_len >= data_cons...
```

[↑ Back to docs](http2_c_docs.md)

### `convert`

```
     received, and this is not pseudo-header field . */
  /* convert to an HTTP1-style header */
  Curl_dyn_reset(&ctx->scratch);
```

[↑ Back to docs](http2_c_docs.md)

### `copied`

```
     * inbufq. */
    ssize_t copied;

```

[↑ Back to docs](http2_c_docs.md)


## D

### `DATA`

```
/* buffer dimensioning:
 * use 16K as chunk size, as that fits H2 DATA frames well */
#define H2_CHUNK_SIZE           (16 * 1024)
```

[↑ Back to docs](http2_c_docs.md)

### `DATA_DONE`

```
      /* RST_STREAM */
      CURL_TRC_CF(data, cf, "[%d] premature DATA_DONE, RST stream",
                  stream->id);
```

[↑ Back to docs](http2_c_docs.md)

### `DEBUGASSERT`

```
{
  DEBUGASSERT(stream);
  h2_stream_ctx_free((struct h2_stream_ctx *)stream);
```

[↑ Back to docs](http2_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
    {
```

[↑ Back to docs](http2_c_docs.md)

### `DEBUGF`

```
    }
    DEBUGF(infof(data, "Set HTTP/2 window size to %u for stream %u",
                 window, stream->id));
```

[↑ Back to docs](http2_c_docs.md)

### `DEFAULT_MAX_CONCURRENT_STREAMS`

```
  }
  ctx->max_concurrent_streams = DEFAULT_MAX_CONCURRENT_STREAMS;

```

[↑ Back to docs](http2_c_docs.md)

### `DETACH`

```
     * been freed be libcurl. This points to a code path that does not
     * trigger DONE or DETACH events as it must. */
    CURL_TRC_CF(call_data, ...
```

[↑ Back to docs](http2_c_docs.md)

### `DONE`

```
      /* RST_STREAM */
      CURL_TRC_CF(data, cf, "[%d] premature DATA_DONE, RST stream",
                  stream->id);
```

[↑ Back to docs](http2_c_docs.md)

### `DRAIN`

```
  if(data->state.select_bits != bits) {
    CURL_TRC_CF(data, cf, "[%d] DRAIN select_bits=%x",
                stream->id, bits);
```

[↑ Back to docs](http2_c_docs.md)

### `DYN_HTTP_REQUEST`

```
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&stream->resp_trailers, 0, DYN_HTTP_REQUEST);
  stream->resp_...
```

[↑ Back to docs](http2_c_docs.md)

### `DYN_TRAILERS`

```
    *err = CURLE_OK;
    Curl_dyn_init(&dbuf, DYN_TRAILERS);
    for(i = 0; i < Curl_dynhds_count(&stream->resp_trailers); ++i) {
```

[↑ Back to docs](http2_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_c_docs.md)

### `Data`

```
       in the pipeline. Silently ignore. */
    CURL_TRC_CF(CF_DATA_CURRENT(cf), cf, "[%d] Data for unknown",
                stream_id);
```

[↑ Back to docs](http2_c_docs.md)

### `Did`

```
      if(len < stream->upload_blocked_len) {
        /* Did we get called again with a smaller `len`? This should not
         * happen. We are not pr...
```

[↑ Back to docs](http2_c_docs.md)

### `Disable`

```
      /* TODO: this assertion triggers in OSSFuzz runs and it is not
       * clear why. Disable for now to let OSSFuzz continue its tests. */
      D...
```

[↑ Back to docs](http2_c_docs.md)


## E

### `EAGAIN`

```
    if(result == CURLE_AGAIN) {
      CURL_TRC_CF(data, cf, "flush nw send buffer(%zu) -> EAGAIN",
                  Curl_bufq_len(&ctx->outbufq));
```

[↑ Back to docs](http2_c_docs.md)

### `EAGAINed`

```
      /* the data in `buf` has already been submitted or added to the
       * buffers, but have been EAGAINed on the last invocation. */
      /* TOD...
```

[↑ Back to docs](http2_c_docs.md)

### `ENABLE_PUSH`

```

  iv[2].settings_id = NGHTTP2_SETTINGS_ENABLE_PUSH;
  iv[2].value = data->multi->push_cb != NULL;
```

[↑ Back to docs](http2_c_docs.md)

### `EOF`

```
  if(stream->upload_left == 0)
    *data_flags = NGHTTP2_DATA_FLAG_EOF;
  else if(nread == 0)
```

[↑ Back to docs](http2_c_docs.md)

### `ERR`

```
  stream->close_handled = FALSE;
  stream->error = NGHTTP2_NO_ERROR;
  stream->local_window_size = H2_STREAM_WINDOW_SIZE;
```

[↑ Back to docs](http2_c_docs.md)

### `EXPIRE_RUN_NOW`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](http2_c_docs.md)


## F

### `FAIL`

```
      failf(data, "nghttp2 unexpectedly failed on pack_settings_payload");
      result = CURLE_FAILED_INIT;
      goto out;
```

[↑ Back to docs](http2_c_docs.md)

### `FALSE`

```
  stream->resp_hds_len = 0;
  stream->bodystarted = FALSE;
  stream->status_code = -1;
```

[↑ Back to docs](http2_c_docs.md)

### `FIRSTSOCKET`

```
{
  if(Curl_conn_is_http2(data, data->conn, FIRSTSOCKET)) {
    int err = Curl_conn_get_stream_error(data, data->conn, FIRSTSOCKET);
```

[↑ Back to docs](http2_c_docs.md)

### `FRAME`

```
      return msnprintf(buffer, blen,
                       "FRAME[DATA, len=%d, eos=%d, padlen=%d]",
                       (int)frame->hd.length,
```

[↑ Back to docs](http2_c_docs.md)

### `Failed`

```
    }
    failf(data, "Failed sending HTTP2 data");
    return NGHTTP2_ERR_CALLBACK_FAILURE;
```

[↑ Back to docs](http2_c_docs.md)

### `Flush`

```
 * info.
 * Flush any out data pending in the network buffer.
 */
```

[↑ Back to docs](http2_c_docs.md)

### `Fuzzing`

```
    /* nghttp2 guarantees that :status is received, and we store it to
       stream->status_code. Fuzzing has proven this can still be reached
      ...
```

[↑ Back to docs](http2_c_docs.md)


## G

### `GOAWAY`

```
       the connection may not be reused. This is set when a
       GOAWAY frame has been received or when the limit of stream
       identifiers has b...
```

[↑ Back to docs](http2_c_docs.md)

### `GOOD`

```
     detect rubbish input fast(er). */
  if(!h || !GOOD_EASY_HANDLE(h->data))
    return NULL;
```

[↑ Back to docs](http2_c_docs.md)

### `GOOD_EASY_HANDLE`

```
     detect rubbish input fast(er). */
  if(!h || !GOOD_EASY_HANDLE(h->data))
    return NULL;
```

[↑ Back to docs](http2_c_docs.md)

### `Got`

```
    /* ask the application */
    CURL_TRC_CF(data, cf, "Got PUSH_PROMISE, ask application");

```

[↑ Back to docs](http2_c_docs.md)


## H

### `H1_PARSE_DEFAULT_MAX_LINE_LEN`

```
                  H2_STREAM_SEND_CHUNKS, BUFQ_OPT_NONE);
  Curl_h1_req_parse_init(&stream->h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&str...
```

[↑ Back to docs](http2_c_docs.md)

### `H2_BINSETTINGS_LEN`

```
#define H2_SETTINGS_IV_LEN  3
#define H2_BINSETTINGS_LEN 80

```

[↑ Back to docs](http2_c_docs.md)

### `H2_CHUNK_SIZE`

```
 * use 16K as chunk size, as that fits H2 DATA frames well */
#define H2_CHUNK_SIZE           (16 * 1024)
/* this is how much we want "in flight" for ...
```

[↑ Back to docs](http2_c_docs.md)

### `H2_NW_RECV_CHUNKS`

```
/* on receiving from TLS, we prep for holding a full stream window */
#define H2_NW_RECV_CHUNKS       (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SIZE)
/* on se...
```

[↑ Back to docs](http2_c_docs.md)

### `H2_NW_SEND_CHUNKS`

```
/* on send into TLS, we just want to accumulate small frames */
#define H2_NW_SEND_CHUNKS       1
/* stream recv/send chunks are a result of window / ...
```

[↑ Back to docs](http2_c_docs.md)

### `H2_SETTINGS_IV_LEN`

```

#define H2_SETTINGS_IV_LEN  3
#define H2_BINSETTINGS_LEN 80
```

[↑ Back to docs](http2_c_docs.md)

### `H2_STREAM_CTX`

```

#define H2_STREAM_CTX(ctx,data)   ((struct h2_stream_ctx *)(\
            data? Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
```

[↑ Back to docs](http2_c_docs.md)

### `H2_STREAM_POOL_SPARES`

```
/* spare chunks we keep for a full window */
#define H2_STREAM_POOL_SPARES   (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SIZE)

```

[↑ Back to docs](http2_c_docs.md)

### `H2_STREAM_RECV_CHUNKS`

```
/* stream recv/send chunks are a result of window / chunk sizes */
#define H2_STREAM_RECV_CHUNKS   (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SIZE)
/* keep sma...
```

[↑ Back to docs](http2_c_docs.md)

### `H2_STREAM_SEND_CHUNKS`

```
 * our progress bars and "upload done" reporting closer to reality */
#define H2_STREAM_SEND_CHUNKS   ((64 * 1024) / H2_CHUNK_SIZE)
/* spare chunks we...
```

[↑ Back to docs](http2_c_docs.md)

### `H2_STREAM_WINDOW_SIZE`

```
/* this is how much we want "in flight" for a stream */
#define H2_STREAM_WINDOW_SIZE   (10 * 1024 * 1024)
/* on receiving from TLS, we prep for holdi...
```

[↑ Back to docs](http2_c_docs.md)

### `HARD`

```
      infof(data, "failed to duplicate handle");
      rv = CURL_PUSH_DENY; /* FAIL HARD */
      goto fail;
```

[↑ Back to docs](http2_c_docs.md)

### `HEADERS`

```
    break;
  case NGHTTP2_HEADERS:
    if(stream->bodystarted) {
```

[↑ Back to docs](http2_c_docs.md)

### `HOLD`

```
        }
        /* Since the initial stream window is 64K, a request might be on HOLD,
         * due to exhaustion. The (initial) SETTINGS may anno...
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP`

```

#ifdef USE_NGHTTP2
#include <stdint.h>
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP1`

```
     received, and this is not pseudo-header field . */
  /* convert to an HTTP1-style header */
  Curl_dyn_reset(&ctx->scratch);
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP2`

```

#ifdef USE_NGHTTP2
#include <stdint.h>
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP2_HUGE_WINDOW_SIZE`

```
 * is blocked from sending us any data. See #10988 for an issue with this. */
#define HTTP2_HUGE_WINDOW_SIZE (100 * H2_STREAM_WINDOW_SIZE)

```

[↑ Back to docs](http2_c_docs.md)

### `HTTPREQ_HEAD`

```
    rc = nghttp2_session_upgrade2(ctx->h2, binsettings, (size_t)binlen,
                                  data->state.httpreq == HTTPREQ_HEAD,
       ...
```

[↑ Back to docs](http2_c_docs.md)

### `HTTPREQ_POST`

```
  switch(data->state.httpreq) {
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
```

[↑ Back to docs](http2_c_docs.md)

### `HTTPREQ_POST_FORM`

```
  case HTTPREQ_POST:
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
```

[↑ Back to docs](http2_c_docs.md)

### `HTTPREQ_POST_MIME`

```
  case HTTPREQ_POST_FORM:
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
```

[↑ Back to docs](http2_c_docs.md)

### `HTTPREQ_PUT`

```
  case HTTPREQ_POST_MIME:
  case HTTPREQ_PUT:
    if(data->state.infilesize != -1)
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP_PSEUDO_AUTHORITY`

```

  v = curl_pushheader_byname(hp, HTTP_PSEUDO_AUTHORITY);
  if(v) {
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP_PSEUDO_PATH`

```

  v = curl_pushheader_byname(hp, HTTP_PSEUDO_PATH);
  if(v) {
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP_PSEUDO_SCHEME`

```

  v = curl_pushheader_byname(hp, HTTP_PSEUDO_SCHEME);
  if(v) {
```

[↑ Back to docs](http2_c_docs.md)

### `HTTP_PSEUDO_STATUS`

```

  if(namelen == sizeof(HTTP_PSEUDO_STATUS) - 1 &&
     memcmp(HTTP_PSEUDO_STATUS, name, namelen) == 0) {
```

[↑ Back to docs](http2_c_docs.md)

### `Here`

```
/*
 * The implementation of nghttp2_send_callback type. Here we write |data| with
 * size |length| to the network and return the number of bytes actua...
```

[↑ Back to docs](http2_c_docs.md)

### `How`

```

/* How to access `call_data` from a cf_h2 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](http2_c_docs.md)

### `However`

```
      /* We would like to abort here and stop processing, so that
       * the transfer loop can handle the data/close here. However,
       * this ma...
```

[↑ Back to docs](http2_c_docs.md)


## I

### `INT_MAX`

```
    if(n < (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SIZE) &&
       n < (UINT_MAX / H2_CHUNK_SIZE)) {
      stream->local_window_size = (uint32_t)n * H2_CHUN...
```

[↑ Back to docs](http2_c_docs.md)

### `Ideally`

```
  if(result == CURLE_AGAIN) {
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we mi...
```

[↑ Back to docs](http2_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http2_c_docs.md)

### `Ignoring`

```
         whether or not this setting should apply to HTTP/2 proxies. */
      infof(data, "Ignoring HTTP/2 prior knowledge due to proxy");
      retur...
```

[↑ Back to docs](http2_c_docs.md)

### `Initialize`

```
/*
 * Initialize the cfilter context
 */
```

[↑ Back to docs](http2_c_docs.md)

### `Internal`

```
    if(!stream) {
      failf(data, "Internal NULL stream");
      discard_newhandle(cf, newhandle);
```

[↑ Back to docs](http2_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http2_c_docs.md)


## L

### `Later`

```
    /* At the start of a stream, we are called with request headers
     * and, possibly, parts of the body. Later, only body data.
     * If we canno...
```

[↑ Back to docs](http2_c_docs.md)

### `Let`

```
    /* We are asked to only receive `max_recv_speed` bytes per second.
     * Let's limit our stream window size around that, otherwise the server
   ...
```

[↑ Back to docs](http2_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http2_c_docs.md)


## M

### `MAX_ACC`

```

#define MAX_ACC 60000  /* <64KB to account for some overhead */
  if(Curl_trc_is_verbose(data)) {
```

[↑ Back to docs](http2_c_docs.md)

### `MAX_CONCURRENT_STREAMS`

```
{
  iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
  iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
```

[↑ Back to docs](http2_c_docs.md)

### `MUST`

```
        /* This is push is not for the same authority that was asked for in
         * the URL. RFC 7540 section 8.2 says: "A client MUST treat a
    ...
```

[↑ Back to docs](http2_c_docs.md)

### `Mark`

```
/*
 * Mark this transfer to get "drained".
 */
```

[↑ Back to docs](http2_c_docs.md)


## N

### `NGHTTP2_CANCEL`

```
                                     frame->push_promise.promised_stream_id,
                                     NGHTTP2_CANCEL);
      if(nghttp2_is...
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_CLEARTEXT_PROTO_VERSION_ID`

```
                         "HTTP2-Settings: %s\r\n",
                         NGHTTP2_CLEARTEXT_PROTO_VERSION_ID, base64);
  free(base64);
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_DATA`

```
  switch(frame->hd.type) {
  case NGHTTP2_DATA:
    CURL_TRC_CF(data, cf, "[%d] DATA, window=%d/%d",
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_DATA_FLAG_EOF`

```
  if(stream->upload_left == 0)
    *data_flags = NGHTTP2_DATA_FLAG_EOF;
  else if(nread == 0)
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_DEFAULT_WEIGHT`

```
  return data->set.priority.weight?
    data->set.priority.weight : NGHTTP2_DEFAULT_WEIGHT;
}
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_ERR_CALLBACK_FAILURE`

```
    failf(data, "Failed sending HTTP2 data");
    return NGHTTP2_ERR_CALLBACK_FAILURE;
  }
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_ERR_DEFERRED`

```
  else if(nread == 0)
    return NGHTTP2_ERR_DEFERRED;

```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_ERR_INVALID_ARGUMENT`

```
  else
    return NGHTTP2_ERR_INVALID_ARGUMENT;

```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_ERR_WOULDBLOCK`

```
      ctx->nw_out_blocked = 1;
      return NGHTTP2_ERR_WOULDBLOCK;
    }
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_FLAG_ACK`

```
    case NGHTTP2_SETTINGS: {
      if(frame->hd.flags & NGHTTP2_FLAG_ACK) {
        return msnprintf(buffer, blen, "FRAME[SETTINGS, ack=1]");
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_FLAG_END_HEADERS`

```
                       (int)frame->hd.length,
                       !!(frame->hd.flags & NGHTTP2_FLAG_END_HEADERS),
                       !!(frame->...
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_FLAG_END_STREAM`

```
    }
    if(frame->hd.flags & NGHTTP2_FLAG_END_STREAM) {
      drain_stream(cf, data, stream);
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_FLAG_NONE`

```
      stream->send_closed = TRUE;
      nghttp2_submit_rst_stream(ctx->h2, NGHTTP2_FLAG_NONE,
                                stream->id, NGHTTP2_STRE...
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_GOAWAY`

```
    }
    case NGHTTP2_GOAWAY: {
      char scratch[128];
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_HAS_SET_LOCAL_WINDOW_SIZE`

```
#if (NGHTTP2_VERSION_NUM >= 0x010c00)
#define NGHTTP2_HAS_SET_LOCAL_WINDOW_SIZE 1
#endif
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_HEADERS`

```
    break;
  case NGHTTP2_HEADERS:
    if(stream->bodystarted) {
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_HTTP_1_1_REQUIRED`

```
    int err = Curl_conn_get_stream_error(data, data->conn, FIRSTSOCKET);
    return (err == NGHTTP2_HTTP_1_1_REQUIRED);
  }
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_NO_ERROR`

```
  stream->close_handled = FALSE;
  stream->error = NGHTTP2_NO_ERROR;
  stream->local_window_size = H2_STREAM_WINDOW_SIZE;
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_PING`

```
    }
    case NGHTTP2_PING: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_PRIORITY`

```
    }
    case NGHTTP2_PRIORITY: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_PROTOCOL_ERROR`

```
      rv = nghttp2_submit_rst_stream(ctx->h2, NGHTTP2_FLAG_NONE,
                                     stream_id, NGHTTP2_PROTOCOL_ERROR);

```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_PUSH_PROMISE`

```
    break;
  case NGHTTP2_PUSH_PROMISE:
    rv = push_promise(cf, data, &frame->push_promise);
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_REFUSED_STREAM`

```

  if(stream->error == NGHTTP2_REFUSED_STREAM) {
    CURL_TRC_CF(data, cf, "[%d] REFUSED_STREAM, try again on a new "
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_RST_STREAM`

```
    break;
  case NGHTTP2_RST_STREAM:
    stream->closed = TRUE;
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_SETTINGS`

```
{
  iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
  iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_SETTINGS_ENABLE_PUSH`

```

  iv[2].settings_id = NGHTTP2_SETTINGS_ENABLE_PUSH;
  iv[2].value = data->multi->push_cb != NULL;
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_SETTINGS_INITIAL_WINDOW_SIZE`

```

  iv[1].settings_id = NGHTTP2_SETTINGS_INITIAL_WINDOW_SIZE;
  iv[1].value = H2_STREAM_WINDOW_SIZE;
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS`

```
{
  iv[0].settings_id = NGHTTP2_SETTINGS_MAX_CONCURRENT_STREAMS;
  iv[0].value = Curl_multi_max_concurrent_streams(data->multi);
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_STREAM_CLOSED`

```
      nghttp2_submit_rst_stream(ctx->h2, NGHTTP2_FLAG_NONE,
                                stream->id, NGHTTP2_STREAM_CLOSED);
      flush_egress = T...
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_VERSION_NUM`

```

#if (NGHTTP2_VERSION_NUM < 0x010c00)
#error too old nghttp2 version, upgrade!
```

[↑ Back to docs](http2_c_docs.md)

### `NGHTTP2_WINDOW_UPDATE`

```
    break;
  case NGHTTP2_WINDOW_UPDATE:
    if(CURL_WANT_SEND(data)) {
```

[↑ Back to docs](http2_c_docs.md)

### `NOT`

```
  if(!nghttp2_session_check_request_allowed(ctx->h2))
    CURL_TRC_CF(data, cf, "send request NOT allowed (via nghttp2)");

```

[↑ Back to docs](http2_c_docs.md)

### `NULL`

```
  iv[2].settings_id = NGHTTP2_SETTINGS_ENABLE_PUSH;
  iv[2].value = data->multi->push_cb != NULL;

```

[↑ Back to docs](http2_c_docs.md)

### `Now`

```
    size_t data_consumed = (size_t)nread;
    /* Now that we transferred this to the upper layer, we report
     * the actual amount of DATA consumed ...
```

[↑ Back to docs](http2_c_docs.md)


## O

### `OPENED`

```

    infof(data, "[HTTP/2] [%d] OPENED stream for %s",
          stream_id, data->state.url);
```

[↑ Back to docs](http2_c_docs.md)

### `OSSFuzz`

```
       * buffers, but have been EAGAINed on the last invocation. */
      /* TODO: this assertion triggers in OSSFuzz runs and it is not
       * clea...
```

[↑ Back to docs](http2_c_docs.md)

### `Only`

```
/*
 * push header access function. Only to be used from within the push callback
 */
```

[↑ Back to docs](http2_c_docs.md)


## P

### `PAUSED`

```
/* We need to accommodate the max number of streams with their window sizes on
 * the overall connection. Streams might become PAUSED which will block...
```

[↑ Back to docs](http2_c_docs.md)

### `PERFORM`

```

    /* approved, add to the multi handle and immediately switch to PERFORM
       state with the given connection !*/
```

[↑ Back to docs](http2_c_docs.md)

### `PING`

```
/*
 * The server may send us data at any point (e.g. PING frames). Therefore,
 * we cannot assume that an HTTP/2 socket is dead just because it is rea...
```

[↑ Back to docs](http2_c_docs.md)

### `POLLOUT`

```
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we might not be in SENDING
     * t...
```

[↑ Back to docs](http2_c_docs.md)

### `PRIORITY`

```
    }
    case NGHTTP2_PRIORITY: {
      return msnprintf(buffer, blen,
```

[↑ Back to docs](http2_c_docs.md)

### `PROTOCOL_ERROR`

```
      rv = nghttp2_submit_rst_stream(ctx->h2, NGHTTP2_FLAG_NONE,
                                     stream_id, NGHTTP2_PROTOCOL_ERROR);

```

[↑ Back to docs](http2_c_docs.md)

### `PUSH_PROMISE`

```

  CURL_TRC_CF(data, cf, "[%d] PUSH_PROMISE received",
              frame->promised_stream_id);
```

[↑ Back to docs](http2_c_docs.md)

### `Process`

```
/*
 * Processes pending input left in network input buffer.
 * This function returns 0 if it succeeds, or -1 and error code will
```

[↑ Back to docs](http2_c_docs.md)

### `Processes`

```
/*
 * Processes pending input left in network input buffer.
 * This function returns 0 if it succeeds, or -1 and error code will
```

[↑ Back to docs](http2_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http2_c_docs.md)


## Q

### `QUOTA`

```
 * the overall connection. Streams might become PAUSED which will block their
 * received QUOTA in the connection window. If we run out of space, the ...
```

[↑ Back to docs](http2_c_docs.md)

### `Queuing`

```
    h2_pri_spec(ctx, data, &pri_spec);
    CURL_TRC_CF(data, cf, "[%d] Queuing PRIORITY", stream->id);
    DEBUGASSERT(stream->id != -1);
```

[↑ Back to docs](http2_c_docs.md)


## R

### `REFUSED_STREAM`

```

  if(stream->error == NGHTTP2_REFUSED_STREAM) {
    CURL_TRC_CF(data, cf, "[%d] REFUSED_STREAM, try again on a new "
```

[↑ Back to docs](http2_c_docs.md)

### `RESET`

```
  if(stream->error)
    CURL_TRC_CF(data_s, cf, "[%d] RESET: %s (err %d)",
              stream_id, nghttp2_http2_strerror(error_code), error_code);
```

[↑ Back to docs](http2_c_docs.md)

### `RFC`

```
  /* with 1.50.0 */
  /* turn off RFC 9113 leading and trailing white spaces validation against
     HTTP field value. */
```

[↑ Back to docs](http2_c_docs.md)

### `RST`

```
    if(!stream->closed && stream->id > 0) {
      /* RST_STREAM */
      CURL_TRC_CF(data, cf, "[%d] premature DATA_DONE, RST stream",
```

[↑ Back to docs](http2_c_docs.md)

### `RST_STREAM`

```
    if(!stream->closed && stream->id > 0) {
      /* RST_STREAM */
      CURL_TRC_CF(data, cf, "[%d] premature DATA_DONE, RST stream",
```

[↑ Back to docs](http2_c_docs.md)

### `Receive`

```

  /* Receive data from the "lower" filters, e.g. network until
   * it is time to stop due to connection close or us not processing
```

[↑ Back to docs](http2_c_docs.md)

### `Receiving`

```
  if(!data_s) {
    /* Receiving a Stream ID not in the hash should not happen - unless
       we have aborted a transfer artificially and there were ...
```

[↑ Back to docs](http2_c_docs.md)

### `Remaining`

```
  if(nread > 0) {
    /* Remaining data from the protocol switch reply is already using
     * the switched protocol, ie. HTTP/2. We add that to the n...
```

[↑ Back to docs](http2_c_docs.md)

### `Result`

```
  uint32_t error; /* stream error code */
  CURLcode xfer_result; /* Result of writing out response */
  uint32_t local_window_size; /* the local recv...
```

[↑ Back to docs](http2_c_docs.md)

### `Returns`

```
/*
 * Returns nonzero if current HTTP/2 session should be closed.
 */
```

[↑ Back to docs](http2_c_docs.md)


## S

### `SENDING`

```
    /* pending data to send, need to be called again. Ideally, we would
     * monitor the socket for POLLOUT, but we might not be in SENDING
     * t...
```

[↑ Back to docs](http2_c_docs.md)

### `SETTINGS`

```

#define H2_SETTINGS_IV_LEN  3
#define H2_BINSETTINGS_LEN 80
```

[↑ Back to docs](http2_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http2_c_docs.md)

### `STRCONST`

```

    h2_xfer_write_resp_hd(cf, data, stream, STRCONST("\r\n"), stream->closed);

```

[↑ Back to docs](http2_c_docs.md)

### `Satisfy`

```

/* Satisfy external references even if http2 is not compiled in. */
#include <curl/curl.h>
```

[↑ Back to docs](http2_c_docs.md)

### `See`

```
 * received QUOTA in the connection window. If we run out of space, the server
 * is blocked from sending us any data. See #10988 for an issue with th...
```

[↑ Back to docs](http2_c_docs.md)

### `Send`

```

  /* Send out our SETTINGS and ACKs and such. If that blocks, we
   * have it buffered and  can count this filter as being connected */
```

[↑ Back to docs](http2_c_docs.md)

### `Server`

```
      if(stream->resp_hds_complete) {
        /* Server decided to close the stream after having sent us a findl
         * response. This is valid if...
```

[↑ Back to docs](http2_c_docs.md)

### `Set`

```
  if(via_h1_upgrade) {
    /* HTTP/1.1 Upgrade issued. H2 Settings have already been submitted
     * in the H1 request and we upgrade from there. Thi...
```

[↑ Back to docs](http2_c_docs.md)

### `Settings`

```
  if(via_h1_upgrade) {
    /* HTTP/1.1 Upgrade issued. H2 Settings have already been submitted
     * in the H1 request and we upgrade from there. Thi...
```

[↑ Back to docs](http2_c_docs.md)

### `Silently`

```
       we have aborted a transfer artificially and there were more data
       in the pipeline. Silently ignore. */
    CURL_TRC_CF(CF_DATA_CURRENT(cf...
```

[↑ Back to docs](http2_c_docs.md)

### `Since`

```
        }
        /* Since the initial stream window is 64K, a request might be on HOLD,
         * due to exhaustion. The (initial) SETTINGS may anno...
```

[↑ Back to docs](http2_c_docs.md)

### `SingleRequest`

```
  size_t blen;
  struct SingleRequest *k = &data->req;
  uint8_t binsettings[H2_BINSETTINGS_LEN];
```

[↑ Back to docs](http2_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http2_c_docs.md)

### `Some`

```
         * due to exhaustion. The (initial) SETTINGS may announce a much larger
         * window and *assume* that we treat this like a WINDOW_UPDATE...
```

[↑ Back to docs](http2_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http2_c_docs.md)

### `Store`

```
/*
 * Store nghttp2 version info in this buffer.
 */
```

[↑ Back to docs](http2_c_docs.md)

### `Stream`

```
/* We need to accommodate the max number of streams with their window sizes on
 * the overall connection. Streams might become PAUSED which will block...
```

[↑ Back to docs](http2_c_docs.md)

### `Streams`

```
/* We need to accommodate the max number of streams with their window sizes on
 * the overall connection. Streams might become PAUSED which will block...
```

[↑ Back to docs](http2_c_docs.md)


## T

### `TLS`

```
#define H2_STREAM_WINDOW_SIZE   (10 * 1024 * 1024)
/* on receiving from TLS, we prep for holding a full stream window */
#define H2_NW_RECV_CHUNKS    ...
```

[↑ Back to docs](http2_c_docs.md)

### `TODO`

```
       * buffers, but have been EAGAINed on the last invocation. */
      /* TODO: this assertion triggers in OSSFuzz runs and it is not
       * clea...
```

[↑ Back to docs](http2_c_docs.md)

### `TRUE`

```
  BIT(resp_hds_complete); /* we have a complete, final response */
  BIT(closed); /* TRUE on stream close */
  BIT(reset);  /* TRUE on stream reset */
```

[↑ Back to docs](http2_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http2_c_docs.md)

### `Therefore`

```
/*
 * The server may send us data at any point (e.g. PING frames). Therefore,
 * we cannot assume that an HTTP/2 socket is dead just because it is rea...
```

[↑ Back to docs](http2_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http2_c_docs.md)

### `Too`

```
        /* this is beyond crazy many headers, bail out */
        failf(data_s, "Too many PUSH_PROMISE headers");
        free_push_headers(stream);
```

[↑ Back to docs](http2_c_docs.md)


## U

### `UINT_MAX`

```
    if(n < (H2_STREAM_WINDOW_SIZE / H2_CHUNK_SIZE) &&
       n < (UINT_MAX / H2_CHUNK_SIZE)) {
      stream->local_window_size = (uint32_t)n * H2_CHUN...
```

[↑ Back to docs](http2_c_docs.md)

### `UNHOLD`

```
         * servers send an explicit WINDOW_UPDATE, but not all seem to do that.
         * To be safe, we UNHOLD a stream in order not to stall. */
  ...
```

[↑ Back to docs](http2_c_docs.md)

### `UPGR101_H2`

```

  k->upgr101 = UPGR101_H2;

```

[↑ Back to docs](http2_c_docs.md)

### `UPGR101_RECEIVED`

```
  DEBUGF(infof(data, "upgrading to HTTP/2"));
  DEBUGASSERT(data->req.upgr101 == UPGR101_RECEIVED);

```

[↑ Back to docs](http2_c_docs.md)

### `URL`

```

#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define nghttp2_session_callbacks_set_error_callback(x,y)
```

[↑ Back to docs](http2_c_docs.md)

### `USE_NGHTTP2`

```

#ifdef USE_NGHTTP2
#include <stdint.h>
```

[↑ Back to docs](http2_c_docs.md)

### `Unable`

```
  if(stream && blocked && nwritten > 0) {
    /* Unable to send all data, due to connection blocked or H2 window
     * exhaustion. Data is left in ou...
```

[↑ Back to docs](http2_c_docs.md)

### `Unpausing`

```
    if(!pause) {
      /* Unpausing a h2 transfer, requires it to be run again. The server
       * may send new DATA on us increasing the flow window...
```

[↑ Back to docs](http2_c_docs.md)

### `Upgrade`

```
  if(via_h1_upgrade) {
    /* HTTP/1.1 Upgrade issued. H2 Settings have already been submitted
     * in the H1 request and we upgrade from there. Thi...
```

[↑ Back to docs](http2_c_docs.md)

### `UrlState`

```
  struct Curl_hash streams; /* hash of `data->id` to `h2_stream_ctx` */
  size_t drain_total; /* sum of all stream's UrlState drain */
  uint32_t max_...
```

[↑ Back to docs](http2_c_docs.md)


## V

### `Verify`

```
{
  /* Verify that we got a good easy handle in the push header struct, mostly to
     detect rubbish input fast(er). */
```

[↑ Back to docs](http2_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_c_docs.md)

### `WINDOW_UPDATE`

```
    break;
  case NGHTTP2_WINDOW_UPDATE:
    if(CURL_WANT_SEND(data)) {
```

[↑ Back to docs](http2_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http2_c_docs.md)

### `Warning`

```
    if(acc > MAX_ACC) {
      infof(data, "[HTTP/2] Warning: The cumulative length of all "
            "headers exceeds %d bytes and that could cause...
```

[↑ Back to docs](http2_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http2_c_docs.md)


## Z

### `ZERO_NULL`

```

  rc = nghttp2_submit_ping(ctx->h2, 0, ZERO_NULL);
  if(rc) {
```

[↑ Back to docs](http2_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
