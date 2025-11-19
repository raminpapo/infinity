# Keywords Index: c-hyper.c

**Source:** `third_party/curl/lib/c-hyper.c`
**Total Keywords:** 500

---


## A

### `ALPN`

```
  if(conn->alpn == CURL_HTTP_VERSION_2) {
    failf(data, "ALPN protocol h2 not supported with Hyper");
    result = CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `API`

```
 * Hyper does not consider the status line, the first line in an HTTP/1
 * response, to be a header. The libcurl API does. This function sends the
 * ...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Accept`

```
  CURLcode result;
  const char *p_accept; /* Accept: string */
  const char *method;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Add`

```

  /* Add collecting of headers written to client. For a new connection,
   * we might have done that already, but reuse
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Alive`

```
     !Curl_checkProxyheaders(data, conn, STRCONST("Proxy-Connection"))) {
    result = Curl_hyper_header(data, headers, "Proxy-Connection: Keep-Alive"...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Alt`

```
#ifndef CURL_DISABLE_ALTSVC
  if(conn->bits.altused && !Curl_checkheaders(data, STRCONST("Alt-Used"))) {
    char *altused = aprintf("Alt-Used: %s:%d\...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Always`

```

  /* Always consider the DO phase done after this function call, even if there
     may be parts of the request that is not yet sent, since we can de...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `above`

```

    /* if the "complete" above did produce more than the closing line,
       parse the added headers */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `accept_encoding`

```
     data->set.str[STRING_ENCODING]) {
    Curl_safefree(data->state.aptr.accept_encoding);
    data->state.aptr.accept_encoding =
```

[↑ Back to docs](c-hyper_c_docs.md)

### `add`

```

static CURLcode cr_hyper_add(struct Curl_easy *data);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `added`

```
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
     * response heade...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `after`

```

  /* Always consider the DO phase done after this function call, even if there
     may be parts of the request that is not yet sent, since we can de...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `again`

```
    /* Hyper does chunked decoding itself. If it was added during
     * response header processing, remove it again. */
    Curl_cwriter_remove_by_na...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `all`

```
 * response, to be a header. The libcurl API does. This function sends the
 * status line in the header callback. */
static CURLcode status_line(struc...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `alpn`

```
  }
  if(conn->alpn == CURL_HTTP_VERSION_2) {
    failf(data, "ALPN protocol h2 not supported with Hyper");
```

[↑ Back to docs](c-hyper_c_docs.md)

### `already`

```

    /* the headers are already received */
    hyper_headers_foreach(headers, hyper_each_header, data);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `altused`

```
#ifndef CURL_DISABLE_ALTSVC
  if(conn->bits.altused && !Curl_checkheaders(data, STRCONST("Alt-Used"))) {
    char *altused = aprintf("Alt-Used: %s:%d\...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `always`

```
        if(!k->bodywritten) {
          /* hyper does not always call the body write callback */
          result = Curl_http_firstwrite(data);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_c_docs.md)

### `any`

```
          /* bump headerbytecount to avoid the count remaining at zero and
             appearing to not having read anything from the peer at all */
...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `anything`

```
          /* bump headerbytecount to avoid the count remaining at zero and
             appearing to not having read anything from the peer at all */
...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `appearing`

```
          /* bump headerbytecount to avoid the count remaining at zero and
             appearing to not having read anything from the peer at all */
...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `aprintf`

```
{
  char *req = aprintf("%s %s HTTP/1.1\r\n", method, path);
  if(!req)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `aptr`

```

  if(data->state.aptr.host) {
    result = Curl_hyper_header(data, headers, data->state.aptr.host);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_c_docs.md)

### `arg`

```

static CURLcode request_target(struct Curl_easy *data,
                               struct connectdata *conn,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](c-hyper_c_docs.md)

### `auth`

```
      infof(data, "Connection closed while negotiating NTLM");
      data->state.authproblem = TRUE;
      Curl_safefree(data->req.newurl);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `authentication`

```

    /* Curl_http_auth_act() checks what authentication methods that are
     * available and decides which one (if any) to use. It will set 'newurl'
```

[↑ Back to docs](c-hyper_c_docs.md)

### `authneg`

```

  if(data->req.upload_chunky && data->req.authneg) {
    data->req.upload_chunky = TRUE;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `authproblem`

```
      infof(data, "Connection closed while negotiating NTLM");
      data->state.authproblem = TRUE;
      Curl_safefree(data->req.newurl);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `authproxy`

```
    if(data->state.hconnect && (data->req.httpcode/100 != 2) &&
       data->state.authproxy.done) {
      data->req.done = TRUE;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `avoid`

```
        case HYPERE_INVALID_PEER_MESSAGE:
          /* bump headerbytecount to avoid the count remaining at zero and
             appearing to not hav...
```

[↑ Back to docs](c-hyper_c_docs.md)


## B

### `Both`

```

  /* "Both the `io` and the `options` are consumed in this function call" */
  handshake = hyper_clientconn_handshake(io, options);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `background`

```
      else {
        /* A background task for hyper; ignore */
        continue;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `bail`

```
  if(data->state.hresult)
    infof(data, "ERROR in 1xx, bail out");
}
```

[↑ Back to docs](c-hyper_c_docs.md)

### `based`

```
/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1.1...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `bits`

```
    struct connectdata *conn = data->conn;
    if(conn->bits.close &&
       (((data->req.httpcode == 401) &&
```

[↑ Back to docs](c-hyper_c_docs.md)

### `blank`

```
    if(result)
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
```

[↑ Back to docs](c-hyper_c_docs.md)

### `block`

```
  if(result == CURLE_AGAIN) {
    /* would block, register interest */
    DEBUGF(infof(data, "Curl_hyper_recv(%zu) -> EAGAIN", buflen));
```

[↑ Back to docs](c-hyper_c_docs.md)

### `body`

```

static int hyper_body_chunk(void *userdata, const hyper_buf *chunk)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `bodywritten`

```

  if(!k->bodywritten) {
#if defined(USE_NTLM)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `bool`

```
  size_t vlen;
  bool newline = TRUE;
  int numh = 0;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `break`

```
      *didwhat = KEEP_RECV;
      break;
    }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `buf`

```
size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `buflen`

```
size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `built`

```
#ifdef HAVE_LIBZ
  /* we only consider transfer-encoding magic if libz support is built-in */
  result = Curl_transferencode(data);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `bump`

```

  result = Curl_bump_headersize(data, len, FALSE);
  if(result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `bytecount`

```
        case HYPERE_UNEXPECTED_EOF:
          if(!data->req.bytecount)
            result = CURLE_GOT_NOTHING;
```

[↑ Back to docs](c-hyper_c_docs.md)


## C

### `CLIENTWRITE_1XX`

```
  if(data->req.httpcode/100 == 1)
    writetype |= CLIENTWRITE_1XX;
  result = Curl_client_write(data, writetype, headp, len);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CLIENTWRITE_BODY`

```
  }
  result = Curl_client_write(data, CLIENTWRITE_BODY, buf, len);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `CLIENTWRITE_CONNECT`

```
  if(data->state.hconnect)
    writetype |= CLIENTWRITE_CONNECT;
  if(data->req.httpcode/100 == 1)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CLIENTWRITE_HEADER`

```

  writetype = CLIENTWRITE_HEADER;
  if(data->state.hconnect)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CLIENTWRITE_STATUS`

```

  writetype = CLIENTWRITE_HEADER|CLIENTWRITE_STATUS;
  if(data->state.hconnect)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CONNECT`

```
  if(data->state.hconnect)
    writetype |= CLIENTWRITE_CONNECT;
  if(data->req.httpcode/100 == 1)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CRLF`

```
/*
 * Given a full header line "name: value" (optional CRLF in the input, should
 * be in the output), add to Hyper and send to the debug callback.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
  if(result) {
    data->state.hresult = CURLE_ABORTED_BY_CALLBACK;
    return HYPER_ITER_BREAK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_AGAIN`

```
                          (char *)buf, buflen, &nread);
  if(result == CURLE_AGAIN) {
    /* would block, register interest */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
      /* this is fine if we already added at least one header */
      return numh ? CURLE_OK : CURLE_BAD_FUNCTION_ARGUMENT;
    nlen = p - n;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_GOT_NOTHING`

```
          if(!data->req.bytecount)
            result = CURLE_GOT_NOTHING;
          else
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_HTTP_RETURNED_ERROR`

```
        failf(data, "Expected 101, got %u", k->httpcode);
        result = CURLE_HTTP_RETURNED_ERROR;
        break;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_OK`

```
  struct SingleRequest *k = &data->req;
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      failf(data, "hyperstream: body foreach failed");
      result = CURLE_OUT_OF_MEMORY;
      break;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_RECV_ERROR`

```
          else
            result = CURLE_RECV_ERROR;
          break;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_TOO_LARGE`

```
    failf(data, "Too long response header");
    data->state.hresult = CURLE_TOO_LARGE;
    return HYPER_ITER_BREAK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
          data->req.headerbytecount++;
          result = CURLE_UNSUPPORTED_PROTOCOL; /* maybe */
          break;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLE_WRITE_ERROR`

```
    result = hyper_each_header(data, NULL, 0, NULL, 0) ?
      CURLE_WRITE_ERROR : CURLE_OK;
    if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLINFO_HEADER_IN`

```

  Curl_debug(data, CURLINFO_HEADER_IN, headp, len);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
    return CURLE_OUT_OF_MEMORY;
  Curl_debug(data, CURLINFO_HEADER_OUT, req, strlen(req));
  free(req);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLPROTO_WS`

```

  if(!result && conn->handler->protocol&(CURLPROTO_WS|CURLPROTO_WSS))
    result = Curl_ws_request(data, headers);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLPROTO_WSS`

```

  if(!result && conn->handler->protocol&(CURLPROTO_WS|CURLPROTO_WSS))
    result = Curl_ws_request(data, headers);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_CR_PROTOCOL`

```
  result = Curl_creader_create(&reader, data, &cr_hyper_protocol,
                               CURL_CR_PROTOCOL);
  if(!result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_CSELECT_IN`

```

  if(select_res & CURL_CSELECT_IN) {
    if(h->read_waker)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_CSELECT_OUT`

```
  }
  if(select_res & CURL_CSELECT_OUT) {
    if(h->write_waker)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```

#ifndef CURL_DISABLE_ALTSVC
  if(conn->bits.altused && !Curl_checkheaders(data, STRCONST("Alt-Used"))) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_HYPER)

```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
  if(data->state.aptr.proxyuserpwd) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
    if(http_version == HYPER_HTTP_VERSION_1_0)
      data->state.httpwant = CURL_HTTP_VERSION_1_0;

```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
  }
  if(conn->alpn == CURL_HTTP_VERSION_2) {
    failf(data, "ALPN protocol h2 not supported with Hyper");
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```

  if(name_len + value_len + 2 > CURL_MAX_HTTP_HEADER) {
    failf(data, "Too long response header");
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURL_XFER_SENDRECV`

```

  Curl_xfer_setup1(data, CURL_XFER_SENDRECV, -1, TRUE);
  conn->datastream = Curl_hyper_stream;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `CURLcode`

```

static CURLcode cr_hyper_add(struct Curl_easy *data);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Connection`

```
         (conn->proxy_ntlm_state == NTLMSTATE_TYPE2)))) {
      infof(data, "Connection closed while negotiating NTLM");
      data->state.authproblem...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Couldn`

```
    if(!data->hyp.read_waker) {
      failf(data, "Couldn't make the read hyper_context_waker");
      return HYPER_IO_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl`

```

/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1....
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_HttpReq`

```
                                 hyper_request *hyperreq,
                                 Curl_HttpReq httpreq)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_add_custom_headers`

```

  result = Curl_add_custom_headers(data, FALSE, headers);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_add_timecondition`

```

  result = Curl_add_timecondition(data, headers);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_bump_headersize`

```

  result = Curl_bump_headersize(data, len, FALSE);
  if(result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_checkProxyheaders`

```
     !Curl_checkheaders(data, STRCONST("Proxy-Connection")) &&
     !Curl_checkProxyheaders(data, conn, STRCONST("Proxy-Connection"))) {
    result = ...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_checkheaders`

```

  p_accept = Curl_checkheaders(data,
                               STRCONST("Accept"))?NULL:"Accept: */*\r\n";
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_client_read`

```

  result = Curl_client_read(data, xfer_ulbuf, xfer_ulblen, &fillcount, &eos);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_client_start`

```
  *done = TRUE;
  result = Curl_client_start(data);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_client_write`

```
    writetype |= CLIENTWRITE_1XX;
  result = Curl_client_write(data, writetype, headp, len);
  if(result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_conn_recv`

```
  DEBUGF(infof(data, "Curl_hyper_recv(%zu)", buflen));
  result = Curl_conn_recv(data, io_ctx->sockindex,
                          (char *)buf, bufle...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_conn_send`

```
  DEBUGF(infof(data, "Curl_hyper_send(%zu)", buflen));
  result = Curl_conn_send(data, io_ctx->sockindex,
                          (void *)buf, bufle...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader`

```
static CURLcode cr_hyper_unpause(struct Curl_easy *data,
                                 struct Curl_creader *reader)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_add`

```
  if(!result)
    result = Curl_creader_add(data, reader);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_create`

```

  result = Curl_creader_create(&reader, data, &cr_hyper_protocol,
                               CURL_CR_PROTOCOL);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_close`

```
  Curl_creader_def_read,
  Curl_creader_def_close,
  Curl_creader_def_needs_rewind,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_done`

```
  Curl_creader_def_is_paused,
  Curl_creader_def_done,
  sizeof(struct Curl_creader)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_init`

```
  "cr-hyper",
  Curl_creader_def_init,
  Curl_creader_def_read,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_is_paused`

```
  cr_hyper_unpause,
  Curl_creader_def_is_paused,
  Curl_creader_def_done,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_needs_rewind`

```
  Curl_creader_def_close,
  Curl_creader_def_needs_rewind,
  Curl_creader_def_total_length,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_read`

```
  Curl_creader_def_init,
  Curl_creader_def_read,
  Curl_creader_def_close,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_resume_from`

```
  Curl_creader_def_total_length,
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_rewind`

```
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
  cr_hyper_unpause,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_def_total_length`

```
  Curl_creader_def_needs_rewind,
  Curl_creader_def_total_length,
  Curl_creader_def_resume_from,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_creader_free`

```
  if(result && reader)
    Curl_creader_free(data, reader);
  return result;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_crtype`

```
/* Hyper client reader, handling unpausing */
static const struct Curl_crtype cr_hyper_protocol = {
  "cr-hyper",
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_cwriter_remove_by_name`

```
     * response header processing, remove it again. */
    Curl_cwriter_remove_by_name(data, "chunked");
  }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_debug`

```

  Curl_debug(data, CURLINFO_HEADER_IN, headp, len);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_addf`

```
  if(name_len) {
    if(Curl_dyn_addf(&data->state.headerb, "%.*s: %.*s\r\n",
                     (int) name_len, name, (int) value_len, value))
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_addn`

```
  else {
    if(Curl_dyn_addn(&data->state.headerb, STRCONST("\r\n")))
      return HYPER_ITER_BREAK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_free`

```

  Curl_dyn_free(&r);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&r, DYN_HTTP_REQUEST);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_len`

```
  }
  len = Curl_dyn_len(&data->state.headerb);
  headp = Curl_dyn_ptr(&data->state.headerb);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_ptr`

```
  len = Curl_dyn_len(&data->state.headerb);
  headp = Curl_dyn_ptr(&data->state.headerb);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_reset`

```

  Curl_dyn_reset(&data->state.headerb);
  if(name_len) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_dyn_uptr`

```

  if(hyper_request_set_uri(req, (uint8_t *)Curl_dyn_uptr(&r),
                                       Curl_dyn_len(&r))) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_easy`

```

static CURLcode cr_hyper_add(struct Curl_easy *data);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_headers_init`

```
   * or multiplex needs it here as well. */
  result = Curl_headers_init(data);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http`

```

  result = Curl_http_header(data, headp, len);
  if(result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_auth_act`

```

    /* Curl_http_auth_act() checks what authentication methods that are
     * available and decides which one (if any) to use. It will set 'newurl'
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_cookies`

```

  result = Curl_http_cookies(data, conn, &req);
  if(!result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_exp100_got100`

```
      if(data->req.httpcode < 400) {
        Curl_http_exp100_got100(data);
        if(data->hyp.send_body_waker) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_exp100_is_selected`

```
#endif
    if(Curl_http_exp100_is_selected(data)) {
      if(data->req.httpcode < 400) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_firstwrite`

```
    else
      result = Curl_http_firstwrite(data);
    if(result || data->req.done) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_header`

```

  result = Curl_http_header(data, headp, len);
  if(result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_host`

```

  result = Curl_http_host(data, conn);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_method`

```

  Curl_http_method(data, conn, &method, &httpreq);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_output_auth`

```
    }
    result = Curl_http_output_auth(data, conn, method, httpreq,
                                   (pq ? pq : data->state.up.path), FALSE);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_range`

```

  result = Curl_http_range(data, httpreq);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_req_complete`

```
    Curl_dyn_init(&req, DYN_HTTP_REQUEST);
    result = Curl_http_req_complete(data, &req, httpreq);
    if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_req_set_reader`

```

  result = Curl_http_req_set_reader(data, httpreq, &te);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_size`

```
{
  CURLcode result = Curl_http_size(data);
  if(!result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_statusline`

```

    result = Curl_http_statusline(data, conn);
    if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_target`

```

  result = Curl_http_target(data, conn, &r);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_http_useragent`

```

  result = Curl_http_useragent(data);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_hyper_done`

```

void Curl_hyper_done(struct Curl_easy *data)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_hyper_header`

```

CURLcode Curl_hyper_header(struct Curl_easy *data, hyper_headers *headers,
                           const char *line)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_hyper_recv`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_hyper_send`

```

size_t Curl_hyper_send(void *userp, hyper_context *ctx,
                       const uint8_t *buf, size_t buflen)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_hyper_stream`

```

CURLcode Curl_hyper_stream(struct Curl_easy *data,
                           struct connectdata *conn,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_multi_xfer_ulbuf_borrow`

```

  result = Curl_multi_xfer_ulbuf_borrow(data, &xfer_ulbuf, &xfer_ulblen);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_multi_xfer_ulbuf_release`

```
out:
  Curl_multi_xfer_ulbuf_release(data, xfer_ulbuf);
  data->state.hresult = result;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
    data->req.writebytecount += fillcount;
    Curl_pgrsSetUploadCounter(data, data->req.writebytecount);
    rc = HYPER_POLL_READY;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
  if((httpreq == HTTPREQ_GET) || (httpreq == HTTPREQ_HEAD))
    Curl_pgrsSetUploadSize(data, 0); /* no request body */
  else {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_read`

```
  else if(result) {
    failf(data, "Curl_read failed");
    return HYPER_IO_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_req_abort_sending`

```
      else { /* >= 4xx */
        Curl_req_abort_sending(data);
      }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_safefree`

```
      data->state.authproblem = TRUE;
      Curl_safefree(data->req.newurl);
    }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_transferencode`

```
  /* we only consider transfer-encoding magic if libz support is built-in */
  result = Curl_transferencode(data);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_use_http_1_1plus`

```

  if(!Curl_use_http_1_1plus(data, conn)) {
    if(HYPERE_OK != hyper_request_set_version(req,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_write`

```
  else if(result) {
    failf(data, "Curl_write failed");
    return HYPER_IO_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_ws_accept`

```
        /* verify the response */
        result = Curl_ws_accept(data, NULL, 0);
        if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_ws_request`

```
  if(!result && conn->handler->protocol&(CURLPROTO_WS|CURLPROTO_WSS))
    result = Curl_ws_request(data, headers);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Curl_xfer_setup1`

```

  Curl_xfer_setup1(data, CURL_XFER_SENDRECV, -1, TRUE);
  conn->datastream = Curl_hyper_stream;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `call`

```
 * response, to be a header. The libcurl API does. This function sends the
 * status line in the header callback. */
static CURLcode status_line(struc...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `callback`

```
 * response, to be a header. The libcurl API does. This function sends the
 * status line in the header callback. */
static CURLcode status_line(struc...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `called`

```

/* called on 1xx responses */
static void http1xx_cb(void *arg, struct hyper_response *resp)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `can`

```
  /* Always consider the DO phase done after this function call, even if there
     may be parts of the request that is not yet sent, since we can dea...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `case`

```
        switch(code) {
        case HYPERE_ABORTED_BY_CALLBACK:
          result = CURLE_OK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `certain`

```

/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1....
```

[↑ Back to docs](c-hyper_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "sendf.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `char`

```
  result = Curl_conn_recv(data, io_ctx->sockindex,
                          (char *)buf, buflen, &nread);
  if(result == CURLE_AGAIN) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `check`

```

  /* We need to set 'httpcodeq' for functions that check the response code in
     a single place. */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `checks`

```

    /* Curl_http_auth_act() checks what authentication methods that are
     * available and decides which one (if any) to use. It will set 'newurl'
```

[↑ Back to docs](c-hyper_c_docs.md)

### `chunk`

```

static int hyper_body_chunk(void *userdata, const hyper_buf *chunk)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `chunked`

```
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
     * response heade...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `clear`

```

  /* clear userpwd and proxyuserpwd to avoid reusing old credentials
   * from reused connections */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `client`

```
    writetype |= CLIENTWRITE_1XX;
  result = Curl_client_write(data, writetype, headp, len);
  if(result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `close`

```
    struct connectdata *conn = data->conn;
    if(conn->bits.close &&
       (((data->req.httpcode == 401) &&
```

[↑ Back to docs](c-hyper_c_docs.md)

### `closed`

```
         (conn->proxy_ntlm_state == NTLMSTATE_TYPE2)))) {
      infof(data, "Connection closed while negotiating NTLM");
      data->state.authproblem...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `closing`

```

    /* if the "complete" above did produce more than the closing line,
       parse the added headers */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `code`

```

static CURLcode cr_hyper_add(struct Curl_easy *data);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `collecting`

```

  /* Add collecting of headers written to client. For a new connection,
   * we might have done that already, but reuse
```

[↑ Back to docs](c-hyper_c_docs.md)

### `colon`

```
    nlen = p - n;
    p++; /* move past the colon */
    while(*p == ' ')
```

[↑ Back to docs](c-hyper_c_docs.md)

### `complete`

```
    Curl_dyn_init(&req, DYN_HTTP_REQUEST);
    result = Curl_http_req_complete(data, &req, httpreq);
    if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `configuration`

```
/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1.1...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `conn`

```
  struct Curl_easy *data = io_ctx->data;
  struct connectdata *conn = data->conn;
  CURLcode result;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `conn_to_host`

```
    char *altused = aprintf("Alt-Used: %s:%d\r\n",
                            conn->conn_to_host.name, conn->conn_to_port);
    if(!altused) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `conn_to_port`

```
    char *altused = aprintf("Alt-Used: %s:%d\r\n",
                            conn->conn_to_host.name, conn->conn_to_port);
    if(!altused) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `connectdata`

```
  struct Curl_easy *data = io_ctx->data;
  struct connectdata *conn = data->conn;
  CURLcode result;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `connection`

```

  /* Add collecting of headers written to client. For a new connection,
   * we might have done that already, but reuse
```

[↑ Back to docs](c-hyper_c_docs.md)

### `connections`

```
  /* clear userpwd and proxyuserpwd to avoid reusing old credentials
   * from reused connections */
  Curl_safefree(data->state.aptr.userpwd);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `consider`

```
/*
 * Hyper does not consider the status line, the first line in an HTTP/1
 * response, to be a header. The libcurl API does. This function sends the
```

[↑ Back to docs](c-hyper_c_docs.md)

### `const`

```
size_t Curl_hyper_send(void *userp, hyper_context *ctx,
                       const uint8_t *buf, size_t buflen)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `constructed`

```
 * Curl_http() gets called from the generic multi_do() function when an HTTP
 * request is to be performed. This creates and sends a properly construc...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `consumed`

```

  /* "Both the `io` and the `options` are consumed in this function call" */
  handshake = hyper_clientconn_handshake(io, options);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `content_encoding`

```
#include "progress.h"
#include "content_encoding.h"
#include "ws.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `continue`

```
        /* A background task for hyper; ignore */
        continue;
      }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `cookies`

```

static CURLcode cookies(struct Curl_easy *data,
                        struct connectdata *conn,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `could`

```
    if(result)
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
```

[↑ Back to docs](c-hyper_c_docs.md)

### `count`

```
        case HYPERE_UNEXPECTED_EOF:
          if(!data->req.bytecount)
            result = CURLE_GOT_NOTHING;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `cr_hyper_add`

```

static CURLcode cr_hyper_add(struct Curl_easy *data);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `cr_hyper_protocol`

```
/* Hyper client reader, handling unpausing */
static const struct Curl_crtype cr_hyper_protocol = {
  "cr-hyper",
```

[↑ Back to docs](c-hyper_c_docs.md)

### `cr_hyper_unpause`

```

static CURLcode cr_hyper_unpause(struct Curl_easy *data,
                                 struct Curl_creader *reader)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `create`

```
 * Curl_http() gets called from the generic multi_do() function when an HTTP
 * request is to be performed. This creates and sends a properly construc...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `creates`

```
 * Curl_http() gets called from the generic multi_do() function when an HTTP
 * request is to be performed. This creates and sends a properly construc...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `credentials`

```

  /* clear userpwd and proxyuserpwd to avoid reusing old credentials
   * from reused connections */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `ctx`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `curl_setup`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](c-hyper_c_docs.md)


## D

### `DEBUGASSERT`

```
  ssize_t nread;
  DEBUGASSERT(conn);
  (void)ctx;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "Curl_hyper_recv(%zu)", buflen));
  result = Curl_conn_recv(data, io_ctx->sockindex,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `DYN_HTTP_REQUEST`

```

  Curl_dyn_init(&r, DYN_HTTP_REQUEST);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `dance`

```

  infof(data, "Time for the Hyper dance");
  memset(h, 0, sizeof(struct hyptransfer));
```

[↑ Back to docs](c-hyper_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `data`

```
#include <hyper.h>
#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `datastream`

```
  Curl_xfer_setup1(data, CURL_XFER_SENDRECV, -1, TRUE);
  conn->datastream = Curl_hyper_stream;

```

[↑ Back to docs](c-hyper_c_docs.md)

### `deal`

```
  /* Always consider the DO phase done after this function call, even if there
     may be parts of the request that is not yet sent, since we can dea...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](c-hyper_c_docs.md)

### `debug_request`

```

static CURLcode debug_request(struct Curl_easy *data,
                              const char *method,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `decides`

```
    /* Curl_http_auth_act() checks what authentication methods that are
     * available and decides which one (if any) to use. It will set 'newurl'
 ...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `decoding`

```
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
     * response heade...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `deductheadercount`

```

    k->deductheadercount =
      (100 <= http_status && 199 >= http_status)?k->headerbytecount:0;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `default`

```
          break;
        default:
          result = CURLE_RECV_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_HYPER)

```

[↑ Back to docs](c-hyper_c_docs.md)

### `defines`

```
/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1.1...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_c_docs.md)

### `did`

```
                           struct connectdata *conn,
                           int *didwhat,
                           int select_res)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `didwhat`

```
                           struct connectdata *conn,
                           int *didwhat,
                           int select_res)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `disableexpect`

```
      infof(data, "Got 417 while waiting for a 100");
      data->state.disableexpect = TRUE;
      data->req.newurl = strdup(data->state.url);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `does`

```
/*
 * Hyper does not consider the status line, the first line in an HTTP/1
 * response, to be a header. The libcurl API does. This function sends the
```

[↑ Back to docs](c-hyper_c_docs.md)

### `done`

```
    if(data->state.hconnect && (data->req.httpcode/100 != 2) &&
       data->state.authproxy.done) {
      data->req.done = TRUE;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `download`

```
  if((httpreq == HTTPREQ_GET) || (httpreq == HTTPREQ_HEAD)) {
    /* HTTP GET/HEAD download */
    Curl_pgrsSetUploadSize(data, 0); /* nothing */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `during`

```
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
     * response heade...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `dynbuf`

```
  CURLcode result;
  struct dynbuf r;

```

[↑ Back to docs](c-hyper_c_docs.md)


## E

### `EAGAIN`

```
    /* would block, register interest */
    DEBUGF(infof(data, "Curl_hyper_recv(%zu) -> EAGAIN", buflen));
    if(data->hyp.read_waker)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `ERROR`

```
      failf(data, "Couldn't make the read hyper_context_waker");
      return HYPER_IO_ERROR;
    }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Encoding`

```

  if(!Curl_checkheaders(data, STRCONST("Accept-Encoding")) &&
     data->set.str[STRING_ENCODING]) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Expected`

```
      else {
        failf(data, "Expected 101, got %u", k->httpcode);
        result = CURLE_HTTP_RETURNED_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `early`

```
    if(result || data->req.done) {
      infof(data, "Return early from hyper_body_chunk");
      data->state.hresult = result;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `else`

```
  }
  else if(result) {
    failf(data, "Curl_read failed");
```

[↑ Back to docs](c-hyper_c_docs.md)

### `empty`

```
/*
 * Hyper does not pass on the last empty response header. The libcurl API
 * does. This function sends an empty header in the header callback.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `empty_header`

```
 */
static CURLcode empty_header(struct Curl_easy *data)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `encoding`

```
#include "progress.h"
#include "content_encoding.h"
#include "ws.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif

```

[↑ Back to docs](c-hyper_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif

```

[↑ Back to docs](c-hyper_c_docs.md)

### `ending`

```
      else { /* >= 4xx */
        Curl_req_abort_sending(data);
      }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `enum`

```

typedef enum {
    USERDATA_NOT_SET = 0, /* for tasks with no userdata set; must be zero */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `eos`

```
  size_t xfer_ulblen;
  bool eos;
  int rc = HYPER_POLL_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `errbuf`

```
      else {
        uint8_t errbuf[256];
        size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
```

[↑ Back to docs](c-hyper_c_docs.md)

### `errlen`

```
        uint8_t errbuf[256];
        size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
        hyper_code code = hyper_error_code(h...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `error`

```
    if(t == HYPER_TASK_ERROR) {
      hyper_error *hypererr = hyper_task_value(task);
      hyper_task_free(task);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `even`

```
      if(data->state.hresult) {
        /* override Hyper's view, might not even be an error */
        result = data->state.hresult;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `exactly`

```
    /* increasing the writebytecount here is a little premature but we
       do not know exactly when the body is sent */
    data->req.writebytecoun...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `exec`

```
    hyper_task_return_type t;
    task = hyper_executor_poll(h->exec);
    if(!task) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `executor`

```
    hyper_task_return_type t;
    task = hyper_executor_poll(h->exec);
    if(!task) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)


## F

### `FALSE`

```

  result = Curl_bump_headersize(data, len, FALSE);
  if(result) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `FIRSTSOCKET`

```
  h->io_ctx.data = data;
  h->io_ctx.sockindex = FIRSTSOCKET;
  hyper_io_set_userdata(io, &h->io_ctx);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `For`

```

  /* Add collecting of headers written to client. For a new connection,
   * we might have done that already, but reuse
```

[↑ Back to docs](c-hyper_c_docs.md)

### `fail`

```
    if(!data->hyp.read_waker) {
      failf(data, "Couldn't make the read hyper_context_waker");
      return HYPER_IO_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `failed`

```
  else if(result) {
    failf(data, "Curl_read failed");
    return HYPER_IO_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `failf`

```
    if(!data->hyp.read_waker) {
      failf(data, "Couldn't make the read hyper_context_waker");
      return HYPER_IO_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `fillcount`

```
{
  size_t fillcount;
  struct Curl_easy *data = (struct Curl_easy *)userdata;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `finalize_request`

```
/*
 * finalize_request() sets up last headers and optional body settings
 */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `fine`

```
/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1.1...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `first`

```
    else
      result = Curl_http_firstwrite(data);
    if(result || data->req.done) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `for`

```
typedef enum {
    USERDATA_NOT_SET = 0, /* for tasks with no userdata set; must be zero */
    USERDATA_RESP_BODY
```

[↑ Back to docs](c-hyper_c_docs.md)

### `foreach`

```
  hyper_task *task;
  hyper_task *foreach;
  const uint8_t *reasonp;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `free`

```
    if(data->hyp.read_waker)
      hyper_waker_free(data->hyp.read_waker);
    data->hyp.read_waker = hyper_context_waker(ctx);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `from`

```
    if(result || data->req.done) {
      infof(data, "Return early from hyper_body_chunk");
      data->state.hresult = result;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `full`

```
/*
 * Given a full header line "name: value" (optional CRLF in the input, should
 * be in the output), add to Hyper and send to the debug callback.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `function`

```

/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1....
```

[↑ Back to docs](c-hyper_c_docs.md)

### `functions`

```

/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1....
```

[↑ Back to docs](c-hyper_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `futures`

```

  /* create an executor to poll futures */
  if(!h->exec) {
```

[↑ Back to docs](c-hyper_c_docs.md)


## G

### `GET`

```
  struct dynbuf req;
  if((httpreq == HTTPREQ_GET) || (httpreq == HTTPREQ_HEAD))
    Curl_pgrsSetUploadSize(data, 0); /* no request body */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Given`

```
/*
 * Given a full header line "name: value" (optional CRLF in the input, should
 * be in the output), add to Hyper and send to the debug callback.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Got`

```
    if(http_status == 417 && Curl_http_exp100_is_selected(data)) {
      infof(data, "Got 417 while waiting for a 100");
      data->state.disableexpe...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `generic`

```
/*
 * Curl_http() gets called from the generic multi_do() function when an HTTP
 * request is to be performed. This creates and sends a properly const...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `get`

```
    if(!resp) {
      failf(data, "hyperstream: could not get response");
      return CURLE_RECV_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `gets`

```
/*
 * Curl_http() gets called from the generic multi_do() function when an HTTP
 * request is to be performed. This creates and sends a properly const...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `got`

```
         (conn->proxy_ntlm_state == NTLMSTATE_TYPE2)))) {
      infof(data, "Connection closed while negotiating NTLM");
      data->state.authproblem...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `goto`

```
  if(result)
    goto out;

```

[↑ Back to docs](c-hyper_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HAVE_LIBZ`

```

#ifdef HAVE_LIBZ
  /* we only consider transfer-encoding magic if libz support is built-in */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HAVE_NETDB_H`

```

#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HEAD`

```

  if(name_len + value_len + 2 > CURL_MAX_HTTP_HEADER) {
    failf(data, "Too long response header");
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HTTP`

```
/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1.1...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HTTPREQ_GET`

```
  struct dynbuf req;
  if((httpreq == HTTPREQ_GET) || (httpreq == HTTPREQ_HEAD))
    Curl_pgrsSetUploadSize(data, 0); /* no request body */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HTTPREQ_HEAD`

```
  struct dynbuf req;
  if((httpreq == HTTPREQ_GET) || (httpreq == HTTPREQ_HEAD))
    Curl_pgrsSetUploadSize(data, 0); /* no request body */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPERE_ABORTED_BY_CALLBACK`

```
        switch(code) {
        case HYPERE_ABORTED_BY_CALLBACK:
          result = CURLE_OK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPERE_INVALID_PEER_MESSAGE`

```
          break;
        case HYPERE_INVALID_PEER_MESSAGE:
          /* bump headerbytecount to avoid the count remaining at zero and
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPERE_OK`

```
    hyper_task_set_userdata(foreach, (void *)USERDATA_RESP_BODY);
    if(HYPERE_OK != hyper_executor_push(h->exec, foreach)) {
      failf(data, "Coul...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPERE_UNEXPECTED_EOF`

```
          break;
        case HYPERE_UNEXPECTED_EOF:
          if(!data->req.bytecount)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_HTTP_VERSION_1_0`

```
    conn->httpversion = (unsigned char)data->req.httpversion;
    if(http_version == HYPER_HTTP_VERSION_1_0)
      data->state.httpwant = CURL_HTTP_VE...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_HTTP_VERSION_1_1`

```
  int writetype;
  vstr = http_version == HYPER_HTTP_VERSION_1_1 ? "1.1" :
    (http_version == HYPER_HTTP_VERSION_2 ? "2" : "1.0");
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_HTTP_VERSION_2`

```
  vstr = http_version == HYPER_HTTP_VERSION_1_1 ? "1.1" :
    (http_version == HYPER_HTTP_VERSION_2 ? "2" : "1.0");

```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_IO_ERROR`

```
      failf(data, "Couldn't make the read hyper_context_waker");
      return HYPER_IO_ERROR;
    }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_IO_PENDING`

```
    }
    return HYPER_IO_PENDING;
  }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_ITER_BREAK`

```
    data->state.hresult = CURLE_TOO_LARGE;
    return HYPER_ITER_BREAK;
  }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_ITER_CONTINUE`

```
  }
  return HYPER_ITER_CONTINUE;
}
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_POLL_ERROR`

```
  bool eos;
  int rc = HYPER_POLL_ERROR;
  (void)ctx;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_POLL_PENDING`

```
    data->hyp.send_body_waker = hyper_context_waker(ctx);
    rc = HYPER_POLL_PENDING;
  }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_POLL_READY`

```
    Curl_pgrsSetUploadCounter(data, data->req.writebytecount);
    rc = HYPER_POLL_READY;
  }
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_TASK_EMPTY`

```
    }
    else if(t == HYPER_TASK_EMPTY) {
      void *userdata = hyper_task_userdata(task);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_TASK_ERROR`

```
    t = hyper_task_type(task);
    if(t == HYPER_TASK_ERROR) {
      hyper_error *hypererr = hyper_task_value(task);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `HYPER_TASK_RESPONSE`

```

    DEBUGASSERT(HYPER_TASK_RESPONSE);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `Hyper`

```

/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1....
```

[↑ Back to docs](c-hyper_c_docs.md)

### `handler`

```

  if(!result && conn->handler->protocol&(CURLPROTO_WS|CURLPROTO_WSS))
    result = Curl_ws_request(data, headers);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `handling`

```

/* Hyper client reader, handling unpausing */
static const struct Curl_crtype cr_hyper_protocol = {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `handshake`

```
  hyper_clientconn_options *options = NULL;
  hyper_task *task = NULL; /* for the handshake */
  hyper_task *sendtask = NULL; /* for the send */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `having`

```
          /* bump headerbytecount to avoid the count remaining at zero and
             appearing to not having read anything from the peer at all */
...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hconnect`

```
  writetype = CLIENTWRITE_HEADER;
  if(data->state.hconnect)
    writetype |= CLIENTWRITE_CONNECT;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `header`

```
#include "sendf.h"
#include "headers.h"
#include "transfer.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `headerb`

```

  Curl_dyn_reset(&data->state.headerb);
  if(name_len) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `headerbytecount`

```
        case HYPERE_INVALID_PEER_MESSAGE:
          /* bump headerbytecount to avoid the count remaining at zero and
             appearing to not hav...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `headers`

```
#include "sendf.h"
#include "headers.h"
#include "transfer.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `headp`

```
  size_t len;
  char *headp;
  CURLcode result;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `here`

```
    }
    /* increasing the writebytecount here is a little premature but we
       do not know exactly when the body is sent */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `host`

```

  result = Curl_http_host(data, conn);
  if(result)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `how`

```
  }
  /* tell Hyper how to read/write network data */
  h->io_ctx.data = data;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hresult`

```
    failf(data, "Too long response header");
    data->state.hresult = CURLE_TOO_LARGE;
    return HYPER_ITER_BREAK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `http1xx_cb`

```
/* called on 1xx responses */
static void http1xx_cb(void *arg, struct hyper_response *resp)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `http_ntlm_state`

```
       (((data->req.httpcode == 401) &&
         (conn->http_ntlm_state == NTLMSTATE_TYPE2)) ||
        ((data->req.httpcode == 407) &&
```

[↑ Back to docs](c-hyper_c_docs.md)

### `http_status`

```
                            struct connectdata *conn,
                            uint16_t http_status,
                            int http_version,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `http_version`

```
                            uint16_t http_status,
                            int http_version,
                            const uint8_t *reason, siz...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `httpcode`

```
    writetype |= CLIENTWRITE_CONNECT;
  if(data->req.httpcode/100 == 1)
    writetype |= CLIENTWRITE_1XX;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `httpcodeq`

```

  /* We need to set 'httpcodeq' for functions that check the response code in
     a single place. */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `httpproxy`

```
    /* CONNECT */
    data->info.httpproxycode = http_status;
  else {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `httpproxycode`

```
    /* CONNECT */
    data->info.httpproxycode = http_status;
  else {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `httpreq`

```
                                 hyper_request *hyperreq,
                                 Curl_HttpReq httpreq)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.haxx.se/docs/copyright.html.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `httpversion`

```
  data->req.httpcode = http_status;
  data->req.httpversion = http_version == HYPER_HTTP_VERSION_1_1? 11 :
                          (http_version == ...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `httpwant`

```
    if(http_version == HYPER_HTTP_VERSION_1_0)
      data->state.httpwant = CURL_HTTP_VERSION_1_0;

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyp`

```

#include <hyper.h>
#include "urldata.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyp_io_ctx`

```
{
  struct hyp_io_ctx *io_ctx = userp;
  struct Curl_easy *data = io_ctx->data;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper`

```

#include <hyper.h>
#include "urldata.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_body`

```

static int hyper_body_chunk(void *userdata, const hyper_buf *chunk)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_body_chunk`

```

static int hyper_body_chunk(void *userdata, const hyper_buf *chunk)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_body_foreach`

```
    }
    foreach = hyper_body_foreach(resp_body, hyper_body_chunk, data);
    if(!foreach) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_body_new`

```

    body = hyper_body_new();
    hyper_body_set_userdata(body, data);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_body_set_data_func`

```
    hyper_body_set_userdata(body, data);
    hyper_body_set_data_func(body, uploadstreamed);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_body_set_userdata`

```
    body = hyper_body_new();
    hyper_body_set_userdata(body, data);
    hyper_body_set_data_func(body, uploadstreamed);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_buf`

```

static int hyper_body_chunk(void *userdata, const hyper_buf *chunk)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_buf_bytes`

```
{
  char *buf = (char *)hyper_buf_bytes(chunk);
  size_t len = hyper_buf_len(chunk);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_buf_copy`

```
  if(fillcount) {
    hyper_buf *copy = hyper_buf_copy((uint8_t *)xfer_ulbuf, fillcount);
    if(copy)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_buf_len`

```
  char *buf = (char *)hyper_buf_bytes(chunk);
  size_t len = hyper_buf_len(chunk);
  struct Curl_easy *data = (struct Curl_easy *)userdata;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn`

```
  hyper_io *io = NULL;
  hyper_clientconn_options *options = NULL;
  hyper_task *task = NULL; /* for the handshake */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_free`

```

  hyper_clientconn_free(client);
  client = NULL;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_handshake`

```
  /* "Both the `io` and the `options` are consumed in this function call" */
  handshake = hyper_clientconn_handshake(io, options);
  if(!handshake) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_options`

```
  hyper_io *io = NULL;
  hyper_clientconn_options *options = NULL;
  hyper_task *task = NULL; /* for the handshake */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_options_exec`

```

  hyper_clientconn_options_exec(options, h->exec);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_options_free`

```
  if(options)
    hyper_clientconn_options_free(options);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_options_http1_allow_multiline_headers`

```
  hyper_clientconn_options_set_preserve_header_order(options, 1);
  hyper_clientconn_options_http1_allow_multiline_headers(options, 1);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_options_new`

```

  options = hyper_clientconn_options_new();
  if(!options) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_options_set_preserve_header_case`

```
  }
  hyper_clientconn_options_set_preserve_header_case(options, 1);
  hyper_clientconn_options_set_preserve_header_order(options, 1);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_options_set_preserve_header_order`

```
  hyper_clientconn_options_set_preserve_header_case(options, 1);
  hyper_clientconn_options_set_preserve_header_order(options, 1);
  hyper_clientconn_...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_clientconn_send`

```
  }
  sendtask = hyper_clientconn_send(client, req);
  if(!sendtask) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_code`

```
        size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
        hyper_code code = hyper_error_code(hypererr);
        failf(data,...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_context`

```

size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen)
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_context_waker`

```
      hyper_waker_free(data->hyp.read_waker);
    data->hyp.read_waker = hyper_context_waker(ctx);
    if(!data->hyp.read_waker) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_each_header`

```

static int hyper_each_header(void *userdata,
                             const uint8_t *name,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_error`

```
    if(t == HYPER_TASK_ERROR) {
      hyper_error *hypererr = hyper_task_value(task);
      hyper_task_free(task);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_error_code`

```
        size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
        hyper_code code = hyper_error_code(hypererr);
        failf(data,...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_error_free`

```
      data->req.done = TRUE;
      hyper_error_free(hypererr);
      break;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_error_print`

```
        uint8_t errbuf[256];
        size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
        hyper_code code = hyper_error_code(h...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_executor_free`

```
  if(h->exec) {
    hyper_executor_free(h->exec);
    h->exec = NULL;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_executor_new`

```
  if(!h->exec) {
    h->exec = hyper_executor_new();
    if(!h->exec) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_executor_poll`

```
    hyper_task_return_type t;
    task = hyper_executor_poll(h->exec);
    if(!task) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_executor_push`

```
    hyper_task_set_userdata(foreach, (void *)USERDATA_RESP_BODY);
    if(HYPERE_OK != hyper_executor_push(h->exec, foreach)) {
      failf(data, "Coul...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_headers`

```
  int http_version;
  hyper_headers *headers = NULL;
  hyper_body *resp_body = NULL;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_headers_add`

```

    if(HYPERE_OK != hyper_headers_add(headers, (uint8_t *)n, nlen,
                                      (uint8_t *)v, vlen)) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_headers_foreach`

```
    /* the headers are already received */
    hyper_headers_foreach(headers, hyper_each_header, data);
    if(data->state.hresult) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_io`

```
  struct hyptransfer *h = &data->hyp;
  hyper_io *io = NULL;
  hyper_clientconn_options *options = NULL;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_io_free`

```
  if(io)
    hyper_io_free(io);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_io_new`

```

  io = hyper_io_new();
  if(!io) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_io_set_read`

```
  hyper_io_set_userdata(io, &h->io_ctx);
  hyper_io_set_read(io, Curl_hyper_recv);
  hyper_io_set_write(io, Curl_hyper_send);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_io_set_userdata`

```
  h->io_ctx.sockindex = FIRSTSOCKET;
  hyper_io_set_userdata(io, &h->io_ctx);
  hyper_io_set_read(io, Curl_hyper_recv);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_io_set_write`

```
  hyper_io_set_read(io, Curl_hyper_recv);
  hyper_io_set_write(io, Curl_hyper_send);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request`

```
                               const char *method,
                               hyper_request *req)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_free`

```
  if(req)
    hyper_request_free(req);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_headers`

```

  headers = hyper_request_headers(req);
  if(!headers) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_new`

```

  req = hyper_request_new();
  if(!req) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_on_informational`

```

  rc = hyper_request_on_informational(req, http1xx_cb, data);
  if(rc) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_set_body`

```

    if(HYPERE_OK != hyper_request_set_body(hyperreq, body)) {
      /* fail */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_set_method`

```

  if(hyper_request_set_method(req, (uint8_t *)method, strlen(method))) {
    failf(data, "error setting method");
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_set_uri`

```

  if(hyper_request_set_uri(req, (uint8_t *)Curl_dyn_uptr(&r),
                                       Curl_dyn_len(&r))) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_request_set_version`

```
  if(!Curl_use_http_1_1plus(data, conn)) {
    if(HYPERE_OK != hyper_request_set_version(req,
                                              HYPER_HTTP...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response`

```
{
  hyper_response *resp = NULL;
  uint16_t http_status;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response_body`

```

    resp_body = hyper_response_body(resp);
    if(!resp_body) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response_free`

```

    hyper_response_free(resp);
    resp = NULL;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response_headers`

```

    headers = hyper_response_headers(resp);
    if(!headers) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response_reason_phrase`

```
    http_version = hyper_response_version(resp);
    reasonp = hyper_response_reason_phrase(resp);
    reason_len = hyper_response_reason_phrase_len(r...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response_reason_phrase_len`

```
    reasonp = hyper_response_reason_phrase(resp);
    reason_len = hyper_response_reason_phrase_len(resp);

```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response_status`

```

    http_status = hyper_response_status(resp);
    http_version = hyper_response_version(resp);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_response_version`

```
    http_status = hyper_response_status(resp);
    http_version = hyper_response_version(resp);
    reasonp = hyper_response_reason_phrase(resp);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_task`

```
  struct hyptransfer *h = &data->hyp;
  hyper_task *task;
  hyper_task *foreach;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_task_free`

```
      hyper_error *hypererr = hyper_task_value(task);
      hyper_task_free(task);
      if(data->state.hresult) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_task_return_type`

```
  do {
    hyper_task_return_type t;
    task = hyper_executor_poll(h->exec);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_task_set_userdata`

```
    }
    hyper_task_set_userdata(foreach, (void *)USERDATA_RESP_BODY);
    if(HYPERE_OK != hyper_executor_push(h->exec, foreach)) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_task_type`

```
    }
    t = hyper_task_type(task);
    if(t == HYPER_TASK_ERROR) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_task_userdata`

```
    else if(t == HYPER_TASK_EMPTY) {
      void *userdata = hyper_task_userdata(task);
      hyper_task_free(task);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_task_value`

```
    if(t == HYPER_TASK_ERROR) {
      hyper_error *hypererr = hyper_task_value(task);
      hyper_task_free(task);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_waker_free`

```
    if(data->hyp.read_waker)
      hyper_waker_free(data->hyp.read_waker);
    data->hyp.read_waker = hyper_context_waker(ctx);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyper_waker_wake`

```
        if(data->hyp.send_body_waker) {
          hyper_waker_wake(data->hyp.send_body_waker);
          data->hyp.send_body_waker = NULL;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hypererr`

```
    if(t == HYPER_TASK_ERROR) {
      hyper_error *hypererr = hyper_task_value(task);
      hyper_task_free(task);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyperreq`

```
                                 hyper_headers *headers,
                                 hyper_request *hyperreq,
                                 Cu...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyperstream`

```
    if(result)
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
```

[↑ Back to docs](c-hyper_c_docs.md)

### `hyptransfer`

```
  hyper_body *resp_body = NULL;
  struct hyptransfer *h = &data->hyp;
  hyper_task *task;
```

[↑ Back to docs](c-hyper_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](c-hyper_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_PROXY
  if(data->state.aptr.proxyuserpwd) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `ignore`

```
      else {
        /* A background task for hyper; ignore */
        continue;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `implementation`

```
/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1.1...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `include`

```
 */
#include "curl_setup.h"

```

[↑ Back to docs](c-hyper_c_docs.md)

### `increasing`

```
    }
    /* increasing the writebytecount here is a little premature but we
       do not know exactly when the body is sent */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](c-hyper_c_docs.md)

### `info`

```

  DEBUGF(infof(data, "Curl_hyper_recv(%zu)", buflen));
  result = Curl_conn_recv(data, io_ctx->sockindex,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `infof`

```

  DEBUGF(infof(data, "Curl_hyper_recv(%zu)", buflen));
  result = Curl_conn_recv(data, io_ctx->sockindex,
```

[↑ Back to docs](c-hyper_c_docs.md)

### `informational`

```

  infof(data, "Got HTTP 1xx informational");

```

[↑ Back to docs](c-hyper_c_docs.md)

### `input`

```
/*
 * Given a full header line "name: value" (optional CRLF in the input, should
 * be in the output), add to Hyper and send to the debug callback.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `int`

```

/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1....
```

[↑ Back to docs](c-hyper_c_docs.md)

### `integration`

```

/* Curl's integration with Hyper. This replaces certain functions in http.c,
 * based on configuration #defines. This implementation supports HTTP/1....
```

[↑ Back to docs](c-hyper_c_docs.md)

### `interest`

```
  if(result == CURLE_AGAIN) {
    /* would block, register interest */
    DEBUGF(infof(data, "Curl_hyper_recv(%zu) -> EAGAIN", buflen));
```

[↑ Back to docs](c-hyper_c_docs.md)

### `io_ctx`

```
{
  struct hyp_io_ctx *io_ctx = userp;
  struct Curl_easy *data = io_ctx->data;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](c-hyper_c_docs.md)

### `itself`

```
      failf(data, "hyperstream: could not pass blank header");
    /* Hyper does chunked decoding itself. If it was added during
     * response heade...
```

[↑ Back to docs](c-hyper_c_docs.md)


## K

### `KEEP_RECV`

```
    if(!task) {
      *didwhat = KEEP_RECV;
      break;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Keep`

```
     !Curl_checkProxyheaders(data, conn, STRCONST("Proxy-Connection"))) {
    result = Curl_hyper_header(data, headers, "Proxy-Connection: Keep-Alive"...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `know`

```
    /* increasing the writebytecount here is a little premature but we
       do not know exactly when the body is sent */
    data->req.writebytecoun...
```

[↑ Back to docs](c-hyper_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](c-hyper_c_docs.md)

### `least`

```
    if(!p)
      /* this is fine if we already added at least one header */
      return numh ? CURLE_OK : CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `len`

```
size_t Curl_hyper_recv(void *userp, hyper_context *ctx,
                       uint8_t *buf, size_t buflen)
{
```

[↑ Back to docs](c-hyper_c_docs.md)

### `libcurl`

```
 * Hyper does not consider the status line, the first line in an HTTP/1
 * response, to be a header. The libcurl API does. This function sends the
 * ...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `libz`

```
#ifdef HAVE_LIBZ
  /* we only consider transfer-encoding magic if libz support is built-in */
  result = Curl_transferencode(data);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_c_docs.md)

### `line`

```
/*
 * Hyper does not consider the status line, the first line in an HTTP/1
 * response, to be a header. The libcurl API does. This function sends the
```

[↑ Back to docs](c-hyper_c_docs.md)

### `linelen`

```
  do {
    size_t linelen = 0;

```

[↑ Back to docs](c-hyper_c_docs.md)

### `little`

```
    }
    /* increasing the writebytecount here is a little premature but we
       do not know exactly when the body is sent */
```

[↑ Back to docs](c-hyper_c_docs.md)

### `long`

```
  if(name_len + value_len + 2 > CURL_MAX_HTTP_HEADER) {
    failf(data, "Too long response header");
    data->state.hresult = CURLE_TOO_LARGE;
```

[↑ Back to docs](c-hyper_c_docs.md)


## M

### `magic`

```
#ifdef HAVE_LIBZ
  /* we only consider transfer-encoding magic if libz support is built-in */
  result = Curl_transferencode(data);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `make`

```
    if(!data->hyp.read_waker) {
      failf(data, "Couldn't make the read hyper_context_waker");
      return HYPER_IO_ERROR;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_c_docs.md)

### `maybe`

```
          data->req.headerbytecount++;
          result = CURLE_UNSUPPORTED_PROTOCOL; /* maybe */
          break;
```

[↑ Back to docs](c-hyper_c_docs.md)


## N

### `NTLM`

```
  if(!k->bodywritten) {
#if defined(USE_NTLM)
    struct connectdata *conn = data->conn;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `NTLMSTATE_TYPE2`

```
       (((data->req.httpcode == 401) &&
         (conn->http_ntlm_state == NTLMSTATE_TYPE2)) ||
        ((data->req.httpcode == 407) &&
```

[↑ Back to docs](c-hyper_c_docs.md)

### `NULL`

```
          hyper_waker_wake(data->hyp.send_body_waker);
          data->hyp.send_body_waker = NULL;
        }
```

[↑ Back to docs](c-hyper_c_docs.md)


## P

### `PERFORM`

```
     may be parts of the request that is not yet sent, since we can deal with
     the rest of the request in the PERFORM phase. */
  *done = TRUE;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Proxy`

```
  if(conn->bits.httpproxy && !conn->bits.tunnel_proxy &&
     !Curl_checkheaders(data, STRCONST("Proxy-Connection")) &&
     !Curl_checkProxyheaders(d...
```

[↑ Back to docs](c-hyper_c_docs.md)


## R

### `Referer`

```
  Curl_safefree(data->state.aptr.ref);
  if(data->state.referer && !Curl_checkheaders(data, STRCONST("Referer"))) {
    data->state.aptr.ref = aprintf...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Return`

```
    if(result || data->req.done) {
      infof(data, "Return early from hyper_body_chunk");
      data->state.hresult = result;
```

[↑ Back to docs](c-hyper_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `STRCONST`

```
  else {
    if(Curl_dyn_addn(&data->state.headerb, STRCONST("\r\n")))
      return HYPER_ITER_BREAK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `STRING_ENCODING`

```
  if(!Curl_checkheaders(data, STRCONST("Accept-Encoding")) &&
     data->set.str[STRING_ENCODING]) {
    Curl_safefree(data->state.aptr.accept_encodin...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `STRING_USERAGENT`

```

  if(data->set.str[STRING_USERAGENT] &&
     *data->set.str[STRING_USERAGENT] &&
```

[↑ Back to docs](c-hyper_c_docs.md)

### `SingleRequest`

```
  struct Curl_easy *data = (struct Curl_easy *)userdata;
  struct SingleRequest *k = &data->req;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Supports`

```
 *
 * Supports multiple headers.
 */
```

[↑ Back to docs](c-hyper_c_docs.md)


## T

### `TRUE`

```
      infof(data, "Connection closed while negotiating NTLM");
      data->state.authproblem = TRUE;
      Curl_safefree(data->req.newurl);
```

[↑ Back to docs](c-hyper_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](c-hyper_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Time`

```

  infof(data, "Time for the Hyper dance");
  memset(h, 0, sizeof(struct hyptransfer));
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Too`

```
  if(name_len + value_len + 2 > CURL_MAX_HTTP_HEADER) {
    failf(data, "Too long response header");
    data->state.hresult = CURLE_TOO_LARGE;
```

[↑ Back to docs](c-hyper_c_docs.md)


## U

### `UPGR101_WS`

```
#ifdef USE_WEBSOCKETS
    if(k->upgr101 == UPGR101_WS) {
      if(http_status == 101) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `USERDATA_NOT_SET`

```
typedef enum {
    USERDATA_NOT_SET = 0, /* for tasks with no userdata set; must be zero */
    USERDATA_RESP_BODY
```

[↑ Back to docs](c-hyper_c_docs.md)

### `USERDATA_RESP_BODY`

```
    USERDATA_NOT_SET = 0, /* for tasks with no userdata set; must be zero */
    USERDATA_RESP_BODY
} userdata_t;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `USE_HYPER`

```

#if !defined(CURL_DISABLE_HTTP) && defined(USE_HYPER)

```

[↑ Back to docs](c-hyper_c_docs.md)

### `USE_NTLM`

```
  if(!k->bodywritten) {
#if defined(USE_NTLM)
    struct connectdata *conn = data->conn;
```

[↑ Back to docs](c-hyper_c_docs.md)

### `USE_WEBSOCKETS`

```
      (100 <= http_status && 199 >= http_status)?k->headerbytecount:0;
#ifdef USE_WEBSOCKETS
    if(k->upgr101 == UPGR101_WS) {
```

[↑ Back to docs](c-hyper_c_docs.md)

### `Used`

```
#ifndef CURL_DISABLE_ALTSVC
  if(conn->bits.altused && !Curl_checkheaders(data, STRCONST("Alt-Used"))) {
    char *altused = aprintf("Alt-Used: %s:%d\...
```

[↑ Back to docs](c-hyper_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](c-hyper_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](c-hyper_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
