# Keywords Index: cf-h1-proxy.c

**Source:** `third_party/curl/lib/cf-h1-proxy.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Agent`

```

  if(!Curl_checkProxyheaders(data, conn, STRCONST("User-Agent")) &&
     data->set.str[STRING_USERAGENT] && *data->set.str[STRING_USERAGENT]) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Alive`

```
    result = Curl_hyper_header(data, headers,
                               "Proxy-Connection: Keep-Alive");
    if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Authenticate`

```

  if((checkprefix("WWW-Authenticate:", header) &&
      (401 == k->httpcode)) ||
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `aborted`

```
        error = SELECT_ERROR;
        failf(data, "Proxy CONNECT aborted");
      }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `accidentally`

```
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally used for the document reque...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `after`

```
       make sure that it is not accidentally used for the document request
       after we have connected. So let's free and clear it here. */
    Cur...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `again`

```
           * reset our tunnel state. To avoid recursion, we return
           * and expect to be called again.
           */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `alive`

```
          /* without content-length or chunked encoding, we
             cannot keep the connection alive since the close is
             the end sign...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `allocate`

```

  infof(data, "allocate connect buffer");

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `already`

```
  if(!result && *done && data->info.httpproxycode/100 != 2) {
    /* Deal with the possibly already received authenticate
       headers. 'newurl' is ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `amount`

```
    linep = Curl_dyn_ptr(&ts->rcvbuf);
    line_len = Curl_dyn_len(&ts->rcvbuf); /* amount of bytes in this line */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `answer`

```
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H1_TUNNEL_RECEIVE,  /* CONNECT answer is being received */
    H1_TUNNEL_RESPONSE, /* ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `any`

```
    if(k->httpcode/100 == 2) {
      /* A client MUST ignore any Content-Length or Transfer-Encoding
         header fields received in a successful r...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `aprintf`

```

  authority = aprintf("%s%s%s:%d", ipv6_ip?"[":"", hostname, ipv6_ip?"]":"",
                      port);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `aptr`

```
       after we have connected. So let's free and clear it here. */
    Curl_safefree(data->state.aptr.proxyuserpwd);
#ifdef USE_HYPER
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `attempt`

```
    case H1_TUNNEL_INIT:
      /* Prepare the CONNECT request and make a first attempt to send. */
      CURL_TRC_CF(data, cf, "CONNECT start");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `auth`

```
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
    data->state.authproxy.multipass = FALSE;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `authenticate`

```
      (401 == k->httpcode)) ||
     (checkprefix("Proxy-authenticate:", header) &&
      (407 == k->httpcode))) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `authentication`

```

    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `authority`

```

  infof(data, "Establish HTTP proxy tunnel to %s", req->authority);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `authorization`

```
                                proxy */
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `authproblem`

```

      if((407 == k->httpcode) && !data->state.authproblem) {
        /* If we get a 407 response code with content length
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `authproxy`

```
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
    data->state.authproxy.multipass = FALSE;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `avail`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `avoid`

```

    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## B

### `BIT`

```
  h1_tunnel_state tunnel_state;
  BIT(chunked_encoding);
  BIT(close_connection);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Both`

```

  /* "Both the `io` and the `options` are consumed in this function
     call" */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `bail`

```
             cannot keep the connection alive since the close is
             the end signal so we bail out at once instead */
          CURL_TRC_CF(d...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `based`

```
      if(ts->cl) {
        /* A Content-Length based body: simply count down the counter
           and make sure to break out of the loop when we are...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `become`

```
      /* when we have sent a CONNECT to a proxy, we should rather either
         wait for the socket to become readable to be able to get the
       ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `been`

```
    /* restore the protocol pointer */
    data->info.httpcode = 0; /* clear it as it might've been used for the
                                proxy...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `before`

```
    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
    resul...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `being`

```
    H1_TUNNEL_INIT,     /* init/default/no tunnel state */
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H1_TUNNEL_RECEIVE,  /* CONN...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `below`

```
  if(!cf->connected) {
    /* If we are not connected, but the filter "below" is
     * and not waiting on something, we are tunneling. */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `better`

```
      if(error) {
        /* this could probably use a better error code? */
        result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `bits`

```
        Curl_req_soft_reset(&data->req, data);
        if(ts->close_connection || conn->bits.close) {
          /* Close this filter and the sub-chain...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `blen`

```
  size_t request_len = Curl_dyn_len(&ts->request_data);
  size_t blen = request_len;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `blocking`

```
                                    struct Curl_easy *data,
                                    bool blocking, bool *done)
{
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `body`

```
    if(ts->keepon == KEEPON_IGNORE) {
      /* This means we are currently ignoring a response-body */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `bool`

```

static bool tunnel_is_established(struct h1_tunnel_state *ts)
{
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `bootstrap`

```
  if(tunnel_is_failed(ts))
    return CURLE_RECV_ERROR; /* Need a cfilter close and new bootstrap */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `break`

```
    tunnel_reinit(cf, data, ts);
    break;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `buf`

```
#include "urldata.h"
#include "dynbuf.h"
#include "sendf.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `buffer`

```

  infof(data, "allocate connect buffer");

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `byte`

```
    ssize_t nread;
    char byte;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `bytes`

```
    linep = Curl_dyn_ptr(&ts->rcvbuf);
    line_len = Curl_dyn_len(&ts->rcvbuf); /* amount of bytes in this line */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## C

### `CF_TYPE_IP_CONNECT`

```
  "H1-PROXY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  0,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CF_TYPE_PROXY`

```
  "H1-PROXY",
  CF_TYPE_IP_CONNECT|CF_TYPE_PROXY,
  0,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CLIENTWRITE_CONNECT`

```
    /* send the header to the callback */
    writetype = CLIENTWRITE_HEADER | CLIENTWRITE_CONNECT |
      (ts->headerlines == 1 ? CLIENTWRITE_STATUS ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CLIENTWRITE_HEADER`

```
    /* send the header to the callback */
    writetype = CLIENTWRITE_HEADER | CLIENTWRITE_CONNECT |
      (ts->headerlines == 1 ? CLIENTWRITE_STATUS ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CLIENTWRITE_STATUS`

```
    writetype = CLIENTWRITE_HEADER | CLIENTWRITE_CONNECT |
      (ts->headerlines == 1 ? CLIENTWRITE_STATUS : 0);
    result = Curl_client_write(data,...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CONNECT`

```
    H1_TUNNEL_INIT,     /* init/default/no tunnel state */
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H1_TUNNEL_RECEIVE,  /* CONN...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CONNECT_host`

```

static CURLcode CONNECT_host(struct Curl_cfilter *cf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CRLF`

```

    /* Newlines are CRLF, so the CR is ignored as the line is not
       really terminated until the LF comes. Treat a following CR
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    if(Curl_pgrsUpdate(data))
      return CURLE_ABORTED_BY_CALLBACK;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLE_AGAIN`

```
  if(nwritten < 0) {
    if(result == CURLE_AGAIN) {
      result = CURLE_OK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLE_OK`

```
  ts->close_connection = FALSE;
  return CURLE_OK;
}
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "Proxy CONNECT aborted due to timeout");
      result = CURLE_OPERATION_TIMEDOUT;
      goto out;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ts)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLE_RECV_ERROR`

```
      failf(data, "CONNECT response too large");
      return CURLE_RECV_ERROR;
    }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_UNSUPPORTED_PROTOCOL;
  }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLINFO_HEADER_IN`

```
    /* output debug if that is requested */
    Curl_debug(data, CURLINFO_HEADER_IN, linep, line_len);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
  ts->nsent += (size_t)nwritten;
  Curl_debug(data, CURLINFO_HEADER_OUT, buf, (size_t)nwritten);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLPROXY_HTTP_1_0`

```
  ts->headerlines = 0;
  http_minor = (cf->conn->http_proxy.proxytype == CURLPROXY_HTTP_1_0) ? 0 : 1;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURL_CSELECT_IN`

```
  result = Curl_hyper_stream(data, cf->conn, &didwhat,
                             CURL_CSELECT_IN | CURL_CSELECT_OUT);
  *done = data->req.done;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURL_CSELECT_OUT`

```
  result = Curl_hyper_stream(data, cf->conn, &didwhat,
                             CURL_CSELECT_IN | CURL_CSELECT_OUT);
  *done = data->req.done;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
        if(ts->cl) {
          infof(data, "Ignore %" CURL_FORMAT_CURL_OFF_T
                " bytes of response-body", ts->cl);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURL_TRC_CF`

```
  case H1_TUNNEL_INIT:
    CURL_TRC_CF(data, cf, "new tunnel state 'init'");
    tunnel_reinit(cf, data, ts);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `CURLcode`

```

static CURLcode tunnel_reinit(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Close`

```
        if(ts->close_connection || conn->bits.close) {
          /* Close this filter and the sub-chain, re-connect the
           * sub-chain and con...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Closing`

```
          /* Close this filter and the sub-chain, re-connect the
           * sub-chain and continue. Closing this filter will
           * reset our ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Connect`

```
  else if(Curl_compareheader(header,
                             STRCONST("Connection:"), STRCONST("close")))
    ts->close_connection = TRUE;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Connection`

```
  else if(Curl_compareheader(header,
                             STRCONST("Connection:"), STRCONST("close")))
    ts->close_connection = TRUE;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Content`

```
  }
  else if(checkprefix("Content-Length:", header)) {
    if(k->httpcode/100 == 2) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Couldn`

```
  if(!io) {
    failf(data, "Couldn't create hyper IO");
    result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_add_custom_headers`

```

  result = Curl_add_custom_headers(data, TRUE, headers);
  if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_bump_headersize`

```

    result = Curl_bump_headersize(data, line_len, TRUE);
    if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_create`

```
  (void)data;
  result = Curl_cf_create(&cf, &Curl_cft_h1_proxy, NULL);
  if(!result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_cntrl`

```
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_conn_is_alive`

```
  Curl_cf_def_cntrl,
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```
  Curl_cf_def_conn_is_alive,
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_data_pending`

```
  cf_h1_proxy_adjust_pollset,
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_query`

```
  Curl_cf_def_conn_keep_alive,
  Curl_cf_def_query,
};
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_recv`

```
  Curl_cf_def_send,
  Curl_cf_def_recv,
  Curl_cf_def_cntrl,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_send`

```
  Curl_cf_def_data_pending,
  Curl_cf_def_send,
  Curl_cf_def_recv,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_def_shutdown`

```
  cf_h1_proxy_close,
  Curl_cf_def_shutdown,
  Curl_cf_http_proxy_get_host,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_h1_proxy_insert_after`

```

CURLcode Curl_cf_h1_proxy_insert_after(struct Curl_cfilter *cf_at,
                                       struct Curl_easy *data)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cf_http_proxy_get_host`

```
  Curl_cf_def_shutdown,
  Curl_cf_http_proxy_get_host,
  cf_h1_proxy_adjust_pollset,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cfilter`

```

static CURLcode tunnel_reinit(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cft_h1_proxy`

```

struct Curl_cftype Curl_cft_h1_proxy = {
  "H1-PROXY",
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_cftype`

```

struct Curl_cftype Curl_cft_h1_proxy = {
  "H1-PROXY",
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_checkProxyheaders`

```
  /* If user is not overriding the Host header later */
  if(!Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
    host_header = aprintf("H...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_chunker`

```
  size_t headerlines;
  struct Curl_chunker ch;
  enum keeponval {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_client_reset`

```
    Curl_req_soft_reset(&data->req, data);
    Curl_client_reset(data);
    Curl_pgrsSetUploadCounter(data, 0);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_client_write`

```
      (ts->headerlines == 1 ? CLIENTWRITE_STATUS : 0);
    result = Curl_client_write(data, writetype, linep, line_len);
    if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_compareheader`

```
  }
  else if(Curl_compareheader(header,
                             STRCONST("Connection:"), STRCONST("close")))
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_conn_cf_close`

```
          infof(data, "Connect me again please");
          Curl_conn_cf_close(cf, data);
          connkeep(conn, "HTTP proxy CONNECT");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_conn_cf_connect`

```
          connkeep(conn, "HTTP proxy CONNECT");
          result = Curl_conn_cf_connect(cf->next, data, FALSE, &done);
          goto out;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_conn_cf_get_socket`

```
  struct hyptransfer *h = &data->hyp;
  curl_socket_t tunnelsocket = Curl_conn_cf_get_socket(cf, data);
  hyper_io *io = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_conn_cf_insert_after`

```
  if(!result)
    Curl_conn_cf_insert_after(cf_at, cf);
  return result;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_conn_data_pending`

```

  if(!Curl_conn_data_pending(data, cf->sockindex))
    return CURLE_OK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_conn_recv`

```
       second before looping to ensure continuous pgrsUpdates. */
    result = Curl_conn_recv(data, cf->sockindex, &byte, 1, &nread);
    if(result ==...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_copy_header_value`

```
    bool proxy = (k->httpcode == 407) ? TRUE : FALSE;
    char *auth = Curl_copy_header_value(header);
    if(!auth)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_creader_set_null`

```
  if(!result)
    result = Curl_creader_set_null(data);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_debug`

```
  ts->nsent += (size_t)nwritten;
  Curl_debug(data, CURLINFO_HEADER_OUT, buf, (size_t)nwritten);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_dyn_addf`

```
    Curl_dyn_init(&ua, DYN_HTTP_REQUEST);
    result = Curl_dyn_addf(&ua, "User-Agent: %s\r\n",
                           data->set.str[STRING_USERAG...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_dyn_addn`

```

    if(Curl_dyn_addn(&ts->rcvbuf, &byte, 1)) {
      failf(data, "CONNECT response too large");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_dyn_free`

```
      h1_tunnel_go_state(cf, ts, H1_TUNNEL_FAILED, data);
      Curl_dyn_free(&ts->rcvbuf);
      Curl_dyn_free(&ts->request_data);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&ts->rcvbuf, DYN_PROXY_CONNECT_HEADERS);
  Curl_dyn_init(&ts->request_data, DYN_HTTP_REQUEST);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_dyn_len`

```
  char *buf = Curl_dyn_ptr(&ts->request_data);
  size_t request_len = Curl_dyn_len(&ts->request_data);
  size_t blen = request_len;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_dyn_ptr`

```
{
  char *buf = Curl_dyn_ptr(&ts->request_data);
  size_t request_len = Curl_dyn_len(&ts->request_data);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_dyn_reset`

```
  DEBUGASSERT(ts);
  Curl_dyn_reset(&ts->rcvbuf);
  Curl_dyn_reset(&ts->request_data);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_easy`

```
static CURLcode tunnel_reinit(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
                              struct h1_t...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_h1_req_write_head`

```

  result = Curl_h1_req_write_head(req, http_minor, &ts->request_data);
  if(!result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_http_auth_act`

```
       headers. 'newurl' is set to a new URL if we must loop. */
    result = Curl_http_auth_act(data);
  }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_http_input_auth`

```
    CURL_TRC_CF(data, cf, "CONNECT: fwd auth header '%s'", header);
    result = Curl_http_input_auth(data, proxy, auth);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_http_output_auth`

```
  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, conn, "CONNECT", HTTPREQ_GET,
                            ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_http_proxy_create_CONNECT`

```

  result = Curl_http_proxy_create_CONNECT(&req, cf, data, 1);
  if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_http_proxy_get_destination`

```

  result = Curl_http_proxy_get_destination(cf, &hostname, &port, &ipv6_ip);
  if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_http_req_free`

```
  if(req)
    Curl_http_req_free(req);
  return result;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_httpchunk_free`

```
      Curl_dyn_free(&ts->request_data);
      Curl_httpchunk_free(data, &ts->ch);
      free(ts);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_httpchunk_init`

```
  Curl_dyn_init(&ts->request_data, DYN_HTTP_REQUEST);
  Curl_httpchunk_init(data, &ts->ch, TRUE);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_httpchunk_is_done`

```
          return result;
        if(Curl_httpchunk_is_done(data, &ts->ch)) {
          /* we are done reading chunks! */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_httpchunk_read`

```
           properly tell when the stream ends */
        result = Curl_httpchunk_read(data, &ts->ch, &byte, 1, &consumed);
        if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_httpchunk_reset`

```
      /* reset our chunky engine */
      Curl_httpchunk_reset(data, &ts->ch, TRUE);
    }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_hyper_header`

```
  if(host_header) {
    result = Curl_hyper_header(data, headers, host_header);
    if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_hyper_recv`

```
  hyper_io_set_userdata(io, &h->io_ctx);
  hyper_io_set_read(io, Curl_hyper_recv);
  hyper_io_set_write(io, Curl_hyper_send);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_hyper_send`

```
  hyper_io_set_read(io, Curl_hyper_recv);
  hyper_io_set_write(io, Curl_hyper_send);
  conn->sockfd = tunnelsocket;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_hyper_stream`

```
  (void)ts;
  result = Curl_hyper_stream(data, cf->conn, &didwhat,
                             CURL_CSELECT_IN | CURL_CSELECT_OUT);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
    Curl_pgrsSetUploadCounter(data, 0);
    Curl_pgrsSetDownloadCounter(data, 0);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
    Curl_client_reset(data);
    Curl_pgrsSetUploadCounter(data, 0);
    Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_pgrsUpdate`

```

    if(Curl_pgrsUpdate(data))
      return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_pollset_set_in_only`

```
      else
        Curl_pollset_set_in_only(data, ps, sock);
    }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_pollset_set_out_only`

```
      if(tunnel_want_send(ts))
        Curl_pollset_set_out_only(data, ps, sock);
      else
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_req_soft_reset`

```
         */
        Curl_req_soft_reset(&data->req, data);
        if(ts->close_connection || conn->bits.close) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_safefree`

```
       after we have connected. So let's free and clear it here. */
    Curl_safefree(data->state.aptr.proxyuserpwd);
#ifdef USE_HYPER
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Curl_timeleft`

```

    check = Curl_timeleft(data, NULL, TRUE);
    if(check <= 0) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `call`

```

  ts = calloc(1, sizeof(*ts));
  if(!ts)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `callback`

```

    /* send the header to the callback */
    writetype = CLIENTWRITE_HEADER | CLIENTWRITE_CONNECT |
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `called`

```
           * reset our tunnel state. To avoid recursion, we return
           * and expect to be called again.
           */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `calloc`

```

  ts = calloc(1, sizeof(*ts));
  if(!ts)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `can`

```
  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_U...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cannot`

```
  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_U...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `case`

```
  switch(new_state) {
  case H1_TUNNEL_INIT:
    CURL_TRC_CF(data, cf, "new tunnel state 'init'");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cf_at`

```

CURLcode Curl_cf_h1_proxy_insert_after(struct Curl_cfilter *cf_at,
                                       struct Curl_easy *data)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cf_h1_proxy_adjust_pollset`

```

static void cf_h1_proxy_adjust_pollset(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cf_h1_proxy_close`

```

static void cf_h1_proxy_close(struct Curl_cfilter *cf,
                              struct Curl_easy *data)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cf_h1_proxy_connect`

```

static CURLcode cf_h1_proxy_connect(struct Curl_cfilter *cf,
                                    struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cf_h1_proxy_destroy`

```

static void cf_h1_proxy_destroy(struct Curl_cfilter *cf,
                                struct Curl_easy *data)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cfilter`

```
#include "progress.h"
#include "cfilters.h"
#include "cf-h1-proxy.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cfilters`

```
#include "progress.h"
#include "cfilters.h"
#include "cf-h1-proxy.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cft`

```

  nwritten = cf->next->cft->do_send(cf->next, data, buf, blen, &result);
  if(nwritten < 0) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `chain`

```
        if(ts->close_connection || conn->bits.close) {
          /* Close this filter and the sub-chain, re-connect the
           * sub-chain and con...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `char`

```
{
  char *buf = Curl_dyn_ptr(&ts->request_data);
  size_t request_len = Curl_dyn_len(&ts->request_data);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `check`

```

  if((checkprefix("WWW-Authenticate:", header) &&
      (401 == k->httpcode)) ||
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `checkprefix`

```

  if((checkprefix("WWW-Authenticate:", header) &&
      (401 == k->httpcode)) ||
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `chunk`

```
  size_t headerlines;
  struct Curl_chunker ch;
  enum keeponval {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `chunked`

```
  h1_tunnel_state tunnel_state;
  BIT(chunked_encoding);
  BIT(close_connection);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `chunked_encoding`

```
  h1_tunnel_state tunnel_state;
  BIT(chunked_encoding);
  BIT(close_connection);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `chunks`

```
        if(Curl_httpchunk_is_done(data, &ts->ch)) {
          /* we are done reading chunks! */
          infof(data, "chunk reading DONE");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `chunky`

```
      ts->chunked_encoding = TRUE;
      /* reset our chunky engine */
      Curl_httpchunk_reset(data, &ts->ch, TRUE);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `clear`

```
    /* restore the protocol pointer */
    data->info.httpcode = 0; /* clear it as it might've been used for the
                                proxy...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `client`

```
    if(k->httpcode/100 == 2) {
      /* A client MUST ignore any Content-Length or Transfer-Encoding
         header fields received in a successful r...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `cloned`

```
    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
       then. ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `close`

```
  BIT(chunked_encoding);
  BIT(close_connection);
};
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `close_connection`

```
  BIT(chunked_encoding);
  BIT(close_connection);
};
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `closed`

```
        ts->close_connection = TRUE;
        infof(data, "Proxy CONNECT connection closed");
      }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `code`

```

static CURLcode tunnel_reinit(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `comes`

```
    /* Newlines are CRLF, so the CR is ignored as the line is not
       really terminated until the LF comes. Treat a following CR
       as end-of-h...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `complete`

```
    H1_TUNNEL_RECEIVE,  /* CONNECT answer is being received */
    H1_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H1_TUNNEL_ESTABL...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `completed`

```
    CURL_TRC_CF(data, cf, "new tunnel state 'established'");
    infof(data, "CONNECT phase completed");
    data->state.authproxy.done = TRUE;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `completely`

```
    H1_TUNNEL_RECEIVE,  /* CONNECT answer is being received */
    H1_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H1_TUNNEL_ESTABL...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `condition`

```

    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `conn`

```
#include "cf-h1-proxy.h"
#include "connect.h"
#include "curl_trc.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `connect`

```
#include "cf-h1-proxy.h"
#include "connect.h"
#include "curl_trc.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = cf->conn;
  struct hyptransfer *h = &data->hyp;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `connected`

```
       make sure that it is not accidentally used for the document request
       after we have connected. So let's free and clear it here. */
    Cur...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `connection`

```
  BIT(chunked_encoding);
  BIT(close_connection);
};
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `connkeep`

```
  *pts =  ts;
  connkeep(cf->conn, "HTTP proxy CONNECT");
  return tunnel_reinit(cf, data, ts);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `const`

```
                               struct h1_tunnel_state *ts,
                               const char *header)
{
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `consumed`

```
           properly to know when the end of the body is reached */
        size_t consumed = 0;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `content`

```
  } keepon;
  curl_off_t cl; /* size of content to read and ignore */
  h1_tunnel_state tunnel_state;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `continue`

```
      }
      continue;
    }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `continuous`

```
    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
    resul...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `could`

```
      if(error) {
        /* this could probably use a better error code? */
        result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `count`

```
      if(ts->cl) {
        /* A Content-Length based body: simply count down the counter
           and make sure to break out of the loop when we are...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `counter`

```
      if(ts->cl) {
        /* A Content-Length based body: simply count down the counter
           and make sure to break out of the loop when we are...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `create`

```

  result = Curl_http_proxy_create_CONNECT(&req, cf, data, 1);
  if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ctx`

```
  if(cf) {
    struct h1_tunnel_state *ts = cf->ctx;
    if(ts) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curl_off_t`

```
  } keepon;
  curl_off_t cl; /* size of content to read and ignore */
  h1_tunnel_state tunnel_state;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curl_socket_t`

```
  struct hyptransfer *h = &data->hyp;
  curl_socket_t tunnelsocket = Curl_conn_cf_get_socket(cf, data);
  hyper_io *io = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curl_trc`

```
#include "connect.h"
#include "curl_trc.h"
#include "curlx.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curlx`

```
#include "curl_trc.h"
#include "curlx.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `curlx_strtoofft`

```
    else {
      (void)curlx_strtoofft(header + strlen("Content-Length:"),
                            NULL, 10, &ts->cl);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `currently`

```
    if(ts->keepon == KEEPON_IGNORE) {
      /* This means we are currently ignoring a response-body */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## D

### `DEBUGASSERT`

```
  (void)cf;
  DEBUGASSERT(ts);
  Curl_dyn_reset(&ts->rcvbuf);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `DONE`

```
  enum keeponval {
    KEEPON_DONE,
    KEEPON_CONNECT,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `DYN_HTTP_REQUEST`

```
  Curl_dyn_init(&ts->rcvbuf, DYN_PROXY_CONNECT_HEADERS);
  Curl_dyn_init(&ts->request_data, DYN_HTTP_REQUEST);
  Curl_httpchunk_init(data, &ts->ch, TR...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `DYN_PROXY_CONNECT_HEADERS`

```

  Curl_dyn_init(&ts->rcvbuf, DYN_PROXY_CONNECT_HEADERS);
  Curl_dyn_init(&ts->request_data, DYN_HTTP_REQUEST);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Deal`

```
  if(!result && *done && data->info.httpproxycode/100 != 2) {
    /* Deal with the possibly already received authenticate
       headers. 'newurl' is ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `dance`

```
      else if(ts->chunked_encoding) {
        /* chunked-encoded body, so we need to do the chunked dance
           properly to know when the end of ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `data`

```
#endif
#include "urldata.h"
#include "dynbuf.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `deem`

```
        /* proxy auth was requested and there was proxy auth available,
           then deem this as "mere" proxy disconnect */
        ts->close_conn...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `default`

```
typedef enum {
    H1_TUNNEL_INIT,     /* init/default/no tunnel state */
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `destination`

```
  CURLcode result;
  char *authority; /* for CONNECT, the destination host + port */
  char *host_header = NULL; /* Host: authority */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `destroy`

```

static void cf_h1_proxy_destroy(struct Curl_cfilter *cf,
                                struct Curl_easy *data)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `didwhat`

```
  CURLcode result;
  int didwhat;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `disconnect`

```
        /* proxy auth was requested and there was proxy auth available,
           then deem this as "mere" proxy disconnect */
        ts->close_conn...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `do_close`

```
    if(cf->next)
      cf->next->cft->do_close(cf->next, data);
  }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `do_connect`

```
  CURL_TRC_CF(data, cf, "connect");
  result = cf->next->cft->do_connect(cf->next, data, blocking, done);
  if(result || !*done)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `do_send`

```

  nwritten = cf->next->cft->do_send(cf->next, data, buf, blen, &result);
  if(nwritten < 0) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `document`

```
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally used for the document reque...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `done`

```
  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_U...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `down`

```
      if(ts->cl) {
        /* A Content-Length based body: simply count down the counter
           and make sure to break out of the loop when we are...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `drained`

```
    if(result == CURLE_AGAIN)
      /* socket buffer drained, return */
      return CURLE_OK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `due`

```

    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `dynbuf`

```
#include "urldata.h"
#include "dynbuf.h"
#include "sendf.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## E

### `Encoding`

```
    if(k->httpcode/100 == 2) {
      /* A client MUST ignore any Content-Length or Transfer-Encoding
         header fields received in a successful r...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Establish`

```

  infof(data, "Establish HTTP proxy tunnel to %s", req->authority);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `easy_pollset`

```
                                        struct Curl_easy *data,
                                        struct easy_pollset *ps)
{
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `else`

```
  }
  else if(checkprefix("Content-Length:", header)) {
    if(k->httpcode/100 == 2) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `encoded`

```
      else if(ts->chunked_encoding) {
        /* chunked-encoded body, so we need to do the chunked dance
           properly to know when the end of ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `encoding`

```
  h1_tunnel_state tunnel_state;
  BIT(chunked_encoding);
  BIT(close_connection);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `end`

```
#include <hyper.h>
#endif
#include "urldata.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `endif`

```
#include <hyper.h>
#endif
#include "urldata.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ends`

```
        /* now parse the chunked piece of data so that we can
           properly tell when the stream ends */
        result = Curl_httpchunk_read(da...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `engine`

```
      ts->chunked_encoding = TRUE;
      /* reset our chunky engine */
      Curl_httpchunk_reset(data, &ts->ch, TRUE);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ensure`

```
    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
    resul...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `entering`

```
    return;
  /* entering this one */
  switch(new_state) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `enum`

```

typedef enum {
    H1_TUNNEL_INIT,     /* init/default/no tunnel state */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `errbuf`

```
  if(hypererr) {
    uint8_t errbuf[256];
    size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `errlen`

```
    uint8_t errbuf[256];
    size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
    failf(data, "Hyper: %.*s", (int)errlen, errbuf);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `error`

```
  size_t line_len;
  int error, writetype;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `established`

```

static bool tunnel_is_established(struct h1_tunnel_state *ts)
{
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `exec`

```

  /* create an executor to poll futures */
  if(!h->exec) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `executor`

```

  /* create an executor to poll futures */
  if(!h->exec) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `expect`

```
           * reset our tunnel state. To avoid recursion, we return
           * and expect to be called again.
           */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## F

### `FALLTHROUGH`

```
    data->state.authproxy.multipass = FALSE;
    FALLTHROUGH();
  case H1_TUNNEL_FAILED:
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `FALSE`

```
  ts->cl = 0;
  ts->close_connection = FALSE;
  return CURLE_OK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Failed`

```
  if(result)
    failf(data, "Failed sending CONNECT to proxy");
  if(req)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `failed`

```

static bool tunnel_is_failed(struct h1_tunnel_state *ts)
{
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `failf`

```
  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_U...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `failure`

```
    Curl_safefree(data->req.newurl);
    /* failure, close this connection to avoid reuse */
    streamclose(conn, "proxy CONNECT failure");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `fields`

```
      /* A client MUST ignore any Content-Length or Transfer-Encoding
         header fields received in a successful response to CONNECT.
         "S...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `filter`

```
#include "progress.h"
#include "cfilters.h"
#include "cf-h1-proxy.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `final`

```
      if(data->req.newurl) {
        /* not the "final" response, we need to do a follow up request.
         * If the other side indicated a connecti...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `first`

```
    case H1_TUNNEL_INIT:
      /* Prepare the CONNECT request and make a first attempt to send. */
      CURL_TRC_CF(data, cf, "CONNECT start");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `flags`

```

  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `follow`

```
    /* Newlines are CRLF, so the CR is ignored as the line is not
       really terminated until the LF comes. Treat a following CR
       as end-of-h...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `following`

```
    /* Newlines are CRLF, so the CR is ignored as the line is not
       really terminated until the LF comes. Treat a following CR
       as end-of-h...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `for`

```

/* struct for HTTP CONNECT tunneling */
struct h1_tunnel_state {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `free`

```
       make sure that it is not accidentally used for the document request
       after we have connected. So let's free and clear it here. */
    Cur...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `from`

```
          !ISDIGIT(header[12])) {
    /* store the HTTP code from the proxy */
    data->info.httpproxycode =  k->httpcode = (header[9] - '0') * 100 +
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `function`

```

  /* "Both the `io` and the `options` are consumed in this function
     call" */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `futures`

```

  /* create an executor to poll futures */
  if(!h->exec) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `fwd`

```

    CURL_TRC_CF(data, cf, "CONNECT: fwd auth header '%s'", header);
    result = Curl_http_input_auth(data, proxy, auth);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## G

### `get`

```
      if((407 == k->httpcode) && !data->state.authproblem) {
        /* If we get a 407 response code with content length
           when we have no a...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `got`

```
  if(result)
    goto out;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `goto`

```
  if(result)
    goto out;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## H

### `H1_CONNECT`

```

static CURLcode H1_CONNECT(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `H1_TUNNEL_CONNECT`

```
    H1_TUNNEL_INIT,     /* init/default/no tunnel state */
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H1_TUNNEL_RECEIVE,  /* CONN...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `H1_TUNNEL_ESTABLISHED`

```
    H1_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H1_TUNNEL_ESTABLISHED,
    H1_TUNNEL_FAILED
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `H1_TUNNEL_FAILED`

```
    H1_TUNNEL_ESTABLISHED,
    H1_TUNNEL_FAILED
} h1_tunnel_state;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `H1_TUNNEL_INIT`

```
typedef enum {
    H1_TUNNEL_INIT,     /* init/default/no tunnel state */
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `H1_TUNNEL_RECEIVE`

```
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
    H1_TUNNEL_RECEIVE,  /* CONNECT answer is being received */
    H1_TUNNEL_RESPONSE, /* ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `H1_TUNNEL_RESPONSE`

```
    H1_TUNNEL_RECEIVE,  /* CONNECT answer is being received */
    H1_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H1_TUNNEL_ESTABL...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `HTTP`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `HTTPREQ_GET`

```
  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, conn, "CONNECT", HTTPREQ_GET,
                            ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `HYPERE_OK`

```

  if(HYPERE_OK != hyper_executor_push(h->exec, handshake)) {
    failf(data, "Couldn't hyper_executor_push the handshake");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `HYPER_HTTP_VERSION_1_0`

```
     (HYPERE_OK != hyper_request_set_version(req,
                                             HYPER_HTTP_VERSION_1_0))) {
    failf(data, "error sett...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `HYPER_TASK_ERROR`

```
    if(task) {
      bool error = hyper_task_type(task) == HYPER_TASK_ERROR;
      if(error)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Host`

```
  char *authority; /* for CONNECT, the destination host + port */
  char *host_header = NULL; /* Host: authority */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Hyper`

```

/* The Hyper version of CONNECT */
static CURLcode start_CONNECT(struct Curl_cfilter *cf,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `h1_tunnel_go_state`

```

static void h1_tunnel_go_state(struct Curl_cfilter *cf,
                               struct h1_tunnel_state *ts,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `h1_tunnel_state`

```
    H1_TUNNEL_FAILED
} h1_tunnel_state;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `handler`

```

  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `handshake`

```
  hyper_clientconn_options *options = NULL;
  hyper_task *handshake = NULL;
  hyper_task *task = NULL; /* for the handshake */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `happens`

```

    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hconnect`

```
#ifdef USE_HYPER
    data->state.hconnect = FALSE;
#endif
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `header`

```
  size_t nsent;
  size_t headerlines;
  struct Curl_chunker ch;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `headerlines`

```
  size_t nsent;
  size_t headerlines;
  struct Curl_chunker ch;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `headers`

```

    result = Curl_bump_headersize(data, line_len, TRUE);
    if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `here`

```
       make sure that it is not accidentally used for the document request
       after we have connected. So let's free and clear it here. */
    Cur...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `host`

```

static CURLcode CONNECT_host(struct Curl_cfilter *cf,
                             struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `host_header`

```
                             char **pauthority,
                             char **phost_header)
{
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hostname`

```
{
  const char *hostname;
  int port;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `how`

```
  }
  /* tell Hyper how to read/write network data */
  h->io_ctx.data = data;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `http1`

```
#include "http.h"
#include "http1.h"
#include "http_proxy.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `http_minor`

```
  struct httpreq *req = NULL;
  int http_minor;
  CURLcode result;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `http_proxy`

```
#include "http1.h"
#include "http_proxy.h"
#include "url.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `httpcode`

```
    /* restore the protocol pointer */
    data->info.httpcode = 0; /* clear it as it might've been used for the
                                proxy...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `httpproxycode`

```
    /* store the HTTP code from the proxy */
    data->info.httpproxycode =  k->httpcode = (header[9] - '0') * 100 +
      (header[10] - '0') * 10 + (...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `httpreq`

```
{
  struct httpreq *req = NULL;
  int http_minor;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyp`

```
#ifdef USE_HYPER
#include <hyper.h>
#endif
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper`

```
#ifdef USE_HYPER
#include <hyper.h>
#endif
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn`

```
  hyper_headers *headers = NULL;
  hyper_clientconn_options *options = NULL;
  hyper_task *handshake = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_free`

```

  hyper_clientconn_free(client);
  client = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_handshake`

```
     call" */
  handshake = hyper_clientconn_handshake(io, options);
  if(!handshake) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_options`

```
  hyper_headers *headers = NULL;
  hyper_clientconn_options *options = NULL;
  hyper_task *handshake = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_options_exec`

```

  hyper_clientconn_options_exec(options, h->exec);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_options_free`

```
  if(options)
    hyper_clientconn_options_free(options);
  if(handshake)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_options_new`

```

  options = hyper_clientconn_options_new();
  if(!options) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_options_set_preserve_header_case`

```
  }
  hyper_clientconn_options_set_preserve_header_case(options, 1);
  hyper_clientconn_options_set_preserve_header_order(options, 1);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_options_set_preserve_header_order`

```
  hyper_clientconn_options_set_preserve_header_case(options, 1);
  hyper_clientconn_options_set_preserve_header_order(options, 1);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_clientconn_send`

```

  sendtask = hyper_clientconn_send(client, req);
  if(!sendtask) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_error`

```
  hyper_task *task = NULL;
  hyper_error *hypererr = NULL;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_error_free`

```
    failf(data, "Hyper: %.*s", (int)errlen, errbuf);
    hyper_error_free(hypererr);
  }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_error_print`

```
    uint8_t errbuf[256];
    size_t errlen = hyper_error_print(hypererr, errbuf, sizeof(errbuf));
    failf(data, "Hyper: %.*s", (int)errlen, errbuf);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_executor_free`

```
  if(h->exec) {
    hyper_executor_free(h->exec);
    h->exec = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_executor_new`

```
  if(!h->exec) {
    h->exec = hyper_executor_new();
    if(!h->exec) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_executor_poll`

```

  task = hyper_executor_poll(h->exec);
  if(!task) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_executor_push`

```

  if(HYPERE_OK != hyper_executor_push(h->exec, handshake)) {
    failf(data, "Couldn't hyper_executor_push the handshake");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_headers`

```
  hyper_request *req = NULL;
  hyper_headers *headers = NULL;
  hyper_clientconn_options *options = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_io`

```
  curl_socket_t tunnelsocket = Curl_conn_cf_get_socket(cf, data);
  hyper_io *io = NULL;
  hyper_request *req = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_io_free`

```
  if(io)
    hyper_io_free(io);
  if(options)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_io_new`

```

  io = hyper_io_new();
  if(!io) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_io_set_read`

```
  hyper_io_set_userdata(io, &h->io_ctx);
  hyper_io_set_read(io, Curl_hyper_recv);
  hyper_io_set_write(io, Curl_hyper_send);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_io_set_userdata`

```
  h->io_ctx.sockindex = cf->sockindex;
  hyper_io_set_userdata(io, &h->io_ctx);
  hyper_io_set_read(io, Curl_hyper_recv);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_io_set_write`

```
  hyper_io_set_read(io, Curl_hyper_recv);
  hyper_io_set_write(io, Curl_hyper_send);
  conn->sockfd = tunnelsocket;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_request`

```
  hyper_io *io = NULL;
  hyper_request *req = NULL;
  hyper_headers *headers = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_request_free`

```
  if(req)
    hyper_request_free(req);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_request_headers`

```

  headers = hyper_request_headers(req);
  if(!headers) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_request_new`

```

  req = hyper_request_new();
  if(!req) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_request_set_method`

```
  }
  if(hyper_request_set_method(req, (uint8_t *)"CONNECT",
                              strlen("CONNECT"))) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_request_set_uri`

```

  if(hyper_request_set_uri(req, (uint8_t *)authority,
                           strlen(authority))) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_request_set_version`

```
  if((conn->http_proxy.proxytype == CURLPROXY_HTTP_1_0) &&
     (HYPERE_OK != hyper_request_set_version(req,
                                         ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_task`

```
  hyper_clientconn_options *options = NULL;
  hyper_task *handshake = NULL;
  hyper_task *task = NULL; /* for the handshake */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_task_free`

```
  client = hyper_task_value(task);
  hyper_task_free(task);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_task_type`

```
    if(task) {
      bool error = hyper_task_type(task) == HYPER_TASK_ERROR;
      if(error)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_task_value`

```

  client = hyper_task_value(task);
  hyper_task_free(task);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyper_waker_free`

```
  if(h->read_waker) {
    hyper_waker_free(h->read_waker);
    h->read_waker = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hypererr`

```
  hyper_task *task = NULL;
  hyper_error *hypererr = NULL;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `hyptransfer`

```
  struct connectdata *conn = cf->conn;
  struct hyptransfer *h = &data->hyp;
  curl_socket_t tunnelsocket = Curl_conn_cf_get_socket(cf, data);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## I

### `ISDIGIT`

```
          (header[8] == ' ') &&
          ISDIGIT(header[9]) && ISDIGIT(header[10]) && ISDIGIT(header[11]) &&
          !ISDIGIT(header[12])) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Ignore`

```
        if(ts->cl) {
          infof(data, "Ignore %" CURL_FORMAT_CURL_OFF_T
                " bytes of response-body", ts->cl);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Ignoring`

```
         "Successful" described as: 2xx (Successful). RFC 7231 4.3.6 */
      infof(data, "Ignoring Content-Length in CONNECT %03d response",
        ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ifdef`

```
#include <curl/curl.h>
#ifdef USE_HYPER
#include <hyper.h>
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ifndef`

```

#ifndef USE_HYPER
static CURLcode start_CONNECT(struct Curl_cfilter *cf,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ignore`

```
  } keepon;
  curl_off_t cl; /* size of content to read and ignore */
  h1_tunnel_state tunnel_state;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ignored`

```

    /* Newlines are CRLF, so the CR is ignored as the line is not
       really terminated until the LF comes. Treat a following CR
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ignoring`

```
    if(ts->keepon == KEEPON_IGNORE) {
      /* This means we are currently ignoring a response-body */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `indicated`

```
        /* not the "final" response, we need to do a follow up request.
         * If the other side indicated a connection close, or if someone
     ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `info`

```

  infof(data, "allocate connect buffer");

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `infof`

```

  infof(data, "allocate connect buffer");

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `init`

```
typedef enum {
    H1_TUNNEL_INIT,     /* init/default/no tunnel state */
    H1_TUNNEL_CONNECT,  /* CONNECT request is being send */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `instead`

```
             cannot keep the connection alive since the close is
             the end signal so we bail out at once instead */
          CURL_TRC_CF(d...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `io_ctx`

```
  /* tell Hyper how to read/write network data */
  h->io_ctx.data = data;
  h->io_ctx.sockindex = cf->sockindex;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ipv6_ip`

```
  int port;
  bool ipv6_ip;
  CURLcode result;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## J

### `Just`

```
       reasons, and we do not really use the newly cloned URL here
       then. Just free() it. */
  Curl_safefree(data->req.newurl);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## K

### `KEEPON_CONNECT`

```
    KEEPON_DONE,
    KEEPON_CONNECT,
    KEEPON_IGNORE
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `KEEPON_DONE`

```
  enum keeponval {
    KEEPON_DONE,
    KEEPON_CONNECT,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `KEEPON_IGNORE`

```
    KEEPON_CONNECT,
    KEEPON_IGNORE
  } keepon;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Keep`

```
    result = Curl_hyper_header(data, headers,
                               "Proxy-Connection: Keep-Alive");
    if(result)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `keep`

```
  struct Curl_chunker ch;
  enum keeponval {
    KEEPON_DONE,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `keepon`

```
  struct Curl_chunker ch;
  enum keeponval {
    KEEPON_DONE,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `keeponval`

```
  struct Curl_chunker ch;
  enum keeponval {
    KEEPON_DONE,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `know`

```
        /* chunked-encoded body, so we need to do the chunked dance
           properly to know when the end of the body is reached */
        size_t ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## L

### `Length`

```
  }
  else if(checkprefix("Content-Length:", header)) {
    if(k->httpcode/100 == 2) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `large`

```
    if(Curl_dyn_addn(&ts->rcvbuf, &byte, 1)) {
      failf(data, "CONNECT response too large");
      return CURLE_RECV_ERROR;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `later`

```

  /* If user is not overriding the Host header later */
  if(!Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `left`

```
    Curl_dyn_reset(&ts->rcvbuf);
  } /* while there is buffer left and loop is requested */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `length`

```
      if((407 == k->httpcode) && !data->state.authproblem) {
        /* If we get a 407 response code with content length
           when we have no a...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `let`

```
    H1_TUNNEL_RECEIVE,  /* CONNECT answer is being received */
    H1_TUNNEL_RESPONSE, /* CONNECT response received completely */
    H1_TUNNEL_ESTABL...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `line`

```
  size_t nsent;
  size_t headerlines;
  struct Curl_chunker ch;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `line_len`

```
  char *linep;
  size_t line_len;
  int error, writetype;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `linep`

```
  struct SingleRequest *k = &data->req;
  char *linep;
  size_t line_len;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `loop`

```

    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `looped`

```

    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `looping`

```
    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
    resul...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## M

### `MUST`

```
    if(k->httpcode/100 == 2) {
      /* A client MUST ignore any Content-Length or Transfer-Encoding
         header fields received in a successful r...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `make`

```
    /* If a proxy-authorization header was used for the proxy, then we should
       make sure that it is not accidentally used for the document reque...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `means`

```
    if(ts->keepon == KEEPON_IGNORE) {
      /* This means we are currently ignoring a response-body */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `mere`

```
        /* proxy auth was requested and there was proxy auth available,
           then deem this as "mere" proxy disconnect */
        ts->close_conn...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `method`

```
  }
  if(hyper_request_set_method(req, (uint8_t *)"CONNECT",
                              strlen("CONNECT"))) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `might`

```
    /* restore the protocol pointer */
    data->info.httpcode = 0; /* clear it as it might've been used for the
                                proxy...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `more`

```
      }
      /* error or not complete yet. return for more multi-multi */
      if(result || !done)
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `most`

```

    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `multi`

```
#include "transfer.h"
#include "multiif.h"

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `multiif`

```
#include "transfer.h"
#include "multiif.h"

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `multipass`

```
    data->state.authproxy.done = TRUE;
    data->state.authproxy.multipass = FALSE;
    FALLTHROUGH();
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `must`

```
        /* If we get a 407 response code with content length
           when we have no auth problem, we must ignore the
           whole response-bod...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## N

### `NULL`

```
      free(ts);
      cf->ctx = NULL;
    }
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Need`

```
  if(tunnel_is_failed(ts))
    return CURLE_RECV_ERROR; /* Need a cfilter close and new bootstrap */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Newlines`

```

    /* Newlines are CRLF, so the CR is ignored as the line is not
       really terminated until the LF comes. Treat a following CR
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `need`

```
      else if(ts->chunked_encoding) {
        /* chunked-encoded body, so we need to do the chunked dance
           properly to know when the end of ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `network`

```
  }
  /* tell Hyper how to read/write network data */
  h->io_ctx.data = data;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `new`

```
                               struct h1_tunnel_state *ts,
                               h1_tunnel_state new_state,
                               st...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `new_state`

```
                               struct h1_tunnel_state *ts,
                               h1_tunnel_state new_state,
                               st...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `newly`

```
    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
       then. ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `newurl`

```
       then. Just free() it. */
  Curl_safefree(data->req.newurl);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `next`

```

  nwritten = cf->next->cft->do_send(cf->next, data, buf, blen, &result);
  if(nwritten < 0) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `non`

```
  if(data->info.httpproxycode/100 != 2) {
    /* a non-2xx response and we have no next URL to try. */
    Curl_safefree(data->req.newurl);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `not`

```
  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_U...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `now`

```
        /* chunked-encoded body, so we need to do the chunked dance
           properly to know when the end of the body is reached */
        size_t ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `nread`

```
  while(ts->keepon) {
    ssize_t nread;
    char byte;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `nsent`

```
  struct dynbuf request_data;
  size_t nsent;
  size_t headerlines;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `nwritten`

```
  CURLcode result = CURLE_OK;
  ssize_t nwritten;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## O

### `on_resp_header`

```

static CURLcode on_resp_header(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `once`

```
             cannot keep the connection alive since the close is
             the end signal so we bail out at once instead */
          CURL_TRC_CF(d...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `one`

```
  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_U...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `only`

```

    /* This only happens if we have looped here due to authentication
       reasons, and we do not really use the newly cloned URL here
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `open`

```
           */
          CURL_TRC_CF(data, cf, "CONNECT need to close+open");
          infof(data, "Connect me again please");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `operations`

```
  /* TODO: can we do blocking? */
  /* We want "seamless" operations through HTTP proxy tunnel */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `options`

```
  hyper_headers *headers = NULL;
  hyper_clientconn_options *options = NULL;
  hyper_task *handshake = NULL;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `other`

```
        /* not the "final" response, we need to do a follow up request.
         * If the other side indicated a connection close, or if someone
     ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `our`

```
      ts->chunked_encoding = TRUE;
      /* reset our chunky engine */
      Curl_httpchunk_reset(data, &ts->ch, TRUE);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `out`

```
  if(result)
    goto out;

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `output`

```

    /* output debug if that is requested */
    Curl_debug(data, CURLINFO_HEADER_IN, linep, line_len);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `over`

```
  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
    return CURLE_U...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `overriding`

```

  /* If user is not overriding the Host header later */
  if(!Curl_checkProxyheaders(data, cf->conn, STRCONST("Host"))) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `ownership`

```
  }
  handshake = NULL; /* ownership passed on */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## P

### `PROTOPT_NOTCPPROXY`

```

  if(cf->conn->handler->flags & PROTOPT_NOTCPPROXY) {
    failf(data, "%s cannot be done over CONNECT", cf->conn->handler->scheme);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `PROXY`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Prepare`

```
    case H1_TUNNEL_INIT:
      /* Prepare the CONNECT request and make a first attempt to send. */
      CURL_TRC_CF(data, cf, "CONNECT start");
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Proxy`

```
      (401 == k->httpcode)) ||
     (checkprefix("Proxy-authenticate:", header) &&
      (407 == k->httpcode))) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `parse`

```

        /* now parse the chunked piece of data so that we can
           properly tell when the stream ends */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `partially`

```
    cf->connected = TRUE;
    /* The real request will follow the CONNECT, reset request partially */
    Curl_req_soft_reset(&data->req, data);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `passed`

```
  }
  handshake = NULL; /* ownership passed on */

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## R

### `RFC`

```
         header fields received in a successful response to CONNECT.
         "Successful" described as: 2xx (Successful). RFC 7231 4.3.6 */
      inf...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Read`

```

    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## S

### `SELECT_ERROR`

```
#define SELECT_OK      0
#define SELECT_ERROR   1

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `SELECT_OK`

```

#define SELECT_OK      0
#define SELECT_ERROR   1
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `STRCONST`

```
  else if(Curl_compareheader(header,
                             STRCONST("Connection:"), STRCONST("close")))
    ts->close_connection = TRUE;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `STRING_USERAGENT`

```
  if(!Curl_checkProxyheaders(data, conn, STRCONST("User-Agent")) &&
     data->set.str[STRING_USERAGENT] && *data->set.str[STRING_USERAGENT]) {
    st...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `SUCCESS`

```
  }
  /* 2xx response, SUCCESS! */
  h1_tunnel_go_state(cf, ts, H1_TUNNEL_ESTABLISHED, data);
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Setup`

```
  }
  /* Setup the proxy-authorization header, if any */
  result = Curl_http_output_auth(data, conn, "CONNECT", HTTPREQ_GET,
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `SingleRequest`

```
  CURLcode result = CURLE_OK;
  struct SingleRequest *k = &data->req;
  (void)cf;
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Successful`

```
         header fields received in a successful response to CONNECT.
         "Successful" described as: 2xx (Successful). RFC 7231 4.3.6 */
      inf...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## T

### `TODO`

```

  /* TODO: can we do blocking? */
  /* We want "seamless" operations through HTTP proxy tunnel */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `TRUE`

```
  Curl_dyn_init(&ts->request_data, DYN_HTTP_REQUEST);
  Curl_httpchunk_init(data, &ts->ch, TRUE);

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Transfer`

```
    if(k->httpcode/100 == 2) {
      /* A client MUST ignore any Content-Length or Transfer-Encoding
         header fields received in a successful r...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Treat`

```
    /* Newlines are CRLF, so the CR is ignored as the line is not
       really terminated until the LF comes. Treat a following CR
       as end-of-h...
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## U

### `URL`

```

#if !defined(CURL_DISABLE_PROXY) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `USE_HYPER`

```
#include <curl/curl.h>
#ifdef USE_HYPER
#include <hyper.h>
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `User`

```

  if(!Curl_checkProxyheaders(data, conn, STRCONST("User-Agent")) &&
     data->set.str[STRING_USERAGENT] && *data->set.str[STRING_USERAGENT]) {
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `WWW`

```

  if((checkprefix("WWW-Authenticate:", header) &&
      (401 == k->httpcode)) ||
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)

### `Wait`

```

    /* Read one byte at a time to avoid a race condition. Wait at most one
       second before looping to ensure continuous pgrsUpdates. */
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cf-h1-proxy_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
