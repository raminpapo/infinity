# Keywords Index: transfer.c

**Source:** `third_party/curl/lib/transfer.c`
**Total Keywords:** 500

---


## A

### `ALL`

```
        DEBUGF(infof(data, "nread <= 0, server closed connection, bailing"));
      /* stop receiving and ALL sending as well, including PAUSE and HOL...
```

[↑ Back to docs](transfer_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_c_docs.md)

### `API`

```
       error can typically only happen on HTTP/2 level if the stream is safe
       to issue again, but the nghttp2 API can deliver the message to oth...
```

[↑ Back to docs](transfer_c_docs.md)

### `Act`

```
  switch(data->info.httpcode) {
    /* 401 - Act on a WWW-Authenticate, we keep on moving and do the
       Authorization: XXXX header in the HTTP req...
```

[↑ Back to docs](transfer_c_docs.md)

### `Agent`

```
    data->state.aptr.uagent =
      aprintf("User-Agent: %s\r\n", data->set.str[STRING_USERAGENT]);
    if(!data->state.aptr.uagent)
```

[↑ Back to docs](transfer_c_docs.md)

### `Allow`

```
  if(!result) {
    /* Allow data->set.use_port to set which port to use. This needs to be
     * disabled for example when we follow Location: header...
```

[↑ Back to docs](transfer_c_docs.md)

### `Authenticate`

```
  switch(data->info.httpcode) {
    /* 401 - Act on a WWW-Authenticate, we keep on moving and do the
       Authorization: XXXX header in the HTTP req...
```

[↑ Back to docs](transfer_c_docs.md)

### `Authorization`

```
    /* 401 - Act on a WWW-Authenticate, we keep on moving and do the
       Authorization: XXXX header in the HTTP request code snippet */
    /* 407 ...
```

[↑ Back to docs](transfer_c_docs.md)

### `about`

```
    connclose(conn, "retry"); /* close this connection */
    conn->bits.retry = TRUE; /* mark this as a connection we are about
                     ...
```

[↑ Back to docs](transfer_c_docs.md)

### `above`

```
    /* 307 - Temporary Redirect */
  default:  /* for all above (and the unknown ones) */
    /* Some codes are explicitly mentioned since I have chec...
```

[↑ Back to docs](transfer_c_docs.md)

### `absolute`

```
     (data->req.httpcode != 401) && (data->req.httpcode != 407) &&
     Curl_is_absolute_url(newurl, NULL, 0, FALSE)) {
    /* If this is not redirect...
```

[↑ Back to docs](transfer_c_docs.md)

### `accessed`

```
    /* (quote from RFC2616, section 10.3.6):
     * "The requested resource MUST be accessed through the proxy given
     * by the Location field. The...
```

[↑ Back to docs](transfer_c_docs.md)

### `act`

```
   * We get here when the HTTP code is 300-399 (and 401). We need to perform
   * differently based on exactly what return code there was.
   *
```

[↑ Back to docs](transfer_c_docs.md)

### `adds`

```
       to issue again, but the nghttp2 API can deliver the message to other
       streams as well, which is why this adds the check the data counters...
```

[↑ Back to docs](transfer_c_docs.md)

### `adjust`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
          so we will check to see if the disc...
```

[↑ Back to docs](transfer_c_docs.md)

### `after`

```
    /* if we are done, we stop receiving. On multiplexed connections,
     * we should read the EOS. Which may arrive as meta data after
     * the by...
```

[↑ Back to docs](transfer_c_docs.md)

### `again`

```
    /* did not read until EAGAIN or there is still pending data, mark as
       read-again-please */
    data->state.select_bits = CURL_CSELECT_IN;
```

[↑ Back to docs](transfer_c_docs.md)

### `agent`

```
  /*
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based o...
```

[↑ Back to docs](transfer_c_docs.md)

### `agents`

```
     * request with an error page. To be sure that libcurl gets the page that
     * most user agents would get, libcurl has to force GET.
     *
```

[↑ Back to docs](transfer_c_docs.md)

### `ahead`

```
/*
 * Go ahead and do a read if we have a readable socket or if
 * the stream was rewound (in which case we have data in a
```

[↑ Back to docs](transfer_c_docs.md)

### `alive`

```

       This might happen if the connection was left alive when we were
       done using it before, but that was closed when we wanted to read from
```

[↑ Back to docs](transfer_c_docs.md)

### `all`

```

  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN bac...
```

[↑ Back to docs](transfer_c_docs.md)

### `allocated`

```
  if(data->state.url_alloc) {
    /* the already set URL is allocated, free it first! */
    Curl_safefree(data->state.url);
```

[↑ Back to docs](transfer_c_docs.md)

### `allow`

```
     * different ports! */
    data->state.allow_port = TRUE;

```

[↑ Back to docs](transfer_c_docs.md)

### `allow_auth_to_other_hosts`

```
       unless permitted */
    if(!data->set.allow_auth_to_other_hosts && (type != FOLLOW_FAKE)) {
      char *portnum;
```

[↑ Back to docs](transfer_c_docs.md)

### `allow_port`

```
     * different ports! */
    data->state.allow_port = TRUE;

```

[↑ Back to docs](transfer_c_docs.md)

### `already`

```
  else if(xfer_recv_shutdown_started(data)) {
    /* we already reveived everything. Do not try more. */
    blen = 0;
```

[↑ Back to docs](transfer_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `always`

```
  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN back...
```

[↑ Back to docs](transfer_c_docs.md)

### `amount`

```
  /* If we are reading BODY data and the connection does NOT handle EOF
   * and we know the size of the BODY data, limit the read amount */
  if(!eos...
```

[↑ Back to docs](transfer_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_c_docs.md)

### `another`

```
  Curl_req_soft_reset(&data->req, data);
  infof(data, "Issue another request to this URL: '%s'", data->state.url);

```

[↑ Back to docs](transfer_c_docs.md)

### `answers`

```
     *
     * Many webservers expect this, so these servers often answers to a POST
     * request with an error page. To be sure that libcurl gets th...
```

[↑ Back to docs](transfer_c_docs.md)

### `any`

```
    /* When we have read the entire thing and the close bit is set, the server
       may now close the connection. If there is now any kind of sendin...
```

[↑ Back to docs](transfer_c_docs.md)

### `anymore`

```
    infof(data, "we are done reading and this is set to close, stop send");
    k->keepon &= ~KEEP_SEND; /* no writing anymore either */
    k->keepon...
```

[↑ Back to docs](transfer_c_docs.md)

### `anything`

```
  if(!data->state.url && !data->set.uh) {
    /* we cannot do anything without URL */
    failf(data, "No URL set");
```

[↑ Back to docs](transfer_c_docs.md)

### `aprintf`

```
    data->state.aptr.uagent =
      aprintf("User-Agent: %s\r\n", data->set.str[STRING_USERAGENT]);
    if(!data->state.aptr.uagent)
```

[↑ Back to docs](transfer_c_docs.md)

### `aptr`

```
  if(data->set.str[STRING_USERAGENT]) {
    Curl_safefree(data->state.aptr.uagent);
    data->state.aptr.uagent =
```

[↑ Back to docs](transfer_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_c_docs.md)

### `around`

```
       * We might still be paused on receive client writes though, so
       * keep those bits around. */
      k->keepon &= ~(KEEP_RECV|KEEP_SENDBITS...
```

[↑ Back to docs](transfer_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `arrive`

```
    /* if we are done, we stop receiving. On multiplexed connections,
     * we should read the EOS. Which may arrive as meta data after
     * the by...
```

[↑ Back to docs](transfer_c_docs.md)

### `asked`

```

        /* We are asked to automatically set the previous URL as the referer
           when we get the next URL. We pick the ->url field, which may ...
```

[↑ Back to docs](transfer_c_docs.md)

### `atoi`

```
        }
        port = atoi(portnum);
        free(portnum);
```

[↑ Back to docs](transfer_c_docs.md)

### `attempt`

```
  /*
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based o...
```

[↑ Back to docs](transfer_c_docs.md)

### `attempted`

```
    )
    /* We got no data, we attempted to reuse a connection. For HTTP this
       can be a retry so we try again regardless if we expected a body.
```

[↑ Back to docs](transfer_c_docs.md)

### `auth`

```
 * once for one transfer no matter if it has redirects or do multi-pass
 * authentication etc.
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `authentication`

```
 * once for one transfer no matter if it has redirects or do multi-pass
 * authentication etc.
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `authhost`

```
  data->state.authproblem = FALSE;
  data->state.authhost.want = data->set.httpauth;
  data->state.authproxy.want = data->set.proxyauth;
```

[↑ Back to docs](transfer_c_docs.md)

### `authproblem`

```
  data->state.httpversion = 0;
  data->state.authproblem = FALSE;
  data->state.authhost.want = data->set.httpauth;
```

[↑ Back to docs](transfer_c_docs.md)

### `authproxy`

```
  data->state.authhost.want = data->set.httpauth;
  data->state.authproxy.want = data->set.proxyauth;
  Curl_safefree(data->info.wouldredirect);
```

[↑ Back to docs](transfer_c_docs.md)

### `automatically`

```

        /* We are asked to automatically set the previous URL as the referer
           when we get the next URL. We pick the ->url field, which may ...
```

[↑ Back to docs](transfer_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_c_docs.md)


## B

### `BODY`

```
  DEBUGASSERT(blen > 0);
  /* If we are reading BODY data and the connection does NOT handle EOF
   * and we know the size of the BODY data, limit the...
```

[↑ Back to docs](transfer_c_docs.md)

### `Bad`

```
       done using it before, but that was closed when we wanted to read from
       it again. Bad luck. Retry the same request on a fresh connect! */
...
```

[↑ Back to docs](transfer_c_docs.md)

### `Basic`

```
   * News from 7.10.6: we can also get here on a 401 or 407, in case we act on
   * an HTTP (proxy-) authentication scheme other than Basic.
   */
```

[↑ Back to docs](transfer_c_docs.md)

### `back`

```
  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN back...
```

[↑ Back to docs](transfer_c_docs.md)

### `bail`

```
      /* if we receive 0 or less here, either the data transfer is done or the
         server closed the connection and we bail out from this! */
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `bailing`

```
      if(is_multiplex)
        DEBUGF(infof(data, "nread == 0, stream closed, bailing"));
      else
```

[↑ Back to docs](transfer_c_docs.md)

### `based`

```
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based on
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `basic`

```
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based on
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `basically`

```
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based on
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_c_docs.md)

### `because`

```
                                prevent i.e HTTP transfers to return
                                error just because nothing has been
             ...
```

[↑ Back to docs](transfer_c_docs.md)

### `been`

```
    /*
     * The transfer has been performed. Just make some general checks before
     * returning.
```

[↑ Back to docs](transfer_c_docs.md)

### `before`

```
    /*
     * The transfer has been performed. Just make some general checks before
     * returning.
```

[↑ Back to docs](transfer_c_docs.md)

### `behavior`

```
     * method from POST to GET for the subsequent request. If this
     * behavior is undesired, the 307 (Temporary Redirect) status code
     * can b...
```

[↑ Back to docs](transfer_c_docs.md)

### `below`

```

  /* if we are talking upload, we cannot do the checks below, unless the
     protocol is HTTP as when uploading over HTTP we will still get a
```

[↑ Back to docs](transfer_c_docs.md)

### `bit`

```
       * We might still be paused on receive client writes though, so
       * keep those bits around. */
      k->keepon &= ~(KEEP_RECV|KEEP_SENDBITS...
```

[↑ Back to docs](transfer_c_docs.md)

### `bits`

```
       * We might still be paused on receive client writes though, so
       * keep those bits around. */
      k->keepon &= ~(KEEP_RECV|KEEP_SENDBITS...
```

[↑ Back to docs](transfer_c_docs.md)

### `blen`

```
 * @param buf          buffer to keep response data received
 * @param blen         length of `buf`
 * @param eos_reliable if EOS detection in underly...
```

[↑ Back to docs](transfer_c_docs.md)

### `body`

```
     */
    if(!(data->req.no_body) && (k->size != -1) &&
       (k->bytecount != k->size) &&
```

[↑ Back to docs](transfer_c_docs.md)

### `bool`

```
 */
bool Curl_meets_timecondition(struct Curl_easy *data, time_t timeofdoc)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `break`

```
    }
    break;
  case CURL_TIMECOND_IFUNMODSINCE:
```

[↑ Back to docs](transfer_c_docs.md)

### `buf`

```
  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN back...
```

[↑ Back to docs](transfer_c_docs.md)

### `buffer`

```
  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN back...
```

[↑ Back to docs](transfer_c_docs.md)

### `buffer_size`

```
               (data->conn->sockfd == data->conn->sock[SECONDARYSOCKET]));
  if(data->set.buffer_size > 0 && (size_t)data->set.buffer_size < blen)
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `buffers`

```
  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN back...
```

[↑ Back to docs](transfer_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_c_docs.md)

### `bytecount`

```
  if(!eos_reliable && !data->req.header && data->req.size != -1) {
    curl_off_t totalleft = data->req.size - data->req.bytecount;
    if(totalleft <...
```

[↑ Back to docs](transfer_c_docs.md)

### `bytes`

```
 * @param err error    code in case of -1 return
 * @return number of bytes read or -1 for error
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `bytestoread`

```
    bool is_eos = FALSE;
    size_t bytestoread;
    ssize_t nread;
```

[↑ Back to docs](transfer_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
    if(blen || is_eos) {
      int cwtype = CLIENTWRITE_BODY;
      if(is_eos)
```

[↑ Back to docs](transfer_c_docs.md)

### `CLIENTWRITE_EOS`

```
      if(is_eos)
        cwtype |= CLIENTWRITE_EOS;

```

[↑ Back to docs](transfer_c_docs.md)

### `CONNECT`

```

/* Curl_init_CONNECT() gets called each time the handle switches to CONNECT
   which means this gets called once for each subsequent redirect etc */
```

[↑ Back to docs](transfer_c_docs.md)

### `CONN_MAX_RETRIES`

```
  if(retry) {
#define CONN_MAX_RETRIES 5
    if(data->state.retrycount++ >= CONN_MAX_RETRIES) {
```

[↑ Back to docs](transfer_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_c_docs.md)

### `CRLFs`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
          so we will check to see if the disc...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
  if(Curl_pgrsUpdate(data))
    result = CURLE_ABORTED_BY_CALLBACK;
  else
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_AGAIN`

```
      if(!done) {
        *err = CURLE_AGAIN;
        return -1;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    failf(data, "cannot mix POSTFIELDS with RESUME_FROM");
    return CURLE_BAD_FUNCTION_ARGUMENT;
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(!data || !data->conn)
    return CURLE_FAILED_INIT;
  if(data->conn->sockfd == CURL_SOCKET_BAD)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_OK`

```
    /* want nothing more */
    *err = CURLE_OK;
    nread = 0;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      }
      result = CURLE_OPERATION_TIMEDOUT;
      goto out;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        if(!data->wildcard)
          return CURLE_OUT_OF_MEMORY;
      }
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
            " bytes remaining to read", k->size - k->bytecount);
      result = CURLE_PARTIAL_FILE;
      goto out;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_RECV_ERROR`

```
    DEBUGASSERT(0);
    return CURLE_RECV_ERROR;
  } */
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_SEND_ERROR`

```
    failf(data, "select/poll returned error");
    result = CURLE_SEND_ERROR;
    goto out;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_TOO_MANY_REDIRECTS`

```
  /* Location: following will not happen when HTTP is disabled */
  return CURLE_TOO_MANY_REDIRECTS;
#else
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    failf(data, "No URL set");
    return CURLE_URL_MALFORMAT;
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLOPT_POSTREDIR`

```
     * This behavior is forbidden by RFC1945 and the obsolete RFC2616, and
     * can be overridden with CURLOPT_POSTREDIR.
     */
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLOPT_TIMECONDITION`

```
/*
 * Check to see if CURLOPT_TIMECONDITION was met by comparing the time of the
 * remote document with the time provided by CURLOPT_TIMEVAL
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLOPT_TIMEVAL`

```
 * Check to see if CURLOPT_TIMECONDITION was met by comparing the time of the
 * remote document with the time provided by CURLOPT_TIMEVAL
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLPROTO_RTSP`

```
  if(data->state.upload &&
     !(conn->handler->protocol&(PROTO_FAMILY_HTTP|CURLPROTO_RTSP)))
    return CURLE_OK;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLPROTO_SCP`

```
     its internal buffers so we MUST always try until we get EAGAIN back */
  return conn->handler->protocol&(CURLPROTO_SCP|CURLPROTO_SFTP) ||
    Cur...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLPROTO_SFTP`

```
     its internal buffers so we MUST always try until we get EAGAIN back */
  return conn->handler->protocol&(CURLPROTO_SCP|CURLPROTO_SFTP) ||
    Cur...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLU`

```
  if(!data->state.url && data->set.uh) {
    CURLUcode uc;
    free(data->set.str[STRING_SET_URL]);
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLUPART_FRAGMENT`

```
        if(!uc)
          uc = curl_url_set(u, CURLUPART_FRAGMENT, NULL, 0);
        if(!uc)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLUPART_PASSWORD`

```
        if(!uc)
          uc = curl_url_set(u, CURLUPART_PASSWORD, NULL, 0);
        if(!uc)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLUPART_PORT`

```
      else {
        uc = curl_url_get(data->state.uh, CURLUPART_PORT, &portnum,
                          CURLU_DEFAULT_PORT);
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLUPART_SCHEME`

```
        const struct Curl_handler *p;
        uc = curl_url_get(data->state.uh, CURLUPART_SCHEME, &scheme, 0);
        if(uc) {
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLUPART_URL`

```
    uc = curl_url_get(data->set.uh,
                      CURLUPART_URL, &data->set.str[STRING_SET_URL], 0);
    if(uc) {
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLUPART_USER`

```
        if(!uc)
          uc = curl_url_set(u, CURLUPART_USER, NULL, 0);
        if(!uc)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLU_ALLOW_SPACE`

```
                     ((type == FOLLOW_REDIR) ? CURLU_URLENCODE : 0) |
                     CURLU_ALLOW_SPACE |
                     (data->set.path_as...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLU_DEFAULT_PORT`

```
        uc = curl_url_get(data->state.uh, CURLUPART_PORT, &portnum,
                          CURLU_DEFAULT_PORT);
        if(uc) {
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
  uc = curl_url_set(data->state.uh, CURLUPART_URL, newurl, (unsigned int)
                    ((type == FOLLOW_FAKE) ? CURLU_NON_SUPPORT_SCHEME :
    ...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLU_PATH_AS_IS`

```
                     CURLU_ALLOW_SPACE |
                     (data->set.path_as_is ? CURLU_PATH_AS_IS : 0)));
  if(uc) {
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLU_URLENCODE`

```
                    ((type == FOLLOW_FAKE) ? CURLU_NON_SUPPORT_SCHEME :
                     ((type == FOLLOW_REDIR) ? CURLU_URLENCODE : 0) |
        ...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLUcode`

```
  if(!data->state.url && data->set.uh) {
    CURLUcode uc;
    free(data->set.str[STRING_SET_URL]);
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLWC_INIT`

```
      wc = data->wildcard;
      if(wc->state < CURLWC_INIT) {
        if(wc->ftpwc)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_CSELECT_ERR`

```

  if(select_bits == CURL_CSELECT_ERR) {
    failf(data, "select/poll returned error");
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_CSELECT_IN`

```
       read-again-please */
    data->state.select_bits = CURL_CSELECT_IN;
    if((k->keepon & KEEP_SENDBITS) == KEEP_SEND)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_CSELECT_OUT`

```
    if((k->keepon & KEEP_SENDBITS) == KEEP_SEND)
      data->state.select_bits |= CURL_CSELECT_OUT;
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP
    data->state.wildcardmatch = data->set.wildcard_enabled;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) || \
    !defined(CURL_DISABLE_IMAP)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DISABLE_IMAP`

```
#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) || \
    !defined(CURL_DISABLE_IMAP)
/*
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DISABLE_POP3`

```

#ifndef CURL_DISABLE_POP3
      if(blen && data->conn->handler->protocol & PROTO_FAMILY_POP3) {
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DISABLE_PROXY`

```
                            data->set.str[STRING_PASSWORD]);
#ifndef CURL_DISABLE_PROXY
  if(!result)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DISABLE_RTSP`

```
     (!data->req.no_body || (conn->handler->protocol & PROTO_FAMILY_HTTP))
#ifndef CURL_DISABLE_RTSP
     && (data->set.rtspreq != RTSPREQ_RECEIVE)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DISABLE_SMTP`

```

#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) || \
    !defined(CURL_DISABLE_IMAP)
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_DO_LINEEND_CONV`

```
       (k->bytecount != k->size) &&
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
        failf(data, "Operation timed out after %" CURL_FORMAT_TIMEDIFF_T
              " milliseconds with %" CURL_FORMAT_CURL_OFF_T " out of %"
     ...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_FORMAT_TIMEDIFF_T`

```
      if(k->size != -1) {
        failf(data, "Operation timed out after %" CURL_FORMAT_TIMEDIFF_T
              " milliseconds with %" CURL_FORMAT_CU...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_LIST_ONLY_PROTOCOL`

```
  data->state.prefer_ascii = data->set.prefer_ascii;
#ifdef CURL_LIST_ONLY_PROTOCOL
  data->state.list_only = data->set.list_only;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_REDIR_POST_301`

```
        || data->state.httpreq == HTTPREQ_POST_MIME)
       && !(data->set.keep_post & CURL_REDIR_POST_301)) {
      infof(data, "Switch from POST to ...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_REDIR_POST_302`

```
        || data->state.httpreq == HTTPREQ_POST_MIME)
       && !(data->set.keep_post & CURL_REDIR_POST_302)) {
      infof(data, "Switch from POST to ...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_REDIR_POST_303`

```
         data->state.httpreq != HTTPREQ_POST_MIME) ||
        !(data->set.keep_post & CURL_REDIR_POST_303))) {
      data->state.httpreq = HTTPREQ_GET...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_SOCKET_BAD`

```
    return CURLE_FAILED_INIT;
  if(data->conn->sockfd == CURL_SOCKET_BAD)
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_TIMECOND_IFMODSINCE`

```
  switch(data->set.timecondition) {
  case CURL_TIMECOND_IFMODSINCE:
  default:
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_TIMECOND_IFUNMODSINCE`

```
    break;
  case CURL_TIMECOND_IFUNMODSINCE:
    if(timeofdoc >= data->set.timevalue) {
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_TRC_WRITE`

```
  }
  CURL_TRC_WRITE(data, "xfer_write_resp(len=%zu, eos=%d) -> %d",
                 blen, is_eos, result);
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_XFER_RECV`

```
{
  int recv_index = (send_recv & CURL_XFER_RECV)? FIRSTSOCKET : -1;
  int send_index = (send_recv & CURL_XFER_SEND)? FIRSTSOCKET : -1;
```

[↑ Back to docs](transfer_c_docs.md)

### `CURL_XFER_SEND`

```
  int recv_index = (send_recv & CURL_XFER_RECV)? FIRSTSOCKET : -1;
  int send_index = (send_recv & CURL_XFER_SEND)? FIRSTSOCKET : -1;
  DEBUGASSERT((r...
```

[↑ Back to docs](transfer_c_docs.md)

### `CURLcode`

```

static CURLcode xfer_recv_shutdown(struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Check`

```
/*
 * Check to see if CURLOPT_TIMECONDITION was met by comparing the time of the
 * remote document with the time provided by CURLOPT_TIMEVAL
```

[↑ Back to docs](transfer_c_docs.md)

### `Choices`

```
       Proxy-Authorization: XXXX header in the HTTP request code snippet */
    /* 300 - Multiple Choices */
    /* 306 - Not used */
```

[↑ Back to docs](transfer_c_docs.md)

### `Clear`

```

    /* Clear auth if this redirects to a different port number or protocol,
       unless permitted */
```

[↑ Back to docs](transfer_c_docs.md)

### `Connection`

```
    if(data->state.retrycount++ >= CONN_MAX_RETRIES) {
      failf(data, "Connection died, tried %d times before giving up",
            CONN_MAX_RETR...
```

[↑ Back to docs](transfer_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_checkheaders`

```
 */
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thisheader,
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_client_write`

```
#endif /* CURL_DISABLE_POP3 */
        result = Curl_client_write(data, cwtype, buf, blen);
    }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_conn_data_pending`

```
  if(conn->handler->protocol&PROTO_FAMILY_FTP)
    return Curl_conn_data_pending(data, SECONDARYSOCKET);

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_conn_ev_data_done_send`

```
{
  Curl_conn_ev_data_done_send(data);
  return CURLE_OK;
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_conn_ev_data_idle`

```
  if(!didwhat) {
    result = Curl_conn_ev_data_idle(data);
    if(result)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_conn_is_multiplex`

```
       * Multiplexed changes only in one direction. */
      is_multiplex = Curl_conn_is_multiplex(conn, FIRSTSOCKET);
    }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_conn_recv`

```
    blen = (size_t)data->set.buffer_size;
  return Curl_conn_recv(data, sockindex, buf, blen, pnrcvd);
}
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_conn_send`

```
               (data->conn->writesockfd == data->conn->sock[SECONDARYSOCKET]));
  result = Curl_conn_send(data, sockindex, buf, blen, pnwritten);
  if...
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_conn_shutdown`

```
  sockindex = (data->conn->sockfd == data->conn->sock[SECONDARYSOCKET]);
  return Curl_conn_shutdown(data, sockindex, done);
}
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_cookie_loadfiles`

```
  /* If there is a list of cookie files to read, do it now! */
  Curl_cookie_loadfiles(data);

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_creader_is_paused`

```
  else if(!want_recv)
    return (want_send && Curl_creader_is_paused(data));
  else
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_creader_set_rewind`

```
      data->state.httpreq = HTTPREQ_GET;
      Curl_creader_set_rewind(data, FALSE);
    }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_cw_out_done`

```
  (void)premature;
  return Curl_cw_out_done(data);
}
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_cwriter_is_paused`

```
  if(!want_send)
    return (want_recv && Curl_cwriter_is_paused(data));
  else if(!want_recv)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_data_priority_clear_state`

```
  Curl_safefree(data->info.wouldredirect);
  Curl_data_priority_clear_state(data);

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_easy`

```
 */
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thisheader,
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_follow`

```
/*
 * Curl_follow() handles the URL redirect magic. Pass in the 'newurl' string
 * as given by the remote server and set up the new URL to request.
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_get_scheme_handler`

```

        p = Curl_get_scheme_handler(scheme);
        if(p && (p->protocol != data->info.conn_protocol)) {
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_handler`

```
        char *scheme;
        const struct Curl_handler *p;
        uc = curl_url_get(data->state.uh, CURLUPART_SCHEME, &scheme, 0);
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_headers_cleanup`

```
  data->req.headerbytecount = 0;
  Curl_headers_cleanup(data);
  return result;
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_headersep`

```
    if(strncasecompare(head->data, thisheader, thislen) &&
       Curl_headersep(head->data[thislen]) )
      return head->data;
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_hsts_loadcb`

```
#endif
    result = Curl_hsts_loadcb(data, data->hsts);
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_hsts_loadfiles`

```
  /* If there is a list of hsts files to read */
  Curl_hsts_loadfiles(data);

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_init_CONNECT`

```

/* Curl_init_CONNECT() gets called each time the handle switches to CONNECT
   which means this gets called once for each subsequent redirect etc */
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_initinfo`

```

    Curl_initinfo(data); /* reset session-specific information "variables" */
    Curl_pgrsResetTransferSizes(data);
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_is_absolute_url`

```
     (data->req.httpcode != 401) && (data->req.httpcode != 407) &&
     Curl_is_absolute_url(newurl, NULL, 0, FALSE)) {
    /* If this is not redirect...
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_loadhostpairs`

```
  if(data->state.resolve)
    result = Curl_loadhostpairs(data);

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_meets_timecondition`

```
 */
bool Curl_meets_timecondition(struct Curl_easy *data, time_t timeofdoc)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_multi_xfer_buf_borrow`

```

  result = Curl_multi_xfer_buf_borrow(data, &xfer_buf, &xfer_blen);
  if(result)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_multi_xfer_buf_release`

```
out:
  Curl_multi_xfer_buf_release(data, xfer_buf);
  if(result)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_now`

```

  now = Curl_now();
  if(!didwhat) {
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_pgrsResetTransferSizes`

```
    Curl_initinfo(data); /* reset session-specific information "variables" */
    Curl_pgrsResetTransferSizes(data);
    Curl_pgrsStartNow(data);
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
    if(size > 0)
      Curl_pgrsSetDownloadSize(data, size);
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_pgrsStartNow`

```
    Curl_pgrsResetTransferSizes(data);
    Curl_pgrsStartNow(data);

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_pgrsTime`

```
  }
  Curl_pgrsTime(data, TIMER_REDIRECT);
  Curl_pgrsResetTransferSizes(data);
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_pgrsUpdate`

```

  if(Curl_pgrsUpdate(data))
    result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_pop3_write`

```
        result = data->req.ignorebody? CURLE_OK :
                 Curl_pop3_write(data, buf, blen);
      }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_pretransfer`

```
/*
 * Curl_pretransfer() is called immediately before a transfer starts, and only
 * once for one transfer no matter if it has redirects or do multi-p...
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_readwrite`

```
/*
 * Curl_readwrite() is the low-level function to be called when data is to
 * be read and written to/from the connection.
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_req_done_sending`

```
   * when it should not. */
  DEBUGASSERT(!Curl_req_done_sending(data));

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_req_send_more`

```
    *didwhat |= KEEP_SEND;
    return Curl_req_send_more(data);
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_req_soft_reset`

```
  data->state.url_alloc = TRUE;
  Curl_req_soft_reset(&data->req, data);
  infof(data, "Issue another request to this URL: '%s'", data->state.url);
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_req_want_send`

```
  struct connectdata *conn = data->conn;
  bool want_send = Curl_req_want_send(data);

```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_retry_request`

```
   NOTE: that the *url is malloc()ed. */
CURLcode Curl_retry_request(struct Curl_easy *data, char **url)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_safefree`

```
    /* the already set URL is allocated, free it first! */
    Curl_safefree(data->state.url);
    data->state.url_alloc = FALSE;
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_setstropt`

```
  if(!result)
    result = Curl_setstropt(&data->state.aptr.user,
                            data->set.str[STRING_USERNAME]);
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_shutdown_started`

```
  sockindex = (data->conn->sockfd == data->conn->sock[SECONDARYSOCKET]);
  return Curl_shutdown_started(data, sockindex);
}
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_socket_check`

```

    select_bits = Curl_socket_check(fd_read, CURL_SOCKET_BAD, fd_write, 0);
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_speedcheck`

```
  else
    result = Curl_speedcheck(data, now);
  if(result)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_ssl_initsessions`

```
     before any transfer takes place. */
  result = Curl_ssl_initsessions(data, data->set.general_ssl.max_ssl_sessions);
  if(result)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_timediff`

```
              CURL_FORMAT_CURL_OFF_T " bytes received",
              Curl_timediff(now, data->progress.t_startsingle),
              k->bytecount, k-...
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_timeleft`

```
  if(k->keepon) {
    if(0 > Curl_timeleft(data, &now, FALSE)) {
      if(k->size != -1) {
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_uc_to_curlcode`

```
            curl_url_strerror(uc));
      return Curl_uc_to_curlcode(uc);
    }
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_wildcard_init`

```
        Curl_safefree(wc->path);
        result = Curl_wildcard_init(wc); /* init wildcard structures */
        if(result)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_is_blocked`

```

bool Curl_xfer_is_blocked(struct Curl_easy *data)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_recv`

```
 */
static ssize_t Curl_xfer_recv_resp(struct Curl_easy *data,
                                   char *buf, size_t blen,
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_recv_resp`

```
 */
static ssize_t Curl_xfer_recv_resp(struct Curl_easy *data,
                                   char *buf, size_t blen,
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_send`

```

CURLcode Curl_xfer_send(struct Curl_easy *data,
                        const void *buf, size_t blen,
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_send_close`

```

CURLcode Curl_xfer_send_close(struct Curl_easy *data)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_send_shutdown`

```

CURLcode Curl_xfer_send_shutdown(struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_setup1`

```

void Curl_xfer_setup1(struct Curl_easy *data,
                      int send_recv,
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_setup2`

```

void Curl_xfer_setup2(struct Curl_easy *data,
                      int send_recv,
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_setup_nop`

```

void Curl_xfer_setup_nop(struct Curl_easy *data)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_write_done`

```

CURLcode Curl_xfer_write_done(struct Curl_easy *data, bool premature)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_write_resp`

```

    result = Curl_xfer_write_resp(data, buf, blen, is_eos);
    if(result || data->req.done)
```

[↑ Back to docs](transfer_c_docs.md)

### `Curl_xfer_write_resp_hd`

```

CURLcode Curl_xfer_write_resp_hd(struct Curl_easy *data,
                                 const char *hd0, size_t hdlen, bool is_eos)
```

[↑ Back to docs](transfer_c_docs.md)

### `cache`

```

  /* Init the SSL session ID cache here. We do it here since we want to do it
     after the *_setopt() calls (that could specify the size of the cac...
```

[↑ Back to docs](transfer_c_docs.md)

### `called`

```
/*
 * Curl_readwrite() is the low-level function to be called when data is to
 * be read and written to/from the connection.
```

[↑ Back to docs](transfer_c_docs.md)

### `calloc`

```
      if(!data->wildcard) {
        data->wildcard = calloc(1, sizeof(struct WildcardData));
        if(!data->wildcard)
```

[↑ Back to docs](transfer_c_docs.md)

### `calls`

```
  /* Init the SSL session ID cache here. We do it here since we want to do it
     after the *_setopt() calls (that could specify the size of the cach...
```

[↑ Back to docs](transfer_c_docs.md)

### `can`

```
#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `cannot`

```
#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `careful`

```
      /* Multiplexed connection have inherent handling of EOF and we do not
       * have to carefully restrict the amount we try to read.
       * Mu...
```

[↑ Back to docs](transfer_c_docs.md)

### `carefully`

```
      /* Multiplexed connection have inherent handling of EOF and we do not
       * have to carefully restrict the amount we try to read.
       * Mu...
```

[↑ Back to docs](transfer_c_docs.md)

### `case`

```
#include "mime.h"
#include "strcase.h"
#include "urlapi-int.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `cfilters`

```
#include "hostip.h"
#include "cfilters.h"
#include "cw-out.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `change`

```
       * have to carefully restrict the amount we try to read.
       * Multiplexed changes only in one direction. */
      is_multiplex = Curl_conn_i...
```

[↑ Back to docs](transfer_c_docs.md)

### `changed`

```
    if(select_bits_paused(data, data->state.select_bits)) {
      /* leave the bits unchanged, so they'll tell us what to do when
       * this transf...
```

[↑ Back to docs](transfer_c_docs.md)

### `changes`

```
       * have to carefully restrict the amount we try to read.
       * Multiplexed changes only in one direction. */
      is_multiplex = Curl_conn_i...
```

[↑ Back to docs](transfer_c_docs.md)

### `char`

```
 */
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thisheader,
```

[↑ Back to docs](transfer_c_docs.md)

### `check`

```
#include "sendf.h"
#include "speedcheck.h"
#include "progress.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `checked`

```
  default:  /* for all above (and the unknown ones) */
    /* Some codes are explicitly mentioned since I have checked RFC2616 and
     * they seem to...
```

[↑ Back to docs](transfer_c_docs.md)

### `checkheaders`

```
/*
 * checkheaders() checks the linked list of custom headers for a
 * particular header (prefix). Provide the prefix without colon!
```

[↑ Back to docs](transfer_c_docs.md)

### `checks`

```
/*
 * checkheaders() checks the linked list of custom headers for a
 * particular header (prefix). Provide the prefix without colon!
```

[↑ Back to docs](transfer_c_docs.md)

### `clear`

```
  Curl_safefree(data->info.wouldredirect);
  Curl_data_priority_clear_state(data);

```

[↑ Back to docs](transfer_c_docs.md)

### `client`

```
      /* stop receiving and ALL sending as well, including PAUSE and HOLD.
       * We might still be paused on receive client writes though, so
     ...
```

[↑ Back to docs](transfer_c_docs.md)

### `close`

```
      /* if we receive 0 or less here, either the data transfer is done or the
         server closed the connection and we bail out from this! */
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `closed`

```
      /* if we receive 0 or less here, either the data transfer is done or the
         server closed the connection and we bail out from this! */
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `code`

```

static CURLcode xfer_recv_shutdown(struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `codes`

```
  default:  /* for all above (and the unknown ones) */
    /* Some codes are explicitly mentioned since I have checked RFC2616 and
     * they seem to...
```

[↑ Back to docs](transfer_c_docs.md)

### `colon`

```
 * checkheaders() checks the linked list of custom headers for a
 * particular header (prefix). Provide the prefix without colon!
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `com`

```
#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `comparing`

```
/*
 * Check to see if CURLOPT_TIMECONDITION was met by comparing the time of the
 * remote document with the time provided by CURLOPT_TIMEVAL
```

[↑ Back to docs](transfer_c_docs.md)

### `compile`

```
#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `conditional`

```
  case 304: /* Not Modified */
    /* 304 means we did a conditional request and it was "Not modified".
     * We should not get any Location: header ...
```

[↑ Back to docs](transfer_c_docs.md)

### `conn`

```
#include "multiif.h"
#include "connect.h"
#include "http2.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `conn_protocol`

```
        p = Curl_get_scheme_handler(scheme);
        if(p && (p->protocol != data->info.conn_protocol)) {
          infof(data, "Clear auth, redirects...
```

[↑ Back to docs](transfer_c_docs.md)

### `conn_remote_port`

```
      }
      if(port != data->info.conn_remote_port) {
        infof(data, "Clear auth, redirects to port from %u to %u",
```

[↑ Back to docs](transfer_c_docs.md)

### `conn_scheme`

```
          infof(data, "Clear auth, redirects scheme from %s to %s",
                data->info.conn_scheme, scheme);
          clear = TRUE;
```

[↑ Back to docs](transfer_c_docs.md)

### `connclose`

```

    connclose(conn, "retry"); /* close this connection */
    conn->bits.retry = TRUE; /* mark this as a connection we are about
```

[↑ Back to docs](transfer_c_docs.md)

### `connect`

```
#include "multiif.h"
#include "connect.h"
#include "http2.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = data->conn;

```

[↑ Back to docs](transfer_c_docs.md)

### `connection`

```
 * @param blen         length of `buf`
 * @param eos_reliable if EOS detection in underlying connection is reliable
 * @param err error    code in cas...
```

[↑ Back to docs](transfer_c_docs.md)

### `connections`

```

    /* if we are done, we stop receiving. On multiplexed connections,
     * we should read the EOS. Which may arrive as meta data after
```

[↑ Back to docs](transfer_c_docs.md)

### `consider`

```
       in the session we need to make sure we only use the one(s) we now
       consider to be fine */
    data->state.authhost.picked &= data->state....
```

[↑ Back to docs](transfer_c_docs.md)

### `const`

```
 */
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thisheader,
```

[↑ Back to docs](transfer_c_docs.md)

### `content_encoding`

```

#include "content_encoding.h"
#include "hostip.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `cookie`

```

  /* If there is a list of cookie files to read, do it now! */
  Curl_cookie_loadfiles(data);
```

[↑ Back to docs](transfer_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](transfer_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `correct`

```
   * a transfer direction when that direction is paused. Not all parts
   * of our state machine are handling PAUSED transfers correctly. So, we
   * ...
```

[↑ Back to docs](transfer_c_docs.md)

### `correctly`

```
   * a transfer direction when that direction is paused. Not all parts
   * of our state machine are handling PAUSED transfers correctly. So, we
   * ...
```

[↑ Back to docs](transfer_c_docs.md)

### `could`

```
  /* Init the SSL session ID cache here. We do it here since we want to do it
     after the *_setopt() calls (that could specify the size of the cach...
```

[↑ Back to docs](transfer_c_docs.md)

### `count`

```
  if(!eos_reliable && !data->req.header && data->req.size != -1) {
    curl_off_t totalleft = data->req.size - data->req.bytecount;
    if(totalleft <...
```

[↑ Back to docs](transfer_c_docs.md)

### `counter`

```
  data->state.requests = 0;
  data->state.followlocation = 0; /* reset the location-follow counter */
  data->state.this_is_a_follow = FALSE; /* reset...
```

[↑ Back to docs](transfer_c_docs.md)

### `counters`

```
       to issue again, but the nghttp2 API can deliver the message to other
       streams as well, which is why this adds the check the data counters...
```

[↑ Back to docs](transfer_c_docs.md)

### `credentials`

```

        /* Make a copy of the URL without credentials and fragment */
        u = curl_url();
```

[↑ Back to docs](transfer_c_docs.md)

### `crlf_conversions`

```
       */
       (k->bytecount != (k->size + data->state.crlf_conversions)) &&
#endif /* CURL_DO_LINEEND_CONV */
```

[↑ Back to docs](transfer_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_off_t`

```
  if(!eos_reliable && !data->req.header && data->req.size != -1) {
    curl_off_t totalleft = data->req.size - data->req.bytecount;
    if(totalleft <...
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "strtoofft.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_slist`

```
{
  struct curl_slist *head;
  DEBUGASSERT(thislen);
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_socket_t`

```
  else {
    curl_socket_t fd_read;
    curl_socket_t fd_write;
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_url`

```
    free(data->set.str[STRING_SET_URL]);
    uc = curl_url_get(data->set.uh,
                      CURLUPART_URL, &data->set.str[STRING_SET_URL], 0);
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_url_cleanup`

```

        curl_url_cleanup(u);

```

[↑ Back to docs](transfer_c_docs.md)

### `curl_url_get`

```
    free(data->set.str[STRING_SET_URL]);
    uc = curl_url_get(data->set.uh,
                      CURLUPART_URL, &data->set.str[STRING_SET_URL], 0);
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_url_set`

```

        uc = curl_url_set(u, CURLUPART_URL, data->state.url, 0);
        if(!uc)
```

[↑ Back to docs](transfer_c_docs.md)

### `curl_url_strerror`

```
      failf(data, "The redirect target URL could not be parsed: %s",
            curl_url_strerror(uc));
      return Curl_uc_to_curlcode(uc);
```

[↑ Back to docs](transfer_c_docs.md)

### `curltime`

```
  CURLcode result;
  struct curltime now;
  int didwhat = 0;
```

[↑ Back to docs](transfer_c_docs.md)

### `custom`

```
/*
 * checkheaders() checks the linked list of custom headers for a
 * particular header (prefix). Provide the prefix without colon!
```

[↑ Back to docs](transfer_c_docs.md)

### `cwtype`

```
    if(blen || is_eos) {
      int cwtype = CLIENTWRITE_BODY;
      if(is_eos)
```

[↑ Back to docs](transfer_c_docs.md)


## D

### `DEBUGASSERT`

```
  struct curl_slist *head;
  DEBUGASSERT(thislen);
  DEBUGASSERT(thisheader[thislen-1] != ':');
```

[↑ Back to docs](transfer_c_docs.md)

### `DEBUGF`

```
    }
    DEBUGF(infof(data, "readwrite_data: we are done"));
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `DOES`

```
 *
 * This function DOES NOT FREE the given url.
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `data_pending`

```

static int data_pending(struct Curl_easy *data)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `datastream`

```
#ifdef USE_HYPER
  if(conn->datastream) {
    result = conn->datastream(data, conn, &didwhat, select_bits);
```

[↑ Back to docs](transfer_c_docs.md)

### `deal`

```

  /* If there is a list of host pairs to deal with */
  if(data->state.resolve)
```

[↑ Back to docs](transfer_c_docs.md)

### `default`

```
  case CURL_TIMECOND_IFMODSINCE:
  default:
    if(timeofdoc <= data->set.timevalue) {
```

[↑ Back to docs](transfer_c_docs.md)

### `define`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `defined`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `definitely`

```
  if(!result && is_eos) {
    /* If we wrote the EOS, we are definitely done */
    data->req.eos_written = TRUE;
```

[↑ Back to docs](transfer_c_docs.md)

### `deliver`

```
       error can typically only happen on HTTP/2 level if the stream is safe
       to issue again, but the nghttp2 API can deliver the message to oth...
```

[↑ Back to docs](transfer_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_c_docs.md)

### `detection`

```
 * @param blen         length of `buf`
 * @param eos_reliable if EOS detection in underlying connection is reliable
 * @param err error    code in cas...
```

[↑ Back to docs](transfer_c_docs.md)

### `did`

```
                               struct SingleRequest *k,
                               int *didwhat)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `didwhat`

```
                               struct SingleRequest *k,
                               int *didwhat)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `died`

```
    if(data->state.retrycount++ >= CONN_MAX_RETRIES) {
      failf(data, "Connection died, tried %d times before giving up",
            CONN_MAX_RETR...
```

[↑ Back to docs](transfer_c_docs.md)

### `different`

```
     * disabled for example when we follow Location: headers to URLs using
     * different ports! */
    data->state.allow_port = TRUE;
```

[↑ Back to docs](transfer_c_docs.md)

### `differently`

```
   * We get here when the HTTP code is 300-399 (and 401). We need to perform
   * differently based on exactly what return code there was.
   *
```

[↑ Back to docs](transfer_c_docs.md)

### `direction`

```
       * have to carefully restrict the amount we try to read.
       * Multiplexed changes only in one direction. */
      is_multiplex = Curl_conn_i...
```

[↑ Back to docs](transfer_c_docs.md)

### `disabled`

```
    /* Allow data->set.use_port to set which port to use. This needs to be
     * disabled for example when we follow Location: headers to URLs using
...
```

[↑ Back to docs](transfer_c_docs.md)

### `disables`

```
  int writesockindex,       /* socket index to write to, it may very well be
                               the same we read from. -1 disables */
  bo...
```

[↑ Back to docs](transfer_c_docs.md)

### `disallowport`

```
  /* Location: redirect */
  bool disallowport = FALSE;
  bool reachedmax = FALSE;
```

[↑ Back to docs](transfer_c_docs.md)

### `discrepancy`

```
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
          so we will check to see if the discrepancy can be explained
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_c_docs.md)

### `do_complete`

```
  /* The code sequence below is placed in this function just because all
     necessary input is not always known in do_complete() as this function ma...
```

[↑ Back to docs](transfer_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `document`

```
 * Check to see if CURLOPT_TIMECONDITION was met by comparing the time of the
 * remote document with the time provided by CURLOPT_TIMEVAL
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `does`

```
  DEBUGASSERT(blen > 0);
  /* If we are reading BODY data and the connection does NOT handle EOF
   * and we know the size of the BODY data, limit the...
```

[↑ Back to docs](transfer_c_docs.md)

### `done`

```

static CURLcode xfer_recv_shutdown(struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](transfer_c_docs.md)

### `download`

```
     * the bytes. Not taking it in might lead to RST of streams. */
    if((!is_multiplex && data->req.download_done) || is_eos) {
      data->req.kee...
```

[↑ Back to docs](transfer_c_docs.md)

### `download_done`

```
     * the bytes. Not taking it in might lead to RST of streams. */
    if((!is_multiplex && data->req.download_done) || is_eos) {
      data->req.kee...
```

[↑ Back to docs](transfer_c_docs.md)

### `dtor`

```
        if(wc->ftpwc)
          wc->dtor(wc->ftpwc);
        Curl_safefree(wc->pattern);
```

[↑ Back to docs](transfer_c_docs.md)

### `due`

```
     Curl_is_absolute_url(newurl, NULL, 0, FALSE)) {
    /* If this is not redirect due to a 401 or 407 response and an absolute
       URL: do not al...
```

[↑ Back to docs](transfer_c_docs.md)

### `duplicate`

```
    /* the URL could not be parsed for some reason, but since this is FAKE
       mode, just duplicate the field as-is */
    newurl = strdup(newurl);
```

[↑ Back to docs](transfer_c_docs.md)


## E

### `EAGAIN`

```
  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN back...
```

[↑ Back to docs](transfer_c_docs.md)

### `EOF`

```
  DEBUGASSERT(blen > 0);
  /* If we are reading BODY data and the connection does NOT handle EOF
   * and we know the size of the BODY data, limit the...
```

[↑ Back to docs](transfer_c_docs.md)

### `EOS`

```
 * @param blen         length of `buf`
 * @param eos_reliable if EOS detection in underlying connection is reliable
 * @param err error    code in cas...
```

[↑ Back to docs](transfer_c_docs.md)

### `EndOfStream`

```

    /* We only get a 0-length read on EndOfStream */
    blen = (size_t)nread;
```

[↑ Back to docs](transfer_c_docs.md)

### `each`

```

/* Curl_init_CONNECT() gets called each time the handle switches to CONNECT
   which means this gets called once for each subsequent redirect etc */
```

[↑ Back to docs](transfer_c_docs.md)

### `early`

```
       * this transfer gets unpaused. */
      DEBUGF(infof(data, "readwrite, select_bits, early return on PAUSED"));
      result = CURLE_OK;
```

[↑ Back to docs](transfer_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `elif`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `else`

```
      blen = 0;
    else if(totalleft < (curl_off_t)blen)
      blen = (size_t)totalleft;
```

[↑ Back to docs](transfer_c_docs.md)

### `emptied`

```

  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN bac...
```

[↑ Back to docs](transfer_c_docs.md)

### `enable`

```
#ifndef CURL_DISABLE_FTP
    data->state.wildcardmatch = data->set.wildcard_enabled;
    if(data->state.wildcardmatch) {
```

[↑ Back to docs](transfer_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](transfer_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](transfer_c_docs.md)

### `enough`

```
      infof(data,
            "The requested document is not new enough");
      data->info.timecond = TRUE;
```

[↑ Back to docs](transfer_c_docs.md)

### `entire`

```
     (conn->bits.close || is_multiplex)) {
    /* When we have read the entire thing and the close bit is set, the server
       may now close the con...
```

[↑ Back to docs](transfer_c_docs.md)

### `eos`

```
 * @param blen         length of `buf`
 * @param eos_reliable if EOS detection in underlying connection is reliable
 * @param err error    code in cas...
```

[↑ Back to docs](transfer_c_docs.md)

### `eos_reliable`

```
 * @param blen         length of `buf`
 * @param eos_reliable if EOS detection in underlying connection is reliable
 * @param err error    code in cas...
```

[↑ Back to docs](transfer_c_docs.md)

### `eos_written`

```
      k->keepon &= ~(KEEP_RECV|KEEP_SENDBITS);
      if(k->eos_written) /* already did write this to client, leave */
        break;
```

[↑ Back to docs](transfer_c_docs.md)

### `err`

```
#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `error`

```
#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `errorbuf`

```
  data->state.this_is_a_follow = FALSE; /* reset this */
  data->state.errorbuf = FALSE; /* no error has occurred */
  data->state.httpwant = data->se...
```

[↑ Back to docs](transfer_c_docs.md)

### `etc`

```
/* Curl_init_CONNECT() gets called each time the handle switches to CONNECT
   which means this gets called once for each subsequent redirect etc */
v...
```

[↑ Back to docs](transfer_c_docs.md)

### `everything`

```
  else if(xfer_recv_shutdown_started(data)) {
    /* we already reveived everything. Do not try more. */
    blen = 0;
```

[↑ Back to docs](transfer_c_docs.md)

### `exactly`

```
   * We get here when the HTTP code is 300-399 (and 401). We need to perform
   * differently based on exactly what return code there was.
   *
```

[↑ Back to docs](transfer_c_docs.md)

### `example`

```
    /* Allow data->set.use_port to set which port to use. This needs to be
     * disabled for example when we follow Location: headers to URLs using
...
```

[↑ Back to docs](transfer_c_docs.md)

### `expect`

```
     *
     * Many webservers expect this, so these servers often answers to a POST
     * request with an error page. To be sure that libcurl gets th...
```

[↑ Back to docs](transfer_c_docs.md)

### `expected`

```
     * by the Location field. The Location field gives the URI of the
     * proxy. The recipient is expected to repeat this single request
     * via...
```

[↑ Back to docs](transfer_c_docs.md)

### `explained`

```
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
          so we will check to see if the discrepancy can be explained
   ...
```

[↑ Back to docs](transfer_c_docs.md)

### `explicitly`

```
  default:  /* for all above (and the unknown ones) */
    /* Some codes are explicitly mentioned since I have checked RFC2616 and
     * they seem to...
```

[↑ Back to docs](transfer_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](transfer_c_docs.md)


## F

### `FAKE`

```

  if(type != FOLLOW_FAKE)
    data->state.requests++; /* count all real follows */
```

[↑ Back to docs](transfer_c_docs.md)

### `FALSE`

```
      data->info.timecond = TRUE;
      return FALSE;
    }
```

[↑ Back to docs](transfer_c_docs.md)

### `FIRSTSOCKET`

```
  return conn->handler->protocol&(CURLPROTO_SCP|CURLPROTO_SFTP) ||
    Curl_conn_data_pending(data, FIRSTSOCKET);
}
```

[↑ Back to docs](transfer_c_docs.md)

### `FIXME`

```
    return CURLE_FAILED_INIT;
  /* FIXME: would like to enable this, but some protocols (MQTT) do not
   * setup the transfer correctly, it seems
```

[↑ Back to docs](transfer_c_docs.md)

### `FOLLOW_FAKE`

```

  if(type != FOLLOW_FAKE)
    data->state.requests++; /* count all real follows */
```

[↑ Back to docs](transfer_c_docs.md)

### `FOLLOW_NONE`

```

  DEBUGASSERT(type != FOLLOW_NONE);

```

[↑ Back to docs](transfer_c_docs.md)

### `FOLLOW_REDIR`

```
    data->state.requests++; /* count all real follows */
  if(type == FOLLOW_REDIR) {
    if((data->set.maxredirs != -1) &&
```

[↑ Back to docs](transfer_c_docs.md)

### `FOLLOW_RETRY`

```

  if((type != FOLLOW_RETRY) &&
     (data->req.httpcode != 401) && (data->req.httpcode != 407) &&
```

[↑ Back to docs](transfer_c_docs.md)

### `FREE`

```
 *
 * This function DOES NOT FREE the given url.
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `FTP`

```

  if(conn->handler->protocol&PROTO_FAMILY_FTP)
    return Curl_conn_data_pending(data, SECONDARYSOCKET);
```

[↑ Back to docs](transfer_c_docs.md)

### `For`

```
     *
     * Note: For historical reasons, a user agent MAY change the request
     * method from POST to GET for the subsequent request. If this
```

[↑ Back to docs](transfer_c_docs.md)

### `Found`

```
    break;
  case 302: /* Found */
    /* (quote from RFC7231, section 6.4.3)
```

[↑ Back to docs](transfer_c_docs.md)

### `failf`

```
  if(select_bits == CURL_CSELECT_ERR) {
    failf(data, "select/poll returned error");
    result = CURLE_SEND_ERROR;
```

[↑ Back to docs](transfer_c_docs.md)

### `fake`

```
      reachedmax = TRUE;
      type = FOLLOW_FAKE; /* switch to fake to store the would-be-redirected
                             to URL */
```

[↑ Back to docs](transfer_c_docs.md)

### `false`

```

  /* if there is data in a direction not paused, return false */
  if(((select_bits & CURL_CSELECT_IN) &&
```

[↑ Back to docs](transfer_c_docs.md)

### `fd_read`

```
  else {
    curl_socket_t fd_read;
    curl_socket_t fd_write;
```

[↑ Back to docs](transfer_c_docs.md)

### `fd_write`

```
    curl_socket_t fd_read;
    curl_socket_t fd_write;
    /* only use the proper socket if the *_HOLD bit is not set simultaneously
```

[↑ Back to docs](transfer_c_docs.md)

### `field`

```

  if(data->set.postfields && data->set.set_resume_from) {
    /* we cannot */
```

[↑ Back to docs](transfer_c_docs.md)

### `figuring`

```
  if(type == FOLLOW_FAKE) {
    /* we are only figuring out the new URL if we would have followed locations
       but now we are done so we can get o...
```

[↑ Back to docs](transfer_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](transfer_c_docs.md)

### `filesize`

```
  if(data->state.httpreq == HTTPREQ_PUT)
    data->state.infilesize = data->set.filesize;
  else if((data->state.httpreq != HTTPREQ_GET) &&
```

[↑ Back to docs](transfer_c_docs.md)

### `fine`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `first`

```
 *
 * Returns a pointer to the first matching header or NULL if none matched.
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `follow`

```
  data->state.requests = 0;
  data->state.followlocation = 0; /* reset the location-follow counter */
  data->state.this_is_a_follow = FALSE; /* reset...
```

[↑ Back to docs](transfer_c_docs.md)


## G

### `GET`

```
    data->state.infilesize = data->set.filesize;
  else if((data->state.httpreq != HTTPREQ_GET) &&
          (data->state.httpreq != HTTPREQ_HEAD)) {
```

[↑ Back to docs](transfer_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_MSG_NOSIGNAL`

```

#if defined(HAVE_SIGNAL) && defined(SIGPIPE) && !defined(HAVE_MSG_NOSIGNAL)
    /*************************************************************
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_SIGNAL`

```

#if defined(HAVE_SIGNAL) && defined(SIGPIPE) && !defined(HAVE_MSG_NOSIGNAL)
    /*************************************************************
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_SOCKET`

```

#ifndef HAVE_SOCKET
#error "We cannot compile without socket() support!"
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_SYS_SELECT_H`

```

#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HAVE_UNISTD_H`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](transfer_c_docs.md)

### `HEAD`

```
  else if((data->state.httpreq != HTTPREQ_GET) &&
          (data->state.httpreq != HTTPREQ_HEAD)) {
    data->state.infilesize = data->set.postfields...
```

[↑ Back to docs](transfer_c_docs.md)

### `HOLD`

```
        DEBUGF(infof(data, "nread <= 0, server closed connection, bailing"));
      /* stop receiving and ALL sending as well, including PAUSE and HOL...
```

[↑ Back to docs](transfer_c_docs.md)

### `HTTP`

```

#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) || \
    !defined(CURL_DISABLE_IMAP)
```

[↑ Back to docs](transfer_c_docs.md)

### `HTTPREQ_GET`

```
    data->state.infilesize = data->set.filesize;
  else if((data->state.httpreq != HTTPREQ_GET) &&
          (data->state.httpreq != HTTPREQ_HEAD)) {
```

[↑ Back to docs](transfer_c_docs.md)

### `HTTPREQ_HEAD`

```
  else if((data->state.httpreq != HTTPREQ_GET) &&
          (data->state.httpreq != HTTPREQ_HEAD)) {
    data->state.infilesize = data->set.postfields...
```

[↑ Back to docs](transfer_c_docs.md)

### `HTTPREQ_POST`

```
     */
    if((data->state.httpreq == HTTPREQ_POST
        || data->state.httpreq == HTTPREQ_POST_FORM
```

[↑ Back to docs](transfer_c_docs.md)

### `HTTPREQ_POST_FORM`

```
    if((data->state.httpreq == HTTPREQ_POST
        || data->state.httpreq == HTTPREQ_POST_FORM
        || data->state.httpreq == HTTPREQ_POST_MIME)
```

[↑ Back to docs](transfer_c_docs.md)

### `HTTPREQ_POST_MIME`

```
        || data->state.httpreq == HTTPREQ_POST_FORM
        || data->state.httpreq == HTTPREQ_POST_MIME)
       && !(data->set.keep_post & CURL_REDIR_...
```

[↑ Back to docs](transfer_c_docs.md)

### `HTTPREQ_PUT`

```
  data->state.in = data->set.in_set;
  data->state.upload = (data->state.httpreq == HTTPREQ_PUT);
}
```

[↑ Back to docs](transfer_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `Init`

```

  /* Init the SSL session ID cache here. We do it here since we want to do it
     after the *_setopt() calls (that could specify the size of the cac...
```

[↑ Back to docs](transfer_c_docs.md)

### `Issue`

```
  Curl_req_soft_reset(&data->req, data);
  infof(data, "Issue another request to this URL: '%s'", data->state.url);

```

[↑ Back to docs](transfer_c_docs.md)


## J

### `Just`

```
    /*
     * The transfer has been performed. Just make some general checks before
     * returning.
```

[↑ Back to docs](transfer_c_docs.md)


## K

### `KEEP_RECV`

```
    is_eos = (blen == 0);
    *didwhat |= KEEP_RECV;

```

[↑ Back to docs](transfer_c_docs.md)

### `KEEP_RECVBITS`

```
       as then we are in rate limiting state in that transfer direction */
    if((k->keepon & KEEP_RECVBITS) == KEEP_RECV)
      fd_read = conn->sock...
```

[↑ Back to docs](transfer_c_docs.md)

### `KEEP_RECV_PAUSE`

```
    /* if we are PAUSEd or stopped receiving, leave the loop */
    if((k->keepon & KEEP_RECV_PAUSE) || !(k->keepon & KEEP_RECV))
      break;
```

[↑ Back to docs](transfer_c_docs.md)

### `KEEP_SEND`

```
       * keep those bits around. */
      k->keepon &= ~(KEEP_RECV|KEEP_SENDBITS);
      if(k->eos_written) /* already did write this to client, leave...
```

[↑ Back to docs](transfer_c_docs.md)

### `KEEP_SENDBITS`

```
       * keep those bits around. */
      k->keepon &= ~(KEEP_RECV|KEEP_SENDBITS);
      if(k->eos_written) /* already did write this to client, leave...
```

[↑ Back to docs](transfer_c_docs.md)

### `KEEP_SEND_PAUSE`

```
    k->keepon &= ~KEEP_SEND; /* no writing anymore either */
    k->keepon &= ~KEEP_SEND_PAUSE; /* no pausing anymore either */
  }
```

[↑ Back to docs](transfer_c_docs.md)

### `KEEP_SEND_TIMED`

```
  if(((k->keepon & KEEP_SEND) && (select_bits & CURL_CSELECT_OUT)) ||
     (k->keepon & KEEP_SEND_TIMED)) {
    /* write */
```

[↑ Back to docs](transfer_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](transfer_c_docs.md)


## L

### `LFs`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
          so we will check to see if the disc...
```

[↑ Back to docs](transfer_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `Location`

```
    /* Allow data->set.use_port to set which port to use. This needs to be
     * disabled for example when we follow Location: headers to URLs using
...
```

[↑ Back to docs](transfer_c_docs.md)


## M

### `MAY`

```
     *
     * Note: For historical reasons, a user agent MAY change the request
     * method from POST to GET for the subsequent request. If this
```

[↑ Back to docs](transfer_c_docs.md)

### `MQTT`

```
    return CURLE_FAILED_INIT;
  /* FIXME: would like to enable this, but some protocols (MQTT) do not
   * setup the transfer correctly, it seems
```

[↑ Back to docs](transfer_c_docs.md)

### `MUST`

```
  /* in the case of libssh2, we can never be really sure that we have emptied
     its internal buffers so we MUST always try until we get EAGAIN back...
```

[↑ Back to docs](transfer_c_docs.md)

### `Make`

```

        /* Make a copy of the URL without credentials and fragment */
        u = curl_url();
```

[↑ Back to docs](transfer_c_docs.md)

### `Many`

```
     *
     * Many webservers expect this, so these servers often answers to a POST
     * request with an error page. To be sure that libcurl gets th...
```

[↑ Back to docs](transfer_c_docs.md)

### `Marking`

```
    conn->bits.retry = TRUE; /* mark this as a connection we are about
                                to retry. Marking it this way should
          ...
```

[↑ Back to docs](transfer_c_docs.md)

### `Maximum`

```
    if(reachedmax) {
      failf(data, "Maximum (%ld) redirects followed", data->set.maxredirs);
      return CURLE_TOO_MANY_REDIRECTS;
```

[↑ Back to docs](transfer_c_docs.md)

### `Modified`

```
    break;
  case 304: /* Not Modified */
    /* 304 means we did a conditional request and it was "Not modified".
```

[↑ Back to docs](transfer_c_docs.md)

### `Most`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
          so we will check to see if the disc...
```

[↑ Back to docs](transfer_c_docs.md)

### `Moved`

```
    break;
  case 301: /* Moved Permanently */
    /* (quote from RFC7231, section 6.4.2)
```

[↑ Back to docs](transfer_c_docs.md)

### `Multiple`

```
    if(!is_multiplex) {
      /* Multiplexed connection have inherent handling of EOF and we do not
       * have to carefully restrict the amount we ...
```

[↑ Back to docs](transfer_c_docs.md)

### `Multiplexed`

```
    if(!is_multiplex) {
      /* Multiplexed connection have inherent handling of EOF and we do not
       * have to carefully restrict the amount we ...
```

[↑ Back to docs](transfer_c_docs.md)


## N

### `NOT`

```
  DEBUGASSERT(blen > 0);
  /* If we are reading BODY data and the connection does NOT handle EOF
   * and we know the size of the BODY data, limit the...
```

[↑ Back to docs](transfer_c_docs.md)

### `NOTE`

```
   * do not want to go there.
   * NOTE: we are only interested in PAUSE, not HOLD. */

```

[↑ Back to docs](transfer_c_docs.md)

### `NULL`

```
 *
 * Returns a pointer to the first matching header or NULL if none matched.
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `News`

```
   *
   * News from 7.10.6: we can also get here on a 401 or 407, in case we act on
   * an HTTP (proxy-) authentication scheme other than Basic.
```

[↑ Back to docs](transfer_c_docs.md)

### `Not`

```
     * we should read the EOS. Which may arrive as meta data after
     * the bytes. Not taking it in might lead to RST of streams. */
    if((!is_mul...
```

[↑ Back to docs](transfer_c_docs.md)

### `Note`

```
     *
     * Note: For historical reasons, a user agent MAY change the request
     * method from POST to GET for the subsequent request. If this
```

[↑ Back to docs](transfer_c_docs.md)


## O

### `Only`

```
                               the same we read from. -1 disables */
  bool shutdown             /* shutdown connection at transfer end. Only
        ...
```

[↑ Back to docs](transfer_c_docs.md)

### `Operation`

```
      if(k->size != -1) {
        failf(data, "Operation timed out after %" CURL_FORMAT_TIMEDIFF_T
              " milliseconds with %" CURL_FORMAT_CU...
```

[↑ Back to docs](transfer_c_docs.md)

### `Other`

```

  case 303: /* See Other */
    /* 'See Other' location is not the resource but a substitute for the
```

[↑ Back to docs](transfer_c_docs.md)


## P

### `PAUSE`

```
        DEBUGF(infof(data, "nread <= 0, server closed connection, bailing"));
      /* stop receiving and ALL sending as well, including PAUSE and HOL...
```

[↑ Back to docs](transfer_c_docs.md)

### `PAUSED`

```
   * a transfer direction when that direction is paused. Not all parts
   * of our state machine are handling PAUSED transfers correctly. So, we
   * ...
```

[↑ Back to docs](transfer_c_docs.md)

### `PAUSEd`

```
    }
    /* if we are PAUSEd or stopped receiving, leave the loop */
    if((k->keepon & KEEP_RECV_PAUSE) || !(k->keepon & KEEP_RECV))
```

[↑ Back to docs](transfer_c_docs.md)

### `POST`

```
    /* we cannot */
    failf(data, "cannot mix POSTFIELDS with RESUME_FROM");
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](transfer_c_docs.md)

### `POSTFIELDS`

```
    /* we cannot */
    failf(data, "cannot mix POSTFIELDS with RESUME_FROM");
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](transfer_c_docs.md)

### `PROTO_FAMILY_FTP`

```

  if(conn->handler->protocol&PROTO_FAMILY_FTP)
    return Curl_conn_data_pending(data, SECONDARYSOCKET);
```

[↑ Back to docs](transfer_c_docs.md)

### `PROTO_FAMILY_HTTP`

```
  if(data->state.upload &&
     !(conn->handler->protocol&(PROTO_FAMILY_HTTP|CURLPROTO_RTSP)))
    return CURLE_OK;
```

[↑ Back to docs](transfer_c_docs.md)

### `PROTO_FAMILY_POP3`

```
#ifndef CURL_DISABLE_POP3
      if(blen && data->conn->handler->protocol & PROTO_FAMILY_POP3) {
        result = data->req.ignorebody? CURLE_OK :
```

[↑ Back to docs](transfer_c_docs.md)

### `Pass`

```
/*
 * Curl_follow() handles the URL redirect magic. Pass in the 'newurl' string
 * as given by the remote server and set up the new URL to request.
```

[↑ Back to docs](transfer_c_docs.md)

### `Permanently`

```
    break;
  case 301: /* Moved Permanently */
    /* (quote from RFC7231, section 6.4.2)
```

[↑ Back to docs](transfer_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](transfer_c_docs.md)

### `Provide`

```
 * checkheaders() checks the linked list of custom headers for a
 * particular header (prefix). Provide the prefix without colon!
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `Proxy`

```
       Authorization: XXXX header in the HTTP request code snippet */
    /* 407 - Act on a Proxy-Authenticate, we keep on moving and do the
       Pr...
```

[↑ Back to docs](transfer_c_docs.md)


## R

### `REFUSED_STREAM`

```
       too. */
    infof(data, "REFUSED_STREAM, retrying a fresh connect");
    data->state.refused_stream = FALSE; /* clear again */
```

[↑ Back to docs](transfer_c_docs.md)

### `RESUME_FROM`

```
    /* we cannot */
    failf(data, "cannot mix POSTFIELDS with RESUME_FROM");
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](transfer_c_docs.md)

### `RFC1945`

```
     *
     * This behavior is forbidden by RFC1945 and the obsolete RFC2616, and
     * can be overridden with CURLOPT_POSTREDIR.
```

[↑ Back to docs](transfer_c_docs.md)

### `RFC2616`

```
  default:  /* for all above (and the unknown ones) */
    /* Some codes are explicitly mentioned since I have checked RFC2616 and
     * they seem to...
```

[↑ Back to docs](transfer_c_docs.md)

### `RFC7231`

```
  case 301: /* Moved Permanently */
    /* (quote from RFC7231, section 6.4.2)
     *
```

[↑ Back to docs](transfer_c_docs.md)

### `RST`

```
  return conn->handler->protocol&(CURLPROTO_SCP|CURLPROTO_SFTP) ||
    Curl_conn_data_pending(data, FIRSTSOCKET);
}
```

[↑ Back to docs](transfer_c_docs.md)

### `RTSPREQ_RECEIVE`

```
#ifndef CURL_DISABLE_RTSP
     && (data->set.rtspreq != RTSPREQ_RECEIVE)
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `Receive`

```
/**
 * Receive raw response data for the transfer.
 * @param data         the transfer
```

[↑ Back to docs](transfer_c_docs.md)

### `Redirect`

```
    /* 306 - Not used */
    /* 307 - Temporary Redirect */
  default:  /* for all above (and the unknown ones) */
```

[↑ Back to docs](transfer_c_docs.md)

### `Retry`

```
       done using it before, but that was closed when we wanted to read from
       it again. Bad luck. Retry the same request on a fresh connect! */
...
```

[↑ Back to docs](transfer_c_docs.md)

### `Returns`

```
 *
 * Returns a pointer to the first matching header or NULL if none matched.
 */
```

[↑ Back to docs](transfer_c_docs.md)


## S

### `SECONDARYSOCKET`

```
  if(conn->handler->protocol&PROTO_FAMILY_FTP)
    return Curl_conn_data_pending(data, SECONDARYSOCKET);

```

[↑ Back to docs](transfer_c_docs.md)

### `SIGPIPE`

```

#if defined(HAVE_SIGNAL) && defined(SIGPIPE) && !defined(HAVE_MSG_NOSIGNAL)
    /*************************************************************
```

[↑ Back to docs](transfer_c_docs.md)

### `SIG_IGN`

```
    if(!data->set.no_signal)
      data->state.prev_signal = signal(SIGPIPE, SIG_IGN);
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `SIZE`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
          so we will check to see if the disc...
```

[↑ Back to docs](transfer_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `SSL`

```

  /* Init the SSL session ID cache here. We do it here since we want to do it
     after the *_setopt() calls (that could specify the size of the cac...
```

[↑ Back to docs](transfer_c_docs.md)

### `STRING_PASSWORD`

```
    result = Curl_setstropt(&data->state.aptr.passwd,
                            data->set.str[STRING_PASSWORD]);
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](transfer_c_docs.md)

### `STRING_PROXYPASSWORD`

```
    result = Curl_setstropt(&data->state.aptr.proxypasswd,
                            data->set.str[STRING_PROXYPASSWORD]);
#endif
```

[↑ Back to docs](transfer_c_docs.md)

### `STRING_PROXYUSERNAME`

```
    result = Curl_setstropt(&data->state.aptr.proxyuser,
                            data->set.str[STRING_PROXYUSERNAME]);
  if(!result)
```

[↑ Back to docs](transfer_c_docs.md)

### `STRING_SET_URL`

```
    CURLUcode uc;
    free(data->set.str[STRING_SET_URL]);
    uc = curl_url_get(data->set.uh,
```

[↑ Back to docs](transfer_c_docs.md)

### `STRING_USERAGENT`

```
   */
  if(data->set.str[STRING_USERAGENT]) {
    Curl_safefree(data->state.aptr.uagent);
```

[↑ Back to docs](transfer_c_docs.md)

### `STRING_USERNAME`

```
    result = Curl_setstropt(&data->state.aptr.user,
                            data->set.str[STRING_USERNAME]);
  if(!result)
```

[↑ Back to docs](transfer_c_docs.md)

### `See`

```
{
  /* See issue #11982: we really need to be careful not to progress
   * a transfer direction when that direction is paused. Not all parts
```

[↑ Back to docs](transfer_c_docs.md)

### `Send`

```
/*
 * Send data to upload to the server, when the socket is writable.
 */
```

[↑ Back to docs](transfer_c_docs.md)

### `Set`

```
  /*
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based o...
```

[↑ Back to docs](transfer_c_docs.md)

### `SingleRequest`

```
static CURLcode readwrite_data(struct Curl_easy *data,
                               struct SingleRequest *k,
                               int *did...
```

[↑ Back to docs](transfer_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](transfer_c_docs.md)

### `Some`

```
  default:  /* for all above (and the unknown ones) */
    /* Some codes are explicitly mentioned since I have checked RFC2616 and
     * they seem to...
```

[↑ Back to docs](transfer_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_c_docs.md)

### `Switch`

```
       && !(data->set.keep_post & CURL_REDIR_POST_301)) {
      infof(data, "Switch from POST to GET");
      data->state.httpreq = HTTPREQ_GET;
```

[↑ Back to docs](transfer_c_docs.md)


## T

### `TIMER_REDIRECT`

```
  }
  Curl_pgrsTime(data, TIMER_REDIRECT);
  Curl_pgrsResetTransferSizes(data);
```

[↑ Back to docs](transfer_c_docs.md)

### `TRUE`

```
  if((timeofdoc == 0) || (data->set.timevalue == 0))
    return TRUE;

```

[↑ Back to docs](transfer_c_docs.md)

### `Tell`

```
    /*************************************************************
     * Tell signal handler to ignore SIGPIPE
     *********************************...
```

[↑ Back to docs](transfer_c_docs.md)

### `Temporary`

```
    /* 306 - Not used */
    /* 307 - Temporary Redirect */
  default:  /* for all above (and the unknown ones) */
```

[↑ Back to docs](transfer_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_c_docs.md)


## U

### `URI`

```
     * "The requested resource MUST be accessed through the proxy given
     * by the Location field. The Location field gives the URI of the
     * p...
```

[↑ Back to docs](transfer_c_docs.md)

### `URL`

```

#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) || \
    !defined(CURL_DISABLE_IMAP)
```

[↑ Back to docs](transfer_c_docs.md)

### `URLs`

```
    /* Allow data->set.use_port to set which port to use. This needs to be
     * disabled for example when we follow Location: headers to URLs using
...
```

[↑ Back to docs](transfer_c_docs.md)

### `USE_HYPER`

```

#ifdef USE_HYPER
  if(conn->datastream) {
```

[↑ Back to docs](transfer_c_docs.md)

### `Use`

```
  /*
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based o...
```

[↑ Back to docs](transfer_c_docs.md)

### `Used`

```
  /*
   * Set user-agent. Used for HTTP, but since we can attempt to tunnel
   * basically anything through an HTTP proxy we cannot limit this based o...
```

[↑ Back to docs](transfer_c_docs.md)

### `User`

```
    data->state.aptr.uagent =
      aprintf("User-Agent: %s\r\n", data->set.str[STRING_USERAGENT]);
    if(!data->state.aptr.uagent)
```

[↑ Back to docs](transfer_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_c_docs.md)

### `WWW`

```
  switch(data->info.httpcode) {
    /* 401 - Act on a WWW-Authenticate, we keep on moving and do the
       Authorization: XXXX header in the HTTP req...
```

[↑ Back to docs](transfer_c_docs.md)

### `When`

```
     (conn->bits.close || is_multiplex)) {
    /* When we have read the entire thing and the close bit is set, the server
       may now close the con...
```

[↑ Back to docs](transfer_c_docs.md)

### `Which`

```
    /* if we are done, we stop receiving. On multiplexed connections,
     * we should read the EOS. Which may arrive as meta data after
     * the by...
```

[↑ Back to docs](transfer_c_docs.md)

### `WildcardData`

```
    if(data->state.wildcardmatch) {
      struct WildcardData *wc;
      if(!data->wildcard) {
```

[↑ Back to docs](transfer_c_docs.md)


## X

### `XXXX`

```
    /* 401 - Act on a WWW-Authenticate, we keep on moving and do the
       Authorization: XXXX header in the HTTP request code snippet */
    /* 407 ...
```

[↑ Back to docs](transfer_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_c_docs.md)


## _

### `_setopt`

```
  /* Init the SSL session ID cache here. We do it here since we want to do it
     after the *_setopt() calls (that could specify the size of the cach...
```

[↑ Back to docs](transfer_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
