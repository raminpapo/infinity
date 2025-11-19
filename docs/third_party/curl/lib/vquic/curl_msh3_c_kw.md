# Keywords Index: curl_msh3.c

**Source:** `third_party/curl/lib/vquic/curl_msh3.c`
**Total Keywords:** 500

---


## A

### `AF_UNIX`

```
  if(ctx->sock[SP_LOCAL] == CURL_SOCKET_BAD) {
    if(Curl_socketpair(AF_UNIX, SOCK_STREAM, 0, &ctx->sock[0], FALSE) < 0) {
      ctx->sock[SP_LOCAL] ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `AbortError`

```
static void MSH3_CALL msh3_complete(MSH3_REQUEST *Request, void *IfContext,
                                    bool Aborted, uint64_t AbortError);
st...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Aborted`

```
static void MSH3_CALL msh3_complete(MSH3_REQUEST *Request, void *IfContext,
                                    bool Aborted, uint64_t AbortError);
st...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `All`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `aborted`

```
static void MSH3_CALL msh3_complete(MSH3_REQUEST *Request, void *IfContext,
                                    bool aborted, uint64_t error)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `about`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `access`

```

/* How to access `call_data` from a cf_msh3 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `active`

```
  BIT(verbose);
  BIT(active);
};
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `addr`

```
  MSH3_CONNECTION *qconn;
  struct Curl_sockaddr_ex addr;
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `addrlen`

```

  memcpy(&addr, &ctx->addr.sa_addr, ctx->addr.addrlen);
  MSH3_SET_PORT(&addr, (uint16_t)cf->conn->remote_port);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `adjust`

```
  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
   * i...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `again`

```
  /* we have no indication from msh3 when it would be a good time
   * to juggle the connection again. So, we compromise by calling
   * us again ever...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `ahead`

```
       data. Parse out the headers and create the request, then if there is
       any data left over go ahead and send it too. */
    nwritten = Curl...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `alpn`

```
      cf->connected = TRUE;
      cf->conn->alpn = CURL_HTTP_VERSION_3;
      *done = TRUE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `always`

```
     !strncmp(HTTP_PSEUDO_STATUS, (char *)hd->Name, 7)) {
    char line[14]; /* status line is always 13 characters long */
    size_t ncopy;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `amount`

```

  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `anchors`

```
  if(verify && (conn_config->CAfile || conn_config->CApath)) {
    /* TODO: need a way to provide trust anchors to MSH3 */
#ifdef DEBUGBUILD
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `any`

```
       data. Parse out the headers and create the request, then if there is
       any data left over go ahead and send it too. */
    nwritten = Curl...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `api`

```
struct cf_msh3_ctx {
  MSH3_API *api;
  MSH3_CONNECTION *qconn;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `appends`

```
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
 * `dat...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `arg1`

```
                                   struct Curl_easy *data,
                                   int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `arg2`

```
                                   struct Curl_easy *data,
                                   int event, int arg1, void *arg2)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `arrive`

```
  bool upload_done;
  bool firstheader;  /* FALSE until headers arrive */
  bool recv_header_complete;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `arrived`

```
    struct curltime *when = pres2;
    /* we do not know when the first byte arrived */
    if(cf->connected)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `attempt`

```
  struct cf_call_data call_data;
  struct curltime connect_started;   /* time the current attempt started */
  struct curltime handshake_at;      /* t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `attempting`

```
    CURL_TRC_CF(data, cf, "non-standard CA not supported, "
                "attempting with built-in verification");
#endif
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `attr`

```
#define msh3_lock_initialize(lock) do { \
  pthread_mutexattr_t attr; \
  pthread_mutexattr_init(&attr); \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)


## B

### `BIT`

```
  /* Flags written by curl thread */
  BIT(verbose);
  BIT(active);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  Curl_bufq_init2(&stream->recvbuf, H3_STREAM_CHUNK_SIZE,
                  H3_STREAM_RECV_CHUNKS, BUFQ_OPT_SOFT_LIMIT);
  CURL_TRC_CF(data, cf, "data...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
      cf->conn->httpversion = 30;
      cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;
      cf->connected = TRUE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `below`

```

  /* Sizes must match for cast below to work" */
  DEBUGASSERT(stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `bits`

```
{
  unsigned char bits;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `blocking`

```
                                struct Curl_easy *data,
                                bool blocking, bool *done)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `body`

```
    case HTTPREQ_PUT:
      /* known request body size or -1 */
      eos = FALSE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `bool`

```
                                           const MSH3_HEADER *Header);
static bool MSH3_CALL msh3_data_received(MSH3_REQUEST *Request,
               ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `break`

```
      eos = FALSE;
      break;
    default:
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `buf`

```
  struct MSH3_REQUEST *req;
  struct bufq recvbuf;   /* h3 response */
#ifdef _WIN32
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `buffer`

```
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
 * `dat...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `buflen`

```
static bool MSH3_CALL msh3_data_received(MSH3_REQUEST *Request,
                                         void *IfContext, uint32_t *buflen,
          ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `bufq`

```
  struct MSH3_REQUEST *req;
  struct bufq recvbuf;   /* h3 response */
#ifdef _WIN32
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `build`

```
#ifdef CURL_DISABLE_SOCKETPAIR
#error "MSH3 cannot be build with CURL_DISABLE_SOCKETPAIR set"
#endif
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `built`

```
    CURL_TRC_CF(data, cf, "non-standard CA not supported, "
                "attempting with built-in verification");
#endif
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `bundle`

```
      cf->conn->httpversion = 30;
      cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;
      cf->connected = TRUE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `byte`

```
  DEBUGASSERT(stream);
  CURL_TRC_CF(data, cf, "req: send %zu bytes", len);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `bytes`

```
  DEBUGASSERT(stream);
  CURL_TRC_CF(data, cf, "req: send %zu bytes", len);

```

[↑ Back to docs](curl_msh3_c_docs.md)


## C

### `CAfile`

```

  if(verify && (conn_config->CAfile || conn_config->CApath)) {
    /* TODO: need a way to provide trust anchors to MSH3 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CApath`

```

  if(verify && (conn_config->CAfile || conn_config->CApath)) {
    /* TODO: need a way to provide trust anchors to MSH3 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_CTRL_DATA_DONE`

```
    break;
  case CF_CTRL_DATA_DONE:
    h3_data_done(cf, data);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_CTRL_DATA_DONE_SEND`

```
    break;
  case CF_CTRL_DATA_DONE_SEND:
    CURL_TRC_CF(data, cf, "req: send done");
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_CTRL_DATA_PAUSE`

```
    break;
  case CF_CTRL_DATA_PAUSE:
    result = h3_data_pause(cf, data, (arg1 != 0));
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_CTRL_DATA_SETUP`

```
  switch(event) {
  case CF_CTRL_DATA_SETUP:
    result = h3_data_setup(cf, data);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_CTX_CALL_DATA`

```
/* How to access `call_data` from a cf_msh3 filter */
#undef CF_CTX_CALL_DATA
#define CF_CTX_CALL_DATA(cf)  \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_DATA_CURRENT`

```
  struct cf_msh3_ctx *ctx = cf->ctx;
  struct Curl_easy *data = CF_DATA_CURRENT(cf);
  (void)Connection;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_DATA_RESTORE`

```
  set_quic_expire(cf, data);
  CF_DATA_RESTORE(cf, save);
  return nread;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_DATA_SAVE`

```
  }
  CF_DATA_SAVE(save, cf, data);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_QUERY_MAX_CONCURRENT`

```
  switch(query) {
  case CF_QUERY_MAX_CONCURRENT: {
    /* TODO: we do not have access to this so far, fake it */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
  }
  case CF_QUERY_TIMER_APPCONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
  }
  case CF_QUERY_TIMER_CONNECT: {
    struct curltime *when = pres2;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_TYPE_MULTIPLEX`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CF_TYPE_SSL`

```
  "HTTP/3",
  CF_TYPE_IP_CONNECT | CF_TYPE_SSL | CF_TYPE_MULTIPLEX,
  0,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CRITICAL_SECTION`

```
#ifdef _WIN32
#define msh3_lock CRITICAL_SECTION
#define msh3_lock_initialize(lock) InitializeCriticalSection(lock)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_AGAIN`

```
    CURL_TRC_CF(data, cf, "req: nothing here, call again");
    *err = CURLE_AGAIN;
  }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
      ctx->sock[SP_REMOTE] = CURL_SOCKET_BAD;
      return CURLE_COULDNT_CONNECT;
    }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(!conn_config)
    return CURLE_FAILED_INIT;
  verify = !!conn_config->verifypeer;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_HTTP3`

```
          (ssize_t)stream->error3);
    *err = CURLE_HTTP3;
    CURL_TRC_CF(data, cf, "cf_recv, closed uncleanly -> %d", *err);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_OK`

```
  if(stream)
    return CURLE_OK;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!stream)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
    failf(data, "HTTP/3 stream reset by server");
    *err = CURLE_PARTIAL_FILE;
    CURL_TRC_CF(data, cf, "cf_recv, was reset -> %d", *err);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_RECV_ERROR`

```
  if(!stream)
    return CURLE_RECV_ERROR;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_SEND_ERROR`

```
      failf(data, "request open failed");
      *err = CURLE_SEND_ERROR;
      goto out;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURL_CSELECT_IN`

```
  /* risky */
  bits = CURL_CSELECT_IN;
  if(stream && !stream->upload_done)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURL_CSELECT_OUT`

```
  if(stream && !stream->upload_done)
    bits |= CURL_CSELECT_OUT;
  if(data->state.select_bits != bits) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURL_DISABLE_SOCKETPAIR`

```

#ifdef CURL_DISABLE_SOCKETPAIR
#error "MSH3 cannot be build with CURL_DISABLE_SOCKETPAIR set"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
      cf->connected = TRUE;
      cf->conn->alpn = CURL_HTTP_VERSION_3;
      *done = TRUE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURL_SOCKET_BAD`

```
  CF_DATA_SAVE(save, cf, data);
  if(stream && ctx->sock[SP_LOCAL] != CURL_SOCKET_BAD) {
    if(stream->recv_error) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURL_TRC_CF`

```
                  H3_STREAM_RECV_CHUNKS, BUFQ_OPT_SOFT_LIMIT);
  CURL_TRC_CF(data, cf, "data setup");

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `CURLcode`

```
  int status_code; /* HTTP status code */
  CURLcode recv_error;
  bool closed;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Connection`

```

static void MSH3_CALL msh3_conn_connected(MSH3_CONNECTION *Connection,
                                          void *IfContext);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_addrinfo`

```
                             struct connectdata *conn,
                             const struct Curl_addrinfo *ai)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_bufq_free`

```
{
  Curl_bufq_free(&stream->recvbuf);
  free(stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_bufq_init2`

```
  msh3_lock_initialize(&stream->recv_lock);
  Curl_bufq_init2(&stream->recvbuf, H3_STREAM_CHUNK_SIZE,
                  H3_STREAM_RECV_CHUNKS, BUFQ_OP...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_bufq_is_empty`

```

  if(!Curl_bufq_is_empty(&stream->recvbuf)) {
    nread = Curl_bufq_read(&stream->recvbuf,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_bufq_len`

```
    CURL_TRC_CF((struct Curl_easy *)data, cf, "data pending = %zu",
                Curl_bufq_len(&stream->recvbuf));
    pending = !Curl_bufq_is_empt...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_bufq_read`

```
  if(!Curl_bufq_is_empty(&stream->recvbuf)) {
    nread = Curl_bufq_read(&stream->recvbuf,
                           (unsigned char *)buf, len, err);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_bufq_write`

```

  nwritten = Curl_bufq_write(&stream->recvbuf, mem, memlen, &result);
  if(nwritten < 0) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cf_create`

```

  result = Curl_cf_create(&cf, &Curl_cft_http3, ctx);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  cf_msh3_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  cf_msh3_query,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cf_def_get_host`

```
  Curl_cf_def_shutdown,
  Curl_cf_def_get_host,
  cf_msh3_adjust_pollset,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cf_def_shutdown`

```
  cf_msh3_close,
  Curl_cf_def_shutdown,
  Curl_cf_def_get_host,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cf_msh3_create`

```

CURLcode Curl_cf_msh3_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cfilter`

```

static CURLcode h3_data_setup(struct Curl_cfilter *cf,
                              struct Curl_easy *data)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cft_http3`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_http3 = {
  "HTTP/3",
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_conn_is_msh3`

```

bool Curl_conn_is_msh3(const struct Curl_easy *data,
                       const struct connectdata *conn,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_dynhds_count`

```

    nheader = Curl_dynhds_count(&h2_headers);
    nva = malloc(sizeof(MSH3_HEADER) * nheader);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_dynhds_free`

```
  Curl_h1_req_parse_free(&h1);
  Curl_dynhds_free(&h2_headers);
  CF_DATA_RESTORE(cf, save);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_dynhds_getn`

```
    for(i = 0; i < nheader; ++i) {
      struct dynhds_entry *e = Curl_dynhds_getn(&h2_headers, i);
      nva[i].Name = e->name;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_dynhds_init`

```
  Curl_h1_req_parse_init(&h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_easy`

```

static struct cf_msh3_ctx *h3_get_msh3_ctx(struct Curl_easy *data);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_expire`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_h1_req_parse_free`

```
  free(nva);
  Curl_h1_req_parse_free(&h1);
  Curl_dynhds_free(&h2_headers);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_h1_req_parse_init`

```

  Curl_h1_req_parse_init(&h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_h1_req_parse_read`

```
       any data left over go ahead and send it too. */
    nwritten = Curl_h1_req_parse_read(&h1, buf, len, NULL, 0, err);
    if(nwritten < 0)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_hash`

```
  struct curltime handshake_at;      /* time connect handshake finished */
  struct Curl_hash streams;          /* hash `data->id` to `stream_ctx` */
...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_hash_destroy`

```
    }
    Curl_hash_destroy(&ctx->streams);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_hash_offt_get`

```
#define H3_STREAM_CTX(ctx,data)   ((struct stream_ctx *)((data && ctx)? \
                Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_hash_offt_init`

```

  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_hash_free);
  conn_config = Curl_ssl_cf_get_primary_config(cf);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_hash_offt_remove`

```
    CURL_TRC_CF(data, cf, "easy handle is done");
    Curl_hash_offt_remove(&ctx->streams, data->id);
  }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_hash_offt_set`

```

  if(!Curl_hash_offt_set(&ctx->streams, data->id, stream)) {
    h3_stream_ctx_free(stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_http_req_to_h2`

```

    *err = Curl_http_req_to_h2(&h2_headers, h1.req, data);
    if(*err) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_msh3_ver`

```

void Curl_msh3_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_now`

```
  if(!ctx->qconn) {
    ctx->connect_started = Curl_now();
    result = cf_connect_start(cf, data);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_pgrsTime`

```
      connkeep(cf->conn, "HTTP/3 default");
      Curl_pgrsTime(data, TIMER_APPCONNECT);
    }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_pollset_add_in`

```
    if(stream->recv_error) {
      Curl_pollset_add_in(data, ps, ctx->sock[SP_LOCAL]);
      drain_stream(cf, data);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_pollset_add_out`

```
    else if(stream->req) {
      Curl_pollset_add_out(data, ps, ctx->sock[SP_LOCAL]);
      drain_stream(cf, data);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_safefree`

```
  if(result) {
    Curl_safefree(cf);
    Curl_safefree(ctx);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_sock_assign_addr`

```
  }
  Curl_sock_assign_addr(&ctx->addr, ai, TRNSPRT_QUIC);
  ctx->sock[SP_LOCAL] = CURL_SOCKET_BAD;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_sockaddr_ex`

```
  MSH3_CONNECTION *qconn;
  struct Curl_sockaddr_ex addr;
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_socketpair`

```
  if(ctx->sock[SP_LOCAL] == CURL_SOCKET_BAD) {
    if(Curl_socketpair(AF_UNIX, SOCK_STREAM, 0, &ctx->sock[0], FALSE) < 0) {
      ctx->sock[SP_LOCAL] ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```
  Curl_hash_offt_init(&ctx->streams, 63, h3_stream_hash_free);
  conn_config = Curl_ssl_cf_get_primary_config(cf);
  if(!conn_config)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `call`

```
  int l_port;                        /* local port number */
  struct cf_call_data call_data;
  struct curltime connect_started;   /* time the current...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `call_data`

```
  int l_port;                        /* local port number */
  struct cf_call_data call_data;
  struct curltime connect_started;   /* time the current...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `calling`

```
  /* we have no indication from msh3 when it would be a good time
   * to juggle the connection again. So, we compromise by calling
   * us again ever...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `calloc`

```

  stream = calloc(1, sizeof(*stream));
  if(!stream)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cannot`

```
#ifdef CURL_DISABLE_SOCKETPAIR
#error "MSH3 cannot be build with CURL_DISABLE_SOCKETPAIR set"
#endif
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `case`

```
    switch(data->state.httpreq) {
    case HTTPREQ_POST:
    case HTTPREQ_POST_FORM:
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cases`

```
#ifdef DEBUGBUILD
    /* we need this for our test cases to run */
    CURL_TRC_CF(data, cf, "non-standard CA not supported, "
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cast`

```

  /* Sizes must match for cast below to work" */
  DEBUGASSERT(stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_call_data`

```
  int l_port;                        /* local port number */
  struct cf_call_data call_data;
  struct curltime connect_started;   /* time the current...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_connect_start`

```

static CURLcode cf_connect_start(struct Curl_cfilter *cf,
                                 struct Curl_easy *data)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3`

```

struct cf_msh3_ctx {
  MSH3_API *api;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_adjust_pollset`

```

static void cf_msh3_adjust_pollset(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_close`

```

static void cf_msh3_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_conn_is_alive`

```

static bool cf_msh3_conn_is_alive(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_connect`

```

static CURLcode cf_msh3_connect(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_ctx`

```

struct cf_msh3_ctx {
  MSH3_API *api;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_data_event`

```

static CURLcode cf_msh3_data_event(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_data_pending`

```

static bool cf_msh3_data_pending(struct Curl_cfilter *cf,
                                 const struct Curl_easy *data)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_destroy`

```

static void cf_msh3_destroy(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_query`

```

static CURLcode cf_msh3_query(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_recv`

```

static ssize_t cf_msh3_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                            char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_msh3_send`

```

static ssize_t cf_msh3_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                            const void *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_recv`

```
    *err = CURLE_PARTIAL_FILE;
    CURL_TRC_CF(data, cf, "cf_recv, was reset -> %d", *err);
    goto out;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cf_socket_close`

```
      else {
        CURL_TRC_CF(data, cf, "cf_socket_close(%d) no longer at "
                    "conn->sock[], discarding", (int)ctx->sock[SP_LOCAL...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cfilter`

```
#include "curl_trc.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cfilters`

```
#include "curl_trc.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cft`

```
  return cf->next?
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `char`

```

void Curl_msh3_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `characters`

```
     !strncmp(HTTP_PSEUDO_STATUS, (char *)hd->Name, 7)) {
    char line[14]; /* status line is always 13 characters long */
    size_t ncopy;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `cleanly`

```
  else if(stream->error3) {
    failf(data, "HTTP/3 stream was not closed cleanly: (error %zd)",
          (ssize_t)stream->error3);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `closed`

```
  CURLcode recv_error;
  bool closed;
  bool reset;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `code`

```
#endif /* _WIN32 */
  uint64_t error3; /* HTTP/3 stream error code */
  int status_code; /* HTTP status code */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `complete`

```
                                          void *IfContext);
static void MSH3_CALL msh3_conn_shutdown_complete(MSH3_CONNECTION *Connection,
           ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `compromise`

```
  /* we have no indication from msh3 when it would be a good time
   * to juggle the connection again. So, we compromise by calling
   * us again ever...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `conn`

```
#include "cf-socket.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `conn_config`

```
  struct cf_msh3_ctx *ctx = cf->ctx;
  struct ssl_primary_config *conn_config;
  MSH3_ADDR addr = {0};
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `connect`

```
#include "cf-socket.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `connect_started`

```
  struct cf_call_data call_data;
  struct curltime connect_started;   /* time the current attempt started */
  struct curltime handshake_at;      /* t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `connectdata`

```
                             struct Curl_easy *data,
                             struct connectdata *conn,
                             const struct ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `connected`

```

static void MSH3_CALL msh3_conn_connected(MSH3_CONNECTION *Connection,
                                          void *IfContext);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `connecting`

```

  CURL_TRC_CF(data, cf, "connecting to %s:%d (verify=%d)",
              cf->conn->host.name, (int)cf->conn->remote_port, verify);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `connection`

```
  /* we have no indication from msh3 when it would be a good time
   * to juggle the connection again. So, we compromise by calling
   * us again ever...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `connkeep`

```
      *done = TRUE;
      connkeep(cf->conn, "HTTP/3 default");
      Curl_pgrsTime(data, TIMER_APPCONNECT);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `const`

```
                                           void *IfContext,
                                           const MSH3_HEADER *Header);
static bool MSH3_CA...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `contains`

```
  if(!stream->req) {
    /* The first send on the request contains the headers and possibly some
       data. Parse out the headers and create the req...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `context`

```
  }
  DEBUGF(infof(data, "no filter context found"));
  return NULL;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `control`

```
  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
   * i...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `create`

```
    /* The first send on the request contains the headers and possibly some
       data. Parse out the headers and create the request, then if there i...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `ctx`

```

struct cf_msh3_ctx {
  MSH3_API *api;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curl_msh3`

```
#include "http1.h"
#include "curl_msh3.h"
#include "socketpair.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curl_socket_t`

```
  struct Curl_sockaddr_ex addr;
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
  char l_ip[MAX_IPADR_LEN];          /* l...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curl_trc`

```
#include "sendf.h"
#include "curl_trc.h"
#include "cfilters.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `curltime`

```
  struct cf_call_data call_data;
  struct curltime connect_started;   /* time the current attempt started */
  struct curltime handshake_at;      /* t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `current`

```
  struct cf_call_data call_data;
  struct curltime connect_started;   /* time the current attempt started */
  struct curltime handshake_at;      /* t...
```

[↑ Back to docs](curl_msh3_c_docs.md)


## D

### `DEBUG`

```
{
  DEBUGASSERT(stream);
  h3_stream_ctx_free((struct stream_ctx *)stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `DEBUGASSERT`

```
{
  DEBUGASSERT(stream);
  h3_stream_ctx_free((struct stream_ctx *)stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `DEBUGBUILD`

```
    /* TODO: need a way to provide trust anchors to MSH3 */
#ifdef DEBUGBUILD
    /* we need this for our test cases to run */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "[MSH3] header received, stream=%d", !!stream));
  if(!stream || stream->recv_header_complete) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `DYN_HTTP_REQUEST`

```
  Curl_h1_req_parse_init(&h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Data`

```
                                        void *IfContext, uint32_t *Length,
                                        const uint8_t *Data);
static void M...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Decode`

```

/* Decode HTTP status code. Returns -1 if no valid status code was
   decoded. (duplicate from http2.c) */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `DeleteCriticalSection`

```
#define msh3_lock_initialize(lock) InitializeCriticalSection(lock)
#define msh3_lock_uninitialize(lock) DeleteCriticalSection(lock)
#define msh3_lock_...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `data`

```

#include "urldata.h"
#include "hash.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `decode_status_code`

```
   decoded. (duplicate from http2.c) */
static int decode_status_code(const char *value, size_t len)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `decoded`

```
/* Decode HTTP status code. Returns -1 if no valid status code was
   decoded. (duplicate from http2.c) */
static int decode_status_code(const char *v...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `default`

```
      break;
    default:
      /* there is not request body */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `define`

```

#define H3_STREAM_WINDOW_SIZE (128 * 1024)
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `destroying`

```
  if(ctx) {
    CURL_TRC_CF(data, cf, "destroying");
    if(ctx->qconn) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `dimensioned`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `discarding`

```
        CURL_TRC_CF(data, cf, "cf_socket_close(%d) no longer at "
                    "conn->sock[], discarding", (int)ctx->sock[SP_LOCAL]);
        c...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `does`

```
    /* TODO - msh3/msquic will hold onto this memory until the send complete
       event. How do we make sure curl does not free it until then? */
  ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `done`

```
  bool reset;
  bool upload_done;
  bool firstheader;  /* FALSE until headers arrive */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `drain_stream`

```

static void drain_stream_from_other_thread(struct Curl_easy *data,
                                           struct stream_ctx *stream)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `drain_stream_from_other_thread`

```

static void drain_stream_from_other_thread(struct Curl_easy *data,
                                           struct stream_ctx *stream)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `duplicate`

```
/* Decode HTTP status code. Returns -1 if no valid status code was
   decoded. (duplicate from http2.c) */
static int decode_status_code(const char *v...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `dynhds`

```
  struct h1_req_parser h1;
  struct dynhds h2_headers;
  MSH3_HEADER *nva = NULL;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `dynhds_entry`

```
    for(i = 0; i < nheader; ++i) {
      struct dynhds_entry *e = Curl_dynhds_getn(&h2_headers, i);
      nva[i].Name = e->name;
```

[↑ Back to docs](curl_msh3_c_docs.md)


## E

### `EXPIRE_QUIC`

```
  if(stream && stream->req && !stream->closed) {
    Curl_expire(data, 10, EXPIRE_QUIC);
  }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `EXPIRE_RUN_NOW`

```
    data->state.select_bits = bits;
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
  }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `EnterCriticalSection`

```
#define msh3_lock_uninitialize(lock) DeleteCriticalSection(lock)
#define msh3_lock_acquire(lock) EnterCriticalSection(lock)
#define msh3_lock_release(...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `easy`

```

static struct cf_msh3_ctx *h3_get_msh3_ctx(struct Curl_easy *data);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `easy_pollset`

```
                                   struct Curl_easy *data,
                                   struct easy_pollset *ps)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `else`

```
#define msh3_lock_release(lock) LeaveCriticalSection(lock)
#else /* !_WIN32 */
#include <pthread.h>
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `endif`

```
#error "MSH3 cannot be build with CURL_DISABLE_SOCKETPAIR set"
#endif

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `enough`

```
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
 * `dat...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `eos`

```
  struct cf_call_data save;
  bool eos;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `err`

```
#ifdef CURL_DISABLE_SOCKETPAIR
#error "MSH3 cannot be build with CURL_DISABLE_SOCKETPAIR set"
#endif
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `error`

```
#ifdef CURL_DISABLE_SOCKETPAIR
#error "MSH3 cannot be build with CURL_DISABLE_SOCKETPAIR set"
#endif
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `error3`

```
#endif /* _WIN32 */
  uint64_t error3; /* HTTP/3 stream error code */
  int status_code; /* HTTP status code */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `event`

```
    /* TODO - msh3/msquic will hold onto this memory until the send complete
       event. How do we make sure curl does not free it until then? */
  ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `every`

```
   * to juggle the connection again. So, we compromise by calling
   * us again every some milliseconds. */
  (void)cf;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `expire`

```
    data->state.select_bits = bits;
    /* cannot expire from other thread */
  }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)


## F

### `FALSE`

```
  bool upload_done;
  bool firstheader;  /* FALSE until headers arrive */
  bool recv_header_complete;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `FIRSTSOCKET`

```
      }
      if(cf->sockindex == FIRSTSOCKET)
        cf->conn->remote_addr = NULL;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Flags`

```
  struct Curl_hash streams;          /* hash `data->id` to `stream_ctx` */
  /* Flags written by msh3/msquic thread */
  bool handshake_complete;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `failed`

```
    if(!stream->req) {
      failf(data, "request open failed");
      *err = CURLE_SEND_ERROR;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `failf`

```
  if(stream->reset) {
    failf(data, "HTTP/3 stream reset by server");
    *err = CURLE_PARTIAL_FILE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `fake`

```
  struct Curl_sockaddr_ex addr;
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
  char l_ip[MAX_IPADR_LEN];          /* l...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `false`

```
  CURL_TRC_CF(data, cf, "[MSH3] shutdown complete");
  ctx->connected = false;
  ctx->handshake_complete = true;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `far`

```
  case CF_QUERY_MAX_CONCURRENT: {
    /* TODO: we do not have access to this so far, fake it */
    (void)ctx;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `filter`

```
#include "curl_trc.h"
#include "cfilters.h"
#include "cf-socket.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `finished`

```
  struct curltime connect_started;   /* time the current attempt started */
  struct curltime handshake_at;      /* time connect handshake finished */...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `first`

```
  bool upload_done;
  bool firstheader;  /* FALSE until headers arrive */
  bool recv_header_complete;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `firstheader`

```
  bool upload_done;
  bool firstheader;  /* FALSE until headers arrive */
  bool recv_header_complete;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `flags`

```
      return TRUE;
    if(cf->cft->flags & CF_TYPE_IP_CONNECT)
      return FALSE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `flow`

```
  * receive buffer. If not enough space is available, it appends to the
 * `data`'s overflow buffer.
 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `for`

```

  for(i = 0; i < 3; ++i) {
    char c = value[i];
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `forget`

```
       * If it is no longer there, someone has stolen (and hopefully
       * closed it) and we just forget about it.
       */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `format`

```
/*
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `found`

```
  }
  DEBUGF(infof(data, "no filter context found"));
  return NULL;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `free`

```

static void h3_stream_ctx_free(struct stream_ctx *stream)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `from`

```

/* How to access `call_data` from a cf_msh3 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `full`

```
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for this very reason. */
    DEBUGASSER...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)


## G

### `get`

```
  struct Curl_sockaddr_ex addr;
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
  char l_ip[MAX_IPADR_LEN];          /* l...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `gone`

```
  cf->ctx = NULL;
  /* no CF_DATA_RESTORE(cf, save); its gone */

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `good`

```

  /* we have no indication from msh3 when it would be a good time
   * to juggle the connection again. So, we compromise by calling
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `goto`

```
      stream->recv_error = result;
      goto out;
    }
```

[↑ Back to docs](curl_msh3_c_docs.md)


## H

### `H1_PARSE_DEFAULT_MAX_LINE_LEN`

```

  Curl_h1_req_parse_init(&h1, H1_PARSE_DEFAULT_MAX_LINE_LEN);
  Curl_dynhds_init(&h2_headers, 0, DYN_HTTP_REQUEST);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `H3_STREAM_CHUNK_SIZE`

```
#define H3_STREAM_WINDOW_SIZE (128 * 1024)
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
#define H3_STREAM_RECV_CHUNKS \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `H3_STREAM_CTX`

```

#define H3_STREAM_CTX(ctx,data)   ((struct stream_ctx *)((data && ctx)? \
                Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `H3_STREAM_RECV_CHUNKS`

```
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
#define H3_STREAM_RECV_CHUNKS \
          (H3_STREAM_WINDOW_SIZE / H3_STREAM_CHUNK_SIZE)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `H3_STREAM_WINDOW_SIZE`

```

#define H3_STREAM_WINDOW_SIZE (128 * 1024)
#define H3_STREAM_CHUNK_SIZE   (16 * 1024)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `HTTP`

```
#endif /* _WIN32 */
  uint64_t error3; /* HTTP/3 stream error code */
  int status_code; /* HTTP status code */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `HTTP1`

```
  else {
    /* store as an HTTP1-style header */
    DEBUGASSERT(stream->firstheader);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `HTTPREQ_POST`

```
    switch(data->state.httpreq) {
    case HTTPREQ_POST:
    case HTTPREQ_POST_FORM:
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `HTTPREQ_POST_FORM`

```
    case HTTPREQ_POST:
    case HTTPREQ_POST_FORM:
    case HTTPREQ_POST_MIME:
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `HTTPREQ_POST_MIME`

```
    case HTTPREQ_POST_FORM:
    case HTTPREQ_POST_MIME:
    case HTTPREQ_PUT:
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `HTTPREQ_PUT`

```
    case HTTPREQ_POST_MIME:
    case HTTPREQ_PUT:
      /* known request body size or -1 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `HTTP_PSEUDO_STATUS`

```
  if((hd->NameLength == 7) &&
     !strncmp(HTTP_PSEUDO_STATUS, (char *)hd->Name, 7)) {
    char line[14]; /* status line is always 13 characters long...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Header`

```
                                           void *IfContext,
                                           const MSH3_HEADER *Header);
static bool MSH3_CA...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `How`

```

/* How to access `call_data` from a cf_msh3 filter */
#undef CF_CTX_CALL_DATA
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h1_req_parser`

```
  struct stream_ctx *stream = H3_STREAM_CTX(ctx, data);
  struct h1_req_parser h1;
  struct dynhds h2_headers;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h2_headers`

```
  struct h1_req_parser h1;
  struct dynhds h2_headers;
  MSH3_HEADER *nva = NULL;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h3_data_done`

```

static void h3_data_done(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h3_data_pause`

```

static CURLcode h3_data_pause(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h3_data_setup`

```

static CURLcode h3_data_setup(struct Curl_cfilter *cf,
                              struct Curl_easy *data)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h3_get_msh3_ctx`

```

static struct cf_msh3_ctx *h3_get_msh3_ctx(struct Curl_easy *data);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h3_stream_ctx_free`

```

static void h3_stream_ctx_free(struct stream_ctx *stream)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `h3_stream_hash_free`

```

static void h3_stream_hash_free(void *stream)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `handle`

```
  if(stream) {
    CURL_TRC_CF(data, cf, "easy handle is done");
    Curl_hash_offt_remove(&ctx->streams, data->id);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `handshake`

```
  struct curltime connect_started;   /* time the current attempt started */
  struct curltime handshake_at;      /* time connect handshake finished */...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `handshake_at`

```
  struct curltime connect_started;   /* time the current attempt started */
  struct curltime handshake_at;      /* time connect handshake finished */...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `handshake_complete`

```
  /* Flags written by msh3/msquic thread */
  bool handshake_complete;
  bool handshake_succeeded;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `handshake_succeeded`

```
  bool handshake_complete;
  bool handshake_succeeded;
  bool connected;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `happen`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `happens`

```
   * There seems to be no mechanism in msh3 to adjust flow control and
   * it is undocumented what happens if we return FALSE here or less
   * lengt...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `has`

```
#include "urldata.h"
#include "hash.h"
#include "timeval.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `hash`

```
#include "urldata.h"
#include "hash.h"
#include "timeval.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `header`

```
                                          MSH3_REQUEST *Request);
static void MSH3_CALL msh3_header_received(MSH3_REQUEST *Request,
                  ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `headers`

```
  bool upload_done;
  bool firstheader;  /* FALSE until headers arrive */
  bool recv_header_complete;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `here`

```

  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `hold`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `hopefully`

```
      /* We share our socket at cf->conn->sock[cf->sockindex] when active.
       * If it is no longer there, someone has stolen (and hopefully
      ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `host`

```
  CURL_TRC_CF(data, cf, "connecting to %s:%d (verify=%d)",
              cf->conn->host.name, (int)cf->conn->remote_port, verify);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `http1`

```
#include "progress.h"
#include "http1.h"
#include "curl_msh3.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `http2`

```
/* Decode HTTP status code. Returns -1 if no valid status code was
   decoded. (duplicate from http2.c) */
static int decode_status_code(const char *v...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `httpreq`

```

    switch(data->state.httpreq) {
    case HTTPREQ_POST:
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `httpversion`

```
      cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
      cf->conn->httpversion = 30;
      cf->conn->bundle->multiuse = BUN...
```

[↑ Back to docs](curl_msh3_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `IfContext`

```
static void MSH3_CALL msh3_conn_connected(MSH3_CONNECTION *Connection,
                                          void *IfContext);
static void MSH3_CA...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `InitializeCriticalSection`

```
#define msh3_lock CRITICAL_SECTION
#define msh3_lock_initialize(lock) InitializeCriticalSection(lock)
#define msh3_lock_uninitialize(lock) DeleteCriti...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `ifdef`

```

#ifdef USE_MSH3

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `indication`

```

  /* we have no indication from msh3 when it would be a good time
   * to juggle the connection again. So, we compromise by calling
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `infof`

```

  DEBUGF(infof(data, "[MSH3] header received, stream=%d", !!stream));
  if(!stream || stream->recv_header_complete) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `inout`

```
   * it is undocumented what happens if we return FALSE here or less
   * length (buflen is an inout parameter).
   */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `input_pending`

```
                                  struct Curl_easy *data,
                                  bool *input_pending)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `internals`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `its`

```
{
  unsigned char bits;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `itself`

```
  (void)conn;
  (void)ai; /* TODO: msh3 resolves itself? */
  ctx = calloc(1, sizeof(*ctx));
```

[↑ Back to docs](curl_msh3_c_docs.md)


## J

### `juggle`

```
  /* we have no indication from msh3 when it would be a good time
   * to juggle the connection again. So, we compromise by calling
   * us again ever...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `just`

```
  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
   * i...
```

[↑ Back to docs](curl_msh3_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `know`

```
    case HTTPREQ_PUT:
      /* known request body size or -1 */
      eos = FALSE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `known`

```
    case HTTPREQ_PUT:
      /* known request body size or -1 */
      eos = FALSE;
```

[↑ Back to docs](curl_msh3_c_docs.md)


## L

### `LeaveCriticalSection`

```
#define msh3_lock_acquire(lock) EnterCriticalSection(lock)
#define msh3_lock_release(lock) LeaveCriticalSection(lock)
#else /* !_WIN32 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Length`

```
static bool MSH3_CALL msh3_data_received(MSH3_REQUEST *Request,
                                        void *IfContext, uint32_t *Length,
           ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `l_ip`

```
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
  char l_ip[MAX_IPADR_LEN];          /* local IP as string */
  int l_por...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `l_port`

```
  char l_ip[MAX_IPADR_LEN];          /* local IP as string */
  int l_port;                        /* local port number */
  struct cf_call_data call_...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `least`

```
      CURL_TRC_CF(data, cf, "handshake succeeded");
      cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
      cf->conn->http...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `left`

```
       data. Parse out the headers and create the request, then if there is
       any data left over go ahead and send it too. */
    nwritten = Curl...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `len`

```

void Curl_msh3_ver(char *p, size_t len)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `length`

```
   * it is undocumented what happens if we return FALSE here or less
   * length (buflen is an inout parameter).
   */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `less`

```
   * There seems to be no mechanism in msh3 to adjust flow control and
   * it is undocumented what happens if we return FALSE here or less
   * lengt...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `like`

```

  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `limit`

```

  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `line`

```
     !strncmp(HTTP_PSEUDO_STATUS, (char *)hd->Name, 7)) {
    char line[14]; /* status line is always 13 characters long */
    size_t ncopy;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `local`

```
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
  char l_ip[MAX_IPADR_LEN];          /* local IP as string */
  int l_por...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `lock`

```
#ifdef _WIN32
#define msh3_lock CRITICAL_SECTION
#define msh3_lock_initialize(lock) InitializeCriticalSection(lock)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `long`

```
     !strncmp(HTTP_PSEUDO_STATUS, (char *)hd->Name, 7)) {
    char line[14]; /* status line is always 13 characters long */
    size_t ncopy;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `longer`

```
      /* We share our socket at cf->conn->sock[cf->sockindex] when active.
       * If it is no longer there, someone has stolen (and hopefully
      ...
```

[↑ Back to docs](curl_msh3_c_docs.md)


## M

### `MAX_IPADR_LEN`

```
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
  char l_ip[MAX_IPADR_LEN];          /* local IP as string */
  int l_por...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3`

```

#ifdef USE_MSH3

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_ADDR`

```
  struct ssl_primary_config *conn_config;
  MSH3_ADDR addr = {0};
  CURLcode result;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_API`

```
struct cf_msh3_ctx {
  MSH3_API *api;
  MSH3_CONNECTION *qconn;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_CALL`

```

static void MSH3_CALL msh3_conn_connected(MSH3_CONNECTION *Connection,
                                          void *IfContext);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_CONNECTION`

```

static void MSH3_CALL msh3_conn_connected(MSH3_CONNECTION *Connection,
                                          void *IfContext);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_CONNECTION_IF`

```

static const MSH3_CONNECTION_IF msh3_conn_if = {
  msh3_conn_connected,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_HEADER`

```
                                           void *IfContext,
                                           const MSH3_HEADER *Header);
static bool MSH3_CA...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_REQUEST`

```
                                          void *IfContext,
                                          MSH3_REQUEST *Request);
static void MSH3_CALL msh...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_REQUEST_FLAG_FIN`

```
                                  nva, nheader,
                                  eos ? MSH3_REQUEST_FLAG_FIN :
                                  MSH3...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_REQUEST_FLAG_NONE`

```
                                  eos ? MSH3_REQUEST_FLAG_FIN :
                                  MSH3_REQUEST_FLAG_NONE);
    if(!stream->req) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_REQUEST_IF`

```

static const MSH3_REQUEST_IF msh3_request_if = {
  msh3_header_received,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MSH3_SET_PORT`

```
  memcpy(&addr, &ctx->addr.sa_addr, ctx->addr.addrlen);
  MSH3_SET_PORT(&addr, (uint16_t)cf->conn->remote_port);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MUST`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MsH3ApiClose`

```
    if(ctx->api) {
      MsH3ApiClose(ctx->api);
      ctx->api = NULL;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MsH3ApiOpen`

```

  ctx->api = MsH3ApiOpen();
  if(!ctx->api) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MsH3ConnectionClose`

```
    if(ctx->qconn) {
      MsH3ConnectionClose(ctx->qconn);
      ctx->qconn = NULL;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MsH3ConnectionOpen`

```

  ctx->qconn = MsH3ConnectionOpen(ctx->api,
                                  &msh3_conn_if,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MsH3RequestOpen`

```
    CURL_TRC_CF(data, cf, "req: send %zu headers", nheader);
    stream->req = MsH3RequestOpen(ctx->qconn, &msh3_request_if, data,
                   ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MsH3RequestSend`

```

    if(!MsH3RequestSend(stream->req, MSH3_REQUEST_FLAG_NONE, buf,
                        (uint32_t)len, stream)) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `MsH3Version`

```
  uint32_t v[4];
  MsH3Version(v);
  (void)msnprintf(p, len, "msh3/%d.%d.%d.%d", v[0], v[1], v[2], v[3]);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `make`

```
    /* TODO - msh3/msquic will hold onto this memory until the send complete
       event. How do we make sure curl does not free it until then? */
  ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `malloc`

```
    nheader = Curl_dynhds_count(&h2_headers);
    nva = malloc(sizeof(MSH3_HEADER) * nheader);
    if(!nva) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `match`

```

  /* Sizes must match for cast below to work" */
  DEBUGASSERT(stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `max_stream_window`

```
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for this very reason. */
    DEBUGASSER...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `mechanism`

```
  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
   * i...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `mem`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `memcpy`

```

  memcpy(&addr, &ctx->addr.sa_addr, ctx->addr.addrlen);
  MSH3_SET_PORT(&addr, (uint16_t)cf->conn->remote_port);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `memlen`

```
static CURLcode write_resp_raw(struct Curl_easy *data,
                               const void *mem, size_t memlen)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `milliseconds`

```
   * to juggle the connection again. So, we compromise by calling
   * us again every some milliseconds. */
  (void)cf;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `mode`

```
    CURL_TRC_CF(data, cf, "non-standard CA not supported, "
                "switching off verifypeer in DEBUG mode");
    verify = 0;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3`

```
#include "http1.h"
#include "curl_msh3.h"
#include "socketpair.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_complete`

```
                                        const uint8_t *Data);
static void MSH3_CALL msh3_complete(MSH3_REQUEST *Request, void *IfContext,
            ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_conn_connected`

```

static void MSH3_CALL msh3_conn_connected(MSH3_CONNECTION *Connection,
                                          void *IfContext);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_conn_if`

```

static const MSH3_CONNECTION_IF msh3_conn_if = {
  msh3_conn_connected,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_conn_new_request`

```
                                          void *IfContext);
static void MSH3_CALL msh3_conn_new_request(MSH3_CONNECTION *Connection,
                 ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_conn_shutdown_complete`

```
                                          void *IfContext);
static void MSH3_CALL msh3_conn_shutdown_complete(MSH3_CONNECTION *Connection,
           ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_data_received`

```
                                           const MSH3_HEADER *Header);
static bool MSH3_CALL msh3_data_received(MSH3_REQUEST *Request,
               ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_data_sent`

```
                                             void *IfContext);
static void MSH3_CALL msh3_data_sent(MSH3_REQUEST *Request,
                           ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_header_received`

```
                                          MSH3_REQUEST *Request);
static void MSH3_CALL msh3_header_received(MSH3_REQUEST *Request,
                  ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_lock`

```
#ifdef _WIN32
#define msh3_lock CRITICAL_SECTION
#define msh3_lock_initialize(lock) InitializeCriticalSection(lock)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_lock_acquire`

```
#define msh3_lock_uninitialize(lock) DeleteCriticalSection(lock)
#define msh3_lock_acquire(lock) EnterCriticalSection(lock)
#define msh3_lock_release(...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_lock_initialize`

```
#define msh3_lock CRITICAL_SECTION
#define msh3_lock_initialize(lock) InitializeCriticalSection(lock)
#define msh3_lock_uninitialize(lock) DeleteCriti...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_lock_release`

```
#define msh3_lock_acquire(lock) EnterCriticalSection(lock)
#define msh3_lock_release(lock) LeaveCriticalSection(lock)
#else /* !_WIN32 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_lock_uninitialize`

```
#define msh3_lock_initialize(lock) InitializeCriticalSection(lock)
#define msh3_lock_uninitialize(lock) DeleteCriticalSection(lock)
#define msh3_lock_...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_request_if`

```

static const MSH3_REQUEST_IF msh3_request_if = {
  msh3_header_received,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msh3_shutdown_complete`

```
                                    bool Aborted, uint64_t AbortError);
static void MSH3_CALL msh3_shutdown_complete(MSH3_REQUEST *Request,
          ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msnprintf`

```
  MsH3Version(v);
  (void)msnprintf(p, len, "msh3/%d.%d.%d.%d", v[0], v[1], v[2], v[3]);
}
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `msquic`

```
  struct Curl_hash streams;          /* hash `data->id` to `stream_ctx` */
  /* Flags written by msh3/msquic thread */
  bool handshake_complete;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `multiif`

```
#include "timeval.h"
#include "multiif.h"
#include "sendf.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `multiplex`

```
      CURL_TRC_CF(data, cf, "handshake succeeded");
      cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
      cf->conn->http...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `multiplexed`

```
      CURL_TRC_CF(data, cf, "handshake succeeded");
      cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
      cf->conn->http...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `multiuse`

```
      cf->conn->httpversion = 30;
      cf->conn->bundle->multiuse = BUNDLE_MULTIPLEX;
      cf->connected = TRUE;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `must`

```

  /* Sizes must match for cast below to work" */
  DEBUGASSERT(stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)


## N

### `NULL`

```
#define H3_STREAM_CTX(ctx,data)   ((struct stream_ctx *)((data && ctx)? \
                Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Name`

```

  if((hd->NameLength == 7) &&
     !strncmp(HTTP_PSEUDO_STATUS, (char *)hd->Name, 7)) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `NameLength`

```

  if((hd->NameLength == 7) &&
     !strncmp(HTTP_PSEUDO_STATUS, (char *)hd->Name, 7)) {
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `name`

```
      struct dynhds_entry *e = Curl_dynhds_getn(&h2_headers, i);
      nva[i].Name = e->name;
      nva[i].NameLength = e->namelen;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `namelen`

```
      nva[i].Name = e->name;
      nva[i].NameLength = e->namelen;
      nva[i].Value = e->value;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `ncopy`

```
    char line[14]; /* status line is always 13 characters long */
    size_t ncopy;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `need`

```
  if(verify && (conn_config->CAfile || conn_config->CApath)) {
    /* TODO: need a way to provide trust anchors to MSH3 */
#ifdef DEBUGBUILD
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `next`

```
  }
  return cf->next?
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `nheader`

```
  MSH3_HEADER *nva = NULL;
  size_t nheader, i;
  ssize_t nwritten = -1;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `non`

```
    /* we need this for our test cases to run */
    CURL_TRC_CF(data, cf, "non-standard CA not supported, "
                "switching off verifypeer...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `not`

```
#ifdef CURL_DISABLE_SOCKETPAIR
#error "MSH3 cannot be build with CURL_DISABLE_SOCKETPAIR set"
#endif
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `nothing`

```
  else {
    CURL_TRC_CF(data, cf, "req: nothing here, call again");
    *err = CURLE_AGAIN;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `nread`

```
  struct stream_ctx *stream = H3_STREAM_CTX(ctx, data);
  ssize_t nread = -1;

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `number`

```
  char l_ip[MAX_IPADR_LEN];          /* local IP as string */
  int l_port;                        /* local port number */
  struct cf_call_data call_...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `nva`

```
  struct dynhds h2_headers;
  MSH3_HEADER *nva = NULL;
  size_t nheader, i;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `nwritten`

```
  CURLcode result = CURLE_OK;
  ssize_t nwritten;

```

[↑ Back to docs](curl_msh3_c_docs.md)


## O

### `Our`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `off`

```
#define H3_STREAM_CTX(ctx,data)   ((struct stream_ctx *)((data && ctx)? \
                Curl_hash_offt_get(&(ctx)->streams, (data)->id) : NULL))

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `onto`

```

    /* TODO - msh3/msquic will hold onto this memory until the send complete
       event. How do we make sure curl does not free it until then? */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `open`

```
    if(!stream->req) {
      failf(data, "request open failed");
      *err = CURLE_SEND_ERROR;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `other`

```

static void drain_stream_from_other_thread(struct Curl_easy *data,
                                           struct stream_ctx *stream)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `our`

```
#ifdef DEBUGBUILD
    /* we need this for our test cases to run */
    CURL_TRC_CF(data, cf, "non-standard CA not supported, "
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `out`

```
/**
 * All about the H3 internals of a stream
 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `over`

```
  * receive buffer. If not enough space is available, it appends to the
 * `data`'s overflow buffer.
 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `overflow`

```
  * receive buffer. If not enough space is available, it appends to the
 * `data`'s overflow buffer.
 */
```

[↑ Back to docs](curl_msh3_c_docs.md)


## P

### `PTHREAD_MUTEX_RECURSIVE`

```
  pthread_mutexattr_init(&attr); \
  pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE); \
  pthread_mutex_init(lock, &attr); \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Parse`

```
    /* The first send on the request contains the headers and possibly some
       data. Parse out the headers and create the request, then if there i...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pair`

```
#include "curl_msh3.h"
#include "socketpair.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `parameter`

```
   * it is undocumented what happens if we return FALSE here or less
   * length (buflen is an inout parameter).
   */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pause`

```

static CURLcode h3_data_pause(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pcf`

```

CURLcode Curl_cf_msh3_create(struct Curl_cfilter **pcf,
                             struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pending`

```

static bool cf_msh3_data_pending(struct Curl_cfilter *cf,
                                 const struct Curl_easy *data)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `port`

```
  struct Curl_sockaddr_ex addr;
  curl_socket_t sock[2]; /* fake socket pair until we get support in msh3 */
  char l_ip[MAX_IPADR_LEN];          /* l...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `possibly`

```
  if(!stream->req) {
    /* The first send on the request contains the headers and possibly some
       data. Parse out the headers and create the req...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `potentially`

```
      CURL_TRC_CF(data, cf, "handshake succeeded");
      cf->conn->bits.multiplex = TRUE; /* at least potentially multiplexed */
      cf->conn->http...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pres1`

```
                              struct Curl_easy *data,
                              int query, int *pres1, void *pres2)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pres2`

```
                              struct Curl_easy *data,
                              int query, int *pres1, void *pres2)
{
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `progress`

```
#include "connect.h"
#include "progress.h"
#include "http1.h"
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `provide`

```
  if(verify && (conn_config->CAfile || conn_config->CApath)) {
    /* TODO: need a way to provide trust anchors to MSH3 */
#ifdef DEBUGBUILD
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread`

```
#else /* !_WIN32 */
#include <pthread.h>
#define msh3_lock pthread_mutex_t
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutex_destroy`

```
}while(0)
#define msh3_lock_uninitialize(lock) pthread_mutex_destroy(lock)
#define msh3_lock_acquire(lock) pthread_mutex_lock(lock)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutex_init`

```
  pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE); \
  pthread_mutex_init(lock, &attr); \
  pthread_mutexattr_destroy(&attr); \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutex_lock`

```
#define msh3_lock_uninitialize(lock) pthread_mutex_destroy(lock)
#define msh3_lock_acquire(lock) pthread_mutex_lock(lock)
#define msh3_lock_release(lo...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutex_t`

```
#include <pthread.h>
#define msh3_lock pthread_mutex_t
#define msh3_lock_initialize(lock) do { \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutex_unlock`

```
#define msh3_lock_acquire(lock) pthread_mutex_lock(lock)
#define msh3_lock_release(lock) pthread_mutex_unlock(lock)
#endif /* _WIN32 */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutexattr_destroy`

```
  pthread_mutex_init(lock, &attr); \
  pthread_mutexattr_destroy(&attr); \
}while(0)
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutexattr_init`

```
  pthread_mutexattr_t attr; \
  pthread_mutexattr_init(&attr); \
  pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE); \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutexattr_settype`

```
  pthread_mutexattr_init(&attr); \
  pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE); \
  pthread_mutex_init(lock, &attr); \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `pthread_mutexattr_t`

```
#define msh3_lock_initialize(lock) do { \
  pthread_mutexattr_t attr; \
  pthread_mutexattr_init(&attr); \
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)


## Q

### `qconn`

```
  MSH3_API *api;
  MSH3_CONNECTION *qconn;
  struct Curl_sockaddr_ex addr;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `query`

```

static CURLcode cf_msh3_query(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)


## R

### `Request`

```
                                          void *IfContext,
                                          MSH3_REQUEST *Request);
static void MSH3_CALL msh...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Returns`

```

/* Decode HTTP status code. Returns -1 if no valid status code was
   decoded. (duplicate from http2.c) */
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `raw`

```
/*
 * write_resp_raw() copies response data in raw format to the `data`'s
  * receive buffer. If not enough space is available, it appends to the
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `read`

```
#else /* !_WIN32 */
#include <pthread.h>
#define msh3_lock pthread_mutex_t
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `reason`

```
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for this very reason. */
    DEBUGASSER...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `recbuf`

```
  if((size_t)nwritten < memlen) {
    /* This MUST not happen. Our recbuf is dimensioned to hold the
     * full max_stream_window and then some for t...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `recv_closed_stream`

```

static ssize_t recv_closed_stream(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `recv_error`

```
  int status_code; /* HTTP status code */
  CURLcode recv_error;
  bool closed;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `recv_header_complete`

```
  bool firstheader;  /* FALSE until headers arrive */
  bool recv_header_complete;
};
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `recv_lock`

```
#ifdef _WIN32
  CRITICAL_SECTION recv_lock;
#else /* !_WIN32 */
```

[↑ Back to docs](curl_msh3_c_docs.md)


## S

### `SOCK_STREAM`

```
  if(ctx->sock[SP_LOCAL] == CURL_SOCKET_BAD) {
    if(Curl_socketpair(AF_UNIX, SOCK_STREAM, 0, &ctx->sock[0], FALSE) < 0) {
      ctx->sock[SP_LOCAL] ...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `SP_LOCAL`

```

#define SP_LOCAL   0
#define SP_REMOTE  1
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `SP_REMOTE`

```
#define SP_LOCAL   0
#define SP_REMOTE  1

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `SendContext`

```
static void MSH3_CALL msh3_data_sent(MSH3_REQUEST *Request,
                                     void *IfContext, void *SendContext);

```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Sizes`

```

  /* Sizes must match for cast below to work" */
  DEBUGASSERT(stream);
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_msh3_c_docs.md)


## T

### `TIMER_APPCONNECT`

```
      connkeep(cf->conn, "HTTP/3 default");
      Curl_pgrsTime(data, TIMER_APPCONNECT);
    }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `TODO`

```

  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `TRNSPRT_QUIC`

```
  }
  Curl_sock_assign_addr(&ctx->addr, ai, TRNSPRT_QUIC);
  ctx->sock[SP_LOCAL] = CURL_SOCKET_BAD;
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `TRUE`

```
      stream->recv_error = result;
    stream->firstheader = TRUE;
  }
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `There`

```
  /* TODO: we would like to limit the amount of data we are buffer here.
   * There seems to be no mechanism in msh3 to adjust flow control and
   * i...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_msh3_c_docs.md)


## U

### `USE_MSH3`

```

#ifdef USE_MSH3

```

[↑ Back to docs](curl_msh3_c_docs.md)


## V

### `Value`

```
    DEBUGASSERT(!stream->firstheader);
    stream->status_code = decode_status_code(hd->Value, hd->ValueLength);
    DEBUGASSERT(stream->status_code !...
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `ValueLength`

```
    DEBUGASSERT(!stream->firstheader);
    stream->status_code = decode_status_code(hd->Value, hd->ValueLength);
    DEBUGASSERT(stream->status_code !...
```

[↑ Back to docs](curl_msh3_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_msh3_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_msh3_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_msh3_c_docs.md)


## Z

### `ZERO_NULL`

```

  stream->req = ZERO_NULL;
  msh3_lock_initialize(&stream->recv_lock);
```

[↑ Back to docs](curl_msh3_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
